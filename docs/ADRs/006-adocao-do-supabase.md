# ADR 006 — Adoção do Supabase self-hosted (Postgres + GoTrue + Storage + RLS)

- **Status:** Proposto — aprovado na direção, **pendente dos spikes S1–S5** (ver [Gates de validação](#gates-de-validação)) antes de virar "Aceito"
- **Data:** 2026-11-30
- **Escopo:** Todo o ecossistema Calango/Squamata. Piloto: **Calango-Food**
- **Substitui (na aceitação):** [ADR 003](./003-squamata-login-provedor-unico.md) (emissor de identidade) e [ADR 001](./001-adocao-do-minio.md) (armazenamento de objetos)
- **Não afeta:** [ADR 002](./002-versionamento-de-api.md) (contrato HTTP) e [ADR 005](./005-armazenamento-sessoes-whatsapp.md) (SQLite do `squamata-whatsapp`)
- **Relacionado:** [constitution.md](../../constitution.md) §2 e §4, [Architecture.md](../../Architecture.md) §1.1, §2.3, §3.3, §5.3
- **Infraestrutura desta decisão:** [docs/infra/supabase-home-lab.md](../infra/supabase-home-lab.md) — licenciamento, custo, topologia de hardware e checklist S0

---

## Contexto

### O que a documentação manda hoje

O [`constitution.md`](../../constitution.md) define, como padrão absoluto:

> **Persistência de Dados — MongoDB.** O MongoDB é o banco de dados padrão para todo o ecossistema, rodando em instância dedicada na porta `27018`. Todos os serviços devem realizar conexões apontando para este servidor central.

O [`Architecture.md`](../../Architecture.md) reforça em §2.3 (Mongoose como modelagem obrigatória), §3.3 (Optiplex 3010 dedicado ao `mongod`) e §5.3 (item de checklist: "todas as conexões ao MongoDB... porta 27018"). O [ADR 003](./003-squamata-login-provedor-unico.md) fixa o `squamata-login` como emissor único de identidade; o [ADR 001](./001-adocao-do-minio.md) fixa MinIO + `squamata-upload` como único caminho de mídia.

Essas três regras juntas formam uma plataforma **inteiramente construída à mão**: esquema em código, autenticação própria, serviço de upload próprio, storage próprio.

### O que o código realmente é

Antes de decidir, o acoplamento ao MongoDB foi medido, não presumido:

| Métrica | Valor | Fonte / arquivo |
| :--- | :--- | :--- |
| Coleções / modelos | **25** | bot 11, food 5, headless 4, marianos 3, gateway 1, login 1 |
| Backend total | ~**11.900 LOC** | bot 9.695 · food 1.448 · marianos 268 · gateway 300 · login 229 |
| Arquivos que importam modelo | **43** | 28 + 8 + 4 + 1 + 2 |
| `$aggregate` | **1** | [`dashboardController.js`](../../../Calango-bot/backend/controllers/dashboardController.js) |
| `$lookup` / `$graphLookup` / `$facet` | **0** | — |
| Change streams / `watch()` | **0** | — |
| Referências `ObjectId` (FKs) | **~20** | quase todas em `Contact`, `Message`, `Appointment`, `Order`, `Product` |
| `populate()` | 16 | — |
| Índices parciais únicos | 3 | `Contact.phone`, `Contact.sessionId`, `BusinessConfig.phoneNumber` |
| Índice TTL | **1** | [`Contact.js`](../../../Calango-bot/backend/models/Contact.js) — visitantes web, 30 dias |
| GridFS | 1 bucket | [`UnifiedMongoStore.js`](../../../Calango-bot/backend/services/UnifiedMongoStore.js) |

**Conclusão da medição:** não existe nenhum recurso *exclusivo* do MongoDB no modelo de dados de negócio. Zero change streams, zero `$lookup`, um único `$aggregate` (que vira `SUM(CASE WHEN ... )`). Arrays embutidos (`products`, `customAttributes`, `menuOptions`, `followUpSteps`, `funnelSteps`, `notificationRules`, `statusHistory`, `attributeGroups`) mapeiam para **JSONB** sem perda semântica. Índices parciais existem nativamente no Postgres.

### A identidade já está fragmentada — ADR 003 não foi cumprido

Este é o achado que reordena a decisão. O ADR 003 descreve como "estado anterior que motivou a consolidação" exatamente o que ainda existe em produção:

| Evidência | Arquivo | Contradiz |
| :--- | :--- | :--- |
| Rotas `POST /api/v1/auth/register` e `/login` com **bcrypt** e senha própria | [`authRoutes.js`](../../../Calango-food/packages/backend/src/routes/authRoutes.js), [`SystemUser.js`](../../../Calango-food/packages/backend/src/models/SystemUser.js) | ADR 003 §1 ("nenhuma aplicação cria login local") |
| Fallback **hardcoded** de segredo: `process.env.JWT_SECRET_LOGIN \|\| 'super_secret_jwt_key_calango_inc'` | [`authMiddleware.js`](../../../Calango-food/packages/backend/src/middlewares/authMiddleware.js) | constitution §4 ("Sem fallback de segredo") |
| Segundo fallback: `process.env.JWT_SECRET_LOGIN \|\| 'secret-calango'` | [`authController.js`](../../../Calango-food/packages/backend/src/controllers/authController.js) | idem |
| Assinatura `signToken({ id })` vs middleware lendo `decoded.uid` | mesmos arquivos | Tokens locais resultam em `req.tenantId === undefined` |
| Payload CMS com `auth: true` e tabela `users` própria + papéis | [`Users.ts`](../../../squamata-headless/src/collections/Users.ts) | ADR 003 §1 (terceiro emissor) |
| `getProfile` cria `SystemUser` com `password: 'sso_placeholder_do_not_use'` | `authController.js` | ADR 003 (identidade duplicada por conveniência) |

Existem, portanto, **quatro caminhos de identidade** em operação: `squamata-login`, login local do Calango-Food, Payload e `SystemUser` do Calango-Bot. O ADR 003 é normativo, mas não é o que roda.

### O storage também está fragmentado

O Calango-Food carrega simultaneamente: `S3_ENDPOINT`/`S3_ACCESS_KEY_ID` (MinIO), `FIREBASE_BUCKET_URL` (legado) e `VITE_SQUAMATA_URL` + **`VITE_SQUAMATA_SECRET`** — um segredo com prefixo `VITE_`, ou seja, **embutido no bundle do browser**. Serviço de upload próprio, configurado por segredo público.

### Restrição de hardware

O Supabase self-hosted exige, segundo a documentação oficial, **2 cores / 4 GB RAM / 40 GB SSD no mínimo** e **4 cores / 8 GB / 80 GB recomendado** para todos os componentes (Studio, gateway, GoTrue, PostgREST, Realtime, Storage, imgproxy, Meta, Edge Runtime, Supavisor).

A topologia foi **decidida em 2026-11-30**: o **Optiplex 790 mantém as aplicações** e o **Optiplex 3010 recebe a stack Supabase/PostgreSQL**. Isso reproduz a separação que já existe hoje com o `mongod` (o 3010 é o servidor de dados), reduzindo o risco da migração e liberando o 790 de hospedar banco.

Decorrência técnica que não pode ser esquecida: `squamata-global` é uma rede Docker **bridge**, portanto **local ao host**. Containers do 790 não alcançam containers do 3010 por essa rede — a conexão se dá pelo **IP de LAN** do 3010, exatamente como já ocorre com o `mongod` hoje (Architecture §3.3). Detalhes, perfis de RAM e checklist de medição em [docs/infra/supabase-home-lab.md](../infra/supabase-home-lab.md). **A restrição física do 3010 é o fator mais relevante da decisão** e não pode ser omitida.

## Decisão

Adotar o **Supabase self-hosted, no Home Lab**, como plataforma de dados, identidade e armazenamento — em **migração faseada**, com o Calango-Food como piloto.

1. **Self-hosted é obrigatório; Supabase Cloud é proibido.** O princípio "Soberania de Infraestrutura" da [`constitution.md`](../../constitution.md) não é negociável por conveniência de adoção, e o produto de baixo é **PostgreSQL padrão + PostgREST + GoTrue**, todos open source. O lock-in é de *ferramenta*, não de *fornecedor*: o dado é Postgres e sobrevive à remoção do Supabase.
2. **PostgreSQL passa a ser o banco padrão do ecossistema**, substituindo a regra "MongoDB obrigatório". O MongoDB permanece suportado apenas enquanto houver serviço não migrado; ao fim da migração, a instância `27018` é desativada.
3. **GoTrue passa a ser o emissor único de identidade**, substituindo o `squamata-login`. Isso **encerra de fato** o objetivo do ADR 003, que hoje não é cumprido (ver Contexto).
4. **Supabase Storage substitui MinIO + `squamata-upload`** como caminho único de mídia, com URLs assinadas emitidas por política — nunca por segredo no cliente.
5. **PostgREST + RLS é o mecanismo de isolamento multi-tenant para acesso direto.** `appSlug` e `tenantId` deixam de ser apenas campos de documento e passam a ser **claims assinados** e **policies** no banco.
6. **A migração é faseada e reversível por serviço.** Nenhum corte big-bang. Um serviço só sai do Mongo quando o anterior estiver estável em produção.
7. **O ADR 005 não é afetado.** O `squamata-whatsapp` continua em SQLite/`sqlstore`; a justificativa daquele ADR (estado criptográfico preso ao processo single-node) é independente desta decisão.
8. **Uma instância, um Postgres, um schema por aplicação** (`calango_food`, `calango_bot`, …), com `auth`/`storage` compartilhados e `tenant_id` + RLS dentro de cada schema. Schema separa *programa*; `tenant_id` separa *cliente*. Uma instância Supabase por app multiplicaria a RAM — que é o recurso escasso (S0) — e recriaria as N identidades que o ADR 003 tentou eliminar. Regras de convivência, roles por app e custos assumidos: [docs/infra/supabase-home-lab.md §3.3](../infra/supabase-home-lab.md#33-isolamento-lógico--um-supabase-para-vários-programas).

### Regra de ouro que evita o auto-engano mais comum

> **RLS protege apenas o caminho que passa por ela.**

Se o backend Express acessa o Postgres com `service_role`, a RLS é **ignorada por design**. Portanto:

| Caminho de acesso | Chave | RLS ativa? | Onde vive a checagem de tenant |
| :--- | :--- | :--- | :--- |
| Browser / app → PostgREST | `anon` / `authenticated` | ✅ Sim | **Nas policies** |
| Backend Express → Postgres | `service_role` ou role dedicada | ❌ Não | **No middleware da aplicação** (status quo) |
| Migração / scripts | `service_role` | ❌ Não | Fora de escopo |

Consequência inegociável: **`service_role` nunca vai para o browser** e, enquanto os controllers Express existirem, a validação de `tenantId` no middleware continua sendo a fronteira de segurança — igual a hoje. Adotar Supabase não torna o isolamento automático; ele cria a *possibilidade* de mover a fronteira para o banco, uma rota de cada vez.

## Desenho

### Mapeamento Mongo → Postgres

Cada coleção nasce no **schema da aplicação que a possui** (§3.3 de [docs/infra/supabase-home-lab.md](../infra/supabase-home-lab.md)), nunca em `public`.

| Constructo Mongo/Mongoose | Equivalente Postgres/Supabase | Observação |
| :--- | :--- | :--- |
| Collection | Tabela | — |
| `ObjectId` (`_id`, refs) | `uuid` (`gen_random_uuid()`) | ~20 FKs reais — superfície pequena |
| Campo escalar | Coluna tipada | Ganho: `CHECK` e `NOT NULL` reais |
| Array de subdocumentos (`products`, `attributeGroups`, `statusHistory`, `menuOptions`) | `jsonb` | Mantém forma; consulta por `->`/`@>` |
| `Map<String, Date>` (`Appointment.notificationHistory`) | `jsonb` | — |
| `optimisticConcurrency: true` | Coluna `version` + `UPDATE ... WHERE version = $1` | **Não é automático**; implementação explícita |
| `partialFilterExpression` + `unique` (3 casos) | `CREATE UNIQUE INDEX ... WHERE <condição>` | Nativo, inclusive o `sparse` de `waMessageId` (`WHERE wa_message_id IS NOT NULL`) |
| TTL index (`Contact.lastInteraction`) | `pg_cron` + `DELETE` agendado, ou coluna + job | **Único caso**; 30 dias, só visitantes web |
| `auditPlugin` (hooks em 7 modelos) | **Trigger único** com `current_setting('app.actor_id')` | Aqui o Postgres é superior: a regra deixa de depender de hook por schema |
| `populate()` (16 usos) | `JOIN` ou embed do PostgREST | — |
| `$aggregate` (1 uso) | `SUM(CASE WHEN ...)` | `dashboardController.js` |
| GridFS (`UnifiedMongoStore`) | **Não migrar** | Substituído pelo `squamata-whatsapp` (ADR 005) |

### Contrato de token

O JWT emitido pelo GoTrue precisa carregar o que o ecossistema já exige:

```jsonc
{
  "sub": "<uuid do usuário>",
  "email": "...",
  "role": "authenticated",        // exigido pelo PostgREST para SET LOCAL ROLE
  "app_slug": "calango-food",     // claim de aplicação (substitui o campo de documento)
  "tenant_id": "<uuid>",          // claim de tenant
  "is_active": true,              // espelha o kill-switch do ADR 004
  "exp": 0
}
```

### Policy de isolamento (modelo)

```sql
alter table products enable row level security;

create policy tenant_isolation on products
  for all
  to authenticated
  using (
    tenant_id = (current_setting('request.jwt.claims', true)::json ->> 'tenant_id')::uuid
    and (current_setting('request.jwt.claims', true)::json ->> 'is_active')::boolean
  )
  with check (
    tenant_id = (current_setting('request.jwt.claims', true)::json ->> 'tenant_id')::uuid
  );
```

A repetição desse bloco em toda tabela é o custo real da opção. Mitigação: uma função `app.current_tenant()` e a policy padrão gerada por migração, de modo que a regra exista **uma vez** e seja aplicada por script — nunca copiada à mão.

## Alternativas consideradas

| Alternativa | Por que é recusada |
| :--- | :--- |
| **Manter MongoDB e só evoluir** | Perpetua os quatro caminhos de identidade e o storage fragmentado, e mantém duas máquinas de banco. Não resolve nenhum dos problemas reais; apenas adia. |
| **Postgres puro self-hosted, sem a stack Supabase** | Tecnicamente é a opção de **menor** custo operacional e é o que sobra se o Supabase for removido no futuro. Recusada *agora* porque não entrega identidade nem storage — que são justamente as partes que hoje estão quebradas e duplicadas. Deve ser considerada como plano de saída, não como plano inicial. |
| **Supabase Cloud** | Viola "Soberania de Infraestrutura". Torna o dado de clientes dependente de fornecedor estrangeiro. Recusada por princípio, não por capacidade técnica. |
| **Híbrido permanente: Mongo para o legado, Postgres só para serviços novos** | Dois bancos, dois modelos mentais, dois backups, nenhuma migração concluída. O híbrido é aceitável **durante** a fase de convivência, nunca como estado final. |
| **Trocar apenas o banco, mantendo `squamata-login` e MinIO** | Resolve ~30% do problema e mantém a duplicação de identidade. Seria a escolha se o objetivo fosse só performance de banco — não é. |
| **Payload: manter `db-mongodb` no headless** | Deixaria uma coleção inteira fora do Postgres. `@payloadcms/db-postgres` existe oficialmente; acompanhar é viável, mas exige spike (S4). |

## Práticas de mercado que embasam esta decisão

- **RLS como fronteira de isolamento multi-tenant** é o padrão do Supabase e uma prática consolidada em SaaS B2B: a policy fica ao lado do dado, e um `where` esquecido em um controller não vaza dados entre tenants.
- **Identidade terceirizada a um provedor dedicado** (GoTrue/OIDC) é o que evita o problema que este ecossistema já vive: N implementações de hash, reset, OAuth e revogação.
- **Storage com URL assinada e política** elimina a classe de vazamento em que o cliente detém credencial de escrita (hoje: `VITE_SQUAMATA_SECRET` no bundle).
- **Migração faseada com um piloto pequeno** é a prática padrão de troca de banco em produção: o erro mais caro é começar pelo serviço mais crítico e mais acoplado.
- **Postgres permanece Postgres**: dump/restore para fora do Supabase é trivial e documentado, o que mantém o argumento anti-lock-in honesto.

## Consequências

### Positivas

- **Uma identidade só.** GoTrue encerra os quatro caminhos atuais e permite apagar bcrypt, reset e OAuth duplicados.
- **Um storage só**, com credencial que não vaza para o browser.
- **Isolamento verificável no banco** (RLS), não apenas por convenção de controller.
- **Auditoria centralizada** via trigger, substituindo hooks por schema.
- **Testes mais estáveis:** `mongodb-memory-server` é documentadamente instável nesta máquina (ver [`MEMORY.md`](../../../Calango-bot/docs/MEMORY.md)); Postgres em container é determinístico.
- **Menos código próprio para manter:** `squamata-login`, `squamata-upload` e MinIO deixam de ser software que escrevemos.

### Negativas / custos assumidos

- **Custo de hardware real.** A stack completa precisa de 4–8 GB só para ela. Isso pode exigir **uma terceira máquina** ou desativar componentes (Realtime, imgproxy, Edge Runtime) no compose — o que reduz a plataforma ao essencial (Postgres + PostgREST + GoTrue + Storage + Studio).
- **~10 containers a mais** para operar, atualizar e fazer backup. A ordem de subida deixa de ser "Mongo → login → resto" e passa a ter gateways e serviços correlatos.
- **Postgres é SPOF igual ao Mongo era.** A tabela de camadas do `Architecture.md` §1.1 continua válida; muda quem é o serviço de plataforma.
- **Upgrade do Supabase é acoplado.** A distribuição é versionada (`.supabase-version`, `run.sh`); atualizar arrasta Postgres, GoTrue e PostgREST juntos. Não é `docker compose pull` inocente.
- **Schema rígido cobra por antecipação.** Campo novo = migração. O modelo atual é muito flexível (arrays embutidos crescendo); JSONB preserva parte disso, mas a disciplina muda.
- **`optimisticConcurrency` deixa de ser de graça** e passa a ser código explícito nos pontos de escrita.
- **Trabalho de migração de dados** — export Mongo → transformação (ObjectId → uuid com mapa preservado) → import. Erro aqui é perda de histórico de conversas.
- **Três ADRs/documentos ficam desatualizados** no mesmo commit (ver [Impacto documental](#impacto-documental)).

### Riscos que precisam de decisão explícita

| Risco | Mitigação |
| :--- | :--- |
| RAM insuficiente no Optiplex 3010 | Medir antes (S0) — checklist em [docs/infra/supabase-home-lab.md](../infra/supabase-home-lab.md). Se não couber o perfil reduzido com 15–20% de margem: upgrade de RAM, ou perfil mínimo sem Studio permanente. |
| RLS mal escrita dá falsa sensação de segurança | Policies geradas por migração, com teste automatizado de "tenant A não lê dado de B" por tabela. |
| Vazamento de `service_role` | Chave só em `.env` de backend; nunca com prefixo `VITE_`/`NEXT_PUBLIC_`; revisão obrigatória no checklist de entrega. |
| Migração de dados silenciosamente incompleta | Contagem por coleção/tabela + checksum de campos críticos, comparados antes do corte. |
| Perda de flexibilidade de schema | JSONB para os blocos genuinamente variáveis; colunas para o que é consultado e filtrado. |

## Gates de validação

A ADR só passa a **Aceito** quando os cinco spikes abaixo tiverem resultado registrado. Nenhum é opcional; cada um derruba uma premissa diferente.

| # | Spike | Pergunta que responde | Falha significa |
| :--- | :--- | :--- | :--- |
| **S0** | Capacidade | A stack mínima sobe e serve no Optiplex 3010 com margem de 15–20% de RAM? ([checklist](../infra/supabase-home-lab.md)) | Adotar perfil mínimo, fazer upgrade de RAM ou reavaliar hardware |
| **S1** | Identidade + RLS | O JWT do GoTrue, com `app_slug`/`tenant_id`/`is_active`, é aceito pelo PostgREST e uma policy bloqueia tenant cruzado? | Nível 2 (RLS) inviável; sobra Postgres como banco apenas |
| **S2** | Migração de dados | Mongo → Postgres preserva contagens, relações e ordem cronológica de mensagens? | Adiar corte; migração não é segura |
| **S3** | Storage | URL assinada do Storage substitui o fluxo do `squamata-upload`/Firebase no piloto, sem segredo no cliente? | Manter `squamata-upload` sob MinIO; ADR 001 não é substituído |
| **S4** | Payload | `@payloadcms/db-postgres` roda o `squamata-headless` com as 4 coleções e mantém o admin? | Headless permanece em Mongo (exceção declarada até migrar) |
| **S5** | Operação | Backup, restore e ordem de subida documentados e testados? | Não cortar produção |

## Plano de migração (faseado)

O **Calango-Food** é o piloto porque é o único projeto **sem nenhum dos três acoplamentos**: 1.448 LOC, 5 modelos, zero `$aggregate`, zero TTL, zero GridFS, zero change streams — e, ao mesmo tempo, é onde a fragmentação de identidade e storage é mais visível.

| Fase | Escopo | Critério de saída |
| :--- | :--- | :--- |
| **F0** | Spikes S0–S5 em ambiente de lab, sem tocar produção | Todos os gates com resultado registrado |
| **F1** | Calango-Food: schema em migrações, dados migrados, `SystemUser` + bcrypt removidos, GoTrue no lugar do `/auth/login` local | Login SSO funciona; `/auth/register` e `/auth/login` locais **removidos**; testes do `packages/frontend` passando |
| **F2** | Calango-Food: Storage no lugar de `VITE_SQUAMATA_SECRET`/Firebase; `service_role` fora de qualquer bundle | Nenhuma credencial com prefixo `VITE_` no build |
| **F3** | `marianos-meat` (268 LOC) e `squamata-gateway` (300 LOC) | Migrações triviais validadas |
| **F4** | `squamata-login` desativado; GoTrue como único emissor; `JWT_SECRET_LOGIN` eliminado dos consumidores | Nenhum serviço valida token emitido fora do GoTrue |
| **F5** | Calango-Bot (9.695 LOC, 11 modelos, TTL, `auditPlugin`, 1 aggregate) — o caso difícil, por último | Paridade funcional do dashboard, scheduler e CRM |
| **F6** | `squamata-headless` para Postgres; `mongod` 27018 desligado | Uma única fonte de dados |

**Ordem deliberada:** a F4 (matar o emissor antigo) só ocorre **depois** que nenhum consumidor depende dele — o inverso do que a intuição sugere e a única sequência que evita janela de 401 em cascata.

## Impacto documental (executar junto da aceitação)

Nenhum destes ajustes deve ser feito antes dos gates — mas todos são obrigatórios no mesmo trabalho que aceitar esta ADR:

1. [`constitution.md`](../../constitution.md) §2 — "Persistência de Dados — MongoDB" passa a "PostgreSQL (Supabase self-hosted)", com a exceção declarada do ADR 005.
2. [`constitution.md`](../../constitution.md) §1 — tabela de camadas: `MongoDB (27018)` → `PostgreSQL (Supabase)`; `squamata-login` → `GoTrue`.
3. [`Architecture.md`](../../Architecture.md) §1.1 — ordem de subida e tabela de SPOF.
4. [`Architecture.md`](../../Architecture.md) §2.3 — persistência e storage; remover "Mongoose" como modelagem obrigatória.
5. [`Architecture.md`](../../Architecture.md) §3.3 — o Optiplex 3010 **continua sendo o servidor de dados**, trocando `mongod` por PostgreSQL/Supabase; explicitar que `squamata-global` não atravessa hosts e que a conexão é por IP de LAN.
6. [`Architecture.md`](../../Architecture.md) §5.3 — item de checklist de conexão `27018` substituído por Postgres + verificação de RLS.
7. Novos ADRs referenciando este: identidade (sucessor do 003) e storage (sucessor do 001). Observação: **`001-adocao-do-minio.md` está vazio** (0 bytes) — a decisão que esta ADR substitui nunca foi de fato escrita; o sucessor deve corrigir isso.

## Dívida pré-existente que esta ADR expõe

Independentemente do resultado dos gates, dois defeitos devem ser corrigidos no serviço atual, porque **violam regra já escrita** e serão herdados pela migração:

1. **Fallback hardcoded de segredo de JWT** em `authMiddleware.js` (`'super_secret_jwt_key_calango_inc'`) e `authController.js` (`'secret-calango'`). A constituição exige *fail fast*, não valor default.
2. **`VITE_SQUAMATA_SECRET` no `.env.example` do Calango-Food** — segredo exposto ao bundle do browser.

## Quando revisar esta decisão

1. Se **S1 falhar** — RLS inviável com o contrato de token do ecossistema. Passa a valer "Postgres como banco, identidade mantida", e esta ADR deve ser reescrita com escopo menor.
2. Se **S0 falhar** de forma não mitigável — a stack não cabe no Home Lab. Reavaliar Postgres puro (a alternativa recusada *agora*) ou hardware dedicado.
3. Se a **F5 (Calango-Bot)** se mostrar desproporcional — congelar o bot em Mongo indefinidamente e assumir o híbrido como estado final, com data de revisão.
4. Se o **upgrade do Supabase** se mostrar operacionalmente insustentável — migrar para Postgres gerenciado por nós, mantendo o schema e descartando a stack.

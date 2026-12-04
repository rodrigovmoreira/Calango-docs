# Supabase self-hosted no Home Lab — licenciamento, custo e dimensionamento

- **Status:** Ativo — suporta o gate **S0** da [ADR 006](../ADRs/006-adocao-do-supabase.md)
- **Data:** 2026-11-30
- **Escopo:** Infraestrutura do ecossistema Calango/Squamata. Decisão de topologia: **Optiplex 790 = aplicações · Optiplex 3010 = Supabase/PostgreSQL**
- **Relacionado:** [ADR 006](../ADRs/006-adocao-do-supabase.md), [Architecture.md §3](../../Architecture.md), [constitution.md](../../constitution.md) §1 e §4

---

## 1. Licenciamento — o software é gratuito

O Supabase self-hosted é distribuído sob **Apache 2.0** (licença do repositório oficial `supabase/supabase`). Na prática, isso significa:

| Pergunta | Resposta |
| :--- | :--- |
| Há custo de licença ou assinatura? | **Não.** |
| Existe versão "premium" com recurso bloqueado? | **Não.** Todos os componentes estão no compose oficial. |
| Há limite de usuários, requisições ou projetos? | **Não.** O limite é o seu hardware. |
| Posso usar comercialmente? | **Sim**, Apache 2.0 permite uso comercial sem royalties. |
| Preciso de internet para operar? | **Não.** Só para baixar imagens e atualizar. |

Componentes cobertos (todos open source): PostgreSQL, GoTrue (Auth), PostgREST, Storage API, Realtime, Studio, Meta, imgproxy, Supavisor, Edge Runtime e o gateway (Envoy).

> **Distinção que evita confusão:** "Supabase grátis" é frequentemente entendido como *o plano Free da nuvem*. Não é o mesmo produto nem o mesmo teto — ver §2.

## 2. Nuvem gratuita ≠ tudo gratuito

Registrado apenas para encerrar a dúvida: o plano **Free do Supabase Cloud** não serve como home lab nem como produção.

| Item | Plano Free (Cloud) |
| :--- | :--- |
| Banco de dados | **500 MB** |
| RAM do compute | **500 MB** (CPU compartilhada) |
| Storage de arquivos | **1 GB** |
| Egress | 5 GB |
| Usuários ativos/mês | 50.000 |
| Projetos | **máximo 2** |
| Inatividade | **projeto pausado após 1 semana** |
| Backup / PITR | **não incluído** |

O caminho pago começa em **US$ 25/mês** por organização. Como a decisão do ecossistema é **self-hosted** (Soberania de Infraestrutura, [`constitution.md`](../../constitution.md) §1), nada disso se aplica — mas também não existe "cloud grátis completo". **A gratuidade vem da licença, não do plano.**

## 3. Topologia decidida

A separação reproduz a topologia que já existe hoje com o `mongod`, o que reduz o risco da migração: o servidor de dados continua sendo uma máquina dedicada.

| Máquina | Papel | O que roda |
| :--- | :--- | :--- |
| **Dell Optiplex 790** | Aplicação (Fedora + Docker) | `calango-bot-backend`, `calango-bot-frontend`, `squamata-login`, `squamata-gateway`, `squamata-upload`, `squamata-cep`, `squamata-headless`, `marianos-meat`, `squamata-whatsapp` |
| **Dell Optiplex 3010** | Dados (Fedora + Docker) | **Stack Supabase**: PostgreSQL, GoTrue, PostgREST, Storage, Studio (+ opcionais) |

### 3.1 Consequência técnica: `squamata-global` não atravessa máquinas

`squamata-global` é uma rede **bridge** do Docker, e bridge é **local ao host**. Containers do 790 **não** alcançam containers do 3010 por essa rede.

Portanto, para o 3010:

- Os serviços **não** se anexam a `squamata-global`; usam a rede interna do próprio compose.
- Os apps do 790 conectam **pelo IP de LAN** do 3010. É exatamente o que já acontece hoje com o `mongod` (Architecture §3.3: *"os containers de aplicação realizam a conexão apontando diretamente para este IP de rede interna"*).
- A regra da constituição de anexar todo container novo a `squamata-global` vale para serviços **no host de aplicação**. Comunicação cruzada entre hosts usa a LAN interna, nunca a internet.

```
Aplicação (790)                              Dados (3010)
┌──────────────────────────┐                 ┌──────────────────────────┐
│ containers dos apps      │◄── LAN ────────►│ compose Supabase         │
│ rede: squamata-global    │  192.168.x.x    │ rede: supabase_default   │
└──────────────────────────┘                 └──────────────────────────┘
```

### 3.2 Segurança de rede

- A porta do PostgreSQL (`5432`) e a do gateway da API (`8000`) ficam acessíveis **apenas na LAN**, protegidas por firewall do host.
- **Nunca** liberar essas portas no roteador. Acesso externo, se necessário, passa por Cloudflare Tunnel (constitution §4).
- O `service_role` / senha do Postgres vive no `.env` do 790 e no `.env` do 3010 — **nunca** em variável com prefixo `VITE_`.

### 3.3 Isolamento lógico — um Supabase para vários programas

**Decisão (2026-12-02): uma instância Supabase, um Postgres, um schema por aplicação.**

Dois motivos mandam aqui. Primeiro, RAM é o recurso escasso (ver §5 e §8). Segundo, identidade única é objetivo declarado do [ADR 003](../ADRs/003-squamata-login-provedor-unico.md) — uma instância por app criaria N identidades separadas, exatamente o problema que a migração pretende resolver.

```
1 instância Supabase (um Postgres)
├── schema calango_food
├── schema calango_bot
├── schema marianos_meat
├── schema squamata_gateway
└── auth / storage              ← compartilhados
     └── dentro de cada schema: tenant_id + RLS  ← empresas/lojas (ADR 004)
```

**Schema não é tenant.** Schema é *programa*. Os clientes do SaaS continuam sendo linhas, isolados por `tenant_id` e RLS dentro de cada schema — criar um schema por barbearia não escalaria.

#### 3.3.1 O que é compartilhado

| Camada | Compartilhada? | Consequência |
| :--- | :--- | :--- |
| PostgreSQL | Sim (um cluster) | Um backup, um upgrade, um ponto de falha |
| GoTrue (Auth) | **Sim — um pool único de usuários** | Um login vale para todos os apps; `app_slug` no JWT indica o app |
| Storage | Sim, buckets por nome | Prefixo por app: `calango-food/produtos/…` |
| PostgREST | Sim, expõe N schemas | `PGRST_DB_SCHEMAS=public,calango_food,calango_bot,…` |
| Studio | Sim | Enxerga todos os schemas — é ferramenta de operação, não de cliente |

#### 3.3.2 Regras de convivência (obrigatórias)

1. **Role por aplicação.** Cada app acessa com role própria (`calango_food_app`), com privilégio apenas no seu schema. Nunca `postgres`, nunca role compartilhada entre apps.
2. **Sem FK entre schemas.** Referência cruzada é acoplamento escondido. Se dois apps precisam do mesmo dado, ele sobe de nível (schema comum) ou é duplicado com justificativa escrita.
3. **Migração por app.** Cada aplicação versiona suas migrações na própria pasta; nenhuma migração toca schema de outro app.
4. **`public` não é schema de negócio.** Reservado ao que é genuinamente transversal. Expor negócio em `public` anula a separação.
5. **`auth` e `storage` são reservados** — nunca criar tabela de negócio neles.
6. **O cliente declara o schema explicitamente:**

```js
const food = createClient(URL, ANON_KEY, { db: { schema: 'calango_food' } })
```

O PostgREST resolve pela lista de `PGRST_DB_SCHEMAS` (header `Accept-Profile`). Sem declaração, a requisição cai em `public` — e um `products` procurado em `public` "não existe" quando na verdade está em outro schema. É o erro de configuração mais comum deste modelo.

#### 3.3.3 Vínculo usuário ↔ app ↔ empresa

Com um pool único de usuários, o array `SystemUser.businesses[]` do [ADR 004](../ADRs/004-vinculo-usuario-empresa.md) passa a ser uma tabela `memberships` em schema transversal:

```
memberships (user_id, app_slug, tenant_id, role, status, deactivated_at, deactivated_by)
```

É ela que responde "esta pessoa, neste app, nesta empresa" — e é dela que sai o claim `tenant_id` do JWT consumido pela RLS.

#### 3.3.4 Custos assumidos

| Custo | Efeito |
| :--- | :--- |
| Raio de explosão | Um Postgres derrubado afeta todos os apps. Não é pior que o `mongod` hoje, mas concentra mais num único ponto. |
| Upgrade compartilhado | Atualizar o Supabase atinge todos os schemas juntos: exige janela e plano de rollback. |
| Restore não é granular | `pg_dump` único restaura tudo. Restaurar só um app exige `pg_dump --schema=calango_food`. |
| Permissões | A segurança passa a depender de as roles estarem corretas. Uma role privilegiada vazada para um app anula o isolamento. |

**Quando reconsiderar:** se um app exigir isolamento regulatório (dados financeiros ou de saúde), ciclo de release independente, ou volume que domine o banco — dar instância própria a ele, mantendo o mesmo contrato de Auth se possível.

## 4. Requisitos de hardware

Números da documentação oficial do Supabase para hospedar **todos** os componentes:

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| RAM | 4 GB | 8 GB+ |
| CPU | 2 cores | 4 cores+ |
| Disco | 40 GB SSD | 80 GB+ SSD |

O mínimo é para desenvolvimento e cargas pequenas. **A própria documentação afirma que componentes não usados devem ser removidos** do compose, reduzindo a exigência — é o que sustenta o perfil reduzido abaixo.

## 5. Perfis de instalação

| Componente | Função | Perfil reduzido | RAM estimada¹ |
| :--- | :--- | :---: | :--- |
| PostgreSQL | Banco | ✅ | 800 MB – 1,5 GB |
| PostgREST | API REST sobre o banco | ✅ | 50 – 100 MB |
| GoTrue (Auth) | Emissor de identidade | ✅ | 100 – 200 MB |
| Storage API | Arquivos + URLs assinadas | ✅ | 100 – 150 MB |
| Studio | Painel administrativo | ✅ | 300 – 500 MB |
| Gateway (Envoy) | Roteamento das APIs | ✅ | 50 – 100 MB |
| Meta | Metadados do Studio | ✅ | 50 MB |
| Supavisor | Pooler de conexões | ⚠️ | 100 MB |
| Realtime | WebSocket / subscriptions | ❌ | 200 – 400 MB |
| imgproxy | Transformação de imagem | ❌ | 50 – 100 MB |
| Edge Runtime | Funções Deno | ❌ | 200 – 400 MB |
| Vector + Logflare | Logs e analytics | ❌ | 300 – 600 MB |

**¹ São estimativas, não medições.** A única fonte de verdade é o **S0** (§8). Nenhum dimensionamento deve ser fechado com base nesta coluna.

Referências de total:

- **Perfil reduzido** (6–8 containers): ~**2,5 a 3,5 GB** de RAM.
- **Perfil completo** (10–13 containers): ~**5 a 7 GB** de RAM, exigindo máquina de 8–16 GB.

> **Nota sobre o 3010:** o OptiPlex 3010 tem limite físico de memória baixo (a confirmar na máquina — não presumir). Se o teto for 8 GB, o **perfil completo não é viável** e o caminho é o reduzido, com Realtime e Edge Runtime desligados. Se a migração de algum serviço exigir Realtime, isso entra como decisão explícita, não como default.

## 6. Cenários de dimensionamento

| RAM no 3010 | Perfil viável | Observação |
| :--- | :--- | :--- |
| **4 GB** | Reduzido, apertado | Só essenciais; sem Studio permanente (subir sob demanda). Margem mínima para o Postgres trabalhar. |
| **8 GB** | Reduzido, com folga | Cenário-alvo. Postgres com `shared_buffers` de ~1–2 GB e margem para picos. |
| **16 GB** | Completo | Permite Realtime, imgproxy e Edge Runtime. |

Regra de segurança: **deixar 15–20% da RAM livre.** Um Postgres que começa a fazer swap degrada de forma não linear e o sintoma aparece como "lentidão da aplicação", não como erro de banco.

## 7. Backup e restore

Muda o procedimento atual (backup de banco Mongo → dump Postgres com stack correlata):

- **Lógico:** `pg_dump` diário por banco, comprimido, retido fora do host.
- **Físico / PITR:** via `pg_basebackup` + WAL archiving, se houver requisito de recuperação point-in-time.
- **Storage:** o bucket de arquivos precisa entrar no mesmo plano — backup de banco sem os arquivos é backup incompleto.
- **Restore testado** é parte do gate S5. Backup não testado não conta como backup.

## 8. Checklist S0 — medição antes de decidir o resto

Executar **no 3010**, antes de qualquer migração de código. Preencher e anexar o resultado à ADR 006.

- [ ] `free -h` — RAM total e disponível.
- [ ] `nproc` / `lscpu` — núcleos e modelo da CPU.
- [ ] `df -h /` — espaço livre (alvo: ≥ 40 GB; ideal ≥ 80 GB SSD, não HDD).
- [ ] Confirmar o **máximo de RAM suportado** pelo modelo (BIOS / manual Dell).
- [ ] Verificar se o disco é SSD (P95 de escrita do Postgres depende disso).
- [ ] Subir o **perfil reduzido** e medir consumo real ocioso e sob carga sintética (`docker stats`).
- [ ] Medir latência de rede 790 → 3010 (esperado: < 1 ms na LAN cabeada).
- [ ] Confirmar que o firewall do 3010 expõe 5432/8000 **apenas** para a LAN.
- [ ] Registrar a decisão final de perfil (reduzido/completo) e a RAM reservada.

## 9. Custos que continuam existindo

"A licença é grátis" não significa "custo zero". Os custos reais migram para:

| Custo | Natureza |
| :--- | :--- |
| **Hardware / energia** | O 3010 fica ligado 24/7. Consumo contínuo. |
| **Disco** | Crescimento do Postgres + storage de arquivos + backups. |
| **Tempo de operação** | Atualizações do Supabase são versionadas (`.supabase-version`, `run.sh`) e arrastam Postgres + GoTrue + PostgREST juntos. Não é `docker compose pull` inocente. |
| **Tempo de migração** | Fases F0–F6 da ADR 006. É o maior custo do projeto. |
| **Backup** | Um destino fora do host, se o dado importa. |
| **Risco** | Postgres é SPOF como o `mongod` era. A tabela de camadas do [Architecture.md §1.1](../../Architecture.md) continua válida; muda quem é o serviço de plataforma. |

## 10. Ordem de operação (revisada)

Enquanto a migração estiver em curso, convivem dois bancos. A ordem passa a ser:

```
Subir:    3010 (Postgres/Supabase) → 790: squamata-login → demais serviços
Derrubar: 790: demais serviços → squamata-login → 3010 (Postgres/Supabase)
```

Após a F4 (GoTrue no lugar do Squamata-Login), o emissor de identidade passa a viver no **3010**, junto com o banco — o que **elimina** uma máquina da cadeia de subida, mas concentra plataforma e dados no mesmo host. Essa concentração é um risco novo e deve ser registrada na aceitação do ADR 006.

## 11. Quando revisar

1. Se o S0 mostrar que o 3010 não comporta nem o perfil reduzido com margem — avaliar upgrade de RAM ou máquina dedicada.
2. Se algum serviço exigir Realtime ou Edge Runtime — decidir entre habilitar (e refazer o dimensionamento) ou implementar a função no backend.
3. Se o volume de dados ou de arquivos tornar backup no 3010 inviável.
4. Se a F4 for concluída — revisar a ordem de subida e a concentração de SPOFs no 3010.

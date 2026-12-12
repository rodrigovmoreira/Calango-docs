# Supabase self-hosted no Home Lab — licenciamento, custo e dimensionamento

- **Status:** Ativo — suporta o gate **S0** da [ADR 006](../ADRs/006-adocao-do-supabase.md)
- **Data:** 2026-11-30 · **Atualizado:** 2026-12-04 (hardware do 3010 e do 790; upgrade de 16 GB considerado; §5 migração Docker → Podman; §6–7 dimensionamento revisado) · **2026-12-12:** hardware real do 3010 medido em campo (CPU **i5-3470**, SSD root + HDD RAID1) e correção de §3/§4.1/§7.1/§7.2; plano de ação do servidor em [3010-plano-de-acao.md](./3010-plano-de-acao.md)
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
| **Dell Optiplex 790** | Aplicação (Fedora + Docker · **14 GB RAM**) | `calango-bot-backend`, `calango-bot-frontend`, `squamata-login`, `squamata-gateway`, `squamata-upload`, `squamata-cep`, `squamata-headless`, `marianos-meat`, `squamata-whatsapp` |
| **Dell Optiplex 3010** | Dados (Fedora Server + **Docker**) | **Stack Supabase**: PostgreSQL, GoTrue, PostgREST, Storage, Studio (+ opcionais) — **8 GB RAM** (expansível a 16 GB) · **Intel Core i5-3470 (4 núcleos/4 threads)** · **medido em 2026-12-12** (ver §4.1). **Coexiste com o `mongod` atual** durante a migração (ver §7.1) |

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

#### 3.1.1 Estado real da rede (medido em 2026-12-12)

| Máquina | Nome | IP de LAN | Tailscale |
| :--- | :--- | :--- | :--- |
| 3010 (dados) | `calango-inc-server-db` | **192.168.0.129** | `100.109.126.67` |
| 790 (aplicação) | `calango-inc-appserver` | **192.168.0.128** | `100.111.240.89` |

- **Latência LAN medida:** `192.168.0.129` → `192.168.0.128` = **0,39 ms** (bem abaixo do alvo de 1 ms). A LAN cabeada atende o critério do S0.
- **Divergência observada:** o `fstab` do 3010 monta o NFS do 790 via **Tailscale** (`100.111.240.89:/mnt/nfs_share`) e não pela LAN — além de `/mnt/nfs_790` estar **desmontado** no momento da medição. A padronização (LAN para dados, Tailscale só para administração) está no [plano de ação](./3010-plano-de-acao.md#3-rede-cross-host).
- **Firewall do host não verificável sem root** na medição; o Mongo está em `0.0.0.0` (27017/27018). A validação e o endurecimento estão no [plano de ação](./3010-plano-de-acao.md#2-exposição-e-firewall).

### 3.2 Segurança de rede

- A porta do PostgreSQL (`5432`) e a do gateway da API (`8000`) ficam acessíveis **apenas na LAN**, protegidas por firewall do host.
- **Nunca** liberar essas portas no roteador. Acesso externo, se necessário, passa por Cloudflare Tunnel (constitution §4).
- O `service_role` / senha do Postgres vive no `.env` do 790 e no `.env` do 3010 — **nunca** em variável com prefixo `VITE_`.

### 3.3 Isolamento lógico — um Supabase para vários programas

**Decisão (2026-12-02): uma instância Supabase, um Postgres, um schema por aplicação.**

Dois motivos mandam aqui. Primeiro, a RAM é finita: mesmo com o upgrade para 16 GB, quatro instâncias completas não caberiam com folga (ver §6 e §9). Segundo, identidade única é objetivo declarado do [ADR 003](../ADRs/003-squamata-login-provedor-unico.md) — uma instância por app criaria N identidades separadas, exatamente o problema que a migração pretende resolver.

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

O mínimo é para desenvolvimento e cargas pequenas. A documentação também permite remover componentes não usados do compose, se necessário — mas com os ~8 GB destinados à stack, **rodar a stack completa é o cenário recomendado** (§6–7), desde que observada a coexistência com o `mongod` (§7.1).

### 4.1 Hardware real do 3010 (medido em 2026-12-12)

> **Correção 2026-12-12:** a versão anterior descrevia **Intel i3 (2c/4t)** e disco "a confirmar". A medição real (`lscpu`, `lsblk`, `/sys/block/*/queue/rotational`) mostra **i5-3470 com 4 núcleos físicos** e um par **SSD root + HDD RAID1** — o que muda as conclusões de §7.1 e §7.2.

| Recurso | Valor real | Avaliação |
| :--- | :--- | :--- |
| RAM | **7,6 GiB (8 GB)** · **16 GB** possível (2×8 GB DDR3) | 8 GB já é o valor **recomendado** pela doc oficial para todos os componentes. 16 GB é folga. `dmidecode -t memory` (máximo suportado/slots) **pendente** — exige root. |
| CPU | **Intel Core i5-3470 @ 3,2 GHz** — **4 núcleos / 4 threads** (sem HT) | **Atende o recomendado de 4 cores.** Não é mais o gargalo declarado; resta apenas ser CPU de 3ª geração (DDR3). Ver correção em §7.2. |
| Disco (root) | **SSD** Crucial BX500 480 GB (`/dev/sdc`, `rotational=0`) → `/` xfs 445 GB (388 GB livres) | Atende com folga o recomendado (≥ 80 GB SSD). **É onde o data dir do Postgres deve morar** (latência). |
| Disco (dados/mídia) | **2× HDD** WDC WD10JPVX + WD10SPZX (1 TB, `rotational=1`) em **LVM RAID1** → `vg_storage-lv_minio` 916 GB (`/mnt/dados/minio_data`, 870 GB livres) | **HDD, não SSD.** Ideal para **Storage/mídia** (volume grande), **não** para o data dir do Postgres (§7.3). RAID1 dá redundância à mídia; o SSD root não é espelhado. |
| SO | **Fedora Server 43** | Vantagem real: sem ambiente gráfico. **Porém** há Cockpit (9090) e NFS server ativos, que consomem RAM — ver plano de ação. |
| Orquestrador | **Docker 29.4.0 + Compose v5.1.3** | Já em uso. Podman é opcional (§5). |
| Ocupação atual | **~2,4 GiB em uso** (Mongo nativo + container `calango-mongo` + Docker + Cockpit + NFS) | **A máquina não está exclusiva** — ver correção em §7.1. |

**Caminho de upgrade da RAM:** o OptiPlex 3010 é plataforma DDR3 (LGA1155) com **2 slots**, e a informação de campo é que **aceita 16 GB (2×8 GB)** — acima do que a ficha oficial da Dell costuma declarar (8 GB). Isso é comum em plataformas dessa geração: o chipset e o **i5-3470 (3ª geração)** endereçam 16 GB, e a limitação da ficha era conservadora para a época.

Implicação prática: **existe caminho de upgrade**, e ele é barato (pentes DDR3 8 GB usados). Duas ressalvas:

- **Validar no BIOS antes de comprar** — `dmidecode -t memory` mostra o máximo suportado por slot, e a máquina precisa aceitar 8 GB por pente.
- **Não é requisito.** 8 GB comporta a stack junto do Mongo atual, mas com **margem menor** (§7.1). O ganho de 16 GB é **conforto e liberdade para opcionais**, não viabilidade do básico.

**O 790, para comparação:** 14 GB, rodando nove serviços de aplicação. Isso confirma por que o Supabase **não** deve ficar lá — a máquina já está dividida entre bot, food, login, gateway, upload, cep, headless, marianos e whatsapp.

O Fedora Server não compensa falta de RAM — ele apenas não desperdiça. A conclusão de dimensionamento está em §6–7: **8 GB comporta a stack completa**, **16 GB dá conforto**, e o fator limitante real deixa de ser a CPU (que atende o recomendado, ver §7.2) e passa a ser a **RAM durante a coexistência com o `mongod`** no 3010 (ver §7.1).

## 5. Migrar de Docker para Podman — análise de compatibilidade

> **Estado atual (2026-12-04):** todo o ecossistema usa **Docker**, inclusive o 3010. **Podman não está em uso.** Esta seção responde a uma pergunta de futuro — "dá para migrar depois?" — e **não** é pré-requisito de nada neste documento. O S0 não depende dela.

**Resposta curta: sim, é possível** — e o compose oficial do Supabase já é escrito para acomodar Podman.

### 5.1 Evidência: o compose oficial conhece Podman

O `docker/docker-compose.yml` oficial contém **cinco** acomodações específicas:

| Local | Trecho |
| :--- | :--- |
| Cabeçalho | *"Nested variable interpolation (`${A:-${B}}`) requires **podman-compose >= 1.6.0**"* |
| Serviço `rest` | *"For Podman, use either `PGRST_JWT_SECRET: ${JWT_SECRET}` or `${JWT_JWKS}`"* |
| Serviço `realtime` | *"For Podman, use: `API_JWT_JWKS: ${JWT_JWKS}`"* |
| Serviço `storage` | *"For Podman, use: `JWT_JWKS: ${JWT_JWKS}`"* |
| Serviço `meta` | *"Defined here because **Podman ignores the healthcheck embedded in the image**"* |

Os volumes já usam `:z` / `:Z` / `:ro,z` — relabel **SELinux**, exigência de Fedora/RHEL. O compose foi escrito prevendo esse ambiente.

### 5.2 O que migra sem trabalho

| Item | Por quê |
| :--- | :--- |
| **Imagens** | OCI é padrão comum. As mesmas imagens do Docker Hub / GHCR rodam em Podman, sem rebuild. |
| **`docker-compose.yml`** | `podman-compose` lê o mesmo arquivo. Não há formato proprietário. |
| **Dados** | O Supabase usa **bind mounts no host** (`./volumes/db/data`, `./volumes/storage`, `./volumes/functions`). Os arquivos ficam no sistema de arquivos, não dentro do engine — nada é exportado nem reimportado. |
| **Healthchecks** | O compose já os declara explicitamente em cada serviço, contornando a limitação do Podman (§5.1). |
| **Portas** | 8000, 3000, 5432 — todas acima de 1024, sem exigência de root. |

### 5.3 O que exige atenção

**1. O volume nomeado `db-config` — único risco real de perda de dados.**

Quase todo o estado é bind mount, mas há uma exceção: `db-config:/etc/postgresql-custom`, descrito no compose como *"Use named volume to persist pgsodium decryption key between restarts"*. Volumes **nomeados** pertencem ao engine e **não** aparecem no host como pasta comum. Perder a chave pgsodium significa perder a legibilidade das colunas cifradas.

A migração exige cópia explícita:

```sh
# 1) localizar o conteúdo no Docker
docker volume inspect <projeto>_db-config

# 2) criar o equivalente no Podman e copiar o conteúdo
podman volume create db-config
podman run --rm -v db-config:/dest \
  -v /var/lib/docker/volumes/<projeto>_db-config/_data:/src:ro \
  alpine sh -c 'cp -a /src/. /dest/'
```

**2. `podman-compose` ≥ 1.6.0.** Exigido pela interpolação aninhada `${A:-${B}}`.

| Origem | Versão |
| :--- | :--- |
| Fedora 43 | **1.5.0** — insuficiente |
| Fedora 44 / 45 / Rawhide | **1.6.0** — OK |
| Upstream (GitHub/PyPI) | **1.6.0** — OK |

**3. Os scripts oficiais chamam `docker` literalmente.** Verificado no `run.sh` da tag `self-hosted/v0.8.6`: `run.sh`, `update.sh`, `setup.sh` e `reset.sh` executam `docker compose` e `docker inspect`. Saídas: instalar **`podman-docker`** (shim `/usr/bin/docker`) ou usar `podman compose` diretamente, abrindo mão das conveniências dos scripts.

**4. Dono dos arquivos em rootless.** Em Podman rootless há mapeamento de UID: um bind mount criado pelo Docker (dono `999:999` para o Postgres) pode ficar inacessível, com o sintoma `data directory has wrong ownership`. Mitigação: `:U` no volume (chown automático) ou `--userns=keep-id`. **Em rootful o problema não existe** — mais um motivo para preferir rootful em servidor.

**5. Redes.** A rede externa `squamata-global` do 790 precisa ser recriada com `podman network create squamata-global` antes de qualquer compose que a declare `external`. Se o engine mudar, todos os composes do host precisam ser religados — não só o do Supabase.

**6. Política de restart.** `restart: unless-stopped` funciona no `podman-compose`, mas o caminho idiomático em Podman é **systemd/Quadlet** (`podman generate systemd` está depreciado). É melhoria, não bloqueio.

### 5.4 Roteiro mínimo, quando quiser migrar

1. Instalar `podman`, `podman-compose ≥ 1.6.0` e `podman-docker`.
2. **Parar o stack Docker** — nunca rodar os dois engines sobre o mesmo `./volumes/`.
3. Copiar o volume nomeado `db-config` (§5.3.1).
4. Rodar `podman compose up -d --wait` no mesmo diretório.
5. Validar: `pg_isready` OK, `psql` conecta, Studio abre, uma leitura de coluna cifrada funciona.
6. Só então desinstalar o Docker.

**Ponto de não-retorno:** após o passo 6, voltar atrás exige refazer o inverso. Enquanto os bind mounts estiverem no mesmo caminho, os dados permanecem íntegros nos dois cenários — é isso que torna a migração de baixo risco.

### 5.5 Veredito

| Critério | Situação |
| :--- | :--- |
| Tecnicamente possível | ✅ Sim — imagens OCI, mesmo compose, dados em bind mount |
| Risco de perda de dados | ⚠️ Baixo, mas com **um ponto único**: o volume `db-config` |
| Esforço | ⚠️ Baixo-médio — ~1 dia incluindo validação |
| Caminho suportado pelo Supabase | ⚠️ Parcial — Docker é o documentado; Podman é acomodado |
| Deve ser feito agora | ❌ **Não.** Docker funciona; migrar agora adiciona risco sem benefício. |

Manter Docker **hoje** é o correto. Migrar depois é viável porque as imagens são OCI e os dados estão no host — não porque o Supabase garanta suporte. A única coisa a não fazer é migrar sem tratar o `db-config`.

## 6. Consumo real da stack

> **Correção (2026-12-04):** a primeira versão deste documento estimava "5–7 GB" para a stack completa e classificava 8 GB como insuficiente. Era conservadorismo sem medição. Cruzando com a especificação oficial do Supabase — que lista **8 GB como *recomendado* justamente para rodar todos os componentes** — e com o footprint típico de cada imagem, os números abaixo são os realistas.

| Componente | Runtime | RAM em repouso | Pico típico |
| :--- | :--- | :--- | :--- |
| PostgreSQL | C | 150 – 400 MB | 1 – 2 GB (com `shared_buffers`) |
| Supavisor (pooler) | Elixir/BEAM | 120 – 200 MB | 250 MB |
| Realtime | Elixir/BEAM | 120 – 200 MB | 300 MB |
| Studio | Node | 200 – 350 MB | 500 MB |
| Storage API | Node | 100 – 180 MB | 250 MB |
| postgres-meta | Node | 80 – 120 MB | 150 MB |
| Edge Runtime | Deno | 40 – 100 MB | 200 MB |
| GoTrue (Auth) | Go | 30 – 60 MB | 100 MB |
| PostgREST | Haskell | 30 – 60 MB | 100 MB |
| imgproxy | Go | 30 – 60 MB | 150 MB |
| Gateway (Envoy) | C++ | 30 – 60 MB | 100 MB |
| **Subtotal containers** | | **≈ 1,0 – 1,8 GB** | **≈ 3 – 4 GB** |
| Fedora Server (base) | — | 250 – 400 MB | 500 MB |
| **Total** | | **≈ 1,3 – 2,2 GB** | **≈ 3,5 – 4,5 GB** |

¹ Estimativas por footprint de imagem, **não medições**. O S0 (§9) substitui esta tabela por números reais.

**Opcionais que ficam de fora:**

| Componente | RAM adicional | Observação |
| :--- | :--- | :--- |
| Vector + Logflare (analytics) | +500 MB – 1 GB | **Não vem no compose padrão.** Só entra com `run.sh config add logs`. Evitar em 8 GB; viável com o upgrade para 16 GB. |

## 7. Dimensionamento no 3010 (8 GB, expansível a 16 GB)

### 7.1 Veredito: sim, cabe — com 8 GB e com folga em 16 GB

| Métrica | 8 GB (atual) | 16 GB (upgrade) |
| :--- | :--- | :--- |
| RAM utilizável | ~7,6 GB | ~15,5 GB |
| Repouso, stack completa | ~1,3 – 2,2 GB (**20–30%**) | mesmo consumo (**10–15%**) |
| Pico sob carga de teste | ~3,5 – 4,5 GB (**50–60%**) | mesmo pico (**25–30%**) |
| Margem livre | **~3,5 GB** (máquina vazia) · **~1–1,5 GB** (com o `mongod` no ar)* | **~11 GB** |
| Analytics (Vector+Logflare) | ❌ melhor manter desligado | ✅ cabe sem discussão |
| Realtime + Edge + imgproxy | ✅ já cabem | ✅ com sobra |

> \* A coluna de 8 GB assume o cenário **coexistente** medido em 2026-12-12 (~2,4 GiB já em uso). Sem o Mongo (após F6), a margem volta a ~3,5 GB. Ver correção abaixo.

**Conclusão:** 8 GB **não é bloqueio** — é o valor recomendado pela doc oficial. O upgrade para 16 GB é **opcional**, e o que ele compra é:

| Ganho | Vale a pena? |
| :--- | :--- |
| Habilidade de ligar analytics sem medo | Só se você realmente quiser Log Explorer |
| `shared_buffers` maior (2–4 GB) para cache do Postgres | Sim, se os testes envolverem volume de dados maior |
| Rodar carga sintética agressiva sem chegar perto do limite | Sim, se quiser testar "e se" com folga |
| Viabilidade da stack | **Não** — 8 GB já basta |

Se os pentes DDR3 de 8 GB estiverem baratos, o upgrade é racional: transforma um ambiente "suficiente" em um ambiente "confortável por anos". Mas **não deve bloquear o S0** — mede-se com 8 GB, e o upgrade entra como melhoria planejada.

> **Correção 2026-12-12 — a máquina NÃO está exclusiva.** A versão anterior afirmava que "o `mongod` continua no 790", mas o [`Architecture.md` §3.3](../../Architecture.md) e a medição de campo mostram o contrário: o **`mongod` é o servidor de dados e roda no próprio 3010** (nativo em `27018`, mais um container `calango-mongo` em `27017`). Portanto, durante toda a migração, Supabase e Mongo **coexistem no 3010**.
>
> Medição de 2026-12-12: **~2,4 GiB já em uso** (Mongo nativo + container + Docker + Cockpit + NFS). Somando o pico da stack Supabase (§6: ~3,5–4,5 GB), chega-se a **~6–7 GB de 7,6 GB** — margem apertada, ao contrário dos "~3,5 GB livres" que a exclusividade sugeria.
>
> Consequências obrigatórias:
> 1. **Remover o Mongo duplicado** (container `27017`) e desligar o que não for essencial no 3010 (Cockpit/NFS) — ver [plano de ação](./3010-plano-de-acao.md).
> 2. Aplicar **`mem_limit`** nos serviços que escalam (Realtime, Studio, Edge) e manter **analytics desligado** (§7.3).
> 3. A medição do S0 deve ser feita **com o Mongo atual no ar** (cenário real), não numa máquina vazia.
>
> A resposta ainda é afirmativa, mas por margem menor: **8 GB comporta a coexistência se enxugado**; **16 GB** é o que devolve conforto.

### 7.2 CPU: atende o recomendado (correção 2026-12-12)

> **Correção:** a versão anterior dizia "o gargalo real é a CPU" assumindo **i3 (2c/4t)**. A medição mostra **Intel Core i5-3470 com 4 núcleos físicos / 4 threads**, que **atende o recomendado** da doc oficial (4 cores). A CPU **deixa de ser o fator limitante declarado**; o limitante real passa a ser a **RAM na coexistência com o `mongod`** (§7.1).

Ainda assim, é um CPU de 3ª geração (DDR3, sem HT), então cargas pesadas continuam mais lentas que em hardware atual. O efeito prático, em ambiente controlado de testes:

| Operação | Impacto |
| :--- | :--- |
| CRUD e consultas simples | Imperceptível |
| `VACUUM` / autovacuum | Mais lento; pode disputar CPU com consultas |
| `pg_dump` / restore | Lento — janela de backup maior |
| Transformação de imagem (imgproxy) | Filas em picos |
| `pgvector` / agregações pesadas | Sensível; evitar consultas paralelas grandes |

Nada disso quebra o ambiente. Apenas significa que **teste de carga realista deve assumir números menores** do que em hardware atual.

### 7.3 Ajustes necessários (não opcionais)

1. **`shared_buffers` moderado:** 1 – 1,5 GB em 8 GB; 2 – 4 GB se fizer o upgrade para 16 GB. Deixar o default de 25% (2 GB em 8 GB) rouba RAM dos outros 10 containers.
2. **`work_mem` baixo:** 4 – 8 MB. Picos de ordenação com `work_mem` alto multiplicam por conexão e derrubam o host.
3. **Poucas conexões diretas:** usar o **Supavisor** para absorver concorrência. `max_connections` alto é armadilha em 8 GB.
4. **Swap ou zram ativo:** rede de segurança contra OOM killer. Fedora usa `zram-generator`; ao menos um swapfile de 2 GB. **Não** confiar em swap como capacidade — só como amortecedor.
5. **Analytics desligado:** §6.
6. **Limite de memória por container:** `mem_limit` nos serviços que escalam (Realtime, Studio, Edge Runtime) evita que um pico derrube o Postgres.
7. **Separar os discos (correção 2026-12-12):** o **data dir do Postgres** (`volumes/db/data`) vai no **SSD root** (`/`, ~388 GB livres) por latência; o **Storage/mídia** (`volumes/storage`) vai no **LV de 916 GB (HDD RAID1)**. O contrário — Postgres em HDD — degrada o P95, e o contrário do storage joga mídia em disco pequeno. Trade-off registrado: o SSD root **não é espelhado**; a mídia em RAID1 **é**.
8. **Contabilizar o `mongod` na RAM:** até a fase F6, a stack Supabase **não roda sozinha** no 3010 (§7.1). Dimensionar e medir com o Mongo no ar; só depois da F6 a máquina fica exclusiva.

### 7.4 O que monitorar depois do S0

| Sinal | Onde ver | Significado |
| :--- | :--- | :--- |
| `si`/`so` em `vmstat` ≠ 0 | `vmstat 1` | Está fazendo swap — reduzir `shared_buffers` ou desligar componentes |
| OOM killer disparando | `dmesg -T \| grep -i oom` | Um container está estourando o limite |
| Load average > 4 de forma sustentada | `uptime` | CPU saturada — os **4 núcleos do i5-3470** são o teto |
| Cache do Postgres baixo (hit ratio < 99%) | `pg_stat_database` | `shared_buffers` pequeno para a carga |

## 8. Backup e restore

Muda o procedimento atual (backup de banco Mongo → dump Postgres com stack correlata):

- **Lógico:** `pg_dump` diário por banco, comprimido, retido fora do host.
- **Físico / PITR:** via `pg_basebackup` + WAL archiving, se houver requisito de recuperação point-in-time.
- **Storage:** o bucket de arquivos precisa entrar no mesmo plano — backup de banco sem os arquivos é backup incompleto.
- **Restore testado** é parte do gate S5. Backup não testado não conta como backup.

## 9. Checklist S0 — medição antes de decidir o resto

Executar **no 3010**, antes de qualquer migração de código. Preencher e anexar o resultado à ADR 006.

- [x] `free -h` — **7,6 GiB** total, **~2,4 GiB em uso** (medido 2026-12-12; coexistência com Mongo).
- [x] `nproc` / `lscpu` — **Intel Core i5-3470, 4 núcleos / 4 threads, 3,2 GHz** (medido 2026-12-12).
- [x] `df -h /` — **388 GB livres** em `/` (alvo ≥ 40 GB cumprido).
- [ ] Confirmar o **máximo de RAM suportado** pelo modelo: `dmidecode -t memory` (esperado: 2 slots, 16 GB com 2×8 GB). **Pendente — exige root.**
- [x] Disco: `/` em **SSD** (Crucial BX500, `rotational=0`); volume de dados em **HDD RAID1** (2×1 TB WD, `rotational=1`). Split recomendado em §7.3 item 7.
- [x] `docker --version` e `docker compose version` — **Docker 29.4.0 / Compose v5.1.3**.
- [ ] Subir a **stack completa** (compose padrão, sem analytics) **com o Mongo atual no ar** e medir consumo ocioso e sob carga sintética (`docker stats`).
- [ ] Comparar o medido com a tabela de §6 e registrar a diferença.
- [x] Medir latência de rede 790 → 3010 — **0,39 ms** na LAN `192.168.0.128 → 192.168.0.129` (alvo < 1 ms cumprido).
- [ ] Confirmar que o firewall do 3010 expõe 5432/8000 **apenas** para a LAN. **Pendente — exige root; hoje o Mongo está em `0.0.0.0`.**
- [x] zram ativo (**7,6 GB**); `shared_buffers`/`work_mem` a definir na instalação (§7.3 itens 1–2).

> **Fora do S0:** os itens de Podman (`podman-compose ≥ 1.6.0`, rootful vs rootless, shim `podman-docker`) só entram em jogo **se e quando** houver migração de engine. Não bloqueiam este gate.

## 10. Custos que continuam existindo

"A licença é grátis" não significa "custo zero". Os custos reais migram para:

| Custo | Natureza |
| :--- | :--- |
| **Hardware / energia** | O 3010 fica ligado 24/7. Consumo contínuo. |
| **Disco** | Crescimento do Postgres + storage de arquivos + backups. |
| **Tempo de operação** | Atualizações do Supabase são versionadas (`.supabase-version`, `run.sh`) e arrastam Postgres + GoTrue + PostgREST juntos. Não é um `pull` inocente. |
| **Tempo de migração** | Fases F0–F6 da ADR 006. É o maior custo do projeto. |
| **Backup** | Um destino fora do host, se o dado importa. |
| **Risco** | Postgres é SPOF como o `mongod` era. A tabela de camadas do [Architecture.md §1.1](../../Architecture.md) continua válida; muda quem é o serviço de plataforma. |

## 11. Ordem de operação (revisada)

Enquanto a migração estiver em curso, convivem dois bancos. A ordem passa a ser:

```
Subir:    3010 (Postgres/Supabase) → 790: squamata-login → demais serviços
Derrubar: 790: demais serviços → squamata-login → 3010 (Postgres/Supabase)
```

Após a F4 (GoTrue no lugar do Squamata-Login), o emissor de identidade passa a viver no **3010**, junto com o banco — o que **elimina** uma máquina da cadeia de subida, mas concentra plataforma e dados no mesmo host. Essa concentração é um risco novo e deve ser registrada na aceitação do ADR 006.

## 12. Quando revisar

1. Se o S0 medir consumo bem acima do previsto em §6 (> 6 GB em repouso) — investigar antes de assumir falta de RAM. Se realmente faltar, há **caminho de upgrade barato**: 16 GB com 2×8 GB DDR3 (§4.1), desde que validado no BIOS.
2. Se os testes passarem a exigir analytics, `shared_buffers` maior ou carga agressiva — o upgrade de 16 GB vira prioridade (§7.1).
2. Se algum serviço exigir Realtime ou Edge Runtime — decidir entre habilitar (e refazer o dimensionamento) ou implementar a função no backend.
3. Se o volume de dados ou de arquivos tornar backup no 3010 inviável.
4. Se a F4 for concluída — revisar a ordem de subida e a concentração de SPOFs no 3010.
5. Se a migração para Podman for desejada no futuro — reavaliar o ponto único de risco (`db-config`) e o suporte do Supabase na versão vigente (§5).

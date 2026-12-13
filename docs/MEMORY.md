# MEMORY — Calango-docs

> Registro consolidado das iniciativas concluídas (ver [`docs/spec/ai-rules.md`](./spec/ai-rules.md) §4). Uma entrada por plano/entrega — o processo, não a cronologia.

## 2026-12-12 — Correção de hardware do 3010 + plano de ação

**Iniciativa:** preparar o servidor de dados (Optiplex 3010 / `calango-inc-server-db`) para o Supabase self-hosted — gate **S0** da [ADR 006](./ADRs/006-adocao-do-supabase.md).

**O que mudou**
- [`docs/infra/supabase-home-lab.md`](./infra/supabase-home-lab.md): §3 e §4.1 corrigidas com hardware medido; §7.1 e §7.2 reescritas (máquina **não** exclusiva; CPU atende o recomendado); §7.3 ganha split de discos e contabilização do Mongo; checklist S0 (§9) marcado com o que já foi medido.
- [`docs/infra/3010-plano-de-acao.md`](./infra/3010-plano-de-acao.md): **novo** — firewall/exposição, rede cross-host, remoção do Mongo duplicado, preparação do Supabase (SSD/HDD, `mem_limit`) e backup.
- `README.md`: inclui o plano de ação e corrige links do `spec-template.md`.

**Fatos medidos (2026-12-12)**
- CPU **Intel Core i5-3470 (4c/4t)** · 7,6 GiB RAM · root em **SSD** 480 GB (388 GB livres) · dados/mídia em **HDD RAID1** 916 GB · LAN `192.168.0.129` → `192.168.0.128` = **0,39 ms**.
- `mongod` **nativo em 27018 está em uso** (conexões do 790); container `calango-mongo` em **27017 ocioso** (volume ~2 GB).
- NFS export com `no_root_squash`; Mongo em `0.0.0.0`; firewall **não verificável sem root**.

**Armadilhas**
- A doc afirmava **i3 (2c/4t)** e máquina **exclusiva** — ambas incorretas. O `mongod` roda no próprio 3010 e **coexiste** com o Supabase até a fase F6.
- **Docker fura o firewalld** ao publicar portas — no compose do Supabase, amarrar `5432`/`8000` ao IP de LAN, nunca `0.0.0.0`.

**Pendências**
- Execução do [plano de ação](./infra/3010-plano-de-acao.md) — iniciada em 2026-12-12 (ver entrada abaixo).
- `dmidecode -t memory` → **máximo 8 GB** (sem upgrade para 16 GB); falta só a medição do S0 com a stack no ar.

## 2026-12-12 — Endurecimento do 3010 (execução)

**Iniciativa:** executar a fase de preparação/endurecimento do [plano do 3010](./infra/3010-plano-de-acao.md) antes da instalação do Supabase.

**O que foi feito**
- **Mongo duplicado (27017) removido:** backup dos volumes em `~/backups/`; container `calango-mongo` apagado; volumes preservados; produção em `27018` intacta.
- **Firewall (FedoraServer/enp2s0):** regras amplas substituídas por **rich rules restritas a `192.168.0.0/24` (IPv4)** para `27018`, `ssh`, `cockpit`, `nfs`, `mountd`, `rpc-bind`; target `default`; **IPv6 público fechado**; Tailscale preservado (20 conexões `ESTAB` em 27018 validadas).
- **`dmidecode`:** `Maximum Capacity: 8 GB` (2×4 GB DDR3-1333) — doc corrigida (§4.1/§7.1/§7.3/§12).

**Armadilhas**
- `dmidecode` **desmentiu** o upgrade para 16 GB; a máquina fica em 8 GB e o dimensionamento depende de `mem_limit` + analytics off.
- Alterar o NFS (`root_squash`) sem validar o MinIO do 790 pode derrubar o upload — ficou como pendência coordenada.

**Pendências**
- NFS `root_squash` (coordenar com 790); `bindIp` do `mongod`; SSH key-only; avaliar desligar Cockpit; remover volumes 27017 após validação.

## 2026-12-12 — Instalação do Supabase self-hosted no 3010

**Iniciativa:** subir a stack Supabase no 3010 (gate S0 da ADR 006), conforme [runbook](./infra/supabase-instalacao.md).

**O que foi feito**
- Compose oficial **`self-hosted/v0.8.6`** em `~/supabase` (SSD), com **override**: portas amarradas à LAN (`192.168.0.129:8000/5432/6543`), `mem_limit` por serviço, tuning do Postgres (`shared_buffers=1GB`, `work_mem=8MB`) e **MinIO (S3) no LV RAID1** (`/mnt/dados/minio_data/supabase-storage/minio`).
- Segredos gerados (`generate-keys.sh` + `add-new-auth-keys.sh`; chaves assimétricas), URLs de LAN, bucket `calango-storage`.
- Firewall: rich rules de `8000/5432/6543` para `192.168.0.0/24`.

**Validação (real)**
- Todos os serviços `healthy`; portas só na LAN (nada em `0.0.0.0`/Tailscale).
- `storage/v1/status` 200; `auth/v1/health` 200 (com apikey); REST com `service_role` 200 e anon 403 na raiz (por design, RBAC do Envoy), mas anon lê tabela com grant (`[{"id":1}]`); Storage upload/download 200 e objeto **físico no HDD**.
- Repouso: ~1,3 GiB na stack, 3,9 GiB disponíveis, sem OOM.

**Armadilhas**
- O `/rest/v1/` (raiz/OpenAPI) responde **403 `RBAC: access denied`** para anon/publishable por design do `api-gw` (Envoy); valide REST por tabela, não pela raiz.
- Supavisor publica **5432 e 6543** — as duas precisam ir para a LAN/firewall.
- MinIO Chainguard grava em `.../calango-storage/<STORAGE_TENANT_ID>/<bucket>/...` (tenant prefixo).
- Docker publica porta mesmo com firewalld — por isso o bind no IP de LAN.

**Pendências**
- Medir **S0 sob carga** (repouso folgado; pico com `mongod` é o risco).
- TLS/domínio; migração identidade (F4) e storage (F2/S3); RLS; NFS `root_squash`.

## 2026-12-12 — Medição de carga (S0) + achado de RAID1 degradada

**Iniciativa:** medir a carga do 3010 e registrar achados + plano de reparo.

**Medido**
- CPU i5-3470 (4c/4t): estressada a **100%** com 4 workers; memória estável; PSI memória **0,00%**.
- RAM: ~3,7–3,8 GiB usados / **~3,9 GiB disponíveis** (inclui `opencode` ~730 MiB).
- Stack Supabase repouso ~**1,48 GiB**. SSD root ~**204/262 MB/s**; HDD RAID1 degradada ~**22/74 MB/s**.
- Postgres: insert 300k linhas **1,71 s**; count 41 ms; DB 146→167 MiB.
- **PSI io ~9–10%** mesmo em repouso.

**Achado crítico**
- `sda` falhou em **dez/08** (`DID_BAD_TARGET`); RAID1 `vg_storage/lv_minio` **degradada** (rodando só no `sdb`, **SMR**). Storage/MinIO do Supabase **sem redundância**.
- Plano: [`docs/infra/3010-raid-reparo.md`](./infra/3010-raid-reparo.md) (4 etapas). Backup off-host é pré-requisito.

**Feito agora**
- Snapshot local consistente em `~/backups/supabase_2026-12-12_1946/` (pg/minio/config + `SHA256SUMS`), no **SSD root** (device diferente do HDD degradado).
- **Off-host pendente:** o 790 nega SSH (sem credencial) e o NFS do 790 exige root para montar.

**Decisões (2026-12-12)**
- Reparo físico **adiado** — RAID degradada + backup off-host como rede de segurança.
- Off-host via **NFS para o 790** (`/mnt/nfs_790`), com `supabase_config.tgz` **cifrado (gpg AES256)**. Procedimento de planejamento em [`3010-raid-reparo.md`](./infra/3010-raid-reparo.md) (§0 / Etapa 1).

**Pendências**
- Executar o off-host ao retomar (mount NFS + gpg + rsync); agendar backup diário depois.
- Trocar/reintegrar `sda`, rebuild da RAID1 e diagnóstico de cabo/SMART (runbook).

## 2026-12-12 — ADR 007: backend (BFF) com Supabase

**Iniciativa:** documentar onde fica o backend da aplicação com o Supabase self-hosted.

**Decisão ([ADR 007](./ADRs/007-backend-bff-com-supabase.md), Proposto):**
- **BFF Express permanece no 790**; a **plataforma** Supabase (Postgres/GoTrue/PostgREST/Storage/Realtime/Edge/Studio/Supavisor) fica no **3010**.
- Server-side via Supavisor (`5432/6543`, role por app; tenant no **middleware**); browser→PostgREST/**RLS** de forma incremental; login **GoTrue**; mídia **Storage**.
- `squamata-login`→GoTrue (F4), `squamata-upload`→Storage (F2); `gateway`/`cep`/`whatsapp`/`headless` **permanecem**.

**Docs:** novo ADR 007; `Architecture.md` ganhou §4.5 e nota de GoTrue em §4.2; README atualizado.

**Pendências:** role dedicada por app, CORS/URLs, fases F1/F2/F4 do ADR 006.

# Runbook — Instalação do Supabase self-hosted no 3010

- **Status:** **Instalado em 2026-12-12** — perfil completo, LAN HTTP, Storage S3/MinIO. Gate **S0** medido em repouso (medir sob carga pendente). Ver §10.
- **Data:** 2026-12-12
- **Host:** Optiplex 3010 `calango-inc-server-db` · LAN `192.168.0.129` · 8 GB (sem upgrade)
- **Base:** compose oficial **`self-hosted/v0.8.6`** (`api-gw`/Envoy, Supavisor, Storage v1, Postgres 17)
- **Relacionado:** [3010-plano-de-acao.md](./3010-plano-de-acao.md), [supabase-home-lab.md](./supabase-home-lab.md)

## 1. Decisões desta instalação

| Tema | Decisão |
| :--- | :--- |
| Perfil | **Completo** (Studio, Auth, REST, Realtime, Storage, imgproxy, Meta, Functions, Supavisor, DB, MinIO) |
| Exposição | **HTTP na LAN** — `http://192.168.0.129:8000`; TLS/domínio em etapa futura |
| Storage | **Backend S3 via MinIO** (override oficial `docker-compose.s3.yml`) |
| Postgres | Data dir no **SSD root**; exposto via **Supavisor** em `5432` |
| MinIO (objetos) | Data dir no **LV RAID1** (`/mnt/dados/...`), subdir dedicado |
| Analytics | **Desligado** (sem Vector/Logflare) |

> ⚠️ **Perfil completo em 8 GB com o `mongod` coexistindo é o cenário mais apertado.** Exige `mem_limit` e medição do S0. Se houver OOM, cair para o perfil reduzido (sem Realtime/Edge/imgproxy) — desvio documentado.

## 2. Layout

```
/home/calango-inc-server-db/supabase/     # projeto no SSD root (≈415 GB livres)
├── docker-compose.yml                    # base v0.8.6 (pinada)
├── docker-compose.s3.yml                 # override oficial MinIO
├── docker-compose.override.yml           # ports LAN + mem_limit + tuning do DB + volume do MinIO
├── .env                                  # segredos (NUNCA commitar)
└── volumes/db/data                       # PGDATA -> SSD
/mnt/dados/minio_data/supabase-storage/minio   # objetos (MinIO) -> HDD RAID1
```

> Projeto em `$HOME` porque `/srv` é `root` e o sudo escopado não permite `mkdir`. Fica no SSD root (bom para o Postgres).

## 3. Pré-requisitos (verificados)

- Docker 29.4.0 + Compose v5.1.3 · `git` 2.56 · `openssl` 3.5 · `jq` 1.8.1 · `curl`.
- SSD root com ≥ 40 GB livres (há ~415 GB).
- `sudo` escopado com `firewall-cmd` (para abrir 5432/8000 na LAN).
- Portas 5432/8000 livres (hoje sim).

## 4. Passo a passo

### 4.1 Obter o compose pinado
```bash
git clone --depth 1 --branch self-hosted/v0.8.6 --filter=blob:none --sparse \
  https://github.com/supabase/supabase ~/sb-src
cd ~/sb-src && git sparse-checkout set docker
mkdir -p ~/supabase && cp -rf ~/sb-src/docker/. ~/supabase/
cd ~/supabase && cp .env.example .env
printf 'ref=self-hosted/v0.8.6\n' > .supabase-version
```

### 4.2 Segredos
```bash
cd ~/supabase
sh utils/generate-keys.sh --update-env         # senhas + JWT simétrico
sh utils/add-new-auth-keys.sh --update-env     # chaves assimétricas / API keys
rm -f .env.old                                  # contém segredos; não versionar
```

### 4.3 `.env` — ajustes obrigatórios
Editar `~/supabase/.env`:
```dotenv
# URL/Exposição (LAN)
SUPABASE_PUBLIC_URL=http://192.168.0.129:8000
API_EXTERNAL_URL=http://192.168.0.129:8000/auth/v1
SITE_URL=http://192.168.0.129:8000
POSTGRES_PORT=5432
POSTGRES_HOST=db
POSTGRES_DB=postgres

# Studio (basic auth) — mínimo 1 letra, nunca default
DASHBOARD_USERNAME=calango
DASHBOARD_PASSWORD=<gerar forte>

# Storage via S3/MinIO
GLOBAL_S3_BUCKET=calango-storage
REGION=us-east-1
MINIO_ROOT_USER=<gerar>
MINIO_ROOT_PASSWORD=<gerar, >=8>
STORAGE_TENANT_ID=stub

# Overrides do compose (base + s3 + nosso)
COMPOSE_FILE=docker-compose.yml:docker-compose.s3.yml:docker-compose.override.yml
```
> `.env` nunca vai para git; o `supabase/` fica fora de repositório (ou com `.gitignore` cobrindo `.env`, `volumes/`).

### 4.4 `docker-compose.override.yml`
```yaml
services:
  api-gw:
    ports: !override
      - "192.168.0.129:8000:8000"

  supavisor:
    ports: !override
      - "192.168.0.129:5432:5432"   # Supavisor (session/direct)
      - "192.168.0.129:6543:6543"   # Supavisor (transaction pooler)

  db:
    command:
      - postgres
      - -c
      - config_file=/etc/postgresql/postgresql.conf
      - -c
      - log_min_messages=fatal
      - -c
      - shared_buffers=1024MB
      - -c
      - work_mem=8MB
      - -c
      - effective_cache_size=2560MB
      - -c
      - max_connections=100
    mem_limit: 1792m

  # limites (Completo + MinIO; ajustar após S0)
  supavisor: { mem_limit: 256m }
  api-gw:    { mem_limit: 192m }
  auth:      { mem_limit: 192m }
  rest:      { mem_limit: 192m }
  realtime:  { mem_limit: 384m }
  storage:   { mem_limit: 256m }
  imgproxy:  { mem_limit: 192m }
  meta:      { mem_limit: 192m }
  functions: { mem_limit: 384m }
  studio:    { mem_limit: 384m }
  minio:     { mem_limit: 384m }

volumes:
  # redireciona o volume do MinIO (definido em docker-compose.s3.yml) para o HDD RAID1
  minio-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /mnt/dados/minio_data/supabase-storage/minio
```
> Soma dos limites ≈ **4,7 GB**. Com o `mongod` (~2,4 GB) e o SO, fica no limite dos 7,6 GB **em pico** — o S0 mede e ajusta. Idle é bem menor.

Preparar o diretório do MinIO (montagem do LV é 777):
```bash
mkdir -p /mnt/dados/minio_data/supabase-storage/minio
```

### 4.5 Firewall (defesa em profundidade)
O bind já é no IP de LAN, mas registramos as rich rules:
```bash
sudo firewall-cmd --permanent --zone=FedoraServer \
  --add-rich-rule='rule family="ipv4" source address="192.168.0.0/24" port port="8000" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=FedoraServer \
  --add-rich-rule='rule family="ipv4" source address="192.168.0.0/24" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=FedoraServer \
  --add-rich-rule='rule family="ipv4" source address="192.168.0.0/24" port port="6543" protocol="tcp" accept'
sudo firewall-cmd --reload
```

### 4.6 Subir
```bash
cd ~/supabase
docker compose pull          # baixa as imagens do v0.8.6 (+ minio/chainguard)
docker compose up -d --wait
docker compose ps
sh run.sh secrets            # confere credenciais geradas (sem imprimir em logs de PR)
```

### 4.7 S0 — medir (com o `mongod` no ar)
```bash
docker stats --no-stream
free -h
docker compose exec -T db psql -U postgres -c 'show shared_buffers; show work_mem;'
vmstat 1 5
dmesg -T | grep -i oom | tail
```
Registrar o medido em [supabase-home-lab.md](./supabase-home-lab.md) §6/§9 e na ADR 006.

## 5. Acesso
- Studio/API: `http://192.168.0.129:8000` (basic auth do Studio).
- REST: `.../rest/v1/` · Auth: `.../auth/v1/` · Storage: `.../storage/v1/`.
- Postgres (pooler Supavisor): `192.168.0.129:5432` (session/direct) e `:6543` (transaction pooler) — somente LAN.
- MinIO: **sem porta publicada** (só rede interna do compose; `9000/9001` comentados no override oficial).

## 6. Backup (desde o dia 1)
```bash
# lógico do Postgres
docker compose exec -T db pg_dumpall -U postgres | gzip > ~/backups/supabase_$(date +%F).sql.gz
# objetos (MinIO no HDD) — snapshot frio ou mc mirror
docker compose stop minio
tar czf ~/backups/minio_$(date +%F).tgz -C /mnt/dados/minio_data/supabase-storage minio
docker compose start minio
```
> Backup no mesmo disco não protege contra falha de disco — manter cópia **fora do host**.

## 7. Riscos e mitigação

| Risco | Mitigação |
| :--- | :--- |
| **RAM** (Completo + Mongo em 8 GB) | `mem_limit` + S0; se OOM, perfil reduzido |
| **MinIO via Chainguard** (imagens OSS descontinuadas) | Validar healthcheck; alternativa oficial **RustFS** (`docker-compose.rustfs.yml`) |
| **HDD para objetos** | OK para mídia; Postgres fica no SSD |
| **NFS exporta `/mnt/dados/minio_data` ao 790** | o subdir `supabase-storage` fica visível via NFS — restringir exports depois (§2 do plano) |
| **Docker fura o firewalld** | portas publicadas **amarradas ao IP de LAN** |
| **Segredos** | só no `.env`; nunca commitar; não imprimir em PR/log |

## 8. Rollback
```bash
cd ~/supabase && docker compose down      # para sem apagar dados
```
Dados persistem em `volumes/db/data` (SSD) e `/mnt/dados/minio_data/supabase-storage/minio` (HDD). Para zerar tudo: `docker compose down -v` **após** backup.

## 9. Pendências / próximo depois da instalação
- TLS/HTTPS (Cloudflare Tunnel ou Caddy) e domínio.
- Migrar `squamata-login` → GoTrue (fase F4) e storage `squamata-upload`/MinIO → Storage (fase F2/S3).
- RLS multi-tenant (`app_slug`/`tenant_id`) — spikes S1/S2.
- Restringir o NFS export do LV e avaliar `root_squash` (coordenar com 790).

## 10. Registro de execução — 2026-12-12

Instalado e validado no host. Perfil **completo**, **LAN HTTP**, **Storage S3/MinIO**.

### 10.1 Estado
- Projeto em `~/supabase` (SSD root), compose `self-hosted/v0.8.6`; `COMPOSE_FILE=base:s3:override`.
- Imagens: `supabase/postgres:17.6.1.136`, `supavisor:2.10.2`, `gotrue:v2.199.0`, `postgrest:v14.18`, `storage-api:v1.98.7`, `realtime:v2.177.1`, `studio:2026.11.30`, `edge-runtime:v1.79.2`, `envoy:v1.39.6`, `cgr.dev/chainguard/minio`.
- **Todos os serviços `healthy`** (o `minio-createbucket` sai com 0 após criar o bucket).

### 10.2 Exposição (só LAN)
`ss -tlnp`: `192.168.0.129:8000`, `:5432` e `:6543` — **nada em `0.0.0.0`/Tailscale**. Firewall com rich rules `192.168.0.0/24` para as três portas.

### 10.3 Validação funcional (evidência real)
- `GET /storage/v1/status` → **200**.
- `GET /auth/v1/health` com `apikey` (anon legado e publishable) → **200**.
- `GET /rest/v1/` (raiz) com `service_role`/`secret` → **200**; com `anon`/publishable → **403** (esperado: o Envoy restringe o OpenAPI raiz à service role — corpo `RBAC: access denied`).
- Tabela de teste + `grant select to anon` → `GET /rest/v1/_hc` com anon → **`[{"id":1}]`** (REST anon funciona quando há privilégio; tabela removida depois).
- Storage S3: create bucket → upload → **200**; objeto gravado **fisicamente** em `/mnt/dados/minio_data/supabase-storage/minio/calango-storage/stub/<bucket>/.../xl.meta`; download retorna o conteúdo. (objetos de teste removidos)

### 10.4 Postgres / S0 (repouso)
- `shared_buffers=1GB`, `work_mem=8MB`, `max_connections=100`.
- `docker stats`: soma ≈ **1,3 GiB** (db ~136 MiB, studio ~267 MiB, realtime ~208 MiB, pooler ~185 MiB, storage ~114 MiB, demais < 150 MiB).
- `free -h`: **3,7 GiB usados / 3,9 GiB disponíveis**; zram ~278 MiB. **Sem OOM.**

> Falta medir **sob carga sintética** para fechar o S0 — o repouso está confortável; o pico com o `mongod` coexistindo é o ponto de atenção.

### 10.5 Pendências
- TLS/domínio; migração de identidade (F4) e storage (F2/S3); RLS multi-tenant; NFS `root_squash` (coordenar com 790).

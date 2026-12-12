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
- **Próximo passo: instalação do Supabase** (stack ainda não instalada).

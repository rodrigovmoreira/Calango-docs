# Plano de Ação — Servidor 3010 (`calango-inc-server-db`)

- **Status:** Ativo — pré-requisito operacional do gate **S0** da [ADR 006](../ADRs/006-adocao-do-supabase.md) e complemento de [supabase-home-lab.md](./supabase-home-lab.md)
- **Data:** 2026-12-12
- **Escopo:** Endurecimento e preparação do Optiplex 3010 (servidor de dados) para receber a stack Supabase com segurança, controle e sem desperdício de recursos.
- **Host:** `calango-inc-server-db` · LAN `192.168.0.129` · Tailscale `100.109.126.67`
- **Relacionado:** [Architecture.md §1.1 e §3](../../Architecture.md), [constitution.md](../../constitution.md) §4 (exposição/segredos) e §5 (observabilidade)
- **Execução:** 2026-12-12 — endurecimento iniciado (§2 firewall e §4 Mongo duplicado **executados**; ver [§11](#11-registro-de-execução--2026-12-12-endurecimento)).

> **Regra que guia todo este plano:** o 3010 guardará dados de vários sistemas. Nenhuma porta de banco/gateway pode ficar exposta — o acesso é só pela LAN (dados) ou Tailscale (administração), nunca aberto na internet. Ver [constitution.md §4](../../constitution.md) e [supabase-home-lab.md §3.2](./supabase-home-lab.md).

---

## 1. Estado atual medido (2026-12-12)

| Item | Observado |
| :--- | :--- |
| CPU / RAM | Intel i5-3470 (4c/4t) · 7,6 GiB · ~2,4 GiB em uso |
| Root | SSD Crucial BX500 480 GB (`/`, xfs, ~388 GB livres) |
| Dados/mídia | LVM RAID1 916 GB em 2× HDD (`/mnt/dados/minio_data`, ~870 GB livres) |
| Docker | 29.4.0 + Compose v5.1.3 |
| MongoDB **nativo** (`mongod.service`) | `27018`, `bindIp 0.0.0.0`, `dbPath /var/lib/mongo` — **em uso** |
| MongoDB **container** (`calango-mongo`) | `27017`, `restart: unless-stopped`, volumes `calango_db_data` (~2,0 GB) + configdb anônimo — **sem conexões ativas** |
| Conexões ativas em 27018 | **de `100.111.240.89` (appserver/790) via Tailscale** |
| NFS export | `/mnt/dados/minio_data` → `100.111.240.89(rw,sync,no_subtree_check,no_root_squash)` |
| Serviços extras | Cockpit (9090) ativo · NFS server (111/2049/20048) ativo |
| Portas em `0.0.0.0` | 22, 27017, 27018, 111, 2049, 20048, 9090, (5355/45411/52113) |
| Firewall | **não verificável sem root** — estado desconhecido |
| Swap | zram 7,6 GB ativo |

### 1.1 Evidências que sustentam as ações

- **Dados de produção estão no Mongo nativo (27018):** há conexões `ESTAB` vindas do appserver `100.111.240.89` em `27018`.
- **O container `calango-mongo` (27017) está ocioso:** nenhuma conexão `ESTAB` em 27017 na medição; é o candidato natural à remoção (§4).
- **Tudo cross-host hoje trafega por Tailscale, não pela LAN:** conexões Mongo e export NFS usam `100.x`. Isso diverge de [supabase-home-lab.md §3.1](./supabase-home-lab.md) (que prevê LAN). Precisa de decisão e padronização (§3).
- **`no_root_squash` no export NFS** dá ao cliente root efetivo sobre o diretório exportado — risco a eliminar (§2).

---

## 2. Exposição e firewall

**Prioridade:** P1 (segurança). **Exige root.** Executar em janela combinada — mexer no firewall pode derrubar sessão SSH se feito errado.

### 2.1 Problema

- MongoDB (27017 e 27018) escutando em **`0.0.0.0`**.
- O container `calango-mongo` publica 27017 via Docker — **portas publicadas pelo Docker furam o firewalld** (o daemon insere regras próprias no nftables, fora do controle das zonas do firewalld).
- NFS com **`no_root_squash`** e Cockpit (9090) expostos sem restrição confirmada.

### 2.2 Ações

1. **Levantar o estado real do firewall (root):**
   ```bash
   sudo firewall-cmd --get-active-zones
   sudo firewall-cmd --list-all-zones
   sudo nft list ruleset | grep -iE '2701[78]|2049|5432|8000|9090'
   ```

2. **Política de zonas:** LAN `192.168.0.0/24` = confiável só para as portas necessárias; resto `drop`.
   ```bash
   # LAN confiável (dados)
   sudo firewall-cmd --permanent --zone=trusted --add-source=192.168.0.0/24
   # SSH apenas por LAN + Tailscale (nunca público)
   sudo firewall-cmd --permanent --zone=public --remove-service=ssh
   sudo firewall-cmd --permanent --zone=trusted --add-service=ssh
   sudo firewall-cmd --permanent --zone=trusted --add-service=cockpit   # ou remover, ver item 4
   sudo firewall-cmd --reload
   ```

3. **Mongo nativo (27018) só na LAN/Tailscale:** em `/etc/mongod.conf`, restringir `bindIp` a loopback + LAN (+ Tailscale, se mantiver o modelo de §3):
   ```yaml
   net:
     port: 27018
     bindIp: 127.0.0.1,192.168.0.129   # + 100.109.126.67 se o tráfego continuar por Tailscale
   ```
   ```bash
   sudo systemctl restart mongod
   ```
   > Coordenar com o 790: ao restringir o bind, a URI dos apps precisa apontar para um IP permitido.

4. **Cockpit:** se não for usado 24/7, desligar para poupar RAM e reduzir superfície:
   ```bash
   sudo systemctl disable --now cockpit.socket
   ```
   Se precisar, mantê-lo **só** na zona `trusted` (item 2).

5. **NFS — endurecer o export:** trocar `no_root_squash` por `root_squash` e restringir à LAN:
   ```
   # /etc/exports
   /mnt/dados/minio_data  192.168.0.0/24(rw,sync,no_subtree_check,root_squash)
   ```
   ```bash
   sudo exportfs -arv && sudo firewall-cmd --permanent --zone=trusted --add-service=nfs && sudo firewall-cmd --reload
   ```
   > Validar antes que o MinIO do 790 continua escrevendo (ver §5 sobre o reuso do volume).

6. **Regra de ouro para o Supabase (Docker fura firewalld):** no `docker-compose.yml`, **nunca** publicar em `0.0.0.0`. Publicar **amarrado ao IP de LAN**:
   ```yaml
   ports:
     - "192.168.0.129:5432:5432"   # Postgres — só LAN
     - "192.168.0.129:8000:8000"   # API Gateway — só LAN
   ```
   Assim, mesmo com firewalld mal configurado, a porta não aparece na Tailscale nem em outras interfaces.

### 2.3 Validação

```bash
# de fora (outra máquina, ex.: 790): deve FALHAR o que não for permitido
nc -vz 100.109.126.67 5432      # esperado: falha (ou só se Tailscale for o plano de dados)
nc -vz 192.168.0.129 5432       # esperado: sucesso (LAN)
# no 3010: confirmar binds
ss -tlnp | grep -E '2701[78]|5432|8000|2049'
```

### 2.4 Rollback

Reverter as regras com `--remove-*` e `firewall-cmd --reload`; restaurar `/etc/mongod.conf` e `systemctl restart mongod`. Manter sessão SSH aberta durante toda a mudança.

---

## 3. Rede cross-host

**Prioridade:** P1. Definir **um** padrão e aplicá-lo nos dois hosts.

### 3.1 Decisão proposta

| Plano | Rede | Racional |
| :--- | :--- | :--- |
| **Dados** (Mongo, Postgres, Storage, NFS) | **LAN `192.168.0.x`** | Menor latência (0,39 ms vs 0,9 ms), alinhado ao [supabase-home-lab.md §3.1](./supabase-home-lab.md). Só funciona se as duas máquinas estão na mesma LAN. |
| **Administração** (SSH, Cockpit, emergência remota) | **Tailscale `100.x`** | Funciona de qualquer lugar, cifrado; não carrega tráfego de banco. |

> Alternativa aceitável: padronizar **tudo** em Tailscale (já funcionando e cifrado). Se escolhida, precisa ser registrada como decisão (atualização da §3.1 do doc) — o ponto inegociável é **não** usar rede pública/internet para dados.

### 3.2 Ações no 3010 (este servidor)

- `bindIp` do Mongo: incluir `192.168.0.129` (e/ou manter Tailscale conforme decisão) — §2.2 item 3.
- Firewall: liberar `27018`, e depois `5432`/`8000`, para `192.168.0.0/24`.
- NFS export: trocar o alvo de `100.111.240.89` para `192.168.0.0/24` (ou `192.168.0.128`).
- `fstab` local: se houver montagem NFS do 790, apontar para `192.168.0.128` (hoje está via `100.111.240.89` e `/mnt/nfs_790` **desmontado**).

### 3.3 Ações no 790 (appserver — trabalho cross-repo)

- Atualizar `MONGO_URI`/connection strings e `S3_ENDPOINT`/NFS do 790 para o IP de **LAN** do 3010 (`192.168.0.129`).
- Atualizar o `fstab` do 790 para montar `/mnt/dados/minio_data` (NFS) por LAN.
- Se o MinIO roda no 790 lendo o NFS do 3010, validar escrita após o `root_squash`.

### 3.4 Validação

```bash
# do 3010
ping -c3 192.168.0.128        # < 1 ms
# do 790 (após mudança)
mongosh "mongodb://192.168.0.129:27018" --eval 'db.runCommand({ping:1})'
```

---

## 4. Mongo duplicado

**Prioridade:** P2 (recursos). Hoje há **duas** instâncias: nativa (27018, em uso) e container (27017, ocioso). Manter as duas consome RAM e disco (volume de ~2 GB) sem necessidade.

### 4.1 Problema / evidência

- `mongod.service` (nativo) em **27018** com conexões ativas do appserver → **é produção**.
- Container `calango-mongo` em **27017**, `restart: unless-stopped`, volume `calango_db_data` (~2,0 GB), **sem conexões `ESTAB`** na medição.

### 4.2 Ações (na ordem — não pular o backup)

1. **Confirmar que ninguém usa 27017** (no 3010 e no 790):
   ```bash
   ss -tn | grep ':27017' || echo "sem conexoes"
   # no 790: conferir .env dos serviços por ":27017"
   grep -R "27017" /caminho/dos/repos/*/.env 2>/dev/null
   ```
2. **Backup do volume antes de qualquer remoção:**
   ```bash
   docker run --rm -v calango_db_data:/data -v "$PWD":/backup alpine \
     tar czf /backup/calango_db_data_27017_$(date +%F).tgz -C /data .
   ```
3. **Parar e remover o container** (o volume NÃO é removido neste passo):
   ```bash
   docker stop calango-mongo && docker rm calango-mongo
   ```
4. **Validar que a produção (27018) segue saudável** por alguns dias. Só então remover os volumes ociosos:
   ```bash
   docker volume rm calango_db_data 51522f3e4db0f83d13fd87aaacad42275537b1d07c0b597f8cba4f8445a59321
   ```
5. **Se o `mongod` nativo for a única instância**, revisar o `restart`/unit e documentar que o 27017 foi desativado.

### 4.3 Validação

```bash
ss -tlnp | grep -E ':2701[78]'     # só 27018 deve sobrar
free -h                            # RAM usada deve cair
df -h /                            # ~2 GB liberados no SSD root
```

### 4.4 Rollback

Recriar o container com os mesmos volumes/porta a partir do backup: `docker load`/`tar xzf` no volume recriado e `docker run` equivalente. Por isso o backup do item 2 é obrigatório.

---

## 5. Preparação para o Supabase (coexistência)

**Prioridade:** P2. Detalhes de dimensionamento em [supabase-home-lab.md §7](./supabase-home-lab.md).

### 5.1 Discos — separar por tipo

| Uso | Onde | Motivo |
| :--- | :--- | :--- |
| Postgres `volumes/db/data` | **SSD root** (`/srv/supabase/volumes/db`) | latência/P95 |
| Storage/mídia `volumes/storage` | **LV 916 GB** (`/mnt/dados/minio_data`) | volume grande; RAID1 |

> O LV de mídia é **HDD** — ótimo para arquivos, ruim para o data dir do Postgres. O SSD root **não é espelhado** (trade-off aceito).

### 5.2 Reuso do storage atual do MinIO

- O LV `/mnt/dados/minio_data` (3,7 MB usados, bucket `squamata-storage/squamata-headless`) será o `volumes/storage` do Supabase **ou** continuará servindo o MinIO do 790 durante a coexistência.
- **Atenção:** hoje ele é **exportado por NFS** ao 790. Se o Storage do Supabase passar a usá-lo localmente no 3010, definir se o NFS continua (coexistência) e **não** deixar o mesmo diretório com dois donos de escrita conflitantes.
- Ajustar dono/UID do diretório para o usuário do container de Storage.

### 5.3 Memória (coexistência com o Mongo)

- Aplicar `mem_limit` em Realtime, Studio e Edge Runtime.
- `shared_buffers` 1–1,5 GB; `work_mem` 4–8 MB ([§7.3](./supabase-home-lab.md)).
- **Analytics desligado** (sem Vector/Logflare) até eventual upgrade para 16 GB.
- Medir com o Mongo atual no ar (cenário real do S0).

### 5.4 Publicação de portas

- Publicar `5432` e `8000` **amarrados ao IP de LAN** (§2.2 item 6).

---

## 6. Backup e observabilidade

**Prioridade:** P2.

- [ ] Definir destino de backup **fora do host** (o backup no mesmo disco não protege contra falha de disco).
- [ ] Mongo atual: `mongodump` diário; Postgres (após Supabase): `pg_dump` diário + Storage no mesmo plano.
- [ ] Monitorar: `vmstat 1` (swap), `dmesg -T | grep -i oom`, `uptime` (load > 4 = CPU), `docker stats`.
- [ ] Logs rastreáveis com `appSlug`/`tenantId` ([constitution §5](../../constitution.md)).

---

## 7. Ordem de execução sugerida

1. **§2 Firewall + §3 Rede** (mesma janela; root; manter SSH aberto).
2. **§4 Remover Mongo duplicado** (backup → stop → validar → remover volumes).
3. **§5 Preparar discos/dirs e limites de memória** do Supabase.
4. **Subir a stack** e medir o **S0** com o Mongo no ar; registrar em [ADR 006](../ADRs/006-adocao-do-supabase.md).
5. **§6 Backups** antes de qualquer dado real entrar.

---

## 8. Checklist de aceite

- [ ] Firewall ativo; apenas LAN/Tailscale alcançam 27018/5432/8000/2049.
- [ ] NFS sem `no_root_squash`, restrito à LAN; MinIO do 790 validado após mudança.
- [ ] Padrão de rede documentado (LAN para dados, Tailscale para admins) e aplicado nos dois hosts.
- [ ] `calango-mongo` (27017) removido, volume com backup guardado, `27018` saudável.
- [ ] Portas do Supabase publicadas só no IP de LAN.
- [ ] Postgres no SSD, Storage no HDD RAID1; `mem_limit`, `shared_buffers`/`work_mem` definidos.
- [ ] Analytics desligado; medição S0 registrada com o Mongo coexistindo.
- [ ] Cockpit/NFS desnecessários avaliados (desligar o que não for usado).

---

## 9. Riscos e rollback (resumo)

| Ação | Risco | Mitigação |
| :--- | :--- | :--- |
| Mexer no firewall | Perder SSH | Manter sessão aberta; liberar `trusted` para LAN/Tailscale antes de remover `ssh` do `public`; testar em outra sessão |
| Restringir `bindIp` do Mongo | Apps do 790 perdem conexão | Coordenar URI no 790 na mesma janela |
| Remover container 27017 | Perda de dados se ainda em uso | Confirmar sem conexões + **backup do volume** + validar antes de apagar |
| `root_squash` no NFS | MinIO do 790 deixa de escrever | Testar escrita após `exportfs -ra`; reverter pontualmente se necessário |
| Storage local + NFS no mesmo dir | Corrupção por escrita concorrente | Definir um único dono de escrita por fase |

---

## 10. Quando revisar

1. Após concluir o S0 e registrar a medição real na ADR 006.
2. Se o padrão de rede mudar (LAN ⇄ Tailscale) — atualizar este plano e [supabase-home-lab.md §3.1](./supabase-home-lab.md).
3. Se o `mongod` nativo for desativado (fase F6) — a máquina passa a ser exclusiva do Supabase; reavaliar `shared_buffers` (sem upgrade de RAM: firmware limita a 8 GB).
4. Se o NFS deixar de ser necessário após a migração do MinIO para o Storage do Supabase.

---

## 11. Registro de execução — 2026-12-12 (endurecimento)

Executado no 3010 nesta data, com evidência verificada em campo.

### 11.1 Concluído

- **§4 — Mongo duplicado (27017) removido.**
  - Backup dos volumes em `~/backups/`: `calango_db_data_27017_2026-12-12.tgz` (162 MB) e `mongo27017_configdb_2026-12-12.tgz` (configdb vazio). Os bancos do container eram só `admin`/`config`/`local` — **sem dados de aplicação**.
  - Container `calango-mongo` **parado e removido**; porta **27017 liberada**. Volumes `calango_db_data` e o configdb anônimo **preservados** para validação.
  - Produção no nativo **27018 intacta** (conexões do 790 mantidas durante toda a operação).
- **§2 — Firewall endurecido** (zona `FedoraServer`, interface `enp2s0`):
  - Removidas as regras amplas (`27018/tcp` e serviços `ssh`, `cockpit`, `nfs`, `mountd`, `rpc-bind`) e recriadas como **rich rules restritas a `192.168.0.0/24` (IPv4)**. Só `dhcpv6-client` permanece como serviço amplo.
  - Target `default` (rejeita o que não casa). **IPv6 público fechado** para esses serviços (a `enp2s0` tem IPv6 global).
  - **Tailscale preservado:** `tailscale0` não está em zona do firewalld, então dados/administração por Tailscale continuam. Validação: **20 conexões `ESTAB` em `27018`** do `100.111.240.89` após o `--reload`.
  - Estado anterior salvo em `~/backups/firewalld_before.txt` (rollback).
- **S0 — RAM:** `dmidecode -t memory` → **`Maximum Capacity: 8 GB`**, 2×4 GB DDR3-1333 (slots ocupados). **Sem upgrade para 16 GB** — registrado em [supabase-home-lab.md §4.1](./supabase-home-lab.md).

### 11.2 Pendências

- **NFS `root_squash`** em `/etc/exports`: **não alterado** (hoje `no_root_squash` para `100.111.240.89`) para não arriscar o MinIO do 790. Fazer em janela com teste de escrita no 790.
- **`bindIp` do `mongod`** segue `0.0.0.0` — contido apenas por firewall. Opcional endurecer para `127.0.0.1,192.168.0.129,100.109.126.67` (atenção à ordem de boot vs `tailscaled`).
- **SSH key-only** (desabilitar `PasswordAuthentication`): exige editar `sshd_config`/`sshd -T` (fora do sudo escopado desta rodada) e a chave do usuário.
- **Cockpit** segue ativo, agora restrito à LAN (9090). Desligar se não for usado (economiza RAM).
- **Remover volumes** `calango_db_data` e configdb após alguns dias de validação em produção.
- **Rede cross-host (§3)** e **NFS/share** dependem de mudança coordenada no 790.

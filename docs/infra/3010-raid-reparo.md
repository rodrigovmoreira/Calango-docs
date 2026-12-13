# Runbook — Reparo da RAID1 do 3010 (`vg_storage/lv_minio`)

- **Status:** **Planejamento** — reparo físico **adiado**; off-host decidido (NFS p/ o 790 + config cifrado). RAID1 segue **degradada** até a execução.
- **Data:** 2026-12-12 · **Severidade:** alta (sem redundância no Storage)
- **Host:** Optiplex 3010 `calango-inc-server-db` (LAN `192.168.0.129`)
- **Relacionado:** [supabase-home-lab.md §4.2](./supabase-home-lab.md#42-achado-crítico-2026-12-12--raid1-degradada), [supabase-instalacao.md](./supabase-instalacao.md)
- **Exige:** acesso físico + `sudo` pleno (o `sudoers` escopado não cobre `lvm`/`smartctl`/`mount`)

## 0. Decisão atual (2026-12-12)

- **Reparo físico: ADIADO.** A RAID1 segue **degradada** (só `sdb`), sem redundância, até uma janela física.
- **Rede de segurança:** backup **off-host** — cópia do snapshot para o **790 via NFS** (`/mnt/nfs_790`), com o **config (`.env`) cifrado** (`gpg` AES256, passphrase sob custódia do operador).
- **Estado:** documentado como **planejamento**. Execução pendente de: (1) `sudo mount /mnt/nfs_790` no 3010; (2) `gpg --symmetric` do `supabase_config.tgz`; (3) `rsync` + conferência de checksums.
- **Enquanto isso:** monitorar o SMART do `sdb` e manter o snapshot no SSD root.

## 1. Contexto (evidência)

- `dez/08 00:14` — kernel: `I/O error, dev sda` → `md/raid1: Disk failure on dm-4, disabling device` → **`Operation continuing on 1 devices`**.
- `sda` (WDC WD10JPVX) em **`DID_BAD_TARGET`**; falhas recorrentes a cada ~10 min.
- O LV `vg_storage/lv_minio` (Storage/MinIO do Supabase + NFS do 790) roda **só no `sdb`** → **sem redundância**.
- `sdb` sobrevivente = WDC WD10SPZX (**SMR**): escrita ~22 MB/s, leitura ~74 MB/s; `PSI io` ~9–10%.

> **Nada de `lvconvert --repair` antes da Etapa 1.** Rebuild sem backup off-host em estado degradado arrisca perder o único conjunto de dados.

## 2. Ordem de execução
1. **Backup off-host** (obrigatório).
2. **Substituir/reintegrar o `sda` e reconstruir a RAID1.**
3. **Diagnosticar cabo/energia/SATA + SMART** do disco removido.
4. **Reavaliar desempenho (SMR) e monitorar** após o reparo.

---

## Etapa 1 — Backup off-host (pré-requisito absoluto)

Já existe um snapshot **no próprio host** (SSD root, device diferente do HDD) em `~/backups/supabase_<data>/` (`supabase_pg.sql.gz`, `supabase_minio.tgz`, `supabase_config.tgz`, `SHA256SUMS`). O off-host será uma cópia no **790**, via NFS, com o arquivo de segredos **cifrado**.

**Método decidido: NFS + config cifrado**
```bash
# 1) no 3010 (operador, root): montar o share do 790 (entrada já existe no fstab)
sudo mount /mnt/nfs_790

# 2) cifrar o arquivo que contém segredos (.env) — passphrase sob custódia do operador
cd ~/backups/supabase_<data>
gpg --symmetric --cipher-algo AES256 -o supabase_config.tgz.gpg supabase_config.tgz

# 3) copiar para o 790 SEM o .tgz em claro
rsync -aP --exclude supabase_config.tgz ~/backups/supabase_<data>/ /mnt/nfs_790/backups/3010/

# 4) conferir integridade no destino (arquivos efetivamente copiados)
cd /mnt/nfs_790/backups/3010
sha256sum supabase_pg.sql.gz supabase_minio.tgz supabase_config.tgz.gpg
sync
```
> O NFS do 790 usa o IP do **Tailscale** (`100.111.240.89`, no `fstab`) → tráfego cifrado em trânsito. O `.env` só viaja como `.gpg`; o `supabase_config.tgz` em claro permanece apenas no 3010 (pode ser removido após a cópia).

**Critérios de aceite da Etapa 1**
- Arquivos presentes no 790 em `/mnt/nfs_790/backups/3010/`; checksums conferem.
- `.env` só na forma cifrada (`.gpg`). Ideal: uma segunda cópia (ex.: `calango-inc-appmini` `100.93.109.8`).

> **Como restaurar:** `gunzip < supabase_pg.sql.gz | docker compose exec -T db psql -U postgres`; objetos: `tar xzf supabase_minio.tgz -C /mnt/dados/minio_data/supabase-storage`; config: `gpg -d supabase_config.tgz.gpg | tar xzf - -C ~/supabase`.

---

## Etapa 2 — Substituir/reintegrar o `sda` e reconstruir a RAID1

> **Adiado em 2026-12-12.** Enquanto não houver janela física, a RAID roda **degradada** (só `sdb`) e o backup off-host (Etapa 1) é a rede de segurança. Só execute esta etapa com backup off-host confirmado.

> **Janela de manutenção.** Pare quem escreve no LV: `docker compose stop minio storage` (Supabase) e, se aplicável, pare consumidores do NFS no 790. Desmonte o LV se for trocar o disco fisicamente: `sudo umount /mnt/dados/minio_data`.

### 2.1 Diagnóstico do LVM
```bash
sudo lvs -a -o name,lv_attr,devices,sync_percent vg_storage
sudo pvs -o pv_name,pv_used,pv_free,vg_name
sudo vgs -o vg_name,vg_size,vg_free,pv_count
```
Esperado: `lv_minio` com atributo de **raid degradado** (ex.: `rwi-a-r---` / `[lv_minio_rimage_1]` em falha) e apenas 1 imagem ativa.

### 2.2 Fisicamente
- **Desligar** (`sudo poweroff`), abrir o gabinete, **trocar o cabo SATA/energia** e testar o `sda` em outra porta antes de descartar.
- Se o disco estiver realmente morto (DID_BAD_TARGET costuma ser disco ou cabo), **instalar um disco substituto** de mesmo tamanho (≥ 1 TB).

### 2.3 Reintegrar no LVM (com o disco novo/recuperado)
```bash
# 0) garantir que o PV antigo quebrado saiu do VG (se o disco foi trocado)
sudo vgreduce --removemissing --force vg_storage

# 1) preparar o novo disco como PV e estender o VG
sudo pvcreate /dev/sda
sudo vgextend vg_storage /dev/sda

# 2) reconstruir a perna que falta da RAID1
sudo lvconvert --repair vg_storage/lv_minio

# 3) acompanhar o resync (pode levar horas; o LV continua on-line)
watch -n5 'sudo lvs -a -o name,attr,copy_percent,sync_percent vg_storage'
# ou: sudo dmsetup status vg_storage-lv_minio
```
> Se o disco **não** foi trocado (apenas cabo/porta ruim) e voltou a responder, `vgreduce --removemissing` + `lvconvert --repair` recompõem o espelho usando o mesmo PV.

### 2.4 Religar os serviços
```bash
sudo mount /mnt/dados/minio_data        # se desmontou
cd ~/supabase && docker compose start minio storage
```

**Critérios de aceite da Etapa 2**
- `lvs` mostra `2` imagens e **`copy_percent`/`sync_percent` = 100%**.
- `dmesg`/`journalctl -k` sem `I/O error` de `sda`; `PSI io` volta a patamares baixos (< 1–2%).

---

## Etapa 3 — Diagnosticar cabo/energia/SATA + SMART

Com o disco removido/em bancada (ou em outra máquina Linux):
```bash
sudo smartctl -a /dev/sdX          # SMART geral
sudo smartctl -t short /dev/sdX    # self-test curto
sudo smartctl -l selftest /dev/sdX
```
- Ler **Reallocated_Sector_Ct, Pending_Sector, Offline_Uncorrectable, UDMA_CRC_Error_Count**.
- `UDMA_CRC` alto → **cabo/porta SATA** (troque o cabo). `Reallocated/Pending` alto → **disco** (descarte).
- Registrar a conclusão neste runbook (modelo/serial do disco descartado).

**Aceite:** causa raiz identificada (cabo × disco × energia) e registrada.

---

## Etapa 4 — Reavaliar desempenho (SMR) e monitorar

Após `sync 100%`, refazer o benchmark e comparar:
```bash
dd if=/dev/zero of=/mnt/dados/minio_data/.bench bs=1M count=512 oflag=direct   # escrita
dd if=/mnt/dados/minio_data/.bench of=/dev/null bs=1M iflag=direct             # leitura
rm -f /mnt/dados/minio_data/.bench
for f in cpu memory io; do echo "$f:"; cat /proc/pressure/$f; done
```
- **Expectativa com 2 discos CMR:** escrita maior que os ~22 MB/s atuais. Se continuar baixa, o gargalo é o **SMR** do `sdb`.
- **Recomendação:** usar o LV **só para mídia** (Postgres no SSD, como já está). Se o Storage exigir escrita intensa, planejar trocar os HDD por **2× SSD** (RAID1) no futuro.
- Monitorar semanalmente: `smartctl` dos dois discos e `journalctl -k | grep -i 'I/O error'`.

---

## Riscos e rollback

| Ação | Risco | Mitigação |
| :--- | :--- | :--- |
| `lvconvert --repair` sem backup | perda dos dados do único disco | **Etapa 1 obrigatória** antes |
| `vgreduce --removemissing` | remover a perna errada | executar **só** com o disco quebrado já fora/identificado; conferir `pvs`/`lvs` antes |
| Troca física | não subir / ordem de boot | testar cabo/porta antes; ter o disco antigo intacto |
| Rebuild longo | IO lento durante horas | agendar janela; evitar carga no Storage durante o resync |

## Critérios finais de conclusão
- RAID1 **saudável** (`sync_percent=100%`, 2 imagens).
- **Backup off-host** confirmado (2 cópias idealmente).
- Causa raiz registrada; `PSI io` normal; benchmark pós-reparo anotado em [supabase-home-lab.md §6.1](./supabase-home-lab.md#61-medição-s0-2026-12-12).

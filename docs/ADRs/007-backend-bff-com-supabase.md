# ADR 007 — Backend da aplicação (BFF) no servidor de aplicação, com Supabase como plataforma

- **Status:** Proposto — acompanha o [ADR 006](./006-adocao-do-supabase.md) (que ainda aguarda os spikes S1–S5)
- **Data:** 2026-12-12
- **Escopo:** Aplicações do ecossistema (piloto: **Calango-Food**), com Supabase self-hosted no Optiplex 3010
- **Relacionado:** [ADR 006](./006-adocao-do-supabase.md) · [ADR 002](./002-versionamento-de-api.md) · [ADR 003](./003-squamata-login-provedor-unico.md) · [ADR 004](./004-vinculo-usuario-empresa.md) · [Architecture.md §1.1/§4](../../Architecture.md) · [supabase-instalacao.md](../infra/supabase-instalacao.md) · [supabase-home-lab.md §3.3](../infra/supabase-home-lab.md)

---

## Contexto

Com o [ADR 006](./006-adocao-do-supabase.md), a stack **Supabase** (Postgres, GoTrue, PostgREST, Storage, Realtime, Edge Runtime, Studio, Supavisor) roda no **Optiplex 3010** (servidor de dados). As **aplicações** — frontend React, backend Express e microsserviços Squamata não substituídos — ficam no **Optiplex 790**.

Surge a dúvida: **"com o Supabase, o backend da aplicação vai para onde?"** O Supabase não é o backend de negócio; é uma **plataforma de dados, identidade e storage**. A lógica da aplicação (controllers, integrações, regras) precisa continuar existindo em algum lugar.

## Decisão

**O backend de negócio da aplicação (Express/BFF) permanece no 790** (junto do frontend). O que fica no **3010** é a **plataforma** do Supabase.

| Responsabilidade | Antes | Com Supabase |
| :--- | :--- | :--- |
| Banco de dados | MongoDB (27018) | **Postgres** (3010) |
| Login / SSO | `squamata-login` (790) | **GoTrue** (3010, `/auth/v1`) — fase F4 |
| Upload / mídia | `squamata-upload` + MinIO | **Supabase Storage** (3010) — fase F2 |
| API de dados (CRUD) | controllers Express | **PostgREST + RLS** (3010) *e/ou* Express |
| **Lógica de negócio do app** | Express no 790 | **permanece no 790** (BFF cliente do Supabase) |
| Gateway / CEP / WhatsApp / Headless | microserviços Squamata | **permanecem** (não substituídos pelo ADR 006) |
| Studio / Realtime / Edge | — | **3010** (stack Supabase) |

```
790 (aplicação)                                3010 (plataforma/dados)
┌──────────────────────────────┐    LAN        ┌────────────────────────────────┐
│ React (frontend)             │  0,25–0,4 ms  │ api-gw (Envoy) :8000           │
│ Express (backend/BFF)  ──────┼──────────────►│  ├─ /auth/v1    (GoTrue)        │
│ squamata-gateway / cep       │               │  ├─ /rest/v1    (PostgREST)     │
│ squamata-whatsapp / headless │  :5432/:6543  │  ├─ /storage/v1 (Storage)       │
│                              │──────────────►│  ├─ /realtime, /functions       │
└──────────────────────────────┘   supavisor   │ supavisor → Postgres            │
                                               │ Storage → MinIO (LV RAID1)      │
                                               └────────────────────────────────┘
```

## Caminhos de acesso (e onde fica a checagem de tenant)

| Caminho | Chave/role | RLS ativa? | Checagem de `app_slug`/`tenant_id` |
| :--- | :--- | :--- | :--- |
| **Express (790) → Postgres** | role dedicada por app (ex.: `calango_food_app`) ou `service_role` | ❌ | **Middleware da aplicação** (status quo) |
| Browser/app → PostgREST (`/rest/v1`) | publishable/anon | ✅ | **Policies de RLS** |
| Migração/scripts | `service_role` | ❌ | Fora de escopo |

Regras:
- O backend Express conecta via **Supavisor** (`192.168.0.129:5432` sessão ou `:6543` transação). Preferir **role por aplicação**, com privilégio apenas no seu schema (ver [supabase-home-lab §3.3.2](../infra/supabase-home-lab.md)).
- **`service_role` nunca vai para o browser.** Com `service_role`, a RLS é **ignorada** — a fronteira de tenant continua no middleware enquanto os controllers existirem ([ADR 006 "Regra de ouro"](./006-adocao-do-supabase.md)).
- O browser só usa as chaves **publishable/anon** (com RLS). O caminho direto PostgREST+RLS é **incremental** (pode começar depois do piloto).
- Auth pelo **GoTrue** (`/auth/v1`); o JWT carrega `app_slug`/`tenant_id`/`is_active` ([ADR 006 — contrato de token](./006-adocao-do-supabase.md)).

## Rede

- As portas do Supabase estão **amarradas ao IP de LAN** do 3010: `192.168.0.129:8000` (API), `:5432`/`:6543` (Supavisor).
- O 790 (`192.168.0.128`) acessa por **LAN**. Observação: o `mongod` atual é acessado por **Tailscale**; na migração, o `.env` do Calango-Food deve apontar para a **LAN** do 3010.
- Nada de exposição pública: acesso externo, se necessário, via Cloudflare Tunnel ([constitution §4](../../constitution.md)).

## Efeito nos serviços Squamata

- `squamata-login` → **GoTrue** (fase F4). O emissor deixa de ser o login próprio.
- `squamata-upload` + MinIO → **Supabase Storage** (fase F2).
- `squamata-gateway` (pagamentos), `squamata-cep`, `squamata-whatsapp` e `squamata-headless` **permanecem** como estão (o ADR 006 não os substitui).

## Alternativas consideradas

| Alternativa | Por que não agora |
| :--- | :--- |
| **B) Frontend → PostgREST+RLS direto** (sem Express para CRUD) | Exige mover regra de negócio para SQL/funções ou reescrever controllers; adotável **incrementalmente**. |
| **C) Toda a lógica em Edge Functions (3010)** | Reescreveria o backend existente em Deno; bom só para endpoints novos/webhooks. |
| **D) Mover o backend Express para o 3010** | Concentra tudo num host de 8 GB (já apertado com o `mongod` coexistindo) e separa o backend do frontend sem ganho; contraria a topologia "aplicação no 790". |

**Escolha A** preserva a lógica existente, reduz o risco da migração e mantém a separação aplicação (790) × plataforma (3010) já adotada no [ADR 006](./006-adocao-do-supabase.md).

## Consequências

**Positivas**
- Migração faseada (F1/F2/F4) sem reescrever o backend no primeiro momento.
- Latência 790→3010 baixa na LAN (~0,25–0,4 ms); frontend e backend juntos no 790.
- O 3010 concentra o que é plataforma (dados/identidade/storage/API), como o `mongod` fazia.

**Negativas / custos assumidos**
- Enquanto o backend usar `service_role`/role dedicada, **a RLS não protege esse caminho** — a segurança de tenant continua no middleware (dívida que só diminui migrando controllers para RLS).
- O 790 passa a depender do 3010 para login/dados/storage → **3010 vira SPOF de plataforma** (como o Mongo/login eram).
- Contrato de token muda (`app_slug`/`tenant_id` claims) → atualização coordenada dos consumidores ([constitution §1](../../constitution.md)).

## Pendências / próximos passos

- Definir a **role dedicada por app** no Postgres e as grants por schema.
- Configurar **CORS/URLs** (`SITE_URL`, `API_EXTERNAL_URL`) para o domínio do frontend no 790.
- Executar F1 (schema + dados + GoTrue no Calango-Food) e F2 (Storage) do [ADR 006](./006-adocao-do-supabase.md).
- Avaliar, depois do piloto, migrar leituras simples para **PostgREST + RLS** (alternativa B, incremental).

## Quando revisar

1. Se o ADR 006 for reescrito (ex.: S1 falhar), revisar o papel do backend.
2. Se o custo de manter um backend próprio superar o ganho, avaliar B/C.
3. Se o 3010 deixar de ser exclusivo do Supabase (mais carga), reavaliar D.

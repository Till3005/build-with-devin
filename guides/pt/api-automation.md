# Guia 22 — Automatizando o Devin pela API

**Objetivo:** criar, pilotar e observar sessões do Devin a partir de código — provisionar um service user de privilégio mínimo, dirigir a REST API v3, gerenciar conhecimento da organização e agendar sessões recorrentes.
**Nível:** intermediário · **Tempo:** ~40 minutos até a primeira sessão via script
**Fonte:** [API reference](https://docs.devin.ai/api-reference/overview) + [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) + [Common flows](https://docs.devin.ai/api-reference/common-flows) · docs oficiais verificados em 30/11/2026

> **Estado da evidência:** guia operacional baseado na documentação oficial. Cada endpoint abaixo é citado da referência da API v3; o custo de execução é o ACU normal de sessão do seu plano.

## Quando usar

Use a API quando quem chama é um *sistema*, não uma pessoa:

- **Automação de frota** — um scheduler ou fila que abre sessões em eventos que as integrações nativas não cobrem (o Guia 6 cobre os triggers embutidos; a API cobre todo o resto).
- **Orquestração externa** — sua própria ferramenta decide o que roda, quando e com qual prompt; o Devin é a camada de execução (o padrão do operador V2EX — Devin sobre CLIs — ao contrário).
- **Recursos como código** — notas de conhecimento, automations e segredos provisionados por script entre organizações em vez de cliques na UI.
- **Analytics de sessões** — puxar status, mensagens e anexos de sessões para seus próprios dashboards.

**Não** use quando uma automation (Guia 6) ou um Bot (Guias 1–4) já cobre o gatilho — a API é a camada de último recurso, e cada sessão que ela abre cobra como uma sessão manual.

## O modelo mental

```text
service user (identidade da API, papel Member)
        ↓
chave cog_  +  org id
        ↓
chamadas REST v3  →  sessions / messages / knowledge / automations
        ↓
sessões rodam exatamente como as iniciadas na UI — mesmos ACUs, mesmo workspace
```

Um service user é um membro não humano da organização com chave de API. Suas sessões aparecem na organização como as de qualquer pessoa; a atribuição cai no service user, a menos que você personifique um usuário real (só Admin).

## Passo 1 — Provisionar um service user de privilégio mínimo

Em **Settings → Devin API → Service users**:

1. **Provision service user** com nome descritivo (`ci-pipeline`, `monitoring-bot`).
2. Escolha o papel — não há checkboxes por permissão, só papéis:
   - **Member** — cria/gerencia sessões e a maioria dos recursos da org (conhecimento, segredos). *Use para quase tudo.*
   - **Admin** — adiciona configurações da org, membros e `ImpersonateOrgSessions`. Só quando precisar gerenciar configurações ou atribuir sessões a usuários reais.
3. **Expiration** padrão 30 dias (7 / 90 / Never onde permitido). Expiração mais curta limita o tempo útil de uma chave vazada — prefira 30 ou 90 e agende a rotação.

Copie a chave `cog_…` na hora — ela aparece uma única vez. Guarde como variável de ambiente ou no gerenciador de segredos; nunca no repositório.

## Passo 2 — Primeira sessão

```bash
export DEVIN_API_KEY="cog_your_key_here"
export DEVIN_ORG_ID="your_org_id"   # topo de Settings → Devin API

curl -X POST "https://api.devin.ai/v3/organizations/$DEVIN_ORG_ID/sessions" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Create a simple Python script that prints Hello World"}'
```

A resposta traz `session_id` e uma `url` que abre no web app — a sessão é real, visível e cobrada como qualquer outra.

```bash
# Pilotar em seguida
curl -X POST ".../sessions/$SESSION_ID/messages" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Please also add unit tests"}'
```

## Passo 3 — Polling e retorno de artefatos

Faça polling em `GET .../sessions/$SESSION_ID` até `status` virar `exit`, `error` ou `suspended`. Para arquivos produzidos, liste `GET .../sessions/$SESSION_ID/attachments` e baixe cada um pelo endpoint de anexo — que responde `307` para uma URL de vida curta:

```bash
curl -L ".../organizations/$DEVIN_ORG_ID/attachments/$ATTACHMENT_ID/$ENCODED_NAME" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -o "$ATTACHMENT_NAME"
```

O campo `url` na listagem de anexos é URL do *web app* — exige login no navegador, não aceita a API key. O endpoint de download é o caminho programável.

## Passo 4 — Conhecimento e contexto como código

```bash
curl -X POST ".../organizations/$DEVIN_ORG_ID/knowledge/notes" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "Coding standards", "trigger": "When writing code",
       "body": "Use TypeScript strict mode. Run lint before committing."}'
```

Notas aceitam list/get/update/delete — trate como infraestrutura: versione num repositório, aplique via CI. É assim que frotas mantêm convenções sincronizadas sem editar cada organização à mão.

## Passo 5 — Sessões recorrentes via automations

O caminho de cron na API é o endpoint de **automations** com trigger `schedule:recurring`, que aceita um `RRULE` de iCalendar (avaliado em UTC):

```bash
# Dias úteis 13:00 UTC ≈ 9h Leste dos EUA (horário de verão)
'{"trigger": "schedule:recurring", "rrule": "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=13;BYMINUTE=0", ...}'
```

Exige a permissão `ManageOrgAutomations` (Member não tem — precisa de Admin ou papel enterprise customizado).

## A superfície depreciada — não construa sobre ela

| Endpoint | Status | Use no lugar |
| --- | --- | --- |
| `POST /playbooks` | `410` em contas criadas após 24/10/2026 sem playbooks; escritas migram para Skills | [Skills](skills-and-plugins.md) |
| `POST /schedules` | `403` desde 24/09/2026 em orgs migradas | `/automations` com `schedule:recurring` |
| Campo `url` do anexo | exige login no web app | endpoint de download `GET /attachments/{id}/{name}` |

## Atribuição de sessão

Sessões criadas pela API pertencem ao service user — não aparecem na sua lista pessoal de sessões. Para rodar como usuário real, passe `"create_as_user_id": "user_…"` no corpo da criação; exige a permissão `ImpersonateOrgSessions` do papel Admin. Nota de auditoria: sessões personificadas continuam rastreáveis até o service user que as criou.

## A alternativa SDK

Em TypeScript, prefira o **`@cognition-ai/sdk`** oficial (beta): uma única API de sessão `createDevin` que dirige sessões cloud e CLI local, mais um cliente REST tipado `devin.api` — tipos e retries de graça em vez de fetch na mão. Existem pacotes companheiros para Cloudflare Agents e AI SDK. A camada REST deste guia é o que o SDK embrulha; conheça as duas.

## Verifique

- [ ] Service user existe com papel **Member** e expiração ≤90 dias
- [ ] `GET /v3/self` retorna a identidade do seu service user
- [ ] Uma sessão criada por script aparece na lista de sessões da org e retorna `status`
- [ ] Uma mensagem posterior via API cai na mesma sessão (visível no web app)
- [ ] Um anexo baixa pelo endpoint `307`, não pelo campo `url`
- [ ] A chave `cog_` está num gerenciador de segredos, não num repo ou log de CI

## Armadilhas

- **Admin por padrão.** Member cobre sessões + conhecimento + segredos. Admin adiciona configurações da org e personificação — raio de explosão maior para uma chave vazada.
- **Ignorar a expiração.** A chave morre silenciosamente aos 30 dias por padrão; cron de produção sem rotação agendada falha numa terça-feira aleatória.
- **Usar a `url` do anexo.** Retorna 401/redireciona para login com API key — só o endpoint de download funciona headless.
- **Construir sobre `/playbooks` ou `/schedules`.** Ambas superfícies depreciadas retornando `410`/`403` em orgs modernas.
- **Esperar sessões na sua lista.** Elas pertencem ao service user; use `create_as_user_id` (Admin) se um humano precisa vê-las como suas.
- **Tratar a API como orquestração grátis.** Toda sessão aberta é uma sessão Devin completa no seu plano — um loop de retry bugado pode queimar a quota semanal sem ninguém olhar.

## Checagem

1. Por que preferir Member a Admin para um service user de CI? *(Member já cria sessões e gerencia recursos — Admin adiciona configurações da org e personificação de usuários, ampliando o que uma chave vazada pode fazer sem benefício algum para CI.)*
2. Seu cron rodou um mês e passou a retornar 401. Primeiro suspeito? *(Expiração da chave do service user — o padrão é 30 dias.)*
3. Por que baixar `attachment.url` com sua API key falha? *(Aquela URL exige sessão de web app, não Bearer — o endpoint `GET /attachments/{id}/{name}` existe para scripts e redireciona 307 para uma URL assinada.)*
4. Quando a API é a ferramenta errada? *(Quando já existe um trigger embutido — automations e Bots cobrem agendamentos, eventos Slack/GitHub/Linear e ownership contínuo; a API é para todo o resto.)*

## Fontes

- [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) — service users, papéis, primeira sessão
- [Common flows](https://docs.devin.ai/api-reference/common-flows) — auth → session → attachments → knowledge → automations, com Python
- [API overview](https://docs.devin.ai/api-reference/overview) — atribuição de sessão e `create_as_user_id`
- [Automations endpoint](https://docs.devin.ai/api-reference/v3/automations/post-organizations-automations) — `schedule:recurring` e semântica do RRULE
- [API release notes](https://docs.devin.ai/api-reference/release-notes) — datas de depreciação de `/schedules` e `/playbooks`
- [@cognition-ai/sdk](https://docs.devin.ai/sdk) — SDK oficial TypeScript (beta) que embrulha esta superfície

## Changelog

- 30/11/2026 — Guia inicial a partir da documentação oficial da API (v3). Evidência de reprodução independente pendente; os caminhos curl são citações literais dos docs.

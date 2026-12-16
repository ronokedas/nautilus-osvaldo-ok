# PLANO DE EXECUÇÃO — Nautilus Engenharia Naval / Osvaldo Naval
**Versão:** 1.0 · **Data:** 2026-12-16 · **Status:** fonte de verdade da execução
**Companion:** `EXEC-STATE.json` (estado máquina) · `CHECKPOINT.md` (retomada) · `AGENTS.md` (regras de negócio)

> Este documento substitui o "Roteiro A" como ordem oficial de trabalho. O documento
> `logo2/PLANO-RECONSTRUCAO-osvaldo-naval.md` (816 KB) é **referência de auditoria**, consulta
> cirúrgica por seção — nunca carregue inteiro. `logo2/` é intocável (não mover, não apagar).

---

## 0. COMO USAR ESTE PLANO

- São **20 etapas (E01–E20)**. Cada etapa é uma **fatia vertical**: backend + frontend + testes + documentação do mesmo domínio. Nunca existe "backend pronto, tela depois".
- Uma etapa só fecha com **evidência real de comando** (lint, typecheck, testes, build). Sem saída colada, não está pronta.
- Ao fechar, o agente **marca** a etapa em 3 lugares (§2) e **anuncia a próxima**.
- Ao abrir uma sessão nova, o agente **lê `EXEC-STATE.json` primeiro** e retoma do `CHECKPOINT.md`. Nunca recomeça do zero.
- Regra de ouro: **nenhum botão sem API real, nenhum dado inventado, nenhum float em dinheiro, nenhum "pronto" sem teste.**

---

## 1. PAINEL DE ESTADO (atualizar a cada fechamento)

Legenda: `[ ]` pendente · `[~]` em andamento · `[x]` concluída · `[!]` bloqueada

| # | Etapa | Porte | Status | Concluída em | Evidência (commit/tag) |
|---|---|---|---|---|---|
| E01 | Bootstrap, infra local e CI | M | [ ] | — | — |
| E02 | Núcleo de domínio + contratos + cliente tipado | M | [ ] | — | — |
| E03 | Fundação de dados e arquivos (schema, migrations, storage) | G | [ ] | — | — |
| E04 | Identidade, sessão, RBAC/ACL, usuários e auditoria | G | [ ] | — | — |
| E05 | Design system, shell e padrões de UX | G | [ ] | — | — |
| E06 | Cadastros mestres (clientes, certificadoras, serviços, embarcações) | G | [ ] | — | — |
| E07 | Comercial I — propostas, PDF oficial, envio, portal de aceite | G | [ ] | — | — |
| E08 | Comercial II — aceite formal, OS automática, recebíveis, renovações | G | [ ] | — | — |
| E09 | Operações — OS, agenda, vistoria em campo, timeline, kanban | G | [ ] | — | — |
| E10 | Documentos versionados, revisão/aprovação e biblioteca | G | [ ] | — | — |
| E11 | Protocolos externos — remessa, exigência, ciclos, arquivos finais | G | [ ] | — | — |
| E12 | Entregas, prontidão explicável, validação final e conclusão | G | [ ] | — | — |
| E13 | Financeiro completo — pagamentos, estornos, recibos, pagáveis | G | [ ] | — | — |
| E14 | Notificações inteligentes, compromissos, outbox e rotinas | G | [ ] | — | — |
| E15 | Busca global, dashboard executivo e relatórios | G | [ ] | — | — |
| E16 | Administração — settings, SMTP, branding, auditoria, backup/restore | G | [ ] | — | — |
| E17 | Hardening — segurança, LGPD, a11y AA, performance, PWA de campo | G | [ ] | — | — |
| E18 | Verificação total — E2E, concorrência, caos, carga, restore | G | [ ] | — | — |
| E19 | Go-live — deploy, TLS, backup offsite, monitoramento, manuais | M | [ ] | — | — |
| E20 | Migração do legado + hypercare (condicional, exige autorização) | G | [ ] | — | — |

**Etapa atual:** E01 · **Próxima:** E02

---

## 2. PROTOCOLO DE EXECUÇÃO DO AGENTE (OBRIGATÓRIO)

**Abertura de sessão**
1. Ler `EXEC-STATE.json` → `currentStage`.
2. Ler **só** a seção da etapa atual neste plano + §3 (DoD), §6 (estados), §7 (API) e anexos citados.
3. Se `status = in_progress`, ler `CHECKPOINT.md` e retomar do item exato pendente.
4. Publicar um plano curto (5–10 linhas) do que vai fazer nesta sessão. Sem pedir ao dono para fatiar.

**Durante**
5. Implementar backend → testes de domínio/integração → frontend → testes de UI/E2E da fatia.
6. Toda decisão de negócio não coberta aqui: aplicar a **regra mais segura**, registrar `DEC-xx` (§11) + ADR, e perguntar ao dono com a pergunta exata. Nunca inventar silenciosamente.
7. Banco sempre descartável/local. Produção, VPS e dados reais: **intocados** até E19 com autorização expressa.

**Fechamento (rito obrigatório, sem exceção)**
8. Rodar e **colar a saída real**: `npm run typecheck && npm run lint && npm test && npm run test:integration && npm run build` (+ `test:e2e` quando a etapa exigir).
9. Marcar `[x]` na tabela §1 **e** na seção da etapa; atualizar `EXEC-STATE.json` (`status:"done"`, `finishedAt`, `evidence`, `currentStage` = próxima).
10. Escrever `CHECKPOINT.md`: o que foi feito, arquivos criados/alterados, comandos+saída, decisões, pendências, **próximo passo exato**.
11. Commit `feat(E0X): <resumo>` + tag `e0X`. Conferir `git status` arquivo por arquivo (repo público: zero `.env`, dump, upload, dado pessoal).
12. Responder exatamente neste formato:

```
✅ ETAPA E0X CONCLUÍDA
Evidência: <comandos + resultado resumido> | commit <sha> | tag e0X
Entregue: <3–6 bullets do que já funciona de verdade>
⏭️ PRÓXIMA: E0Y — <título> — objetivo em 1 linha
❓ Preciso do dono: <DEC-xx ou "nada">
```

**Proibido**: pular etapa; antecipar E+1; reescrever etapa `done` (correção vira tarefa registrada na etapa corrente); mock/placeholder/`href="#"` em produção; dado fictício fora de ambiente DEMO marcado; float em dinheiro; `docker compose down -v`; commitar segredo; mover/apagar `logo2/`; despejar o plano de auditoria de 816 KB no contexto; declarar pronto sem saída de comando.

---

## 3. DEFINITION OF DONE GLOBAL + GATES DE VERIFICAÇÃO

> Gates deste plano: **VG-01..VG-14** (não confundir com G-01..G-13 do documento de auditoria).

| Gate | Critério objetivo | Como provar |
|---|---|---|
| VG-01 | Typecheck estrito + lint + format + build verdes | `npm run typecheck && npm run lint && npm run build` |
| VG-02 | Domínio puro testado, ≥90% de cobertura em `packages/domain` | `npm test -- --coverage` |
| VG-03 | Integração com Postgres real; migrations aplicam do zero e são idempotentes | `npm run test:integration` (Testcontainers) + migrate 2× |
| VG-04 | Matriz RBAC/ACL: todo endpoint tem guard; teste allow **e** deny por papel e por recurso | suíte `rbac-matrix.spec.ts` gerada da tabela de rotas |
| VG-05 | Zero ação de UI sem API real; zero mock/placeholder no bundle de produção | varredura `scripts/check-no-placeholder.ts` + revisão |
| VG-06 | Dinheiro decimal exato; numeração atômica; idempotência e concorrência provadas | testes de corrida (2 requisições paralelas) |
| VG-07 | Histórico imutável: versão, remessa, ledger, aceite, entrega nunca sobrescritos | testes de imutabilidade + soft delete |
| VG-08 | Arquivos: MIME real + hash + limite 25 MB + ACL no download + sem path traversal + quarentena | testes de upload malicioso e download cruzado |
| VG-09 | Máquinas de estado: transição inválida → 409; UI deriva de `availableActions` | testes de transição + teste de UI |
| VG-10 | E2E das jornadas J1–J8 verdes + axe sem violação crítica/séria | `npm run test:e2e` |
| VG-11 | Paginação server-side em tudo; p95 < 500 ms com 50k linhas; bundle inicial < 300 KB gzip; Lighthouse mobile ≥ 90 | seed de carga + k6 + Lighthouse CI |
| VG-12 | Backup **e restore ensaiado** em ambiente limpo (contagens + hashes conferem); wipe com salvaguardas | relatório de drill assinado |
| VG-13 | Segurança: sessão regenerate, CSRF, CSP, rate limit persistente, segredos fora de repo/log, deps auditadas | checklist + `npm audit` + teste de headers |
| VG-14 | Operação: deploy reproduzível, `/healthz` + `/readyz`, logs estruturados, rollback testado, runbook e manuais | drill de deploy + rollback |

**DoD de toda etapa** = VG-01 + VG-02 + VG-03 + VG-05 sempre; + os gates listados na etapa; + `CHECKPOINT.md` + `EXEC-STATE.json` atualizados; + tela com estados loading/vazio/erro/sucesso/sem-permissão; + evidência visual aprovada conforme `DESIGN.md` §9 nos marcos indicados; + textos PT-BR; + nenhuma regressão nas etapas anteriores.

---

## 4. ARQUITETURA ALVO

### 4.1 Stack (pinada em dez/2026)
- **Runtime:** Node 26 LTS (fallback 24 LTS) · TypeScript estrito · npm workspaces
- **API:** Express 5.2.x · Zod (validação/contratos) · Drizzle ORM 0.45.x (**não** usar 1.0-RC) · PostgreSQL 16
- **Sessão:** express-session + connect-pg-simple · Argon2id · CSRF double-submit · rate limit com store **Postgres** (sem Redis)
- **Web:** React 19 · Vite 8.4.4+ (dev server bind 127.0.0.1 — CVE do dev server) · Tailwind 4 · Radix/shadcn · TanStack Query 5 · React Router 7 · react-hook-form + Zod · Recharts · dnd-kit · lucide-react
- **Tempo real:** SSE autenticado (`/api/v1/events/stream`) com fallback polling 60 s — sem WebSocket
- **Arquivos:** storage privado fora do webroot · `file-type` (MIME real) · SHA-256 · sharp (thumbs) · ClamAV opcional (flag quarentena)
- **PDF oficial:** **server-side** (PDFKit) e persistido com hash — nunca gerado no cliente como documento oficial
- **E-mail/Push:** Nodemailer + `web-push` (VAPID) via **outbox transacional**
- **Fila/cron:** worker próprio com `SELECT ... FOR UPDATE SKIP LOCKED` no Postgres (sem BullMQ/Redis)
- **Dinheiro:** `decimal.js` no domínio · `NUMERIC(14,2)` no banco · **string decimal** no transporte · tolerância R$ 0,009
- **Datas:** UTC no banco · exibição `America/Sao_Paulo` · `date-fns` + `date-fns-tz`
- **Testes:** Vitest (domínio/UI) · Supertest + Testcontainers (integração) · Playwright (E2E) · axe-core (a11y) · k6 (carga)
- **Observabilidade:** pino + correlationId ponta a ponta · `/healthz`, `/readyz`, `/metrics` opcional
- **Deploy:** Docker Compose (app + postgres + proxy TLS + job de backup). Monólito modular. **Sem microsserviços, sem Redis, sem multi-tenant.**

### 4.2 Estrutura de pastas (criada em E01)
```
nautilus-osvaldo-ok/
├─ AGENTS.md  QWEN.md  CLAUDE.md  PLANO-EXECUCAO.md  DESIGN.md  EXEC-STATE.json  CHECKPOINT.md
├─ logo2/                      # INTOCÁVEL — referência visual e auditoria
├─ apps/
│  ├─ api/
│  │  └─ src/
│  │     ├─ modules/<dominio>/{routes,schemas,service,repository,events}.ts
│  │     ├─ infra/{db,storage,mailer,push,outbox,sse,cache,ratelimit,logger}.ts
│  │     ├─ http/{middleware,errors,openapi,session,csrf}.ts
│  │     └─ jobs/{worker,cron}.ts
│  └─ web/
│     └─ src/{app,features/<dominio>,components/ui,lib,hooks,styles}
├─ packages/
│  ├─ domain/      # entidades, invariantes, máquinas de estado, dinheiro, políticas (PURO)
│  ├─ contracts/   # Zod schemas + tipos + OpenAPI gerado (fonte única API↔UI)
│  └─ config/      # tsconfig/eslint compartilhados
├─ db/{migrations,schema,seeds,erd.md}
├─ docs/{adr,runbooks,manuais,api}
├─ tests/{integration,e2e,fixtures,load}
├─ scripts/       # cross-platform (node), backup, restore, check-no-placeholder
├─ docker/{Dockerfile,compose.yml,compose.prod.yml,proxy}
└─ .github/workflows/ci.yml
```

### 4.3 Camadas e regras
`routes (HTTP/validação/guard) → service (caso de uso + transação) → domain (puro) → repository (SQL)`.
Domínio **não importa** Express, Drizzle nem Node I/O. Toda escrita multientidade em **uma transação**. Notificação/e-mail **nunca** dentro da transação: grava-se no **outbox** na mesma transação e o worker entrega depois.

### 4.4 ADRs iniciais (escrever em E01/E02)
ADR-0001 monólito modular · ADR-0002 Express 5 + Zod + Drizzle (paridade com know-how do time, menor risco) · ADR-0003 Postgres como fila/cache/rate-limit (2 containers, zero Redis) · ADR-0004 PDF oficial no servidor · ADR-0005 SSE em vez de WebSocket · ADR-0006 ledger append-only · ADR-0007 API dita o fluxo (`availableActions` + `blockers`) · ADR-0008 storage único com ACL.

---

## 5. MODELO DE DADOS (detalhamento em E03)

~55 tabelas, todas com UUID, `created_at/updated_at` UTC, `version` (lock otimista) onde há concorrência, soft delete em registros operacionais.

| Grupo | Tabelas |
|---|---|
| Identidade | users, roles, permissions, user_permissions, sessions, password_reset_tokens, login_attempts, audit_events |
| Cadastros | clients, client_contacts, certifiers, service_catalog, vessels, vessel_documents |
| Comercial | proposals, proposal_items, proposal_dispatches, proposal_acceptances, proposal_public_links, renewals |
| Operações | service_orders, service_order_items, assignments, schedule_slots, work_events, os_comments, os_finalization_reviews |
| Documentos | technical_documents, document_versions, document_reviews, folders, folder_entries |
| Protocolos | external_protocols, protocol_cycles, protocol_dispatches, protocol_dispatch_documents, protocol_responses, protocol_response_documents, final_files, final_file_supplements |
| Entregas | deliveries, delivery_dispatches, delivery_proofs |
| Financeiro | receivables, payments, receipts, payables, suppliers, financial_categories, ledger_entries, reversals, financial_attachments, period_closures |
| Colaboração | commitments, commitment_recipients, notifications, notification_preferences, push_subscriptions, outbox_events, domain_events |
| Infra | stored_files, idempotency_keys, number_counters, system_settings, feature_flags, job_locks, rate_limits |

**Invariantes físicas obrigatórias:** FKs com `ON DELETE RESTRICT` em histórico; `CHECK` em enums e valores ≥ 0; `UNIQUE` em (CPF/CNPJ normalizado), (emitente, nº NF, série), (protocolo, documento, ciclo), (contador, ano); índices em toda FK e em `(status, prazo)`, `(usuario_id, lida)`, `(os_id, status)`, `(documento_id, versao DESC)`; FTS com `unaccent` + `pg_trgm`.

---

## 6. MÁQUINAS DE ESTADO E PRONTIDÃO (CANÔNICAS)

Implementadas como **dados** em `packages/domain/state-machines/*.ts` (mapa `estado → evento → {estadoDestino, guardas, efeitos}`), testadas sem HTTP/banco. O servidor valida; a UI **não decide**: recebe `availableActions` e `blockers` na resposta.

- **Proposta:** `rascunho → enviada → aceita → faturada` · terminais: `recusada, expirada, cancelada`
- **OS:** `aguardando_agendamento → agendada → vistoria_em_execucao → elaboracao_documental → revisao_interna → aguardando_envio_externo → em_analise_externa → (exigencia_externa → correcao_em_elaboracao → em_analise_externa) → aguardando_entrega → em_entrega → validacao_final → concluida` · terminal alternativo: `cancelada` (motivo obrigatório)
- **Documento:** `em_elaboracao → em_revisao → revisado → aprovado_tecnicamente → em_analise_externa → aprovado_externamente | exigencia_externa`
- **Protocolo:** `rascunho → remessa_confirmada → em_analise → exigencia_recebida → correcao_enviada → aprovado → encerrado`
- **Entrega:** `pendente → impressa → em_entrega → entregue_parcial(aguardando_reativacao) → entregue → confirmada`
- **Recebível/Pagável:** `pendente → parcial → pago` · `cancelado` (estorno reabre saldo)

**Regras que o legado violava e aqui são bloqueadas no servidor:**
aprovação técnica exige revisão concluída; vistoria só parte de estado permitido; OS concluída/cancelada é imutável; item não editável em OS terminal; cancelamento exige motivo + política de cascata; **um único caminho de conclusão** (validação final), sem rota paralela.

**Prontidão da OS (painel de bloqueios)** — cada regra retorna `{code, mensagem, responsavel, recurso, acaoUrl}`:
R1 todos os itens concluídos · R2 todo documento com versão revisada **e** aprovada · R3 aprovação externa quando aplicável · R4 arquivos finais anexados · R5 entrega comprovada · R6 saldo quitado (tolerância 0,009) · R7 validação final registrada por admin.
**Embarcação conclui** quando todas as OS estiverem concluídas/canceladas **e** saldo quitado. Bloqueio **nunca** sem explicação, responsável e link para resolver.

---

## 7. PADRÃO DE API

- Prefixo `/api/v1`. Erro uniforme `{ code, message, details?, correlationId }`. HTTP: 400 validação, 401 sessão, 403 permissão, 404 inexistente **ou sem visibilidade**, 409 transição/conflito de versão, 422 regra de negócio, 429 rate limit.
- Listas: `page/pageSize/total/totalPages` + filtros + ordenação allowlist. **Nunca** coleção inteira.
- Comandos críticos exigem `Idempotency-Key` (aceite, pagamento, estorno, recibo, remessa, resposta, entrega, conclusão, geração de OS). Resposta repetida devolve o resultado original, nunca duplica.
- Concorrência: `version` no corpo (`If-Match` opcional) → 409 com estado atual para a UI reconciliar.
- DTO de detalhe inclui: `availableActions[]`, `blockers[]`, `timeline[]`, `permissions{}`.
- Numeração DS/OS/recibo/protocolo: `number_counters` com UPSERT atômico dentro da transação por (tipo, ano). **Nunca `COUNT(*)+1`.**
- OpenAPI gerado dos Zod em `/api/v1/openapi.json`; cliente TS gerado para o front (drift zero).
- Eventos de domínio com `event_id`, `correlationId`, `actorId`, `occurredAt` — alimentam timeline, notificações e auditoria.

---

## 8. ETAPAS

### E01 — Bootstrap, infra local e CI
**Depende de:** — · **Porte:** M · **Gates:** VG-01, VG-03, VG-13(parcial)
**Backend:** workspaces npm; Express 5 com pino + correlationId + handler de erro uniforme; config validada por Zod com fail-fast; `/healthz` e `/readyz` (ping no banco); graceful shutdown; Drizzle configurado + runner de migrations + migration baseline (extensões `unaccent/pg_trgm/pgcrypto`).
**Frontend:** Vite 8 + React 19 + Tailwind 4 com tokens da marca (navy/teal extraídos de `logo2/logo-ok.png` — **copiar**, nunca mover); página de status conectada ao `/healthz` real; Router e Query providers.
**Infra:** `docker-compose` (app + postgres 16, healthchecks, volume nomeado); `.env.example` fictício; `.gitignore`/`.dockerignore` excluindo `logo2/`, uploads, dumps, `.env`; CI GitHub Actions (typecheck, lint, unit, integration com Postgres de serviço, build, docker build); scripts npm cross-platform (Windows/PowerShell friendly).
**Testes:** healthz 200; readyz 200 com DB e 503 sem DB; erro 404 no contrato; correlationId propagado; config inválida derruba o boot; migrate 2× idempotente.
**Entregáveis:** árvore §4.2, `README.md` (rodar dev/Docker, variáveis, testar, backup), `docs/adr/0001-0004`, `CHECKPOINT.md`.
**Concluída quando:** `docker compose up` sobe app+db healthy; `npm run dev` sobe API+web; CI verde no push; zero segredo versionado.
**Próxima:** E02.

### E02 — Núcleo de domínio + contratos + cliente tipado
**Depende de:** E01 · **Porte:** M · **Gates:** VG-01, VG-02, VG-06(parcial)
**Domínio puro:** `Money` (decimal, soma/alocação/arredondamento documentado, tolerância 0,009); CPF/CNPJ (normalização + dígito verificador); datas UTC↔America/Sao_Paulo; enums canônicos; **motor de máquina de estados** genérico; **motor de prontidão** (R1–R7) como dados; catálogo de erros de domínio; políticas RBAC/ACL puras (`canReadServiceOrder`, `canReadDocument`, `canDownloadFile`, escopo por atribuição).
**Contratos:** Zod por caso de uso em `packages/contracts`; geração de OpenAPI + cliente TS; envelope de erro/paginação; tipos de `availableActions`/`blockers`.
**Frontend:** cliente HTTP tipado com tratamento de 401/403/409/429, retry só em leitura, envio automático de `Idempotency-Key` em comandos.
**Testes:** ≥90% em `packages/domain`; property-based de dinheiro (soma de parcelas = total, nunca perda de centavo); CPF/CNPJ válidos/inválidos; transições válidos/inválidas de todas as máquinas; matriz de políticas allow/deny.
**Concluída quando:** domínio testado sem HTTP/banco; OpenAPI gerado; front consome tipos gerados (zero `any` na camada de dados).
**Próxima:** E03.

### E03 — Fundação de dados e arquivos
**Depende de:** E02 · **Porte:** G · **Gates:** VG-03, VG-06, VG-07, VG-08
**Banco:** schema Drizzle completo (§5) + migrations limpas e imutáveis (baseline novo, **nunca** reaproveitar histórico do legado); FKs, CHECKs, UNIQUEs, índices, FTS; `number_counters`, `idempotency_keys`, `outbox_events`, `domain_events`, `audit_events`, `job_locks`, `rate_limits`; `db/erd.md` gerado; seed **mínimo e real** (papéis, permissões, categorias, catálogo de serviços padrão) + seed DEMO separado e marcado; script de reset **só** para banco descartável (guarda por env).
**Storage:** serviço único `stored_files` (sha256, tamanho, MIME real por assinatura, extensão, dono, vínculo, quarentena); upload multipart 25 MB; download **autenticado + autorizado por recurso**; preview inline restrito a PDF/imagem; `nosniff`; sem path traversal; limpeza de órfãos por job.
**Infra:** middleware de idempotência persistida; helper de transação; repositório de auditoria append-only; outbox (tabela + inserção transacional).
**Testes:** migrate do zero e 2×;_constraints_ violadas retornam erro tratado; upload de `.php`/MIME falsificado rejeitado; download por usuário sem vínculo → 404; hash confere; contador atômico sob 50 requisições paralelas não repete número; idempotência devolve mesma resposta.
**Concluída quando:** banco sobe do zero em <60 s; nenhuma tabela sem PK/FK/índice necessário; storage privado inacessível por URL direta.
**Próxima:** E04.

### E04 — Identidade, sessão, RBAC/ACL, usuários e auditoria
**Depende de:** E03 · **Porte:** G · **Gates:** VG-04, VG-09, VG-13
**Backend:** login/logout com Argon2id + regenerate de sessão + cookie HttpOnly/SameSite/Secure; CSRF; rate limit persistente por IP+usuário; bloqueio progressivo; mensagens que não revelam existência de conta; bootstrap do admin por **token de uso único no boot** (sem senha hardcoded); CRUD de usuários/papéis/permissões por módulo **e** ação; reset por token de uso único com prazo (nunca senha no JSON), troca obrigatória no 1º acesso; **revogação de sessões** ao trocar senha/papel; alteração de senha exige senha atual; auditoria transacional de toda ação administrativa; `/me` com permissões efetivas.
**Frontend:** telas reais de Login, Perfil (senha/tema), Equipe & Permissões (admin), guarda de rotas por permissão, tela "sem permissão", logout, expiração de sessão com aviso.
**Testes:** matriz RBAC allow/deny por endpoint; usuário inativo; reset token expirado/reutilizado; sessão revogada após reset; CSRF ausente → 403; rate limit dispara; enumeração de conta; auditoria gravada na mesma transação (rollback não deixa trilha órfã).
**Concluída quando:** nenhum endpoint sem guard; deny-by-default provado; auditoria pesquisável por ator/recurso.
**Próxima:** E05.

### E05 — Design system, shell e padrões de UX
**Depende de:** E04 · **Porte:** G · **Gates:** VG-01, VG-05, VG-10(parcial), VG-11(parcial)
**Design system:** tokens (navy sidebar, fundo claro, cards brancos, acento teal), tipografia, espaçamento, chips de status **com ícone+texto** (nunca só cor), Button/Input/Select/DatePicker/Drawer/Modal/DataTable server-side/EmptyState/ErrorState/Skeleton/Toast/Confirm/Badge/Tooltip — todos acessíveis (foco visível, teclado, aria, contraste AA).
**Shell:** sidebar azul-marinho com logo, header com busca global (placeholder de rota até E15 **desabilitado**, não fake), sino ligado a endpoint real (vazio até E14), menu do usuário, breadcrumb, tema claro/escuro, **bottom nav mobile**, atalhos (Ctrl+N, Ctrl+F, Ctrl+D, Esc), toasts, bloqueio anti-duplo-envio, confirmação destrutiva, error boundary.
**Padrões:** formulário em **drawer lateral direito** com seções e obrigatórios marcados; tabela com busca/filtro/paginação server-side; toda tela com loading/vazio/erro/sucesso/sem-permissão; `/dashboard/summary` **mínimo real** (contagens reais) que E15 substitui.
**Testes:** componentes (render, validação, loading, erro, cancelamento); axe sem violação crítica; navegação por teclado; snapshot visual do shell; teste de "nenhum botão sem handler real".
**Concluída quando:** shell navegável em desktop e mobile com sessão real; catálogo de componentes documentado em rota dev-only.
**Gate visual (obrigatório):** login, shell, dashboard mínimo e 1 CRUD completo (ex.: Clientes com drawer) fiéis às imagens de `logo2/` conforme `DESIGN.md` §6–§9 — prints desktop 1920×1080 e mobile 390×844 em `docs/visual/`, comparação registrada com a referência e aprovação do dono no `CHECKPOINT.md`. Sem aprovação visual, a E05 não fecha e E06+ não começam (o visual congela aqui).
**Próxima:** E06.

### E06 — Cadastros mestres
**Depende de:** E05 · **Porte:** G · **Gates:** VG-04, VG-05, VG-09, VG-11
**Backend:** clientes (CPF/CNPJ normalizado único, responsável, múltiplos contatos), certificadoras (RBNA/ABS/Lloyd's/Amazon Naval + órgãos), catálogo de serviços com preço padrão decimal, embarcações (LOA/Boca/Pontal/Calado/Arqueação/Potência, registro, certificadora, área de navegação, material, cliente). Dedupe por constraint (não por "check-then-insert"), soft delete, auditoria, paginação/filtros/ordenação, ficha 360 (cliente/embarcação com tudo relacionado, respeitando ACL).
**Frontend:** listas + drawers conforme mockups (`clientes.jpeg`, `embarcações.jpeg`), máscaras e validação inline, ficha 360 com abas (Dados, OS, Propostas, Documentos, Financeiro **filtrado por permissão**), anexos da embarcação.
**Testes:** CPF/CNPJ inválido 400; duplicidade concorrente → um só registro; usuário sem módulo → 403/404; ficha 360 não vaza financeiro para técnico; paginação com 10k registros.
**Concluída quando:** cadastro completo usável ponta a ponta, sem dado fictício.
**Próxima:** E07.

### E07 — Comercial I: propostas, PDF oficial, envio e portal de aceite
**Depende de:** E06 · **Porte:** G · **Gates:** VG-05, VG-06, VG-07, VG-08
**Backend:** propostas com **itens em tabela** (qtd × valor unitário), desconto limitado ao subtotal, numeração `DS 0XX/AA` atômica, estados, validade/expiração por job, PDF timbrado **no servidor** com assinatura e hash persistido; envio por e-mail via **outbox + worker** (retry/backoff/dedupe) e registro de WhatsApp como *compartilhamento manual* (nunca "enviado" sem prova); **portal público tokenizado** da proposta (link com expiração, somente leitura, PDF, trilha de visualização).
**Frontend:** lista + drawer "Nova Proposta Comercial" (mockup `propostas.jpeg`), editor de itens com totais em decimal, preview do PDF, ações Enviar/Compartilhar/Baixar, histórico de envios com status real, gestão do link público.
**Testes:** desconto > subtotal rejeitado; total confere ao centavo; numeração sob concorrência; proposta aceita não pode ser editada; e-mail com SMTP fora do ar fica no outbox e não duplica ao reenviar; link expirado → 410; PDF idêntico ao hash registrado.
**Concluída quando:** proposta emitida, enviada e visualizada pelo cliente com evidência.
**Próxima:** E08.

### E08 — Comercial II: aceite formal, OS automática, recebíveis e renovações
**Depende de:** E07 · **Porte:** G · **Gates:** VG-06, VG-07, VG-09
**Backend:** aceite formal idempotente (quem, quando, meio, contrato assinado anexado, situação financeira: sinal/parcial/a faturar) → **gera OS automaticamente** com itens importados da proposta + recebíveis (entrada/parcelas) na **mesma transação**; **núcleo do ledger append-only** + registro de pagamento idempotente com lock de saldo; aceite eletrônico pelo portal (hash do PDF, IP, user-agent, timestamp); renovação anual (12 meses do aceite) com elegibilidade, geração e alteração de data-base auditada; proposta multi-embarcação rateia recebíveis corretamente.
**Frontend:** modal de aceite com evidência obrigatória, tela de Renovações, ficha financeira da proposta com "por que este saldo?", timeline comercial.
**Testes:** dois aceites simultâneos → **uma** OS e **um** conjunto de recebíveis; pagamento parcial/total/excedente; pagamento duplicado por retry não duplica; saldo = original − pagamentos ativos; renovação não duplica; alteração de data-base com estado inválido → 422.
**Concluída quando:** fluxo Cliente → Proposta → Aceite → OS + recebíveis roda de ponta a ponta sem intervenção manual.
**Próxima:** E09.

### E09 — Operações: OS, agenda, vistoria em campo, timeline e kanban
**Depende de:** E08 · **Porte:** G · **Gates:** VG-04, VG-05, VG-06, VG-09, VG-11
**Backend:** OS `OS 0XX/AA` com itens (responsável técnico, prazo, status, comentários), atribuições, agenda com detecção de conflito e carga por pessoa, **iniciar vistoria** (timestamp + notificação automática ao comercial) e **finalizar vistoria** (notifica, cria documentos previstos, libera etapa), timer com alerta de estouro, anexos múltiplos categorizados (fotos/relatórios/certificados), eventos/timeline imutáveis, cancelamento motivado com cascata definida, relatório HTML **com escape contextual + allowlist de URL** e ACL por atribuição.
**Frontend:** lista + drawer "Nova OS" (mockup `ordens de servico.jpeg`), **detalhe da OS** com timeline visual (Cadastro→Aceite→Execução→Revisão→Envio→Aprovação→Entrega), **kanban por etapa** (dnd-kit, arrastar dispara comando validado), agenda hoje/semana/próximos/histórico com TZ visível, botões rápidos **Anexar Documento** / **Finalizar Vistoria**, captura pela câmera no mobile.
**Testes:** transições inválidas 409; OS terminal imutável; item de OS concluída não editável; conflito de agenda; técnico vê só o que lhe cabe (detalhe, lista, relatório, anexos); payload HTML renderizado como texto; iniciar/finalizar idempotente; notificação gravada no outbox dentro da transação.
**Concluída quando:** Osvaldo executa uma vistoria inteira pelo celular e Deisy é avisada automaticamente.
**Próxima:** E10.

### E10 — Documentos versionados, revisão/aprovação e biblioteca
**Depende de:** E09 · **Porte:** G · **Gates:** VG-04, VG-07, VG-08, VG-09
**Backend:** documento técnico + versões **imutáveis** V1→V2→V3 (autor, data, comentário, origem: vistoria/correção interna/exigência externa), revisão interna → aprovação técnica (**exige revisão concluída**), badge ATUAL, download para edição e upload de nova versão com incremento automático, biblioteca com pastas/dono/ACL por proprietário e por módulo, preview de PDF autorizado, auditoria de acesso a documento sensível.
**Frontend:** **Central de Documentos** (filtros por OS/cliente/tipo/status/data + busca), timeline vertical de versões, preview sem baixar, botões Baixar para Editar / Upload Nova Versão / Revisar / Aprovar, biblioteca com pastas e permissões visíveis.
**Testes:** aprovar sem revisar → 422; versão anterior nunca alterada; upload concorrente não sobrescreve; usuário não dono → 404 no download; ACL de pasta; preview respeita permissão; trilha de acesso registrada.
**Concluída quando:** ciclo elaborar → revisar → aprovar → nova versão funciona com histórico íntegro.
**Próxima:** E11.

### E11 — Protocolos externos
**Depende de:** E10 · **Porte:** G · **Gates:** VG-04, VG-06, VG-07, VG-09
**Backend:** protocolo com numeração atômica por ano; **remessa com snapshot exato das versões enviadas**; confirmação de envio (canal portal/presencial/correio, rastreio obrigatório no correio, comprovante obrigatório); resposta por documento (aprovado / aprovado com observações / **exigência** + motivo + anexo + nº do protocolo); ciclo de correção → reenvio com as **mesmas validações** do envio inicial; status derivado do histórico (`PUT status` → 405); arquivos finais e suplementares serializados por (protocolo, documento); envio de termo por e-mail com **destinatário restrito ao contato cadastrado** (exceção exige permissão + auditoria) e PDF validado por assinatura/hash.
**Frontend:** tela Protocolos & Entregas, modal único de resposta (rádio aprovação/exigência), timeline de ciclos, painel de status (Aguardando Envio / Em Análise / Aprovado / Exigência), gestão de arquivos finais.
**Testes:** resposta apontando documento fora da remessa → 422; exigência → OS volta para correção; reenvio sem versão revisada → 422; canal inválido → 400; anexação final concorrente não duplica; retry de resposta não duplica histórico; destinatário externo não autorizado → 403.
**Concluída quando:** ciclo exigência → correção → aprovação roda com histórico nunca sobrescrito.
**Próxima:** E12.

### E12 — Entregas, prontidão explicável, validação final e conclusão
**Depende de:** E11 · **Porte:** G · **Gates:** VG-04, VG-06, VG-07, VG-09
**Backend:** checklist do Lucas com dupla confirmação (imprimir → entregar com recebedor/meio/comprovante), entregas parciais e política de reativação por documento suplementar, **painel de bloqueios** (R1–R7 com responsável + ação), validação final admin com registro, **caminho único de conclusão** da OS + reconciliação da embarcação, dossiê final em ZIP com índice e página pública de verificação por hash.
**Frontend:** tela Entregas (fila + realizadas com filtro de período), modal de entrega em passos, painel de bloqueios na OS/embarcação com link direto para resolver, botão "Aprovar e concluir" habilitado só quando `blockers = []`.
**Testes:** entrega parcial não conclui OS; concluir com bloqueio → 422 listando cada bloqueio; entrega sem comprovante → 422; embarcação só conclui com todas as OS terminadas e saldo quitado; reativação por suplementar; verificação pública não expõe documento, só confere hash.
**Concluída quando:** OS chega a `concluida` apenas pelo caminho oficial e todo bloqueio é explicável.
**Próxima:** E13.

### E13 — Financeiro completo
**Depende de:** E12 · **Porte:** G · **Gates:** VG-04, VG-06, VG-07, VG-11
**Backend:** recebíveis e pagáveis com **única fonte canônica de saldo**; pagamentos com lock transacional + idempotência; **estorno/contra-lançamento** com motivo e vínculo ao original (nunca editar/apagar lançamento); recibo PDF **sequencial e persistido**; contas a pagar com fornecedores/categorias, anexos de NF/recibo/boleto (NF única por emitente+número+série), forma de pagamento **perguntada** (nunca default PIX); CRUD genérico **proibido** de contornar o ledger; conciliação assistida (sem vínculo ambíguo automático); fechamento de período; exportação CSV com valor ISO + BRL e **neutralização de CSV injection**; indicadores com fórmulas documentadas.
**Frontend:** tela Financeiro (receber/pagar/lançamentos), modal de pagamento com comprovante, "por que este saldo?" com breakdown, recibos, conciliação assistida, exportações, fechamento de período.
**Testes:** pagamento concorrente não fura saldo; estorno reabre saldo e não some do histórico; recibo não duplica sob retry; exclusão de lançamento → 405 (só estorno); CSV com `=cmd` neutralizado; totais do dashboard batem com o ledger ao centavo.
**Concluída quando:** financeiro fecha o mês sem divergência entre telas, relatórios e ledger.
**Próxima:** E14.

### E14 — Notificações inteligentes, compromissos e rotinas
**Depende de:** E13 · **Porte:** G · **Gates:** VG-04, VG-06, VG-09, VG-11
**Backend:** motor de regras `evento → destinatários` (papel + atribuição + preferência), severidade (crítico/pendente/informação/execução/revisão), dedupe, **notificações acionáveis** (ação executa comando idempotente com ACL), **SSE** autenticado com heartbeat + fallback, **Web Push** (VAPID), **resumo diário** por cron ("hoje você tem: 2 vistorias, 3 documentos, 1 entrega"), alertas de prazo 24/48 h e atrasos, worker de outbox com retry/backoff/DLQ, compromissos com responsáveis/destinatários/anexos e ACL por destinatário, pendências críticas.
**Frontend:** sino inteligente (vermelho crítico, laranja execução, roxo revisão, âmbar normal) com badge, tooltip-resumo e animação contida; central com abas Críticos/Pendentes/Informações e ação direta; banner de urgentes >24 h; modal de críticas no login (dispensável, não bloqueante); preferências por usuário; tela Compromissos.
**Testes:** SMTP fora do ar não perde nem duplica aviso; rollback não deixa notificação órfã; usuário não destinatário não lê compromisso; ação da notificação respeita ACL; digest não duplica no mesmo dia; SSE reconecta e não vaza evento de outro usuário.
**Concluída quando:** Osvaldo é avisado sozinho, no celular, e resolve pela notificação.
**Próxima:** E15.

### E15 — Busca global, dashboard executivo e relatórios
**Depende de:** E14 · **Porte:** G · **Gates:** VG-04, VG-10, VG-11
**Backend:** busca FTS (`unaccent` + trigram) agrupada por tipo e **autorizada por recurso** (filtro de escopo no SQL, não pós-filtro); `dashboard/summary` canônico (pipeline, prazos, carga, faturamento, fluxo de caixa, alertas de prontidão) com cache curto + ETag e **gates idênticos desktop/mobile**; relatórios operacionais/financeiros com exportação; indicadores com fórmula documentada e reconciliados com o ledger.
**Frontend:** **Painel Geral** conforme `dashboard.jpeg` (cards, kanban resumido do pipeline, gráfico financeiro, tabela "Alertas & Prontidão — Bloqueios de Conclusão" com responsável e link, próximos compromissos, arquivos recentes); **cockpit mobile** do Osvaldo (saldo a receber, entradas do mês, radar de exceções, frota ativa); busca global no header com resultados agrupados.
**Testes:** busca não retorna registro sem permissão; dashboard não agrega relações de terceiros; mêmes gates em desktop e mobile; números batem com consultas de controle; p95 < 500 ms com 50k registros.
**Concluída quando:** o dono abre o celular e entende a operação em 10 segundos, sem dado inventado.
**Próxima:** E16.

### E16 — Administração, configurações e backup/restore
**Depende de:** E15 · **Porte:** G · **Gates:** VG-04, VG-07, VG-12, VG-13
**Backend:** settings (SMTP com teste real controlado, branding/logo, assinatura, prazos, lembretes), segredos **fora** de backup/exportação; auditoria pesquisável com diff sanitizado; **backup completo** (todas as tabelas + bytes dos arquivos + manifesto com hashes), **restore** com verificação de integridade e ensaio obrigatório em ambiente limpo, **wipe** com reautenticação + preview de impacto + backup verificado + dupla confirmação + auditoria (bytes só removidos após commit).
**Frontend:** Configurações (admin), visualizador de auditoria, painel de backup/restore com progresso e relatório do último drill, confirmações contextuais em toda operação destrutiva.
**Testes:** backup → restore em banco limpo com contagens e hashes idênticos; wipe sem reautenticação → 403; segredo não aparece em export/log; teste de SMTP não envia para endereço arbitrário.
**Concluída quando:** restore demonstrado com relatório — **VG-12 é bloqueante para o go-live**.
**Próxima:** E17.

### E17 — Hardening: segurança, LGPD, a11y, performance e PWA de campo
**Depende de:** E16 · **Porte:** G · **Gates:** VG-08, VG-10, VG-11, VG-13
**Segurança:** CSP, headers, CSRF em toda mutação, rate limit persistente, sessão/cookies, allowlist de URLs, escaping contextual, `npm audit` + Dependabot, varredura de segredos no CI, testes de acesso cruzado em **todos** os recursos.
**LGPD:** política de retenção, anonimização, exclusão lógica vs física documentada, exportação de dados do titular, registro de acesso a dado pessoal.
**A11y:** WCAG 2.2 AA (contraste, foco, teclado, leitores de tela, nunca cor como único indicador) com axe no CI.
**Performance:** índices revisados por `EXPLAIN`, paginação em 100% das listas, cache curto, ETag, code-splitting, imagens otimizadas, bundle inicial < 300 KB gzip, Lighthouse mobile ≥ 90.
**PWA de campo:** service worker, fila IndexedDB para fotos/anotações **offline** com sincronização idempotente ao reconectar, indicador claro de "não sincronizado", resolução de conflito explícita.
**Testes:** upload malicioso, download cruzado, XSS armazenado, CSRF, brute force, vazamento em busca/relatório; E2E offline→online sem duplicar anexo; axe; k6.
**Concluída quando:** checklist de segurança assinado e nenhuma violação crítica/séria de a11y.
**Próxima:** E18.

### E18 — Verificação total
**Depende de:** E17 · **Porte:** G · **Gates:** VG-01..VG-14 (todos)
**E2E (Playwright) das jornadas:** J1 cadastro→proposta→aceite→OS · J2 vistoria→documentos→revisão→aprovação · J3 protocolo→exigência→correção→aprovação · J4 arquivos finais→entrega parcial→suplementar→entrega total · J5 financeiro parcial→estorno→quitação→recibo · J6 conclusão de OS e embarcação com bloqueios · J7 renovação anual · J8 administração (usuário, permissão, backup/restore).
**Concorrência/caos:** aceites, pagamentos, recibos, remessas e anexações em paralelo; SMTP fora do ar; disco cheio simulado; queda de conexão no upload; rollback no meio de transação; retry de todos os comandos.
**Carga:** seed 50k OS/200k documentos, k6 nos endpoints quentes, `EXPLAIN ANALYZE` dos 20 mais usados.
**Aceite:** matriz de cobertura (Anexo C) 100% mapeada e testada; relatório único de gates com evidência.
**Concluída quando:** todos os gates verdes com saída real anexada em `docs/relatorio-gates.md`.
**Próxima:** E19.

### E19 — Go-live
**Depende de:** E18 + autorização expressa do dono · **Porte:** M · **Gates:** VG-12, VG-13, VG-14
**Entregas:** VPS/domínio/TLS, proxy, Compose de produção, migrations no deploy (sem seed automático), backup diário DB+uploads com offsite e retenção, monitoramento de uptime/erros/fila, alertas, runbooks (deploy, rollback, restore, incidente), manuais por perfil (Osvaldo, Deisy, Lucas, financeiro, técnico) em PT-BR, treinamento gravado, smoke test em produção com dados reais mínimos, **rollback ensaiado**.
**Regra:** atualização = backup datado → pull → rebuild → migrate → healthcheck. Nunca `down -v`.
**Concluída quando:** dono assina o checklist de aceite; sistema em uso real com backup verificado.
**Próxima:** E20 (se autorizada) ou encerramento.

### E20 — Migração do legado + hypercare (CONDICIONAL)
**Depende de:** E19 + autorização separada · **Porte:** G · **Gates:** VG-03, VG-06, VG-07, VG-12
Dry-run em cópia; relatório de órfãos/duplicados; normalização de CPF/CNPJ, status legados e enums; reconciliação de contagens, FKs, hashes de arquivos e totais financeiros ao centavo; pagamento sem recebível inequívoco fica **sem alocação** até conciliação humana; origem **nunca** apagada; janela de corte aprovada com rollback ensaiado; hypercare 30 dias com plantão de correções.
**Concluída quando:** relatório de reconciliação aprovado pelo dono e sistema antigo congelado (não destruído).

---

## 9. MELHORIAS AVANÇADAS (o que torna este sistema melhor que o atual)

| ID | Melhoria | Etapa | Obrigatória? |
|---|---|---|---|
| MEL-01 | **API dita o fluxo**: `availableActions` + `blockers` no DTO; UI nunca decide regra | E02/E05+ | Sim |
| MEL-02 | **Painel de bloqueios explicável** com responsável e link para resolver | E12 | Sim |
| MEL-03 | **Notificações acionáveis** (resolver sem sair do sino) + cascata Osvaldo→Deisy→Lucas | E14 | Sim |
| MEL-04 | **SSE em tempo real** (sino/kanban) — fim do polling de 10 s | E14 | Sim |
| MEL-05 | **Sino inteligente** por severidade + resumo diário + Web Push | E14 | Sim |
| MEL-06 | **Idempotency-Key** em todo comando crítico + botão anti-duplo-envio | E03+ | Sim |
| MEL-07 | **Lock otimista** com conflito explicável na UI | E03+ | Sim |
| MEL-08 | **PDF oficial no servidor**, persistido com hash (proposta, recibo, dossiê) | E07/E13 | Sim |
| MEL-09 | **Portal do cliente tokenizado**: ver proposta, assinar aceite eletronicamente | E07/E08 | Sim |
| MEL-10 | **Dossiê ZIP + verificação pública por hash** (autenticidade sem expor o documento) | E12 | Sim |
| MEL-11 | **PWA offline de campo** com fila de uploads e sync idempotente | E17 | Sim |
| MEL-12 | **Timeline unificada** por OS/cliente/embarcação a partir de `domain_events` | E09 | Sim |
| MEL-13 | **"Por que este saldo?"** — breakdown do ledger em linguagem clara | E13 | Sim |
| MEL-14 | **Conciliação assistida** (import de extrato CSV/OFX, matching sugerido, nunca automático ambíguo) | E13 | Sim |
| MEL-15 | **Kanban arrastável** que dispara comando validado no servidor | E09 | Sim |
| MEL-16 | **Busca global autorizada por recurso** com FTS PT-BR | E15 | Sim |
| MEL-17 | **Auditoria pesquisável** com diff sanitizado e trilha de acesso a documento | E16 | Sim |
| MEL-18 | **Restore ensaiado** como gate de go-live (não é "backup existe") | E16/E18 | Sim |
| MEL-19 | **Alertas de validade de certificados** por embarcação + calendário de renovações | E14/E15 | Sim |
| MEL-20 | Assistente de resumo em linguagem natural / OCR de exigências | pós-go-live | **Não** (backlog) |
| MEL-21 | Portal do cliente completo (acompanhar OS, baixar dossiê) | pós-go-live | **Não** (backlog) |
| MEL-22 | App nativo, multi-tenant, microsserviços | — | **Não** (fora de escopo) |

---

## 10. RISCOS E MITIGAÇÃO

| Risco | Mitigação |
|---|---|
| Agente "esquece" e recomeça/refaz | `EXEC-STATE.json` + `CHECKPOINT.md` + tags por etapa; proibido refazer etapa `done` |
| Contexto estourar com o plano de 816 KB | Ler por seção, sob demanda; este plano é autossuficiente |
| Tela bonita sem backend (doença do legado) | VG-05 + varredura automática de placeholder + E2E por jornada |
| Regra de negócio inventada | `DEC-xx` + ADR + regra mais segura + pergunta exata ao dono |
| Dinheiro divergente | decimal exato + ledger único + testes de reconciliação ao centavo |
| Duplicidade em retry/concorrência | idempotência persistida + locks + testes de corrida obrigatórios |
| Vazamento entre usuários | ACL centralizada + escopo no SQL + testes deny por recurso |
| Perda de arquivos | storage único com hash + backup com bytes + restore ensaiado |
| Repo público com código/dados | tornar **privado antes de E01**; `.gitignore` rígido; revisão de staged arquivo por arquivo |
| Escopo infinito | backlog explícito (MEL-20/21/22) não bloqueia go-live |

---

## 11. DECISÕES DO DONO (`DEC-xx`) — aplicar default seguro e perguntar

| ID | Pergunta | Default seguro até resposta |
|---|---|---|
| DEC-01 | Numeração DS/OS: reinicia por ano? Formato exato? | `DS 001/26` e `OS 001/26`, sequência por ano, sem reuso |
| DEC-02 | Validade da proposta e limite máximo de desconto | 30 dias; desconto ≤ subtotal, sem desconto > 20% sem admin |
| DEC-03 | Arredondamento e rateio de desconto por item | maior resto, 2 casas, sobra no último item |
| DEC-04 | Reabertura/cancelamento de OS: quem e com qual cascata | só admin, motivo obrigatório, cancela tarefas e bloqueia edição |
| DEC-05 | Entrega parcial conclui OS? | não; aguarda suplementar |
| DEC-06 | Quem aprova o próprio trabalho? quem estorna? quem exclui lançamento? | segregação: autor não aprova; estorno = financeiro admin; exclusão = proibida (só estorno) |
| DEC-07 | Técnico vê dossiê inteiro ou só o item? | só o item + documentos vinculados; sem financeiro |
| DEC-08 | Destinatário de e-mail fora do cadastro | proibido sem permissão especial + auditoria |
| DEC-09 | Competência contábil, fechamento de período | caixa para recebíveis; fechamento mensal bloqueia edição retroativa |
| DEC-10 | LGPD: retenção e exclusão física vs lógica | soft delete + retenção 5 anos fiscal, anonimização sob pedido |
| DEC-11 | Produção: VPS, domínio, SMTP, storage, RPO/RTO | RPO 24 h / RTO 4 h até definição |
| DEC-12 | Migrar dados do legado? quando? | não migrar até autorização expressa (E20) |

---

## 12. FORA DE ESCOPO / NÃO FAZER
Microsserviços · Redis/BullMQ · multi-tenant · app nativo · integração por API com certificadoras (o envio é humano; o sistema registra evidência) · reuso do histórico de migrations do legado · seed com dados fictícios em produção · `@google/genai` sem uso comprovado · botão placeholder · `Number` para dinheiro · `COUNT(*)+1` para numeração · `docker compose down -v` · commitar `.env`/dump/upload.

---

## 13. ANEXOS

### Anexo A — Comandos padrão (Windows/PowerShell e Linux)
```
npm run dev              # api + web
npm run typecheck        # tsc --noEmit em todos os workspaces
npm run lint             # eslint + prettier --check
npm test                 # unit/domínio/UI (Vitest)
npm run test:integration # Supertest + Testcontainers (Postgres real)
npm run test:e2e         # Playwright (J1..J8)
npm run build            # api + web
npm run db:generate | db:migrate | db:studio
npm run db:reset         # SOMENTE banco descartável (guarda por env)
docker compose up -d --build
```

### Anexo B — Templates
**CHECKPOINT.md**
```
# CHECKPOINT — <data/hora>
Etapa: E0X (in_progress|done) · Próxima: E0Y
Feito nesta sessão: ...
Arquivos criados/alterados: ...
Comandos executados e saída real: ...
Decisões/ADRs: ...
Bloqueios / DEC pendentes: ...
Próximo passo exato: ...
```
**ADR** `docs/adr/000N-titulo.md`: Contexto · Decisão · Alternativas · Consequências · Data.
**Commit:** `feat(E07): emissão de proposta com PDF servidor` · `fix(E09): transição inválida na vistoria` · `test(E13): concorrência de pagamento` · tag `e0X`.

### Anexo C — Matriz de cobertura (capacidade → etapa) — nada fica de fora
| Capacidade | Etapa |
|---|---|
| Login/sessão/perfil/tema | E04, E05 |
| Usuários, papéis, permissões, reset seguro | E04 |
| Clientes + contatos | E06 |
| Certificadoras | E06 |
| Catálogo de serviços | E06 |
| Embarcações (dimensões/registro) | E06 |
| Propostas + itens + desconto + numeração | E07 |
| PDF timbrado + assinatura | E07 |
| Envio e-mail/WhatsApp com histórico | E07 |
| Aceite formal com evidência | E08 |
| Geração automática de OS | E08 |
| Renovação anual | E08, E14 |
| OS + itens + responsáveis + prazos | E09 |
| Agenda + conflitos + carga | E09 |
| Vistoria (iniciar/finalizar/timer/anexos) | E09 |
| Comentários + eventos + timeline | E09 |
| Kanban por etapa | E09 |
| Documentos versionados + revisão/aprovação | E10 |
| Biblioteca documental + ACL | E10 |
| Protocolos + remessas + respostas + ciclos | E11 |
| Arquivos finais/suplementares | E11 |
| Entregas + comprovante + validação final | E12 |
| Painel de bloqueios + conclusão OS/embarcação | E12 |
| Recebíveis/pagamentos/estornos/recibos | E08, E13 |
| Pagáveis/fornecedores/categorias/anexos fiscais | E13 |
| CSV/PDF + conciliação + fechamento | E13 |
| Compromissos + pendências críticas | E14 |
| Notificações/sino/push/digest | E14 |
| Busca global autorizada | E15 |
| Dashboard executivo desktop + mobile | E15 |
| Relatórios | E15 |
| Configurações/SMTP/branding/assinatura | E16 |
| Auditoria pesquisável | E04, E16 |
| Backup/restore/wipe seguros | E16, E18 |
| Segurança/LGPD/a11y/performance | E17 |
| Deploy/monitoramento/manuais | E19 |
| Migração do legado | E20 |

### Anexo D — Jornadas E2E
J1 comercial completa · J2 execução documental · J3 ciclo externo com exigência · J4 entrega parcial→suplementar→total · J5 financeiro com estorno e recibo · J6 conclusão com bloqueios · J7 renovação anual · J8 administração e restore.

### Anexo E — Rotas da UI
`/login` `/painel` `/clientes` `/clientes/:id` `/embarcacoes` `/embarcacoes/:id` `/cadastros/certificadoras` `/cadastros/servicos` `/propostas` `/propostas/:id` `/renovacoes` `/os` `/os/:id` `/agenda` `/documentos` `/biblioteca` `/protocolos` `/entregas` `/financeiro` `/compromissos` `/equipe` `/notificacoes` `/busca` `/configuracoes` `/perfil` `/p/:token` (portal público).

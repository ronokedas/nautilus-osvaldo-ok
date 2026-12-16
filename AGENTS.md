# AGENTS.md — Nautilus Engenharia Naval (Osvaldo Naval)

> **Para a IA que abrir este repositório:** este arquivo é o seu briefing obrigatório.
> Leia tudo antes de escrever qualquer código. Não comece a implementar telas sem
> entender o fluxo de negócio descrito aqui e nos documentos da pasta `logo2/`.

---

## 0. PROTOCOLO DE EXECUÇÃO — LEIA ANTES DE QUALQUER COISA

**Fonte de verdade da execução:** `PLANO-EXECUCAO.md` (etapas E01–E20) + `EXEC-STATE.json` (estado)
+ `CHECKPOINT.md` (retomada). Este `AGENTS.md` define o **negócio**; o PLANO define a **ordem e o
critério de pronto**. Conflito de ordem/escopo de etapa → vale o PLANO. Conflito de regra de
negócio → vale este AGENTS.md e, em último caso, o dono.

**Ritual obrigatório de toda sessão:**
1. Ler `EXEC-STATE.json` → descobrir `currentStage`.
2. Ler **somente** a seção dessa etapa no `PLANO-EXECUCAO.md` (+ §2 protocolo, §3 gates, §6 estados, §7 API).
3. Se `in_progress`, ler `CHECKPOINT.md` e retomar do ponto exato — nunca recomeçar.
4. Executar **apenas** a etapa atual. Não antecipar a próxima, não pular, não reescrever etapa `done`.
5. Rodar os comandos de verificação e **colar a saída real**.
6. Fechar: `[x]` no painel §1 e na seção da etapa, `status:"done"` no `EXEC-STATE.json`,
   `CHECKPOINT.md` escrito, commit `feat(E0X): ...` + tag `e0X`.
7. Responder no formato: `✅ ETAPA E0X CONCLUÍDA` → evidência → `⏭️ PRÓXIMA: E0Y` → `❓ Preciso do dono`.
8. Parar e aguardar o dono se houver gate vermelho ou `DEC-xx` bloqueante.

**Proibido:** mock/placeholder/`href="#"` em produção; dado inventado; float em dinheiro;
"pronto" sem saída de comando; `docker compose down -v`; commitar `.env`/dumps/uploads;
mover ou apagar `logo2/`; despejar `logo2/PLANO-RECONSTRUCAO-osvaldo-naval.md` (816 KB) inteiro
no contexto — consultar por seção, apenas quando necessário.

## 1. Missão

Construir, **a partir deste repositório**, um sistema web **completo e melhor que o
sistema atual** da Nautilus Engenharia Naval (também chamado de Osvaldo Naval):
gestão integrada de clientes, embarcações, propostas comerciais, ordens de serviço
(OS), vistorias técnicas, documentos versionados, protocolos com certificadoras,
entregas, financeiro e renovações anuais.

"Melhor que o atual" significa: **paridade funcional total** com o sistema atual
(nenhuma capacidade removida) **+** correções dos problemas conhecidos do legado
(seção 9) **+** as melhorias pedidas pela equipe (seção 8). Não invente escopo novo
sem registrar como decisão; não corte nenhuma capacidade existente sem autorização
do dono.

## 2. Leitura obrigatória (nesta ordem)

1. **Este `AGENTS.md`** por inteiro.
2. **`logo2/SUGESTOES_MELHORIA.md`** — completo. Prioridades da equipe (alertas do
   Osvaldo, fluxo de vistoria, documentos versionados, aprovação externa, entrega
   pelo Lucas, visibilidade de status).
3. **`DESIGN.md`** — especificação visual completa (tokens extraídos das imagens,
   shell, padrões de página/drawer, telas de referência, mobile e gate visual).
   O sistema novo deve ter **a aparência das imagens de `logo2/`** reaplicada via
   esses tokens — leia antes da E01 e de novo na E04/E05.
4. **`logo2/PLANO-RECONSTRUCAO-osvaldo-naval.md`** — auditoria profunda do sistema
   atual (~6.100 linhas). **Não despeje o arquivo inteiro de uma vez.** Leia por
   seções com busca/limite. Seções essenciais:
   - §1 Resumo e prontidão, §3 Inventário de capacidades (CAP-001..025)
   - §4 Jornadas/fluxos (JRN/FLX), §6 Riscos (RISC-001..008)
   - §7 TO-BE: requisitos RF-001..028, RNF-001..012, ADRs, modelo lógico, telas
     SCR-001..020, APIs propostas, testes TST-001..025
   - §8 Roteiro A (construção do zero, TSK-001..024), §9 Roteiro B (migração do legado)
   - §16–§26 auditoria de backend/banco/fluxos; §21 achados críticos (ACH-001..018)
     e decisões; §22 arquitetura recomendada; §23 gates de verificação (G-01..G-13);
     §24 pendências (PEND-001..018)
5. **Imagens em `logo2/`** — abra todas. São **mockups de referência visual do
   sistema-alvo** (layout/identidade), não capturas de dados reais:
   - `logo2/logo-ok.png` — logo oficial: "N" azul-marinho com onda azul→turquesa +
     NAUTILUS / ENGENHARIA NAVAL.
   - `logo2/dashboard.jpeg` — Painel Geral / Visão Executiva (desktop).
   - `logo2/clientes.jpeg` — lista de clientes + drawer "Cadastrar Cliente".
   - `logo2/embarcações.jpeg` — frota + drawer "Cadastrar Embarcação".
   - `logo2/propostas.jpeg` — propostas + drawer "Nova Proposta Comercial".
   - `logo2/ordens de servico.jpeg` — OS + drawer "Nova Ordem de Serviço".
   - `logo2/login-tela.jpg` — tela de login (split: foto de porto/navio + formulário "Acesse a Plataforma" com logo, lembrar-me, esqueci a senha).
   Os valores/pessoas nas imagens são **fictícios, só para layout** — nunca copie
   esses dados como seed/conteúdo real.
6. Se a pasta do sistema atual (legado) estiver acessível na máquina, use-a apenas
   como referência de comportamento (rotas, schema, regras). **Não copie código
   legado sem entender** e nunca leia/expoda `.env`, dumps ou backups.

## 3. O negócio (contexto que você precisa entender)

A Nautilus é uma empresa de **engenharia naval** (Belém/PA). Ela presta serviços
técnicos para armadores e estaleiros; uma embarcação parada por causa de documento
ou certificado vencido é dinheiro perdido para o cliente, então **prazo e
rastreabilidade** são o coração do negócio.

Atores reais do processo:

- **Osvaldo Naval** — diretor e responsável técnico. Não preenche formulário no dia
  a dia: usa o sistema como **cockpit de monitoramento** (celular), focado em
  exceções, gargalos e dinheiro. É "meio esquecido": o sistema precisa gritar para
  ele quando há pendência (sino inteligente, banners, resumo diário).
- **Deisy** — comercial/administrativo. Cadastra clientes e embarcações, emite
  propostas, registra aceite e entrada (sinal), cobra parcelas, revisa documentos.
- **Lucas** — logística/entregas. Imprime, confere e entrega o dossiê final ao
  cliente, registrando comprovante.
- **Técnicos/inspetores** — executam vistorias (medição de espessura por
  ultrassom, linha de eixo, sondagens), croquis, desenhos e relatórios em campo.
- **Financeiro** — contas a receber/pagar, pagamentos, recibos, estornos.

Entidades externas: **Capitania dos Portos / DPC (Marinha do Brasil)** e
**Sociedades Classificadoras** (RBNA, ABS, Lloyd's, Amazon Naval). O sistema
controla os protocolos enviados a elas e as respostas/exigências — **não há
integração por API com certificadoras**: o envio é humano, o sistema registra
remessa, canal, comprovante e resposta.

Serviços típicos (catálogo): Estudo de Estabilidade Intacta e em Avaria (cálculos
e relatório), Plano de Arranjo Geral/Linhas/Estrutural, Vistoria Técnica de Linha
de Eixo e Medição de Espessura por Ultrassom, Acompanhamento do Processo de
Certificação, Relatório de Arqueação, ART (Anotação de Responsabilidade Técnica),
Planos de Segurança, croquis de sondagem, dossiê final.

## 4. Fluxo de ponta a ponta (regra central — preserve a semântica)

```
Cliente + Embarcação (cadastro)
  → Proposta comercial (DS 0XX/AA, itens, desconto, PDF timbrado c/ assinatura)
  → Envio (e-mail anexo / WhatsApp) → Registro de Aceite Formal
      (quem aceitou, quando, por qual meio, contrato assinado anexado,
       situação financeira: sinal / parcial / a faturar)
  → OS gerada automaticamente (OS 0XX/AA), desmembrada em itens de serviço
      (cada item: responsável técnico, prazo, status)
  → Agenda da equipe → vistoria/execução em campo (upload de fotos, croquis,
      relatórios intermediários) → finalizar vistoria notifica o comercial
  → Documentos técnicos versionados (V1, V2, V3...) com revisão e aprovação interna
  → Protocolo externo: remessa (snapshot das versões) à Capitania/Certificadora
      → resposta por documento: aprovado OU exigência (volta para correção,
        novo ciclo, histórico nunca sobrescrito)
  → Arquivos finais aprovados anexados à OS
  → Entrega ao cliente (Lucas: confirma impressão, entrega, recebedor, comprovante)
  → Financeiro em paralelo: recebíveis por proposta/embarcação (sinal, parcelas,
      quitação), pagamentos com comprovante, recibo em PDF, contas a pagar
  → Conclusão/validação final → renovação anual automática (12 meses após o aceite)
```

**Regra de prontidão (a mais importante do sistema):** uma OS só pode ser concluída
quando **todas** as pré-condições estiverem satisfeitas: todos os serviços
concluídos; cada documento com versão revisada e aprovada; aprovação externa
quando aplicável; arquivos finais anexados; entrega comprovada; e saldo financeiro
quitado (tolerância de R$ 0,009). Uma embarcação só conclui quando todas as suas OS
estiverem concluídas/canceladas **e** o saldo estiver quitado. O sistema novo deve
mostrar esses bloqueios de forma explicável ("painel de bloqueios": qual bloqueio,
quem é o responsável, link direto para resolver) — nunca bloquear sem explicar.

## 5. Sistema atual (AS-IS) — o que existe hoje

Stack atual (referência para evolução, não obrigação cega):

| Camada | Tecnologia atual |
|---|---|
| Frontend | React 19 + TypeScript + Vite 6 + Tailwind CSS 4, Motion, Recharts, Lucide |
| Backend | Node.js 22 + Express 4 (monólito modular, SPA servida pelo próprio Express) |
| Banco | PostgreSQL 16 via Drizzle ORM (38 migrations 0000–0037) |
| Auth | express-session + connect-pg-simple, Argon2/bcrypt |
| Arquivos/PDF | Multer (uploads, limite 25 MB), PDFKit/jsPDF, html2canvas, archiver |
| E-mail | Nodemailer (SMTP configurável) |
| Operação | Docker Compose (app :3000 + postgres), healthcheck `/healthz`, Nginx + Certbot no VPS |
| Testes | node:test (8 arquivos / 22 casos), `tsc --noEmit` como lint |

Dimensões auditadas: 21 módulos de rota montados, 127 declarações HTTP, 13 abas na
UI, 46 tabelas no schema Drizzle (48 físicas no banco local), 11 módulos de
permissão. Rotas atuais sob `/api/...`: auth, users, clients, vessels, proposals,
tasks, finance, protocols, critical-pendings, settings, upload, service-orders,
receivables, payables, commitments, certifiers, services, document-library,
dashboard, search, branding.

Abas/módulos atuais: Painel Geral (dashboard), Embarcações, Cadastros (clientes,
certificadoras, serviços), Propostas, Renovações Anuais, Ordens de Serviço,
Tarefas/Agenda, Financeiro, Protocolos & Entregas, Pendências e Compromissos,
Documentos (biblioteca), Configurações (admin-only). Permissões por módulo
(`module_vessels`, `module_proposals`, `module_financial` etc.):
admin = tudo; financeiro = vessels/registrations/commitments/proposals/renewals/
service-orders/financial/protocols; demais papéis = vessels/commitments/tasks/
service-orders/protocols.

Capacidades que **devem existir no sistema novo** (resumo do CAP-001..025 do Plano):
login/logout/sessão/perfil e tema; usuários, papéis, status, permissões e reset de
senha; clientes (CPF/CNPJ, responsável, contatos múltiplos); certificadoras;
catálogo de serviços com preço padrão; embarcações (dimensões LOA/Boca/Pontal/
Calado/Arqueação/Potência, registro, certificadora, área de navegação, material);
propostas (itens qtd × valor unitário, desconto limitado ao subtotal, estados
rascunho/enviado/aprovado/recusado/faturado, numeração oficial sequencial);
aceite formal com evidência; envio por e-mail/WhatsApp com histórico; renovação
anual vinculada à proposta de origem; OS com itens, responsáveis, prazos,
comentários por item e eventos; agenda (hoje/semana/próximos/histórico, fuso
America/Sao_Paulo); documentos versionados com revisão/aprovação; protocolos com
remessas/respostas/exigências e ciclos; arquivos finais e suplementares; entregas
com comprovante e validação final; financeiro completo (receber/pagar, categorias,
fornecedores, lançamentos, anexos de NF/recibo/boleto com comprovante, estornos com
motivo, recibo PDF sequencial, CSV com valor bruto ISO + formatado BRL); compromissos
com responsáveis/destinatários/anexos/notificações; dashboard executivo com
pipeline, prazos, carga e indicadores; busca global autorizada (cliente,
embarcação, proposta, OS, documento, protocolo); biblioteca documental (pastas,
arquivo, dono da pasta, auditoria); notificações (sino inteligente: vermelho =
crítico, laranja = em execução, roxo = documento p/ revisão, âmbar = normal, com
tooltip-resumo e badge); configurações (SMTP, branding/logo, assinatura),
backup/restore administrativos auditados.

Detalhes financeiros que importam: dinheiro sempre decimal exato (nunca
float/`Number`); NF única por (emitente, número, série); pagamento inativo/estornado
não abate saldo; saldo = original − pagamentos ativos; status do recebível
PENDENTE/PARCIAL/PAGO derivado dos pagamentos; número de recibo sequencial seguro
contra concorrência; apenas admin exclui lançamento financeiro; notificações de
pagamento/NF/estorno para admin+financeiro.

## 6. Telas e identidade visual (alvo de design)

A especificação visual completa — tokens, shell, padrões de página/drawer, telas de
referência, mobile e o **gate visual** (prints desktop/mobile aprovados pelo dono
antes de avançar) — está em **`DESIGN.md`** (§9). Leia-a junto deste arquivo.
Use as imagens de `logo2/` como referência de layout e evolua a partir delas
(direção do Plano §7.10–7.11: telas/rotas SCR-001..020: login, overview, clients,
vessels, registrations, proposals, renewals, service-orders, detalhe da OS,
agenda, documents, protocols, deliveries, finance, commitments, team,
notifications, settings, profile, search).

Identidade: barra lateral **azul-marinho escuro** com logo Nautilus no topo;
conteúdo em fundo claro com cards brancos arredondados; acento **teal/azul-petróleo**
nos botões e destaques; busca global no topo, sino de notificações com badge e menu
do usuário à direita. Padrões a seguir nas telas:

- Título da página + breadcrumb (ex.: "Cadastros › Clientes"); lista buscável/
  filtrável/paginada à esquerda ou em tabela; **formulários de cadastro em drawer/
  painel lateral direito** (como nos mockups de Clientes, Embarcação, Proposta, OS),
  com seções agrupadas e campos obrigatórios marcados.
- Chips de status com cores **consistentes em todo o sistema** (vermelho pendente/
  urgente, laranja em execução/atrasado, amarelo em revisão, verde
  aprovado/concluído, azul aguardando externo) — e **nunca cor como único indicador**
  (sempre ícone/texto junto, acessibilidade).
- Dashboard executivo: cards de Faturamento & Contratos, Embarcações em Andamento,
  OS Ativas, Protocolos Externos; **kanban resumido do pipeline de OS**
  (Aguardando Agendamento → Vistoria em Execução → Elaboração Documental → Análise
  Externa/Protocolo → Aguardando Entrega); Status Financeiro & Fluxo de Caixa com
  gráfico; tabela "Alertas & Prontidão — Bloqueios de Conclusão" (OS, embarcação,
  bloqueio, status, responsável); próximos compromissos/agenda; arquivos recentes
  da biblioteca.
- Timeline visual da OS (Cadastro → Aceite → Execução → Revisão → Envio → Aprovação
  → Entrega) com data/hora e ator de cada etapa; kanban operacional de OS por etapa.
- Mobile first para Osvaldo/técnicos: cockpit executivo (saldo a receber, entradas
  do mês, radar de exceções, frota ativa), botões grandes de toque, upload pela
  câmera, navegação inferior (bottom nav). Desktop denso e produtivo para
  comercial/financeiro.
- Toda tela com estados: loading, vazio, erro, sucesso, sem-permissão (e offline se
  aplicável); foco visível, labels, navegação por teclado, contraste WCAG 2.2 AA.

## 7. Arquitetura obrigatória do sistema novo (TO-BE)

Decisões já tomadas no Plano (§7.4, §22) — siga-as, salvo ADR explícito em contrário:

1. **Monólito modular** (deploy simples: frontend + API + PostgreSQL via Docker
   Compose, healthcheck `/healthz`). Nada de microserviços prematuros.
2. **PostgreSQL relacional** com FKs, constraints, índices e migrations versionadas
   e imutáveis. JSON só para metadados não críticos (nunca substitua entidades com
   ciclo de vida próprio por array JSON — ex.: itens de proposta viram tabela).
3. **Domínio primeiro:** entidades, invariantes, máquinas de estado e transações
   antes das telas. Entidades conceituais (Plano §22.3): User, Role, Permission,
   Client, Contact, Vessel, Certifier, ServiceCatalogItem, Proposal, ProposalItem,
   ProposalAcceptance, ProposalDispatch, ServiceOrder, ServiceOrderItem,
   Assignment, Schedule, WorkEvent, TechnicalDocument, DocumentVersion,
   DocumentReview, ExternalProtocol, ProtocolCycle/Dispatch/Response,
   ApprovedFinalFile, Delivery/Dispatch, Receivable, Payment, Receipt, Payable,
   Supplier, FinancialCategory, LedgerEntry, Reversal, Commitment, Notification,
   StoredFile, Folder, AuditEvent, SystemSetting.
4. **Ledger financeiro append-only:** correção por estorno/contra-lançamento, nunca
   edição silenciosa; `NUMERIC(12,2)`/decimal exato; dinheiro trafega como string
   decimal. UUIDs, timestamps UTC, agenda em America/Sao_Paulo, CPF/CNPJ normalizado.
5. **Máquinas de estado explícitas** com transições validadas no servidor
   (Plano §22.4): Proposta, OS, Documento, Protocolo, Entrega, Recebível e Pagável.
   Status como enum/domínio — nunca texto livre.
6. **Idempotência e concorrência:** `Idempotency-Key` persistida em comandos
   críticos (aceite, pagamento, estorno, recibo, protocolo, entrega, conclusão);
   numeração de proposta/OS/recibo por **sequência atômica** (nunca `COUNT(*)`+1);
   lock otimista (`version`) ou transacional em saldos e transições; retentativa
   nunca duplica pagamento/recibo/remessa.
7. **Histórico imutável:** aceite, versões de documento, remessas de protocolo
   (snapshot exato do que foi enviado), respostas externas, pagamentos, estornos e
   entregas preservam autoria, timestamp, correlação e evidência. Nova versão de
   documento **não altera** a anterior. Exclusão lógica (soft delete) em registros
   operacionais/financeiros/documentais.
8. **Arquivos privados:** serviço único de storage; validação por extensão **e**
   MIME real/assinatura, limite 25 MB, hash (SHA-256), quarentena/antivírus,
   download sempre autenticado e autorizado (conhecer a URL nunca basta), sem
   path traversal.
9. **Outbox transacional** para e-mail/notificações com deduplicação e retentativa
   limitada (SMTP fora do ar não pode perder nem duplicar aviso).
10. **Segurança server-side sempre:** RBAC por módulo + permissão por ação/recurso,
    *deny-by-default*; ocultar botão na UI **não** é controle de segurança. Sessão
    com regenerate no login, cookie HttpOnly/SameSite/Secure, CSRF, CSP, rate limit
    (compartilhado, não em memória volátil), auditoria append-only de ações
    administrativas/financeiras/documentais (ator, ação, recurso, correlationId,
    diff sanitizado). Reset de senha: token único com prazo; **nunca** devolver
    senha temporária em JSON; troca obrigatória no primeiro acesso. Bootstrap sem
    credencial padrão hardcoded.
11. **API versionada e tipada:** `/api/v1/...` (contratos propostos no Plano
    §7.12), erro uniforme `{code, message, details?, correlationId}`, paginação
    `page/pageSize/total/totalPages`, datas ISO-8601, eventos de domínio com
    `event_id` (proposal.accepted, document.version.created, payment.recorded...).
12. **Observabilidade:** logs estruturados sem segredos, correlationId ponta a ponta.
    Segredos (SESSION_SECRET, DATABASE_URL, SMTP) jamais em log, resposta, seed ou
    backup público.

## 8. Melhorias obrigatórias sobre o atual ("melhor que o atual")

Além da paridade, entregue pelo menos:

- **Alertas para o Osvaldo:** dashboard por perfil com banner de urgentes (>24h),
  modal/resumo ao login com críticas, sino inteligente por categoria (cores +
  tooltip + animações contidas), central de notificações com abas
  Críticos/Pendentes/Informações e ação direta na notificação (ex.: "Aceitar
  Vistoria"), notificações push do navegador (Web Push) e resumo diário
  ("Hoje você tem: 2 vistorias, 3 documentos, 1 entrega; atrasadas em vermelho").
- **Fluxo de vistoria:** iniciar vistoria registra timestamp e notifica
  automaticamente Deisy/comercial; timer de duração com alerta se exceder o
  estimado; botões rápidos **Anexar Documento** (upload múltiplo com comentário,
  categorizado: fotos/relatórios/certificados) e **Finalizar Vistoria** (notifica
  e libera a próxima etapa).
- **Central de documentos:** tela única com filtros (OS, cliente, tipo, status,
  data), busca, preview de PDF sem baixar; timeline de versões V1→V2→V3 com autor,
  data, comentário, origem e status; "Baixar para Editar" → "Upload Nova Versão"
  incrementa automaticamente mantendo histórico; badge ATUAL na versão vigente.
- **Aprovação externa:** status claros (Aguardando Envio, Em Análise Externa,
  Aprovado, Exigência); registro de resposta em 1 modal (aprovação/exigência +
  motivo + anexo + nº de protocolo); **notificações em cascata** (Osvaldo marca
  aprovado → Deisy e Lucas são avisados → OS avança).
- **Entrega (Lucas):** checklist com dupla confirmação — confirmar impressão
  (data/hora automática) e confirmar entrega (recebedor, meio, comprovante
  opcional); tela de entregas realizadas filtrável por período.
- **Visibilidade:** kanban de OS por etapa + timeline completa por OS + ficha 360°
  (cliente/embarcação/OS com tudo relacionado) + painel de bloqueios com
  responsável e ação para resolver (SUG-001/002 do Plano).
- **Agenda:** calendário/lista hoje-semana-próximos-histórico com alerta de
  conflito, timezone visível e carga por pessoa.
- **Financeiro:** explicação de saldo ("por que este saldo?"), conciliação
  assistida lançamento↔recebível (sem vincular ambiguous por aproximação),
  lembretes de renovação/vencimento configuráveis, indicadores do dashboard com
  fórmulas documentadas e reconciliadas com os lançamentos.
- **Busca global** agrupada e **autorizada por recurso** (sem vazar registro que o
  usuário não pode ver); auditoria pesquisável.
- **UX/performance:** paginação server-side em tudo (nunca carregar tabela inteira
  no dashboard), índices nas consultas frequentes, cache curto onde fizer sentido,
  feedback imediato (toasts, spinner, botão desabilitado contra duplo envio,
  confirmação em ação destrutiva), atalhos de teclado úteis (Ctrl+N nova OS,
  Ctrl+F buscar, Esc fechar modal).

## 9. O que NÃO copiar do legado (erros conhecidos — ACH-001..018)

- Massa de dados fictícia de seed/demo (`initialData.ts` e afins) — ambiente demo
  é isolado e marcado DEMO; produção só com dados reais.
- Botões/links placeholder (`#`), PDFs de exemplo, telas sem backend por trás.
  Toda ação visível deve chamar API real (gate G-04).
- Fallbacks de UI que inventam nome/status/valor quando o dado falta — use estado
  explícito de "dado ausente" e contratos tipados.
- Dinheiro com `Number`/float; numeração por contagem de registros; status em texto
  livre; itens de proposta em array JSON; tabelas/os caminhos duplicados de
  protocolos (legado + integrado) — no novo, **um único** fluxo de
  documento/remessa/resposta.
- Nome+ID duplicados nos registros (denormalização frágil) e múltiplas tabelas de
  arquivo sem ACL/serviço único de storage.
- Senha temporária devolvida no JSON de reset; rate limit só em memória; seed com
  senha inicial hardcoded conhecida; sessão sem regenerate.
- Backup/restore/wipe destrutivos sem salvaguarda: wipe exige reautenticação,
  preview de impacto, backup verificado, dupla confirmação e auditoria. Restore
  só em ambiente isolado/validado primeiro.
- `financial_status_history` e divergências de migrations do legado (38 SQL ×
  32 journal × 16 hashes sem correspondência): **não tente reusar o histórico de
  migrations do legado** — faça baseline novo e, se migrar dados, siga o Roteiro B
  do Plano (dry-run, relatório de órfãos/duplicados, reconciliação de contagens,
  FKs, hashes de arquivos e totais financeiros; pagamento sem recebível inequívoco
  fica sem alocação até conciliação humana).
- Dependência `@google/genai` do legado: só manter se houver uso real comprovado;
  senão remover (PEND-011).

## 10. Execução por fatias (como você deve trabalhar)

Você não deve pedir ao dono para fatiar o trabalho. Planeje, execute fatia por
fatia, teste cada uma e siga até o fim. Ordem recomendada (expansão do Roteiro A):

1. **Bootstrap:** estrutura do repo (este repo hoje contém só `AGENTS.md` e
   `logo2/` — **não mova nem apague `logo2/`**, é a referência; exclua-a do build),
   CI/build, Docker Compose (app+Postgres, `/healthz`), `.env.example`, lint/test.
2. **Schema inicial + migrações limpas** em banco descartável; entidades centrais.
3. **Identidade e acesso:** sessões, RBAC por módulo/ação, usuários, reset seguro.
4. **Cadastros:** clientes, certificadoras, catálogo de serviços, embarcações.
5. **Comercial:** propostas (decimal, desconto, numeração atômica, PDF timbrado com
   assinatura), aceite formal idempotente, envio e-mail/WhatsApp, renovação anual.
6. **Operações:** OS + itens (importados da proposta), máquina de estados, agenda,
   atribuições, comentários, eventos/timeline.
7. **Documentos:** versionamento imutável, revisão/aprovação, biblioteca com ACL.
8. **Protocolos:** remessas com snapshot, respostas/exigências/ciclos, arquivos finais.
9. **Entregas e prontidão:** checklist do Lucas, entregas parciais/suplementares,
   validação final e painel de bloqueios.
10. **Financeiro:** recebíveis/pagamentos/estornos/recibos (idempotentes),
    contas a pagar com lock, categorias/fornecedores, anexos fiscais, CSV/PDF.
11. **Colaboração:** compromissos, notificações/sino inteligente/push, busca global,
    dashboard executivo + mobile.
12. **Admin/operação:** settings/SMTP/branding, auditoria pesquisável, relatórios,
    backup/restore **ensaiado** (restore demonstrado em ambiente limpo antes de
    liberar — gate G-12), hardening de segurança/a11y/performance.
13. **Migração de dados (só com autorização):** Roteiro B do Plano §9 — nunca
    apagar a origem; corte em janela aprovada com rollback ensaiado.

Regras de trabalho:

- **Checkpoint a cada fatia:** ao terminar, registre em `CHECKPOINT.md` (na raiz):
  o que foi feito, arquivos, testes executados com saída real, próximo passo exato
  e bloqueios. Se a conversa cair, a retomada começa do checkpoint — nunca recomeçar
  do zero nem refazer o que já passou nos testes.
- **Evidência, não promessa:** rode lint (`tsc --noEmit`), testes e build de cada
  fatia e mostre comando + resultado. "Pronto" só com saída real de teste.
- **Testes mínimos por domínio** (expanda os TST-001..025 do Plano): login/sessão
  revogada, matriz RBAC allow/deny por endpoint (chamada direta sem permissão deve
  falhar), CPF/CNPJ, cálculo de proposta em decimal, aceite concorrente duplicado,
  agenda/timezone, pagamento parcial/total/estorno/duplicidade e concorrência de
  saldo, imutabilidade de versão/remessa, ciclo de exigência→correção→aprovação,
  entrega parcial não concluindo OS, bloqueios de prontidão, upload malicioso e
  download não autorizado, backup/restore íntegro. Inclua E2E das jornadas
  críticas (JRN-001..008) antes do aceite.
- **Produção intocada:** trabalhe em ambiente novo/isolado (banco descartável).
  Nada de acessar banco real, VPS ou rodar wipe/restore/migração destrutiva sem
  autorização expressa e separada do dono.
- **Segredos e dados:** nunca commitar `.env`, dumps, backups, uploads reais ou
  dados pessoais/financiais. Este repositório é **público**: antes de qualquer
  push, confira `git status`/arquivos staged um por um. Use `.env.example` com
  valores fictícios. (Recomende ao dono tornar o repo privado quando o código do
  sistema entrar.)
- **Nunca** `docker compose down -v` (apaga o banco). Atualização de produção, no
  padrão atual, é: backup automático datado (DB + uploads) → pull → rebuild →
  migrate → healthcheck. Siga esse espírito no novo deploy.

## 11. Pendências que dependem de decisão do dono

Quando bater nestes pontos, **não invente silenciosamente**: implemente com a regra
mais segura, registre como ADR/TODO explícito e pergunte ao dono com a pergunta
exata. (Plano §10/§24: PEND-001..018.)

- Numeração oficial (DS/OS), validade de proposta, limites de desconto,
  arredondamento e regra de renovação/aditivo/cancelamento.
- Máquina de estados completa da OS: exceções, reabertura, cancelamento motivado.
- Processo por certificadora/órgão: canais, evidências exigidas, prazos, quem
  confirma cada etapa.
- Regras de prontidão/entrega parcial/suplementar e exceções de conclusão.
- Regras contábeis: competência, estorno, conciliação, fechamento de período.
- Matriz final de papéis/cargos e segregação de funções (quem aprova o próprio
  trabalho? quem pode estornar? quem exclui lançamento?).
- Ambiente de produção (VPS/domínio/TLS/SMTP/storage), RPO/RTO de backup.
- Privacidade/LGPD: retenção, anonimização e exclusão (física vs. lógica).

## 12. Convenções rápidas

- TypeScript estrito em tudo; domínio (entidades/estados/cálculos) separado de
  framework e testável sem HTTP/banco.
- Nomes de domínio em português claro quando forem da regra de negócio
  (embarcação, proposta, OS, protocolo); código/rotas podem ser EN técnicos, mas
  textos de UI sempre PT-BR.
- Dinheiro: decimal com 2 casas, exibido `R$ 1.234,56`; nunca float.
- Datas: ISO-8601 UTC no banco; agenda exibida em America/Sao_Paulo.
- Sem comentários longos de "raciocínio" no código; código autoexplicativo.
- README na raiz deve explicar: como rodar (dev e Docker), variáveis de ambiente
  (só nomes), como testar e como fazer backup/restore.

## 13. Primeira tarefa (kickoff)

1. Ler `EXEC-STATE.json` e a etapa `currentStage` em `PLANO-EXECUCAO.md`.
2. Ler o material de referência da seção 2 **sob demanda** (SUGESTOES completo; plano de auditoria
   por seção; imagens de `logo2/` como alvo visual — dados delas são fictícios).
3. Executar a etapa corrente inteira (na primeira vez, **E01 — Bootstrap**), com build/lint/testes
   verdes e `/healthz` + `/readyz` respondendo em banco descartável.
4. Fechar pelo rito da seção 0 (marcação tripla + CHECKPOINT + commit/tag + anúncio da próxima).
5. Seguir etapa por etapa até E19 (go-live). E20 só com autorização expressa e separada.

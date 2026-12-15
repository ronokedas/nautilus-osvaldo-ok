# Plano de Reconstrução Evolutiva — Osvaldo Naval / Nautilus

## Sumário

1. [Resumo e prontidão](#1-resumo-e-prontidão)
2. [Escopo, cobertura e registro de execução](#2-escopo-cobertura-e-registro-de-execução)
3. [Inventário de capacidades](#3-inventário-de-capacidades)
4. [Jornadas e fluxos AS-IS](#4-jornadas-e-fluxos-as-is)
5. [Matriz de intenção e sugestões](#5-matriz-de-intenção-e-sugestões)
6. [Piores cenários e riscos](#6-piores-cenários-e-riscos)
7. [TO-BE — requisitos e arquitetura](#7-to-be--requisitos-e-arquitetura)
8. [Roteiro A — Construção do zero](#8-roteiro-a--construção-do-zero)
9. [Roteiro B — Transição do legado](#9-roteiro-b--transição-do-legado)
10. [Pendências isoladas](#10-pendências-isoladas)
11. [Auditoria adversarial](#11-auditoria-adversarial)
12. [Rastreabilidade mínima](#12-rastreabilidade-mínima)
13. [Registro de execução e retomada](#13-registro-de-execução-e-retomada)
14. [Registro de IDs e glossário](#14-registro-de-ids-e-glossário)
15. [Verificação final](#15-verificação-final)
16. [Auditoria integral aprofundada](#16-auditoria-integral-aprofundada--critério-de-verdade-funcional)
17. [Banco de dados real](#17-banco-de-dados-real--catálogo-e-dicionário)
18. [Migrações e divergência de histórico](#18-migrações-e-divergência-de-histórico)
19. [Fluxos de ponta a ponta](#19-fluxos-de-ponta-a-ponta--modelo-as-is-confirmado-no-código)
20. [Segurança, integrações e operação](#20-segurança-integrações-armazenamento-e-operação)
21. [Achados críticos e decisões](#21-achados-críticos-e-decisões-para-o-sistema-novo)
22. [Arquitetura recomendada](#22-arquitetura-recomendada-para-reconstrução-real)
23. [Plano de verificação](#23-plano-de-verificação-funcional-e-técnico-da-reconstrução)
24. [Pendências da auditoria profunda](#24-pendências-atualizadas-após-a-auditoria-profunda)
25. [Registro da segunda auditoria](#25-registro-de-execução--segunda-auditoria)
26. [Conclusão e prontidão](#26-conclusão-revisada-e-critério-de-prontidão)
27. [Auditoria de interface e integração](#27-auditoria-aprofundada-de-interface-ações-e-integração-com-backend)
28. [Contratos HTTP](#28-inventário-completo-dos-contratos-http-declarados-no-código)
29. [Scripts e testes legados](#29-scripts-artefatos-e-testes-legados--classificação-e-riscos)
30. [Pendências frontend/backend](#30-novas-pendências-derivadas-do-cruzamento-frontend-backend)
31. [Critério de conclusão da etapa](#31-critério-de-conclusão-desta-etapa-de-auditoria)
32. [Persistência e autorização](#32-rastreamento-de-persistência-e-autorização--domínios-críticos)
33. [Biblioteca documental e isolamento](#33-auditoria-aprofundada--biblioteca-documental-e-isolamento-por-proprietário)
34. [Autenticação, sessão e usuários](#34-auditoria-aprofundada--autenticação-sessão-e-gestão-de-usuários)
35. [Pendências da inspeção direta](#35-pendências-adicionadas-após-inspeção-direta)
36. [Financeiro e operações administrativas](#36-auditoria-aprofundada--contas-a-pagar-contas-a-receber-e-operações-administrativas)
37. [Reconciliação frontend → API](#37-reconciliação-frontend--api--mapa-de-integração-estática)
38. [Aceite de proposta e consistência de workflow](#38-auditoria-aprofundada--aceite-de-proposta-geração-de-os-e-consistência-de-workflow)
39. [Permissões, dashboard, busca e compromissos](#39-auditoria-aprofundada--permissões-por-módulo-dashboard-busca-e-compromissos)
40. [Cadastros mestres](#40-auditoria-aprofundada--cadastros-mestres-clientes-embarcações-serviços-e-certificadoras)
41. [Prontidão, anexos e proveniência](#41-auditoria-aprofundada--invariantes-de-prontidão-anexos-e-proveniência-de-arquivos)
42. [Auditoria de segredos e configuração de deploy](#42-auditoria-de-segredos-e-configuração-de-deploy--achados-redigidos)
43. [Histórico de migrações e evolução do domínio](#43-auditoria-aprofundada--histórico-de-migrações-e-evolução-do-domínio)
44. [Tarefas, agenda, uploads e usuários](#44-auditoria-aprofundada--tarefas-agenda-uploads-e-ciclo-de-vida-de-usuários)
45. [Ciclo externo de protocolos e certificadoras](#45-auditoria-aprofundada--ciclo-externo-de-protocolos-e-certificadoras)
46. [Autorização e XSS no relatório da OS](#46-auditoria-aprofundada--autorização-e-xss-no-relatório-da-os)
47. [Transições de OS, revisão e rotas legadas](#47-auditoria-aprofundada--transições-de-os-revisão-técnica-e-rotas-legadas)
48. [Verificação controlada da suíte unitária](#48-verificação-controlada--suíte-unitária-existente)
49. [Inventário estrutural de controles JSX](#49-inventário-estrutural-da-interface--controles-jsx-e-eventos)
50. [Ledger financeiro e bypass de contas a pagar](#50-auditoria-aprofundada--ledger-financeiro-estornos-e-bypass-de-contas-a-pagar)
51. [Verificação TypeScript e build isolado](#51-verificação-controlada--typescript-e-build-de-produção-isolado)
52. [Reconciliação quantitativa dos módulos HTTP](#52-reconciliação-quantitativa-dos-módulos-http)
53. [Ciclo comercial e renovações](#53-auditoria-aprofundada--ciclo-comercial-aceite-renovações-e-prova-de-entrega-da-proposta)
54. [Backup, restore e rotina cron](#54-auditoria-aprofundada--ux-administrativa-de-backup-restore-e-rotina-cron)
55. [Bootstrap HTTP e segurança global](#55-auditoria-aprofundada--bootstrap-http-middleware-e-postura-de-segurança-global)
56. [Separação de capacidades reais e manuais](#56-separação-de-capacidades-reais-protótipos-e-ações-manuais-da-interface)
57. [Divergência crítica do backup/restore/wipe](#57-achado-crítico--backup-restore-wipe-não-cobrem-o-schema-real)
58. [Ações referenciais e unicidade física](#58-catálogo-físico--ações-on-deleteon-update-e-unicidade-real)
59. [Dicionário físico de defaults](#59-dicionário-físico--defaults-e-nulabilidade-por-coluna)
60. [Reconciliação de tabela órfã — financial_status_history](#60-reconciliação-de-tabela-órfã--financial_status_history)
61. [Auditoria adicional — configuração, contas a pagar e numeração](#61-auditoria-adicional--configuração-administrativa-contas-a-pagar-e-numeração-de-documentos)
62. [Autorização por proprietário na biblioteca documental](#62-auditoria-de-autorização-por-proprietário--biblioteca-documental)
63. [Uploads legados e escopo da agenda de equipe](#63-auditoria-de-uploads-legados-e-escopo-da-agenda-de-equipe)
64. [Integridade de encerramento e campos financeiros da embarcação](#64-integridade-de-encerramento-e-campos-financeiros-derivados-da-embarcação)
65. [Busca global e autorização por recurso](#65-busca-global--escopo-por-módulo-versus-escopo-por-recurso)
66. [Autenticação, sessão e proteção contra login](#66-autenticação-sessão-e-proteção-contra-tentativas-de-login)
67. [Gestão de usuários e auditoria administrativa](#67-gestão-de-usuários--autorização-de-diretório-e-consistência-das-permissões)
68. [Compromissos e pendências — escopo, notificações e anexos](#68-compromissos-e-pendências--coleções-globais-notificações-e-anexos)
69. [Catálogo de serviços e dashboard](#69-catálogo-de-serviços-e-dashboard--validação-monetária-e-isolamento-por-escopo)
70. [Clientes e certificadoras — exposição e duplicidade](#70-cadastros-de-clientes-e-certificadoras--exposição-de-dados-e-concorrência-de-duplicidade)
71. [Ordens de serviço — autorização e transições](#71-ordens-de-serviço--autorização-incompleta-em-listagens-detalhe-relatório-e-ações)
72. [Protocolos — autorização por OS e destinatários](#72-protocolos--autorização-por-os-e-exposição-de-destinatários)
73. [Financeiro — envio de recibos e destinatários](#73-financeiro--envio-de-recibos-e-destinatário-informado-pelo-cliente-http)
74. [Matriz de perímetro HTTP e guards](#74-matriz-de-perímetro-http--guards-aplicados-no-bootstrap-e-no-router)
75. [Dicionário físico integral do PostgreSQL local](#75-dicionário-físico-integral--todas-as-colunas-do-postgresql-local)
76. [Verificação estrutural e consistência das pendências](#76-verificação-estrutural-do-documento-e-consistência-do-registro-de-pendências)
77. [Reconciliação AST Drizzle × catálogo físico](#77-reconciliação-ast-drizzle--catálogo-físico--colunas-ausentes-do-schema)
78. [Proveniência das colunas e estado das migrations](#78-proveniência-das-colunas-e-estado-das-migrations)
79. [Rastreabilidade de equipe, navegação e agenda](#79-rastreabilidade-de-equipe-navegação-e-agenda--controles-visíveis-e-contratos-reais)
80. [Rastreabilidade comercial — propostas, aceite e compartilhamento](#80-rastreabilidade-comercial--propostas-aceite-e-compartilhamento)
81. [Renovações anuais — contrato de data-base e elegibilidade](#81-renovações-anuais--contrato-de-data-base-e-elegibilidade)
82. [Ordens de serviço — ações do dossiê e remessa de entrega](#82-ordens-de-serviço--ações-do-dossiê-e-remessa-de-entrega)
83. [Embarcações — cadastro, detalhe, ações financeiras e persistência assíncrona](#83-embarcações--cadastro-detalhe-ações-financeiras-e-persistência-assíncrona)
84. [Ordens de serviço — quadro Kanban, filtros terminais e atualização da coleção](#84-ordens-de-serviço--quadro-kanban-filtros-terminais-e-atualização-da-coleção)
85. [Protocolos & Entregas — listagem, remessas, respostas externas e documentos finais](#85-protocolos--entregas--listagem-remessas-respostas-externas-e-documentos-finais)
86. [Financeiro — recebíveis, pagáveis, lançamentos, baixas e recibos](#86-financeiro--recebíveis-pagáveis-lançamentos-baixas-e-recibos)
87. [Pendências e compromissos — visibilidade, atribuição, notificações e anexos](#87-pendências-e-compromissos--visibilidade-atribuição-notificações-e-anexos)
88. [Dashboard executivo — pipeline, ações recomendadas e visões desktop/mobile](#88-dashboard-executivo--pipeline-ações-recomendadas-e-visões-desktopmobile)
89. [Inventário reconciliado dos handlers HTTP — 21 módulos e 127 declarações](#89-inventário-reconciliado-dos-handlers-http--21-módulos-e-127-declarações)
90. [Contratos de autenticação, usuários e cadastros mestres — 21 handlers](#90-contratos-de-autenticação-usuários-e-cadastros-mestres--21-handlers)
91. [Contratos de compromissos, pendências críticas, dashboard e biblioteca documental — 17 handlers](#91-contratos-de-compromissos-pendências-críticas-dashboard-e-biblioteca-documental--17-handlers)
92. [Contratos financeiros — lançamentos, contas a pagar, exportação e recibos — 16 handlers](#92-contratos-financeiros--lançamentos-contas-a-pagar-exportação-e-recibos--16-handlers)
93. [Contratos comerciais — propostas, aceite, entrega por e-mail e renovações — 13 handlers](#93-contratos-comerciais--propostas-aceite-entrega-por-e-mail-e-renovações--13-handlers)
94. [Contratos de protocolos externos — remessas, respostas, arquivos finais e entrega — 12 handlers](#94-contratos-de-protocolos-externos--remessas-respostas-arquivos-finais-e-entrega--12-handlers)
95. [Contratos de recebíveis, emissão persistida de recibo e busca global — 6 handlers](#95-contratos-de-recebíveis-emissão-persistida-de-recibo-e-busca-global--6-handlers)
96. [Contratos de OS — coleção, notificações, itens, agenda e dossiê — 11 handlers](#96-contratos-de-os--coleção-notificações-itens-agenda-e-dossiê--11-handlers)
97. [Contratos de OS — vistoria, versões, revisão, aprovação, entregas e encerramento — 15 handlers](#97-contratos-de-os--vistoria-versões-revisão-aprovação-entregas-e-encerramento--15-handlers)
98. [Contratos administrativos — configurações, SMTP, backup, restore e wipe — 6 handlers](#98-contratos-administrativos--configurações-smtp-backup-restore-e-wipe--6-handlers)
99. [Contratos de agenda legada, tarefas, storage genérico e embarcações — 10 handlers](#99-contratos-de-agenda-legada-tarefas-storage-genérico-e-embarcações--10-handlers)
100. [Auditoria da suíte existente — 22 testes unitários executados](#100-auditoria-da-suíte-existente--22-testes-unitários-executados)
101. [Isolamento de testes funcionais — bloqueio de segurança e plano executável](#101-isolamento-de-testes-funcionais--bloqueio-de-segurança-e-plano-executável)
102. [Reconciliação definitiva do perímetro HTTP — 21 mounts globais × guards locais](#102-reconciliação-definitiva-do-perímetro-http--21-mounts-globais--guards-locais)
103. [Rastreabilidade frontend → API — consumidores reais, rotas sem uso e divergências residuais](#103-rastreabilidade-frontend--api--consumidores-reais-rotas-sem-uso-e-divergências-residuais)
104. [Reconciliação de máquinas de estado — OS, protocolos, entregas, propostas e tipagem](#104-reconciliação-de-máquinas-de-estado--os-protocolos-entregas-propostas-e-tipagem)
105. [Reconciliação financeira transversal — recebíveis, pagáveis, ledger, aceite e encerramento de embarcação](#105-reconciliação-financeira-transversal--recebíveis-pagáveis-ledger-aceite-e-encerramento-de-embarcação)
106. [Proveniência e ciclo de vida de arquivos — uploads, versões, anexos, remessas, backup e limpeza](#106-proveniência-e-ciclo-de-vida-de-arquivos--uploads-versões-anexos-remessas-backup-e-limpeza)
107. [Segurança operacional e cadeia de deploy — autenticação, sessão, build, seeds e backups](#107-segurança-operacional-e-cadeia-de-deploy--autenticação-sessão-build-seeds-e-backups)
108. [Inventário de variáveis e segredos — origem, consumidores e exposição em backup](#108-inventário-de-variáveis-e-segredos--origem-consumidores-e-exposição-em-backup)
109. [Matriz consolidada de riscos e bloqueadores P0/P1 — evidência, dependência e aceite](#109-matriz-consolidada-de-riscos-e-bloqueadores-p0p1--evidência-dependência-e-aceite)
110. [Blueprint técnico TO-BE — arquitetura, módulos, contratos, dados, segurança e operação](#110-blueprint-técnico-to-be--arquitetura-módulos-contratos-dados-segurança-e-operação)
111. [Pré-flight de contenção — dados versionados, backups, Docker build context e sequência segura](#111-pré-flight-de-contenção--dados-versionados-backups-docker-build-context-e-sequência-segura)
112. [Reconciliação documental das migrations e preparação fail-closed do harness HTTP isolado](#112-reconciliação-documental-das-migrations-e-preparação-fail-closed-do-harness-http-isolado)
113. [Harness HTTP em cópia descartável, execução dos 127 handlers e reconciliação por objeto das migrations](#113-harness-http-em-cópia-descartável-execução-dos-127-handlers-e-reconciliação-por-objeto-das-migrations)
114. [Ampliação de runtime HTTP — ACL por recurso, concorrência e ciclo integrado de protocolo e entrega](#114-ampliação-de-runtime-http--acl-por-recurso-concorrência-e-ciclo-integrado-de-protocolo-e-entrega)
115. [Fechamento da fase segura — base de reconstrução, direção de UX e decisões reservadas](#115-fechamento-da-fase-segura--base-de-reconstrução-direção-de-ux-e-decisões-reservadas)

> A primeira etapa (seções 1–15) foi uma inspeção estática seletiva. A segunda etapa (seções 16–26) aprofundou código, contratos, modelo e banco local em 08/12/2026; executou somente consultas de catálogo em transação READ ONLY e verificações de estado. A terceira etapa (seções 27–47) aprofundou integração frontend/backend, autorização, sessão, financeiro, aceite comercial, workflow de OS, permissões, cadastros mestres, proveniência de arquivos, configuração, segredos, migrações, tarefas, agenda, protocolos externos, segurança do relatório e transições de OS por inspeção estática. A quarta etapa (seção 48) executou apenas a suíte unitária declarada: 22 testes passaram, sem conexão a banco/SMTP ou mutações de negócio. O carregador dotenv injetou 7 variáveis em processos de teste e consultas READ ONLY posteriores; os valores não foram exibidos nem inspecionados manualmente. A quinta etapa (seção 49) fez inventário AST dos controles interativos JSX, sem acioná-los. A sexta etapa (seção 50) aprofundou o ledger financeiro e os cruzamentos entre rotas genéricas e contas a pagar. A sétima etapa (seção 51) executou TypeScript e build de produção isolado em C:\\Temp, sem sobrescrever dist. A oitava etapa (seção 52) reconciliou quantitativamente as 127 declarações HTTP nos 21 módulos. A nona etapa (seção 53) aprofundou o ciclo comercial, aceite, renovações e entrega de propostas. A décima etapa (seção 54) auditou backup/restore e script cron apresentado na UI. A décima primeira etapa (seção 55) auditou bootstrap HTTP, sessões e postura de segurança global. A décima segunda etapa (seção 56) separou integrações reais, compartilhamentos manuais, protótipos e resíduos legados. A décima terceira etapa (seção 57) comparou os nomes das tabelas de backup/restore/wipe com os exports Drizzle e identificou omissões e uma divergência que pode deixar arquivos físicos apagados com metadados preservados. A décima quarta etapa (seção 58) consultou as ações ON DELETE/ON UPDATE, constraints e índices únicos físicos em READ ONLY. A décima quinta etapa (seção 59) acrescentou o catálogo completo de 211 colunas com DEFAULT e suas propriedades físicas. A décima sexta etapa (seção 60) rastreou a tabela física financial_status_history e delimitou a lacuna de proveniência externa. A décima sétima etapa (seção 61) releu handlers administrativos, comerciais, financeiros e de protocolo, registrando quatro novas pendências de consistência e concorrência. A décima oitava etapa (seção 62) identificou lacunas de autorização por proprietário nas rotas de leitura e download da biblioteca documental. A décima nona etapa (seção 63) auditou o storage legado e a visibilidade de agenda/tarefas, separando riscos confirmados de decisões de política pendentes. A vigésima etapa (seção 64) revisou o ciclo de encerramento de embarcação e encontrou caminhos concorrentes de escrita em indicadores financeiros. A vigésima primeira etapa (seção 65) verificou que a busca global aplica acesso por módulo, mas não o escopo de OS/documento. A vigésima segunda etapa (seção 66) revisou login, sessão, rate limit e reset de credenciais. A vigésima terceira etapa (seção 67) rastreou a gestão administrativa de usuários e sua trilha de auditoria. A vigésima quarta etapa (seção 68) verificou escopo de compromissos, notificações e anexos. A vigésima quinta etapa (seção 69) analisou validação monetária do catálogo e isolamento/performance do dashboard. A vigésima sexta etapa (seção 70) verificou a exposição de cadastros mestres e concorrência de duplicidade. A vigésima sétima etapa (seção 71) rastreou autorização e transições no módulo de OS, incluindo o vazamento de relações do dossiê e rotas globais de relatório/pending actions. A vigésima oitava etapa (seção 72) releu integralmente o módulo de protocolos, separando o guard global de módulo da ausência de escopo por OS e verificando o fluxo de evidências externas. A vigésima nona etapa (seção 73) revisou o envio de recibos e a proveniência do PDF/destinatário. A trigésima etapa (seção 74) cruzou os 21 mounts HTTP do bootstrap com os guards locais e as regras de escopo por recurso. A trigésima primeira etapa (seção 75) extraiu o dicionário completo das 576 colunas físicas do banco local, incluindo tipos, precisão/escala, nulabilidade e DEFAULT, em transação READ ONLY. A trigésima segunda etapa (seção 76) verificou automaticamente a sequência das 76 seções, as 76 entradas do sumário e os 179 IDs únicos de pendência, sem lacunas. A trigésima terceira etapa (seção 77) comparou por AST as 46 tabelas/553 colunas Drizzle com as 48 tabelas/576 colunas físicas, encontrando seis colunas adicionais sem modelagem e duas tabelas fora do schema. A trigésima quarta etapa (seção 78) localizou a origem SQL das seis colunas nas migrations 0009 e 0031, conferiu as tags do journal (0009 ausente e 0031 presente) e calculou os hashes dos arquivos; a confirmação do histórico físico foi bloqueada por conexão PostgreSQL recusada, e produção não foi acessada. A trigésima quinta etapa (seção 79) cruzou os componentes TeamView, Header, Sidebar e MyTasks com App.tsx e o endpoint GET /api/tasks/agenda, identificando callback de papel sem persistência, senha temporária renderizada, tela de equipe ausente do menu e divergência entre responsável da OS e técnico do item. A trigésima sexta etapa (seção 80) cruzou ProposalsList, callbacks de App.tsx e rotas de propostas, identificando fechamento prematuro do editor, atualização otimista sem rollback e registro de compartilhamento WhatsApp como enviado sem prova de entrega. A trigésima sétima etapa (seção 81) cruzou RenewalsView com os endpoints de elegibilidade, geração e alteração de data-base, identificando validação de data apenas por regex e ausência de verificação de estado de negócio na alteração. A trigésima oitava etapa (seção 82) cruzou ServiceOrderDetailView, callbacks de App.tsx e endpoints de OS, identificando o fluxo de entrega em três chamadas independentes e o risco de estado parcial/arquivo órfão; também confirmou a presença de formulários legados que apontam para endpoints 410 já cobertos por PEND-101. A trigésima nona etapa (seção 83) cruzou VesselsList, VesselDetailModal, RegistrationsView, callbacks do App e rotas de embarcações, tarefas, clientes e certificadoras; confirmou fechamento prematuro de modais assíncronos, upload de tarefa desacoplado da criação e controles sem gate local de capacidade, consolidando a nova PEND-190 e ampliando referências de PEND-064/065/067/078/158/159/171/172. A quadragésima etapa (seção 84) cruzou ServiceOrdersView, o polling do App e as coleções GET /api/service-orders e GET /list; confirmou que filtros de OS concluídas/canceladas deixam o Kanban sem cartões e que a tela ainda baixa a coleção raiz completa a cada 10 segundos apesar de existir rota paginada, consolidando PEND-191 e PEND-192. A quadragésima primeira etapa (seção 85) cruzou ProtocolsView, ProtocolSlipModal, callbacks do App e todas as rotas de protocolos; mapeou preparação, confirmação, resposta, reenvio, documentos finais/suplementares e envio de termo, identificando falha de retomada após anexação parcial de vários documentos finais e listagem sem paginação no consumidor, consolidando PEND-193 e PEND-194 e ampliando referências de PEND-067/068/083/085/086/087/177/178. A quadragésima segunda etapa (seção 86) cruzou FinancialView, PaymentReceiptModal, bootstrap do App e rotas de finance/receivables/payables; confirmou que as listas são paginadas localmente, a baixa de contas a pagar registra PIX por default sem perguntar a forma real e o PDF “oficial” não garante linha em receipts porque o endpoint de emissão não tem consumidor frontend, consolidando PEND-195/PEND-196 e ampliando PEND-006/017/043/044/045/067/110/115/116/152/153/179. A quadragésima terceira etapa (seção 87) cruzou CommitmentsView e a rota commitments, confirmando leitura global sem ACL por destinatário, notificações fora da transação e risco de duplicar compromisso quando upload falha após o INSERT, ampliando PEND-058/059/060/067/166/167/168/023/113. A quadragésima quarta etapa (seção 88) cruzou Dashboard desktop/mobile, rota GET /api/dashboard/summary e bootstrap do App, identificando escopo por OS que agrega relações de terceiros e gates inconsistentes de módulos financeiro, embarcações e entregas entre desktop/mobile, ampliando PEND-091. A quadragésima quinta etapa (seção 89) refez a contagem lexical de router.get/post/put/patch/delete em src/server/routes e confirmou 21 módulos e 127 handlers declarados, com tabela de distribuição por arquivo e limitações do método. A quadragésima sexta etapa (seção 90) leu integralmente os seis módulos auth, branding, users, clients, certifiers e services, fechando 21 contratos com validação, guards, persistência, erros e efeitos; registrou gaps de rate limit em memória, reset que retorna senha, auditoria não transacional, validação parcial e semântica PUT/soft delete. A quadragésima sétima etapa (seção 91) leu commitments, critical_pendings, dashboard e document-library, fechando 17 handlers; confirmou ACL de owner ausente na biblioteca, consultas globais, auditoria/notificação fora de transação e risco de divergência filesystem/DB, ampliando PEND-023/058/059/060/062/067/090/091/166/168. A quadragésima oitava etapa (seção 92) leu finance/payables (16 handlers) e o utilitário notifyFinancialUpdate; confirmou GET mutável em pagáveis, baixa concorrente sem lock, default PIX, ausência de ACL por recurso (mantido o gate global do módulo financeiro) e notificação via conexão global fora da transação, ampliando PEND-042/043/091/106/115/116/151/152/153/179/196. A quadragésima nona etapa (seção 93) leu integralmente proposals.ts e fechou 13 handlers; identificou numeração por COUNT concorrente, bypass de aprovação via POST, alteração de proposta aprovada, idempotência concorrente incompleta no aceite, upload de assinatura órfão e envio de e-mail sem outbox, ampliando PEND-068/083/121/125/126/177/178/188. A quinquagésima etapa (seção 94) leu integralmente protocols.ts e fechou 12 handlers; confirmou ausência de ACL por recurso em GETs, hidratação integral, comprovantes sem validação de vínculo, e-mail sem outbox, gaps de idempotência em resposta/arquivos finais e reenvio sem allowlist de canal, ampliando PEND-067/068/085/086/087/177/178/189/193/194. A quinquagésima primeira etapa (seção 95) leu receivables.ts e search.ts, fechando seis handlers; confirmou recibo com numeração check-then-insert concorrente, baixa de recebível com advisory lock e transação, listagens com gate global financial mas sem ACL por recurso e busca global por módulo sem escopo de recurso, ampliando PEND-044/065/091/106/115/116/123/153/157/177. A quinquagésima segunda etapa (seção 96) leu a primeira parte de service-orders.ts e fechou 11 handlers de coleções, notificações, itens, agenda, comentários, detalhe e relatório; confirmou pending-actions global, divergência GET raiz/list, vazamento de relações no detalhe e XSS no relatório HTML, ampliando PEND-051/062/091/157/177/192. A quinquagésima terceira etapa (seção 97) fechou os 15 handlers restantes de service-orders.ts, incluindo vistoria, versões, revisão, aprovação, entrega, finalização, cancelamento e rotas 410; identificou aprovação técnica sem revisão/serviços completos, final-review com devolução inoperante, /complete divergente, e remessas sem lock/idempotência, ampliando PEND-067/071/085/086/091/101/106/157/175/189. A quinquagésima quarta etapa (seção 98) leu settings.ts e fechou os seis handlers administrativos; confirmou backup parcial de 36 tabelas, restore com conjunto parcial/TRUNCATE CASCADE e wipe que remove bytes antes do commit, além de envio SMTP real no teste de e-mail. A quinquagésima quinta etapa (seção 99) leu tasks.ts, uploads.ts e vessels.ts e fechou os dez handlers restantes; confirmou agenda global sem ACL por funcionário, download genérico sem owner, CRUD de embarcação que aceita status concluída na criação e alteração direta de indicadores financeiros, ampliando PEND-064/065/067/078/091/106/157/158/159/166/168/171/172/182. A quinquagésima sexta etapa (seção 100) auditou a suíte existente e executou npm test: 22/22 testes unitários aprovados em oito arquivos; e2e_test.js foi classificado como script operacional não isolado e não executado. A quinquagésima sétima etapa (seção 101) auditou o bootstrap e o ambiente de teste; comprovou ausência de DB de teste identificado, ausência de supertest/pg-mem/testcontainers, import de pool singleton e startServer automático, bloqueando com segurança a execução de testes HTTP funcionais até existir infraestrutura isolada. A quinquagésima oitava etapa (seção 102) reconciliou os 21 mounts globais com guards locais e corrigiu a semântica de autorização em finanças, recebíveis, usuários, tarefas, embarcações, serviços, compromissos e pendências críticas, separando gate de módulo de ACL por recurso. A quinquagésima nona etapa (seção 103) refez a rastreabilidade frontend → API contra as 127 declarações: confirmou callbacks ainda ligados a três rotas 410, identificou endpoints paginados e operacionais sem consumidor em src, e confirmou que o PDF de recibo é gerado no cliente sem persistência garantida na tabela receipts; ampliou PEND-101/189/192/193/194/196 sem criar novos IDs. A sexagésima etapa (seção 104) reconciliou unions TypeScript, defaults/comentários Drizzle, helpers de workflow, serializers e UI; confirmou stepper sem estado terminal cancelada, contagem de OS concluídas como ativas na TeamView, drift em status legado de protocolo e tipagem aberta de documentos/entregas; ampliou PEND-085/086/182/189 sem criar novos IDs. A sexagésima primeira etapa (seção 105) reconciliou as fontes financeiras e o encerramento de embarcação; identificou bypass do ledger de pagáveis pelo CRUD financeiro genérico, baixa concorrente, cancelamento sobrescrito, estorno não filtrado e recebível de proposta multi-embarcação associado somente à embarcação primária; ampliou PEND-064/065/120/123/151/152/182 sem criar novos IDs. A sexagésima segunda etapa (seção 106) rastreou o ciclo físico e lógico de arquivos; confirmou ausência de storage registry/owner em uploads genéricos, vínculos por filename/URL sem verificação em versões/protocolos/remessas, compensações incompletas filesystem/DB e backup/restore sem bytes; ampliou PEND-067/128/178/189 sem criar novos IDs. A sexagésima terceira etapa (seção 107) auditou sessão, autenticação, headers, build e runbooks; confirmou data/nautilus_db.json presente e versionado sem inspeção de conteúdo, inclusão pelo Docker COPY, seed automático com senha inicial hardcoded, backup SQL/uploads instruído ao GitHub e falha potencial de detecção no pipeline pg_dump|gzip; ampliou PEND-007/008/127/128/129/130 sem criar novos IDs. A sexagésima quarta etapa (seção 108) inventariou nomes de variáveis e candidatos a segredos sem exibir valores; confirmou que a senha SMTP é armazenada em JSONB, redigida no endpoint normal mas incluída em backup JSON/pg_dump; ampliou PEND-007/127/128 sem criar novos IDs. A sexagésima quinta etapa (seção 109) consolidou os riscos P0/P1 por evidência, impacto, decisão, dependência e critério de aceite; organizou a sequência de reconstrução e o gate geral sem criar novos IDs. A sexagésima sexta etapa (seção 110) especificou o blueprint TO-BE de monólito modular, módulos, camadas, contratos HTTP, invariantes de dados, segurança, frontend, testes, deploy e migração evolutiva; manteve decisões de negócio separadas e não alterou o sistema atual. A seção 113 implementou o harness apenas em cópia descartável e executou 127 sondagens HTTP e 21 jornadas selecionadas em PostgreSQL efêmero; houve zero respostas 5xx e 21/21 jornadas passaram. Cada declaração método/caminho recebeu uma sondagem, mas nem todos os ramos de negócio, concorrência, storage externo, SMTP real, ciclo externo de protocolo, entrega final, backup/restore/wipe ou browser/E2E foram cobertos. A suíte unitária 22/22, TypeScript e build também passaram na cópia. Nenhuma migration SQL foi executada. Este plano não afirma que todos os fluxos passaram em runtime. A seção 114 repetiu as 127 probes e 21 jornadas e acrescentou 39 cenários de runtime: 32 resultados esperados e sete falhas reproduzidas de ACL/isolamento e atomicidade, além de concorrência financeira e um ciclo sintético completo de protocolo/entrega. O resultado continua limitado à cópia e ao banco efêmero; nenhum teste foi executado em produção. A seção 115 encerra a fase segura de engenharia reversa, consolida a base de reconstrução e separa decisões do proprietário e validações de ambiente que permanecem fora do escopo autorizado.

## 1. Resumo e prontidão

**Classificação: PARCIAL — IMPLEMENTAÇÃO CONDICIONADA.**

O Nautilus é um sistema web de gestão de engenharia naval. O escopo observado integra cadastro de clientes e embarcações, propostas comerciais, ordens de serviço (OS), agenda, execução de serviços, documentos técnicos versionados, revisão/aprovação, protocolos com certificadoras, exigências/correções, arquivos finais, entregas, financeiro, compromissos, notificações, biblioteca documental, equipe, permissões, configurações e rotinas administrativas de backup/restauração.

A regra operacional central identificada é que a conclusão de uma OS/embarcação depende de uma cadeia de pré-condições: serviços concluídos, documentos revisados/aprovados, análise externa quando aplicável, arquivos finais anexados, entrega comprovada e saldo financeiro quitado. Essa semântica deve ser preservada mesmo que a implementação interna seja substituída.

**Motivo da prontidão parcial:** as etapas estáticas aprofundaram rotas, UI/API, fluxos centrais, permissões, schema e catálogo PostgreSQL local e identificaram riscos concretos de autorização documental, sessão, concorrência financeira, proveniência de arquivos e atomicidade de workflows. A seção 113 executou 127 sondagens HTTP (uma por declaração método/caminho única) e 21 jornadas selecionadas em cópia descartável com PostgreSQL efêmero: zero respostas 5xx e 21/21 jornadas aprovadas. Isso comprova o caminho exercitado, não todos os ramos de negócio, concorrência, storage real, integrações externas ou E2E de navegador. Não houve leitura de dados operacionais individuais nem confirmação do banco remoto de produção. A reconciliação documental das migrations avançou, mas o histórico por ambiente continua sem certificação. A seção 114 confirmou por runtime isolado cinco cenários de leitura cruzada/ACL e um efeito parcial de wipe, além de reproduzir início de entrega não idempotente; também aprovou o par concorrente financeiro e o ciclo sintético de protocolo até OS concluída.

### Indicadores confirmados

| Indicador | Resultado |
|---|---:|
| Diretório-alvo | 1, existente e acessível |
| Migrações SQL listadas | 38, numeradas 0000–0037 |
| Testes citados no script npm test | 8 arquivos / 22 casos |
| Módulos de rota montados no servidor | 21 |
| Abas principais identificadas na UI | 13 |
| Declarações de rota HTTP identificadas | 127 |
| Tabelas físicas PostgreSQL local | 48 |
| Colunas físicas PostgreSQL local | 576 |
| Constraints PostgreSQL local (PK + FK + UNIQUE) | 165 |
| FKs físicas PostgreSQL local | 112 |
| CHECK constraints explícitas | 0 |
| Índices PostgreSQL local | 83 |
| Índices únicos PostgreSQL local | 61 |
| Arquivos SQL / entradas journal / linhas histórico | 38 / 32 / 39 |
| Pendências únicas registradas | 196 |
| Seções numeradas / entradas do sumário | 115 / 115 |
| Handlers HTTP com contrato estático | 127 / 127 |
| Sondagens HTTP por handler | 127 / 127; 0 respostas 5xx |
| Jornadas críticas selecionadas em runtime isolado | 21 / 21 aprovadas |
| Testes HTTP/integração executados | 127 probes + 21 jornadas + 39 cenários adicionais (32 esperados; 7 falhas reproduzidas) |
| Capacidades catalogadas neste documento | 25 |
| Capacidades com decisão | 25 |
| Jornadas documentadas | 8 |
| Testes unitários executados nesta auditoria | 22 pass / 0 fail |
| TypeScript (`tsc --noEmit`) | Passou |
| Build Vite + esbuild isolado | Passou; 2.549 módulos |
| Controles JSX inventariados | 277 botões / 35 formulários / 212 campos |
| Eventos JSX inventariados | 256 onClick / 36 onSubmit / 177 onChange |
| Fluxos com profundidade profunda | 1 regra de domínio de prontidão/entrega |
| Fluxos críticos parcialmente investigados | 5 |
| Pendências registradas na primeira etapa | 12 |

A contagem de arquivos totais do repositório não foi fechada. A raiz contém build, dependências, temporários, dados locais, backups e uploads; a listagem de diretórios grandes é limitada. A árvore src foi listada até profundidade 4. node_modules e dist foram inventariados estruturalmente, não lidos. Não declarar percentual global de cobertura.

**Pronto para reconstrução integral quando:** todas as pendências únicas PEND-001 a PEND-196 tiverem estado atualizado e estiverem resolvidas, formalmente aceitas ou explicitamente fora de escopo; regras comerciais/financeiras e políticas de acesso estiverem aprovadas; banco local e produção estiverem reconciliados; e todas as jornadas críticas passarem pelos gates de teste definidos nas seções 23 e 26.

## 2. Escopo, cobertura e registro de execução

### 2.1 Limites

- Raiz canônica: C:\osvaldo-app-full\sistema\osvaldo-naval
- Contexto adicional do dono: não fornecido.
- Leitura restrita à raiz; links simbólicos não foram seguidos.
- Primeira etapa: sem execução, migração ou consulta ao banco. Segunda etapa: leitura do catálogo PostgreSQL local em transação READ ONLY e leitura de estado Docker; sem escrita, migração, seed ou acesso a banco remoto. Etapas estáticas posteriores inspecionaram código/UI/migrações; na quarta etapa foi executado `npm test` (22 unit tests, sem conexão a banco/SMTP), e na sétima etapa `npm run lint` e build Vite/esbuild isolado em `C:\\Temp`. Consultas posteriores de catálogo também usaram transação READ ONLY. O carregador dotenv informou 7 variáveis injetadas de `.env` em processos de teste/consulta; valores não foram exibidos nem inspecionados manualmente.
- `.env` não foi inspecionado manualmente; durante `npm test`, dotenv o carregou automaticamente (7 variáveis, valores não exibidos). Não foram abertos `data/nautilus_db.json`, dumps SQL de backup nem backups com dados operacionais.
- Não foi verificado o estado real de produção.
- Estado Git verificado em 2026-12-09: DEPLOY.md modificado (alteração pré-existente, não tocada nesta retomada); ESTADO.md e PLANO-RECONSTRUCAO-osvaldo-naval.md não rastreados; diff filtrado para *.ts/*.tsx/*.js/*.jsx/*.json/*.sql vazio. data/nautilus_db.json está versionado, mas seu conteúdo não foi lido. Visibilidade do histórico remoto não verificada.

### 2.2 Cobertura

| Universo | Encontrado | Leitura | Profundidade | Limite |
|---|---|---|---|---|
| Raiz | manifests, Docker, docs, scripts, assets, dados, uploads, Git | Seletiva | PARCIAL | Não contou todos os arquivos |
| src/components | 32 componentes nomeados na listagem | Seletiva | PARCIAL | Não lidos integralmente |
| src/server/routes | 21 módulos | Inventário de 127 declarações HTTP; leitura dos fluxos centrais | PARCIAL | Nem todos os handlers foram validados por teste funcional |
| src/db/migrations | 38 SQL | Inventário completo, journal e SHA-256 comparados ao histórico do banco | PARCIAL | 16 hashes sem correspondência; reconciliação ainda bloqueia migração |
| src/db/schema.ts | 712 linhas | Leitura parcial + inventário de declarações; catálogo real completo consultado | PARCIAL | 46 tabelas declaradas; 48 tabelas físicas; dicionário físico documentado na seção 17 |
| Testes | 8 arquivos declarados e executados | 8 arquivos auditados | PARCIAL | 22 testes unitários aprovados; sem HTTP/E2E/DB |
| Documentação | Apresentação, financeiro, sino, deploy, migração VPS, sugestões | Seletiva | PARCIAL | Pode estar desatualizada |
| Git | .git presente | git status e diff de código verificados | PARCIAL | DEPLOY.md pré-existente modificado; plano/ESTADO não rastreados; remoto/histórico não verificados |
| Dados/segredos | .env, JSON local, backups e uploads | Metadados/path somente; conteúdo/bytes não lidos | PARCIAL | data/nautilus_db.json está versionado; arquivos pessoais/financeiros e valores de segredos não foram abertos |
| Runtime local | Compose e Dockerfile + estado Docker | Estado dos containers observado | PARCIAL | Não confirma VPS, domínio ou produção remota |

### 2.3 Stack e arquitetura AS-IS

**[OBSERVADO] Stack declarada em package.json:** React 19, TypeScript, Vite 6, Tailwind CSS 4, Motion, Recharts, Lucide React; Node.js/Express 4; Drizzle ORM/Kit; PostgreSQL 16 no Compose; express-session/connect-pg-simple; Argon2 e bcrypt como dependências; Multer; Nodemailer; PDFKit/jsPDF; runner node:test.

Scripts declarados: dev, build, start, db:migrate, db:seed, db:migrate-os, db:migrate-proposal-flow, db:seed-permissions, preview, lint e test.

**[OBSERVADO]** Dockerfile declara Node 22, npm ci, build e migrações/seeds antes de iniciar a aplicação. Compose declara serviços app e postgres, volume nomeado, uploads montados, health checks e variáveis obrigatórias.

**[A CONFIRMAR]** Versões instaladas/ativas, CI/CD, proxy, TLS, domínio, VPS, backup operacional e monitoramento. Versões do package.json são faixas declaradas, não prova de runtime.

**C4 — Contexto:** usuários administrativos, comerciais, técnicos, financeiros e entregadores usam a SPA. O sistema interage com PostgreSQL, armazenamento local de uploads e SMTP. Certificadoras são tratadas por fluxo de protocolo/comprovantes; não foi confirmada integração API automatizada.

**C4 — Contêineres:** SPA React servida pelo Express; API modular Express; PostgreSQL via Drizzle; uploads em diretório persistente; SMTP configurável; build estático dist.

**Direção:** navegador → API Express → sessão/autorização → rotas → regras de domínio → Drizzle/PostgreSQL. Rotas de arquivos leem/escrevem uploads. Envio de e-mail usa SMTP. Eventos e notificações ficam persistidos.

**[INFERÊNCIA]** Monólito modular com acoplamento significativo entre UI, rotas e schema. Base: servidor Express único e montagem centralizada das rotas. Não prova inexistência de serviços externos não identificados.

### 2.4 Evidências

Quando a leitura não apresentou numeração de linhas, o localizador é o arquivo e o símbolo/seção/objeto; não foram inventadas linhas.

| ID | Fonte/localizador | Fato sustentado | Limite | Rótulo |
|---|---|---|---|---|
| EV-001 | package.json — scripts/dependencies | Stack e scripts declarados | Não prova execução | [OBSERVADO] |
| EV-002 | compose.yaml — services/volumes/healthcheck | Postgres 16, app, volume, portas e health checks declarados | Não prova ambiente ativo | [OBSERVADO] |
| EV-003 | Dockerfile — build/CMD | Node 22, npm ci, build e migrações/seeds no start | Não prova sucesso | [OBSERVADO] |
| EV-004 | server.ts — imports/montagem | 21 módulos de rota, sessão, health e static | Não descreve cada endpoint | [OBSERVADO] |
| EV-005 | src/App.tsx — TAB_PATHS/renderização | 13 abas e modais contextuais | Componentes não lidos integralmente | [OBSERVADO] |
| EV-006 | src/access-control.ts — MODULE_CATALOG/defaultModulesForRole | 11 módulos e permissões por módulo; defaults por papel | Não é matriz endpoint-recurso completa | [OBSERVADO] |
| EV-007 | src/server/auth.ts — middlewares | Autenticação, usuário ativo, papel, permissão e módulo no servidor | Cobertura de todas rotas não confirmada | [OBSERVADO] |
| EV-008 | src/db/schema.ts — users/clients/vessels/tasks/proposals | Entidades centrais e tipos/relacionamentos | Leitura parcial da saída | [OBSERVADO] |
| EV-009 | src/server/delivery-workflow.ts — getOsReadinessBlockers | Bloqueios de conclusão por serviço, documentos, protocolo, arquivos, entrega e financeiro | Não cobre todas as transições | [OBSERVADO] |
| EV-010 | src/server/financial-balance.ts — paidAmount/receivableBalance/receivableStatus | Pagamentos ativos, saldo não negativo, epsilon 0,009 e status | Não cobre toda contabilidade | [OBSERVADO] |
| EV-011 | src/server/protocol-workflow.ts — deriveProtocolStatus | Aprovação depende de todos resultados; exigência prevalece | Não cobre todo ciclo | [OBSERVADO] |
| EV-012 | src/server/routes/proposals.ts — calculateProposalValues/criação | Soma quantidade × unitário; desconto limitado ao subtotal | Rota extensa, fluxo parcial | [OBSERVADO] |
| EV-013 | src/server/routes/receivables.ts — recalcReceivable/recibo | Status derivado dos pagamentos ativos; número anual de recibo | Concorrência não testada | [OBSERVADO] |
| EV-014 | src/server/routes/commitments.ts — CRUD/anexos | Compromissos, destinatários, notificações, PDF; responsável só altera status | Política completa de leitura não confirmada | [OBSERVADO] |
| EV-015 | src/server/routes/document-library.ts — helpers/storage | Pastas, arquivos, dono de pasta, auditoria e upload | Ações restantes parcialmente lidas | [OBSERVADO] |
| EV-016 | src/server/routes/uploads.ts — upload/download | Upload/download autenticados, limite 25 MB e allowlist de extensão | Extensão não comprova conteúdo real | [OBSERVADO] |
| EV-017 | src/server/routes/settings.ts — backup/restore/wipe | Backup, restauração transacional e limpeza administrativa | Nunca executado; risco destrutivo | [OBSERVADO] |
| EV-018 | migration 0025_integrated_protocol_workflow.sql | Remessas, documentos por remessa, respostas, anexos, eventos e conciliação legado | Não prova aplicação | [OBSERVADO] |
| EV-019 | migration 0027_unify_receivable_payments.sql | Vínculo pagamento/lançamento e reconciliação somente quando inequívoca | Não prova estado dos dados | [OBSERVADO] |
| EV-020 | migration 0032_delivery_final_validation.sql | Arquivos aprovados, remessas de entrega, revisão final e preservação de histórico | Não prova execução | [OBSERVADO] |
| EV-021 | delivery-workflow.test.ts | Casos de estado de entrega e conclusão explícita de serviços | Teste não executado | [OBSERVADO] |
| EV-022 | financial-balance.test.ts | Casos parcial/total e pagamento inativo | Teste não executado | [OBSERVADO] |
| EV-023 | protocol-workflow.test.ts | Casos de aprovação, exigência, anexo e ciclos | Teste não executado | [OBSERVADO] |
| EV-024 | team-agenda.test.ts | Fuso São Paulo, períodos, virada de mês/ano e validação | Teste não executado | [OBSERVADO] |
| EV-025 | FINANCIAL_MODULE_DOCUMENTATION.md | Categorias, fornecedores, contas a pagar, anexos, estornos e NF | Documento pode divergir do código | [OBSERVADO] |
| EV-026 | IMPLEMENTACAO_SINO_INTELIGENTE.md | Categorias visuais de alertas e casos por perfil | Não prova estado atual | [OBSERVADO] |
| EV-027 | DEPLOY.md/MANUAL_MIGRACAO_VPS.md | Procedimentos documentados de backup, VPS, Docker e Nginx | Não prova execução; alguns comandos destrutivos | [OBSERVADO] |
| EV-028 | server/routes/dashboard.ts — /summary | Pipeline, prazos, carga, entregas e indicadores filtrados por módulo | Não prova equivalência de todos os totais da UI | [OBSERVADO] |
| EV-029 | server/routes/search.ts — GET / | Busca contextual de cliente, embarcação, proposta, OS, documento e protocolo | Não prova busca de todo acervo | [OBSERVADO] |
| EV-030 | server/routes/tasks.ts — GET /agenda | Filtros de período, empregado, status, texto e paginação | Desempenho em escala não medido | [OBSERVADO] |

## 3. Inventário de capacidades

Nenhuma capacidade foi considerada abandonada. Nenhuma foi removida. Na dúvida, preservar.

| ID | Capacidade | Decisão | Prioridade |
|---|---|---|---|
| CAP-001 | Login, logout, sessão e perfil | CORRIGIR | P0 |
| CAP-002 | Usuários, papéis, status, permissões e reset de senha | PRESERVAR | P0 |
| CAP-003 | Cadastro e manutenção de clientes | MODERNIZAR | P0 |
| CAP-004 | Cadastro de certificadoras e dados de protocolo | PRESERVAR | P0 |
| CAP-005 | Catálogo de serviços e valores padrão | PRESERVAR | P1 |
| CAP-006 | Cadastro e acompanhamento de embarcações, dimensões, registro e progresso | MODERNIZAR | P0 |
| CAP-007 | Criar, editar, calcular e acompanhar propostas | CORRIGIR | P0 |
| CAP-008 | Formalizar aceite, anexar evidência e criar vínculos | PRESERVAR | P0 |
| CAP-009 | Enviar propostas por e-mail e manter histórico | MODERNIZAR | P1 |
| CAP-010 | Renovação anual e data-base | PRESERVAR | P1 |
| CAP-011 | Criar e acompanhar ordens de serviço | CORRIGIR | P0 |
| CAP-012 | Agenda de equipe, atribuição e prazos | MODERNIZAR | P0 |
| CAP-013 | Executar serviços e registrar transições/eventos | CORRIGIR | P0 |
| CAP-014 | Criar, versionar, revisar e aprovar documentos técnicos | CORRIGIR | P0 |
| CAP-015 | Preparar e registrar remessa para certificadora | CORRIGIR | P0 |
| CAP-016 | Registrar respostas, exigências, correções e ciclos | PRESERVAR | P0 |
| CAP-017 | Arquivos finais aprovados e suplementares | PRESERVAR | P0 |
| CAP-018 | Entregas parciais/finais, responsável e comprovante | CORRIGIR | P0 |
| CAP-019 | Validar e concluir OS/embarcação | PRESERVAR | P0 |
| CAP-020 | Entradas/saídas, categorias, fornecedores, contas a pagar e anexos | CORRIGIR | P0 |
| CAP-021 | Recebíveis, pagamentos, estornos, recibos e conciliação | CORRIGIR | P0 |
| CAP-022 | Compromissos, responsáveis, destinatários, anexos e notificações | MODERNIZAR | P1 |
| CAP-023 | Dashboard, pipeline, prazos, carga e indicadores | MODERNIZAR | P1 |
| CAP-024 | Busca global contextual | EVOLUIR | P2 |
| CAP-025 | Biblioteca documental, pastas, arquivos, propriedade e auditoria | PRESERVAR | P1 |

A UI identifica abas dashboard, vessels, tasks, proposals, service-orders, financial, protocols, team, documents, settings, commitments, registrations e renewals. Há também funções sem aba própria: SMTP de teste, backup/restore/wipe, branding, upload/download, relatórios/exportações e ações contextuais. Capacidades ocultas adicionais ainda podem existir; ausência de botão não prova inexistência.

## 4. Jornadas e fluxos AS-IS

Frequência real não foi medida. As jornadas abaixo são reconstruções a partir de código, navegação e documentação, não telemetria de usuários.

| ID | Jornada | Etapas/resultado | Evidência/limite |
|---|---|---|---|
| JRN-001 | Cadastro de cliente e embarcação | Localizar/criar cliente → cadastrar embarcação e dimensões → associar certificadora → acompanhar estado | EV-008; UI parcial |
| JRN-002 | Proposta e aceite | Selecionar cliente/embarcação → itens/quantidades/preços → desconto → PDF/envio → aceite/anexo → OS/recebível | EV-012; atomicidade ponta a ponta pendente |
| JRN-003 | Planejamento e execução | Criar OS → definir serviços/responsáveis/datas → agenda → executar itens → concluir vistoria → gerar documentos | EV-009/21/30; transições completas pendentes |
| JRN-004 | Produção e revisão documental | Criar documento → anexar versão → revisar → aprovar/devolver para correção | EV-009; papéis completos pendentes |
| JRN-005 | Protocolo externo | Selecionar versões → montar remessa → comprovar envio → registrar resposta por documento → exigência/correção/novo ciclo | EV-011/18; rota parcial |
| JRN-006 | Entrega ao cliente | Anexar arquivos finais → atribuir entrega → registrar remessas, recebedor e comprovante → eventual suplemento/reabertura | EV-009/20; política de reabertura pendente |
| JRN-007 | Recebimento financeiro | Consultar recebível → lançar pagamento → recalcular saldo/status → recibo → conciliar lançamento → estorno | EV-010/13/19/25; regras contábeis pendentes |
| JRN-008 | Gestão diária | Dashboard/sino → pendências/compromissos → agenda → equipe/permissões/configuração → backup quando autorizado | EV-006/14/17/26/28/30 |

### Fluxos

**FLX-001 — Proposta/aceite:** proposta exige embarcação; subtotal soma quantidade × valor unitário; desconto é limitado a zero e subtotal; total = subtotal − desconto. Há estados rascunho/enviado/aprovado/recusado/faturado no schema/documentação. A rota tem criação, edição, aceite, envio e renovação. Número é calculado por contagem anual + deslocamento; risco de concorrência/unicidade não testado. Evidências EV-012/008. Classificação: sustentado parcialmente.

**FLX-002 — Agenda/serviços:** agenda lista hoje/semana/próximos/histórico, filtro por funcionário/status/texto e paginação; serviço deve ser iniciado/concluído explicitamente. OS não avança se algum item de serviço não estiver concluído. Conclusão de vistoria pode criar documentos automaticamente. EV-009/21/30. Classificação: sustentado parcialmente.

**FLX-003 — Documentos/protocolo:** versões de documento são submetidas à revisão/aprovação; remessas guardam documentos/versões; resposta externa pode aprovar ou gerar exigência; reenvio cria novo ciclo. Aprovação do protocolo exige que todos os resultados mais recentes sejam aprovados. EV-011/18. Classificação: sustentado parcialmente.

**FLX-004 — Prontidão/entrega:** exige pelo menos um serviço e todos concluídos; cada documento deve ter versão revisada e aprovada; documentos aplicáveis exigem aprovação externa e arquivo final; entrega exige remessa dos arquivos e comprovante final; recebíveis não cancelados devem ter saldo até R$ 0,009. A OS passa por validação final; se bloqueios reaparecem pode retornar a entrega/pendências. Embarcação só conclui se todas OS estiverem concluídas/canceladas e saldo quitado. EV-009/010/020/021. Profundidade profunda na função de domínio, integração total parcial.

**FLX-005 — Financeiro:** pagamentos ativos reduzem saldo; inativos não. Saldo = máximo(0, original − pagamentos ativos). Status pago se pago ≥ original − 0,009; parcial se pago > 0,009; senão pendente. Migração associa lançamentos históricos apenas se houver um recebível aberto inequívoco e valor compatível. EV-010/13/19/25. Política de estorno/competência/fechamento pendente.

**FLX-006 — Compromissos:** admin cria título, embarcação, responsável, vencimento, prioridade e destinatários; responsável não admin altera apenas status; mudanças geram notificações. Anexos PDF limitados a 25 MB. EV-014. Classificação parcial.

**FLX-007 — Biblioteca/arquivos:** pastas/arquivos, dono de pasta, admin e auditoria; upload limitado por extensão e tamanho; download autenticado. Permissões de leitura/exclusão e retenção ainda precisam de leitura integral. EV-015/16.

**FLX-008 — Administração:** configurações SMTP/logo/assinatura; backup por tabelas; restore transacional e em ordem de dependência; wipe em níveis. Limpeza pode apagar registros operacionais e arquivos de biblioteca. Nunca executar sem autorização reforçada. EV-017.

## 5. Matriz de intenção e sugestões

As decisões CAP-001..025 estão registradas na seção 3. Justificativas principais:
- Correções críticas: idempotência, autorização server-side, integridade, dinheiro decimal, estados explícitos, versionamento imutável e outbox.
- Modernização: navegação contextual, agenda, ficha 360°, dashboard, alertas e busca.
- Preservação: funções administrativas, financeiras, biblioteca, ciclos de protocolo, entrega, renovação e backup.
- Nenhuma remoção proposta.

Sugestões:
- SUG-001 (P2): ficha 360° de cliente/embarcação/OS com timeline e atalhos.
- SUG-002 (P2): painel de bloqueios de conclusão com responsável e ação para resolver.
- SUG-003 (P2): agenda calendário/lista com conflito de horário e timezone visível.
- SUG-004 (P2): caixa de entrada de trabalho por papel, prazo e criticidade.
- SUG-005 (P2): centro de notificações com categoria, severidade, origem e preferências.
- SUG-006 (P2): busca global agrupada e autorizada.
- SUG-007 (P2): conciliação financeira assistida e explicação de saldo.
- SUG-008 (P2): auditoria pesquisável de ações administrativas/financeiras/documentais.
- SUG-009 (P3): lembretes configuráveis de renovação e vencimentos.
- SUG-010 (P3): indicadores configuráveis sem alterar fórmulas sem validação.

## 6. Piores cenários e riscos

| ID | Cenário/efeito | Prevenção | Detecção/recuperação | Teste |
|---|---|---|---|---|
| RISC-001 | Reenvio cria pagamento/recibo duplicado | Idempotency-Key, unique constraint e transação | Reconciliação e estorno auditado | TST-008 |
| RISC-002 | Duas ações concorrentes concluem OS com dados inconsistentes | Lock/versionamento e revalidação transacional | Evento de conflito e reprocessamento | TST-009 |
| RISC-003 | Restore parcial corrompe relações | Backup versionado, validação de schema e ensaio isolado | Relatório de rejeições e restore | TST-010 |
| RISC-004 | Endpoint direto permite acesso indevido | Autorização por ação/recurso no servidor | Log de negação e testes por papel | TST-011 |
| RISC-005 | Upload malicioso/path traversal expõe arquivo | MIME real, quarentena, antivírus, storage privado | Quarentena e revogação | TST-012 |
| RISC-006 | SMTP falha após gravação ou resposta duplicada | Outbox, retentativa limitada e deduplicação | Conciliação e alerta | TST-013 |
| RISC-007 | Nova versão altera evidência enviada | Versões/snapshots imutáveis | Hash e comparação de versão | TST-014 |
| RISC-008 | Backup/exportação expõe dados pessoais/segredos | Criptografia, minimização, acesso e expiração | Auditoria e resposta a incidente | TST-015 |

## 7. TO-BE — requisitos e arquitetura

### 7.1 Glossário

Cliente: contratante. Embarcação: ativo naval associado ao cliente. Certificadora: entidade externa. Proposta: oferta comercial com itens, desconto e aceite. OS: agregado que coordena serviços, documentos, protocolo, entrega e financeiro. Documento técnico: artefato versionado. Remessa de protocolo: snapshot de documentos/versões enviado. Resposta externa: decisão/exigência por documento. Arquivo final: arquivo aprovado para entrega. Remessa de entrega: lote com comprovante. Recebível/pagamento: obrigação e recebimento. Compromisso: pendência com responsável e prazo. Biblioteca: acervo documental.

### 7.2 Requisitos funcionais

| ID | Requisito | Origem/capacidade | Aceite |
|---|---|---|---|
| RF-001 | Sistema deve autenticar usuários ativos, revogar e encerrar sessões | EV-007/CAP-001 | Sessão revogada não acessa API |
| RF-002 | Toda ação deve validar papel, permissão e escopo de recurso no servidor | EV-006/7/CAP-002 | Matriz allow/deny passa |
| RF-003 | Deve manter clientes e validar CPF/CNPJ quando informado | CAP-003 | Documento inválido rejeitado |
| RF-004 | Deve manter certificadoras e catálogo de serviços | CAP-004/5 | CRUD, desativação e listagem |
| RF-005 | Deve manter embarcações, dimensões, registro, relações e progresso | EV-008/CAP-006 | Vínculos íntegros e auditados |
| RF-006 | Deve calcular subtotal por quantidade × valor unitário e limitar desconto ao subtotal | EV-012/CAP-007 | Valores exatos em decimal |
| RF-007 | Deve preservar estados comerciais e bloquear edição indevida após aceite | CAP-007/8 | Transição inválida não altera dados |
| RF-008 | Ao aceitar proposta, deve registrar evidência e vínculos de OS/recebível conforme regra confirmada | CAP-008/11 | Uma aceitação lógica |
| RF-009 | Deve registrar canal, destinatário e resultado de envio | CAP-009 | Falha/sucesso rastreáveis |
| RF-010 | Deve gerar renovação vinculada à proposta de origem | CAP-010 | Origem preservada |
| RF-011 | Deve controlar OS e serviços por máquina de estados | EV-009/CAP-011/13 | Transições inválidas rejeitadas |
| RF-012 | Deve oferecer agenda por hoje/semana/próximos/histórico com filtros | EV-030/CAP-012 | Períodos e timezone corretos |
| RF-013 | Enquanto houver serviço pendente, deve bloquear avanço da OS | EV-009/21 | Bloqueio explicável |
| RF-014 | Deve manter versões imutáveis e trilha de revisão/aprovação | CAP-014 | Nova versão não altera anterior |
| RF-015 | Deve registrar remessas com snapshot exato, canal, data e comprovante | EV-018/CAP-015 | Snapshot reproduz documentos enviados |
| RF-016 | Exigência externa mantém processo aberto e permite novo ciclo | EV-011/CAP-016 | Histórico não sobrescrito |
| RF-017 | Deve preservar arquivos finais/suplementares e histórico de remessas | EV-020/CAP-017/18 | Suplemento não apaga remessa anterior |
| RF-018 | Deve calcular bloqueios de conclusão por serviço/documento/protocolo/entrega/saldo | EV-009/CAP-019 | Bloqueios coincidem com domínio |
| RF-019 | Deve manter contas a pagar, fornecedores, categorias, entradas/saídas e anexos | CAP-020 | Totais e vínculos consistentes |
| RF-020 | Deve calcular recebíveis por pagamentos ativos e tolerância validada | EV-010/CAP-021 | Casos de saldo reproduzidos |
| RF-021 | Deve emitir recibo com sequência segura contra concorrência | CAP-021 | Emissões simultâneas não repetem número |
| RF-022 | Deve manter compromissos, destinatários, anexos e notificações | CAP-022 | Responsável altera apenas status |
| RF-023 | Deve exibir dashboard com fórmulas documentadas e permissões | EV-028/CAP-023 | Totais reconciliados |
| RF-024 | Deve oferecer busca global respeitando autorização por recurso | EV-029/CAP-024 | Sem vazamento de registros |
| RF-025 | Deve manter biblioteca com pastas, arquivos, auditoria e propriedade | EV-015/CAP-025 | ACL respeitada |
| RF-026 | Deve manter perfil, tema, branding e SMTP sem expor segredos | EV-017/26 | Segredos nunca retornam |
| RF-027 | Deve permitir backup/restore/exportação administrativa com auditoria | EV-017/27 | Restore validado em ambiente isolado |
| RF-028 | Deve manter relatórios, PDFs e CSVs atualmente disponíveis | inventário de UI/docs | Conteúdo e totais equivalentes |

### 7.3 Requisitos não funcionais

- RNF-001 Segurança: autorização server-side, CSRF, CSP, rate limit, proteção brute force.
- RNF-002 Integridade: transações, FKs, constraints e invariantes.
- RNF-003 Idempotência: aceite, pagamentos, recibos, protocolos, entregas e eventos.
- RNF-004 Auditoria: ator, timestamp, ação, recurso, correlação e diff sanitizado.
- RNF-005 Privacidade: minimização, retenção, criptografia e acesso auditado.
- RNF-006 Desempenho: paginação server-side; sem carregar tabelas completas em dashboard.
- RNF-007 Recuperação: backup automatizado, restore ensaiado, RPO/RTO aprovados.
- RNF-008 Acessibilidade: WCAG 2.2 AA, teclado, foco, labels, contraste.
- RNF-009 Responsividade: desktop denso e mobile operacional.
- RNF-010 Observabilidade: logs estruturados, métricas, tracing e alertas.
- RNF-011 Manutenibilidade: domínio independente de framework e contratos versionados.
- RNF-012 Dinheiro/data: decimal exato, BRL, arredondamento documentado e timezone explícito.

### 7.4 Arquitetura proposta e ADRs

**[PROPOSTA]** Monólito modular inicialmente, com fronteiras explícitas. O domínio é transacional e acoplado; microserviços prematuros aumentariam custo sem benefício comprovado.

- ADR-001 — Monólito modular: manter deploy simples, separar contextos por domínio; revisar se escala/equipe justificar.
- ADR-002 — PostgreSQL relacional: FKs, constraints, índices e migrações versionadas; JSON só para metadados não críticos.
- ADR-003 — Ledger financeiro: NUMERIC/decimal exato; correção por estorno/contra-lançamento, não edição silenciosa.
- ADR-004 — Workflows como máquinas de estado: transições explícitas, guardas centralizadas e eventos na mesma transação.
- ADR-005 — Arquivos privados: storage com chave interna, hash, MIME detectado, antivírus/quarentena e ACL.
- ADR-006 — Outbox para SMTP/notificações; retentativa limitada e deduplicação.
- ADR-007 — RBAC por módulo + permissão por ação/recurso; deny-by-default.
- ADR-008 — SPA tipada com navegação declarativa e componentes compartilhados; stack final depende de decisão técnica da equipe.

### 7.5 Domínios

1. Identidade e acesso.
2. Cadastros.
3. Comercial.
4. Operações/OS/agenda.
5. Documentos e biblioteca.
6. Conformidade externa/protocolos.
7. Entregas.
8. Financeiro.
9. Colaboração/notificações/busca.
10. Administração/auditoria/configurações.

### 7.6 Modelo lógico proposto

| Entidade | Campos essenciais | Integridade |
|---|---|---|
| User | id, name, email, password_hash, role, active, theme | email único; sessões revogáveis |
| Role/Permission | id, code, label | N:N; negar por padrão |
| Client | id, name, responsible, email, phone, tax_id, address | documento normalizado; unicidade pendente |
| Certifier | id, name, contact, portal, channel, active | desativação lógica |
| Vessel | id, client_id, name, type, registry, dimensions, certifier_id, status | FKs; medidas decimais |
| ServiceCatalog | id, name, default_price, active | preço decimal |
| Proposal/ProposalItem | id, number, client_id, vessel_id, status, dates, discount, total; item qty/unit/line | número único; itens filhos |
| ProposalAcceptance/Delivery | proposta, ator, data, canal, anexo, status/envio | aceite idempotente |
| ServiceOrder/Item | número, proposta, embarcação, estado, responsável; serviço, atribuição, agenda | estados validados |
| OSEvent | os_id, type, description, actor, payload, created_at | append-only |
| TechnicalDocument/Version | os_id, title, type; version, storage_id, hash, review/approval | versão única e imutável |
| Protocol/Dispatch/DispatchDocument | os_id, número, estado, ciclo; canal/data/prova; documento_version/result | snapshot imutável |
| ProtocolResponse | dispatch, tipo, data, motivo, ator | histórico não sobrescrito |
| ApprovedFile | protocolo, versão, storage, hash, supplemental | histórico preservado |
| Delivery/Dispatch/File | os, responsável, status; destinatário, data, canal, prova; arquivo aprovado | comprovante obrigatório |
| Receivable/Payment | valor original, status; valor, data, método, ativo, idempotency_key | decimal, chave única |
| FinancialEntry/Reversal | natureza, valor, categoria, fornecedor, vínculos; lançamento original, motivo | ledger append-only |
| Payable/Category/Supplier | valor, vencimento, competência, status; categoria/fornecedor | relações e defaults explícitos |
| Receipt | número, payment_id, issued_at | número único e sequência atômica |
| Commitment/Notification | título, responsável, prazo, prioridade, status; usuário, tipo, lida | destinatários e deduplicação |
| Folder/StoredFile | parent, owner, storage_key, original_name, MIME, size, hash | sem ciclos; ACL |
| AuditEvent/AppConfig | ator, ação, recurso, diff sanitizado; id, public_data, secret_ref | append-only; segredos fora do payload público |

**Convenções:** UUID; timestamps UTC; agenda com timezone America/Sao_Paulo; BRL decimal; CPF/CNPJ normalizado e mascarado. Exclusão lógica para registros operacionais/financeiros/documentais, salvo política legal aprovada. Documentos, remessas, respostas, pagamentos e auditoria append-only. Não aplicar defaults desconhecidos.

### 7.7 Concorrência e idempotência

- Transações para aceite, pagamento, estorno, protocolo, resposta, arquivo final, remessa e conclusão.
- Controle otimista por version ou lock de agregado.
- Idempotency-Key persistida com ator, hash do payload e resposta.
- Numeração de proposta/OS/recibo via sequência/contador atômico, nunca contagem de registros.
- Saldo derivado do ledger; cópias são reconciliadas.
- Outbox transacional para SMTP/notificações.
- Eventos duplicados deduplicados por event_id.
- Upload em quarentena, validação, hash e associação posterior.
- Retentativa nunca cria pagamento, recibo ou remessa duplicada.

### 7.8 Identidade e permissões

Papéis históricos observados incluem admin, tecnico e financeiro; cargo/função também influencia ações como entregador. Não tratar cargo e papel como sinônimos.

| Papel/função | Ação/recurso | Condição proposta | Verificação |
|---|---|---|---|
| Admin | usuários/papéis/configuração | MFA e reautenticação | Servidor |
| Comercial autorizado | proposta/aceite | módulo e estado elegível | Servidor |
| Técnico atribuído | executar serviço | atribuição ou supervisão | Servidor |
| Revisor | aprovar versão | função específica/separação de função | Servidor |
| Responsável de protocolo | remessa/resposta | acesso à OS e permissão | Servidor |
| Entregador | remessa de entrega | atribuição ou delegação | Servidor |
| Financeiro | pagamento/conta | permissão financeira | Servidor |
| Admin financeiro | estorno | motivo e trilha | Servidor |
| Responsável | compromisso | responsável atual; só status | Servidor |
| Dono de pasta | conteúdo | propriedade da pasta | Servidor |

Ciclo: convite/criação → primeiro acesso → login → rotação de sessão → logout/expiração → reset com token único e prazo → revogação após reset/desativação → bloqueio por tentativas → exclusão lógica com retenção de autoria. API nunca retorna senha temporária ou segredo sem canal seguro e regra aprovada.

### 7.9 Segurança e privacidade

- Fronteiras: navegador, API, banco, arquivos, SMTP, administrador e VPS.
- CSRF em sessão por cookie; SameSite, Secure sob TLS, HttpOnly, CSP, HSTS, rate limit e validação de origem.
- Autorização em leitura, escrita e download; botão oculto não é controle de segurança.
- MIME real/assinatura, extensão, tamanho, antivírus, quarentena e storage privado.
- Segredos SMTP, SESSION_SECRET e DATABASE_URL nunca em logs, respostas ou backup público.
- Backup cifrado, retenção e restore ensaiado.
- Auditoria de exportação, reset, alteração de papel, estorno, exclusão, wipe, restore e envio externo.
- LGPD: finalidade, base legal, minimização, retenção e atendimento a titulares dependem do dono.
- Wipe exige reautenticação, preview de impacto, backup verificado, dupla confirmação e auditoria.

### 7.10 Arquitetura global da experiência

**Navegação:** Visão geral; Comercial (clientes, embarcações, propostas, renovações); Operações (OS, agenda, equipe); Engenharia documental (documentos, revisão, biblioteca); Certificação (protocolos, exigências); Entregas; Financeiro; Colaboração (compromissos/notificações); Administração.

**Hierarquia:** alertas acionáveis → estado/próximo responsável → prazo/bloqueios → contexto cliente/embarcação/OS → histórico/documentos → ações secundárias.

**Padrões:** header com busca/notificações/perfil; sidebar recolhível; navegação mobile; breadcrumbs; contexto persistente; timeline unificada; listas paginadas e filtráveis; drawers para ações rápidas; painel de bloqueios com links para resolução; estados loading/empty/error/success/no-permission/offline. Cor nunca será único indicador.

**Direção visual:** produto B2B de engenharia naval, alta densidade controlada, temas claro/escuro, tokens semânticos, tipografia legível, espaçamento consistente, contraste AA, estados de workflow coerentes. Desktop prioriza produtividade; mobile prioriza consulta, agenda, anexos, notificações e entrega. Preservar atalhos úteis sem copiar o layout antigo.

### 7.11 Telas propostas

| ID | Rota/tela | Objetivo/capacidades |
|---|---|---|
| SCR-001 | /login | Autenticação e recuperação |
| SCR-002 | /overview | Dashboard e pipeline |
| SCR-003 | /clients | Cadastro e busca de clientes |
| SCR-004 | /vessels | Embarcações e ficha 360° |
| SCR-005 | /registrations | Certificadoras e serviços |
| SCR-006 | /proposals | Propostas, itens, aceite e envio |
| SCR-007 | /renewals | Renovações anuais |
| SCR-008 | /service-orders | Lista/kanban de OS e bloqueios |
| SCR-009 | /service-orders/:id | Detalhe, timeline, serviços, documentos e financeiro |
| SCR-010 | /agenda | Agenda por período e responsável |
| SCR-011 | /documents | Documentos, versões e biblioteca |
| SCR-012 | /protocols | Remessas, respostas e exigências |
| SCR-013 | /deliveries | Remessas, arquivos finais e comprovantes |
| SCR-014 | /finance | Recebíveis, pagamentos, estornos e pagáveis |
| SCR-015 | /commitments | Pendências e responsáveis |
| SCR-016 | /team | Equipe, permissões e carga |
| SCR-017 | /notifications | Alertas e preferências |
| SCR-018 | /settings | SMTP, branding, backup e auditoria |
| SCR-019 | /profile | Perfil, tema e sessão |
| SCR-020 | /search | Busca global |

Todas as telas devem ter estados de carregamento/vazio/erro/sucesso/sem permissão, responsividade, foco visível, labels, teclado e validação no servidor.

### 7.12 APIs e eventos propostos

Os contratos abaixo são novos, propostos, e não devem ser confundidos com rotas atuais.

| ID | Contrato proposto | Finalidade |
|---|---|---|
| API-001 | POST /api/v1/auth/sessions | Login |
| API-002 | DELETE /api/v1/auth/sessions/current | Logout/revogação |
| API-003 | POST /api/v1/auth/password-resets | Reset |
| API-004 | GET/POST/PATCH /api/v1/clients | Clientes |
| API-005 | GET/POST/PATCH /api/v1/vessels | Embarcações |
| API-006 | GET/POST/PATCH /api/v1/proposals | Propostas |
| API-007 | POST /api/v1/proposals/{id}/acceptance | Aceite |
| API-008 | POST /api/v1/proposals/{id}/deliveries | Envio comercial |
| API-009 | GET/POST/PATCH /api/v1/service-orders | OS |
| API-010 | POST /api/v1/service-orders/{id}/commands | Transição de OS |
| API-011 | GET/POST /api/v1/agenda | Agenda |
| API-012 | POST /api/v1/documents/{id}/versions | Nova versão |
| API-013 | POST /api/v1/documents/{id}/reviews | Revisão |
| API-014 | POST /api/v1/protocols/{id}/dispatches | Remessa |
| API-015 | POST /api/v1/protocols/{id}/responses | Resposta externa |
| API-016 | POST /api/v1/protocols/{id}/final-files | Arquivo final |
| API-017 | POST /api/v1/deliveries/{id}/dispatches | Remessa de entrega |
| API-018 | GET /api/v1/service-orders/{id}/readiness | Bloqueios |
| API-019 | POST /api/v1/receivables/{id}/payments | Pagamento |
| API-020 | POST /api/v1/payments/{id}/reversals | Estorno |
| API-021 | GET/POST/PATCH /api/v1/payables | Contas a pagar |
| API-022 | GET/POST/PATCH /api/v1/commitments | Compromissos |
| API-023 | GET /api/v1/search | Busca |
| API-024 | GET/POST /api/v1/admin/backups | Backup/restore |

Erro uniforme: code, message, details opcional, correlationId. Paginação page/pageSize/total/totalPages. Dinheiro como string decimal. Datas ISO-8601 com timezone. Idempotency-Key em comandos não naturalmente idempotentes. Timeouts/backoff limitados.

Eventos: EVT-001 proposal.accepted; EVT-002 service_order.transitioned; EVT-003 document.version.created; EVT-004 document.reviewed; EVT-005 protocol.dispatch.confirmed; EVT-006 protocol.response.recorded; EVT-007 delivery.dispatch.completed; EVT-008 payment.recorded; EVT-009 payment.reversed; EVT-010 commitment.status.changed; EVT-011 notification.created. Todo evento inclui event_id, occurred_at, aggregate_id, actor_id e correlation_id.

### 7.13 Testes planejados (não executados)

| ID | Objetivo | Critério de aprovação |
|---|---|---|
| TST-001 | Login/logout, usuário inativo e sessão expirada | Sessão revogada não acessa API |
| TST-002 | Matriz papel × módulo × recurso | Permissões allow/deny corretas |
| TST-003 | CPF/CNPJ e deduplicação | Inválidos rejeitados |
| TST-004 | Cálculo de proposta/desconto | Decimal exato e total correto |
| TST-005 | Aceite duplicado concorrente | Um aceite lógico e vínculos únicos |
| TST-006 | Renovação e data-base | Elegibilidade correta |
| TST-007 | Agenda/timezone/conflito | Períodos e fuso corretos |
| TST-008 | Pagamento, saldo, status, estorno e duplicidade | Saldo/status reconciliados |
| TST-009 | Concorrência de transição/prontidão OS | Apenas estado válido persiste |
| TST-010 | Backup/restore e relações | Integridade referencial preservada |
| TST-011 | Acesso direto a endpoints | Sem acesso indevido ou vazamento |
| TST-012 | Upload, MIME, path traversal e download | Arquivos maliciosos bloqueados |
| TST-013 | SMTP indisponível/outbox | Retentativa sem duplicidade |
| TST-014 | Imutabilidade de versão/remessa | Snapshot antigo não muda |
| TST-015 | Privacidade de backup/exportação | Segredos e dados não autorizados ausentes |
| TST-016 | Exigência e ciclo de correção | Histórico preservado |
| TST-017 | Entrega parcial/final/suplementar | Remessas e comprovantes íntegros |
| TST-018 | Bloqueios e conclusão | Conclusão só após todos os critérios |
| TST-019 | Compromissos e destinatários | Responsável altera só status |
| TST-020 | Dashboard e busca por permissão | Totais e acesso corretos |
| TST-021 | Biblioteca e propriedade | ACL e auditoria corretas |
| TST-022 | PDF/CSV/relatórios | Conteúdo/totais equivalentes |
| TST-023 | Acessibilidade/responsividade | WCAG e breakpoints aprovados |
| TST-024 | Desempenho com massa sintética | SLO definido e atingido |
| TST-025 | Recuperação operacional | Restore validado com hashes/contagens |

## 8. Roteiro A — Construção do zero

Tarefas futuras da segunda IA. Nenhum comando foi executado aqui.

| ID | Tarefa/prioridade | Pré-requisitos | Critério verificável |
|---|---|---|---|
| TSK-001 | Bootstrap/CI (P0) | ADR-001/2 | Build e health em repo vazio |
| TSK-002 | Schema e migrações iniciais (P0) | TSK-001, PEND-001 | Migração em banco descartável e integridade |
| TSK-003 | Sessões/RBAC (P0) | TSK-002 | TST-001/2 |
| TSK-004 | Clientes/certificadoras/serviços (P0) | TSK-003 | TST-003 |
| TSK-005 | Embarcações (P0) | TSK-004 | Relações e validações |
| TSK-006 | Motor decimal e propostas (P0) | TSK-005, PEND-002 | TST-004 |
| TSK-007 | Aceite/envio/renovação (P0) | TSK-006 | TST-005/6 |
| TSK-008 | OS e máquina de estados (P0) | TSK-007, PEND-003 | TST-009 |
| TSK-009 | Agenda/atribuições (P0) | TSK-008 | TST-007 |
| TSK-010 | Documentos/versionamento (P0) | TSK-008 | TST-014 |
| TSK-011 | Protocolos/remessas/respostas (P0) | TSK-010, PEND-004 | TST-016 |
| TSK-012 | Arquivos finais/entregas (P0) | TSK-011 | TST-017 |
| TSK-013 | Prontidão/conclusão (P0) | TSK-008..12, PEND-005 | TST-018 |
| TSK-014 | Recebíveis/pagamentos (P0) | TSK-007/8, PEND-006 | TST-008 |
| TSK-015 | Financeiro complementar/estornos (P1) | TSK-014 | TST-008/15 |
| TSK-016 | Compromissos/notificações (P1) | TSK-003/8 | TST-019 |
| TSK-017 | Dashboard/busca (P1) | TSK-004..16 | TST-020 |
| TSK-018 | Biblioteca/arquivos (P1) | TSK-003/10 | TST-012/21 |
| TSK-019 | Perfil/tema/branding/SMTP (P1) | TSK-003 | TST-013 |
| TSK-020 | PDF/CSV/relatórios (P1) | TSK-006/14/17 | TST-022 |
| TSK-021 | Backup/restore/operação (P1) | TSK-002..20 | TST-010/25 |
| TSK-022 | Segurança/a11y/performance (P1) | TSK-001..21 | TST-011/12/15/23/24 |
| TSK-023 | Migração de dados/ensaio (P0 antes do corte) | TSK-002..21, Roteiro B | Todos registros classificados e reconciliados |
| TSK-024 | Staging/aceite/produção (P1) | TSK-023 | Smoke tests e go/no-go aprovados |

Procedimentos para a segunda IA: após TSK-001 executar npm ci, npm run lint, npm test e npm run build em ambiente limpo; cada migração deve ser testada em banco descartável; cada fatia deve ter testes de domínio/integração/UI; antes do corte, restaurar backup em staging, comparar contagens, FKs, hashes de arquivos e totais financeiros. Estes procedimentos não foram executados na inspeção.

## 9. Roteiro B — Transição do legado

**Aplicável:** existem dados persistentes, usuários, uploads, propostas, OS, documentos, protocolos, pagamentos, recibos, compromissos e documentação de backup/restauração.

### Estratégia

1. Inventariar schema real e versão de migrações em cópia sanitizada.
2. Preparar staging isolado.
3. Mapear entidades/campos, defaults, nulabilidade, IDs, unicidade, relacionamentos, histórico, exclusões e dados derivados.
4. Fazer dry-run sem escrita na origem; gerar relatório de duplicados, órfãos e rejeitados.
5. Migrar para destino vazio, preservando UUIDs e relações.
6. Reconciliar contagens, FKs, hashes de arquivos e valores financeiros.
7. Ensaiar restauração e operação paralela somente leitura.
8. Congelar escrita na janela de corte, aplicar delta e validar.
9. Manter rollback sem sobrescrever o legado até aceite do dono.
10. Desativar legado somente após período de observação e autorização.

### Mapeamento preliminar

| Origem | Destino | Transformação/risco | Situação |
|---|---|---|---|
| users | User/Role/Permission | Preservar hash sem revelar; mapear permissões | PENDENTE política de reset/hash |
| clients | Client | Normalizar documento/contato | Parcial |
| certifiers | Certifier | Preservar dados e canal | Parcial |
| vessels | Vessel | Normalizar relação, medidas e valores | PENDENTE campos redundantes |
| proposals/itens JSON | Proposal/ProposalItem | Explodir itens preservando ordem/totais | PENDENTE formato histórico |
| acceptance/deliveries | Acceptance/Delivery | Preservar autoria/anexos/status | Parcial |
| service_orders/items | ServiceOrder/Item | Mapear estados/atribuições | PENDENTE estados completos |
| tasks/schedules | WorkItem/Schedule | Resolver sobreposição de tarefas e itens OS | PENDENTE |
| documents/versions | TechnicalDocument/Version | Preservar todas versões e estados | PENDENTE |
| protocols/dispatches/responses | Protocol/Dispatch/Response | Preservar ciclos/anexos/resultados | Parcial |
| approved files/deliveries | ApprovedFile/Delivery/Dispatch | Preservar remessas e comprovantes | Parcial |
| receivables/payments/financial_entries | Receivable/Payment/Ledger | Reconciliar sem duplicar | PENDENTE crítico |
| payables/categories/suppliers | Payable/Category/Supplier | Preservar competência/vencimento | Parcial |
| commitments/notifications | Commitment/Notification | Preservar destinatários e estado lido | Parcial |
| library folders/files/audit | Folder/StoredFile/AuditEvent | Preservar hierarquia/proprietário | PENDENTE arquivos/retenção |
| app_configs | AppConfig | Separar segredo e configuração pública | PENDENTE |
| uploads | Storage privado | Hash, MIME, vínculo e ACL | PENDENTE inventário de arquivos |

Não apagar origem. Não associar registros ambíguos por aproximação. Pagamentos sem recebível inequívoco ficam sem alocação até conciliação humana. Ponto sem retorno é a troca da origem oficial de escrita ou qualquer operação destrutiva na base antiga; exige autorização expressa. Abortar se houver divergência financeira, FKs inválidas, arquivos ausentes, IDs duplicados ou falha de restore.

## 10. Pendências isoladas

| ID | Informação ausente | Impacto | Pode avançar | Bloqueio/resolução |
|---|---|---|---|---|
| PEND-001 | Schema real de produção/migrações aplicadas | Migração | Modelo novo/UI | Snapshot sanitizado e journal |
| PEND-002 | Numeração, desconto, validade, arredondamento e preço comercial | Propostas | Cadastros e shell | Aprovação do dono com exemplos |
| PEND-003 | Máquina de estados completa da OS e papéis | Operações | Cadastro/UI base | Auditar rotas e aprovar transições |
| PEND-004 | Canais/evidências/autoridade de certificadora | Protocolos | Biblioteca/documentos | Validar processo real |
| PEND-005 | Regras de conclusão/reabertura e exceções | Encerramento | Readiness com bloqueios confirmados | Decisão do dono |
| PEND-006 | Regras contábeis/fiscais, estornos e competência | Financeiro | Cadastros/ledger base | Responsável financeiro/dono |
| PEND-007 | Papéis, cargos e separação de funções | Segurança | Infra RBAC | Matriz aprovada |
| PEND-008 | VPS, domínio, SMTP, storage e produção oficiais | Deploy | Construção local | Inventário autorizado |
| PEND-009 | Retenção, LGPD e exclusão física/lógica | Privacidade | Controles genéricos | Decisão jurídica/administrativa |
| PEND-010 | Frequência e exceções reais das jornadas | UX | Navegação global | Entrevista/observação |
| PEND-011 | Uso efetivo do Google GenAI | Paridade | Núcleo sem IA | Rastrear imports/consumidores |
| PEND-012 | Estado de alterações locais do Git | Proveniência | Engenharia por arquivos | Inspeção Git estática controlada |

PEND-002 não bloqueia autenticação/cadastros; PEND-004 não bloqueia biblioteca; PEND-006 não bloqueia agenda; PEND-008 bloqueia deploy, não construção local; PEND-009 bloqueia purga, não leitura autorizada; PEND-011 bloqueia apenas dependências de IA. Não inventar contratos para as áreas pendentes.

## 11. Auditoria adversarial

| ID | Critério | Status | Evidência/IDs | Lacuna |
|---|---|---|---|---|
| AUD-001 | Cobertura quantitativa/qualitativa | PARCIAL | Seção 2 | Universo total não contado |
| AUD-002 | Profundidade crítica | PARCIAL | EV-009..024 | Rotas críticas precisam leitura integral |
| AUD-003 | Capacidades ocultas/administrativas | PARCIAL | CAP-001..25, EV-017 | Ações contextuais podem faltar |
| AUD-004 | Paridade funcional/resultados | PARCIAL | CAP/RF | Regras pendentes |
| AUD-005 | Separação fato/proposta | PASSOU | EV/RF/ADR/PEND | Separação mantida |
| AUD-006 | Riscos graves e recuperação | PARCIAL | RISC-001..8 | Runbooks/limiares pendentes |
| AUD-007 | Coerência dados/UI/API/fluxos | PARCIAL | SCR/API/modelo | Schema integral pendente |
| AUD-008 | Concorrência/idempotência | PARCIAL | RNF-003/RISC-001/2 | Legado não testado |
| AUD-009 | Autorização server-side | PARCIAL | EV-006/7 | Matriz endpoint completa pendente |
| AUD-010 | Arquitetura global da experiência | PASSOU | 7.10 | Detalhes refinados na construção |
| AUD-011 | Rastreabilidade | PARCIAL | CAP/RF/TSK/TST | Capacidades condicionadas por PEND |
| AUD-012 | Roteiro A implementável | PARCIAL | TSK-001..24 | Fluxos críticos condicionados |
| AUD-013 | Roteiro B | PARCIAL | Seção 9 | Dados reais pendentes |
| AUD-014 | Operação/entrega | PARCIAL | RNF-007, TSK-021 e TST-025 | RPO/RTO e produção não verificados |
| AUD-015 | Autocontenção | PASSOU COM RESSALVA | Documento | Pendências claramente declaradas |
| AUD-016 | Sem segredos/dados pessoais | PASSOU | Seção 2.1 | Arquivos sensíveis excluídos |
| AUD-017 | Integridade do arquivo | PASSOU | Gravação final e releitura integral em 08/12/2026 | Nenhuma pendência de integridade do documento |
| AUD-018 | Jornadas com evidências | PARCIAL | JRN-001..8 | Frequência não medida |
| AUD-019 | Pendências isoladas | PASSOU | PEND-001..12 | Dependências locais descritas |
| AUD-020 | Critério de remoção | PASSOU | CAP-001..25 | Nenhuma remoção |

**Ensaio sem legado:** outra IA consegue iniciar bootstrap, arquitetura modular, autenticação base, cadastros e shell. Não consegue fechar proposta/aceite/OS/financeiro/protocolo sem PEND-002..007 e leitura adicional. O ensaio não passou integralmente; prontidão permanece PARCIAL.

Correções incorporadas: bloqueios de conclusão explicitados; arquivos/versões/remessas separados; idempotência/outbox/numeração atômica incluídas; conciliação ambígua preservada como pendência; módulos independentes liberados; nenhuma capacidade removida.

## 12. Rastreabilidade mínima

| CAP | RF | JRN/FLX | SCR/API | TSK | TST |
|---|---|---|---|---|---|
| CAP-001 | RF-001/26 | JRN-008 | SCR-001/19, API-001..3 | TSK-003/19 | TST-001 |
| CAP-002 | RF-002/26 | JRN-008 | SCR-016/18 | TSK-003/19 | TST-002 |
| CAP-003 | RF-003 | JRN-001 | SCR-003/API-004 | TSK-004 | TST-003 |
| CAP-004/5 | RF-004 | JRN-001 | SCR-005 | TSK-004 | TST-003 |
| CAP-006 | RF-005 | JRN-001 | SCR-004/API-005 | TSK-005 | TST-003 |
| CAP-007 | RF-006/7 | JRN-002/FLX-001 | SCR-006/API-006 | TSK-006 | TST-004 |
| CAP-008 | RF-008 | JRN-002 | SCR-006/API-007 | TSK-007 | TST-005 |
| CAP-009/10 | RF-009/10 | JRN-002 | SCR-006/7/API-008 | TSK-007/19 | TST-006/13 |
| CAP-011/13 | RF-011/13 | JRN-003/FLX-002 | SCR-008/9/API-009/10 | TSK-008 | TST-009 |
| CAP-012 | RF-012 | JRN-003 | SCR-010/API-011 | TSK-009 | TST-007 |
| CAP-014 | RF-014 | JRN-004 | SCR-011/API-012/13 | TSK-010 | TST-014 |
| CAP-015/16 | RF-015/16 | JRN-005/FLX-003 | SCR-012/API-014/15 | TSK-011 | TST-016 |
| CAP-017/18 | RF-017 | JRN-006 | SCR-013/API-016/17 | TSK-012 | TST-017 |
| CAP-019 | RF-018 | FLX-004 | SCR-009/API-018 | TSK-013 | TST-018 |
| CAP-020/21 | RF-019..21 | JRN-007/FLX-005 | SCR-014/API-019..21 | TSK-014/15 | TST-008 |
| CAP-022 | RF-022 | JRN-008/FLX-006 | SCR-015/17/API-022 | TSK-016 | TST-019 |
| CAP-023/24 | RF-023/24 | JRN-008 | SCR-002/20/API-023 | TSK-017 | TST-020 |
| CAP-025 | RF-025 | FLX-007 | SCR-011 | TSK-018 | TST-012/21 |

Relatórios/PDF/CSV transversais: RF-028 → TSK-020 → TST-022. A matriz é mínima e deve ser refinada após leitura integral. Capacidades pendentes não recebem contratos inventados.

## 13. Registro de execução e retomada

| Modo | Lote | Entregáveis | Critério | Status | Pendências | Retomada |
|---|---|---|---|---|---|---|
| EXPLORE | 1 raiz/manifests | Stack, Docker, docs | Raiz acessível, segredos excluídos | PARCIAL | PEND-008/12 | Git/lockfile estático |
| EXPLORE | 2 UI | Abas/componentes/jornadas | 13 abas identificadas | PARCIAL | PEND-010 | Ler componentes por módulo |
| EXPLORE | 3 backend/dados | Rotas/schema/migrações/regras | 21 rotas, 38 migrações e regras críticas identificadas | PARCIAL | PEND-001..7 | Completar propostas/OS/financeiro/protocolos |
| PLAN | 1 | CAP/JRN/FLX/matriz | Decisão para todas CAP catalogadas | PARCIAL | PEND-002..7 | Resolver divergências |
| ARCHITECT | 1 | RF/RNF/ADR/dados/API/UI/testes/roteiros | Especificação autocontida | PARCIAL | PEND-001..9 | Refinar contratos |
| AUDIT | 1 | AUD e correções | Lacunas registradas | PARCIAL | PEND-001..12 | Segundo ciclo após aprofundamento |
| FINAL | 1 | Markdown | Arquivo relido em blocos e metadados conferidos | PASSOU | Nenhuma pendência de gravação; prontidão do plano segue PARCIAL | Auditoria adicional do legado permanece pendente |

## 14. Registro de IDs e glossário

- EV-001..030; CAP-001..025; JRN-001..008; FLX-001..008.
- RF-001..028; RNF-001..012; RISC-001..008; SUG-001..010.
- API-001..024; EVT-001..011; SCR-001..020; ADR-001..008.
- TSK-001..024; TST-001..025; PEND-001..012; AUD-001..020.

Decisões: PRESERVAR, CORRIGIR, MODERNIZAR, EVOLUIR, SUBSTITUIR INTERNAMENTE, REMOVER (só com autorização/justificativa) e PENDENTE. Profundidade: SUPERFICIAL, PARCIAL, PROFUNDA, BLOQUEADA. Status do plano: PASSOU, PARCIAL, BLOQUEADO.

## 15. Verificação final

- [x] Diretório resolvido e acessível.
- [x] Nome escolhido uma vez: PLANO-RECONSTRUCAO-osvaldo-naval.md.
- [x] Estrutura, sumário e seções principais presentes.
- [x] Segredos, dumps e dados locais excluídos.
- [x] Nenhuma capacidade removida.
- [x] Fatos, inferências, propostas e pendências separados.
- [x] Jornadas, arquitetura global, Roteiros A/B e auditoria incluídos.
- [x] Arquivo gravado e relido em blocos; a releitura final cobriu o conteúdo até o encerramento.
- [x] Metadados finais confirmam arquivo texto com 671 linhas; IDs sequenciais foram revisados na matriz/registro.
- [x] Nenhum código, teste, serviço, migração ou consulta ao banco executado.
- [x] Nenhum arquivo legado alterado durante a investigação.

**Conclusão:** PARCIAL — IMPLEMENTAÇÃO CONDICIONADA. A segunda IA pode iniciar bootstrap, arquitetura modular, autenticação base e cadastros independentes. Não deve assumir regras comerciais/financeiras, transições completas de OS, política de certificadoras, autorização final ou migração até resolver as pendências correspondentes.
## 16. Auditoria integral aprofundada — critério de verdade funcional

**Escopo desta revisão:** aprofundamento em 08/12/2026, com leitura dos 21 módulos de rotas, pontos centrais do frontend, modelo Drizzle, 38 arquivos SQL, journal, serviços de domínio, permissões, configuração Docker e catálogo PostgreSQL real. A leitura do banco foi feita em transação explicitamente `READ ONLY`. Nenhuma escrita, migração, seed, wipe, restauração, teste ou alteração do legado foi executada.

### 16.1 Regra de classificação adotada

| Classe | Significado | Como entra na reconstrução |
|---|---|---|
| REAL — persistido | Existe interface/API, gravação no banco e leitura do dado persistido coerente | Preservar regra de negócio após confirmar exceções |
| IMPLEMENTADO — não comprovado | Há código de rota/serviço e persistência prevista, mas não houve teste funcional ponta a ponta | Reimplementar com testes; não declarar operação validada |
| PARCIAL | Parte do fluxo persiste, mas há lacunas, caminhos paralelos ou estados não fechados | Unificar e completar antes de liberar |
| UI SEM BACKEND | Tela/ação visual sem endpoint ou operação persistente correspondente | Não contar como capacidade atual; considerar apenas como intenção |
| MOCK / DEMONSTRATIVO | Massa fixa, valor ilustrativo, placeholder, link '#', simulação local ou dado de exemplo | Excluir da base operacional; usar somente em protótipo isolado |
| LEGADO / DUPLICADO | Caminho antigo coexistindo com fluxo integrado mais novo | Não replicar automaticamente; escolher contrato canônico |
| PROPOSTA TO-BE | Melhoria arquitetural ainda não implementada | Identificar claramente como requisito novo |

A presença de um endpoint não prova que o fluxo funciona em produção. A presença de uma tela também não prova persistência. Para o novo sistema, a unidade de verdade é: **ação de negócio → autorização no servidor → validação → transação/persistência → evento/auditoria → resposta → atualização da interface**.

### 16.2 Resultado da separação entre interface e backend

- A aplicação principal `src/App.tsx` obtém a sessão por `/api/auth/me` e carrega dados por endpoints. O fluxo principal não inicializa os cadastros operacionais com os arrays de exemplo de `src/data/initialData.ts`.
- `initialData.ts` contém conjuntos estáticos de usuários, clientes, embarcações, propostas, tarefas, lançamentos, pendências e protocolos. Esses conjuntos não são usados como fonte operacional no App principal; **não devem ser importados nem semeados na reconstrução**.
- A única referência operacional localizada a esse arquivo fora dele é `INITIAL_STANDARD_OBSERVATIONS), usada como texto padrão na tela de propostas. Esse texto deve virar configuração/modelo de documento administrável, não massa de registros.
- `DeployConfigView.tsx` e `MobileExecutiveDashboard.tsx` existem na pasta de componentes, mas não são montados pelo `App.tsx` atual. Não considerar essas telas como módulo operacional atual sem confirmar outro ponto de entrada.
- A UI principal monta 13 áreas: dashboard, embarcações, tarefas/agenda, propostas, OS, financeiro, protocolos, equipe, documentos, configurações, compromissos, cadastros e renovações.
- Os componentes centrais consultam endpoints reais; ainda assim, cada operação fica classificada como implementada/não comprovada até execução de testes ponta a ponta. Nenhum teste foi executado nesta auditoria.

### 16.3 Evidência de que o sistema foi construído incrementalmente

1. Existem 21 módulos de rota montados no servidor e 127 declarações HTTP de rota identificadas por inspeção estática.
2. Há fluxos antigos e integrados coexistindo: tarefas/documentos/submissões externas legadas e o fluxo novo de protocolos com ciclos, remessas, respostas, versões congeladas e arquivos finais.
3. O modelo financeiro evoluiu de lançamentos agregados para contas a receber, pagamentos vinculados, conciliação e contas a pagar.
4. A estrutura de entregas evoluiu para remessas e documentos entregues individualmente, com reabertura suplementar.
5. A configuração de permissões combina papel, permissões por ação e acesso modular persistido em JSON.
6. Há dois universos de documentos: documentos técnicos vinculados à OS e biblioteca geral de arquivos, com ciclos de vida e controles distintos.
7. Há campos redundantes/desnormalizados em várias entidades (nomes de cliente/embarcação armazenados junto aos IDs) e estados representados por texto livre.
8. O banco real contém estruturas que não estão declaradas no schema Drizzle atual, e o histórico de migrações não fecha com o journal/arquivos atuais. Esses pontos são bloqueios para migração confiável.

### 16.4 Inventário de rotas backend — contratos realmente montados

Prefixos são montados em `server.ts`. Os caminhos abaixo são relativos ao prefixo informado. Os verbos e caminhos foram extraídos dos 21 módulos de rota; nomes de parâmetros permanecem simbólicos.

| Prefixo | Operações declaradas |
|---|---|
| `/api/auth` | POST /login, POST /logout, GET /me, PUT /me |
| `/api/users` | GET /, POST /, PUT /:id, POST /:id/reset-password |
| `/api/clients` | GET /, GET /list, POST /, PUT /:id |
| `/api/vessels` | GET /, GET /list, POST /, PUT /:id |
| `/api/proposals` | GET /list, GET /, POST /, POST /:id/renewal, PUT /renewals/:id/base-date, PUT /:id, GET /:id/acceptance, POST /:id/send-email, POST /:id/deliveries, GET /:id/deliveries, POST /:id/accept, GET /:id/acceptance-document/:file, GET /renewals/due |
| `/api/tasks` | GET /agenda, GET /, POST /, PUT /:id |
| `/api/finance` | GET /summary, GET /, POST /:id/send-receipt-email, GET /export/csv, POST /, PUT /:id, DELETE /:id, GET /status/:id |
| `/api/protocols` | GET /list, GET /, GET /:id/email-recipient, GET /:id, POST /:id/send-email, POST /, POST /:id/confirm-dispatch, POST /:id/responses, POST /:id/final-documents, POST /:id/final-documents/supplemental, POST /:id/resend, PUT /:id |
| `/api/critical-pendings` | GET / |
| `/api/settings` | GET /:type, PUT /:type, POST /email/test, GET /data/backup, POST /data/restore, POST /data/wipe |
| `/api/upload` | POST /, GET /files/:filename |
| `/api/service-orders` | GET /, GET /pending-actions, GET /notifications, GET /list, POST /notifications/read-all, POST /notifications/:id/read, PUT /items/:itemId, POST /items/:itemId/schedule, POST /items/:itemId/comments, GET /:id, GET /:id/relatorio, POST /:id/schedule, POST /:id/vistoria, POST /documents/:id/versions, POST /documents/:id/review, POST /documents/:id/approve, POST /:id/submit-external, POST /:id/external-response, POST /:id/print-confirm, GET /deliveries/mine, POST /:id/delivery/start, POST /:id/delivery/dispatches, POST /:id/final-review, POST /:id/deliver, POST /:id/complete, POST /:id/cancel |
| `/api/receivables` | GET /, GET /list, GET /:id, POST /:id/payments, POST /payments/:id/receipt |
| `/api/payables` | GET /categories, GET /suppliers, POST /suppliers, GET /, GET /list, POST /, POST /:id/payments, POST /:id/cancel |
| `/api/commitments` | GET /, POST /, PUT /:id, POST /:id/anexos, DELETE /:id/anexos/:attachmentId, DELETE /:id |
| `/api/certifiers` | GET /, POST /, PUT /:id, DELETE /:id |
| `/api/services` | GET /, POST /, PUT /:id, DELETE /:id |
| `/api/document-library` | GET /overview, GET /folders/:id, POST /folders, POST /upload, GET /files/:id/content, POST /files/:id/trash, GET /trash, POST /files/:id/restore, DELETE /files/:id |
| `/api/dashboard` | GET /summary |
| `/api/search` | GET / |
| `/api/branding` | GET /logo |

**Total observado:** 21 módulos e 127 declarações de rota. As rotas são contratos AS-IS do código, não garantia de que cada tela as utiliza nem de que todas passam em runtime. Rotas de administração destrutivas foram apenas inspecionadas; não foram chamadas.
### 16.5 Fluxos reais identificados no backend

#### A. Autenticação, sessão e perfil
- Login recebe e-mail/senha, normaliza o e-mail, verifica hash Argon2, bloqueia usuário inativo e cria sessão Express persistida em PostgreSQL (`user_sessions`).
- Há limite em memória por IP+e-mail: 8 tentativas em janela de 15 minutos. Como o contador é local ao processo, não é um limitador distribuído.
- Logout destrói sessão. `/me` revalida usuário no banco. Perfil permite nome, e-mail, cargo, avatar, tema e troca de senha.
- Não foi encontrado fluxo público de autoatendimento para redefinição de senha; o reset é administrativo, com senha temporária e expiração em 24h.
- A senha temporária é devolvida no corpo da resposta do endpoint administrativo de reset. A nova arquitetura deve exibi-la uma única vez, evitar logs e exigir troca obrigatória no primeiro acesso.

#### B. Cadastros
- Clientes: listar, listar paginado/pesquisável, criar e editar; valida CPF/CNPJ e tenta impedir duplicidade por nome via busca prévia.
- Embarcações: listar, listar com filtro/paginação, criar e editar; encerramento da embarcação bloqueia se houver OS ativa, documentos não aprovados ou saldo de recebíveis.
- Certificadoras: CRUD lógico; exclusão é desativação (`ativo=false`). Existem campos de portal, canal, setor, endereço e instruções no banco real.
- Serviços: catálogo com nome, valor padrão e ativo.
- Observação: a prevenção de duplicidade por nome em clientes/certificadoras é feita por leitura prévia, sem constraint única correspondente no catálogo observado; concorrência pode gerar duplicatas.

#### C. Propostas, aceite e renovação
- Proposta pode conter uma ou várias embarcações, itens JSON, desconto, prazo, condições de pagamento, observações e status.
- O backend calcula subtotal como soma de quantidade × valor unitário, limita desconto ao subtotal e persiste o total calculado.
- Criação gera numeração com contagem de registros no ano + deslocamento fixo; renovação anual exige proposta aprovada com data de aceite há pelo menos 365 dias.
- Atualização de proposta aprovada é restringida; o aceite formal gera vínculo de aceite, OS e contas financeiras conforme o fluxo de domínio.
- Há trilha de entregas da proposta por canal e envio de e-mail; o SMTP depende de configuração externa.
- Pontos críticos: numeração por contagem não é segura sob concorrência; cálculo usa Number de JavaScript em vez de decimal monetário exato; não foi comprovada assinatura eletrônica qualificada nem integração automática com cliente.

#### D. Ordem de Serviço e execução técnica
- OS contém número, proposta, embarcação, cliente, status, responsável técnico, datas e observações; itens de OS guardam descrição, quantidade, valor, tipo, status, técnico e dados de agenda.
- Agenda pode ser registrada na OS ou por item; a rota de item tem atribuição, agendamento e comentários.
- Vistoria muda estado da OS; ao concluir vistoria, exige todos os itens concluídos e pode gerar documentos técnicos automaticamente a partir dos itens.
- Documento possui versões; cada versão registra arquivo, autor, comentário, origem, revisão e aprovação. Revisão/aprovação técnica são operações separadas.
- Relatório da OS agrega embarcação, serviços, documentos/versões, protocolos, remessas e entregas.
- O backend possui endpoints antigos de submissão/resposta externa e endpoints do fluxo integrado de protocolo. O novo sistema deve escolher um único domínio canônico para não duplicar o mesmo evento em tabelas diferentes.

#### E. Protocolo externo e correções
- Protocolo integrado tem ciclo, remessa, documentos e versões congeladas; confirmação de envio exige canal e comprovante, e código de rastreio quando correio.
- Resposta externa exige tipo permitido, ao menos um anexo e documentos selecionados pertencentes à remessa atual.
- Resultado de exigência atualiza protocolo e OS para correção; aprovação de todos os documentos pode mover OS para aguardando entrega.
- Reenvio cria novo ciclo e nova remessa apenas com versões corrigidas, revisadas e aprovadas tecnicamente.
- Arquivo final aprovado é anexado após aprovação externa; o fluxo cria/atualiza a tarefa de entrega e recalcula bloqueios.
- Documento final suplementar preserva arquivo/remessa anterior e reabre a entrega; a ação é restrita a administrador.
- O envio físico, portal ou correio é uma ação humana externa. O sistema registra preparação, comprovante e resposta; não há prova de integração automática com certificadoras.

#### F. Entrega
- Entrega possui responsável, status, início, conclusão, motivo de reabertura e remessas.
- Remessas ligam cada arquivo final aprovado a uma entrega e guardam destino, meio, recebedor, data, comprovante e responsável.
- A finalização exige todos os arquivos finais enviados e remessa final comprovada.
- Reabertura suplementar preserva histórico, mas a lógica de atribuição automática depende de haver exatamente um usuário elegível.
- O fechamento final da OS é uma ação administrativa separada da conclusão do trabalho do entregador.

#### G. Financeiro
- Recebíveis derivam de proposta e podem vincular OS, embarcação, cliente e compromisso. Pagamentos são entidades próprias, com flag ativo, e geram lançamento financeiro associado na mesma transação.
- Baixa de recebível usa lock transacional por conta, impede pagamentos acima do saldo e recalcula status; pagamento também recalcula valor recebido da embarcação e prontidão da OS.
- Recibo é gerado para pagamento, com número sequencial por contagem anual.
- Contas a pagar têm fornecedor, categoria, embarcação, valor original, competência, vencimento e status; baixas geram lançamentos de despesa.
- Lançamentos financeiros suportam natureza entrada/saída, tipo, NF, série, anexos, conciliação, estorno e vínculo com contas.
- Há exportação CSV, envio de recibo por e-mail e resumo financeiro.
- Pontos críticos: número de recibo e de proposta é gerado por contagem sem sequência transacional dedicada; contas a pagar calculam saldo por lançamentos sem a mesma proteção de lock vista em recebíveis; regra de estorno/ledger e competência precisa ser formalizada antes de reescrever.

#### H. Compromissos, tarefas e notificações
- Compromissos têm título, embarcação, responsável, vencimento, prioridade, status, destinatários e anexos PDF. Responsável comum só pode alterar status; administrador pode editar e excluir.
- Mudança de status dispara notificações para destinatários.
- Tarefas legadas têm agenda com período, fuso `America/Belem`, paginação e carga de equipe.
- Notificações de OS são lidas individualmente ou em lote. Há notificações de atribuição, agenda, vistoria, entrega e alterações de compromissos.

#### I. Biblioteca documental
- Pastas hierárquicas, arquivos, proprietário, pasta, auditoria, lixeira, restauração e exclusão definitiva.
- Upload permite formatos documentais/técnicos selecionados e limite de 25 MB.
- Download exige sessão e acesso ao módulo; exclusão definitiva exige administrador, item na lixeira e confirmação digitando nome.
- A biblioteca é diferente dos documentos técnicos de OS e dos anexos de protocolo/financeiro.

#### J. Administração e operação
- Configuração de e-mail SMTP, assinatura, logo/branding e teste de envio.
- Backup JSON percorre tabelas listadas no código.
- Restore valida nomes/formato, trunca tabelas do backup e reinsere dados em ordem; é operação destrutiva e não foi executada.
- Wipe tem níveis de limpeza transacional e ampla; remove registros e arquivos da biblioteca em escopo definido. É operação destrutiva e não foi executada.
- Health check `/healthz` responde status da aplicação; containers estavam saudáveis no momento da inspeção.
## 17. Banco de dados real — catálogo e dicionário

### 17.1 Evidência de conexão e escopo

**Banco consultado:** `nautilus_db`, PostgreSQL 16.14, schema `public`, usuário de conexão `nautilus_user`. A consulta foi executada em bloco `BEGIN READ ONLY ... COMMIT`; não foram selecionados nomes, e-mails, senhas, documentos pessoais ou valores de transações. As contagens abaixo descrevem estrutura, não qualidade dos registros.

| Métrica do catálogo instalado | Resultado |
|---|---:|
| Tabelas base em public | 48 |
| Colunas em public | 576 |
| Constraints em `pg_constraint` (PK + FK + UNIQUE) | 165 |
| Chaves estrangeiras | 112 |
| Constraints CHECK explícitas | 0 |
| Colunas NOT NULL | 200 |
| Colunas com DEFAULT | 211 |
| Colunas identity/generated | 0 |
| Constraints UNIQUE declaradas | 5 |
| Chaves primárias | 48 |
| Índices em public | 83 |
| Índices únicos (incluindo PKs) | 61 |
| Tabela de migrações | `drizzle.__drizzle_migrations` |
| Linhas na tabela de migrações | 39 |

A contagem foi reconciliada diretamente por `pg_constraint.contype`: 48 PK + 112 FK + 5 UNIQUE = 165; não há CHECK constraints explícitas. NOT NULL é metadado de coluna (`attnotnull`), não CHECK. Índices únicos e constraints UNIQUE são mecanismos diferentes e foram contados separadamente.

### 17.2 Divergência entre schema Drizzle e banco instalado

- `src/db/schema.ts` declara 46 tabelas via `pgTable`.
- Banco real tem 48 tabelas em `public`.
- Todas as 46 declarações Drizzle foram encontradas no banco.
- Duas tabelas reais não estão declaradas no schema Drizzle atual: `financial_status_history` e `user_sessions`.
- `user_sessions` é criada em runtime pelo `connect-pg-simple` com `createTableIfMissing: true`; não é entidade de negócio Drizzle.
- `financial_status_history` existe no banco, tem 14 colunas e FK para usuário, OS, lançamento e embarcação, mas não está declarada em `schema.ts`. O uso/trigger que a alimenta deve ser rastreado antes de qualquer migração.
- Nenhuma tabela declarada no schema Drizzle está ausente do banco observado.
- Não foi possível declarar o schema de produção como idêntico ao local: a conexão é ao PostgreSQL local do Compose, não a uma VPS remota confirmada.

### 17.3 Dicionário compacto — todas as tabelas e colunas observadas

Legenda: `!` = NOT NULL; `?` = aceita NULL. Tipo é o tipo real do catálogo PostgreSQL. Os nomes abaixo são os nomes físicos das colunas, não aliases TypeScript.

| Tabela | Colunas e tipos físicos |
|---|---|
| accounts_payable (11) | id uuid!, fornecedor_id uuid?, categoria_id uuid?, embarcacao_id uuid?, descricao text!, valor_original numeric?, vencimento text?, competencia text?, status text!, created_at timestamp?, updated_at timestamp? |
| accounts_receivable (10) | id uuid!, proposta_id uuid!, os_id uuid?, embarcacao_id uuid?, cliente_id uuid?, valor_original numeric?, status text?, created_at timestamp?, updated_at timestamp?, compromisso_id uuid? |
| app_configs (3) | id text!, data jsonb!, updated_at timestamp? |
| approved_document_files (12) | id uuid!, protocolo_id uuid!, resposta_id uuid?, documento_id uuid!, versao_id uuid?, arquivo_url text!, arquivo_nome text!, tipo_mime text?, tamanho integer?, enviado_por_id uuid?, enviado_por_nome text?, created_at timestamp? |
| certifiers (13) | id uuid!, nome text!, codigo_registro text?, telefone_contato text?, email text?, ativo boolean!, created_at timestamp?, updated_at timestamp?, portal_url text?, setor_destinatario text?, endereco text?, canal_preferencial text?, instrucoes_protocolo text? |
| clients (10) | id uuid!, nome text!, email text?, telefone text?, cnpj_cpf text?, endereco text?, created_at timestamp?, updated_at timestamp?, whatsapp text?, responsavel text? |
| commitment_attachments (9) | id uuid!, compromisso_id uuid!, nome_original text!, nome_fisico text!, url text!, tipo_mime text?, tamanho integer?, autor_id uuid?, created_at timestamp? |
| commitments (12) | id uuid!, titulo text!, embarcacao_id uuid!, responsavel_id uuid!, vencimento text!, observacoes text?, prioridade text!, status text!, criado_por_id uuid?, created_at timestamp?, updated_at timestamp?, destinatarios jsonb? |
| critical_pendings (9) | id uuid!, tipo text!, titulo text!, embarcacao_nome text?, detalhe text?, urgencia text?, data text?, created_at timestamp?, updated_at timestamp? |
| deliveries (17) | id uuid!, os_id uuid!, status text!, data_entrega text?, meio_entrega text?, nome_recebedor text?, comprovante_url text?, comprovante_nome text?, entregue_por_id uuid?, created_at timestamp?, updated_at timestamp?, data_impressao text?, impresso_por_id uuid?, responsavel_id uuid?, iniciada_em timestamp?, concluida_em timestamp?, motivo_reabertura text? |
| delivery_dispatch_documents (4) | id uuid!, remessa_entrega_id uuid!, arquivo_aprovado_id uuid!, created_at timestamp? |
| delivery_dispatches (14) | id uuid!, delivery_id uuid!, tipo text!, status text!, data_entrega text!, meio_entrega text!, nome_recebedor text!, destino text!, referencia text?, comprovante_url text!, comprovante_nome text!, entregue_por_id uuid?, entregue_por_nome text?, created_at timestamp? |
| document_library_audit (7) | id uuid!, file_id uuid?, folder_id uuid?, actor_id uuid!, action text!, details jsonb?, created_at timestamp! |
| document_library_files (11) | id uuid!, owner_user_id uuid!, folder_id uuid?, original_name text!, stored_name text!, mime_type text?, size integer!, uploaded_by_id uuid!, uploaded_at timestamp!, trashed_at timestamp?, trashed_by_id uuid? |
| document_library_folders (7) | id uuid!, owner_user_id uuid!, parent_id uuid?, name text!, created_by_id uuid!, created_at timestamp!, updated_at timestamp! |
| document_versions (19) | id uuid!, documento_id uuid!, versao integer!, arquivo_nome_fisico text!, arquivo_nome_original text!, tamanho integer?, tipo_mime text?, autor_id uuid?, autor_nome text?, data text?, comentario text?, origem text!, situacao_revisao text?, situacao_aprovacao text?, aprovado_por_id uuid?, aprovado_em text?, created_at timestamp?, updated_at timestamp?, pdf_url text? |
| documents (9) | id uuid!, os_id uuid!, titulo text!, tipo text!, status text!, versao_atual integer?, created_at timestamp?, updated_at timestamp?, aplicavel_analise_externa boolean! |
| external_responses (10) | id uuid!, submissao_id uuid!, tipo text!, data text?, motivo text?, anexo_url text?, anexo_nome text?, versao_aprovada integer?, created_at timestamp?, updated_at timestamp? |
| external_submissions (11) | id uuid!, os_id uuid!, documento_id uuid?, versao_enviada integer?, orgao_ou_certificadora text!, data_envio text?, protocolo text?, observacao text?, responsavel_envio_id uuid?, created_at timestamp?, updated_at timestamp? |
| financial_attachments (13) | id uuid!, transaction_id uuid!, file_url text!, file_name text!, file_size integer?, mime_type text?, document_type text!, document_number text?, series text?, uploaded_by uuid?, uploaded_by_name text?, created_at timestamp?, updated_at timestamp? |
| financial_categories (6) | id uuid!, nome text!, natureza text!, ativo boolean!, created_at timestamp?, updated_at timestamp? |
| financial_entries (33) | id uuid!, embarcacao_id uuid?, embarcacao_nome text?, cliente_nome text?, data text?, valor numeric?, tipo text!, forma_pagamento text?, observacao text?, lancado_por_nome text?, nota_fiscal_numero text?, nota_fiscal_nome text?, nota_fiscal_url text?, recibo_numero text?, comprovante_despesa_url text?, created_at timestamp?, updated_at timestamp?, proposta_id uuid?, os_id uuid?, conta_receber_id uuid?, issuer_id uuid?, nf_series text?, is_storno boolean?, storno_reason text?, original_payment_id uuid?, notification_sent boolean?, conta_pagar_id uuid?, categoria_id uuid?, fornecedor_id uuid?, natureza text!, competencia text?, vencimento text?, situacao_conciliacao text! |
| financial_status_history (14) | id uuid!, embarcacao_id uuid?, os_id uuid?, previous_status text?, new_status text!, previous_value numeric?, new_value numeric!, total_value numeric?, percentage numeric?, triggered_by uuid?, triggered_by_name text?, entry_id uuid?, observation text?, created_at timestamp? |
| financial_suppliers (9) | id uuid!, nome text!, documento text?, email text?, telefone text?, observacoes text?, ativo boolean!, created_at timestamp?, updated_at timestamp? |
| notifications (10) | id uuid!, usuario_id uuid!, tipo text!, titulo text!, mensagem text?, lida boolean!, os_id uuid?, created_at timestamp?, prioridade text?, compromisso_id uuid? |
| os_events (8) | id uuid!, os_id uuid!, tipo text!, autor_id uuid?, autor_nome text?, descricao text?, dados jsonb?, created_at timestamp? |
| os_finalization_reviews (7) | id uuid!, os_id uuid!, decisao text!, observacao text?, administrador_id uuid?, administrador_nome text?, created_at timestamp? |
| payments (14) | id uuid!, conta_receber_id uuid?, proposta_id uuid?, os_id uuid?, embarcacao_id uuid?, valor numeric?, data text?, forma_pagamento text?, observacao text?, lancado_por_nome text?, created_at timestamp?, updated_at timestamp?, financial_entry_id uuid?, ativo boolean! |
| proposal_acceptances (13) | id uuid!, proposta_id uuid!, meio text!, responsavel_nome text!, data text?, observacao text?, usuario_id uuid?, usuario_nome text?, documento_url text?, documento_nome text?, origem text?, created_at timestamp?, updated_at timestamp? |
| proposal_deliveries (11) | id uuid!, proposta_id uuid!, canal text!, destinatario text?, status text?, erro text?, usuario_id uuid?, usuario_nome text?, data timestamp?, created_at timestamp?, updated_at timestamp? |
| proposals (26) | id uuid!, numero text!, data_emissao text?, validade_dias integer?, embarcacao_id uuid?, embarcacao_nome text?, cliente_nome text?, destinatario text?, assunto text?, prazo_entrega_dias integer?, condicoes_pagamento text?, status text!, itens jsonb?, valor_total numeric?, observacoes text?, created_at timestamp?, updated_at timestamp?, ano integer?, elaborado_por text?, aceite_data text?, aceite_assinatura_nome text?, cliente_id uuid?, os_id uuid?, embarcacoes_ids jsonb?, renovacao_de_id uuid?, valor_desconto numeric? |
| protocol_attachments (11) | id uuid!, protocolo_id uuid!, resposta_id uuid?, tipo text!, arquivo_url text!, arquivo_nome text!, tipo_mime text?, tamanho integer?, enviado_por_id uuid?, enviado_por_nome text?, created_at timestamp? |
| protocol_dispatch_documents (9) | id uuid!, remessa_id uuid!, documento_id uuid!, versao_id uuid!, versao integer!, titulo_documento text!, resultado text!, created_at timestamp?, updated_at timestamp? |
| protocol_dispatches (18) | id uuid!, protocolo_id uuid!, ciclo integer!, tipo text!, data_envio text!, referencia_externa text?, canal text?, destinatario text?, observacao text?, enviado_por_id uuid?, enviado_por_nome text?, created_at timestamp?, situacao text!, comprovante_url text?, comprovante_nome text?, email_destinatario text?, email_message_id text?, enviado_em timestamp? |
| protocol_events (8) | id uuid!, protocolo_id uuid!, tipo text!, descricao text!, dados jsonb?, autor_id uuid?, autor_nome text?, created_at timestamp? |
| protocol_response_documents (6) | id uuid!, resposta_id uuid!, documento_id uuid!, resultado text!, observacao text?, created_at timestamp? |
| protocol_responses (9) | id uuid!, protocolo_id uuid!, remessa_id uuid!, tipo text!, data text!, motivo text?, registrado_por_id uuid?, registrado_por_nome text?, created_at timestamp? |
| protocols (22) | id uuid!, numero_protocolo text!, data_envio text?, embarcacao_id uuid?, embarcacao_nome text?, cliente_nome text?, destinatario text?, orgao_ou_empresa text?, tipo_protocolo text?, responsavel_envio_nome text?, status text!, codigo_rastreio text?, comprovante_url text?, comprovante_nome text?, documentos_incluidos jsonb?, observacoes text?, created_at timestamp?, updated_at timestamp?, os_id uuid?, canal text?, ciclo_atual integer!, requer_conciliacao boolean! |
| receipts (9) | id uuid!, numero text!, data_emissao text?, emissor_nome text?, payment_id uuid?, conta_receber_id uuid?, status text?, created_at timestamp?, updated_at timestamp? |
| schedules (11) | id uuid!, os_id uuid!, status text!, data text?, horario text?, local text?, contato text?, observacoes text?, tecnico_responsavel_id uuid?, created_at timestamp?, updated_at timestamp? |
| service_order_item_comments (7) | id uuid!, item_id uuid!, os_id uuid!, autor_id uuid?, autor_nome text!, texto text!, created_at timestamp? |
| service_order_items (17) | id uuid!, os_id uuid!, descricao text!, quantidade integer?, valor_unitario numeric?, tipo text?, status text!, created_at timestamp?, updated_at timestamp?, tecnico_responsavel_id uuid?, relatorio_url text?, relatorio_nome text?, data_agendada text?, horario_agendado text?, local_agendado text?, contato_agendamento text?, observacoes_agendamento text? |
| service_orders (12) | id uuid!, numero text!, proposta_id uuid?, embarcacao_id uuid?, cliente_id uuid?, status text!, responsavel_tecnico_id uuid?, data_aceite text?, data_conclusao text?, observacoes text?, created_at timestamp?, updated_at timestamp? |
| services (6) | id uuid!, nome text!, valor_padrao numeric!, ativo boolean!, created_at timestamp?, updated_at timestamp? |
| tasks (27) | id uuid!, embarcacao_id uuid?, titulo text!, tipo text!, status text!, responsavel_nome text?, data_criacao text?, prazo_vencimento text?, anexos jsonb?, protocolo_gerado boolean?, data_conclusao text?, arquivos_recebidos jsonb?, historico_notas jsonb?, observacoes text?, created_at timestamp?, updated_at timestamp?, responsavel_id uuid?, responsavel_cargo text?, embarcacao_nome text?, cliente_nome text?, certificadora text?, prazo text?, arquivo_nome text?, arquivo_url text?, atualizado_em text?, os_id uuid?, legacy boolean? |
| user_sessions (3) | sid character varying!, sess json!, expire timestamp! |
| users (14) | id uuid!, nome text!, email text!, role text!, senha text!, avatar_url text?, created_at timestamp?, updated_at timestamp?, cargo text?, ativo boolean!, permissions jsonb?, legacy boolean?, password_reset_expires_at timestamp?, theme_preference text! |
| vessels (25) | id uuid!, nome text!, tipo text!, cliente_id uuid?, cliente_nome text?, telefone_contato text?, email_contato text?, responsavel_tecnico text?, status text!, etapa_atual text?, prazo_renovacao text?, valor_total numeric?, valor_recebido numeric?, arquivos_associados jsonb?, progresso integer?, created_at timestamp?, updated_at timestamp?, registro text?, certificadora_principal text?, valor_sinal numeric?, descricao text?, certificadora_id uuid?, comprimento numeric?, boca numeric?, pontal numeric? |

### 17.4 Relacionamentos físicos (FKs)

O banco possui 112 FKs em 39 tabelas relacionadas. Abaixo estão agrupadas por tabela de origem; `A -> B.campo` significa coluna de origem apontando para a chave indicada.

| Origem | Relacionamentos |
|---|---|
| accounts_payable | fornecedor_id -> financial_suppliers.id; embarcacao_id -> vessels.id; categoria_id -> financial_categories.id |
| accounts_receivable | embarcacao_id -> vessels.id; cliente_id -> clients.id; compromisso_id -> commitments.id; proposta_id -> proposals.id; os_id -> service_orders.id |
| approved_document_files | resposta_id -> protocol_responses.id; enviado_por_id -> users.id; versao_id -> document_versions.id; documento_id -> documents.id; protocolo_id -> protocols.id |
| commitment_attachments | compromisso_id -> commitments.id; autor_id -> users.id |
| commitments | responsavel_id -> users.id; criado_por_id -> users.id; embarcacao_id -> vessels.id |
| deliveries | entregue_por_id -> users.id; os_id -> service_orders.id; impresso_por_id -> users.id; responsavel_id -> users.id |
| delivery_dispatch_documents | remessa_entrega_id -> delivery_dispatches.id; arquivo_aprovado_id -> approved_document_files.id |
| delivery_dispatches | entregue_por_id -> users.id; delivery_id -> deliveries.id |
| document_library_audit | actor_id -> users.id |
| document_library_files | trashed_by_id -> users.id; owner_user_id -> users.id; folder_id -> document_library_folders.id; uploaded_by_id -> users.id |
| document_library_folders | owner_user_id -> users.id; parent_id -> document_library_folders.id; created_by_id -> users.id |
| document_versions | documento_id -> documents.id; autor_id -> users.id; aprovado_por_id -> users.id |
| documents | os_id -> service_orders.id |
| external_responses | submissao_id -> external_submissions.id |
| external_submissions | os_id -> service_orders.id; documento_id -> documents.id; responsavel_envio_id -> users.id |
| financial_attachments | transaction_id -> financial_entries.id; uploaded_by -> users.id |
| financial_entries | conta_pagar_id -> accounts_payable.id; fornecedor_id -> financial_suppliers.id; proposta_id -> proposals.id; os_id -> service_orders.id; conta_receber_id -> accounts_receivable.id; embarcacao_id -> vessels.id; issuer_id -> clients.id; original_payment_id -> financial_entries.id; categoria_id -> financial_categories.id |
| financial_status_history | triggered_by -> users.id; os_id -> service_orders.id; entry_id -> financial_entries.id; embarcacao_id -> vessels.id |
| notifications | usuario_id -> users.id; compromisso_id -> commitments.id; os_id -> service_orders.id |
| os_events | autor_id -> users.id; os_id -> service_orders.id |
| os_finalization_reviews | os_id -> service_orders.id; administrador_id -> users.id |
| payments | conta_receber_id -> accounts_receivable.id; financial_entry_id -> financial_entries.id; embarcacao_id -> vessels.id; os_id -> service_orders.id; proposta_id -> proposals.id |
| proposal_acceptances | proposta_id -> proposals.id; usuario_id -> users.id |
| proposal_deliveries | proposta_id -> proposals.id; usuario_id -> users.id |
| proposals | renovacao_de_id -> proposals.id; embarcacao_id -> vessels.id; cliente_id -> clients.id; os_id -> service_orders.id |
| protocol_attachments | enviado_por_id -> users.id; resposta_id -> protocol_responses.id; protocolo_id -> protocols.id |
| protocol_dispatch_documents | remessa_id -> protocol_dispatches.id; versao_id -> document_versions.id; documento_id -> documents.id |
| protocol_dispatches | protocolo_id -> protocols.id; enviado_por_id -> users.id |
| protocol_events | autor_id -> users.id; protocolo_id -> protocols.id |
| protocol_response_documents | resposta_id -> protocol_responses.id; documento_id -> documents.id |
| protocol_responses | protocolo_id -> protocols.id; remessa_id -> protocol_dispatches.id; registrado_por_id -> users.id |
| protocols | embarcacao_id -> vessels.id; os_id -> service_orders.id |
| receipts | payment_id -> payments.id; conta_receber_id -> accounts_receivable.id |
| schedules | os_id -> service_orders.id; tecnico_responsavel_id -> users.id |
| service_order_item_comments | autor_id -> users.id; item_id -> service_order_items.id; os_id -> service_orders.id |
| service_order_items | os_id -> service_orders.id; tecnico_responsavel_id -> users.id |
| service_orders | cliente_id -> clients.id; embarcacao_id -> vessels.id; responsavel_tecnico_id -> users.id; proposta_id -> proposals.id |
| tasks | responsavel_id -> users.id; embarcacao_id -> vessels.id; os_id -> service_orders.id |
| vessels | certificadora_id -> certifiers.id; cliente_id -> clients.id |

### 17.5 Índices e constraints de negócio observados

Índices físicos relevantes (além de PKs):
- Propostas: `proposals_created_idx`.
- Embarcações: `vessels_created_idx`, `vessels_status_created_idx`.
- Clientes: `clients_name_idx`.
- OS: `service_orders_numero_unique`, `service_orders_status_created_idx`.
- Recebíveis: unicidade por proposta, índice por status/data.
- Financeiro: índices por data, embarcação/data, natureza e unicidade parcial de NF por emissor/número/série.
- Pagamentos: unicidade parcial por financial_entry e índice por conta/ativo/data.
- Documentos: unicidade de documento/versão.
- Protocolos: número único, OS, status/data.
- Entregas: unicidade de vínculo de arquivo aprovado por remessa.
- Biblioteca: índices por proprietário, pasta e data de upload.
- Notificações: índice por usuário, lida e data.
- Contas a pagar: status/vencimento/data.

O catálogo registra 5 constraints UNIQUE: `delivery_dispatch_documents(remessa_entrega_id, arquivo_aprovado_id)`, `financial_categories(nome)`, `service_orders(numero)`, `services(nome)` e `users(email)`. Outros 8 invariantes são unique indexes sem constraint: `accounts_receivable(proposta_id)`, `document_versions(documento_id, versao)`, `financial_entries(issuer_id, nota_fiscal_numero, nf_series)` parcial, `payments(financial_entry_id)` parcial, `proposal_acceptances(proposta_id)`, `protocol_dispatch_documents(remessa_id, documento_id)`, `protocols(numero_protocolo)` e `receipts(numero)`. A contagem de 83 índices inclui PKs e índices não únicos; a nova arquitetura deve criar índices a partir de consultas e planos de execução, não copiar indiscriminadamente.
## 18. Migrações e divergência de histórico

### 18.1 Estado observado
- Arquivos SQL atuais: 38, numerados de `0000` a `0037`.
- Journal Drizzle (`meta/_journal.json`): 32 entradas.
- Tabela real `drizzle.__drizzle_migrations`: 39 linhas.
- Comparação SHA-256 do conteúdo atual dos 38 SQL com os hashes persistidos: 22 arquivos têm hash correspondente; 16 não correspondem ao histórico persistido.
- Os 16 sem correspondência incluem `0005` a `0010` e `0011` a `0020`. O journal também não contém tags `0005` a `0010`.
- Os IDs físicos de migração no banco aparecem em duas faixas (1–17 e 50–71), enquanto o journal atual usa índices 0–31. Portanto, não é correto presumir que os 38 arquivos atuais foram aplicados em sequência ou que a journal atual representa integralmente o histórico real.

### 18.2 Interpretação segura
Este é um **bloqueio crítico de proveniência e migração**. Hash diferente pode significar arquivo alterado depois da aplicação, migração aplicada por outro mecanismo, histórico importado ou estado divergente. Não é evidência suficiente para declarar que as migrações faltantes não foram aplicadas. Não executar `db:migrate` no banco existente até reconciliar hashes, timestamps, DDL real, triggers, views, funções e estado de cada ambiente.

### 18.3 Inventário de arquivos SQL
`0000_grey_nocturne`, `0001_restore_ai_studio_fields`, `0002_os_flow`, `0003_proposal_flow`, `0004_cadastros_base`, `0005_commitments`, `0006_commitment_recipients`, `0007_notification_priority`, `0008_notification_commitment_link`, `0009_accounts_receivable_commitment`, `0010_backfill_commitment_notification_links`, `0011_operational_gaps`, `0012_annual_renewals`, `0013_item_reports`, `0014_restore_commitments_portable`, `0015_services_and_proposal_discount`, `0016_service_order_delivery_fields`, `0017_document_version_pdf_url`, `0018_service_order_commercial_number`, `0019_service_order_item_comments`, `0020_service_item_scheduling`, `0021_financial_refactor`, `0022_financial_operations`, `0023_document_library`, `0024_security_hardening`, `0025_integrated_protocol_workflow`, `0026_backfill_integrated_protocol_history`, `0027_unify_receivable_payments`, `0028_normalize_receivable_payment_links`, `0029_financial_reconciliation_status`, `0030_reconcile_new_unlinked_income`, `0031_protocol_guided_dispatch`, `0032_delivery_final_validation`, `0033_assign_delivery_roles`, `0034_delivery_supplemental_documents`, `0035_user_theme_preference`, `0036_list_query_indexes`, `0037_client_responsavel`.

### 18.4 Requisito para reconstrução
Criar um baseline novo, versionado e determinístico para o sistema refeito. A migração do legado deve partir de snapshot e inventário reais, não da execução cega dos SQL atuais. O novo sistema deve ter:
- migrations imutáveis e sequenciais, com checksum obrigatório;
- tabela de controle de versão alinhada ao repositório;
- validação de pré-condições e pós-condições;
- migração testada em cópia descartável;
- relatório de dados órfãos/duplicados e valores financeiros divergentes;
- backup restaurável antes de qualquer corte;
- rollback/forward-fix documentado por migração.

## 19. Fluxos de ponta a ponta — modelo AS-IS confirmado no código

### 19.1 Fluxo comercial até abertura da OS
1. Cadastrar cliente, embarcação, certificadora e catálogo de serviços.
2. Criar proposta com embarcação(ões), destinatário, escopo, itens, preço, desconto, prazo, condições e validade.
3. Enviar proposta por e-mail ou registrar canal/entrega.
4. Registrar aceite e evidência documental; impedir edição comercial incompatível com proposta já aprovada.
5. Criar/relacionar OS e recebível; preservar vínculo de origem e dados comerciais.
6. A partir daí, acompanhar execução, agenda, documentação, análise externa, entrega e financeiro.
**Lacunas:** política de numeração, aceite remoto/assinatura, alteração pós-aceite, cancelamento e reabertura precisam de contrato formal.

### 19.2 Fluxo de execução técnica
1. OS recebe itens/serviços e responsável técnico.
2. Agenda visita e atribui técnico.
3. Técnico inicia vistoria e conclui itens explicitamente.
4. Ao concluir vistoria, backend valida todos os itens e pode criar documentos técnicos a partir dos itens da OS.
5. Cada documento recebe versão; versão é revisada e aprovada internamente por papéis distintos.
6. Documentos aplicáveis são selecionados para análise externa.
**Lacunas:** regra para OS sem item, retrabalho, troca de técnico, visita cancelada, conflito de agenda, item excluído, documentos dispensados e aprovação excepcional.

### 19.3 Fluxo de análise externa
1. Preparar protocolo e congelar versão de cada documento.
2. Registrar canal, destinatário, referência externa e remessa.
3. Realizar envio no canal externo fora do sistema.
4. Anexar comprovante e confirmar envio.
5. Registrar resposta com comprovante, tipo e documentos afetados.
6. Se houver exigência, abrir ciclo de correção; criar nova versão, revisar, aprovar e reenviar.
7. Se todos os documentos forem aprovados, anexar os arquivos finais aprovados/carimbados.
**Lacunas:** integração automática com portais não comprovada; prazo/SLA e alertas de certificadora não fechados; casos de aprovação parcial e documentos dispensados precisam de regras explícitas.

### 19.4 Fluxo de entrega e encerramento
1. Depois dos arquivos finais, criar/atribuir tarefa de entrega.
2. Entregador inicia entrega e prepara remessa.
3. Registrar cada arquivo, destino, meio, recebedor, data e comprovante.
4. Reconciliar arquivos aprovados versus arquivos efetivamente enviados.
5. Validar que existe remessa final comprovada.
6. Verificar saldo financeiro em aberto.
7. Enviar OS para validação final e registrar decisão administrativa.
8. Concluir OS; embarcação só conclui quando todas as OS estiverem concluídas/canceladas e recebíveis quitados.
9. Se arquivo final suplementar surgir depois, preservar histórico e reabrir entrega.
**Regra de domínio essencial:** não confundir serviço concluído, aprovação externa, arquivo final emitido, entrega comprovada, validação administrativa e quitação financeira. São eventos/condições diferentes.

### 19.5 Fluxo financeiro
1. Proposta aceita origina conta a receber.
2. Baixa parcial/total gera pagamento e lançamento financeiro relacionados na mesma transação.
3. Saldo e status da conta são recalculados a partir de pagamentos ativos.
4. Pagamento gera recibo; recibo pode ser enviado por SMTP.
5. Despesas podem ser lançadas diretamente ou baixadas de conta a pagar.
6. Estorno exige motivo e referência ao pagamento original; conciliação deve ser preservada.
7. Dashboard e encerramento consultam saldos de recebíveis.
**Regra de domínio essencial:** o novo sistema precisa de ledger imutável ou trilha contábil equivalente, idempotência, reconciliação e precisão decimal. Não usar valores de UI como fonte financeira.

## 20. Segurança, integrações, armazenamento e operação

### 20.1 Autorização observada
- Sessão HTTP persistida em PostgreSQL; cookie HTTP-only; Secure configurável; proxy confiável configurável.
- `requireAuth` reconsulta usuário e bloqueia conta inativa.
- `requireRole` aplica papel; `requirePermission` aplica permissões por ação; `requireModuleAccess` e `requireAnyModuleAccess` controlam módulos.
- Módulos: embarcações, cadastros, compromissos, tarefas, propostas, renovações, OS, financeiro, protocolos, documentos e configurações.
- Papéis padrão: admin, financeiro e técnico. Administração sempre recebe acesso amplo; configuração modular é armazenada no array JSON `users.permissions`.
- Há rotas com acesso mais amplo por módulo e rotas com permissão específica. É obrigatório construir uma matriz endpoint × ação × papel × recurso × propriedade antes do novo sistema.
- O módulo de biblioteca verifica acesso modular, proprietário de pasta e permissões de upload/exclusão. Rotas de lixeira e exclusão definitiva são administrativas.

### 20.2 Integrações externas
- SMTP via Nodemailer; envio de propostas, recibos, teste de configuração e protocolo por e-mail.
- Certificadoras e órgãos são tratados com cadastro de canal, destinatário, referência, remessas, anexos e respostas; não foi comprovada integração API com portal externo.
- Google GenAI é dependência declarada, mas uso real/impacto não foi rastreado por completo; manter como pendência de proveniência.
- PDF é gerado no cliente e/ou servidor por bibliotecas declaradas; não foi validada equivalência de conteúdo em runtime.
- Não foi identificado provedor de pagamentos, assinatura eletrônica, ERP fiscal ou integração bancária automática.

### 20.3 Arquivos
- Upload legado usa Multer e diretório `uploads`, limite 25 MB e filtro por extensão; download exige autenticação.
- Biblioteca geral usa `uploads/document-library`, limite 25 MB, proprietário, lixeira e auditoria.
- Upload de compromisso aceita PDF; upload de aceite tem outro filtro.
- Extensão/MIME não equivalem a inspeção real do conteúdo; reconstrução deve validar magic bytes, antivírus/quarentena, limites por categoria, hash, armazenamento privado, ACL, retenção e URLs assinadas.
- Os arquivos físicos de `uploads` não foram inventariados nem abertos nesta etapa. Não afirmar que todos os anexos do banco existem no disco.

### 20.4 Deploy e disponibilidade
- Compose define PostgreSQL 16 e app Express; volume persistente para banco; uploads montados no app; health checks.
- Container observado: `osvaldo-naval-app-1` saudável, porta host 3002 para 3000; `osvaldo-naval-postgres-1` saudável, porta local 5432.
- A observação de containers não confirma disponibilidade pública, domínio, TLS, VPS, backup externo, restore recente, monitoramento, RPO/RTO ou escalabilidade.
- Não reiniciar serviços nem alterar deploy durante a auditoria.

## 21. Achados críticos e decisões para o sistema novo

| ID | Achado observado | Risco | Decisão de reconstrução |
|---|---|---|---|
| ACH-001 | 46 tabelas Drizzle versus 48 tabelas public reais | Perda de histórico ou objeto oculto | Investigar `financial_status_history`; documentar `user_sessions` como infraestrutura |
| ACH-002 | 38 SQL, 32 journal entries, 39 registros de migração e 16 hashes SQL sem correspondência | Migração pode duplicar/apagar/omitir estrutura | Baseline novo e reconciliação forense antes de migrar |
| ACH-003 | `initialData.ts` contém massa fixa demonstrativa | Falsa percepção de registros reais | Não importar/seedar massa de demonstração |
| ACH-004 | Fluxos legados e integrados coexistem para documentos/protocolos | Estado divergente e duplicidade | Um único agregado de protocolo/remessa/resposta |
| ACH-005 | Números de proposta/recibo calculados por contagem | Colisão concorrente | Sequência/allocator transacional e idempotency key |
| ACH-006 | Proposta calcula dinheiro com Number | Erro de arredondamento | Decimal no domínio e banco; cálculos determinísticos |
| ACH-007 | Contas a pagar sem lock equivalente ao recebível | Baixas concorrentes podem exceder saldo | Lock otimista/pessimista e transação idempotente |
| ACH-008 | Estados guardados como texto livre em várias tabelas | Estados inválidos e transições impossíveis | Enums/tabelas de domínio + máquina de estados |
| ACH-009 | Dados duplicados nome/ID e arrays JSON de itens | Denormalização e inconsistência | Entidades normalizadas e snapshots comerciais versionados |
| ACH-010 | Múltiplas tabelas guardam arquivos/URLs | Arquivo órfão ou sem ACL | Serviço único de storage com metadados e integridade |
| ACH-011 | Rate limit de login em memória | Bypass em múltiplas instâncias/restarts | Rate limit compartilhado e proteção adaptativa |
| ACH-012 | Senha temporária retornada no JSON do reset | Exposição acidental | Entrega controlada de segredo temporário, troca obrigatória e auditoria |
| ACH-013 | Backup/restore/wipe fazem operações destrutivas | Perda de dados | Fluxo com dupla confirmação, staging, backup verificado, trilha e autorização |
| ACH-014 | `financial_status_history` ausente do schema e do backup table list | Histórico pode não ser preservado no backup | Incluir e validar explicitamente na arquitetura nova |
| ACH-015 | UI usa fallback textual para campos ausentes | Oculta lacunas e pode mascarar erro | Contratos tipados e estado explícito de dado ausente |
| ACH-016 | Vários componentes/abas sem prova ponta a ponta | Interface pode sugerir capacidade não operacional | Teste por jornada e matriz UI→API→persistência |
| ACH-017 | Não há prova de integração automática com certificadoras | Usuário pode esperar sincronização inexistente | Registrar ações humanas e comprovantes; integrar só com contrato real |
| ACH-018 | Tabelas de tarefas e OS coexistem | Duplicidade de fonte operacional | Definir se tarefas legadas serão migradas, derivadas ou encerradas |

### 21.1 Módulos a preservar como capacidade de negócio

- Identidade, sessão, usuários, papéis, permissões e perfil.
- Clientes, embarcações, certificadoras e catálogo de serviços.
- Propostas, itens, desconto, aceite, envio, renovação e vínculo com OS.
- OS, serviços, técnicos, agenda, comentários, documentos e versões.
- Revisão/aprovação interna, protocolo externo, remessas, respostas, exigências e ciclos de correção.
- Arquivos finais, entrega, comprovantes, reabertura suplementar e validação final.
- Recebíveis, pagamentos, recibos, lançamentos, despesas, contas a pagar, fornecedores, categorias, conciliação e estornos.
- Compromissos, notificações, busca, dashboard e biblioteca documental.
- Configuração institucional, SMTP, relatórios, backup, restauração e auditoria.

### 21.2 Elementos que não devem ser copiados como implementação
- Massa fixa de `initialData.ts`.
- Componentes que não são montados no fluxo principal sem comprovação de uso.
- Links placeholder `#`, exemplos de PDF e dados fictícios de mockup.
- Caminhos antigos de protocolo/documento que duplicam o fluxo integrado.
- Fallbacks de UI que inventam nomes/status/valores para preencher dados ausentes.
- Regras de negócio inferidas apenas pelo rótulo de botão, texto de protótipo ou apresentação comercial.

## 22. Arquitetura recomendada para reconstrução real

### 22.1 Princípios obrigatórios
1. **Domínio primeiro:** modelar entidades, invariantes, estados, permissões e transações antes de construir telas.
2. **Fonte única da verdade:** nenhum valor financeiro, status de OS, aceite ou entrega pode ser controlado apenas por estado local do React.
3. **Contratos tipados:** DTOs versionados, validação de entrada e saída, erros estruturados, paginação consistente.
4. **Transação de negócio:** comandos que mudam múltiplas entidades devem ser atômicos e idempotentes.
5. **Histórico imutável:** aceite, versão documental, remessa, resposta externa, pagamento, estorno e entrega devem preservar autoria, timestamp, correlação e evidência.
6. **Segurança server-side:** a UI pode ocultar ações, mas a API sempre valida papel, permissão, escopo e propriedade.
7. **Dados reais somente:** ambiente demo isolado, com marca d'água e dataset sintético claramente separado; produção sem registros fictícios.
8. **Observabilidade:** logs estruturados sem segredos, correlation ID, auditoria de eventos, métricas e alertas.
9. **Recuperação comprovada:** backup com versão, checksum, teste de restore e plano de rollback.
10. **UX responsiva e acessível:** estados de carregamento/vazio/erro/sem permissão, navegação por teclado, contraste e formulários com validação server-side.

### 22.2 Domínios e limites recomendados
- Identity & Access: usuários, sessão, papéis, permissões e auditoria de segurança.
- CRM: clientes, contatos, embarcações, certificadoras e catálogo.
- Commercial: propostas, itens, preços, validade, aceite, entrega comercial e renovação.
- Operations: OS, itens de serviço, agenda, atribuições e eventos.
- Technical Documents: documentos, versões, revisões, aprovações e arquivos.
- External Compliance: protocolos, ciclos, remessas, documentos congelados, respostas e exigências.
- Delivery: arquivos finais, remessas ao cliente, comprovantes, atribuições e reabertura.
- Finance: contas a receber/pagar, pagamentos, lançamentos, recibos, conciliação e estornos.
- Work Management: tarefas, compromissos e notificações.
- Document Management: pastas, arquivos, ACL, lixeira e auditoria.
- Reporting & Administration: dashboards, relatórios, configurações, backup e restore.

### 22.3 Modelo de dados novo — entidades a especificar
Manter as entidades conceituais distintas, mesmo que o esquema físico final seja reorganizado: User, Role, Permission, Client, Contact, Vessel, Certifier, ServiceCatalogItem, Proposal, ProposalItem, ProposalRevision, ProposalAcceptance, ProposalDispatch, ServiceOrder, ServiceOrderItem, Assignment, Schedule, WorkEvent, TechnicalDocument, DocumentVersion, DocumentReview, DocumentApproval, ExternalProtocol, ProtocolCycle, ProtocolDispatch, ProtocolDispatchItem, ExternalResponse, ExternalResponseItem, ApprovedFinalFile, Delivery, DeliveryDispatch, DeliveryDispatchItem, Receivable, Payment, Receipt, Payable, Expense, Supplier, FinancialCategory, LedgerEntry, Reconciliation, Reversal, Commitment, Notification, StoredFile, Folder, AuditEvent e SystemSetting.
- Relacionamentos obrigatórios devem usar FKs reais; evitar snapshots duplicados salvo quando forem necessários para preservar documento comercial/histórico.
- Valores monetários devem usar decimal exato e unidade/currency explícita.
- Datas operacionais devem ter tipo temporal coerente e timezone definido; evitar data/hora como texto livre.
- Status devem ser enums/tabelas de domínio com transições validadas em serviço de domínio.
- Arrays JSON não devem substituir entidades relacionais quando houver identidade, histórico, consulta, permissão ou ciclo de vida independente.

### 22.4 Máquinas de estado mínimas a especificar
- Proposta: rascunho → revisão comercial → pronta para envio → enviada → aceita/recusada/expirada/cancelada; proposta aceita gera snapshot e não pode ser editada sem revisão/aditivo formal.
- OS: aguardando agendamento → visita agendada → vistoria em execução → documentação em elaboração → revisão interna → aguardando envio externo → em análise externa ↔ exigência/correção → aprovado externamente → arquivos finais → entrega → validação final → concluída; cancelamento/reabertura somente por comando autorizado com motivo.
- Documento: elaboração → revisão solicitada → revisado → aprovado tecnicamente → submetido externamente → exigência/aprovado; cada versão é imutável.
- Protocolo: preparado → enviado com evidência → aguardando análise → exigência ou aprovado; correção incrementa ciclo e não sobrescreve remessa anterior.
- Entrega: pendente → em execução → parcialmente entregue → entrega final comprovada → concluída; documento suplementar reabre uma nova tarefa sem apagar a anterior.
- Recebível: pendente → parcial → pago/cancelado; pagamentos são eventos imutáveis e estorno cria evento inverso vinculado.
- Pagável: pendente → parcial → pago/cancelado; baixas protegidas contra concorrência e valor superior ao saldo.

### 22.5 Camadas técnicas sugeridas
- Front-end React/TypeScript com módulos por domínio, roteamento, design system e cache de servidor.
- API HTTP versionada com autenticação e autorização centralizadas.
- Camada de aplicação com commands/queries e validação de casos de uso.
- Domínio puro com invariantes e máquinas de estado.
- Persistência PostgreSQL com migrações imutáveis e repositórios.
- Storage privado com metadados, hash, varredura e URLs temporárias.
- Outbox transacional para e-mail/notificações e tarefas assíncronas.
- Auditoria append-only para eventos de negócio e administrativos.
- Testes unitários, integração com banco descartável, contrato de API, E2E por jornada e smoke tests.

### 22.6 Estratégia de dados e ambientes
- Dev: banco descartável e massa sintética marcada como DEMO.
- Teste: dados sintéticos reproduzíveis; nunca copiar PII de produção.
- Staging: snapshot sanitizado e anonimizado, com validação de migração.
- Produção: somente registros reais; nenhuma seed de exemplo.
- Migração: origem read-only, mapeamento campo a campo, dry-run, relatório de órfãos/duplicatas, conciliação financeira e hash de arquivos.
- Corte: janela aprovada, delta final, validação de contagens e totais, plano de retorno; não eliminar o legado antes do aceite.

## 23. Plano de verificação funcional e técnico da reconstrução

| Gate | Evidência obrigatória | Não liberar se |
|---|---|---|
| G-01 Domínio | Invariantes e estados aprovados | Status ou regra comercial ambígua |
| G-02 Banco | Migrações limpas, FKs, constraints, índices e restore | Drift ou órfãos não explicados |
| G-03 API | Contratos, autorização e validação por endpoint | Endpoint sem teste ou acesso indevido |
| G-04 UI | Cada ação ligada a API real; vazio/erro/sucesso testados | Ação apenas visual ou mock em produção |
| G-05 Comercial | Proposta, aceite, número e snapshot | Duplicidade/concorrência ou valor divergente |
| G-06 OS | Fluxo técnico e transições completas | Avanço sem pré-condições |
| G-07 Documentos | Versões imutáveis e trilha de aprovação | Arquivo sobrescrito ou autoria ausente |
| G-08 Externo | Ciclos, remessas, respostas e exigências | Histórico sobrescrito ou comprovante ausente |
| G-09 Entrega | Lista de arquivos e prova de recebimento | Remessa incompleta |
| G-10 Financeiro | Saldos, pagamentos, estornos e conciliação | Diferença de centavos ou duplicidade |
| G-11 Segurança | Matriz RBAC e testes negativos | Acesso cruzado por URL/API |
| G-12 Operação | Backup, restore, monitoramento e runbook | Restore não demonstrado |
| G-13 Aceite | E2E de jornada e aceite de usuário | Alguma jornada crítica sem evidência |

### 23.1 Casos mínimos derivados dos achados
- Duas propostas simultâneas não podem receber o mesmo número.
- Dois pagamentos simultâneos não podem ultrapassar o saldo.
- Dois usuários não podem aprovar a mesma versão em estados conflitantes.
- Uma resposta externa não pode afetar documento fora da remessa.
- Uma correção deve criar nova versão/ciclo sem alterar a anterior.
- Um arquivo final não pode ser substituído silenciosamente.
- Uma entrega parcial não pode marcar OS como concluída.
- Uma OS não pode ser concluída com serviços, documentos, protocolos, arquivos, entrega ou saldo pendentes.
- Uma embarcação não pode ser encerrada com OS ativa ou saldo em aberto.
- Um usuário sem permissão não pode executar ação por chamada direta.
- Arquivo não autorizado não pode ser baixado apenas por conhecer URL/ID.
- Backup deve conter todas as tabelas de negócio e ser restaurável em ambiente limpo.
- Dados sintéticos não podem ser misturados aos dados reais.

## 24. Pendências atualizadas após a auditoria profunda

| ID | Pendência | Prioridade | Bloqueia |
|---|---|---|---|
| PEND-001 | Reconstruir proveniência do schema de produção e migrações; esclarecer 16 hashes sem correspondência e 7 linhas extras versus journal | P0 | Migração/corte |
| PEND-002 | Validar regras comerciais: numeração, desconto, validade, renovação, aceite, aditivo e cancelamento | P0 | Comercial |
| PEND-003 | Fechar máquina de estados da OS, atribuições, exceções e reabertura | P0 | Operações |
| PEND-004 | Formalizar processo de cada certificadora/órgão, canais, evidências, prazos e integração real | P0 | Protocolos |
| PEND-005 | Formalizar prontidão, entrega parcial/final/suplementar, validação e encerramento | P0 | Conclusão |
| PEND-006 | Aprovar regras financeiras/contábeis, competência, estorno, recibo, conciliação e ledger | P0 | Financeiro |
| PEND-007 | Aprovar matriz de papéis, cargos, segregação de funções e acesso por recurso; endurecer sessão (regenerate/CSRF/SameSite), rate limit distribuído, política de senha e bootstrap sem credencial padrão | P0 | Rate limit local; login sem regenerar sessão; SameSite/CSRF não explícitos; seed cria contas com senha inicial hardcoded |
| PEND-008 | Confirmar ambiente de produção, domínio, proxy/TLS, SMTP, storage, bind de porta, COOKIE_SECURE/TRUST_PROXY, backup, build context e RPO/RTO | P1 | Compose publica porta app sem bind local e defaults de cookie/proxy são false; produção precisa de gate de configuração |
| PEND-009 | Política de privacidade, retenção, anonimização e exclusão | P1 | Produção |
| PEND-010 | Validar frequência real e prioridades das jornadas com usuários | P1 | UX |
| PEND-011 | Rastrear uso efetivo da dependência Google GenAI e decidir manter/remover | P2 | IA opcional |
| PEND-012 | Auditar estado Git e commits locais sem alterar a árvore | P1 | Proveniência |
| PEND-013 | Explicar tabela `financial_status_history`, gatilhos, origem e cobertura do backup | P0 | Financeiro/auditoria |
| PEND-014 | Inventariar bytes reais de uploads, arquivos órfãos, hashes e vínculos sem abrir conteúdo sensível | P1 | Migração de arquivos |
| PEND-015 | Testar ponta a ponta as 127 rotas e mapear UI→API→persistência em ambiente seguro | P0 | Aceite funcional |
| PEND-016 | Definir destino de tarefas legadas e protocolo externo legado | P0 | Modelo operacional |
| PEND-017 | Resolver numeração concorrente de propostas e recibos e pagamentos concorrentes de contas a pagar | P0 | Integridade |
| PEND-018 | Validar backup/restore e cobertura da tabela financeira não declarada no schema | P0 | Recuperação |

## 25. Registro de execução — segunda auditoria

| Etapa | Método | Resultado |
|---|---|---|
| Árvore de código | Listagem da raiz e `src`, excluindo leitura de dependências/build | Estrutura e arquivos-fonte identificados |
| Backend | Leitura dos 21 módulos de rotas e extração de declarações HTTP | 21 módulos, 127 rotas |
| Frontend | Leitura do App, referências de API e componentes centrais | 13 áreas principais; APIs e telas protótipo separadas |
| Dados demonstrativos | Busca de referências a `initialData` e arrays fixos | Dados estáticos não são fonte operacional do App |
| Domínio | Leitura de autenticação, permissões, workflow financeiro, protocolo e entrega | Regras e exceções registradas |
| Schema | Inventário de `schema.ts` e catálogo físico | 46 declarações Drizzle; 48 tabelas instaladas |
| Migrações | Inventário de SQL/journal e SHA-256 dos arquivos | 38 SQL, 32 journal, 22 hashes coincidentes |
| Banco real | Catálogo PostgreSQL em transação READ ONLY | 48 tabelas, 576 colunas, 112 FKs, 83 índices |
| Ambiente | Leitura do estado Docker | App e PostgreSQL saudáveis no instante observado |
| Testes | Não executados | Nenhuma aprovação de teste alegada |
| Escrita de dados | Não executada | Banco permaneceu somente leitura |
| Migração/restore/wipe | Não executados | Nenhuma operação destrutiva |

### 25.1 Limites explícitos desta auditoria
- Não foram executados testes unitários, integração, E2E, build, lint ou carga.
- Não foi feita simulação de ações no navegador nem teste com usuário real.
- Não foi aberta a configuração `.env`, nem copiada qualquer credencial.
- Não foram lidos registros individuais com dados pessoais/financeiros.
- Não foi feita contagem exata de linhas por tabela; estatísticas aproximadas do PostgreSQL foram consultadas apenas como contexto e não são usadas como prova de quantidade real.
- Não foi inspecionado conteúdo de uploads, backups, dumps ou banco remoto.
- Não foi confirmado se o banco local corresponde à produção.
- A extração das rotas e a leitura dos arquivos comprovam implementação no código, não sucesso operacional de cada endpoint.
- As 48 tabelas e 576 colunas descrevem o catálogo local consultado no momento; alterações futuras exigem nova captura.

## 26. Conclusão revisada e critério de prontidão

**Classificação final desta auditoria: PARCIAL — ESPECIFICAÇÃO DE RECONSTRUÇÃO AVANÇADA, COM BLOQUEIOS DE PROVENIÊNCIA E VALIDAÇÃO FUNCIONAL.**

O documento agora distingue a intenção visual do comportamento implementado, incorpora o catálogo real do PostgreSQL local, registra os relacionamentos físicos, lista os contratos HTTP e explicita as divergências de migração e schema. A massa estática de demonstração não será tratada como dado real. A interface que não possui operação de backend não será promovida a capacidade atual.

**Pronto para iniciar a reconstrução do zero quando:**
1. O dono validar os fluxos comerciais, técnicos, externos, financeiros e de entrega que dependem de decisão de negócio.
2. A proveniência da base e das migrações for resolvida para qualquer migração de dados.
3. A tabela `financial_status_history` e o histórico financeiro forem compreendidos.
4. A matriz de autorização e segregação de funções estiver aprovada.
5. O mapa UI→API→persistência estiver fechado em ambiente de teste, distinguindo código existente de operação realmente validada.
6. O novo modelo de domínio e as máquinas de estado estiverem aprovados antes da construção das telas.
7. A reconstrução tiver gates de testes e recuperação definidos.

A implementação nova pode começar em módulos independentes e sem depender da migração do legado, desde que o ambiente seja novo e isolado. Comercial, OS, protocolos, financeiro e corte de dados devem respeitar os bloqueios PEND-001 a PEND-007 e PEND-013 a PEND-018. O sistema novo não deve importar a massa demonstrativa, os fallbacks fictícios ou os caminhos legados sem decisão explícita.


## 27. Auditoria aprofundada de interface, ações e integração com backend

### 27.1 Inventário de execução da interface

A leitura integral de src/App.tsx confirmou que a aplicação principal monta 13 áreas navegáveis: dashboard, embarcações, tarefas/agenda, propostas, ordens de serviço, financeiro, protocolos, equipe, documentos, configurações, compromissos, cadastros e renovações. As views são carregadas por lazy import. Os modais transversais incluem detalhe de OS, detalhe de embarcação, perfil e notificações.

Foram inventariados 32 arquivos TSX em src/components. A busca estática encontrou 72 referências a fetch/API distribuídas em 15 componentes. Referências não equivalem a 72 endpoints distintos: são chamadas, rotas parametrizadas e repetições. A implementação tem 127 declarações HTTP de handler nos 21 módulos de rotas.

| Componente / área | Backend relacionado | O que a leitura comprova | Classificação para reconstrução |
|---|---|---|---|
| LoginView | /api/auth/login | Envia credenciais e depende da sessão criada no servidor | Funcionalidade real; redesenhar com controles de segurança |
| App.tsx / bootstrap | /api/auth/me, /api/* de carga inicial | Carrega sessão, dados por módulo, resumo e configurações; normaliza valores ausentes | Funcionalidade real; remover fallback que inventa dados |
| Dashboard | /api/dashboard/summary e dados de domínio | Apresenta indicadores, pipeline, prazos, carga de equipe e navegação contextual | Backend real; confirmar cada indicador com regra aprovada |
| VesselsList / VesselDetailModal | /api/vessels, /api/clients, /api/upload | Consulta e atualiza embarcação, anexos e vínculos; ações são parcialmente orquestradas pelo App | Funcionalidade real; detalhar contrato e permissões |
| RegistrationsView | /api/clients, /api/certifiers, /api/services, /api/vessels | CRUD de cliente/certificadora/serviço e cadastro relacionado | Funcionalidade real; validar exclusão, duplicidade e integridade |
| ProposalsList | /api/proposals, /api/services, /api/clients | Lista, cria/edita, envia e registra entrega/aceite; aceite é encaminhado ao handler dedicado | Funcionalidade real; preservar snapshot e idempotência |
| RenewalsView | /api/proposals/renewals/due, /:id/renewal, /renewals/:id/base-date | Consulta vencimentos, gera renovação e altera data-base | Funcionalidade real; regra anual precisa de aprovação |
| ServiceOrdersView | /api/service-orders, /list, /pending-actions | Lista OS e apresenta filtros/status; abertura do detalhe é controlada pelo App | Funcionalidade real; contrato de consulta e escopo por técnico |
| ServiceOrderDetailView | /api/service-orders/*, /api/upload | Orquestra agenda, vistoria, comentários, versões, revisão, aprovação, envio externo, resposta, impressão, entrega e conclusão | Núcleo funcional; validar cada transição e pré-condição |
| MyTasks | /api/tasks/agenda | Consulta agenda paginada e contadores por período | Funcionalidade real; reconciliar com itens e agendas de OS |
| FinancialView | /api/finance, /api/receivables, /api/payables, /api/upload | Mostra lançamentos, recebíveis e pagáveis; registra pagamentos e anexos | Funcionalidade real; não aceitar saldo calculado só no cliente |
| PaymentReceiptModal | /api/finance/:id/send-receipt-email | Solicita envio de recibo por e-mail | Funcionalidade real; auditar destinatário e idempotência |
| ProtocolsView / ProtocolSlipModal | /api/protocols/*, /api/service-orders/:id, /api/upload | Registra protocolos, remessas, resposta externa, documentos finais e envio por e-mail | Funcionalidade real; fluxo integrado é referência; preservar ciclos |
| CommitmentsView | /api/commitments | Lista, cria, altera status e anexa arquivos | Funcionalidade real; exclusão e permissões exigem regra |
| GlobalDocumentSearch | /api/document-library/* | Biblioteca com pastas, upload, conteúdo, lixeira, restauração e exclusão permanente | Funcionalidade real; ACL/retention e storage precisam ser fechados |
| NotificationsModal | /api/service-orders/notifications/* | Lista alertas, marca como lidos e navega para OS/compromisso | Funcionalidade real com lacunas de navegação e leitura |
| SettingsView | /api/settings/*, /api/users/* | Configura e-mail, assinatura, marca, usuários, backup/restore/wipe | Funcionalidade administrativa real; ações críticas isoladas |
| TeamView | callbacks do App.tsx | O reset de senha usa callback; atualização de papel altera somente estado React local no callback atual | Não tratar como edição persistida de papel; reconstruir com API e auditoria |
| UserProfileModal | callback do App para /api/auth/me | Edição do perfil e preferência de tema são mediadas pelo App | Funcionalidade real; separar perfil próprio de administração |
| MobileExecutiveDashboard | /api/service-orders/:id/relatorio | Abre relatório de OS no navegador externo | Visualização/atalho real; conferir experiência mobile e autorização |
| DeployConfigView | Nenhum endpoint | Componente contém exemplos estáticos de Compose/cron e instruções de VPS; não é uma tela de configuração operacional ligada ao backend | Protótipo/documentação embutida; excluir como módulo funcional |
| initialData.ts | Nenhum vínculo encontrado no fluxo principal | Massa estática legada não é carregada por App.tsx | Fixture/demonstração; não migrar nem usar como dado operacional |

### 27.2 Funcionalidades que parecem reais, mas não devem ser superestimadas

1. **Atualização de papel em TeamView:** o callback recebido em App.tsx executa setUsers(...) localmente. Não chama PUT /api/users/:id. A tela não comprova persistência da alteração. Na reconstrução, papel/permissões só podem mudar por comando administrativo server-side com trilha de auditoria.
2. **Equipe e número de membros:** TeamView exibe texto fixo sobre “7 membros”. Não é uma contagem dinâmica nem regra de negócio.
3. **DeployConfigView:** contém configuração de exemplo estática, inclusive valores de credenciais de demonstração embutidos no código. Não reutilizar, não exibir e não tratar como segredo válido; substituir por documentação segura e configuração por ambiente. O arquivo não está entre as views montadas pelo roteamento principal de App.tsx.
4. **Notificações push:** o App solicita permissão do navegador e existe service worker, mas a leitura encontrada não demonstra infraestrutura de push server-side, assinatura de dispositivo, fila, provedor ou entrega garantida. Não prometer push real até existir contrato e teste.
5. **Dashboard:** o endpoint agrega dados de várias tabelas e filtra algumas coleções por papel/módulo, mas a regra de visibilidade precisa ser formalizada; o endpoint está montado sem middleware de módulo na raiz /api/dashboard, dependendo de requireAuth interno e filtros próprios.
6. **Biblioteca documental:** o router aplica router.use(requireAuth) globalmente e os handlers verificam acesso ao módulo documents. Não é endpoint anônimo. Porém, overview retorna pastas e arquivos de todos os proprietários; folders/:id e files/:id/content não validam ACL de leitura por proprietário/pasta. A regra de proprietário aparece principalmente nas operações de escrita. Se as pastas forem espaços privados, há exposição entre usuários autenticados com acesso ao módulo. Definir biblioteca compartilhada versus privada e implementar ACL coerente.
7. **Upload geral:** /api/upload exige sessão, mas o acesso ao arquivo é resolvido por nome físico em rota autenticada. A reconstrução deve usar IDs opacos, autorização sobre o recurso pai, validação de MIME/conteúdo, limite de tamanho, hash e storage privado.
8. **Normalizadores do App:** substituem ausência de campos por strings como “Não informado”, “A definir”, “Sistema” e datas atuais. Isso evita quebra visual, mas pode mascarar dados incompletos e criar uma aparência de dado válido. Na nova aplicação, estado ausente deve ser representado como null/estado explícito e nunca convertido em fato.
9. **Modal de notificações:** compromissos são navegados sem encaminhar o ID recebido no callback atual do App. O deep link precisa carregar o compromisso correto.
10. **Navegação mobile:** MobileBottomNav recebe setActiveTab diretamente, enquanto navegação desktop passa por navigateTab com verificação de módulo. Confirmar filtro visual e bloquear no servidor; padronizar uma única função de navegação autorizada.
11. **Fallback de erro global:** o handler genérico registra detalhes no console e devolve erro genérico. A reconstrução deve incluir correlation ID, logs estruturados sem dados sensíveis e erros tipados por caso de uso.
12. **Sessão:** cookie tem httpOnly, mas secure depende de COOKIE_SECURE; sameSite não foi explicitado na configuração lida. Definir sameSite, expiração/renovação, invalidação, CSRF e política de proxy no novo desenho.

### 27.3 Fluxo principal comprovado por código — não por execução E2E

A cadeia de domínio que aparece implementada no código é:

Cliente/certificadora/serviço → embarcação → proposta → envio/entrega comercial → aceite formal → OS e recebível → atribuição/agendamento → vistoria → documentos/versões → revisão/aprovação técnica → remessa externa → resposta/exigência/correção → documentos finais → impressão/entrega → revisão final/conclusão.

Ramos associados:
- Financeiro: pagamentos, lançamentos, recibos, contas a pagar, fornecedores, categorias, conciliação e cancelamentos.
- Operação: tarefas/agenda, comentários por item, notificações, compromissos e pendências críticas.
- Documentos: biblioteca, pastas, lixeira, restauração e exclusão permanente.
- Administração: usuários, permissões, SMTP, identidade visual, backup, restauração e wipe.

Essa cadeia é um mapa de implementação observada; não prova que cada transição funciona em runtime nem que a ordem comercial/técnica está aprovada pelo negócio. A reconstrução deve transformar cada seta em comando explícito com pré-condições, transação, evento, permissão, evidência e teste.

## 28. Inventário completo dos contratos HTTP declarados no código

Prefixos são montados em server.ts. Os métodos e caminhos abaixo foram extraídos diretamente dos 21 módulos de rotas; parâmetros :id, :itemId, :filename e :file são variáveis.

| Prefixo | Handlers | Contratos declarados |
|---|---:|---|
| /api/auth | 4 | POST /login; POST /logout; GET /me; PUT /me |
| /api/branding | 1 | GET /logo |
| /api/certifiers | 4 | GET /; POST /; PUT /:id; DELETE /:id |
| /api/clients | 4 | GET /; GET /list; POST /; PUT /:id |
| /api/commitments | 6 | GET /; POST /; PUT /:id; POST /:id/anexos; DELETE /:id/anexos/:attachmentId; DELETE /:id |
| /api/critical-pendings | 1 | GET / |
| /api/dashboard | 1 | GET /summary |
| /api/document-library | 9 | GET /overview; GET /folders/:id; POST /folders; POST /upload; GET /files/:id/content; POST /files/:id/trash; GET /trash; POST /files/:id/restore; DELETE /files/:id |
| /api/finance | 8 | GET /summary; GET /; POST /:id/send-receipt-email; GET /export/csv; POST /; PUT /:id; DELETE /:id; GET /status/:id |
| /api/payables | 8 | GET /categories; GET /suppliers; POST /suppliers; GET /; GET /list; POST /; POST /:id/payments; POST /:id/cancel |
| /api/proposals | 13 | GET /list; GET /; POST /; POST /:id/renewal; PUT /renewals/:id/base-date; PUT /:id; GET /:id/acceptance; POST /:id/send-email; POST /:id/deliveries; GET /:id/deliveries; POST /:id/accept; GET /:id/acceptance-document/:file; GET /renewals/due |
| /api/protocols | 12 | GET /list; GET /; GET /:id/email-recipient; GET /:id; POST /:id/send-email; POST /; POST /:id/confirm-dispatch; POST /:id/responses; POST /:id/final-documents; POST /:id/final-documents/supplemental; POST /:id/resend; PUT /:id |
| /api/receivables | 5 | GET /; GET /list; GET /:id; POST /:id/payments; POST /payments/:id/receipt |
| /api/search | 1 | GET / |
| /api/service-orders | 26 | GET /; GET /pending-actions; GET /notifications; GET /list; POST /notifications/read-all; POST /notifications/:id/read; PUT /items/:itemId; POST /items/:itemId/schedule; POST /items/:itemId/comments; GET /:id; GET /:id/relatorio; POST /:id/schedule; POST /:id/vistoria; POST /documents/:id/versions; POST /documents/:id/review; POST /documents/:id/approve; POST /:id/submit-external; POST /:id/external-response; POST /:id/print-confirm; GET /deliveries/mine; POST /:id/delivery/start; POST /:id/delivery/dispatches; POST /:id/final-review; POST /:id/deliver; POST /:id/complete; POST /:id/cancel |
| /api/services | 4 | GET /; POST /; PUT /:id; DELETE /:id |
| /api/settings | 6 | GET /:type; PUT /:type; POST /email/test; GET /data/backup; POST /data/restore; POST /data/wipe |
| /api/tasks | 4 | GET /agenda; GET /; POST /; PUT /:id |
| /api/upload | 2 | POST /; GET /files/:filename |
| /api/users | 4 | GET /; POST /; PUT /:id; POST /:id/reset-password |
| /api/vessels | 4 | GET /; GET /list; POST /; PUT /:id |
| **TOTAL** | **127** | **21 módulos de rotas** |

**Atenção:** 127 é a contagem de declarações router.get/post/put/patch/delete encontrada nos arquivos. Não equivale a 127 operações independentes de negócio, nem comprova cobertura de testes. A tabela documenta método/caminho; os detalhes de payload, validação, autorização, status HTTP, persistência e efeitos colaterais precisam ser fechados em contratos por endpoint na implementação nova.

## 29. Scripts, artefatos e testes legados — classificação e riscos

| Artefato | Observação da inspeção | Decisão |
|---|---|---|
| src/data/initialData.ts | Massa fixa de demonstração; sem referência de importação no bootstrap principal lido | Excluir da fonte operacional; preservar apenas como fixture sintética se necessário |
| src/db/seed.ts e seed-permissions.* | Scripts de seed; podem criar/alterar registros | Nunca executar em produção; separar seed de domínio e seed de permissões; ambiente demo isolado |
| e2e_test.js | Teste antigo com login e mutações de cliente, embarcação, proposta, aceite, OS, documento, financeiro e renovação; não limpa tudo o que cria | Não executar contra banco ativo; reescrever para banco descartável e credenciais de teste |
| e2e_test.js — contratos | Chama endpoints não encontrados no inventário atual, como criação de documento da OS e revisão via método/caminho antigos | Evidência de drift do teste; não serve como prova de funcionamento atual |
| test_restore.ts | Script associado a restauração/teste de dados | Não executar sem ambiente descartável e cópia validada |
| test-db.js | Script de conexão/consulta ao banco | Inspecionar antes de qualquer execução; não é suíte de testes isolada |
| fix_app.cjs, patch_*.cjs, rewrite_app.cjs, update_*.cjs | Scripts históricos de edição automatizada do código | Não fazem parte do runtime; preservar como histórico até decisão de arquivamento |
| atualizar_vps.sh | Script de operação/deploy remoto | Não executar durante auditoria; revisar separadamente antes de uso em produção |
| DeployConfigView.tsx | YAML/cron estático e credenciais de exemplo embutidas | Remover do escopo funcional; reconstruir runbook sem segredo literal |
| dist/ | Artefatos compilados existentes | Não usar como fonte de verdade; regenerar a partir do código validado |
| backups/, data/, uploads/, output/pdf/ | Dados, dumps, anexos e documentos com potencial PII/financeiro | Conteúdo não aberto nesta auditoria; inventário de nomes não autoriza tratar como dados validados |
| modelos-pdf/, modelos_tela_inicial_mobile/, imgs/, public/ | Modelos visuais, PDFs de exemplo, marcas e ativos | Referência de design/documento; separar exemplo, template aprovado e arquivo operacional |

### 29.1 Segurança do legado de testes e operação

- e2e_test.js contém credenciais de teste escritas diretamente no código. Não copiar para documentação de operação, não reutilizar em produção e rotacionar caso tenham sido usadas em ambiente exposto.
- O teste E2E faz POST/PUT que criam e alteram entidades; não é seguro executá-lo no banco local de trabalho nem em produção.
- O roteiro de migração VPS contém uma etapa destrutiva de DROP SCHEMA public CASCADE. Essa etapa só pode ocorrer em migração formal, com backup restaurável, janela aprovada, ambiente de destino identificado e validação independente. Não é procedimento de auditoria.
- DeployConfigView contém credenciais de exemplo embutidas no código. A reconstrução deve eliminar segredos hardcoded, exigir configuração externa e validar ausência de segredos no bundle.
- O endpoint /api/settings/data/wipe é uma capacidade destrutiva real declarada no backend; exige autorização administrativa, confirmação forte, auditoria imutável, proteção contra CSRF e política de retenção. Deve ficar desabilitado por padrão na nova aplicação.
- O endpoint de restore também é crítico: deve operar com arquivo validado, ambiente isolado, plano de retorno e dupla confirmação. A interface não pode apresentar restore/wipe como ação comum de configuração.

## 30. Novas pendências derivadas do cruzamento frontend/backend

| ID | Pendência adicional | Prioridade | Impacto |
|---|---|---|---|
| PEND-019 | Definir contratos tipados para os 127 handlers, incluindo payload, resposta, erros, autorização e efeitos | P0 | API |
| PEND-020 | Corrigir divergência de papel de usuário: TeamView altera apenas estado local no callback atual | P0 | Segurança/equipe |
| PEND-021 | Definir se a biblioteca é compartilhada ou privada; validar ACL de leitura por proprietário/pasta em overview, detalhe e conteúdo | P0 | Confidencialidade |
| PEND-022 | Definir autorização por recurso para download/upload, não apenas sessão autenticada | P0 | Arquivos |
| PEND-023 | Reprojetar notificações push; comprovar infraestrutura ou classificá-las como solicitação de permissão sem entrega | P1 | Notificações |
| PEND-024 | Padronizar navegação autorizada no desktop e mobile; corrigir deep link de compromisso | P1 | UX/permissão |
| PEND-025 | Remover fallback que converte dado ausente em nomes, valores ou datas com aparência de verdade | P0 | Integridade |
| PEND-026 | Definir política de sessão, SameSite, CSRF, expiração, rotação e invalidação | P0 | Segurança |
| PEND-027 | Reescrever E2E em banco descartável; alinhar endpoints e métodos atuais; limpeza e isolamento obrigatórios | P0 | Qualidade |
| PEND-028 | Revisar credenciais hardcoded em testes e telas estáticas; remover/rotacionar fora do código | P0 | Segredos |
| PEND-029 | Formalizar operação segura de backup, restore e wipe; separar privilégios e confirmação | P0 | Continuidade |
| PEND-030 | Confirmar se os exemplos de PDF, modelos visuais e documentos em output/ são apenas amostras ou templates comerciais aprovados | P1 | Documentos |
| PEND-031 | Definir se TeamView é área de equipe/carga de trabalho ou somente atalho de reset de senha; eliminar contagem fixa de pessoas | P2 | Produto |
| PEND-032 | Formalizar quais recursos do dashboard são autorizados para cada perfil e se a consulta agregada deve limitar escopo no SQL | P0 | Vazamento/privacidade |

## 31. Critério de conclusão desta etapa de auditoria

Esta etapa fecha o inventário estático de handlers HTTP e o mapa de áreas visíveis do App principal, e registra protótipos, scripts de teste inseguros e discrepâncias de integração. Ainda não valida comportamento em execução.

**Pronto para declarar o AS-IS funcional completo somente quando:**
1. Cada um dos 127 handlers tiver ficha individual com método, path final, autenticação, permissão, validação, parâmetros, DTO, tabelas lidas/escritas, transação, efeitos externos, erros e teste associado.
2. Cada ação interativa do App principal estiver ligada a um handler ou explicitamente marcada como navegação/visualização local.
3. Todos os caminhos de autorização por módulo, papel e recurso tiverem testes positivos e negativos.
4. As rotas documentais, uploads, downloads e configurações críticas tiverem prova de isolamento entre usuários.
5. As jornadas comerciais, OS, protocolos, entrega e financeiro passarem em E2E em banco descartável, sem dados fictícios misturados à base real.
6. A suíte antiga for substituída por testes alinhados aos contratos atuais; nenhum teste destrutivo for executado em banco ativo.
7. As pendências PEND-001 a PEND-032 estiverem resolvidas ou formalmente aceitas como fora de escopo, com responsável e consequência.
8. O inventário de banco, migrações e arquivos for reconciliado com a fonte oficial de produção sem expor dados pessoais.


## 32. Rastreamento de persistência e autorização — domínios críticos

A inspeção dos blocos de handler dos oito módulos mais sensíveis (OS, propostas, financeiro, protocolos, biblioteca documental, configurações, pagáveis e recebíveis) identificou os seguintes comandos e dependências. A relação é uma extração estática do código; tabelas listadas são as referências de persistência encontradas no bloco do handler e não substituem a ficha detalhada de DTO/validação.

### 32.1 Ordens de serviço — 26 handlers

| Operação | Proteção encontrada no handler | Persistência/efeitos identificados |
|---|---|---|
| GET / | requireAuth | Leitura de OS, proposta, embarcação, cliente, itens, usuários e entregas |
| GET /pending-actions | requireAuth | Leitura de OS e documentos |
| GET /notifications | requireAuth | Leitura de notificações |
| GET /list | requireAuth | Leitura de itens, OS, embarcações, clientes e propostas |
| POST /notifications/read-all | requireAuth | Atualização de notificações |
| POST /notifications/:id/read | requireAuth | Atualização de notificação |
| PUT /items/:itemId | requireAuth | Atualização de item; pode tocar OS/documentos e disparar notificação |
| POST /items/:itemId/schedule | requireRole(admin) | Atualização de item/OS e notificação |
| POST /items/:itemId/comments | requireAuth | Inserção de comentário e notificação |
| GET /:id | requireAuth | Leitura agregada de OS, itens, usuários, entregas, comentários, agenda, documentos, submissões, protocolos, eventos e versões |
| GET /:id/relatorio | requireAuth | Leitura agregada para relatório de OS e anexos |
| POST /:id/schedule | permissão REGISTRAR_ACEITE_AGENDAR | Consulta/atualização/inserção de OS e agenda; notificação |
| POST /:id/vistoria | permissão EXECUTAR_VISTORIA | Consulta/atualização/inserção de OS, proposta, embarcação, itens e documentos; notificação |
| POST /documents/:id/versions | permissão ANEXAR_EDITAR_VERSOES | Consulta/atualização/inserção de documento/versão e vínculos; notificação |
| POST /documents/:id/review | permissão REVISAR_DOCUMENTOS | Atualização de revisão e estado relacionado; notificação |
| POST /documents/:id/approve | permissão APROVAR_TECNICAMENTE | Atualização de aprovação técnica e OS/protocolo; notificação |
| POST /:id/submit-external | permissão REGISTRAR_ENVIO_RESPOSTA_EXTERNA | Inserção/atualização de submissão e status; notificação |
| POST /:id/external-response | permissão REGISTRAR_ENVIO_RESPOSTA_EXTERNA | Inserção de resposta e atualização de submissão/documento/OS/entrega; notificação |
| POST /:id/print-confirm | permissão ENTREGAR_CONCLUIR | Atualização/inserção de entrega e confirmação de impressão; notificação |
| GET /deliveries/mine | permissão EXECUTAR_ENTREGAS | Leitura das entregas atribuídas |
| POST /:id/delivery/start | permissão EXECUTAR_ENTREGAS | Transação com atualização/inserção de entrega |
| POST /:id/delivery/dispatches | permissão EXECUTAR_ENTREGAS | Transação com leitura/inserção/atualização de arquivos aprovados, documentos, remessas e notificações; reconciliação de prontidão |
| POST /:id/final-review | requireRole(admin) | Transação com leitura/atualização/inserção de OS e entregas |
| POST /:id/deliver | permissão ENTREGAR_CONCLUIR | Atualização/inserção de entrega e notificação |
| POST /:id/complete | requireRole(admin) | Leitura/atualização de OS e notificação |
| POST /:id/cancel | permissão FINANCEIRO_ADMINISTRACAO | Leitura/atualização de OS e notificação |

Observações: o módulo diferencia atualização de item, agenda, vistoria, documento, protocolo externo, impressão, despacho de entrega, revisão final, entrega, conclusão e cancelamento. A reconstrução não deve reduzir essas ações a um campo status genérico. Cada comando precisa validar pré-condições e preservar evento, autor, data, motivo e arquivo comprobatório. Algumas rotas dependem de permissões específicas, outras apenas de sessão ou papel; o novo domínio deve fechar a matriz sem lacunas.

### 32.2 Propostas — 13 handlers

| Operação | Proteção | Dependências observadas |
|---|---|---|
| GET /list e GET / | requireProposalAccess | Leitura de propostas |
| POST / | requireCommercialAccess | Consulta de proposta/embarcação e inserção/atualização de proposta |
| POST /:id/renewal | requireCommercialAccess | Consulta e inserção de proposta renovada |
| PUT /renewals/:id/base-date | requireCommercialAccess | Atualização da data-base |
| PUT /:id | requireCommercialAccess | Consulta/atualização da proposta e vínculo com embarcação |
| GET /:id/acceptance | requireProposalAccess | Leitura de proposta, aceite, recebível, OS e pagamentos |
| POST /:id/send-email | requireCommercialAccess | Leitura de proposta, embarcação e cliente; envio de e-mail |
| POST /:id/deliveries | requireCommercialAccess | Leitura e inserção de histórico de entrega comercial |
| GET /:id/deliveries | requireProposalAccess | Leitura do histórico de entrega |
| POST /:id/accept | permissão específica + upload | Transação que altera proposta e cria OS/recebível/pagamento/lançamento; executa lock transacional |
| GET /:id/acceptance-document/:file | requireProposalAccess | Leitura do registro de aceite e documento associado |
| GET /renewals/due | requireProposalAccess | Consulta de propostas elegíveis à renovação |

O aceite formal é o ponto de integração comercial-financeira-operacional. O código usa transação e lock para proteger o fluxo, mas a reconstrução deve especificar chave de idempotência, unicidade da OS gerada, snapshot imutável da proposta aceita, anexos do aceite e regras para pagamento inicial.

### 32.3 Financeiro — lançamentos, recebíveis e pagáveis

- /api/finance: GET /summary e GET / são protegidos pelo middleware de módulo instalado em server.ts; POST/PUT exigem requireFinanceWrite; DELETE exige requireAdminAccess. A criação e atualização usam transações. O envio de recibo dispara e-mail; exportação gera CSV; exclusão remove anexos e lançamento associado.
- /api/receivables: consultas exigem sessão; POST /:id/payments exige requireFinance. O pagamento usa transação e advisory lock por recebível, impede total pago acima do valor original, cria lançamento financeiro e pagamento, recalcula o recebível, atualiza total recebido da embarcação e reconcilia prontidão da OS.
- /api/payables: consultas exigem sessão; criação de fornecedor, conta, pagamento e cancelamento exigem requireFinance. O código não mostrou no resumo extraído um mecanismo de lock equivalente ao recebível para pagamentos concorrentes de pagáveis; validar no handler integral antes de definir o contrato.
- /api/finance/status/:id: handler declarado sem guard interno visível na assinatura extraída; o prefixo /api/finance é montado com requireModuleAccess("financial") em server.ts. Preservar essa proteção no novo roteamento e também no nível do caso de uso.

### 32.4 Protocolos externos — 12 handlers

- Leitura/listagem/detalhe e consulta de destinatário exigem requireAuth.
- Criação, envio de e-mail, confirmação de despacho, respostas, documentos finais e reenvio exigem requireProtocolPermission; documentos suplementares exigem papel admin.
- Criação, despacho, resposta, inclusão de documentos finais e suplementares usam transações e manipulam protocolos, remessas, documentos, versões, OS, usuários e arquivos aprovados.
- A rota PUT /:id está declarada com requireProtocolPermission, mas o bloco extraído não mostrou operação de persistência. Inspecionar o handler isoladamente e decidir se é rota deliberadamente não suportada, validação de transição ou implementação incompleta; não criar ação correspondente no novo frontend sem contrato funcional.

### 32.5 Biblioteca documental — autorização e propriedade

A leitura integral de document-library.ts corrigiu a hipótese inicial de ausência de autenticação: o router chama router.use(requireAuth), e os handlers verificam acesso ao módulo documents. O risco real observado é diferente:
- overview retorna todas as pastas e arquivos não enviados à lixeira, sem filtrar por ownerUserId.
- folders/:id permite abrir pasta por ID após validar módulo, sem checar se o solicitante pode ler o proprietário daquela pasta.
- files/:id/content valida módulo e existência do arquivo, mas não confere propriedade/ACL do arquivo.
- canWriteFolder limita escrita de pasta por proprietário, mas não cria por si só uma política equivalente de leitura.
- lixeira, restauração e exclusão definitiva são restritas a admin; exclusão definitiva exige arquivo previamente na lixeira e confirmação pelo nome.
- upload limita tamanho a 25 MiB e extensões permitidas, mas extensão e MIME declarados não substituem validação real do conteúdo.

Conclusão: autenticação e acesso ao módulo existem; isolamento por proprietário na leitura não foi demonstrado. O desenho novo deve decidir se a biblioteca é compartilhada por toda a organização ou segmentada por proprietário/equipe. Essa decisão muda ACL, consultas, busca, retenção e auditoria.

### 32.6 Configurações e operações críticas

- GET /:type exige requireAuth; PUT /:type e teste de e-mail exigem admin.
- Backup, restore e wipe são rotas admin. Restore/wipe executam operações de banco potencialmente destrutivas; não foram executadas nesta auditoria.
- O contrato novo deve retirar a capacidade de wipe da interface comum, exigir aprovação explícita fora de banda, backup verificado, ambiente identificado, janela de manutenção, dupla confirmação e trilha append-only.
- Configurações SMTP e assinatura não devem ser devolvidas a usuários comuns nem registradas em log; a API deve retornar apenas campos seguros para exibição.

### 32.7 Lacunas de contrato a fechar por handler

Para cada uma das 127 declarações, a especificação de reconstrução deverá registrar:
- Path final após montagem e método HTTP.
- Módulo, papel, permissão granular e escopo de recurso.
- Parâmetros de rota/query e schema de body multipart/JSON.
- Validações sintáticas e regras de negócio.
- DTO de resposta e códigos HTTP de sucesso/erro.
- Tabelas consultadas/alteradas, chaves, constraints e transação.
- Efeitos externos (arquivo, e-mail, notificação, geração PDF, exportação).
- Idempotência, concorrência, rollback e audit event.
- Testes positivos, negativos, concorrentes e de isolamento.

**Estado:** a leitura dos handlers centrais foi aprofundada e os riscos concretos foram adicionados. O inventário ainda não contém 127 fichas completas com todos os schemas de entrada/saída; isso continua como PEND-019 e impede classificar a especificação AS-IS como final.


## 33. Auditoria aprofundada — biblioteca documental e isolamento por proprietário

**Classificação do achado: P0 — risco de confidencialidade confirmado por inspeção estática.** Não foi realizado acesso cruzado com contas reais nem teste de exploração. A conclusão abaixo decorre diretamente dos predicados SQL presentes nos handlers.

### 33.1 Contexto de autenticação e módulo

- `server.ts` monta `/api/document-library` atrás de `requireModuleAccess("documents")`.
- `document-library.ts` também aplica `router.use(requireAuth)` e verifica `canAccess(req.user)` nos handlers que chamam `guardAccess`.
- Isso comprova autenticação e acesso ao módulo, mas não comprova autorização por proprietário do arquivo/pasta.
- O schema declara `owner_user_id` em `document_library_folders` e `document_library_files` (schema.ts, linhas 405–427). A existência do campo proprietário torna a ausência de filtro de proprietário especialmente relevante.

### 33.2 Fichas dos nove handlers

| Método e rota | Proteção efetiva | Leitura/escrita observada | Resultado da auditoria |
|---|---|---|---|
| GET /overview | Sessão + módulo documents | Lê todas as pastas e todos os arquivos não enviados à lixeira; carrega usuários para nomes | **Sem filtro owner_user_id**: usuários do módulo recebem metadados de outros proprietários |
| GET /folders/:id | Sessão + módulo documents | Busca pasta por ID; lista subpastas por parentId e arquivos por folderId | **Sem validação de proprietário da pasta** e sem filtro de proprietário nos arquivos |
| POST /folders | Sessão + módulo; regra de escrita por proprietário/admin | Insere pasta com ownerUserId herdado da pasta pai ou informado pelo admin | Escrita comum limitada ao próprio espaço; pasta pai é buscada sem escopo de proprietário antes da herança |
| POST /upload | Sessão + módulo + documents_upload | Grava arquivo em disco, insere metadados e auditoria | Escrita verifica pasta/owner para não-admin; falha pode deixar inconsistência se auditoria/DB falhar após gravação |
| GET /files/:id/content | Sessão + módulo | Busca arquivo por ID e envia conteúdo do disco | **Sem checagem de ownerUserId**: membro do módulo que conheça/obtenha o ID pode ler conteúdo de outro proprietário |
| POST /files/:id/trash | Sessão + módulo + documents_delete | Define trashedAt/trashedById e grava auditoria | **Sem checagem de proprietário**: permissão de excluir não está limitada ao próprio arquivo |
| GET /trash | Sessão + módulo + role admin | Lista arquivos na lixeira | Restrição explícita a admin |
| POST /files/:id/restore | Sessão + módulo + role admin | Remove trashedAt/trashedById e grava auditoria | Restrição explícita a admin; sem verificação adicional de existência física |
| DELETE /files/:id | Sessão + módulo + role admin | Exige item na lixeira e confirmação do nome; remove arquivo físico, registro e grava auditoria | Operação destrutiva protegida por admin e confirmação nominal, mas não transacional entre filesystem e PostgreSQL |

### 33.3 Consequências concretas

1. O endpoint de visão geral entrega nomes, metadados, proprietário, pasta, autor e datas de arquivos de todos os usuários com acesso ao módulo, não apenas do proprietário.
2. O endpoint de pasta permite consultar uma pasta por UUID sem validar se pertence ao usuário solicitante.
3. O endpoint de conteúdo não compara `file.ownerUserId` com `req.user.id`; portanto, o controle de acesso se limita ao módulo e ao conhecimento do identificador.
4. O endpoint de lixeira usa `documents_delete`, mas não restringe o arquivo ao espaço do usuário. Um usuário com essa permissão pode enviar à lixeira arquivo de outro proprietário.
5. A criação de subpasta herda o proprietário de qualquer pasta pai encontrada. O handler não verifica se o solicitante pode escrever naquela pasta pai antes de derivar o owner.
6. A exclusão definitiva remove primeiro o arquivo do disco e depois o registro PostgreSQL; não existe transação distribuída/compensação entre as duas operações. Uma falha posterior pode deixar estado divergente.

### 33.4 Correção obrigatória para a reconstrução

- Definir política explícita: biblioteca privada por proprietário, compartilhada por pasta com ACL, ou híbrida. Não presumir compartilhamento global.
- Aplicar autorização no servidor em todas as consultas e mutações, não apenas esconder elementos na UI.
- Escopar listagem, detalhe, conteúdo, upload, lixeira, restauração e exclusão por proprietário/ACL.
- Validar a cadeia completa de pasta pai até a raiz e impedir transferência implícita de propriedade.
- Implementar download por identificador opaco com autorização no serviço de domínio; não confiar em UUID como segredo.
- Tornar operações de arquivo idempotentes e compensáveis; registrar estado de arquivo pendente/órfão e rotina de reconciliação.
- Auditar tentativas negadas sem registrar conteúdo sensível.
- Criar testes de isolamento com pelo menos dois usuários comuns, um administrador, pastas aninhadas e IDs conhecidos: cada leitura/escrita cruzada deve resultar em 403/404 conforme política aprovada.

**Evidências de código:** `src/server/routes/document-library.ts` (handlers /overview, /folders/:id, /files/:id/content, /files/:id/trash, /trash, /files/:id/restore e DELETE /files/:id); `server.ts` (montagem de /api/document-library); `src/db/schema.ts` (document_library_folders/files/audit, linhas 405–437).

## 34. Auditoria aprofundada — autenticação, sessão e gestão de usuários

### 34.1 Autenticação e sessão observadas

| Elemento | Implementação encontrada | Avaliação |
|---|---|---|
| Login | Normaliza e-mail; consulta usuário; verifica Argon2; bloqueia usuário inativo | Fluxo real implementado no handler |
| Tentativas | Limite de 8 tentativas por IP + e-mail em janela de 15 minutos | Estado em Map local do processo; não compartilhado entre instâncias e sem limpeza periódica explícita |
| Senha temporária expirada | Verifica passwordResetExpiresAt antes de aceitar login | Implementado; expiração é checada no login |
| Sessão | express-session com connect-pg-simple e tabela user_sessions | Persistência em PostgreSQL configurada; criação de tabela habilitada pelo adapter |
| Segredo | Exige SESSION_SECRET em produção; fallback development-only-secret fora de produção | Não usar fallback em ambiente exposto; configuração de produção deve ser verificada fora deste código |
| Cookie | httpOnly=true; secure depende de COOKIE_SECURE; maxAge=24h | Secure pode ficar falso se variável não for configurada; SameSite não é definido explicitamente no objeto cookie |
| Logout | Destrói sessão e limpa connect.sid | Implementado |
| Regeneração no login | O handler atribui userId/userRole à sessão existente sem chamar regenerate | Requisito de revisão contra session fixation; não foi demonstrada exploração |
| CSRF | Não foi identificado middleware/token CSRF no bootstrap lido | Lacuna a validar considerando autenticação por cookie |
| Rate limit distribuído | Contador reside em memória do processo | Não oferece limite consistente entre réplicas/reinícios |

### 34.2 Gestão de usuários

- GET /api/users: exige módulo settings no mount e sessão no handler. Administrador recebe representação serializada completa; demais usuários recebem apenas diretório reduzido de usuários ativos.
- POST /api/users: administrador; valida nome, e-mail e senha; aplica Argon2; inicializa permissões de módulo; grava usuário e auditoria de concessão de acesso.
- PUT /api/users/:id: administrador; atualiza nome/e-mail/papel/avatar/cargo/ativo/permissões/senha. Impede que o administrador bloqueie a própria conta ou remova seu próprio papel admin. Registra auditoria quando permissões mudam.
- POST /api/users/:id/reset-password: administrador; gera senha temporária aleatória, grava hash e expiração de 24 horas, audita e retorna a senha temporária em resposta.
- A rota de perfil PUT /api/auth/me permite ao próprio usuário alterar nome, e-mail, cargo, avatar, tema e senha; a alteração de senha não exige confirmação da senha atual no trecho inspecionado.
- O reset de senha retorna a senha temporária ao cliente chamador. A UI deve exibi-la uma única vez, não persistir em logs/analytics e exigir troca segura no próximo acesso; o backend atual apenas define expiração, não prova troca obrigatória antes de qualquer outra ação.

### 34.3 Discrepância de equipe entre UI e API

Em `src/App.tsx`, o callback passado a TeamView para `onUpdateUserRole` executa somente `setUsers(...)` no estado React. O handler não chama PUT /api/users/:id. Logo, a alteração de papel apresentada por esse callback não é persistida pelo backend e pode desaparecer ao recarregar a tela. O endpoint administrativo de PUT existe, mas não está ligado a esse callback específico.

### 34.4 Requisitos de segurança para o TO-BE

- Regenerar o identificador de sessão após autenticação e após mudança de privilégio.
- Definir SameSite, Secure, HttpOnly, domínio, path e política de expiração explicitamente; exigir HTTPS em produção.
- Implementar proteção CSRF compatível com cookie de sessão e política de origem.
- Rate limit distribuído, com chaveamento seguro, expiração e observabilidade sem guardar senha.
- Exigir confirmação de senha atual ou fluxo de reautenticação para mudança de senha/e-mail e operações sensíveis.
- Fazer reset gerar token de uso único, armazenar somente hash, invalidar sessões antigas e exigir troca de senha antes de liberar a aplicação.
- Ligar a UI de equipe a uma mutação de API com retorno confirmado, tratamento de erro e atualização após resposta do servidor.
- Testar escalonamento horizontal, sessão revogada, usuário inativo, reset expirado, CSRF, fixação de sessão e enumeração de conta.

**Evidências de código:** `server.ts` (configuração express-session e montagem dos módulos); `src/server/routes/auth.ts`; `src/server/auth.ts`; `src/server/routes/users.ts`; `src/App.tsx` (callback TeamView); `src/components/TeamView.tsx`.

## 35. Pendências adicionadas após inspeção direta

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-033 | Corrigir autorização por proprietário/ACL na biblioteca documental em listagem, pasta, conteúdo e lixeira; criar testes negativos multiusuário | P0 | Achado estático confirmado; impacto runtime não explorado |
| PEND-034 | Definir política de compartilhamento da biblioteca e herança de ACL em árvore de pastas | P0 | Decisão de produto/segurança pendente |
| PEND-035 | Tornar operações de filesystem + PostgreSQL consistentes e reconciliáveis | P1 | Risco estrutural confirmado no fluxo de exclusão |
| PEND-036 | Endurecer sessão: regenerate, SameSite explícito, Secure/HTTPS, CSRF e invalidação | P0 | Lacunas de implementação observadas; threat model pendente |
| PEND-037 | Substituir rate limit de login em memória por controle distribuído e expiração de chaves | P1 | Limitação estrutural confirmada |
| PEND-038 | Ligar alteração de papel da TeamView ao PUT administrativo e comprovar persistência | P0 | Falha de integração UI/API confirmada por código |
| PEND-039 | Exigir reautenticação/fluxo de troca obrigatória para alteração e reset de senha | P0 | Política e implementação incompletas |
| PEND-040 | Fazer varredura de segredos e credenciais no repositório e histórico, com rotação quando necessário | P0 | Auditoria de segredos ainda não concluída |

**Limite desta atualização:** as conclusões desta seção são análise estática dos arquivos citados. Não foram feitas requisições autenticadas, testes de acesso cruzado, alterações em arquivos da biblioteca, resets de senha, mudanças de usuário, testes de CSRF ou testes em produção. Nenhum dado operacional foi aberto.



## 36. Auditoria aprofundada — contas a pagar, contas a receber e operações administrativas

### 36.1 Contas a pagar — comportamento real observado

| Operação | Regra e persistência | Risco/lacuna |
|---|---|---|
| GET /categories | Lista categorias ativas | Somente leitura |
| GET /suppliers | Lista fornecedores ativos | Somente leitura |
| POST /suppliers | Exige FINANCEIRO_ADMINISTRACAO; valida nome; insere fornecedor | Validação limitada a nome; documento/e-mail/telefone sem validação explícita neste handler |
| GET / | Lista contas e chama summary para cada registro | **GET pode escrever**: summary recalcula status e executa UPDATE quando divergente |
| GET /list | Pagina contas e chama summary por item | Mesmo efeito colateral de escrita em GET; N+1 consultas para totais |
| POST / | Exige FINANCEIRO_ADMINISTRACAO; exige descrição e valor positivo; insere conta | Não valida explicitamente fornecedor/categoria/embarcação, data de vencimento ou competência no handler |
| POST /:id/payments | Calcula saldo, valida valor positivo até saldo e insere financial_entries | Não há transação nem lock entre leitura do saldo e inserção; pagamentos concorrentes podem ultrapassar saldo |
| POST /:id/cancel | Exige motivo e muda status para cancelado | Motivo é validado, mas não é persistido no trecho lido; não há regra explícita de bloqueio de pagamento posterior |

**Regra de cálculo observada:** valor pago é a soma de `financial_entries.valor` vinculada por `contaPagarId`. Status derivado: pago se total >= original e original > 0; parcial se total > 0; caso contrário preserva cancelado ou retorna pendente. Saldo é limitado a zero com `Math.max(0, original - pago)`.

**Defeito lógico de estado a resolver:** `POST /:id/payments` chama `summary`, mas não rejeita conta com status cancelado. Se houver saldo, o handler ainda aceita inserir nova despesa. A máquina de estados precisa proibir ou definir formalmente pagamentos após cancelamento, com trilha de reativação se aplicável.

**Defeito de concorrência:** a sequência buscar saldo → validar → inserir lançamento não está dentro de transação com lock. Duas requisições simultâneas podem validar contra o mesmo saldo e exceder o valor original. O novo serviço deve bloquear a linha/conta, recalcular o saldo dentro da transação e garantir invariantes por constraint/lock.

### 36.2 Contas a receber — comportamento real observado

| Operação | Regra e persistência | Avaliação |
|---|---|---|
| GET / | Lista contas, propostas e OS; consulta pagamentos por conta; serializa valor pago | Leitura; implementação faz consultas repetidas por conta |
| GET /list | Pagina por status; agrega pagamentos do lote e enriquece com proposta/OS | Melhor estratégia de consulta que GET / |
| GET /:id | Lê conta e pagamentos ordenados por data de criação | Leitura |
| POST /:id/payments | Exige FINANCEIRO_ADMINISTRACAO; transação; advisory lock por ID; rejeita soma acima do negociado; grava financial_entries e payments; recalcula conta; atualiza valor_recebido da embarcação; reconcilia prontidão da OS | Fluxo transacional mais robusto; deve manter atomicidade |
| POST /payments/:id/receipt | Exige FINANCEIRO_ADMINISTRACAO; retorna recibo existente ou gera número e insere recibo | Geração concorrente de número é vulnerável a corrida; constraint unique impede duplicidade final, mas pode gerar 500 em disputa |

**Regra de pagamento observada:** o handler usa `paidAmount` e `receivableStatus`; dentro de transação serializa pagamentos simultâneos por conta com `pg_advisory_xact_lock(hashtext(id))`. Ao registrar pagamento, cria lançamento financeiro de entrada, cria o pagamento, recalcula status, atualiza valor recebido da embarcação e chama `reconcileOsReadiness` quando há OS vinculada. A reconstrução deve preservar essa ligação com a prontidão da entrega.

**Recibo:** o número é calculado contando recibos existentes do ano e somando um; a coluna `receipts.numero` tem UNIQUE no schema. A leitura e a inserção não estão protegidas por lock/sequence/constraint de alocação. Duas emissões simultâneas podem disputar o mesmo número; a constraint evita dois recibos iguais, mas a API pode devolver erro interno ao segundo chamador. Usar sequence ou tabela de numeração com lock/transação e política de reemissão.

### 36.3 Divergências entre financeiro e modelo de dados

- `accounts_receivable.proposta_id` é NOT NULL e possui índice único no schema Drizzle: uma conta a receber por proposta.
- `payments` referencia conta a receber, proposta, OS e embarcação; possui `ativo` para exclusão lógica, mas a rotina de soma e a política de estorno devem usar o mesmo critério em todos os módulos.
- `financial_entries` é o livro auxiliar que conecta entradas/saídas a proposta, OS, contas a pagar/receber, categoria e fornecedor.
- `accounts_payable` não possui entidade de pagamento própria no trecho do schema; suas baixas são representadas por `financial_entries.conta_pagar_id`.
- O fluxo de contas a pagar e o fluxo de contas a receber têm garantias transacionais diferentes. Essa assimetria é um risco de integridade e deve ser eliminada.
- O schema possui `receipts.numero` único, mas a geração do próximo número é baseada em contagem, não em alocador atômico.

### 36.4 Backup, restore e wipe — impacto operacional

A leitura de `settings.ts` confirma três operações administrativas críticas:

- GET /data/backup: administrador; percorre a lista estática DATA_TABLES e serializa registros de cada tabela presente no schema. A lista inclui dados pessoais, comerciais e financeiros; o endpoint entrega um backup JSON integral e deve ser tratado como exportação altamente sensível.
- POST /data/restore: administrador; valida formato e nomes de tabelas; em transação, executa TRUNCATE CASCADE nas tabelas fornecidas e reinserção em ordem definida, em lotes de 100. A transação reduz risco de restauração parcial no banco, mas não cobre arquivos no filesystem, sessões externas, uploads ou integrações.
- POST /data/wipe: administrador; aceita níveis transactions/all; remove arquivos da biblioteca do disco antes da transação de TRUNCATE; no nível transactions também zera valores e status de embarcações. Se a etapa de banco falhar depois da exclusão física, arquivos podem desaparecer enquanto os metadados continuam. Não foi executado.

A lista DATA_TABLES não equivale ao inventário físico completo de 48 tabelas. A auditoria anterior já registrou tabelas físicas fora do schema e discrepâncias de migração; o backup não deve ser tratado como cópia integral e comprovadamente restaurável até reconciliar a lista com catálogo, schema e arquivos anexos.

**Controle obrigatório no TO-BE:** backups criptografados, checksum, manifesto de tabelas/arquivos, versão de schema, retenção, trilha de auditoria, restore ensaiado em ambiente descartável, verificação de integridade pós-restore e plano de rollback. Wipe deve ser removido da UI operacional comum e protegido por autorização fora de banda, confirmação do ambiente e dupla aprovação.

### 36.5 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-041 | Tornar GET de contas a pagar estritamente sem efeitos colaterais; mover reconciliação para comando transacional explícito | P1 | Escrita em GET confirmada no código |
| PEND-042 | Bloquear pagamentos em conta a pagar cancelada e formalizar reabertura/estorno | P0 | Caminho de pagamento não verifica status cancelado |
| PEND-043 | Serializar baixa de contas a pagar e garantir saldo por lock/constraint | P0 | Ausência de transação/lock observada |
| PEND-044 | Gerar número de recibo de forma atômica e idempotente | P1 | Contagem sem lock + UNIQUE observados |
| PEND-045 | Uniformizar política de pagamentos/estornos e inclusão de payments.ativo em todos os agregados | P0 | Contrato transversal ainda não fechado |
| PEND-046 | Tornar wipe coerente entre arquivos e banco, com manifesto, staging e compensação | P0 | Exclusão de arquivos antecede transação DB |
| PEND-047 | Reconciliar DATA_TABLES/RESTORE_ORDER com as 48 tabelas físicas e arquivos anexos | P0 | Lista estática parcial observada |

**Evidências de código:** `src/server/routes/payables.ts`; `src/server/routes/receivables.ts`; `src/server/routes/settings.ts`; `src/db/schema.ts` (accounts_receivable, payments, receipts, financial_entries e accounts_payable).

**Limite desta análise:** nenhuma conta, pagamento, recibo, backup, restore ou wipe foi executado. Não houve leitura de valores financeiros operacionais. As conclusões são exclusivamente de código/schema e não demonstram que o banco remoto esteja igual ao schema local.



## 37. Reconciliação frontend → API — mapa de integração estática

Foi executada uma varredura somente de leitura nos arquivos `src/**/*.{ts,tsx,js,jsx}`, extraindo literais de URL usados em `fetch()`. Foram encontrados **66 caminhos/prefixos literais distintos**. Esse número não representa 66 endpoints completos: parte são prefixos interpolados com IDs, e chamadas encapsuladas/dinâmicas podem não aparecer na extração.

### 37.1 Componentes e módulos de API identificados

| Área/componente | Prefixos de API encontrados | Operação de negócio associada |
|---|---|---|
| App.tsx | auth, branding, clients, critical-pendings, dashboard, finance, proposals, protocols, receivables, search, service-orders, settings, tasks, upload, users, vessels | bootstrap de sessão, carga agregada, navegação, notificações, atualização de dados |
| LoginView | /api/auth/login | autenticação |
| VesselsList / VesselDetailModal | /api/vessels, /api/clients, /api/upload | cadastro e detalhe de embarcação, anexos |
| ProposalsList | /api/proposals, /api/clients, /api/services | proposta, itens e serviços |
| RenewalsView | /api/proposals/renewals/* | renovação e data-base |
| ServiceOrderDetailView | /api/service-orders/*, /api/upload | agenda, vistoria, itens, documentos, anexos e eventos da OS |
| ProtocolsView / ProtocolSlipModal | /api/service-orders/*, /api/protocols/*, /api/upload | remessas, respostas externas, comprovantes e protocolo |
| FinancialView / PaymentReceiptModal | /api/payables/*, /api/receivables/*, /api/upload, /api/finance/* | contas a pagar/receber, pagamentos, recibos e comprovantes |
| CommitmentsView | /api/commitments/* | compromissos e anexos |
| GlobalDocumentSearch | /api/document-library/* | biblioteca, pastas, upload, conteúdo e lixeira |
| RegistrationsView | /api/certifiers, /api/clients, /api/services, /api/vessels | cadastros auxiliares |
| SettingsView | /api/settings/data/* | backup, restore e wipe |

### 37.2 Divergências e limites

- O mapa confirma que as principais telas operacionais chamam módulos backend correspondentes; não comprova que cada botão, estado de loading, erro e confirmação esteja correto.
- O callback de alteração de papel da equipe permanece uma divergência comprovada: altera apenas o estado React, sem chamada PUT.
- A biblioteca documental está conectada a endpoints reais, mas a autorização por proprietário não acompanha a separação de owner existente no schema; ver seção 33.
- A tela de configurações expõe operações reais de backup/restore/wipe. A existência de botão ou endpoint não equivale a procedimento seguro nem a funcionalidade aprovada para uso cotidiano.
- O bootstrap de App.tsx usa respostas vazias sintéticas para módulos sem acesso, evitando chamadas em alguns módulos; isso é fallback de interface, não dado operacional.
- As funções `normalizeVessel`, `normalizeTask`, `normalizeFinancialEntry` e `normalizeProposal` atribuem valores substitutos quando campos estão ausentes. A interface pode exibir defaults que parecem valores verdadeiros; distinguir campo persistido, valor calculado e fallback de apresentação no novo DTO.
- A extração literal não resolve expressões template com variáveis, wrappers próprios, chamadas axios ou ações não implementadas. Portanto, não declara cobertura integral de todos os controles visuais.

### 37.3 Próximo artefato de rastreabilidade obrigatório

Na implementação nova, cada ação visível deverá possuir identificador estável e contrato explícito: `UI-ACTION-ID → rota/método → permissão → comando de domínio → tabelas/eventos → resultado/erro → teste`. A tela não deve atualizar estado otimista como se a operação estivesse persistida antes de confirmação do servidor, salvo quando houver rollback de UI e política explícita de concorrência.

### 37.4 Pendência adicional

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-048 | Fechar inventário por controle visual (botões, campos, modais, filtros e atalhos) e ligar cada ação a contrato e teste; varredura de fetch não substitui inspeção componente a componente | P0 | Mapa estático de 66 caminhos/prefixos concluído; inventário de controles ainda parcial |

**Evidência:** extração estática de chamadas `fetch()` em `src` e inspeção dos componentes listados; nenhum handler de UI foi acionado durante a auditoria.



## 38. Auditoria aprofundada — aceite de proposta, geração de OS e consistência de workflow

### 38.1 Aceite comercial — contrato observado

O handler `POST /api/proposals/:id/accept` recebe multipart com arquivo opcional `documento`, exige `REGISTRAR_ACEITE_AGENDAR` e executa uma transação PostgreSQL para:

1. Marcar proposta como aprovada e gravar data/nome do aceite.
2. Inserir `proposal_acceptances` com `onConflictDoNothing` (índice único por proposta).
3. Criar `accounts_receivable` com `onConflictDoNothing` (índice único por proposta).
4. Quando a situação financeira é parcial/integral, inserir `financial_entries` e `payments`.
5. Recalcular `vessels.valor_total` e `valor_recebido` a partir das contas e pagamentos ativos.
6. Criar uma OS por embarcação associada, copiando os itens da proposta para `service_order_items` e criando documentos iniciais em `documents`.
7. Gravar evento de criação da OS, vincular a primeira OS à proposta e relacionar conta a receber, pagamentos e lançamentos à OS.

O endpoint retorna a OS principal, a lista de OS geradas, o recebível e o pagamento inicial quando aplicável. Esse é um dos fluxos de maior impacto comercial/financeiro e deve ser tratado como comando de domínio único na reconstrução.

### 38.2 Idempotência e concorrência do aceite

- A verificação `prop.osId` e o retorno idempotente acontecem antes da transação.
- A inserção de aceite e recebível usa `onConflictDoNothing`, mas a criação das OS ocorre dentro da transação e depende do índice único de `service_orders.numero`.
- Uma segunda requisição concorrente pode observar a proposta ainda sem `osId`; o conflito de número único da OS pode fazer a segunda transação falhar. Isso evita duplicação por número, mas não garante resposta idempotente uniforme nem mensagem adequada ao cliente.
- O endpoint não mostra uma chave de idempotência fornecida pelo cliente nem bloqueio explícito da proposta antes da decisão.
- O arquivo de aceite é salvo pelo Multer antes do corpo do handler. Retornos antecipados (proposta já vinculada a OS, validação financeira inválida ou falha da transação) não removem explicitamente `req.file`; podem deixar arquivo órfão em `uploads/acceptances`.
- A criação do número da proposta é feita por contagem anual + 51 em `proposals.ts`; o campo `proposals.numero` é NOT NULL, mas o schema Drizzle inspecionado não declara UNIQUE nem mecanismo de sequência. Requisições simultâneas podem gerar números iguais. A numeração de OS tem UNIQUE e pode converter a disputa em erro de aceite.

### 38.3 Regras financeiras no aceite

- `pendente`: não cria pagamento inicial; cria recebível pendente.
- `parcial`: exige valor recebido maior que zero e menor que o total da proposta.
- `integral`: valor recebido deve ser exatamente igual ao total calculado da proposta.
- A validação de parcial/integral ocorre antes da transação; a transação cria lançamento e pagamento e atualiza agregados da embarcação.
- O handler define o status inicial do recebível a partir da situação informada; a política deve ser reconciliada com `paidAmount/receivableStatus` para evitar status inicial divergente do total efetivamente persistido.
- O campo `dataPagamento` é usado como data do lançamento e pagamento; formato e limites de data não são validados explicitamente no trecho.

### 38.4 Agendamento e vistoria da OS

**POST /api/service-orders/:id/schedule**
- Procura OS e agenda existente.
- Atualiza a agenda ou cria uma nova.
- Deriva status da OS: `visita_agendada` se existe data e status agendado; caso contrário mantém `aguardando_agendamento`.
- Atualiza responsável técnico, grava evento e notifica envolvidos.
- As operações são chamadas separadamente, sem uma única transação envolvendo agenda, OS, evento e notificações. Falha intermediária pode deixar atualização parcial.

**POST /api/service-orders/:id/vistoria**
- Verifica OS; se `concluirVistoria`, exige serviços concluídos.
- Atualiza status da OS para vistoria em execução ou documentação em elaboração.
- Grava evento e notifica stakeholders.
- Ao concluir, cria documentos automaticamente para itens ainda sem documento correspondente.
- A atualização da OS, evento, notificações e criação dos documentos não estão dentro de uma transação única. Uma falha no meio pode deixar status/eventos/documentos incompletos.
- O cálculo `isConcluding = data.concluirVistoria && prevStatus !== "vistoria_em_execucao"` deve ser revisto: a semântica de transição precisa depender de estado anterior permitido, não apenas de desigualdade a um único status.

### 38.5 Versionamento documental da OS

**POST /api/service-orders/documents/:id/versions**
- Lê documento e itens de serviço; calcula se os serviços estão concluídos.
- Incrementa `documents.versaoAtual` por expressão SQL.
- Insere `document_versions` com autor, origem, comentário, metadados de arquivo e estados de revisão/aprovação pendentes.
- Atualiza status do documento e status da OS; se houver exigência externa ativa, altera protocolo para correção em elaboração.
- Grava evento e notifica envolvidos.
- O incremento de versão, inserção da versão, atualização do documento/OS, evento e notificação não estão protegidos por uma transação única no trecho. Se a inserção da versão falhar após incrementar o contador, pode haver salto/inconsistência de versão. Se eventos/notificações falharem, o arquivo lógico já pode estar persistido sem trilha completa.
- A rota recebe metadados/URL de arquivo no body; o upload binário ocorre em outro endpoint. A reconstrução deve unificar metadados e armazenamento em serviço transacional com staging e compensação.

### 38.6 Comparação com o fluxo de protocolos

O módulo de protocolos contém `nextProtocolNumber(tx)` com advisory lock por ano e geração do número dentro de transação. Isso é uma proteção de concorrência mais forte que a numeração de propostas por contagem sem lock. O padrão robusto de alocação precisa ser uniforme para proposta, OS, protocolo e recibo, com constraints únicas no banco.

### 38.7 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-049 | Tornar aceite idempotente sob concorrência com lock/chave de idempotência e resposta estável | P0 | Verificação fora da transação e conflitos silenciosos observados |
| PEND-050 | Remover arquivos de aceite órfãos em retornos antecipados/falhas e adotar staging/compensação | P1 | Upload pré-handler sem cleanup em todos os caminhos |
| PEND-051 | Criar numeração atômica e UNIQUE para propostas/renovações; tratar conflito com resposta idempotente | P0 | Contagem anual sem lock e sem UNIQUE no schema Drizzle |
| PEND-052 | Tornar agendamento, vistoria e criação automática de documentos transacionais/idempotentes | P0 | Múltiplas gravações separadas observadas |
| PEND-053 | Tornar criação de versão documental atômica com evento e reconciliação da OS | P0 | Incremento e inserção separados |
| PEND-054 | Validar máquina de estados de vistoria, inclusive repetição de conclusão e reabertura | P1 | Condição de transição precisa de formalização |

**Evidências de código:** `src/server/routes/proposals.ts` (criação, renovação e aceite); `src/server/routes/protocols.ts` (alocador de protocolo com advisory lock); `src/server/routes/service-orders.ts` (schedule, vistoria e versions); `src/db/schema.ts` (proposals, proposal_acceptances, accounts_receivable, service_orders e document_versions).

**Limite desta análise:** nenhum aceite, upload, agendamento, vistoria ou versionamento foi executado. Nenhum arquivo operacional foi criado. A análise é estática e não comprova concorrência reproduzida em runtime.



## 39. Auditoria aprofundada — permissões por módulo, dashboard, busca e compromissos

### 39.1 Catálogo de módulos e permissões padrão

O catálogo de acesso contém 11 módulos: vessels, registrations, commitments, tasks, proposals, renewals, service-orders, financial, protocols, documents e settings.

| Perfil | Módulos padrão observados | Observação |
|---|---|---|
| admin | Todos os 11 | Bypass explícito em hasModuleAccess e userHasPermission |
| financeiro | vessels, registrations, commitments, proposals, renewals, service-orders, financial, protocols | Não recebe tasks, documents ou settings por padrão |
| demais perfis | vessels, commitments, tasks, service-orders, protocols | Permissões granulares adicionais são configuradas pelo administrador |
| não-admin / settings | Negado sempre por hasModuleAccess | settings está marcado adminOnly e a função retorna false para não-admin, mesmo se o marcador for inserido em permissions |

A inicialização preserva permissões antigas quando `module_access_configured` já existe; para usuários legados, converte permissões e inclui módulos padrão. O marcador impede que os defaults sejam reaplicados a cada login. A reconstrução deve manter migração explícita e auditada de perfis legados, sem recalcular acesso silenciosamente.

### 39.2 Montagem dos módulos no servidor

| Prefixo | Gate de módulo no servidor | Controle interno relevante |
|---|---|---|
| /api/users | settings | GET exige sessão; POST/PUT/reset exigem admin |
| /api/clients | qualquer um entre registrations, vessels, proposals, renewals | GET usa requireAuth; escrita exige permissão de cadastro |
| /api/vessels | qualquer um entre vessels, registrations, proposals, renewals | GET usa requireAuth; escrita exige permissão de cadastro |
| /api/proposals | proposals ou renewals conforme path | escrita comercial exige cadastrar; aceite exige registrar aceite/agendar |
| /api/tasks | tasks | leitura autenticada; escrita exige executar vistoria |
| /api/finance | financial | leitura autenticada; escrita conforme permissão financeira/admin |
| /api/protocols | protocols | escrita exige registrar envio/resposta externa; rota suplementar é admin |
| /api/critical-pendings | commitments | somente leitura autenticada |
| /api/settings | settings | PUT, teste SMTP, backup, restore e wipe exigem admin |
| /api/upload | sem gate de módulo global | handlers exigem sessão; não há ACL de recurso no módulo genérico |
| /api/service-orders | service-orders | várias mutações têm permissões granulares; parte das leituras usa somente requireAuth |
| /api/receivables e /api/payables | financial | leitura autenticada; mutações financeiras exigem FINANCEIRO_ADMINISTRACAO |
| /api/commitments | commitments | leitura autenticada; criação/anexos/exclusão admin; atualização limitada ao responsável/admin |
| /api/certifiers | registrations | escrita exige permissão de cadastro |
| /api/services | registrations ou proposals | escrita exige permissão de cadastro |
| /api/document-library | documents | sessão + módulo + permissões específicas de upload/exclusão |
| /api/dashboard | sem gate global de módulo | handler filtra campos conforme módulos e papel |
| /api/search | sem gate global de módulo | handler inclui resultados por módulo disponível |
| /api/branding | sem gate global de módulo | leitura autenticada |

### 39.3 Dashboard

- O endpoint GET /api/dashboard/summary exige sessão e calcula acesso por módulo.
- Perfis admin e financeiro são tratados como gestão para visibilidade de todas as OS; outros usuários veem OS que tenham ao menos um item atribuído a eles.
- Para usuários comuns, itens/documentos/agendas são filtrados pelas OS visíveis; equipe é reduzida ao próprio usuário; entregas são filtradas pelo responsável.
- Totais financeiros são retornados somente se o usuário tem módulo financeiro; financialPendencies é retornado apenas para admin/financeiro.
- Entretanto, o handler carrega inicialmente todas as embarcações, OS, itens, documentos, agendas, usuários, recebíveis, pagamentos, propostas e entregas do banco e só depois filtra os resultados em memória. Isso não prova vazamento na resposta, mas viola minimização de dados no acesso ao banco e aumenta custo/memória.
- A visibilidade de OS de técnico depende de item.tecnicoResponsavelId; a atribuição em service_orders.responsavelTecnicoId não participa desse filtro. A regra real de atribuição deve ser definida e testada.

### 39.4 Busca global

- GET /api/search exige sessão; valida limite inteiro entre 1 e 50.
- Clientes são buscados para quem tem registrations ou vessels; embarcações para vessels; propostas para proposals; OS/documentos para service-orders; protocolos para protocols.
- Os resultados são reduzidos a título e detalhe, sem retornar registros completos.
- A consulta de documentos filtra por título, mas não restringe a OS à lista de OS visíveis/atribuídas ao usuário. Se a política comercial exigir isolamento por OS, títulos/IDs de documentos de outras equipes podem aparecer na busca. A política de visibilidade por OS precisa ser explicitada e aplicada de forma uniforme em detalhe, relatório, busca e anexos.

### 39.5 Compromissos e pendências críticas

**/api/commitments**
- GET lista compromissos, embarcações, usuários e anexos; retorna todos os compromissos do módulo.
- POST é admin; valida título, embarcação, responsável e vencimento; valida destinatários; grava compromisso e depois notificações em operação separada.
- PUT exige sessão; admin pode editar todos os campos. Responsável atribuído pode alterar somente status. A consulta é por ID, seguida de verificação de responsável.
- POST /:id/anexos é admin e aceita até 10 PDFs de 25 MB cada; Multer grava os arquivos antes da consulta do compromisso e não há limpeza explícita em todos os retornos de erro.
- DELETE de anexo remove primeiro o registro e tenta apagar o arquivo físico; erro de unlink é ignorado.
- DELETE de compromisso remove o registro e não executa limpeza explícita de arquivos físicos associados neste handler.
- Criação do compromisso e emissão de notificações são gravações separadas; falha na segunda etapa pode responder erro embora o compromisso já exista.

**/api/critical-pendings**
- É um recurso distinto da tabela commitments: endpoint GET somente leitura que retorna todos os registros de `critical_pendings`.
- O frontend usa esse recurso em paralelo com compromissos; a reconstrução não deve fundir as duas entidades sem mapear suas origens, regras e finalidade.

### 39.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-055 | Formalizar escopo de visibilidade de OS por técnico: responsável da OS, atribuição de item, equipe ou combinação | P0 | Runtime isolado: GET de detalhe de OS cross-assignee retornou 403 neste cenário; política completa por responsável/equipe e demais endpoints permanece não exaustiva. |
| PEND-056 | Aplicar escopo de OS à busca de documentos se a política for por atribuição/equipe | P1 | Busca por título sem filtro de OS visível observado |
| PEND-057 | Reduzir consultas do dashboard ao conjunto de dados autorizado no SQL/serviço, em vez de carregar tabelas inteiras | P1 | Carregamento amplo seguido de filtro em memória confirmado |
| PEND-058 | Tornar criação de compromisso e notificações atômica/idempotente | P1 | Gravações separadas observadas |
| PEND-059 | Limpar uploads de anexos de compromisso em falha/retorno antecipado e reconciliar órfãos | P1 | Upload pré-validação sem cleanup uniforme |
| PEND-060 | Definir retenção/remoção de anexos ao excluir compromisso e tornar DB/filesystem consistentes | P1 | Handler de exclusão não remove arquivo físico |
| PEND-061 | Fechar matriz de acesso por módulo, endpoint e recurso, incluindo testes negativos por papel | P0 | Gates estáticos identificados; testes de autorização não executados |

**Evidências de código:** `src/access-control.ts`; `src/server/permissions.ts`; `server.ts`; `src/server/routes/dashboard.ts`; `src/server/routes/search.ts`; `src/server/routes/commitments.ts`; `src/server/routes/critical_pendings.ts`.

**Limite desta análise:** não foram feitas consultas com contas de diferentes papéis, nem alterações em compromissos/anexos. A classificação de risco de escopo depende da política formal de acesso por OS e por proprietário, ainda pendente.



## 40. Auditoria aprofundada — cadastros mestres: clientes, embarcações, serviços e certificadoras

### 40.1 Clientes — 4 handlers

| Método/rota | Regra observada | Persistência e lacunas |
|---|---|---|
| GET / | Exige sessão; lista todos por nome | Sem paginação; sem filtro por carteira/proprietário |
| GET /list | Paginação e busca por nome, responsável, e-mail e CPF/CNPJ | Retorna registros completos; sem escopo por usuário |
| POST / | Exige permissão de cadastro; nome obrigatório; valida CPF/CNPJ quando informado | Procura duplicidade por nome em memória e retorna existente; não há garantia de unicidade concorrente no handler |
| PUT /:id | Exige permissão de cadastro; nome obrigatório; valida CPF/CNPJ | Atualiza campos; email, telefone, whatsapp, cnpjCpf e endereco são atribuídos com fallback null mesmo quando omitidos, podendo apagar valores em chamadas parciais |

A validação CPF/CNPJ usa dígitos verificadores. O handler normaliza documento removendo caracteres não numéricos. Não foi demonstrada unicidade de CPF/CNPJ no handler; a regra de duplicidade por nome é case-insensitive em consulta, mas não protegida por constraint/índice único no trecho de schema analisado.

### 40.2 Embarcações — 4 handlers

- GET / lista todas as embarcações; GET /list adiciona paginação, busca por nome/registro/cliente, filtro por status e cliente.
- POST / exige permissão de cadastro, mas não valida explicitamente nome, tipo, cliente, registro, valores monetários ou dimensões antes de inserir.
- PUT /:id aceita atualização parcial de diversos campos.
- Ao solicitar `status = concluida`, o handler verifica OS ativas, versões documentais revisadas/aprovadas e saldo dos recebíveis não cancelados; se houver pendência, responde 409.
- O cálculo de saldo usa `receivableBalance`, que soma somente pagamentos em que `ativo !== false`; pagamentos nulos/sem flag são considerados ativos. Regra confirmada em `src/server/financial-balance.ts`.
- A verificação de prontidão e o UPDATE final da embarcação não estão dentro da mesma transação/lock. Uma alteração financeira/documental concorrente entre verificação e gravação pode invalidar a condição de conclusão.
- Alguns campos dimensionais usam `data.campo.toString()` quando presentes; se o cliente enviar null explícito, o handler pode cair em 500. Valores numéricos negativos/inválidos não são rejeitados de forma uniforme no trecho.

### 40.3 Serviços — 4 handlers

- GET lista serviços por nome.
- POST exige nome e rejeita duplicidade encontrada por consulta em memória; valor padrão é convertido por `Math.max(0, Number(value) || 0)`.
- PUT atualiza nome, valor e ativo; DELETE é soft delete que apenas define `ativo = false`.
- Valores não numéricos acabam convertidos em zero; limites máximos, escala monetária e unicidade concorrente devem ser garantidos por schema/validação de domínio.
- O comportamento de DELETE preserva referências históricas e é apropriado para catálogo referenciado, mas o contrato deve chamar a operação de desativar, não excluir.

### 40.4 Certificadoras — 4 handlers

- GET lista todas por nome, inclusive potencialmente inativas.
- POST exige nome; se encontra nome igual após trim/lowercase, retorna o registro existente com HTTP 200; caso contrário insere.
- PUT atualiza os campos informados; não valida explicitamente nome não vazio, e-mail ou normalização.
- DELETE é soft delete via `ativo = false`.
- Duplicidade é verificada em memória, sem proteção atômica demonstrada; duas criações concorrentes podem passar pela verificação simultaneamente se o banco não tiver constraint equivalente.

### 40.5 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-062 | Definir constraints de unicidade e normalização para cliente (nome/documento), serviço e certificadora; resolver concorrência no banco | P1 | Verificações de duplicidade em memória observadas |
| PEND-063 | Corrigir semântica de PUT de cliente para não apagar campos omitidos e formalizar PUT vs PATCH | P1 | Fallback null em campos omitidos observado |
| PEND-064 | Validar payload de criação/edição de embarcação: campos obrigatórios, dimensões, valores, referências e limites; proibir status concluída no POST e edição direta de agregados derivados | P0 | Validação insuficiente no POST; criação pode aceitar status terminal sem pré-condições e PUT permite editar valores agregados |
| PEND-065 | Tornar conclusão da embarcação transacional e única, com revalidação/lock de OS, documentos, arquivos finais, remessas e recebíveis; definir rateio de recebível de proposta multi-embarcação | P0 | Checagem e UPDATE separados; helper e PUT têm pré-condições diferentes; recebível multi-embarcação fica vinculado somente à embarcação primária |
| PEND-066 | Padronizar schemas de entrada/saída, erros e soft delete dos cadastros mestres | P1 | Comportamentos divergentes entre quatro módulos observados |

**Evidências de código:** `src/server/routes/clients.ts`; `src/server/routes/vessels.ts`; `src/server/routes/services.ts`; `src/server/routes/certifiers.ts`; `src/db/schema.ts`.

**Limite desta análise:** nenhuma entidade mestre foi criada/alterada; nenhuma regra foi testada com dados reais. As conclusões são inspeção estática e precisam ser confirmadas com testes de contrato e concorrência em banco descartável.



## 41. Auditoria aprofundada — invariantes de prontidão, anexos e proveniência de arquivos

### 41.1 Regras centrais do domínio compartilhado

A leitura de `financial-balance.ts`, `delivery-workflow.ts` e `protocol-workflow.ts` confirma que há regras de domínio centralizadas, utilizadas por mais de uma rota:

- Pagamento é considerado ativo quando `ativo !== false`; valores nulos/ausentes são tratados como ativos.
- Saldo de recebível é `max(0, original - soma dos pagamentos ativos)`.
- Recebível fica pago quando o total ativo alcança o original dentro de EPSILON=0,009; parcial quando há valor recebido acima da tolerância; caso contrário pendente.
- Serviço é considerado concluído somente com status `concluido`; `allServicesCompleted` também exige que a OS tenha pelo menos um item.
- `assertServicesCompleted` impede avançar vistoria/documentação/protocolo enquanto existir item pendente ou enquanto a OS não possuir itens.
- Prontidão de OS avalia serviços, versões documentais, aprovação externa quando aplicável, arquivo final aprovado, remessa final comprovada e saldo financeiro.
- `reconcileOsReadiness` não conclui a OS: apenas alterna entre `aguardando_entrega` e `validacao_final` quando a OS já está em uma dessas etapas.
- `reconcileVesselCompletion` conclui a embarcação somente se todas as OS vinculadas estiverem concluídas/canceladas e não houver saldo em recebíveis não cancelados.

### 41.2 Máquina de estados e pontos de atenção

A regra de prontidão é mais rigorosa que um simples status de tela. O domínio diferencia:
1. Serviços executados.
2. Documentos com última versão revisada e aprovada tecnicamente.
3. Aprovação externa para documentos marcados como aplicáveis.
4. Arquivo final/carimbado preservado.
5. Tarefa de entrega e remessas com comprovante.
6. Recebíveis sem saldo em aberto.
7. Validação final administrativa e conclusão explícita da OS.

**Regra de serviço vazio:** `allServicesCompleted([])` retorna false. Portanto, uma OS sem itens de serviço não pode avançar pelos handlers que chamam `assertServicesCompleted`. Isso pode ser regra correta para o domínio, mas precisa ser aprovada e testada; não deve ser removida como “correção técnica” sem decisão de negócio.

**Regra de reconciliação:** `reconcileOsReadiness` calcula bloqueios e registra evento quando muda status, mas só aplica a mudança automática se o status atual já for `aguardando_entrega` ou `validacao_final`. Não substitui a ação administrativa de concluir OS. A reconstrução deve preservar separação entre prontidão calculada e decisão de conclusão.

### 41.3 Proveniência dos arquivos — lacuna entre upload e vínculo de domínio

- O endpoint genérico `POST /api/upload` grava arquivo em `uploads/` e retorna uma URL; não grava proprietário, entidade de destino, hash/checksum ou vínculo de negócio em tabela própria.
- O endpoint genérico `GET /api/upload/files/:filename` exige sessão, mas não valida módulo, OS, proposta, protocolo, responsável ou proprietário do arquivo.
- `isValidProtocolAttachment` considera válido um anexo se `arquivoUrl` começa com `/api/upload/files/` e existe nome não vazio. Não verifica se o arquivo existe, se foi enviado pelo usuário atual, se pertence à OS/protocolo ou se o MIME/size real coincide.
- `POST /api/protocols/:id/confirm-dispatch` valida canal, nome e URL do comprovante, mas não valida a proveniência do arquivo.
- `POST /api/protocols/:id/responses` usa a validação de prefixo acima antes de inserir anexos na resposta.
- `POST /api/protocols/:id/final-documents` valida documentoId, arquivoUrl e arquivoNome, mas não demonstra verificação de que o binário exista ou que foi anexado por um fluxo autorizado àquela OS.
- O versionamento de documento da OS recebe metadados e pdfUrl no body; o binário é enviado por outro endpoint, sem vínculo transacional forte entre upload e versão.

**Consequência:** uma URL com o prefixo esperado pode ser registrada como comprovante/anexo sem que o handler prove que o arquivo existe ou pertence ao recurso de negócio. A autenticação do download não equivale à autorização de acesso ao recurso documental.

### 41.4 E-mail e efeitos externos

- O envio de termo de protocolo usa PDF Base64 recebido no body e chama o serviço de e-mail.
- O evento de protocolo é inserido depois da tentativa de envio. Se o e-mail for enviado e a gravação do evento falhar, a API pode responder erro apesar do efeito externo já ter ocorrido.
- Uma repetição do pedido pode enviar o mesmo e-mail novamente; não há chave de idempotência visível no handler.
- A reconstrução deve usar outbox transacional, estado de entrega do e-mail, chave de idempotência, hash do anexo e reconciliação de tentativas.

### 41.5 Requisitos obrigatórios de armazenamento novo

- Criar entidade de arquivo com UUID, owner, finalidade, entidade vinculada, hash SHA-256, tamanho real, MIME detectado, nome original, nome físico, estado de processamento, autor, data e política de retenção.
- Upload deve iniciar em staging; somente após validação de tipo/tamanho/antivírus/hash e autorização pode ser vinculado ao agregado.
- O servidor deve verificar vínculo e ACL em cada download; não usar URL previsível como autorização.
- Separar arquivos temporários, documentos de OS, aceites assinados, comprovantes financeiros, anexos de protocolo e biblioteca.
- Adotar storage adapter para filesystem/S3-compatible, com metadados no PostgreSQL e reconciliação de objetos órfãos.
- Toda mutação que anexa arquivo a protocolo/OS/entrega deve validar o arquivo dentro da mesma operação de domínio e registrar evento.

### 41.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-067 | Implementar storage central com proveniência, proprietário, vínculo de negócio, hash, validação real de MIME/conteúdo, ACL por recurso, staging e reconciliação de órfãos para todo upload | P0 | Runtime isolado: download genérico cross-user retornou 200; wipe respondeu 500 por role restrita após remover arquivo sintético, reproduzindo falha de atomicidade. |
| PEND-068 | Proteger envio de e-mail com outbox, idempotência e trilha de entrega para impedir duplicidade em retry | P1 | Efeito externo precede evento persistido |
| PEND-069 | Formalizar se toda OS deve ter pelo menos um item de serviço e definir exceção administrativa auditada | P1 | Regra allServicesCompleted exige items.length > 0 |
| PEND-070 | Formalizar e testar máquina de estados de prontidão, entrega, validação final e conclusão com transições permitidas | P0 | Helper de prontidão identificado; runtime não testado |

**Evidências de código:** `src/server/financial-balance.ts`; `src/server/delivery-workflow.ts`; `src/server/protocol-workflow.ts`; `src/server/routes/uploads.ts`; `src/server/routes/protocols.ts`; `src/server/routes/service-orders.ts`.

**Limite desta análise:** não houve upload, download, envio de e-mail ou mutação de protocolo/OS. Os riscos de proveniência são inferidos diretamente dos validadores e handlers; nenhuma exploração foi executada.



## 42. Auditoria de segredos e configuração de deploy — achados redigidos

Foi executada uma varredura de somente leitura nos **196 arquivos rastreados pelo Git**; 174 arquivos de texto foram examinados. Arquivos .env, backups, uploads, dependências, builds e binários foram excluídos deliberadamente. Nenhum valor secreto foi reproduzido no relatório.

### 42.1 Achados confirmados por inspeção estática

| Arquivo/linha | Achado | Classificação |
|---|---|---|
| `compose.yaml:27` | DATABASE_URL contém usuário/senha literais no arquivo versionado | Segredo de conexão hardcoded; tratar como potencialmente comprometido |
| `compose.yaml:27` vs :8–10 | Host da URL aponta para serviço compose `postgres`, mas usuário, senha e nome de banco da URL não correspondem aos valores configurados para o serviço PostgreSQL | Inconsistência de configuração; pode impedir conexão, salvo se variáveis externas alterarem exatamente os valores do serviço |
| `src/components/DeployConfigView.tsx:24,39–40` | Template de deploy contém senha PostgreSQL, DATABASE_URL e JWT_SECRET literais | Credenciais de exemplo hardcoded no código de interface; confirmar se já foram utilizadas e rotacionar se sim |
| `server.ts:67` | Fallback `development-only-secret` para sessão | Aceitável somente fora de produção; manter bloqueio de produção e testar configuração |

A comparação de valores foi feita internamente sem imprimir credenciais: a URL do compose aponta para o serviço PostgreSQL, mas usuário, senha e banco diferem das variáveis do serviço. O arquivo `.env` real não foi aberto, portanto não é possível afirmar se valores externos corrigem essa diferença.

### 42.2 Falsos positivos separados

A busca também encontrou linhas de documentação que executam `openssl rand -hex 32`; são comandos para gerar segredos aleatórios, não credenciais fixas. Hashes Argon2 do seed e nomes de variáveis/handlers com palavras password/secret também não foram classificados como segredos em texto claro. Esses falsos positivos não foram registrados como exposição.

### 42.3 Resposta de segurança recomendada

- Remover credenciais literais de compose e templates de UI; usar variáveis obrigatórias e arquivos de segredo fora do Git.
- Se os valores já foram usados em qualquer ambiente compartilhado, rotacionar senhas PostgreSQL, JWT_SECRET e quaisquer credenciais derivadas; invalidar sessões/tokens e revisar logs.
- Corrigir DATABASE_URL do compose para derivar de POSTGRES_USER, POSTGRES_PASSWORD e POSTGRES_DB do mesmo ambiente, sem duplicar credenciais.
- O template DeployConfigView deve gerar arquivo com placeholders seguros ou exigir valores no momento da exportação; nunca mostrar uma senha estática reutilizável.
- Verificar histórico Git e artefatos publicados antes de considerar a remoção suficiente; segredo removido do HEAD pode permanecer em commits anteriores.
- Adicionar secret scanning no CI com bloqueio de commits contendo chaves/URLs credenciadas, além de rotação e procedimento de resposta.

### 42.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-071 | Remover/rotacionar credencial de DATABASE_URL versionada em compose.yaml e reconciliar URL com variáveis do serviço PostgreSQL | P0 | Literal não-placeholder e divergência de configuração confirmados; .env não inspecionado |
| PEND-072 | Remover senha PostgreSQL, DATABASE_URL e JWT_SECRET estáticos do template DeployConfigView; revisar uso/histórico e rotacionar se aplicável | P0 | Literais não-placeholder confirmados; uso real não verificado |

**Limite desta varredura:** foram examinados somente arquivos rastreados pelo Git, com exclusões explícitas. `.env` não foi inspecionado manualmente; dotenv o carregou automaticamente durante os testes unitários sem exibir valores. Não foram abertas credenciais de produção, arquivos de backup, histórico completo de commits ou gerenciadores de segredo. A presença de literal não prova que a credencial esteja ativa; prova que o valor foi versionado no código e deve ser tratado como potencialmente exposto.



## 43. Auditoria aprofundada — histórico de migrações e evolução do domínio

### 43.1 Inventário estático das migrações

- Diretório: `src/db/migrations`.
- Arquivos SQL: 38, numerados de `0000` a `0037`.
- Journal Drizzle `meta/_journal.json`: 32 entradas, da migração `0000_grey_nocturne` à `0037_client_responsavel`.
- Histórico local PostgreSQL previamente consultado: 39 linhas.
- Na comparação anterior de hashes, 22 arquivos SQL tinham correspondência no histórico local e 16 não tinham. Não presumir que os 16 estão pendentes nem que os 22 estão aplicados em produção; a divergência precisa de reconciliação por ambiente.
- A varredura textual das 38 migrações encontrou criação/alteração progressiva de tabelas, índices, constraints e backfills. Contagens lexicais não substituem análise semântica nem estado físico do banco.

### 43.2 Marcos de evolução confirmados

| Migração | Mudança de domínio observada | Implicação para reconstrução |
|---|---|---|
| 0000 | Base inicial: usuários, clientes, embarcações, propostas, tarefas, protocolos, pendências e financeiro básico | Não representa o schema atual completo |
| 0002 | Cria OS, itens, agenda, documentos, versões, submissões/respostas externas, entregas, eventos e notificações | Introduz workflow operacional |
| 0003 | Aceite de proposta, entrega de proposta, contas a receber, pagamentos e recibos | Liga venda, recebimento e operação |
| 0005–0014 | Compromissos, destinatários, anexos e vínculo de notificações | Expande colaboração e alertas |
| 0015–0020 | Catálogo de serviços, descontos, campos de entrega, versão PDF, número comercial da OS, comentários e agenda por item | Evolução do orçamento e execução |
| 0021–0022 | Refatoração financeira, anexos, histórico de status, categorias, fornecedores e contas a pagar | Financeiro passa a ter livro de lançamentos e despesas |
| 0023 | Biblioteca documental com pastas, arquivos e auditoria, incluindo índices por owner | Introduz armazenamento documental separado |
| 0024 | Campo de expiração de reset de senha | Suporte parcial a senha temporária |
| 0025–0031 | Workflow integrado de protocolos, remessas, respostas, anexos, eventos e normalização de pagamentos | Consolida análise externa e conciliação |
| 0032 | Arquivos finais aprovados, remessas de entrega, documentos por remessa e validação final da OS; backfill de entregas antigas | Introduz comprovação granular de entrega |
| 0033 | Backfill de atribuição de papel de entregador para uma conta selecionada por e-mail literal | Migração contém dependência de identidade específica; substituir por mapeamento explícito/parametrizado |
| 0034 | Remove índice UNIQUE por protocolo/documento e cria índice não único para permitir arquivos suplementares | A duplicidade deixa de ser impedida pelo banco; a regra precisa de idempotência/validação no domínio |
| 0035 | Preferência de tema do usuário | Preferência de interface persistida |
| 0036 | Treze índices para paginação/filtros de financeiro, cadastros, OS, protocolos, notificações e biblioteca | Otimização de leitura; medir plano de execução após reconstrução |
| 0037 | Campo responsável em clientes | Evolução cadastral final do conjunto atual |

### 43.3 Backfills e operações que exigem cautela

- `0026_backfill_integrated_protocol_history.sql` insere e atualiza registros para converter histórico legado ao modelo integrado de protocolo. Deve ser revisada contra a base real antes de qualquer nova execução.
- `0030_reconcile_new_unlinked_income.sql` insere e atualiza lançamentos para reconciliar receitas sem vínculo. É transformação de dados financeiros, não mera alteração de schema.
- `0032_delivery_final_validation.sql` cria estruturas de remessa/validação, transforma entregas antigas em remessas históricas indefinidas e altera status legados; também atualiza cargo/permissão de uma conta identificada por e-mail literal. Não reexecutar como script avulso.
- `0034_delivery_supplemental_documents.sql` remove a constraint de unicidade anterior em arquivos finais aprovados. O handler principal verifica duplicidade por consulta, mas a checagem e inserção não possuem lock/constraint equivalente; chamadas concorrentes podem gravar duplicatas.
- As migrações de pagamentos `0027` a `0030` alteram vínculos e status; qualquer reprocessamento deve ser feito com snapshot, validação de totais e plano de reversão.

### 43.4 Ferramentas de migração e proteção de ambiente

- `src/db/migrate.ts` chama o migrator Drizzle diretamente com `./src/db/migrations`; não contém confirmação explícita de ambiente, aprovação, backup validado ou verificação de hashes antes de aplicar.
- `src/db/drizzle.config.ts` carrega dotenv; se DATABASE_URL não existir, usa SQL_HOST/SQL_USER/SQL_PASSWORD/SQL_DB_NAME com fallback local (inclusive usuário/senha padrão postgres).
- O uso de fallback pode direcionar uma operação de migração ao banco errado se variáveis estiverem incompletas. A configuração de produção deve falhar fechada sem DATABASE_URL explícita.
- A auditoria não executou `migrate.ts`, Drizzle Kit, seeds nem scripts de migração. Nenhum banco foi alterado.

### 43.5 Requisitos para a reconstrução

1. Manter migrations imutáveis, sequenciais, checksum e tabela de histórico por ambiente.
2. Separar migrations de schema, backfills de dados e correções operacionais; cada backfill deve ser idempotente, auditável e possuir reconciliação de contagens/totais.
3. Aplicar constraints no banco para invariantes críticas, sem depender exclusivamente de verificações em memória.
4. Exigir ambiente explicitamente identificado, conexão validada, backup restaurável e janela de manutenção antes de migração de produção.
5. Bloquear aplicação quando journal, checksums e histórico divergirem; nunca tentar “corrigir” divergência executando migrações por tentativa.
6. Criar processo de expand/contract para mudanças compatíveis e estratégia de rollback/forward-fix documentada.
7. Remover da migração dependência de e-mail literal para atribuir papéis; usar identificador de configuração ou passo administrativo auditado.

### 43.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-073 | Reconciliar 38 SQL, 32 tags do journal e 39 linhas históricas por ambiente; validar checksums e semântica antes de qualquer migrate | P0 | Matriz estática 38/38 confirma 0005–0010 sem tag, snapshot único, 0009 e 0031 com colunas ausentes do schema Drizzle e financial_status_history fora do schema; 39 linhas/22 hashes correspondentes/16 divergentes seguem evidência READ ONLY anterior, sem reconsulta de banco operacional |
| PEND-074 | Remover backfill de papel dependente de e-mail literal e substituir por atribuição parametrizada/auditada | P1 | Dependência fixa observada em 0032 |
| PEND-075 | Criar gate de migration: ambiente explícito, checksum, backup restaurável, aprovação e bloqueio de fallback | P0 | Produto original permanece sem gate; cópia descartável tem createApp/import guard, DB fail-closed e teste em PostgreSQL efêmero, mas não foi integrada ao produto nem autoriza migrations em bancos existentes |
| PEND-076 | Reintroduzir garantia atômica de unicidade/idempotência para arquivos finais suplementares após remoção do índice UNIQUE | P1 | Índice removido em 0034; handler sem lock equivalente |

**Evidências:** `src/db/migrations/0000–0037`; `src/db/migrations/meta/_journal.json`; `src/db/migrate.ts`; `src/db/drizzle.config.ts`; catálogo PostgreSQL local consultado anteriormente em READ ONLY.

**Limite desta análise:** não foi aberta a base remota/produção, não foram consultados dados financeiros individuais e nenhuma migração foi executada. A comparação de hashes citada é do banco local observado anteriormente, não uma certificação do estado de produção.



## 44. Auditoria aprofundada — tarefas, agenda, uploads e ciclo de vida de usuários

### 44.1 Tarefas e agenda da equipe

| Método/rota | Comportamento observado | Lacuna |
|---|---|---|
| GET /api/tasks/agenda | Lê OS, itens, usuários, embarcações e clientes; monta agenda a partir de itens com responsável e data/hora válidas; filtra período, status, texto e employeeId; pagina em memória | Não há verificação de que employeeId pertence ao próprio usuário ou de que o papel pode consultar a agenda de terceiros |
| GET /api/tasks/ | Lista todas as tarefas e embarcações; serializa resultado | Sem paginação, filtro por responsável ou escopo por usuário |
| POST /api/tasks/ | Exige EXECUTAR_VISTORIA; insere dados enviados no body | Não valida campos obrigatórios, status permitido, datas, vínculo embarcação/cliente, responsável ou referência de arquivo |
| PUT /api/tasks/:id | Exige EXECUTAR_VISTORIA; atualiza status, responsável, cargo, certificadora, prazo, arquivo e histórico de notas | Não valida status contra enum; não verifica responsável/escopo do recurso antes da mutação |

A agenda operacional não é derivada diretamente da tabela tasks: ela é construída a partir de `service_order_items` com `dataAgendada`, `horarioAgendado` e `tecnicoResponsavelId`. Portanto, existem dois conceitos distintos: tarefas gerais e agenda de execução dos itens de OS. Não fundir esses agregados na reconstrução sem preservar suas regras e telas.

A lista de status aceita no filtro da agenda é `pendente`, `em_execucao`, `concluido` e `cancelada`; a rota PUT de tarefas não aplica essa mesma validação. A reconstrução deve compartilhar o mesmo schema/enum no servidor e na UI.

### 44.2 Uploads genéricos

- POST /api/upload exige sessão, aceita um arquivo de até 25 MB e allowlist de extensão PDF, DOC/DOCX, XLS/XLSX, DWG/DXF, imagens, EML e MSG.
- O nome físico é gerado com timestamp, número aleatório e nome original sanitizado; o arquivo é salvo em `uploads/`.
- A validação é por extensão do nome original; não foi identificado sniffing de MIME/conteúdo, verificação de malware, quota por usuário, limite total por conta ou metadados persistidos em tabela própria.
- GET /api/upload/files/:filename exige sessão e protege traversal com basename/path.resolve, mas não verifica ACL de recurso ou proprietário. Qualquer usuário autenticado que conheça o nome pode obter o arquivo.
- Os handlers que usam a URL de upload não provam que o arquivo pertence à entidade à qual está sendo vinculado; ver seção 41.

### 44.3 Ciclo de vida e auditoria de usuários

- POST /api/users cria usuário e depois grava evento em `document_library_audit`; são duas gravações separadas.
- PUT /api/users/:id atualiza dados/permissões e depois grava auditoria de mudança de módulos, também em operação separada.
- POST /api/users/:id/reset-password grava novo hash e expiração de 24 horas, depois grava auditoria e retorna senha temporária.
- Se a gravação de auditoria falhar após a alteração de usuário/senha, a operação principal já pode estar persistida enquanto a API retorna 500.
- Reset de senha e alteração administrativa não revogam explicitamente as sessões existentes do usuário-alvo.
- O endpoint PUT /api/auth/me permite alteração de senha sem confirmação da senha atual e sem política explícita de comprimento/complexidade no handler.
- Login retorna 403 para conta inativa e 401 para credencial inválida/expiração de reset; isso pode revelar existência/estado de conta a um solicitante não autenticado.
- A rota GET /api/users tem uma resposta reduzida para não-admin, mas a montagem do módulo settings é admin-only; pela política atual, esse ramo não-admin não é alcançável por essa rota.

### 44.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-077 | Definir e aplicar política de consulta de agenda por usuário/equipe; validar employeeId e escopo no servidor | P0 | Filtro aceita employeeId arbitrário; regra de negócio pendente |
| PEND-078 | Validar tarefas com schema compartilhado e máquina de estados única no POST/PUT/UI | P1 | POST sem validação e PUT sem enum observado |
| PEND-079 | Tornar criação/edição/reset de usuário e auditoria atômicos; impedir resposta 500 após mutação já confirmada | P0 | Gravações separadas observadas |
| PEND-080 | Revogar sessões ativas após reset/alteração de senha e mudanças de privilégio | P0 | Nenhuma revogação explícita nos handlers lidos |
| PEND-081 | Exigir reautenticação e política de senha na alteração pelo próprio usuário | P1 | Ausência de senha atual/validação de complexidade observada |
| PEND-082 | Fortalecer uploads com MIME real, inspeção de conteúdo, quota, antivírus e ACL de arquivo | P0 | Allowlist de extensão e autenticação simples observadas |

**Evidências de código:** `src/server/routes/tasks.ts`; `src/server/routes/uploads.ts`; `src/server/routes/auth.ts`; `src/server/routes/users.ts`; `src/server/team-agenda.ts`.

**Limite desta análise:** não foram criadas tarefas, alteradas agendas, enviadas mensagens, carregados arquivos, resetadas senhas ou consultadas contas de usuários. As conclusões são estáticas.



## 45. Auditoria aprofundada — ciclo externo de protocolos e certificadoras

### 45.1 Estados e comandos de protocolo

O módulo não permite alteração arbitrária do status por PUT /:id: responde 405 e exige registrar envio/resposta. O estado é derivado do histórico de remessas e respostas, o que é uma decisão arquitetural positiva a preservar.

| Comando | Pré-condições | Efeitos observados |
|---|---|---|
| POST /api/protocols | Se externo, exige OS e ao menos um documento; cada documento deve pertencer à OS, e versão selecionada precisa estar revisada/aprovada | Cria protocolo em rascunho, remessa inicial, documentos da remessa e evento |
| POST /:id/confirm-dispatch | Protocolo em rascunho, OS com serviços concluídos, canal portal/presencial/correio; correio exige rastreio; comprovante obrigatório | Atualiza remessa, protocolo e OS; documentos passam a em análise externa; cria evento |
| POST /:id/responses | Tipo aprovado/aprovado_com_observacoes/exigencia; anexos e documentos selecionados; protocolo aguardando análise ou correção enviada | Cria resposta, vínculos, anexos e atualiza documentos, protocolo, OS e eventos |
| POST /:id/resend | Exigência aberta/correção em elaboração; documentos da OS marcados para análise externa e versão revisada/aprovada | Cria remessa de correção com novo ciclo, atualiza documentos/protocolo/OS e eventos |
| POST /:id/final-documents | Protocolo aprovado; OS com serviços concluídos; documento pertence à OS e status aprovado; arquivo final ainda não cadastrado | Preserva arquivo final, cria evento, cria/atualiza tarefa de entrega e reconcilia prontidão da OS |
| POST /:id/final-documents/supplemental | Admin; protocolo aprovado; documento aprovado pertence à OS | Acrescenta arquivo suplementar, reabre entrega, volta OS para aguardando_entrega, cria eventos/notificação |
| POST /:id/send-email | Protocolo existente, e-mail sintaticamente válido e PDF Base64 não vazio | Envia e-mail externo e depois grava evento de sucesso/falha |

### 45.2 Regras positivas confirmadas

- Numeração de protocolo é protegida por advisory lock transacional por ano.
- A resposta externa precisa apontar documentos pertencentes à remessa/ciclo atual; não aceita documento arbitrário fora da remessa.
- A aprovação só leva o protocolo ao estado aprovado quando os resultados mais recentes dos documentos do histórico satisfazem a regra central `deriveProtocolStatus`.
- Exigência muda protocolo para `exigencia_recebida` e OS para `exigencia_externa`.
- Reenvio exige serviços concluídos e versões corrigidas revisadas/aprovadas tecnicamente.
- A anexação de arquivos finais ocorre após aprovação externa e cria tarefa de entrega; a entrega só se torna concluída com remessa final e comprovante.
- A rota PUT de status retorna 405, evitando que a UI force status fora da máquina de estados.

### 45.3 Lacunas e inconsistências

1. `send-email` aceita `destinatarioEmail` informado pelo cliente da API; valida apenas formato, não compara com e-mail do cliente/proprietário nem exige autorização especial para destinatário externo alternativo. Um usuário com permissão de protocolo pode direcionar o termo a endereço diferente do cadastrado. A política de destinatário precisa ser aprovada e aplicada no servidor.
2. `send-email` recebe `pdfBase64` no body, verifica apenas que não está vazio e converte para Buffer. Não valida assinatura/magic bytes de PDF, tamanho máximo específico ou hash do documento enviado.
3. O envio externo ocorre antes da gravação do evento. Uma falha de banco depois do envio pode responder 500, e a repetição pode duplicar o e-mail.
4. `resend` aceita `canal` do body sem aplicar o mesmo enum validado em `confirm-dispatch`; também não exige rastreio quando o canal é correio. A máquina de estados pode receber canal inválido ou correção postal sem referência.
5. `responses` grava resposta e eventos em transação, mas não possui chave de idempotência do comando; retries antes de a resposta mudar o estado geral podem duplicar histórico.
6. A anexação final comum verifica existência prévia por consulta, mas a migração 0034 removeu a UNIQUE anterior. Sem lock por protocolo/documento, duas requisições concorrentes podem passar pela consulta e inserir duplicatas.
7. A rota suplementar é admin-only e preserva histórico, mas reabre entrega mesmo se já houver uma entrega em curso; a política para reabertura e notificação precisa ser explicitada.

### 45.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-083 | Restringir destinatário de e-mail do protocolo ao contato autorizado ou exigir permissão especial e auditoria de exceção | P0 | Destinatário alternativo aceito por body observado |
| PEND-084 | Validar conteúdo real, tamanho e hash do PDF enviado por e-mail | P1 | Validação atual verifica somente Base64 não vazio |
| PEND-085 | Validar canal e referência externa no reenvio de correção com a mesma política de confirmação inicial | P1 | Enum/rastreio não aplicados em resend |
| PEND-086 | Implementar idempotência para resposta externa, reenvio e envio de termo; normalizar estados legados de protocolo para um vocabulário canônico validado | P1 | Chave de idempotência não identificada; default em_trânsito diverge da union/label em-trânsito e seed importa status sem normalização |
| PEND-087 | Serializar anexação de arquivo final por protocolo/documento após remoção da constraint UNIQUE | P0 | Consulta prévia sem lock/constraint confirmada |

**Evidências de código:** `src/server/routes/protocols.ts`; `src/server/protocol-workflow.ts`; `src/db/migrations/0034_delivery_supplemental_documents.sql`.

**Limite desta análise:** nenhum protocolo foi enviado, respondido, reenviado, anexado ou comunicado por e-mail. As regras e riscos são derivados de leitura estática.



## 46. Auditoria aprofundada — autorização e XSS no relatório da OS

### 46.1 Vazamento por rota de relatório

- GET /api/service-orders/:id possui verificação de atribuição: admin/financeiro ou usuário associado a item, responsável técnico da OS ou responsável da entrega.
- GET /api/service-orders/:id/relatorio exige apenas sessão. Não repete a verificação de atribuição nem chama uma política de autorização de recurso.
- O relatório carrega todos os itens, todos os usuários, documentos/versões, protocolos, remessas, embarcação e cliente da OS.
- Portanto, o endpoint de relatório não herda a proteção do detalhe: conhecer o ID de uma OS pode permitir que usuário autenticado com acesso ao módulo consulte o dossiê completo sem estar atribuído.
- GET /api/service-orders/pending-actions também exige apenas sessão e percorre todas as OS/documentos para compor listas globais, sem filtro por atribuição/papel.
- GET /api/service-orders/ e /list usam critérios de visibilidade diferentes: a rota principal considera item atribuído ou entrega atribuída; /list considera apenas item atribuído; o detalhe considera item, responsável da OS ou entrega. A mesma identidade pode ver uma OS no detalhe, mas não na listagem, e o relatório pode ignorar todos esses limites.

### 46.2 XSS armazenado no relatório HTML

O handler de relatório monta HTML por template string e injeta valores vindos do banco sem escape contextual. Campos interpolados incluem número/status da OS, embarcação, cliente, tipo/registro/certificadora, descrição de serviço, nome de técnico, URLs e nomes de anexos, títulos/status de documentos, dados de protocolo e informações de remessas/recebedores.

O campo `relatorioUrl` de item também é inserido diretamente em atributo `href`; outros links usam URLs persistidas de comprovantes. O endpoint não aplica allowlist de esquema/host para URLs. Assim, valores armazenados por operações administrativas/operacionais podem ser interpretados como markup/atributos HTML quando o relatório é aberto. A análise confirma o sink sem escape; não foi executada exploração nem inserido payload.

### 46.3 Impacto

- Acesso indevido ao dossiê técnico/comercial de OS de outra equipe.
- Exposição de nomes de clientes, embarcações, protocolos, técnicos e anexos.
- Possível XSS armazenado no contexto autenticado de quem abre o relatório, com risco de ações indevidas em nome do usuário.
- A rota de relatório abre em navegador externo, aumentando a probabilidade de compartilhamento de URL sem compreender que a sessão autenticada autoriza a leitura.

### 46.4 Correções obrigatórias

1. Centralizar `canReadServiceOrder(user, order)` e usá-la em lista, listagem paginada, pending-actions, detalhe, relatório, busca e anexos.
2. Não duplicar regras de visibilidade em cada handler; aplicar filtros de escopo na consulta SQL e validar novamente o recurso por ID.
3. Para relatório HTML, usar template engine com escaping automático ou função de escape contextual para todo texto; atributos URL devem passar por allowlist de esquemas `https:` e rotas internas autorizadas.
4. Definir política para técnicos: acesso ao item próprio apenas, dossiê integral da OS ou subconjunto documental; ocultar dados financeiros e contatos quando não necessários.
5. Proteger links de download com autorização de recurso, não apenas sessão.
6. Adicionar testes de segurança: usuário não atribuído recebe 403/404 em detalhe, relatório, pending-actions, busca e download; payloads HTML/atributos são exibidos como texto inerte.

### 46.5 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-088 | Aplicar autorização por atribuição/ACL em GET /:id/relatorio antes de carregar ou retornar dados | P0 | Ausência de verificação no handler observada |
| PEND-089 | Eliminar XSS armazenado no relatório com escaping contextual e allowlist de URLs | P0 | Interpolação de dados dinâmicos sem escape observada |
| PEND-090 | Aplicar filtro de visibilidade em /pending-actions e impedir enumeração de OS não atribuídas | P0 | Consulta global sem escopo observada |
| PEND-091 | Unificar política de visibilidade entre /, /list, /:id, /relatorio, dashboard, busca e anexos; filtrar relações por atribuição individual e aplicar gates equivalentes desktop/mobile para financeiro, embarcações e entregas | P0 | Critérios diferentes entre endpoints; resumo agrega itens/documentos/agenda de terceiros por OS visível; gráfico financeiro desktop sem gate local; tabela/frota sem gate vessels; mobile exibe entregas sem executar_entregas/responsável e fallback financeiro pode contornar módulo |
| PEND-092 | Definir campos do dossiê visíveis a técnico atribuído a apenas um item, incluindo contatos, protocolos e situação financeira | P1 | Detalhe filtra itens, mas retorna demais relações integralmente |
| PEND-093 | Tornar atualização de item, transição automática da OS, eventos e notificações atômicos/idempotentes | P1 | Sequência de gravações separadas observada |

**Evidências de código:** `src/server/routes/service-orders.ts` (GET /, /pending-actions, /list, /:id e /:id/relatorio; PUT /items/:itemId); `src/server/routes/uploads.ts`.

**Limite desta análise:** não foi aberto relatório com dados reais, não houve teste de acesso com outro usuário e nenhum payload XSS foi executado. O risco foi identificado estaticamente nos pontos de leitura e interpolação.



## 47. Auditoria aprofundada — transições de OS, revisão técnica e rotas legadas

### 47.1 Revisão e aprovação documental não têm a mesma barreira

- POST /documents/:id/review exige permissão REVISAR_DOCUMENTOS e chama `assertServicesCompleted`; localiza a última versão, marca revisão e altera estado do documento/OS.
- POST /documents/:id/approve exige APROVAR_TECNICAMENTE, mas não verifica `situacaoRevisao === "revisado"`, não exige que a versão tenha passado pela etapa de revisão e não chama `assertServicesCompleted`.
- A aprovação técnica atualiza diretamente a última versão para aprovado e documento para aguardando_envio; também move a OS para aguardando_envio_externo ou exigencia_externa.
- Assim, a API permite pular a revisão interna e aprovar tecnicamente uma versão ainda não revisada. O controle de tela não é uma barreira de segurança suficiente.
- Revisão, aprovação, status da OS, evento e notificações são gravações separadas, sem transação única; falha intermediária pode deixar estados divergentes.

### 47.2 Vistoria sem validação explícita de estado anterior

POST /:id/vistoria:
- Com `concluirVistoria=false`, grava `vistoria_em_execucao` sem verificar se a OS está em estado permitido.
- Com `concluirVistoria=true`, verifica serviços concluídos, mas não restringe a transição a `vistoria_em_execucao` ou outro estado formalmente autorizado.
- `isConcluding` é calculado como `data.concluirVistoria && prevStatus !== "vistoria_em_execucao"`; portanto, a condição não significa “estava em vistoria e concluiu”. Ela pode considerar conclusão a partir de estados não previstos.
- A OS é atualizada antes de eventos, notificações e criação automática de documentos, fora de uma transação única.
- A reconstrução precisa definir transições permitidas e impedir reabertura involuntária de OS concluída/cancelada.

### 47.3 Entrega — distinção entre fluxo atual e legado

**Fluxo atual confirmado na UI:**
- O modal de entrega envia o comprovante para /api/upload.
- Em seguida inicia a tarefa em /:id/delivery/start e registra a remessa em /:id/delivery/dispatches.
- A UI informa explicitamente que, após uma remessa parcial, a tarefa sai da fila e só será reaberta quando um administrador anexar documento final suplementar. O estado `aguardando_reativacao` não é bug isolado: representa a política atual de pausa até novo arquivo suplementar.
- `delivery-workflow.test.ts` confirma que `aguardando_reativacao` não é estado acionável pelo entregador.

**Rotas legadas:**
- POST /:id/deliver retorna 410 Gone; a UI ainda mantém callback `onDeliver`, mas o formulário atual de entrega usa diretamente as rotas novas.
- POST /:id/submit-external e /:id/external-response retornam 410 Gone; o código legado permanece abaixo do return e não é executado.
- POST /:id/print-confirm permanece ativo, sem chamada literal encontrada na UI. Pode criar/atualizar entrega com status `impresso` sem validar arquivos finais ou estado anterior. Esse status não integra os estados acionáveis da fila de entrega.
- A UI passa `onComplete` para ServiceOrderDetailView, mas não foi encontrada chamada desse callback no componente; o handler App.tsx permanece sem uso visível.

### 47.4 Duas rotas de conclusão com garantias diferentes

**POST /:id/final-review**
- Admin-only.
- Executa transação; verifica OS, serviços concluídos, status `validacao_final` e bloqueios; ao aprovar, conclui OS e entrega, registra `os_finalization_reviews`, evento e reconcilia conclusão da embarcação.
- É o caminho conectado ao botão “Aprovar e concluir OS” na UI.
- A decisão “devolver” retorna 409 imediatamente e o restante do ramo de devolução é inalcançável; a UI atual só oferece aprovação.

**POST /:id/complete**
- Admin-only, mas fora de transação.
- Verifica status e bloqueios antes do UPDATE, conclui a OS e grava evento/notificações em chamadas separadas.
- Não atualiza entrega para concluída, não cria registro `os_finalization_reviews` e não chama `reconcileVesselCompletion`.
- A rota permite uma conclusão por API sem o registro de validação final que o fluxo atual exige. Mesmo sem botão visível atual, continua exposta e pode ser chamada diretamente.

### 47.5 Cancelamento e edição de itens

- POST /:id/cancel exige FINANCEIRO_ADMINISTRACAO, mas não exige motivo e não valida estado anterior; altera somente status da OS, depois registra evento/notificação. Não define cancelamento de entrega, protocolo, recebíveis, pagamentos, documentos ou tarefas vinculadas.
- PUT /items/:itemId permite ao responsável atualizar status entre pendente/em_execucao/concluido; permite voltar a pendente, inclusive sem regra explícita para OS concluída/cancelada. A atualização do item, transição automática da OS, eventos e notificações ocorre fora de transação.
- A agenda por item valida formato de data e intervalos de 30 minutos e é admin-only; atualiza item, OS, evento e notificações em chamadas separadas.

### 47.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-094 | Exigir revisão interna concluída antes da aprovação técnica e validar a versão/estado na API | P0 | Rota approve não verifica situaçãoRevisao |
| PEND-095 | Tornar revisão/aprovação, transição da OS, eventos e notificações uma operação transacional | P0 | Gravações separadas observadas |
| PEND-096 | Restringir vistoria às transições permitidas e impedir reabertura de OS concluída/cancelada por chamada direta | P0 | Ausência de validação de estado anterior observada |
| PEND-097 | Desativar /complete legado ou delegar integralmente ao fluxo final-review, preservando auditoria e reconciliação de embarcação/entrega | P0 | Rota ativa com garantias inferiores |
| PEND-098 | Desativar /print-confirm legado ou integrá-lo à máquina atual; impedir estado impresso sem pré-condições | P1 | Rota ativa sem uso de UI encontrado |
| PEND-099 | Formalizar cancelamento de OS: motivo obrigatório, estados permitidos e política de cascata/estorno/encerramento de tarefas | P0 | Handler muda apenas status da OS |
| PEND-100 | Impedir alteração de itens em OS concluída/cancelada e serializar atualização + transição automática | P0 | PUT de item não valida status da OS e grava em etapas separadas |
| PEND-101 | Remover callbacks/handlers mortos de rotas 410 e documentar migração definitiva para Protocolos & Entregas | P2 | Callbacks antigos persistem na interface/props |

**Evidências de código:** `src/server/routes/service-orders.ts`; `src/components/ServiceOrderDetailView.tsx`; `src/App.tsx`; `src/server/delivery-workflow.ts`; `src/server/delivery-workflow.test.ts`.

**Limite desta análise:** nenhum estado de OS/documento/entrega foi alterado e nenhum endpoint foi chamado. O fluxo parcial foi confirmado pela UI e pelo teste existente, não inferido como defeito.



## 48. Verificação controlada — suíte unitária existente

### 48.1 Execução realizada

Após inspecionar o script `npm test` e os oito arquivos de teste, foi executada somente a suíte declarada no package.json:

```text
npm test
node --import tsx --test [8 arquivos .test.ts]
```

<badge color="success">22 aprovados · 0 falhas</badge>

| Arquivo | Casos |
|---|---:|
| `src/access-control.test.ts` | 2 |
| `src/server/delivery-workflow.test.ts` | 2 |
| `src/server/financial-balance.test.ts` | 2 |
| `src/server/mailer.test.ts` | 4 |
| `src/server/protocol-workflow.test.ts` | 4 |
| `src/server/team-agenda.test.ts` | 4 |
| `src/theme.test.ts` | 2 |
| `src/utils/input-formatters.test.ts` | 2 |
| **Total** | **22** |

Resultado do processo: 22 testes, 22 pass, 0 fail, 0 skipped, duração informada de aproximadamente 2,37 s.

### 48.2 Escopo e efeito colateral ambiental

- Os testes exercitam funções auxiliares puras de permissão, agenda, saldo financeiro, workflow de entrega/protocolo, SMTP, tema e formatação monetária.
- Não iniciaram servidor, não conectaram ao PostgreSQL, não enviaram e-mail, não fizeram upload e não alteraram registros.
- O módulo de e-mail carregou dotenv automaticamente: a saída do runner informou que **7 variáveis** foram injetadas de `.env`. Os valores não foram exibidos, copiados para o relatório nem usados para enviar mensagens. Portanto, o arquivo não foi inspecionado manualmente, mas foi lido pelo carregador automático durante o processo de teste. Essa distinção corrige a descrição anterior de escopo.
- Não foram executados build, lint/TypeScript, testes de integração, testes de API, testes de navegador ou E2E.
- A execução de unit tests não certifica o comportamento de rotas, banco, filesystem, sessão ou integrações reais.

### 48.3 Lacuna entre teste e implementação

O teste chamado “external evidence must be an authenticated local upload” verifica somente que a URL começa com `/api/upload/files/` e que existe um nome de arquivo. Não autentica o upload, não verifica existência do arquivo, usuário proprietário, OS/protocolo de destino, MIME real ou conteúdo. O nome do teste afirma garantia mais forte do que a função implementa. O teste precisa ser reescrito junto com o serviço de proveniência descrito nas seções 41 e 44.

### 48.4 Cobertura ausente

Não há teste automatizado de:
- autorização por recurso/owner em biblioteca, OS, relatórios, anexos e busca;
- XSS no relatório HTML;
- contratos individuais dos 127 handlers;
- transações, concorrência, idempotência e rollback;
- aceite de proposta, geração de OS e recebíveis;
- pagamento de contas a pagar/receber em concorrência;
- workflow de revisão, aprovação, exigência, correção, entrega e cancelamento;
- backup/restore/wipe;
- integração frontend/backend, formulários, modais e estados de erro;
- migrações, reconciliação de schema e recuperação de falhas.

### 48.5 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-102 | Corrigir o teste de anexo externo para validar proveniência/autorização real, ou renomeá-lo para refletir a validação de prefixo atual | P0 | Divergência entre nome do teste e garantia da função confirmada |
| PEND-103 | Criar testes de contrato/API para os 127 handlers, cobrindo status HTTP, schemas, permissões e efeitos | P0 | Nenhum teste de rota identificado |
| PEND-104 | Criar testes de integração PostgreSQL em banco descartável para transações, constraints, concorrência e migrações | P0 | Nenhum teste de integração identificado |
| PEND-105 | Criar testes frontend/E2E isolados para jornadas completas e regressões visuais/acessibilidade | P1 | Nenhum teste E2E atual executado/identificado na suíte npm test |

**Evidência de execução:** saída real do comando `npm test` em 08/12/2026. A suíte passou integralmente, dentro do escopo unitário acima.



## 49. Inventário estrutural da interface — controles JSX e eventos

Foi feita uma varredura AST com TypeScript sobre `src/components/**/*.tsx` e `src/App.tsx`. O inventário encontrou 30 arquivos de componente com controles/eventos JSX.

### 49.1 Contagem consolidada

| Elemento/evento | Ocorrências |
|---|---:|
| Elementos `button` | 277 |
| Formulários `form` | 35 |
| Campos `input` | 139 |
| Campos `select` | 56 |
| Campos `textarea` | 17 |
| Eventos `onClick` | 256 |
| Eventos `onSubmit` | 36 |
| Eventos `onChange` | 177 |
| Eventos `onKeyDown` | 1 |
| Arquivos TSX com controles/eventos | 30 |

Os totais são ocorrências sintáticas, não ações únicas: um botão pode chamar callback compartilhado; um componente pode renderizar o mesmo controle em branches; um evento pode não chamar API diretamente.

### 49.2 Distribuição por componente

| Componente | Botões | Formulários | Campos (input/select/textarea) | onClick | onSubmit | onChange |
|---|---:|---:|---:|---:|---:|---:|
| CommitmentsView | 6 | 1 | 10 | 5 | 1 | 10 |
| CurrencyInput | 0 | 0 | 1 | 0 | 0 | 1 |
| Dashboard | 18 | 0 | 0 | 20 | 0 | 0 |
| DeployConfigView | 2 | 0 | 0 | 2 | 0 | 0 |
| FinancialView | 23 | 3 | 23 | 20 | 3 | 23 |
| GlobalDocumentSearch | 23 | 0 | 5 | 23 | 0 | 5 |
| Header | 7 | 0 | 1 | 7 | 0 | 1 |
| LoginView | 1 | 1 | 2 | 0 | 1 | 2 |
| MobileBottomNav | 1 | 0 | 0 | 1 | 0 | 0 |
| MobileExecutiveDashboard | 8 | 0 | 0 | 8 | 0 | 0 |
| MyTasks | 6 | 0 | 3 | 6 | 0 | 3 |
| NotificationsModal | 4 | 0 | 0 | 6 | 0 | 0 |
| PaginationControls | 2 | 0 | 1 | 2 | 0 | 1 |
| PaymentReceiptModal | 5 | 0 | 0 | 5 | 0 | 0 |
| PdfViewerModal | 1 | 0 | 0 | 2 | 0 | 0 |
| ProposalPdfTemplate | 3 | 0 | 1 | 3 | 0 | 1 |
| ProposalsList | 27 | 5 | 23 | 22 | 5 | 24 |
| ProtocolSlipModal | 11 | 1 | 3 | 10 | 1 | 3 |
| ProtocolsView | 12 | 6 | 26 | 11 | 6 | 11 |
| RegistrationsView | 14 | 3 | 14 | 11 | 3 | 14 |
| RenewalsView | 4 | 0 | 2 | 4 | 0 | 2 |
| RouteErrorBoundary | 1 | 0 | 0 | 1 | 0 | 0 |
| ServiceOrderDetailView | 29 | 6 | 32 | 22 | 7 | 12 |
| ServiceOrdersView | 6 | 0 | 2 | 7 | 0 | 1 |
| SettingsView | 22 | 4 | 33 | 20 | 4 | 33 |
| Sidebar | 4 | 0 | 0 | 5 | 0 | 0 |
| TeamView | 1 | 0 | 0 | 1 | 0 | 0 |
| UserProfileModal | 8 | 1 | 6 | 7 | 1 | 6 |
| VesselDetailModal | 21 | 3 | 15 | 18 | 3 | 15 |
| VesselsList | 7 | 1 | 9 | 7 | 1 | 9 |

### 49.3 Interpretação para a reconstrução

- O maior volume de interação está concentrado em OS/detalhe, propostas, financeiro, biblioteca documental, configurações, protocolos e embarcações.
- O inventário estrutural torna explícita a dimensão da interface, mas ainda não associa cada um dos 256 onClick e 36 onSubmit a uma ação de domínio, endpoint, permissão, persistência e teste.
- A tela de configurações contém 33 campos e 4 formulários, incluindo operações administrativas de alto impacto; cada operação deve ter confirmação contextual, autorização de servidor e trilha auditável.
- A tela de detalhe de OS contém 29 botões, 6 formulários e 32 campos; precisa ser dividida em subfluxos com estados e contratos explícitos para evitar que um modal esconda uma operação sem backend.
- Componentes de visualização, navegação e paginação também aparecem na contagem; nem todo evento é uma capacidade de negócio.

### 49.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-106 | Mapear individualmente cada controle interativo (256 onClick, 36 onSubmit e 177 onChange) para ação, endpoint, permissão, estado e persistência | P0 | Inventário AST concluído; rastreabilidade semântica ainda parcial |
| PEND-107 | Classificar cada controle como operacional, protótipo, navegação, apresentação ou legado e remover do TO-BE os que não representam função real | P1 | Contagem estrutural concluída; classificação por controle pendente |
| PEND-108 | Criar testes de componente para formulários, validação, loading, erro, cancelamento e atualização pós-resposta | P1 | Sem testes de componente identificados |

**Evidência:** análise AST estática dos arquivos TSX do frontend; nenhum clique, formulário ou evento foi acionado.



## 50. Auditoria aprofundada — ledger financeiro, estornos e bypass de contas a pagar

### 50.1 Resumo financeiro e cálculo de status não usam uma única fonte canônica

- GET /api/finance/summary calcula recebíveis usando `payments.ativo = true` e os helpers `paidAmount/receivableBalance`.
- Para contas a pagar, o mesmo endpoint soma `financial_entries` com `contaPagarId` e `tipo = despesa`, mas não exclui lançamentos com `isStorno = true`. O total de despesas, por outro lado, exclui estornos. Os dois indicadores podem divergir.
- GET /api/finance/status/:id usa `calculateFinancialStatus`, que soma `financial_entries` por embarcação/OS, sem filtrar `isStorno` nem usar `payments.ativo`. Portanto, pode divergir do saldo canônico de recebíveis e manter um pagamento estornado no total recebido.
- `updateOrderFinancialStatus` é declarado no utilitário, mas não foi encontrado consumidor no código; seu comentário menciona transação opcional, porém a função usa conexão global e atualiza apenas valor_recebido, sem persistir o status calculado.
- O dashboard e as rotas de recebíveis usam helpers diferentes do endpoint de status financeiro. A reconstrução deve ter um único serviço/consulta de ledger para todos os indicadores.

### 50.2 Bypass das regras de contas a pagar pelo CRUD financeiro genérico

As rotas específicas de contas a pagar validam saldo e criam lançamentos vinculados a `conta_pagar_id`. Entretanto:

- POST /api/finance aceita `contaPagarId` e insere lançamento diretamente; não chama a validação de saldo da rota /api/payables/:id/payments nem verifica se a conta está cancelada.
- PUT /api/finance/:id protege alterações de valor/tipo/natureza/estorno somente quando `existing.contaReceberId` está preenchido. Não aplica a mesma proteção quando `existing.contaPagarId` está preenchido.
- DELETE /api/finance/:id impede exclusão somente de lançamentos vinculados a recebíveis; lançamentos de contas a pagar podem ser apagados pelo administrador.
- Assim, as regras de saldo, cancelamento e trilha do módulo payables podem ser contornadas por operações genéricas do módulo financeiro. Um pagamento de fornecedor pode ser inserido acima do saldo, alterado ou removido sem passar pelo fluxo específico.

### 50.3 Estornos e integridade de auditoria

- POST /api/finance exige motivo e `originalPaymentId` quando `isStorno` é true, mas não verifica se o lançamento original existe, se pertence à mesma conta/embarcação, se já foi estornado ou se o valor do estorno respeita o saldo reversível.
- PUT /api/finance/:id permite definir `isStorno` e `stornoReason`, mas não aplica as mesmas validações de POST e não atualiza `originalPaymentId` no objeto de atualização.
- DELETE /api/finance/:id apaga definitivamente lançamento e anexos em transação, sem evento de auditoria contábil e sem lançamento reverso. Isso remove evidência do ledger e é inadequado para histórico financeiro auditável.
- Lançamentos vinculados a recebíveis são protegidos, mas contas a pagar e lançamentos avulsos não recebem a mesma proteção.

### 50.4 Notificações financeiras fora da transação

- POST /api/finance cria o lançamento e anexos dentro de transação.
- Dentro da transação chama `notifyFinancialUpdate`, que usa `db` global (não o objeto `tx`) para buscar o lançamento e inserir notificações.
- O helper captura qualquer erro e não o propaga.
- O handler marca `notificationSent = true` mesmo quando o helper falha silenciosamente.
- Consequência: a notificação pode ser gravada fora da transação e sobreviver a rollback do lançamento; ou pode falhar e o lançamento ficar marcado como notificado. O campo não comprova entrega.

### 50.5 CSV, recibos e anexos

- Exportação CSV exige FINANCEIRO_ADMINISTRACAO, mas `generateFinancialCSV` escapa aspas somente em observação; campos de nome/cliente/embarcação e outros valores não têm escape uniforme.
- Não há neutralização de valores iniciados por `=`, `+`, `-` ou `@`; abrir CSV em planilha pode interpretar conteúdo controlado como fórmula (CSV injection).
- Envio de recibo permite `destinatarioEmail` informado pelo chamador, sem exigir que corresponda ao e-mail cadastrado do cliente; a rota é restrita a financeiro admin, mas ainda precisa de política explícita e auditoria.
- O PDF Base64 do recibo não tem limite específico de tamanho nem validação de assinatura/conteúdo antes de ser enviado.

### 50.6 Correções obrigatórias

1. Toda mutação de conta a pagar deve passar pelo serviço de domínio de payables; CRUD genérico deve rejeitar `contaPagarId` e impedir PUT/DELETE de lançamentos vinculados.
2. Lançamentos contábeis devem ser imutáveis após confirmação; correção é estorno/reversão com vínculo ao original, motivo, usuário, data e chave de idempotência.
3. Estorno deve validar valor, conta, natureza, existência do original e ausência de estorno prévio; restrições críticas também devem existir no banco.
4. Saldo e status devem usar a mesma função canônica para dashboard, finance, payables, receivables e vessel readiness.
5. Notificações devem usar outbox transacional; marcar enviado somente após confirmação de entrega e manter tentativas/erro.
6. CSV deve escapar todos os campos e neutralizar fórmulas; recibos devem validar PDF e destinatário permitido.

### 50.7 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-109 | Bloquear POST/PUT/DELETE genérico sobre lançamentos com contaPagarId e forçar o serviço payables | P0 | Bypass por CRUD genérico confirmado |
| PEND-110 | Unificar cálculo de saldo/status para recebíveis, pagáveis, dashboard e endpoint /status | P0 | Fontes de cálculo divergentes observadas |
| PEND-111 | Tornar estorno imutável, vinculado ao original, validado e idempotente; impedir estorno duplicado | P0 | Validação parcial em POST e ausente em PUT |
| PEND-112 | Remover hard delete de lançamentos financeiros; substituir por reversão auditada | P0 | DELETE físico sem evento contábil observado |
| PEND-113 | Implementar outbox transacional e status de notificação fiel ao envio | P1 | Helper usa db global, captura erro e flag é marcada true |
| PEND-114 | Corrigir CSV: escape consistente, proteção contra formula injection e testes de exportação | P1 | Escape incompleto e sem neutralização de fórmulas |
| PEND-115 | Restringir destinatário de recibo ao contato autorizado ou registrar exceção aprovada | P1 | Destinatário alternativo vem do body |
| PEND-116 | Validar PDF e tamanho do recibo antes de enviar e-mail | P1 | Base64 não vazio é a única validação do payload |

**Evidências de código:** `src/server/routes/finance.ts`; `src/server/routes/payables.ts`; `src/server/routes/receivables.ts`; `src/utils/financial-utils.ts`; `src/server/financial-balance.ts`.

**Limite desta análise:** nenhuma baixa, estorno, exclusão, exportação CSV ou envio de recibo foi realizado. As inconsistências são identificadas no código e não foram reproduzidas contra dados reais.



## 51. Verificação controlada — TypeScript e build de produção isolado

### 51.1 TypeScript

Comando executado:

```text
npm run lint
# tsc --noEmit
```

<badge color="success">Aprovado</badge>

O processo terminou com código de saída 0 e sem diagnóstico TypeScript. Nenhum arquivo de saída foi gerado pelo comando.

### 51.2 Build isolado

Para não sobrescrever `dist` do projeto, foram executados os mesmos comandos de compilação em diretório temporário novo:

- `npx vite build --outDir C:\Temp\nautilus-audit-build-20261208 --emptyOutDir`
- `npx esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=C:\Temp\nautilus-audit-build-20261208\server.cjs`

<badge color="success">Build concluído</badge>

- Vite transformou 2.549 módulos e concluiu em 11,37 s.
- Bundle de servidor: 361,4 kB; source map: 616,7 kB.
- Diretório temporário: 35 arquivos, total informado de 4.563.351 bytes.
- O build não escreveu em `dist` do projeto nem alterou arquivos-fonte.

### 51.3 Aviso de performance

O build concluiu, mas Vite alertou chunks maiores que 500 kB após minificação:
- Bundle principal `index-UWWFu9hW.js`: 834,83 kB (gzip 257,06 kB).
- Chunk `Dashboard-DwWRgCW5.js`: 434,74 kB (gzip 123,12 kB).

Isso não é falha de compilação, mas indica oportunidade de code splitting por rota/feature, dynamic import e definição consciente de manualChunks. A reconstrução deve estabelecer budgets de bundle por rota e acompanhar tamanho bruto/gzip.

### 51.4 O que esta validação não cobre

- O servidor não foi iniciado a partir do bundle temporário.
- Nenhuma conexão PostgreSQL, sessão, autenticação, SMTP, upload ou integração externa foi testada.
- Não houve teste visual em navegador, acessibilidade automatizada, Lighthouse ou medição de runtime.
- O build isolado verifica compilação, não operação em produção.

### 51.5 Pendência adicional

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-117 | Dividir bundles grandes por rota/feature e estabelecer budget de tamanho bruto/gzip no CI | P1 | Build passa, mas chunk principal de 834,83 kB gera warning |

**Evidências:** saída de `npm run lint` (exit 0); saída real de Vite/esbuild em `C:\Temp\nautilus-audit-build-20261208`. Os artefatos temporários foram preservados para inspeção; nenhum artefato foi criado na pasta do projeto.



## 52. Reconciliação quantitativa dos módulos HTTP

Uma nova extração estática por AST textual sobre `src/server/routes/*.ts` confirmou novamente as declarações de rota e fechou a distribuição por módulo:

| Módulo | Declarações |
|---|---:|
| auth.ts | 4 |
| branding.ts | 1 |
| certifiers.ts | 4 |
| clients.ts | 4 |
| commitments.ts | 6 |
| critical_pendings.ts | 1 |
| dashboard.ts | 1 |
| document-library.ts | 9 |
| finance.ts | 8 |
| payables.ts | 8 |
| proposals.ts | 13 |
| protocols.ts | 12 |
| receivables.ts | 5 |
| search.ts | 1 |
| service-orders.ts | 26 |
| services.ts | 4 |
| settings.ts | 6 |
| tasks.ts | 4 |
| uploads.ts | 2 |
| users.ts | 4 |
| vessels.ts | 4 |
| **Total** | **127** |

A contagem confirma 21 arquivos de rotas e 127 declarações `router.get/post/put/patch/delete`. Não inclui rotas montadas por middleware de terceiros nem comprova que cada endpoint esteja acessível em produção.

### 52.1 Profundidade de auditoria por módulo

- **Leitura aprofundada de fluxos críticos:** document-library, auth/users, finance/payables/receivables, protocols, settings (backup/restore/wipe), commitments, tasks, uploads, dashboard/search, e trechos críticos de proposals/service-orders.
- **Leitura estática parcial:** branding, certifiers, clients, services, vessels e handlers secundários de proposals/service-orders.
- **Não executado:** teste HTTP de cada rota, contrato OpenAPI gerado, autenticação por perfil, payloads inválidos, limites de tamanho, respostas e falhas de dependências.

A contagem de 127 está fechada; a cobertura semântica individual dos 127 handlers ainda não está. O documento não deve transformar “rota listada” em “rota auditada integralmente”.

### 52.2 Pendência adicional

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-118 | Concluir ficha individual dos 127 handlers com request/response, schema, middleware, permissão, regra, queries, gravações, efeitos, erros e referência de linha | P0 | Quantidade/distribuição fechadas; cobertura semântica ainda parcial |

**Evidência:** extração estática repetida das declarações `router.*` nos 21 arquivos de `src/server/routes`; total calculado: 127.



## 53. Auditoria aprofundada — ciclo comercial, aceite, renovações e prova de entrega da proposta

### 53.1 Aprovação de proposta pode contornar o comando de aceite

- POST /api/proposals aceita `status` vindo do body; se receber `aprovado`, atualiza `vessels.valorTotal` depois de inserir a proposta.
- PUT /api/proposals/:id permite mudar uma proposta ainda não aprovada diretamente para `aprovado`; também atualiza o valor total da embarcação.
- O fluxo de aceite real está em POST /:id/accept e cria aceite, recebível, pagamentos (quando informados), OS, itens, documentos iniciais e eventos.
- As rotas POST/PUT comuns não executam esses efeitos. Portanto, uma proposta pode ficar aprovada sem aceite, OS ou recebível, quebrando a cadeia comercial/operacional.
- A proteção de proposta já aprovada é incompleta: PUT bloqueia a mudança para status diferente de aprovado, mas permite alterar campos e valores se o body mantiver `status: "aprovado"`. Isso pode alterar uma proposta já aceita sem atualizar OS, recebível, pagamentos ou documentos vinculados.
- A reconstrução deve separar estados comerciais de rascunho/enviada/aceita/rejeitada/cancelada e tornar o aceite um comando único, transacional e idempotente; proposta aceita deve ser imutável, com aditivo/versionamento para alterações.

### 53.2 Cálculo e integridade dos valores da proposta

- `calculateProposalValues` soma `max(0, quantidade) * max(0, valorUnitario)` e limita desconto ao subtotal.
- Valores negativos e quantidades inválidas são convertidos em zero em vez de rejeitados; valores não numéricos também podem virar zero.
- O cálculo usa Number/float em JavaScript, sem representação decimal de precisão fixa.
- POST exige ao menos uma embarcação, mas não valida de forma completa que todos os IDs em `embarcacoesIds` existem, pertencem ao mesmo cliente e estão aptos para proposta.
- O campo `numero` pode ser enviado pelo cliente; quando gerado, usa contagem anual + 51, sem lock e sem UNIQUE no schema Drizzle.
- PUT recalcula valores se itens/desconto mudarem, mas não cria versão comercial nem trilha de revisão para a proposta.

### 53.3 Renovações

- POST /:id/renewal exige proposta aprovada e aceite; calcula vencimento com aceite + 365 dias e cria uma nova proposta em rascunho.
- Não verifica se já existe proposta de renovação com `renovacaoDeId = original.id`; chamadas repetidas podem gerar várias renovações para a mesma proposta.
- GET /renewals/due filtra propostas aprovadas, com aceite há pelo menos 365 dias e `renovacaoDeId` vazio na própria proposta original. Não exclui originais que já tenham uma proposta filha de renovação. Assim, a proposta original continua aparecendo como vencida depois que a renovação é criada.
- PUT /renewals/:id/base-date aceita qualquer ID de proposta existente e altera aceiteData sem verificar status aprovado, vínculo de renovação, motivo ou trilha de auditoria.
- A numeração de renovação usa contagem de todas as propostas do ano, sem lock/sequence e sem idempotência.

### 53.4 Documentos assinados e dados de aceite

- GET /:id/acceptance-document/:file exige sessão e acesso ao módulo de propostas/renovações, verifica nome do arquivo e envia o documento assinado.
- Não verifica se o usuário tem vínculo/atribuição à proposta, se é o responsável comercial ou se possui permissão específica para acessar assinatura/documento pessoal.
- O nome físico é validado por basename e comparado ao nome salvo, o que reduz traversal; o controle de autorização continua limitado a sessão + módulo.
- GET /:id/acceptance calcula `valorPago` somando todos os pagamentos sem filtrar `ativo !== false`, podendo exibir total incorreto quando houver pagamento estornado/inativo.

### 53.5 Entrega de proposta por e-mail e registro manual

- POST /:id/send-email permite `destinatarioEmail` alternativo vindo do body; se ausente, usa e-mail do cliente/embarcação. Não restringe o override ao contato cadastrado.
- Recebe um ou vários PDFs em Base64, sem limite de tamanho específico, validação de assinatura PDF ou hash do conteúdo.
- O e-mail é enviado antes da inserção em `proposal_deliveries`; falha na gravação pode devolver erro após o envio e retry pode duplicar mensagem.
- POST /:id/deliveries permite inserir manualmente canal, destinatário, status e erro fornecidos pelo cliente da API. Não exige comprovante nem limita status a enum de entrega comprovada. A operação pode registrar “enviado” sem prova de envio.
- GET /:id/deliveries lista histórico sem verificar previamente se a proposta existe; a autorização é somente de módulo.

### 53.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-119 | Impedir status aprovado em POST/PUT comum; somente comando de aceite pode aprovar e gerar OS/recebível/aceite | P0 | Bypass de aceite por status direto confirmado |
| PEND-120 | Tornar proposta aceita imutável; alterações posteriores devem gerar aditivo/versão e reconciliar OS/financeiro | P0 | PUT permite alterar campos mantendo status aprovado |
| PEND-121 | Garantir uma renovação ativa por proposta original com UNIQUE/idempotência e excluir originais já renovados da lista due | P0 | Ausência de verificação de filha e filtro incorreto observados |
| PEND-122 | Aplicar ACL específica para download de documento assinado de aceite | P0 | Acesso limitado a sessão + módulo |
| PEND-123 | Filtrar pagamentos ativos ao calcular valorPago no detalhe de aceite | P1 | Soma atual inclui todos os pagamentos |
| PEND-124 | Restringir registro manual de entrega e exigir evidência/auditoria de canal e status, distinguindo compartilhamento iniciado de entrega efetivamente confirmada | P1 | Status e destinatário livres no body; frontend registra `enviado` após resolução de `navigator.share`, sem confirmação de entrega pelo destinatário |
| PEND-125 | Validar destinatário, PDF, tamanho, hash e idempotência no envio de proposta | P1 | Override de destinatário e Base64 sem validação forte |
| PEND-126 | Usar Decimal, validar itens/IDs e garantir numeração atômica/única de proposta e renovação | P0 | Float, coerção para zero e contagem sem lock observados |

**Evidências de código:** `src/server/routes/proposals.ts`; `src/server/financial-balance.ts`; `src/db/schema.ts`.

**Limite desta análise:** nenhuma proposta foi criada/aprovada/renovada, nenhum PDF foi enviado e nenhum aceite assinado foi baixado. Os caminhos foram inspecionados estaticamente.



## 54. Auditoria aprofundada — UX administrativa de backup, restore e rotina cron

### 54.1 Backup JSON pela interface

- A UI exibe claramente que o backup JSON contém registros textuais do banco, mas não inclui PDFs/imagens/arquivos físicos.
- handleBackup baixa a resposta JSON como arquivo local sem criptografia, senha, assinatura ou checksum.
- A rota é admin-only, mas o artefato baixado pode conter dados pessoais, comerciais, financeiros e credenciais operacionais de usuários; sua proteção passa a depender do dispositivo e do local de armazenamento.
- Não há manifesto visível com versão do schema, ambiente de origem, data, contagem de registros, lista de arquivos ausentes ou hash do backup.

### 54.2 Restore pela interface

- A UI solicita confirmação explícita de que os dados atuais serão substituídos.
- O arquivo é lido como texto, convertido por JSON.parse e enviado ao endpoint de restore.
- Não há prévia do manifesto, comparação do ambiente de origem/destino, validação visual da versão do schema, relatório de diferenças ou confirmação do número de registros que serão substituídos.
- O endpoint faz TRUNCATE CASCADE das tabelas fornecidas e reinsere dados. O backup JSON não contém anexos binários, então a restauração pode reconstituir metadados sem restaurar arquivos correspondentes.
- A confirmação atual é uma janela genérica; não exige que o operador identifique explicitamente ambiente, backup selecionado e data da última cópia válida.

### 54.3 Wipe

- As duas opções exibem aviso de irreversibilidade e chamam window.confirm.
- O wipe de nível all também exige digitar CONFIRMAR; o nível transactions depende apenas de um confirm.
- Não há verificação automática de backup recente/restaurável, dupla aprovação, confirmação de ambiente ou resumo exato do impacto calculado pelo servidor.
- O endpoint é admin-only, mas a operação deveria ser protegida por processo de manutenção fora da rotina normal, com autorização de duas pessoas e registro imutável.

### 54.4 Script cron mostrado no DeployConfigView

O código da interface apresenta um script shell de backup que:
- executa `docker exec -t ... pg_dump` e redireciona para arquivo;
- compacta `./uploads` relativo ao diretório de trabalho atual;
- remove arquivos com mais de 30 dias usando `find ... -delete`;
- imprime “Backup concluído” sem verificar explicitamente todos os códigos de saída.

Riscos do script apresentado:
1. Não define `set -euo pipefail`; falha de pg_dump ou tar pode não impedir a mensagem de sucesso.
2. O caminho `./uploads` depende do working directory do cron; o script não faz `cd` para a raiz do projeto nem usa caminho absoluto.
3. O uso de `docker exec -t` para pg_dump não é necessário em rotina automatizada e pode introduzir comportamento de pseudo-terminal.
4. A limpeza por idade ocorre sem verificar se o novo backup do banco e o arquivo de uploads foram concluídos, conferidos e restauráveis.
5. Banco e uploads são copiados em etapas separadas, sem snapshot/manifesto que garanta correspondência entre os dois.
6. Não há criptografia, checksum, assinatura, teste de restore ou cópia externa imutável.
7. O script está embutido em componente de UI; não foi encontrado mecanismo que prove que ele está instalado/ativo no VPS.

### 54.5 Requisitos de backup operacional

- Criar backup consistente com manifesto, versão do schema, timestamp, ambiente, contagens, hashes e inventário de anexos.
- Usar pg_dump sem TTY, caminhos absolutos e working directory explícito.
- Falhar imediatamente em erro; nunca apagar retenção antiga antes de validar o novo backup.
- Criptografar antes de armazenar/transmitir; restringir acesso e manter cópia offline/imutável fora do host.
- Fazer checksum e teste automático de restauração em ambiente descartável.
- Definir RPO/RTO, retenção, rotação de chaves, alertas de falha e evidência de último restore bem-sucedido.
- Restaurar banco e objetos/arquivos como uma unidade lógica; detectar anexos ausentes e órfãos.

### 54.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-127 | Criptografar backups JSON/SQL e segredos de app_configs/email; proteger storage privado com acesso/retention; proibir commit/push de SQL/uploads no GitHub e excluir data/backups do Docker context | P0 | Backup JSON/pg_dump incluem senha SMTP em app_configs; runbooks instruem git add -f; data/nautilus_db.json está versionado e incluído pelo COPY . . |
| PEND-128 | Adicionar manifesto/versionamento/ambiente/hash, inventário de objetos e bytes, verificação de integridade e prévia de restore antes de TRUNCATE | P0 | Backup JSON contém metadados sem bytes; restore não reidrata uploads nem verifica hashes |
| PEND-129 | Corrigir script de atualização/backup: caminho absoluto, sem TTY, set -euo pipefail, validação de pg_dump e uploads, git pull --ff-only, readiness de DB e só então retenção | P0 | Script usa set -e sem pipefail; pipeline pode mascarar falha de pg_dump; caminho alternativo não valida dump; healthz não testa DB |
| PEND-130 | Garantir snapshot consistente banco + uploads, armazenamento fora do Git, manifesto/hash e restore drill periódico com evidência | P0 | Runbooks empurram arquivos de backup ao GitHub e script não valida restore real |
| PEND-131 | Exigir backup restaurável, ambiente confirmado e dupla aprovação para wipe | P0 | Confirmação atual é local e de um único operador |

**Evidências de código:** `src/components/SettingsView.tsx`; `src/components/DeployConfigView.tsx`; `src/server/routes/settings.ts`.

**Limite desta análise:** não foi gerado backup, restore, wipe ou script cron. O script citado é código apresentado pela interface; não foi verificado se está instalado ou ativo no servidor remoto.



## 55. Auditoria aprofundada — bootstrap HTTP, middleware e postura de segurança global

### 55.1 Inicialização e rede

- O servidor inicia em `0.0.0.0`, necessário para exposição via Docker/rede, mas pressupõe firewall/reverse proxy corretamente configurado.
- HTTPS não é terminado pelo Express neste código; a arquitetura depende de proxy/TLS externo.
- `TRUST_PROXY` habilita trust proxy de um salto somente quando a variável é exatamente `true`.
- Não foi identificado CORS explícito; o comportamento padrão do navegador permanece same-origin, salvo proxy/configuração externa.
- `/healthz` retorna apenas `{status:"ok"}`; não verifica PostgreSQL, sessão, filesystem, migrations ou serviços externos. É liveness, não readiness.

### 55.2 Middleware e cabeçalhos

- Compressão global está habilitada.
- `express.json` aceita até 50 MB globalmente; não há limites menores por rota nem política diferenciada para payloads Base64.
- `express.urlencoded({extended:true})` usa limite padrão do Express/body-parser; não foi configurado limite operacional explícito no bootstrap.
- Cabeçalhos configurados manualmente: X-Content-Type-Options, X-Frame-Options e X-XSS-Protection.
- Não foram identificados Helmet/CSP, Strict-Transport-Security, Referrer-Policy ou Permissions-Policy no bootstrap. HSTS pode estar no proxy, mas isso não foi verificado.
- X-XSS-Protection é legado e não substitui CSP nem escaping contextual; o relatório HTML vulnerável descrito na seção 46 não é protegido por esse header.

### 55.3 Sessão e autenticação global

- Sessões persistem no PostgreSQL via connect-pg-simple e tabela user_sessions.
- SESSION_SECRET é obrigatório em produção; fora dela há fallback de desenvolvimento.
- Cookie é httpOnly e secure configurável por COOKIE_SECURE; SameSite não é definido explicitamente.
- A validação de sessão consulta usuário ativo em cada requisição protegida, o que permite bloquear conta inativa sem esperar expiração da sessão.
- Login não regenera explicitamente o session ID, e reset de senha não revoga sessões; ver seção 34.
- Não foi identificado rate limiter global para uploads, exportações, busca, envio de e-mail ou operações administrativas; o limite de login está em memória local.

### 55.4 Erros, logs e encerramento

- O handler global de erro retorna HTTP 500 genérico para erros propagados pela API e escreve o objeto de erro no console.
- Rotas individuais também registram `console.error`; não há padrão visível de request ID/correlation ID, redaction estruturada ou classificação de erro de domínio.
- O bootstrap chama `app.listen` sem registrar handler de SIGTERM/SIGINT para parar de aceitar requisições e fechar pool PostgreSQL de forma graciosa.
- Não foi identificada rota de readiness que falhe quando banco ou dependência crítica estiver indisponível.
- O estado real do proxy, firewall, TLS, logs centralizados e orquestrador não foi consultado.

### 55.5 Requisitos para o TO-BE

- Aplicar Helmet e política CSP estrita, HSTS no proxy HTTPS, Referrer-Policy e Permissions-Policy adequadas.
- Definir limites por endpoint, com JSON menor por padrão e exceções controladas para upload; limitar tamanho de Base64 e frequência de envio.
- Rate limit distribuído por IP/usuário/ação para login, busca, exportação, uploads, e-mail e operações administrativas.
- Separar liveness e readiness; readiness valida conexão DB, schema esperado e dependências essenciais sem expor dados.
- Implementar request ID, logs estruturados com redaction, métricas e tracing.
- Implementar shutdown gracioso, drenagem de requests e encerramento do pool.
- Configurar HTTPS/reverse proxy explicitamente e testar cookie Secure/SameSite com o domínio real.
- Manter o servidor ligado somente à rede necessária e restringir portas no firewall/compose.

### 55.6 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-132 | Implantar headers de segurança modernos, CSP, HSTS no proxy, Referrer-Policy e Permissions-Policy | P0 | Ausência no bootstrap observada; proxy não verificado |
| PEND-133 | Reduzir body limits por rota e impor quotas para JSON/Base64/URL-encoded | P1 | Limite global JSON 50 MB observado |
| PEND-134 | Criar readiness real separada de liveness, verificando DB/schema/dependências | P1 | /healthz verifica apenas processo |
| PEND-135 | Implementar rate limiting distribuído para endpoints caros e sensíveis | P1 | Rate limit global não identificado |
| PEND-136 | Adicionar request ID, logs estruturados/redigidos e métricas de erro/latência | P1 | Logging ad hoc por console observado |
| PEND-137 | Implementar shutdown gracioso e fechar pool em SIGTERM/SIGINT | P1 | Handler de encerramento não identificado |

**Evidências de código:** `server.ts`; `src/server/auth.ts`; configuração de sessão e middlewares globais.

**Limite desta análise:** não foram alterados headers, portas, proxy, firewall, cookies, sessões ou configuração de produção. Não houve teste de TLS externo, readiness ou encerramento de container.



## 56. Separação de capacidades reais, protótipos e ações manuais da interface

Esta seção aplica o critério solicitado: componente visual, botão ou mensagem de sucesso não é considerado capacidade operacional por si só. É necessário haver persistência/serviço real e evidência do efeito.

### 56.1 Classificação observada

| Elemento da UI | Classificação correta | O que realmente acontece |
|---|---|---|
| DeployConfigView | Documentação/modelo de configuração, não automação operacional | Exibe exemplos de compose/cron; não instala, executa ou verifica deploy/backup |
| Header — comentário “Quick User Role Switcher” | Rastro de protótipo/comentário obsoleto | Não existe seletor de papel no trecho renderizado; prop onSelectUser é passada pelo App mas não usada no componente |
| TeamView — onUpdateUserRole | Estado local sem persistência | Atualiza users em React; não chama PUT /api/users/:id |
| ProposalsList — WhatsApp mobile | Compartilhamento manual pelo sistema operacional | Gera PDF no navegador e abre folha nativa de compartilhamento; não confirma entrega ao contato |
| ProposalsList — WhatsApp desktop | Preparação manual | Baixa PDF e abre wa.me com texto; usuário precisa anexar e enviar o arquivo |
| PaymentReceiptModal — WhatsApp | Compartilhamento manual | Usa navigator.share ou download + wa.me; não registra entrega no backend |
| ProtocolSlipModal — WhatsApp | Compartilhamento manual | Usa navigator.share ou download + wa.me; não registra envio/recebimento no backend |
| ProposalsList — e-mail | Integração real de backend | Envia PDF Base64 pelo endpoint de e-mail e registra tentativa/entrega no banco; precisa de idempotência e prova de entrega |
| ProtocolSlipModal — e-mail | Integração real de backend | Envia PDF Base64 ao endpoint de protocolo; o servidor chama serviço SMTP e registra evento |
| PaymentReceiptModal — e-mail | Integração real de backend | Envia PDF Base64 ao endpoint financeiro; destinatário pode ser sobrescrito no body e precisa de política |
| ServiceOrderDetailView — anexo no estágio 2 | Persistência real, ainda não revisada | Upload cria versão documental que fica pendente; não é documento aprovado nem prova de prontidão |
| SettingsView — backup/restore/wipe | Operações reais de backend, alto impacto | Chama endpoints administrativos reais; não é protótipo, mas exige controles de segurança descritos na seção 54 |

### 56.2 Semântica de “enviado” no WhatsApp

Na ProposalsList, quando `navigator.share` retorna sem erro, a UI registra `status: "enviado"` em `proposal_deliveries`. Esse retorno significa que o sistema operacional aceitou a ação de compartilhamento; não comprova que o usuário escolheu WhatsApp, enviou a mensagem, anexou o PDF ou que o destinatário recebeu.

No fallback desktop, o status é `preparado`, que descreve corretamente a ação. O mesmo padrão de evidência deve ser aplicado ao compartilhamento nativo: `compartilhamento_iniciado` ou `preparado`, nunca `entregue` sem confirmação externa verificável.

### 56.3 Critério de classificação para o TO-BE

- **Operacional:** backend executa a regra, persiste o resultado e permite consultar o estado.
- **Manual assistido:** o sistema prepara arquivo/texto e o usuário conclui a ação fora do sistema; registrar como preparado/compartilhado, não como enviado/entregue.
- **Protótipo:** tela/controle sem backend ou sem persistência; pode virar requisito futuro, mas não entra no inventário AS-IS funcional.
- **Informativo:** manual, snippet, exemplo ou instrução sem execução pelo produto.
- **Legado:** endpoint/callback sem uso atual, 410 ou caminho substituído; manter apenas como histórico de migração, não como capacidade nova.

### 56.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-138 | Separar no inventário funcional ações automatizadas de compartilhamento manual, snippets informativos e protótipos | P1 | Classificação dos casos identificados concluída; restante da UI ainda depende do mapeamento PEND-106/107 |
| PEND-139 | Não registrar WhatsApp como enviado/entregue apenas porque navigator.share retornou; adotar estados preparado/compartilhamento iniciado | P1 | Semântica incorreta observada em ProposalsList |
| PEND-140 | Remover comentário/prop onSelectUser e handler local sem uso que sugerem seletor de papel inexistente | P2 | Comentário e prop obsoletos observados |

**Evidências de código:** `src/components/Header.tsx`; `src/App.tsx`; `src/components/TeamView.tsx`; `src/components/DeployConfigView.tsx`; `src/components/ProposalsList.tsx`; `src/components/PaymentReceiptModal.tsx`; `src/components/ProtocolSlipModal.tsx`; `src/components/ServiceOrderDetailView.tsx`; `src/components/SettingsView.tsx`.

**Limite desta análise:** nenhum compartilhamento nativo, WhatsApp, e-mail ou ação de interface foi acionado. A classificação é estática e não presume recebimento pelo destinatário.



## 57. Achado crítico — backup/restore/wipe não cobrem o schema real

A comparação direta entre `DATA_TABLES`, `RESTORE_ORDER` e os exports de `src/db/schema.ts` revelou um defeito estrutural adicional que torna o backup atual incompleto.

### 57.1 Divergência de nomes e cobertura

- `schema.ts` declara 46 tabelas Drizzle.
- `DATA_TABLES` lista 36 nomes.
- Três entradas da biblioteca documental usam snake_case (`document_library_folders/files/audit`), mas os exports Drizzle são camelCase (`documentLibraryFolders/Files/Audit`). A rota de backup consulta `schema[tableName]` e, por isso, ignora silenciosamente essas três tabelas.
- O restore aceita os nomes snake_case porque estão no Set, mas também consulta `schema[tableName]`; consequentemente não trunca nem reinsere essas tabelas.
- Além da biblioteca, 10 tabelas declaradas no schema não aparecem em DATA_TABLES: `protocol_dispatches`, `protocol_dispatch_documents`, `protocol_responses`, `protocol_response_documents`, `protocol_attachments`, `approved_document_files`, `protocol_events`, `delivery_dispatches`, `delivery_dispatch_documents` e `os_finalization_reviews`.
- Duas tabelas físicas adicionais já haviam sido identificadas fora do schema Drizzle (`financial_status_history` e `user_sessions`).
- Logo, o backup não representa o banco físico completo. O restore não pode ser considerado round-trip fiel.

### 57.2 Efeito no wipe — biblioteca documental

O wipe inclui os nomes `document_library_files`, `document_library_folders` e `document_library_audit` em `tablesToWipe`. Antes da transação, lê arquivos físicos via `schema.document_library_files` e remove seus bytes do diretório. Dentro da transação, porém, tenta truncar cada tabela usando `schema[tableName]`; para os três nomes snake_case, a propriedade não existe e o truncate é ignorado.

**Consequência estática confirmada:** o wipe pode apagar os arquivos físicos da biblioteca e deixar no PostgreSQL os registros de arquivos, pastas e auditoria, pois a exclusão de bytes usa a propriedade camelCase correta, mas a etapa de truncate usa a chave snake_case incorreta. O sistema fica com metadados apontando para arquivos removidos.

### 57.3 Efeito no backup/restore

- O endpoint de backup faz `if (schema[tableName])`; entradas desconhecidas são ignoradas sem erro ou aviso.
- O endpoint de restore valida somente que cada tabela recebida está no Set e é array; não exige manifesto nem conjunto mínimo/completo de tabelas.
- Um backup parcial pode ser aceito, truncar somente as tabelas presentes e retornar sucesso, sem indicar que outras tabelas foram preservadas ou omitidas.
- Não existe versionamento do formato do backup, checksum por tabela, contagem esperada de registros ou verificação de integridade referencial pós-restore.
- `app_configs` é exportada sem sanitização. A configuração SMTP ativa pode conter a senha armazenada; o endpoint de backup lê a tabela diretamente, enquanto GET /settings/email usa `toSafeEmailConfig`. Portanto, a proteção aplicada à tela não se aplica ao backup bruto.

### 57.4 Correção obrigatória antes de qualquer uso operacional

1. Definir mapa explícito `physical_table_name → schema_export`, sem indexar exports por nome SQL.
2. Comparar esse mapa com catálogo PostgreSQL físico e incluir todas as tabelas e objetos necessários.
3. Separar tabelas de sessão/cache de dados de negócio, com política explícita para backup/restore.
4. Fazer wipe usar o mesmo mapa e executar limpeza de bytes + metadados com staging/compensação, sem apagar arquivo antes de garantir a operação de banco.
5. Exigir backup completo com manifesto/versionamento/checksum; rejeitar backup parcial quando a operação escolhida for restore integral.
6. Sanitizar/criptografar segredos em app_configs ou armazená-los em secret manager; backup deve exportar referência/segredo criptografado, nunca senha SMTP em claro.
7. Criar teste de round-trip em banco descartável: backup → truncar → restore → comparar contagens, IDs, FKs, checksums e arquivos físicos em todas as tabelas.

### 57.5 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-141 | Corrigir o mapa de nomes SQL ↔ exports Drizzle para document_library_folders/files/audit | P0 | Mismatch snake_case/camelCase confirmado |
| PEND-142 | Incluir as 10 tabelas de domínio ausentes e decidir explicitamente sobre user_sessions/financial_status_history | P0 | Ausência na DATA_TABLES confirmada |
| PEND-143 | Corrigir wipe para não apagar bytes sem truncar metadados; usar operação consistente e compensável | P0 | Caminho atual remove bytes e pula truncate |
| PEND-144 | Exigir manifesto de backup completo e rejeitar restore parcial apresentado como restauração integral | P0 | Restore aceita subconjunto de tabelas |
| PEND-145 | Remover senha SMTP em claro do backup bruto de app_configs; criptografar ou usar secret manager | P0 | Backup serializa app_configs sem sanitização |
| PEND-146 | Implementar teste round-trip de backup/restore/wipe em banco e storage descartáveis | P0 | Nenhum teste de integração identificado |

**Evidências de código:** `src/server/routes/settings.ts` (DATA_TABLES, RESTORE_ORDER, backup, restore e wipe); `src/db/schema.ts`; catálogo físico PostgreSQL local consultado anteriormente em READ ONLY.

**Limite desta análise:** nenhum backup, restore ou wipe foi executado. A conclusão decorre da comparação estática entre listas e exports; não houve apagamento de arquivos nem alteração de banco.



## 58. Catálogo físico — ações ON DELETE/ON UPDATE e unicidade real

A consulta adicional ao catálogo PostgreSQL foi executada em transação `READ ONLY`, sem ler registros de negócio.

### 58.1 Ações referenciais das 112 FKs

| Ação física | Quantidade |
|---|---:|
| ON DELETE NO ACTION (default) | 88 |
| ON DELETE CASCADE | 22 |
| ON DELETE SET NULL | 2 |
| ON UPDATE NO ACTION | 112 |

As 22 FKs CASCADE estão concentradas em:
- `approved_document_files.protocolo_id → protocols`;
- `commitment_attachments.compromisso_id → commitments`;
- `delivery_dispatch_documents.remessa_entrega_id → delivery_dispatches`;
- `delivery_dispatches.delivery_id → deliveries`;
- `document_library_files.folder_id → document_library_folders` e `owner_user_id → users`;
- `document_library_folders.owner_user_id → users` e `parent_id → document_library_folders`;
- `financial_attachments.transaction_id → financial_entries`;
- `financial_status_history.embarcacao_id → vessels` e `os_id → service_orders`;
- `os_finalization_reviews.os_id → service_orders`;
- `protocol_attachments.protocolo_id → protocols` e `resposta_id → protocol_responses`;
- `protocol_dispatch_documents.remessa_id → protocol_dispatches`;
- `protocol_dispatches.protocolo_id → protocols`;
- `protocol_events.protocolo_id → protocols`;
- `protocol_response_documents.resposta_id → protocol_responses`;
- `protocol_responses.protocolo_id → protocols` e `remessa_id → protocol_dispatches`;
- `service_order_item_comments.item_id → service_order_items` e `os_id → service_orders`.

As duas FKs SET NULL são:
- `approved_document_files.resposta_id → protocol_responses`;
- `service_order_item_comments.autor_id → users`.

### 58.2 Implicações para o domínio

- Excluir protocolo em hard delete elimina remessas, respostas, anexos, eventos e documentos finais vinculados por CASCADE; isso pode destruir trilha regulatória/comercial.
- Excluir compromisso remove metadados de anexos por CASCADE, mas o filesystem não é removido automaticamente pelo PostgreSQL; exige limpeza explícita e reconciliação.
- Excluir pasta da biblioteca em hard delete pode propagar para arquivos e subpastas; o serviço precisa validar árvore, ACL e bytes físicos antes de qualquer operação.
- Excluir embarcação/OS elimina histórico financeiro e revisões finais ligados por CASCADE; essa política precisa ser substituída por retenção/soft delete para registros com valor probatório.
- SET NULL preserva documento final/comentário quando a resposta ou usuário é removido; o autor original deve permanecer identificável por snapshot textual/auditoria.
- Os 88 vínculos NO ACTION bloqueiam exclusão enquanto existirem dependências, mas não substituem política de retenção nem impedem operações CASCADE em outros ramos.

### 58.3 Unicidade física — distinção final

O catálogo possui 61 índices únicos, dos quais 48 são PKs. Restam 13 índices únicos de negócio; 5 são constraints UNIQUE e 8 são índices únicos sem constraint formal. A lista exata está na seção 17.5.

Isso importa para migrations e ORM: uma unique index parcial (ex.: NF, payment link) não é equivalente a uma UNIQUE constraint simples. A reconstrução deve preservar predicados parciais e nomes/escopos de unicidade, além de documentar quais invariantes são realmente garantidos pelo banco.

### 58.4 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-147 | Formalizar retenção/soft delete para protocolos, OS, embarcações e histórico financeiro antes de permitir hard delete com CASCADE | P0 | 22 CASCADE físicas identificadas |
| PEND-148 | Fazer serviços de exclusão sincronizarem metadados e bytes físicos quando FKs removem anexos por CASCADE | P0 | PostgreSQL não remove arquivos do filesystem |
| PEND-149 | Documentar e testar todas as 112 FKs, ações referenciais e 13 índices únicos de negócio na suíte de integração | P1 | Catálogo consultado; testes não executados |

**Evidência:** catálogo PostgreSQL local, consulta em transação READ ONLY, agrupamento de `pg_constraint.confdeltype/confupdtype`, `pg_constraint.contype` e `pg_index.indisunique`.

**Limite:** nenhuma exclusão foi executada. Os impactos são inferidos da definição física das constraints; não foram reproduzidos em dados reais.



## 59. Dicionário físico — defaults e nulabilidade por coluna

A consulta de catálogo PostgreSQL em transação READ ONLY confirmou 576 colunas físicas: 200 NOT NULL, 211 com DEFAULT, nenhuma coluna identity e nenhuma coluna generated. A tabela abaixo registra todas as 211 colunas que possuem expressão DEFAULT no banco local observado. Colunas sem DEFAULT continuam documentadas no dicionário geral da seção 17; a fonte abaixo é o catálogo físico, não o schema TypeScript.

| Tabela f?sica | Coluna | Tipo | NOT NULL | DEFAULT |
|---|---|---|---:|---|
| accounts_payable | id | uuid | sim | gen_random_uuid() |
| accounts_payable | valor_original | numeric(12,2) | não | 0 |
| accounts_payable | status | text | sim | 'pendente'::text |
| accounts_payable | created_at | timestamp without time zone | não | now() |
| accounts_payable | updated_at | timestamp without time zone | não | now() |
| accounts_receivable | id | uuid | sim | gen_random_uuid() |
| accounts_receivable | valor_original | numeric(12,2) | não | '0'::numeric |
| accounts_receivable | status | text | não | 'pendente'::text |
| accounts_receivable | created_at | timestamp without time zone | não | now() |
| accounts_receivable | updated_at | timestamp without time zone | não | now() |
| app_configs | updated_at | timestamp without time zone | não | now() |
| approved_document_files | id | uuid | sim | gen_random_uuid() |
| approved_document_files | tamanho | integer | não | 0 |
| approved_document_files | created_at | timestamp without time zone | não | now() |
| certifiers | id | uuid | sim | gen_random_uuid() |
| certifiers | ativo | boolean | sim | true |
| certifiers | created_at | timestamp without time zone | não | now() |
| certifiers | updated_at | timestamp without time zone | não | now() |
| clients | id | uuid | sim | gen_random_uuid() |
| clients | created_at | timestamp without time zone | não | now() |
| clients | updated_at | timestamp without time zone | não | now() |
| commitment_attachments | id | uuid | sim | gen_random_uuid() |
| commitment_attachments | tamanho | integer | não | 0 |
| commitment_attachments | created_at | timestamp without time zone | não | now() |
| commitments | id | uuid | sim | gen_random_uuid() |
| commitments | prioridade | text | sim | 'normal'::text |
| commitments | status | text | sim | 'aberto'::text |
| commitments | created_at | timestamp without time zone | não | now() |
| commitments | updated_at | timestamp without time zone | não | now() |
| commitments | destinatarios | jsonb | não | '[]'::jsonb |
| critical_pendings | id | uuid | sim | gen_random_uuid() |
| critical_pendings | created_at | timestamp without time zone | não | now() |
| critical_pendings | updated_at | timestamp without time zone | não | now() |
| deliveries | id | uuid | sim | gen_random_uuid() |
| deliveries | status | text | sim | 'pendente'::text |
| deliveries | created_at | timestamp without time zone | não | now() |
| deliveries | updated_at | timestamp without time zone | não | now() |
| delivery_dispatch_documents | id | uuid | sim | gen_random_uuid() |
| delivery_dispatch_documents | created_at | timestamp without time zone | não | now() |
| delivery_dispatches | id | uuid | sim | gen_random_uuid() |
| delivery_dispatches | tipo | text | sim | 'parcial'::text |
| delivery_dispatches | status | text | sim | 'entregue'::text |
| delivery_dispatches | created_at | timestamp without time zone | não | now() |
| document_library_audit | id | uuid | sim | gen_random_uuid() |
| document_library_audit | details | jsonb | não | '{}'::jsonb |
| document_library_audit | created_at | timestamp without time zone | sim | now() |
| document_library_files | id | uuid | sim | gen_random_uuid() |
| document_library_files | size | integer | sim | 0 |
| document_library_files | uploaded_at | timestamp without time zone | sim | now() |
| document_library_folders | id | uuid | sim | gen_random_uuid() |
| document_library_folders | created_at | timestamp without time zone | sim | now() |
| document_library_folders | updated_at | timestamp without time zone | sim | now() |
| document_versions | id | uuid | sim | gen_random_uuid() |
| document_versions | tamanho | integer | não | 0 |
| document_versions | origem | text | sim | 'vistoria'::text |
| document_versions | situacao_revisao | text | não | 'pendente'::text |
| document_versions | situacao_aprovacao | text | não | 'pendente'::text |
| document_versions | created_at | timestamp without time zone | não | now() |
| document_versions | updated_at | timestamp without time zone | não | now() |
| documents | id | uuid | sim | gen_random_uuid() |
| documents | tipo | text | sim | 'outro'::text |
| documents | status | text | sim | 'em_elaboracao'::text |
| documents | versao_atual | integer | não | 0 |
| documents | created_at | timestamp without time zone | não | now() |
| documents | updated_at | timestamp without time zone | não | now() |
| documents | aplicavel_analise_externa | boolean | sim | false |
| external_responses | id | uuid | sim | gen_random_uuid() |
| external_responses | created_at | timestamp without time zone | não | now() |
| external_responses | updated_at | timestamp without time zone | não | now() |
| external_submissions | id | uuid | sim | gen_random_uuid() |
| external_submissions | created_at | timestamp without time zone | não | now() |
| external_submissions | updated_at | timestamp without time zone | não | now() |
| financial_attachments | id | uuid | sim | gen_random_uuid() |
| financial_attachments | file_size | integer | não | 0 |
| financial_attachments | document_type | text | sim | 'outro'::text |
| financial_attachments | created_at | timestamp without time zone | não | now() |
| financial_attachments | updated_at | timestamp without time zone | não | now() |
| financial_categories | id | uuid | sim | gen_random_uuid() |
| financial_categories | natureza | text | sim | 'despesa'::text |
| financial_categories | ativo | boolean | sim | true |
| financial_categories | created_at | timestamp without time zone | não | now() |
| financial_categories | updated_at | timestamp without time zone | não | now() |
| financial_entries | id | uuid | sim | gen_random_uuid() |
| financial_entries | valor | numeric(12,2) | não | '0'::numeric |
| financial_entries | created_at | timestamp without time zone | não | now() |
| financial_entries | updated_at | timestamp without time zone | não | now() |
| financial_entries | is_storno | boolean | não | false |
| financial_entries | notification_sent | boolean | não | false |
| financial_entries | natureza | text | sim | 'entrada'::text |
| financial_entries | situacao_conciliacao | text | sim | 'conciliado'::text |
| financial_status_history | id | uuid | sim | gen_random_uuid() |
| financial_status_history | previous_value | numeric(12,2) | não | 0 |
| financial_status_history | new_value | numeric(12,2) | sim | 0 |
| financial_status_history | total_value | numeric(12,2) | não | 0 |
| financial_status_history | percentage | numeric(5,2) | não | 0 |
| financial_status_history | created_at | timestamp without time zone | não | now() |
| financial_suppliers | id | uuid | sim | gen_random_uuid() |
| financial_suppliers | ativo | boolean | sim | true |
| financial_suppliers | created_at | timestamp without time zone | não | now() |
| financial_suppliers | updated_at | timestamp without time zone | não | now() |
| notifications | id | uuid | sim | gen_random_uuid() |
| notifications | lida | boolean | sim | false |
| notifications | created_at | timestamp without time zone | não | now() |
| notifications | prioridade | text | não | 'normal'::text |
| os_events | id | uuid | sim | gen_random_uuid() |
| os_events | dados | jsonb | não | '{}'::jsonb |
| os_events | created_at | timestamp without time zone | não | now() |
| os_finalization_reviews | id | uuid | sim | gen_random_uuid() |
| os_finalization_reviews | created_at | timestamp without time zone | não | now() |
| payments | id | uuid | sim | gen_random_uuid() |
| payments | valor | numeric(12,2) | não | '0'::numeric |
| payments | created_at | timestamp without time zone | não | now() |
| payments | updated_at | timestamp without time zone | não | now() |
| payments | ativo | boolean | sim | true |
| proposal_acceptances | id | uuid | sim | gen_random_uuid() |
| proposal_acceptances | meio | text | sim | 'outro'::text |
| proposal_acceptances | origem | text | não | 'normal'::text |
| proposal_acceptances | created_at | timestamp without time zone | não | now() |
| proposal_acceptances | updated_at | timestamp without time zone | não | now() |
| proposal_deliveries | id | uuid | sim | gen_random_uuid() |
| proposal_deliveries | status | text | não | 'enviado'::text |
| proposal_deliveries | data | timestamp without time zone | não | now() |
| proposal_deliveries | created_at | timestamp without time zone | não | now() |
| proposal_deliveries | updated_at | timestamp without time zone | não | now() |
| proposals | id | uuid | sim | gen_random_uuid() |
| proposals | status | text | sim | 'rascunho'::text |
| proposals | itens | jsonb | não | '[]'::jsonb |
| proposals | valor_total | numeric(12,2) | não | '0'::numeric |
| proposals | created_at | timestamp without time zone | não | now() |
| proposals | updated_at | timestamp without time zone | não | now() |
| proposals | embarcacoes_ids | jsonb | não | '[]'::jsonb |
| proposals | valor_desconto | numeric(12,2) | não | '0'::numeric |
| protocol_attachments | id | uuid | sim | gen_random_uuid() |
| protocol_attachments | tipo | text | sim | 'comprovante'::text |
| protocol_attachments | tamanho | integer | não | 0 |
| protocol_attachments | created_at | timestamp without time zone | não | now() |
| protocol_dispatch_documents | id | uuid | sim | gen_random_uuid() |
| protocol_dispatch_documents | resultado | text | sim | 'aguardando_analise'::text |
| protocol_dispatch_documents | created_at | timestamp without time zone | não | now() |
| protocol_dispatch_documents | updated_at | timestamp without time zone | não | now() |
| protocol_dispatches | id | uuid | sim | gen_random_uuid() |
| protocol_dispatches | ciclo | integer | sim | 0 |
| protocol_dispatches | tipo | text | sim | 'inicial'::text |
| protocol_dispatches | created_at | timestamp without time zone | não | now() |
| protocol_dispatches | situacao | text | sim | 'rascunho'::text |
| protocol_events | id | uuid | sim | gen_random_uuid() |
| protocol_events | dados | jsonb | não | '{}'::jsonb |
| protocol_events | created_at | timestamp without time zone | não | now() |
| protocol_response_documents | id | uuid | sim | gen_random_uuid() |
| protocol_response_documents | created_at | timestamp without time zone | não | now() |
| protocol_responses | id | uuid | sim | gen_random_uuid() |
| protocol_responses | created_at | timestamp without time zone | não | now() |
| protocols | id | uuid | sim | gen_random_uuid() |
| protocols | status | text | sim | 'em_trânsito'::text |
| protocols | documentos_incluidos | jsonb | não | '[]'::jsonb |
| protocols | created_at | timestamp without time zone | não | now() |
| protocols | updated_at | timestamp without time zone | não | now() |
| protocols | ciclo_atual | integer | sim | 0 |
| protocols | requer_conciliacao | boolean | sim | false |
| receipts | id | uuid | sim | gen_random_uuid() |
| receipts | status | text | não | 'ativo'::text |
| receipts | created_at | timestamp without time zone | não | now() |
| receipts | updated_at | timestamp without time zone | não | now() |
| schedules | id | uuid | sim | gen_random_uuid() |
| schedules | status | text | sim | 'pendente'::text |
| schedules | created_at | timestamp without time zone | não | now() |
| schedules | updated_at | timestamp without time zone | não | now() |
| service_order_item_comments | id | uuid | sim | gen_random_uuid() |
| service_order_item_comments | created_at | timestamp without time zone | não | now() |
| service_order_items | id | uuid | sim | gen_random_uuid() |
| service_order_items | quantidade | integer | não | 1 |
| service_order_items | valor_unitario | numeric(12,2) | não | '0'::numeric |
| service_order_items | tipo | text | não | 'outro'::text |
| service_order_items | status | text | sim | 'pendente'::text |
| service_order_items | created_at | timestamp without time zone | não | now() |
| service_order_items | updated_at | timestamp without time zone | não | now() |
| service_orders | id | uuid | sim | gen_random_uuid() |
| service_orders | status | text | sim | 'aguardando_agendamento'::text |
| service_orders | created_at | timestamp without time zone | não | now() |
| service_orders | updated_at | timestamp without time zone | não | now() |
| services | id | uuid | sim | gen_random_uuid() |
| services | valor_padrao | numeric(12,2) | sim | '0'::numeric |
| services | ativo | boolean | sim | true |
| services | created_at | timestamp without time zone | não | now() |
| services | updated_at | timestamp without time zone | não | now() |
| tasks | id | uuid | sim | gen_random_uuid() |
| tasks | status | text | sim | 'pendente'::text |
| tasks | anexos | jsonb | não | '[]'::jsonb |
| tasks | protocolo_gerado | boolean | não | false |
| tasks | arquivos_recebidos | jsonb | não | '[]'::jsonb |
| tasks | historico_notas | jsonb | não | '[]'::jsonb |
| tasks | created_at | timestamp without time zone | não | now() |
| tasks | updated_at | timestamp without time zone | não | now() |
| tasks | legacy | boolean | não | false |
| users | id | uuid | sim | gen_random_uuid() |
| users | role | text | sim | 'tecnico'::text |
| users | created_at | timestamp without time zone | não | now() |
| users | updated_at | timestamp without time zone | não | now() |
| users | ativo | boolean | sim | true |
| users | permissions | jsonb | não | '[]'::jsonb |
| users | legacy | boolean | não | false |
| users | theme_preference | text | sim | 'classic'::text |
| vessels | id | uuid | sim | gen_random_uuid() |
| vessels | status | text | sim | 'aberta'::text |
| vessels | valor_total | numeric(12,2) | não | '0'::numeric |
| vessels | valor_recebido | numeric(12,2) | não | '0'::numeric |
| vessels | arquivos_associados | jsonb | não | '[]'::jsonb |
| vessels | progresso | integer | não | 0 |
| vessels | created_at | timestamp without time zone | não | now() |
| vessels | updated_at | timestamp without time zone | não | now() |
| vessels | valor_sinal | numeric(12,2) | não | '0'::numeric |

**Limite:** os valores representam o banco PostgreSQL local consultado em 08/12/2026. Não certificam a base remota/de produção e não foram alterados.


## 60. Reconciliação de tabela órfã — financial_status_history

A investigação complementar resolveu a pendência de uso da tabela física `financial_status_history`:

- A tabela foi criada pela migração `0021_financial_refactor.sql`.
- Não há referência ao nome em código TypeScript/TSX/JavaScript atual; a única ocorrência no repositório é a própria migração que a cria.
- A consulta ao catálogo não encontrou trigger ligado à tabela.
- A busca em funções PL/pgSQL do schema public não encontrou função que referencie a tabela.
- Não foi identificada rotina de aplicação que a leia ou escreva.
- A tabela continua presente no PostgreSQL local e não está declarada em `schema.ts` nem incluída em DATA_TABLES.

**Conclusão:** no código e catálogo local observados, a tabela é aparentemente órfã/legada. Não remover automaticamente: pode haver consumidor externo, relatório SQL, BI ou job fora do repositório. Antes da reconstrução, decidir formalmente se o histórico de status financeiro será substituído por ledger/eventos atuais ou preservado e migrado.

### Pendência adicional

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-150 | Confirmar ausência de consumidores externos de financial_status_history e decidir retenção/migração/arquivamento | P1 | Sem consumidor interno, trigger ou função encontrado; consumidor externo não verificado |

**Evidências:** `src/db/migrations/0021_financial_refactor.sql`; varredura estática de código; catálogo `pg_trigger` e `pg_proc` em transação READ ONLY.

**Limite:** não foram consultados BI, scripts externos, jobs do VPS ou dados da tabela; nada foi apagado.



## 61. Auditoria adicional — configuração administrativa, contas a pagar e numeração de documentos

Esta etapa retomou a inspeção direta de handlers que sustentam administração, propostas, financeiro, OS e protocolos. Foram lidos integralmente `settings.ts`, `proposals.ts`, `payables.ts`, `receivables.ts` e `protocols.ts`; `finance.ts` e `service-orders.ts` foram lidos parcialmente nesta rodada, sem reexecutar rotas ou alterar dados.

### 61.1 Configurações administrativas — superfície dinâmica

**Observado em `src/server/routes/settings.ts`:**
- `GET /:type` exige autenticação, mas aceita qualquer valor de `:type`; apenas o tipo `email` recebe sanitização por `toSafeEmailConfig`. Os demais tipos retornam o JSON persistido sem uma allowlist explícita.
- `PUT /:type` exige papel admin. Para qualquer tipo diferente de `email`, persiste o corpo recebido diretamente em `app_configs.data` e retorna o mesmo corpo.
- A rota de e-mail valida host, porta, remetente e credencial conforme o gateway esteja ativo; o retorno usa configuração sanitizada.
- O endpoint de teste SMTP envia mensagem real para o endereço fornecido. Não foi acionado.

**Risco/decisão:** a configuração dinâmica é uma superfície administrativa ampla. A reconstrução deve ter catálogo fechado de chaves, schema de validação por configuração, separação entre configuração pública e segredo, auditoria de alteração e DTO de leitura explícito. Configurações desconhecidas devem retornar 404/400 em vez de serem criadas implicitamente.

### 61.2 Contas a pagar — leitura com efeito colateral e baixa concorrente

**Observado em `src/server/routes/payables.ts`:**
- A função `summary(id)`, chamada por GET de coleção e GET paginado, consulta lançamentos e atualiza `accounts_payable.status` quando o status derivado diverge do persistido. Portanto, uma operação HTTP GET pode gravar no banco.
- A listagem percorre as contas e chama `summary` individualmente, gerando padrão N+1 de consultas e possíveis UPDATEs durante leitura.
- A baixa valida o saldo calculado e depois insere `financial_entries`, mas não envolve a leitura do saldo e a inserção em uma transação com lock por conta. Duas baixas concorrentes podem validar o mesmo saldo e exceder o valor original.
- O cancelamento exige motivo no corpo, porém o handler atualiza somente status e timestamp; o motivo não é persistido nesse caminho. Também não verifica se já existem baixas vinculadas antes de cancelar.
- O cálculo do total pago usa soma de lançamentos por `contaPagarId`; a regra não filtra explicitamente estornos ou lançamentos inativos no helper apresentado.

**Risco/decisão:** mover a reconciliação para comando explícito/transacional ou job idempotente; tornar GET estritamente read-only; serializar baixas por conta com lock e revalidar saldo dentro da transação; impedir cancelamento incompatível com pagamentos e persistir motivo/autoria; formalizar semântica de estorno.

### 61.3 Recebíveis — emissão de recibo e idempotência concorrente

**Observado em `src/server/routes/receivables.ts`:**
- A baixa de recebível usa transação e advisory lock derivado do ID da conta, calcula pagamentos ativos e impede exceder o valor original com tolerância de 0,009; grava lançamento e pagamento, recalcula status e reconcilia prontidão da OS dentro da transação.
- A emissão de recibo primeiro consulta se já existe recibo para o pagamento; se não existir, gera número por contagem de recibos do ano e insere o novo recibo.
- A verificação de existência e a geração do número não estão serializadas por uma chave idempotente/lock nesta rota. Requisições simultâneas podem disputar o mesmo pagamento e/ou número sequencial; o índice único pode rejeitar uma delas, mas o handler não trata conflito com retorno do recibo já criado.
- A listagem não paginada carrega todos os recebíveis, propostas e OS e faz consulta de pagamentos por conta; a rota paginada reduz o padrão N+1 para pagamentos, mas ainda carrega todas as propostas e OS para montar os mapas.

**Risco/decisão:** recibo precisa de chave idempotente única por pagamento, alocador transacional por ano e tratamento de conflito; consultas devem buscar somente IDs relacionados à página e agregar pagamentos no banco. A baixa de recebível é um exemplo de transação mais robusta a preservar, mas ainda requer testes concorrentes e de estorno.

### 61.4 Propostas — precisão monetária e concorrência de numeração

**Observado em `src/server/routes/proposals.ts`:**
- `calculateProposalValues` converte quantidade e preço para JavaScript `Number`, calcula subtotal em ponto flutuante e só depois serializa o resultado para persistência decimal.
- O número da proposta é calculado pela quantidade de propostas criadas no ano mais uma constante inicial; a renovação repete a lógica por contagem. Não há lock/sequence explícita no trecho observado.
- A rota de criação aceita um número informado pelo cliente (`data.numero`) e persiste a proposta; a unicidade do número da proposta não aparece entre as constraints/índices únicos físicos listados na seção 17.5.
- O aceite/documento é armazenado em fluxo separado; esta rodada não executou upload nem registrou aceite.

**Risco/decisão:** adotar decimal exato no domínio, validar escala/moeda e centralizar numeração em allocator transacional com unicidade física; impedir número arbitrário sem política explícita e registrar snapshot imutável dos valores aceitos.

### 61.5 Protocolos e escopo de envio externo

**Observado em `src/server/routes/protocols.ts`:**
- A numeração de protocolo usa advisory lock por ano e calcula o maior número existente, estratégia mais segura contra concorrência que a contagem simples observada em propostas/recibos.
- O helper de criação de entrega só cria tarefa quando todos os documentos externos obrigatórios estão aprovados e existem arquivos finais aprovados correspondentes; tenta atribuir automaticamente apenas quando existe exatamente um usuário elegível.
- O envio de e-mail de protocolo aceita destinatário informado no corpo ou resolve o endereço do cliente/embarcação. A ação exige permissão de registrar envio/resposta externa.
- O fluxo persiste entidades de remessa/resposta/eventos e anexos; não foi executado envio real nem confirmado recebimento externo.

**Decisão:** manter o registro de evidência e estado do envio, distinguir mensagem solicitada, aceita pelo SMTP e comprovadamente recebida; restringir override de destinatário por política, registrar destinatário final e autoria no evento de protocolo.

### 61.6 Pendências adicionadas

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-151 | Tornar GET de contas a pagar read-only e eliminar N+1/reconciliação com UPDATE durante consulta | P1 | Efeito colateral de leitura confirmado estaticamente |
| PEND-152 | Serializar baixa/cancelamento de contas a pagar, validar saldo dentro da transação, bloquear conta cancelada, impedir bypass pelo CRUD genérico de financial_entries, tratar estornos no cálculo e persistir motivo/autoria | P0 | Baixa sem lock/transação; GET recalcula status; cancelamento pode ser sobrescrito; POST/PUT/DELETE genéricos aceitam contaPagarId sem as mesmas proteções; soma não filtra isStorno |
| PEND-153 | Tornar emissão de recibos idempotente e numerar por allocator transacional com tratamento de concorrência | P1 | Consulta-antes-de-inserir e contagem anual sem lock observadas |
| PEND-154 | Substituir cálculo monetário de propostas por decimal exato e alocador transacional de número | P0 | Uso de Number e numeração por contagem observados |

**Limites desta etapa:** inspeção estática dos handlers indicados; nenhum endpoint foi chamado, nenhuma mensagem/e-mail foi enviada, nenhum pagamento/recibo/proposta foi criado, e nenhum dado ou serviço foi alterado. As hipóteses de concorrência precisam ser reproduzidas em banco descartável antes de afirmar impacto observado em produção.

## 62. Auditoria de autorização por proprietário — biblioteca documental

A leitura integral de `src/server/routes/document-library.ts` encontrou uma divergência relevante entre a existência de proprietário no modelo de dados e a aplicação efetiva desse escopo nas consultas de leitura.

### 62.1 Comportamento observado

- O router aplica `requireAuth` globalmente e, nas rotas de conteúdo, verifica `hasModuleAccess(user, "documents")`.
- `GET /overview` consulta todas as pastas e todos os arquivos não enviados à lixeira, sem filtrar por `ownerUserId` do usuário autenticado.
- `GET /folders/:id` carrega uma pasta pelo ID e retorna subpastas/arquivos sem validar que o proprietário pertence ao usuário ou que ele tem autorização explícita de compartilhamento.
- `GET /files/:id/content` verifica autenticação, acesso ao módulo e existência do arquivo, mas não valida proprietário nem ACL do arquivo antes de transmitir os bytes.
- A criação de pasta e upload aplicam verificações de proprietário; isso não compensa a ausência do mesmo controle nas rotas de leitura/download.
- A lixeira, restauração e exclusão definitiva têm restrição administrativa, mas isso não isola o conteúdo normal entre usuários.

### 62.2 Impacto

**[ACHADO ESTÁTICO P0]** Qualquer usuário autenticado com acesso ao módulo `documents` pode potencialmente listar, abrir e baixar arquivos pertencentes a outros usuários, bastando conhecer/obter o ID ou navegar pelo overview que já retorna a coleção global. O campo `ownerUserId` não está sendo usado como barreira de confidencialidade nas rotas de leitura observadas.

Não foi feito acesso com contas distintas nem download de arquivos reais. A exposição é derivada diretamente da ausência de filtro/ACL nos handlers, não de teste de exploração em runtime.

### 62.3 Correção obrigatória na reconstrução

1. Definir modelo explícito de ACL: proprietário, compartilhamento individual/grupo, papel e escopo institucional.
2. Centralizar `authorizeDocumentRead(user, file/folder)` e aplicá-lo em overview, listagem de pasta, metadados, conteúdo, download, lixeira e busca.
3. Filtrar no SQL antes de retornar metadados; não carregar coleção global para filtrar somente no frontend.
4. Validar recursivamente a herança de acesso entre pastas e arquivos, inclusive quando a pasta pai é compartilhada/revogada.
5. Usar respostas 404 para recursos fora do escopo quando necessário para evitar enumeração de IDs.
6. Registrar auditoria de leitura/download para documentos classificados como restritos.
7. Criar testes de integração com pelo menos dois proprietários, administrador, usuário sem módulo e compartilhamento explícito; testar listagem, acesso direto por ID, download e revogação.

### 62.4 Pendência adicional

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-155 | Aplicar isolamento por proprietário/ACL em overview, pastas e download da biblioteca documental | P0 | Runtime isolado: técnico sem ownership recebeu 200 em overview, detalhe de pasta e download de conteúdo da biblioteca; exposição reproduzida. |

**Evidências:** `src/server/routes/document-library.ts` — `guardAccess`, `GET /overview`, `GET /folders/:id`, `GET /files/:id/content`, comparados com `canWriteFolder` e as verificações de proprietário em upload.

**Limites:** inspeção estática; nenhum arquivo foi baixado, compartilhado, alterado ou excluído; nenhuma permissão foi modificada.

## 63. Auditoria de uploads legados e escopo da agenda de equipe

A leitura integral de `src/server/routes/uploads.ts` e `src/server/routes/tasks.ts`, em conjunto com a rota de resumo do dashboard, identificou dois contratos de autorização que precisam ser explicitados na reconstrução.

### 63.1 Upload/download genérico sem autorização por recurso

**Observado em `src/server/routes/uploads.ts`:**
- `POST /` exige somente `requireAuth`; aceita arquivo até 25 MB e extensões documentais/técnicas listadas, grava em diretório global `uploads` e retorna o nome original e a URL.
- O handler não exige permissão de módulo/ação, não recebe um identificador de entidade proprietária e não cria metadado de propriedade/ACL.
- `GET /files/:filename` exige somente autenticação; normaliza o nome com `path.basename` e impede traversal de diretório, mas não verifica se o usuário tem acesso à OS, proposta, protocolo, compromisso ou outro registro que referencia o arquivo.
- A validação é por extensão do nome original; não há inspeção de magic bytes no handler.

**Impacto:** autenticação impede acesso anônimo, mas não impede que um usuário autenticado obtenha/descubra a URL de arquivo de outro módulo ou usuário e faça download. A proteção contra path traversal não equivale a autorização por objeto. O armazenamento global também não permite reconstruir ACL confiável a partir do próprio arquivo.

**Requisito:** substituir URL global previsível por serviço de storage com metadados obrigatórios (owner, entidade, categoria, ACL, hash, MIME detectado, tamanho, autor e retenção). Todo download deve autorizar a entidade de origem no servidor. O endpoint de upload deve receber contexto autorizado e não aceitar arquivo órfão sem política de retenção/quarentena.

### 63.2 Agenda e tarefas — política de visibilidade não uniforme

**Observado em `src/server/routes/tasks.ts`:**
- `GET /agenda` exige autenticação no handler; o bootstrap monta `/api/tasks` sob `requireModuleAccess("tasks")`, mas a rota não filtra o resultado ao usuário atual nem aplica autorização por colaborador.
- A consulta carrega todas as OS, itens, usuários, embarcações e clientes; a resposta inclui equipe ativa e itens agendados com responsável, descrição, OS, embarcação, cliente, local, contato e observações.
- O parâmetro `employeeId` funciona como filtro opcional, não como restrição de autorização; o chamador pode omiti-lo ou indicar outro colaborador.
- `GET /` também retorna todas as tarefas legadas para qualquer usuário com acesso ao módulo `tasks`; não há filtro por responsável no handler.
- Em contraste, `dashboard.ts` restringe OS e documentos de técnicos às OS atribuídas e limita informações financeiras aos papéis de gestão.

**Classificação:** lacuna de política/consistência P1. A agenda de equipe pode ser intencionalmente compartilhada, mas essa decisão não está codificada como permissão específica e diverge do escopo mais restrito do dashboard e de outras rotas. Não declarar exposição indevida sem aprovação da política funcional.

**Requisito:** definir explicitamente quem pode consultar agenda coletiva, dados de contato/local e tarefas legadas; aplicar autorização por módulo e campo, e impor escopo de colaborador no backend quando a política for individual.

### 63.3 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-156 | Vincular upload/download legado a entidade, proprietário e ACL; validar autorização do recurso antes de transmitir bytes | P0 | Handlers exigem sessão, mas não autorizam objeto/módulo de origem |
| PEND-157 | Formalizar e aplicar política de visibilidade da agenda e tarefas; proteger employeeId e campos operacionais por autorização server-side | P1 | Consulta global para usuário autenticado observada; intenção de compartilhamento não confirmada |

**Evidências:** `src/server/routes/uploads.ts` — POST upload e GET files; `src/server/routes/tasks.ts` — GET agenda e GET coleção; `src/server/routes/dashboard.ts` — filtragem por OS atribuída e módulos.

**Limites:** nenhum arquivo foi enviado/baixado; nenhum registro de agenda/tarefa foi consultado em dados operacionais; nenhuma permissão ou dado foi alterado.

## 64. Integridade de encerramento e campos financeiros derivados da embarcação

A leitura integral de `src/server/routes/vessels.ts` identificou que o endpoint de atualização de embarcação combina campos cadastrais, indicadores financeiros e transição de encerramento no mesmo comando.

### 64.1 Campos financeiros editáveis pelo módulo cadastral

- `PUT /:id` exige a permissão de cadastro de clientes/embarcações/propostas.
- O corpo pode atualizar diretamente `valorTotal`, `valorRecebido` e `valorSinal`, convertendo os valores recebidos para string, sem validação explícita de número finito, escala ou não negatividade no handler.
- A mesma permissão também atualiza `progresso` diretamente.
- O fluxo financeiro de recebimento, por outro lado, atualiza `vessels.valor_recebido` a partir dos pagamentos ativos relacionados à embarcação; portanto, existe mais de um caminho de escrita para um campo que representa total recebido.
- A regra de conclusão da embarcação calcula saldo a partir de `accounts_receivable` e `payments`, não do campo `valorRecebido`. Isso reduz o risco de esse campo isolado liberar o encerramento, mas mantém risco de divergência em telas, relatórios e integrações que o utilizem.

**Decisão:** valores financeiros derivados devem ser calculados pelo ledger/recebíveis, não editáveis pelo CRUD cadastral. Se houver ajuste inicial/legado, deve existir comando financeiro específico, com motivo, autoria, trilha e reconciliação; progresso deve ser derivado de estados de domínio ou ter política explícita.

### 64.2 Encerramento da embarcação — validação fora de transação

- Quando o corpo solicita `status = "concluida"`, o handler consulta OS ativas, documentos/versões e saldos de recebíveis, e só depois executa o UPDATE da embarcação.
- As consultas e o UPDATE não estão agrupados em transação com lock ou mecanismo de concorrência otimista.
- A regra pode sofrer condição de corrida: uma OS, documento ou obrigação financeira pode mudar entre a leitura dos bloqueios e a gravação do status final.
- O handler não demonstra que novas operações comerciais/OS ficam bloqueadas depois da conclusão da embarcação; esse comportamento precisa ser especificado no domínio.

**Decisão:** implementar comando `ConcluirEmbarcação` transacional, revalidando todos os invariantes no mesmo snapshot/lock e impedindo novas operações incompatíveis enquanto concluída; reabertura deve ser evento explícito com motivo e trilha.

### 64.3 Pendências adicionais

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-158 | Remover escrita cadastral direta de valorRecebido/valorTotal/valorSinal e centralizar ajustes no domínio financeiro | P0 | Escrita concorrente de valorRecebido por CRUD e fluxo de recebimento confirmada estaticamente |
| PEND-159 | Tornar conclusão/reabertura de embarcação uma transição transacional com revalidação de OS, documentos e recebíveis | P0 | Verificações e UPDATE separados no handler; concorrência não reproduzida |

**Evidências:** `src/server/routes/vessels.ts` — `PUT /:id`, validação de status concluída e mapeamento de `valorTotal/valorRecebido/valorSinal/progresso`; `src/server/routes/receivables.ts` — atualização derivada de `vessels.valor_recebido`.

**Limites:** nenhuma embarcação foi atualizada ou concluída; não houve teste concorrente nem consulta a registros operacionais.

## 65. Busca global — escopo por módulo versus escopo por recurso

A leitura integral de `src/server/routes/search.ts` mostrou que a busca aplica permissões de módulo, mas não replica o escopo por OS/recurso utilizado em outras partes do sistema.

### 65.1 Comportamento observado

- A rota exige autenticação e limita o tamanho da consulta e o limite de resultados.
- Clientes, embarcações, propostas e protocolos são consultados quando o usuário possui acesso aos respectivos módulos.
- Para `service-orders`, a rota pesquisa todas as OS por número/ID e todos os documentos por título, sem filtrar as OS atribuídas ao usuário ou verificar propriedade/participação no dossiê.
- Os resultados de documentos retornam ID, título e rótulo de tipo, sem verificar se o usuário pode abrir o documento específico.
- O endpoint limita o total final, mas isso não substitui a autorização por objeto.

### 65.2 Implicação

Um usuário com acesso ao módulo de OS, mas sem atribuição a determinada OS, pode receber metadados de OS/documentos fora de seu escopo funcional. A consequência observada nesta rota é exposição de identificadores, títulos e status; a possibilidade de abrir o recurso depende dos controles das rotas de detalhe e conteúdo e não foi testada nesta etapa.

### 65.3 Requisito e pendência

A busca deve reutilizar o mesmo serviço central de autorização por recurso usado no detalhe da OS e na biblioteca documental. O filtro de escopo deve ocorrer no SQL, antes da limitação/paginação, para não revelar nem a existência de recursos não autorizados.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-160 | Aplicar autorização por OS/documento na busca global, alinhada ao escopo do detalhe e do dossiê | P1 | Consulta global de OS/documentos por permissão de módulo observada; exploração em runtime não realizada |

**Evidência:** `src/server/routes/search.ts` — blocos condicionais `hasModuleAccess(..., "service-orders")`, consultas de `service_orders` e `documents`.

**Limite:** nenhum termo foi pesquisado com usuário real; nenhum dado operacional foi acessado; nenhum recurso foi alterado.

## 66. Autenticação, sessão e proteção contra tentativas de login

A leitura de `src/server/routes/auth.ts` e `src/server/auth.ts` identificou mecanismos úteis de autenticação, mas também lacunas de robustez que precisam entrar nos requisitos de reconstrução.

### 66.1 Controles existentes

- Senhas são verificadas e geradas com Argon2.
- O login normaliza o e-mail e aplica bloqueio após oito tentativas na janela de quinze minutos, por combinação de IP e e-mail.
- Usuários inativos são impedidos de autenticar; usuários com senha temporária expirada são bloqueados.
- `requireAuth`, `requireRole`, `requirePermission` e os guards de módulo recarregam o usuário do banco e verificam o estado ativo em cada requisição protegida.
- Logout destrói a sessão e limpa o cookie `connect.sid`.

### 66.2 Lacunas observadas e itens ainda dependentes da configuração global

- O limitador de login é um `Map` em memória do processo: não coordena instâncias, reinicia com o processo e não possui rotina de limpeza global das chaves antigas. Logo, não constitui rate limit distribuído.
- O fluxo de login atribui `userId` e `userRole` à sessão existente sem chamar `req.session.regenerate`. A rotação do identificador após autenticação não está implementada neste handler; é necessário validar a configuração do middleware e o risco de session fixation.
- A rota `PUT /me` permite trocar a senha com a sessão autenticada, sem exigir senha atual nem etapa adicional de reautenticação. A política pode ser aceitável em alguns produtos, mas deve ser explícita e protegida contra sessão abandonada.
- O reset administrativo retorna a senha temporária em texto claro no corpo HTTP ao administrador solicitante, além de persistir apenas o hash. Não foi capturada nenhuma resposta real nem senha; o achado é sobre o contrato do handler.
- O reset define expiração de 24 horas, mas o fluxo observado não exige troca obrigatória no primeiro login; a senha temporária pode ser usada durante a validade.
- O bootstrap `server.ts` usa store PostgreSQL (`user_sessions`), cookie HttpOnly e validade de 24 horas; `secure` depende de `COOKIE_SECURE=true`, não declara `sameSite`, e `trust proxy` só é habilitado por `TRUST_PROXY=true`. Em produção, `SESSION_SECRET` é obrigatório; fora de produção há fallback literal `development-only-secret`. O middleware não mostra proteção CSRF dedicada nem rotação periódica de sessão. A tabela física `user_sessions` não está representada no schema Drizzle, conforme seção 17.

### 66.3 Requisitos de reconstrução

Adotar rate limit compartilhado e bounded, rotação de sessão no login/elevação de privilégio, cookies seguros, proteção CSRF conforme estratégia de autenticação, reautenticação para troca de credenciais, fluxo de reset de uso único sem senha em resposta/log e revogação de sessões após reset/bloqueio. Incluir testes para brute force distribuído, fixation, logout, usuário desativado e reset expirado.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-161 | Implementar rate limit distribuído, bounded e observável para autenticação | P1 | Limitador local em memória confirmado |
| PEND-162 | Rotacionar ID de sessão no login e endurecer cookie/store/CSRF/invalidação de sessão | P0 | Regeneração ausente no handler; server.ts usa store PostgreSQL, cookie HttpOnly de 24h, Secure condicionado a COOKIE_SECURE e não declara SameSite; segredo de desenvolvimento tem fallback literal |
| PEND-163 | Redesenhar reset e troca de senha com reautenticação, uso único e sem retorno de segredo temporário em texto claro | P1 | Contrato de reset retorna senha temporária e PUT /me não exige senha atual |

**Evidências:** `src/server/routes/auth.ts` — login, logout, `GET/PUT /me`; `src/server/auth.ts` — guards de autenticação, papel, permissão e módulo.

**Limites:** nenhum login foi tentado, senha redefinida ou sessão real inspecionada.

## 67. Gestão de usuários — autorização de diretório e consistência das permissões

A leitura de `src/server/routes/users.ts` identificou comportamento de diretório compartilhado e escrita de permissões administrativas.

### 67.1 Contratos observados

- `GET /` exige autenticação. Administradores recebem usuários serializados; os demais recebem diretório de usuários ativos com ID, nome, cargo, papel e avatar, sem e-mail nem permissões.
- A rota carrega todos os registros de usuários antes de filtrar/serializar; a projeção SQL não limita as colunas buscadas.
- Criação, edição e reset de senha exigem papel admin.
- A criação inicializa permissões por papel e garante a permissão de execução de entregas para cargo “entregador”.
- A edição permite alterar papel, cargo, estado ativo e permissões; impede o administrador de desativar a própria conta ou rebaixar o próprio papel.
- Alterações de permissões e reset de senha geram eventos na tabela `document_library_audit`, misturando trilha de acesso a módulos com auditoria nomeada para biblioteca documental.
- A atualização de usuário e a gravação do evento de auditoria não estão agrupadas em uma transação no handler.
- O endpoint de reset retorna a senha temporária em texto claro ao solicitante; o valor não deve ser registrado em logs ou material de auditoria.

### 67.2 Requisitos

Separar diretório público interno de dados administrativos, projetar colunas no SQL, definir se todos os usuários autenticados podem consultar o diretório e quais campos são compartilhados. Criar tabela/event stream de auditoria administrativa genérica, com transação/outbox para não perder eventos. Validar papel e permissões por allowlist e registrar autoria, motivo e diff sem segredos.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-164 | Projetar somente colunas necessárias no diretório e formalizar política de visibilidade de usuários | P2 | Consulta global com SELECT completo e filtro posterior observados |
| PEND-165 | Tornar alteração administrativa e trilha de auditoria atômicas e separar auditoria de usuários da auditoria documental | P1 | UPDATE/INSERT sequenciais sem transação e tabela document_library_audit reutilizada |

**Evidências:** `src/server/routes/users.ts` — GET coleção, POST, PUT e reset; `src/server/serializers.ts` — `serializeUser`.

**Limites:** nenhuma conta foi criada, editada, bloqueada ou resetada.

## 68. Compromissos e pendências — coleções globais, notificações e anexos

A leitura integral de `src/server/routes/commitments.ts` e `src/server/routes/critical_pendings.ts` revelou autorização inconsistente entre leitura, edição e exclusão.

### 68.1 Compromissos

- `GET /` exige autenticação no handler e o bootstrap protege `/api/commitments` com `requireModuleAccess("commitments")`; dentro desse módulo, retorna todos os compromissos, embarcações, usuários e anexos, sem filtrar por destinatário, responsável ou papel.
- A criação e anexos exigem papel admin. O criador valida usuários destinatários, mas não valida no handler a existência/estado da embarcação antes da inserção (a integridade final depende das FKs).
- A atualização permite admin editar todos os campos; o responsável pode alterar somente status. A autorização é verificada após buscar o registro.
- A mudança de status grava o compromisso e depois insere notificações em operação separada, sem transação/outbox. Falha na notificação pode produzir resposta de erro após a alteração principal já estar persistida.
- O status é validado, mas campos como destinatários, prioridade, responsável, título e embarcação não recebem schema de validação completo na atualização.
- A exclusão de anexo remove primeiro o metadado e tenta apagar o arquivo físico; erros de remoção são ignorados. Pode haver arquivo órfão se o unlink falhar.
- A exclusão de compromisso remove apenas a linha principal; a integridade e destino de anexos/notificações dependem das regras físicas de FK, não explicitadas pelo handler.
- Upload aceita até dez PDFs de 25 MB cada e grava no diretório global `uploads`; o acesso aos bytes usa endpoint legado de upload, cuja autorização por objeto já está registrada na seção 63.

### 68.2 Pendências críticas

- `GET /api/critical-pendings` retorna toda a tabela para qualquer usuário com acesso ao módulo `commitments` (guard aplicado no bootstrap), sem escopo de atribuição no handler.
- A intenção de que “pendências críticas” sejam globais não foi confirmada por regra funcional; por isso a classificação abaixo separa lacuna de autorização confirmada de política ainda pendente.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-166 | Definir e aplicar escopo de leitura dos compromissos por destinatário/responsável/papel | P1 | Coleção global para usuários com acesso ao módulo commitments; política por recurso não aplicada |
| PEND-167 | Tornar gravação de compromisso, notificações e anexos atômica/idempotente; validar campos e relações e preservar o ID criado em retry | P1 | POST grava compromisso e notificações/upload em chamadas separadas; falha após INSERT deixa modal sem ID e retry pode criar compromisso duplicado |
| PEND-168 | Definir ACL de leitura para pendências críticas e filtrar por atribuição conforme política aprovada | P1 | Guard global de módulo commitments existe; SELECT sem escopo por registro observado |

**Evidências:** `src/server/routes/commitments.ts` — GET, POST, PUT, anexos e DELETE; `src/server/routes/critical_pendings.ts` — GET coleção.

**Limites:** nenhum compromisso, notificação ou anexo foi criado, consultado com dados reais ou removido.

## 69. Catálogo de serviços e dashboard — validação monetária e isolamento por escopo

A leitura de `src/server/routes/services.ts` e `src/server/routes/dashboard.ts` encontrou dois padrões que afetam a integridade e o custo de consultas.

### 69.1 Catálogo de serviços

- `GET /` retorna o catálogo inteiro a qualquer usuário autorizado pelo mount `/api/services`, que exige ao menos registrations ou proposals, incluindo valor padrão e serviços inativos.
- Criar, editar e desativar exigem a permissão `CADASTRAR_CLIENTES_EMBARCACOES_PROPOSTAS`.
- A função `asNonNegativeMoney` aplica `Math.max(0, Number(value) || 0)`: entradas negativas, inválidas e não numéricas são silenciosamente convertidas para zero; valores infinitos podem permanecer como Infinity e falhar na persistência/serialização.
- A verificação de nome duplicado é feita por SELECT e comparação em memória antes do INSERT, sem constraint única garantida nesta rota; duas criações concorrentes podem passar pela verificação.
- O DELETE é soft delete (marca `ativo=false`), preservando histórico.

**Requisito:** validação decimal estrita com erro 400, constraint única normalizada para nome, política explícita de visibilidade de preço e filtro padrão de serviços ativos nos consumidores.

### 69.2 Dashboard

- O endpoint lê coleções completas de embarcações, OS, itens, documentos, agendas, usuários, recebíveis, pagamentos, propostas e entregas em paralelo.
- Depois filtra parte dos dados em memória: gestão vê todas as OS; demais usuários veem OS com itens atribuídos a si.
- O filtro de atribuição do dashboard não é aplicado na query SQL, aumentando leitura de dados e superfície de exposição em memória.
- `deadlines` e `teamWorkload` são incluídos na resposta sem condicionamento explícito a `canViewOrders`; para não gestores, a agenda é limitada a OS atribuídas, mas a resposta não exige o módulo de OS.
- Métricas principais são condicionadas por acesso a módulo; informações financeiras detalhadas são entregues apenas a admin/financeiro.
- A consulta de dados financeiros completos ocorre mesmo quando o usuário não tem acesso ao módulo financeiro, embora os valores não sejam devolvidos nas métricas nesse caso.

**Requisito:** aplicar escopo e projeção no SQL, condicionar cada bloco da resposta ao módulo e papel correspondente e evitar carregar dados financeiros para usuários sem permissão. Medir plano/latência e adicionar testes de autorização por papel e atribuição.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-169 | Validar valores monetários de serviço sem coerção silenciosa e garantir unicidade concorrente do nome | P1 | Conversão permissiva e verificação prévia em memória observadas |
| PEND-170 | Aplicar filtros e projeções no SQL do dashboard e condicionar deadlines/teamWorkload ao módulo autorizado | P1 | SELECT global e filtro em memória; blocos sem gate de módulo explícito |

**Evidências:** `src/server/routes/services.ts` — normalização, GET/POST/PUT/DELETE; `src/server/routes/dashboard.ts` — consultas paralelas, filtros e montagem da resposta.

**Limites:** nenhuma consulta de negócio foi executada, serviço alterado ou dashboard acessado com usuário real.

## 70. Cadastros de clientes e certificadoras — exposição de dados e concorrência de duplicidade

A leitura integral de `src/server/routes/clients.ts` e `src/server/routes/certifiers.ts` confirmou que os endpoints de leitura são acessíveis a usuários com os módulos institucionais correspondentes e retornam os registros completos, sem escopo por carteira/atribuição.

### 70.1 Clientes

- `GET /` e `GET /list` exigem autenticação no handler; o bootstrap também exige acesso a pelo menos um dos módulos `registrations`, `vessels`, `proposals` ou `renewals`. Dentro desse conjunto de módulos, retornam todos os campos de clientes, incluindo responsável, e-mail, telefone, WhatsApp, CPF/CNPJ e endereço.
- A listagem paginada aceita busca por nome, responsável, e-mail e documento; o guard de módulo é aplicado no bootstrap, mas não há escopo de carteira/atribuição.
- Criação e edição exigem a permissão de cadastro e validam CPF/CNPJ por dígitos verificadores.
- O nome duplicado é detectado por SELECT seguido de comparação em memória. Não há garantia concorrente nessa sequência, e a criação retorna o registro existente com HTTP 200 em vez de conflito/idempotência explicitamente documentada.
- E-mail e contatos não recebem validação de formato/normalização consistente no handler.
- A edição substitui vários campos por null quando ausentes/falsy, de modo que atualização parcial pode apagar dados não enviados; o contrato se comporta mais como PUT substitutivo do que PATCH.

### 70.2 Certificadoras

- `GET /` retorna os dados de contato de certificadoras a qualquer usuário com acesso ao módulo `registrations` (guard aplicado no bootstrap).
- Criação, edição e desativação exigem permissão de cadastro; exclusão é soft delete.
- Duplicidade de nome é verificada por leitura completa e comparação em memória, sujeita à mesma corrida concorrente.
- O handler de edição aceita valores de nome, e-mail, telefone, código e ativo sem schema de validação explícito.

### 70.3 Pendências

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-171 | Formalizar acesso ao cadastro completo de clientes e aplicar escopo de carteira/atribuição além do acesso a módulo antes de expor CPF/CNPJ, contatos e endereço | P1 | Guard de módulo (registrations/vessels/proposals/renewals) existe; escopo por cliente não observado |
| PEND-172 | Garantir unicidade concorrente e contratos idempotentes/validados para clientes e certificadoras; corrigir semântica de PUT parcial | P1 | SELECT-antes-de-INSERT em memória e validação incompleta observados |

**Evidências:** `src/server/routes/clients.ts` — GET, GET /list, POST e PUT; `src/server/routes/certifiers.ts` — GET, POST, PUT e DELETE.

**Limites:** nenhum cadastro ou dado pessoal de cliente/certificadora foi consultado em runtime, criado ou alterado.

## 71. Ordens de serviço — autorização incompleta em listagens, detalhe, relatório e ações

A leitura integral de `src/server/routes/service-orders.ts` mostrou que o escopo de OS varia entre endpoints do mesmo módulo. O detalhe e o relatório merecem atenção especial porque agregam dados de várias entidades.

### 71.1 Listagens e ações de painel

- `GET /` exige autenticação no handler; o bootstrap aplica `requireModuleAccess("service-orders")`. Admin/financeiro veem todas as OS; os demais veem OS com item ou entrega atribuída. O escopo é calculado após carregar OS, propostas, embarcações, clientes, itens, usuários, entregas e remessas completos.
- `GET /list` também exige somente autenticação e filtra usuários não administrativos por itens atribuídos, mas não considera responsável técnico da OS nem atribuição de entrega, divergindo de `GET /`.
- `GET /pending-actions` retorna OS e estados de documentos em todos os grupos (entrega, revisão, correção, envio e resposta externa) a qualquer usuário com acesso ao módulo `service-orders` (guard aplicado no bootstrap), sem filtrar por atribuição.
- `GET /:id/relatorio` exige autenticação no handler e herda o guard global do módulo `service-orders`; ao contrário do detalhe, não verifica atribuição à OS nem papel de gestão antes de consultar e montar o relatório.
- `GET /:id` valida atribuição a item, responsabilidade técnica ou entrega; contudo, para técnico não gestor, filtra apenas a coleção de itens. Documentos, versões, agenda, submissões/respostas externas, protocolos, entregas, arquivos finais e eventos são carregados e retornados completos. A autorização parcial dos itens não isola os demais dados do dossiê.
- O detalhe e o relatório incluem dados derivados de proposta, embarcação e técnico responsável; o relatório ainda contém HTML gerado no servidor, cujo risco de interpolação sem escape já está registrado na seção 46.

### 71.2 Escritas e transições sem atomicidade uniforme

- A atualização de item de serviço grava o item, depois evento, notificações e possíveis transições automáticas da OS/documentos em várias operações independentes. Falha intermediária pode deixar o item alterado sem histórico/notificação ou com workflow parcialmente avançado.
- Agendamento de item também grava atribuição/data e depois atualiza status da OS, evento e notificações fora de transação.
- Revisão e aprovação técnica atualizam versão, documento, OS, evento e notificações em comandos separados, sem transação única no handler.
- `POST /:id/print-confirm` exige permissão de conclusão/entrega, mas não valida que o usuário está atribuído à entrega nem impõe que a OS esteja no estado apropriado antes de marcar impressão.
- `POST /:id/complete` valida estado e bloqueios, depois atualiza OS fora de transação; há janela de corrida entre validação e conclusão. A rota `final-review` usa transação e valida bloqueios dentro dela, sendo um padrão mais forte.
- `POST /:id/cancel` exige permissão financeira, mas não exige motivo nem valida transição permitida; status, evento e notificações são operações separadas.
- Rotas legadas de envio externo/resposta e entrega retornam HTTP 410 antes do código antigo, indicando que o fluxo atual deve usar Protocolos & Entregas. O código antigo permanece morto no arquivo e não deve ser contado como capacidade ativa.

### 71.3 Requisitos e pendências

Centralizar política de autorização por OS e por sub-recurso; aplicar SQL scoping em listagens, pending actions, relatório e cada coleção do dossiê; criar DTOs diferentes para técnico, gestão e entregador; mover transições de domínio, evento e outbox de notificação para transações; validar estados, motivo e atribuição em cada comando. Testar dois técnicos em OS diferentes e um entregador sem atribuição.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-173 | Aplicar autorização por atribuição em pending-actions e relatório da OS | P0 | Guard global service-orders existe; coleções globais e relatório sem checagem de atribuição observados |
| PEND-174 | Filtrar todas as relações do detalhe da OS conforme papel e atribuição, não apenas itens | P0 | Dossiê relacionado completo retornado a técnico atribuído parcialmente |
| PEND-175 | Unificar o escopo de GET / e GET /list, incluindo responsável técnico e entregador, com filtros no SQL | P1 | Critérios de visibilidade divergentes e filtros em memória observados |
| PEND-176 | Tornar transições, eventos e notificações de OS atômicos e validar estado/atribuição em impressão, conclusão e cancelamento | P0 | Múltiplas gravações independentes e validação fora de transação observadas |

**Evidências:** `src/server/routes/service-orders.ts` — GET coleção, pending-actions, list, detalhe, relatório, atualização/agendamento de itens, revisão/aprovação, print-confirm, final-review, complete e cancel.

**Limites:** nenhum endpoint foi executado; não houve acesso a OS real, alteração de estado, emissão de notificação ou geração de relatório.

## 72. Protocolos — autorização por OS e exposição de destinatários

A releitura integral de `src/server/routes/protocols.ts`, em conjunto com o bootstrap `server.ts`, confirmou que as rotas estão protegidas pelo módulo `protocols` e por permissões específicas nas escritas, mas as leituras não aplicam escopo por OS.

### 72.1 Leituras

- O bootstrap monta `/api/protocols` com `requireModuleAccess("protocols")`; as rotas de leitura também exigem autenticação.
- `GET /`, `GET /list` e `GET /:id` retornam protocolos e seus relacionamentos completos para qualquer usuário com acesso ao módulo, sem validar atribuição à OS, papel de gestão ou participação no protocolo.
- `GET /:id/email-recipient` retorna o e-mail do cliente/embarcação associado ao protocolo, igualmente sem autorização por OS/recurso além do guard do módulo.
- `hydrateProtocols` agrega remessas, respostas, anexos, eventos, arquivos finais e status de entrega. Portanto, a ausência de escopo não se limita ao cabeçalho do protocolo; alcança o histórico documental e evidências de envio/resposta.
- O endpoint de listagem paginada limita volume, mas não filtra por atribuição/participação.

### 72.2 Escritas e evidências externas

- A numeração usa advisory lock transacional por ano e calcula o maior número existente, preservando serialização da sequência.
- Preparação de protocolo, confirmação de envio comprovado, respostas externas, anexos finais e reenvio de correções usam transações; o fluxo preserva histórico de remessas e eventos.
- O envio de termo por e-mail exige permissão de registrar envio/resposta externa, mas aceita destinatário arbitrário no corpo antes de recorrer ao e-mail cadastrado do cliente. A rota grava evento após a tentativa e diferencia sucesso/falha do provedor.
- O fluxo de resposta externa valida que documentos pertencem à remessa atual e mantém a evolução de ciclo; o arquivo final exige protocolo aprovado, documento aprovado e ausência de arquivo final anterior.
- Os endpoints de arquivo final recebem URL/nome e metadados enviados pelo cliente HTTP; a verificação da existência, MIME real, hash e vínculo do objeto físico depende do serviço de storage, não demonstrado no handler.

### 72.3 Pendências

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-177 | Aplicar autorização por OS/participação nas listagens, detalhe e consulta de e-mail de protocolos | P1 | Runtime isolado: GET /api/protocols/:id retornou 200 para técnico sem vínculo com a OS; guard de módulo não substitui ACL por recurso. |
| PEND-178 | Restringir override de destinatário e validar proveniência/objeto/owner dos anexos de resposta, arquivos finais e comprovantes; exigir storageObjectId vinculado à OS/protocolo | P1 | Runtime isolado: ciclo sintético de resposta/arquivo final/remessa passou e duplicatas foram rejeitadas; proveniência/owner de URLs e anexos continua sem validação integral. |

**Evidências:** `server.ts` — guard de módulo protocols; `src/server/routes/protocols.ts` — GET /, GET /list, GET /:id, email-recipient, send-email, confirm-dispatch, responses, final-documents e resend.

**Limites:** nenhum protocolo foi consultado com dados operacionais, e-mail enviado ou arquivo final anexado.

## 73. Financeiro — envio de recibos e destinatário informado pelo cliente HTTP

A revisão integral de `src/server/routes/finance.ts` identificou uma superfície de envio externo que precisa ser protegida por política explícita.

### 73.1 Contrato observado

- O bootstrap exige acesso ao módulo `financial`; o router aplica `requireAuth` globalmente.
- `POST /:id/send-receipt-email` exige `FINANCEIRO_ADMINISTRACAO`, valida que o lançamento não é despesa, resolve e-mail cadastrado do cliente/embarcação e aceita `destinatarioEmail` informado no corpo como override.
- O PDF é recebido como Base64 no corpo da requisição e anexado ao e-mail; o handler não valida se o PDF corresponde ao lançamento consultado nem gera o documento a partir de dados canônicos.
- O endpoint retorna o destinatário utilizado e não grava evento de envio no ledger/auditoria exibida nesta rota.
- Não foi realizado envio real nem inspecionada mensagem de cliente.

### 73.2 Requisito e pendência

O envio deve ser um comando auditável com destinatário resolvido por regra explícita, confirmação de override quando permitido, documento gerado/assinado no servidor a partir do lançamento, hash do artefato, chave idempotente, status de provedor e trilha de envio. A reconstrução não deve aceitar PDF arbitrário como prova financeira apenas porque veio no payload.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-179 | Auditar e restringir override de destinatário e PDF arbitrário no envio de recibos; registrar trilha e idempotência | P1 | Endpoint aceita destinatário e PDF Base64 fornecidos no corpo; envio não foi executado |

**Evidência:** `src/server/routes/finance.ts` — `POST /:id/send-receipt-email`.

**Limites:** nenhum e-mail foi enviado, PDF gerado ou registro financeiro consultado em runtime.

## 74. Matriz de perímetro HTTP — guards aplicados no bootstrap e no router

A leitura direta de `server.ts` e a reconciliação dos 21 módulos montados permite distinguir o guard de módulo aplicado externamente, o guard local do router e o escopo por recurso. Esta matriz evita classificar como endpoint aberto um handler que recebe middleware global antes de entrar no router.

| Prefixo HTTP | Guard no bootstrap | Guard local predominante | Escopo por recurso observado |
|---|---|---|---|
| `/api/auth` | Nenhum guard global | Login público; `requireAuth` em /me | Sessão do próprio usuário |
| `/api/users` | Módulo settings | Admin nas escritas; leitura com diretório filtrado | Sem escopo por equipe; campos diferem por papel |
| `/api/clients` | Qualquer um: registrations, vessels, proposals, renewals | requireAuth; permissão de cadastro para escrita | Sem carteira/atribuição |
| `/api/vessels` | Qualquer um: vessels, registrations, proposals, renewals | Guards locais conforme rota | Algumas rotas por ID; escrita cadastral inclui campos financeiros derivados |
| `/api/proposals` | proposals ou renewals conforme caminho | Guards locais por ação | Fluxo comercial/aceite com exceções registradas nas seções 38 e 53 |
| `/api/tasks` | Módulo tasks | requireAuth/admin conforme ação | Agenda e tarefas sem filtro individual em algumas leituras |
| `/api/finance` | Módulo financial | requireAuth no router; permissão financeira/admin em escritas | Ledger não particionado por usuário; acesso é institucional |
| `/api/protocols` | Módulo protocols | requireAuth; permissão de envio/resposta nas escritas externas | Leituras sem escopo por OS/participação |
| `/api/critical-pendings` | Módulo commitments | requireAuth | Coleção sem filtro por atribuição |
| `/api/settings` | Módulo settings | Admin nas escritas; autenticação nas leituras | Configuração dinâmica precisa allowlist |
| `/api/upload` | Nenhum guard de módulo | requireAuth no router | Upload/download legado sem ACL por entidade |
| `/api/service-orders` | Módulo service-orders | Guards mistos: requireAuth, requireRole e requirePermission | Escopo inconsistente entre listagem, pending actions, detalhe e relatório |
| `/api/receivables` | Módulo financial | requireAuth e permissão financeira nas escritas | Contas vinculadas à OS/embarcação |
| `/api/payables` | Módulo financial | requireAuth e permissão financeira nas escritas | Sem escopo por usuário; GET summary possui efeito colateral |
| `/api/commitments` | Módulo commitments | Admin/responsável conforme ação | GET global dentro do módulo |
| `/api/certifiers` | Módulo registrations | requireAuth; permissão de cadastro nas escritas | Catálogo institucional |
| `/api/services` | Qualquer um: registrations, proposals | requireAuth; permissão de cadastro nas escritas | Catálogo institucional |
| `/api/document-library` | Módulo documents | Guards de escrita e ACL local | Lacunas por owner/ACL em rotas de leitura já registradas |
| `/api/dashboard` | Nenhum guard de módulo | requireAuth e gates de módulos dentro do resumo | Blocos deadlines/teamWorkload sem gate explícito de módulo |
| `/api/search` | Nenhum guard de módulo | requireAuth e gates por módulo dentro da busca | OS/documentos sem escopo de atribuição |
| `/api/branding` | Nenhum guard de módulo | requireAuth | Identidade institucional compartilhada |

### 74.1 Decisões arquiteturais

1. O middleware de módulo deve ser aplicado de forma declarativa e uniforme, com catálogo de políticas testável, em vez de depender de combinação implícita entre `server.ts` e router.
2. O guard de módulo não substitui autorização por objeto. Cada serviço de domínio deve oferecer `canRead(user, resource)`, `canUpdate(user, resource)` e `canExecute(user, command)`, aplicados em toda rota, inclusive relatório, busca, anexos e exportações.
3. Para endpoints sem guard global (upload, dashboard, search e branding), declarar explicitamente a política: público autenticado, módulo requerido, ou acesso institucional. Não deixar a ausência de middleware ser interpretada como decisão implícita.
4. Testes de contrato devem exercitar o mesmo usuário em rotas equivalentes: listagem, busca, detalhe, relatório, arquivo binário e ação mutável. O resultado deve respeitar o mesmo escopo.
5. O bootstrap deve falhar em teste estático/integração se um router protegido não tiver guard declarativo e se uma rota de dados sensíveis não tiver política de objeto associada.

**Evidência:** `server.ts` — 21 mounts `app.use` e respectivos middleware; routers lidos nas seções 61–73.

**Limite:** matriz derivada da composição estática dos middlewares. Nenhuma requisição HTTP foi executada para provar a resposta efetiva de cada combinação de papel/permissão.


## 75. Dicionário físico integral — todas as colunas do PostgreSQL local

A consulta de catálogo foi refeita diretamente no banco local `nautilus_db`, por `information_schema.columns`, dentro de transação `BEGIN READ ONLY` e encerrada com `ROLLBACK`. Foram consultados apenas metadados do catálogo, sem SELECT em tabelas de negócio. O resultado foi materializado temporariamente em C:\\Temp e conferido antes de ser incorporado abaixo.

**Contagem conferida:** 48 tabelas, 576 colunas, 200 NOT NULL, 376 nullable, 211 com DEFAULT e 365 sem DEFAULT. Os tipos, precisão/escala, nulabilidade e expressões DEFAULT são reproduzidos por tabela e posição física. Este catálogo representa o banco local acessado nessa execução; não comprova igualdade com produção.

[Reading 829 lines from start (total: 829 lines, 0 remaining)]

# Dicionário físico completo — PostgreSQL local (08/12/2026)

Fonte: information_schema.columns, schema public, transação BEGIN READ ONLY seguida de ROLLBACK. Nenhuma linha de dados de negócio foi consultada.

| Métrica | Quantidade |
|---|---:|
| Tabelas | 48 |
| Colunas | 576 |
| NOT NULL | 200 |
| Nullable | 376 |
| Com DEFAULT | 211 |
| Sem DEFAULT | 365 |

### accounts_payable (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | fornecedor_id | uuid | Sim | — |
| 3 | categoria_id | uuid | Sim | — |
| 4 | embarcacao_id | uuid | Sim | — |
| 5 | descricao | text | Não | — |
| 6 | valor_original | numeric(12,2) | Sim | 0 |
| 7 | vencimento | text | Sim | — |
| 8 | competencia | text | Sim | — |
| 9 | status | text | Não | 'pendente'::text |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |

### accounts_receivable (10 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | proposta_id | uuid | Não | — |
| 3 | os_id | uuid | Sim | — |
| 4 | embarcacao_id | uuid | Sim | — |
| 5 | cliente_id | uuid | Sim | — |
| 6 | valor_original | numeric(12,2) | Sim | '0'::numeric |
| 7 | status | text | Sim | 'pendente'::text |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |
| 10 | compromisso_id | uuid | Sim | — |

### app_configs (3 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | text | Não | — |
| 2 | data | jsonb | Não | — |
| 3 | updated_at | timestamp without time zone | Sim | now() |

### approved_document_files (12 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | protocolo_id | uuid | Não | — |
| 3 | resposta_id | uuid | Sim | — |
| 4 | documento_id | uuid | Não | — |
| 5 | versao_id | uuid | Sim | — |
| 6 | arquivo_url | text | Não | — |
| 7 | arquivo_nome | text | Não | — |
| 8 | tipo_mime | text | Sim | — |
| 9 | tamanho | integer | Sim | 0 |
| 10 | enviado_por_id | uuid | Sim | — |
| 11 | enviado_por_nome | text | Sim | — |
| 12 | created_at | timestamp without time zone | Sim | now() |

### certifiers (13 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | codigo_registro | text | Sim | — |
| 4 | telefone_contato | text | Sim | — |
| 5 | email | text | Sim | — |
| 6 | ativo | boolean | Não | true |
| 7 | created_at | timestamp without time zone | Sim | now() |
| 8 | updated_at | timestamp without time zone | Sim | now() |
| 9 | portal_url | text | Sim | — |
| 10 | setor_destinatario | text | Sim | — |
| 11 | endereco | text | Sim | — |
| 12 | canal_preferencial | text | Sim | — |
| 13 | instrucoes_protocolo | text | Sim | — |

### clients (10 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | email | text | Sim | — |
| 4 | telefone | text | Sim | — |
| 5 | cnpj_cpf | text | Sim | — |
| 6 | endereco | text | Sim | — |
| 7 | created_at | timestamp without time zone | Sim | now() |
| 8 | updated_at | timestamp without time zone | Sim | now() |
| 9 | whatsapp | text | Sim | — |
| 10 | responsavel | text | Sim | — |

### commitment_attachments (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | compromisso_id | uuid | Não | — |
| 3 | nome_original | text | Não | — |
| 4 | nome_fisico | text | Não | — |
| 5 | url | text | Não | — |
| 6 | tipo_mime | text | Sim | — |
| 7 | tamanho | integer | Sim | 0 |
| 8 | autor_id | uuid | Sim | — |
| 9 | created_at | timestamp without time zone | Sim | now() |

### commitments (12 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | titulo | text | Não | — |
| 3 | embarcacao_id | uuid | Não | — |
| 4 | responsavel_id | uuid | Não | — |
| 5 | vencimento | text | Não | — |
| 6 | observacoes | text | Sim | — |
| 7 | prioridade | text | Não | 'normal'::text |
| 8 | status | text | Não | 'aberto'::text |
| 9 | criado_por_id | uuid | Sim | — |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |
| 12 | destinatarios | jsonb | Sim | '[]'::jsonb |

### critical_pendings (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | tipo | text | Não | — |
| 3 | titulo | text | Não | — |
| 4 | embarcacao_nome | text | Sim | — |
| 5 | detalhe | text | Sim | — |
| 6 | urgencia | text | Sim | — |
| 7 | data | text | Sim | — |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |

### deliveries (17 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | status | text | Não | 'pendente'::text |
| 4 | data_entrega | text | Sim | — |
| 5 | meio_entrega | text | Sim | — |
| 6 | nome_recebedor | text | Sim | — |
| 7 | comprovante_url | text | Sim | — |
| 8 | comprovante_nome | text | Sim | — |
| 9 | entregue_por_id | uuid | Sim | — |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |
| 12 | data_impressao | text | Sim | — |
| 13 | impresso_por_id | uuid | Sim | — |
| 14 | responsavel_id | uuid | Sim | — |
| 15 | iniciada_em | timestamp without time zone | Sim | — |
| 16 | concluida_em | timestamp without time zone | Sim | — |
| 17 | motivo_reabertura | text | Sim | — |

### delivery_dispatch_documents (4 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | remessa_entrega_id | uuid | Não | — |
| 3 | arquivo_aprovado_id | uuid | Não | — |
| 4 | created_at | timestamp without time zone | Sim | now() |

### delivery_dispatches (14 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | delivery_id | uuid | Não | — |
| 3 | tipo | text | Não | 'parcial'::text |
| 4 | status | text | Não | 'entregue'::text |
| 5 | data_entrega | text | Não | — |
| 6 | meio_entrega | text | Não | — |
| 7 | nome_recebedor | text | Não | — |
| 8 | destino | text | Não | — |
| 9 | referencia | text | Sim | — |
| 10 | comprovante_url | text | Não | — |
| 11 | comprovante_nome | text | Não | — |
| 12 | entregue_por_id | uuid | Sim | — |
| 13 | entregue_por_nome | text | Sim | — |
| 14 | created_at | timestamp without time zone | Sim | now() |

### document_library_audit (7 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | file_id | uuid | Sim | — |
| 3 | folder_id | uuid | Sim | — |
| 4 | actor_id | uuid | Não | — |
| 5 | action | text | Não | — |
| 6 | details | jsonb | Sim | '{}'::jsonb |
| 7 | created_at | timestamp without time zone | Não | now() |

### document_library_files (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | owner_user_id | uuid | Não | — |
| 3 | folder_id | uuid | Sim | — |
| 4 | original_name | text | Não | — |
| 5 | stored_name | text | Não | — |
| 6 | mime_type | text | Sim | — |
| 7 | size | integer | Não | 0 |
| 8 | uploaded_by_id | uuid | Não | — |
| 9 | uploaded_at | timestamp without time zone | Não | now() |
| 10 | trashed_at | timestamp without time zone | Sim | — |
| 11 | trashed_by_id | uuid | Sim | — |

### document_library_folders (7 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | owner_user_id | uuid | Não | — |
| 3 | parent_id | uuid | Sim | — |
| 4 | name | text | Não | — |
| 5 | created_by_id | uuid | Não | — |
| 6 | created_at | timestamp without time zone | Não | now() |
| 7 | updated_at | timestamp without time zone | Não | now() |

### document_versions (19 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | documento_id | uuid | Não | — |
| 3 | versao | integer | Não | — |
| 4 | arquivo_nome_fisico | text | Não | — |
| 5 | arquivo_nome_original | text | Não | — |
| 6 | tamanho | integer | Sim | 0 |
| 7 | tipo_mime | text | Sim | — |
| 8 | autor_id | uuid | Sim | — |
| 9 | autor_nome | text | Sim | — |
| 10 | data | text | Sim | — |
| 11 | comentario | text | Sim | — |
| 12 | origem | text | Não | 'vistoria'::text |
| 13 | situacao_revisao | text | Sim | 'pendente'::text |
| 14 | situacao_aprovacao | text | Sim | 'pendente'::text |
| 15 | aprovado_por_id | uuid | Sim | — |
| 16 | aprovado_em | text | Sim | — |
| 17 | created_at | timestamp without time zone | Sim | now() |
| 18 | updated_at | timestamp without time zone | Sim | now() |
| 19 | pdf_url | text | Sim | — |

### documents (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | titulo | text | Não | — |
| 4 | tipo | text | Não | 'outro'::text |
| 5 | status | text | Não | 'em_elaboracao'::text |
| 6 | versao_atual | integer | Sim | 0 |
| 7 | created_at | timestamp without time zone | Sim | now() |
| 8 | updated_at | timestamp without time zone | Sim | now() |
| 9 | aplicavel_analise_externa | boolean | Não | false |

### external_responses (10 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | submissao_id | uuid | Não | — |
| 3 | tipo | text | Não | — |
| 4 | data | text | Sim | — |
| 5 | motivo | text | Sim | — |
| 6 | anexo_url | text | Sim | — |
| 7 | anexo_nome | text | Sim | — |
| 8 | versao_aprovada | integer | Sim | — |
| 9 | created_at | timestamp without time zone | Sim | now() |
| 10 | updated_at | timestamp without time zone | Sim | now() |

### external_submissions (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | documento_id | uuid | Sim | — |
| 4 | versao_enviada | integer | Sim | — |
| 5 | orgao_ou_certificadora | text | Não | — |
| 6 | data_envio | text | Sim | — |
| 7 | protocolo | text | Sim | — |
| 8 | observacao | text | Sim | — |
| 9 | responsavel_envio_id | uuid | Sim | — |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |

### financial_attachments (13 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | transaction_id | uuid | Não | — |
| 3 | file_url | text | Não | — |
| 4 | file_name | text | Não | — |
| 5 | file_size | integer | Sim | 0 |
| 6 | mime_type | text | Sim | — |
| 7 | document_type | text | Não | 'outro'::text |
| 8 | document_number | text | Sim | — |
| 9 | series | text | Sim | — |
| 10 | uploaded_by | uuid | Sim | — |
| 11 | uploaded_by_name | text | Sim | — |
| 12 | created_at | timestamp without time zone | Sim | now() |
| 13 | updated_at | timestamp without time zone | Sim | now() |

### financial_categories (6 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | natureza | text | Não | 'despesa'::text |
| 4 | ativo | boolean | Não | true |
| 5 | created_at | timestamp without time zone | Sim | now() |
| 6 | updated_at | timestamp without time zone | Sim | now() |

### financial_entries (33 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | embarcacao_id | uuid | Sim | — |
| 3 | embarcacao_nome | text | Sim | — |
| 4 | cliente_nome | text | Sim | — |
| 5 | data | text | Sim | — |
| 6 | valor | numeric(12,2) | Sim | '0'::numeric |
| 7 | tipo | text | Não | — |
| 8 | forma_pagamento | text | Sim | — |
| 9 | observacao | text | Sim | — |
| 10 | lancado_por_nome | text | Sim | — |
| 11 | nota_fiscal_numero | text | Sim | — |
| 12 | nota_fiscal_nome | text | Sim | — |
| 13 | nota_fiscal_url | text | Sim | — |
| 14 | recibo_numero | text | Sim | — |
| 15 | comprovante_despesa_url | text | Sim | — |
| 16 | created_at | timestamp without time zone | Sim | now() |
| 17 | updated_at | timestamp without time zone | Sim | now() |
| 18 | proposta_id | uuid | Sim | — |
| 19 | os_id | uuid | Sim | — |
| 20 | conta_receber_id | uuid | Sim | — |
| 21 | issuer_id | uuid | Sim | — |
| 22 | nf_series | text | Sim | — |
| 23 | is_storno | boolean | Sim | false |
| 24 | storno_reason | text | Sim | — |
| 25 | original_payment_id | uuid | Sim | — |
| 26 | notification_sent | boolean | Sim | false |
| 27 | conta_pagar_id | uuid | Sim | — |
| 28 | categoria_id | uuid | Sim | — |
| 29 | fornecedor_id | uuid | Sim | — |
| 30 | natureza | text | Não | 'entrada'::text |
| 31 | competencia | text | Sim | — |
| 32 | vencimento | text | Sim | — |
| 33 | situacao_conciliacao | text | Não | 'conciliado'::text |

### financial_status_history (14 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | embarcacao_id | uuid | Sim | — |
| 3 | os_id | uuid | Sim | — |
| 4 | previous_status | text | Sim | — |
| 5 | new_status | text | Não | — |
| 6 | previous_value | numeric(12,2) | Sim | 0 |
| 7 | new_value | numeric(12,2) | Não | 0 |
| 8 | total_value | numeric(12,2) | Sim | 0 |
| 9 | percentage | numeric(5,2) | Sim | 0 |
| 10 | triggered_by | uuid | Sim | — |
| 11 | triggered_by_name | text | Sim | — |
| 12 | entry_id | uuid | Sim | — |
| 13 | observation | text | Sim | — |
| 14 | created_at | timestamp without time zone | Sim | now() |

### financial_suppliers (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | documento | text | Sim | — |
| 4 | email | text | Sim | — |
| 5 | telefone | text | Sim | — |
| 6 | observacoes | text | Sim | — |
| 7 | ativo | boolean | Não | true |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |

### notifications (10 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | usuario_id | uuid | Não | — |
| 3 | tipo | text | Não | — |
| 4 | titulo | text | Não | — |
| 5 | mensagem | text | Sim | — |
| 6 | lida | boolean | Não | false |
| 7 | os_id | uuid | Sim | — |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | prioridade | text | Sim | 'normal'::text |
| 10 | compromisso_id | uuid | Sim | — |

### os_events (8 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | tipo | text | Não | — |
| 4 | autor_id | uuid | Sim | — |
| 5 | autor_nome | text | Sim | — |
| 6 | descricao | text | Sim | — |
| 7 | dados | jsonb | Sim | '{}'::jsonb |
| 8 | created_at | timestamp without time zone | Sim | now() |

### os_finalization_reviews (7 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | decisao | text | Não | — |
| 4 | observacao | text | Sim | — |
| 5 | administrador_id | uuid | Sim | — |
| 6 | administrador_nome | text | Sim | — |
| 7 | created_at | timestamp without time zone | Sim | now() |

### payments (14 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | conta_receber_id | uuid | Sim | — |
| 3 | proposta_id | uuid | Sim | — |
| 4 | os_id | uuid | Sim | — |
| 5 | embarcacao_id | uuid | Sim | — |
| 6 | valor | numeric(12,2) | Sim | '0'::numeric |
| 7 | data | text | Sim | — |
| 8 | forma_pagamento | text | Sim | — |
| 9 | observacao | text | Sim | — |
| 10 | lancado_por_nome | text | Sim | — |
| 11 | created_at | timestamp without time zone | Sim | now() |
| 12 | updated_at | timestamp without time zone | Sim | now() |
| 13 | financial_entry_id | uuid | Sim | — |
| 14 | ativo | boolean | Não | true |

### proposal_acceptances (13 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | proposta_id | uuid | Não | — |
| 3 | meio | text | Não | 'outro'::text |
| 4 | responsavel_nome | text | Não | — |
| 5 | data | text | Sim | — |
| 6 | observacao | text | Sim | — |
| 7 | usuario_id | uuid | Sim | — |
| 8 | usuario_nome | text | Sim | — |
| 9 | documento_url | text | Sim | — |
| 10 | documento_nome | text | Sim | — |
| 11 | origem | text | Sim | 'normal'::text |
| 12 | created_at | timestamp without time zone | Sim | now() |
| 13 | updated_at | timestamp without time zone | Sim | now() |

### proposal_deliveries (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | proposta_id | uuid | Não | — |
| 3 | canal | text | Não | — |
| 4 | destinatario | text | Sim | — |
| 5 | status | text | Sim | 'enviado'::text |
| 6 | erro | text | Sim | — |
| 7 | usuario_id | uuid | Sim | — |
| 8 | usuario_nome | text | Sim | — |
| 9 | data | timestamp without time zone | Sim | now() |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |

### proposals (26 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | numero | text | Não | — |
| 3 | data_emissao | text | Sim | — |
| 4 | validade_dias | integer | Sim | — |
| 5 | embarcacao_id | uuid | Sim | — |
| 6 | embarcacao_nome | text | Sim | — |
| 7 | cliente_nome | text | Sim | — |
| 8 | destinatario | text | Sim | — |
| 9 | assunto | text | Sim | — |
| 10 | prazo_entrega_dias | integer | Sim | — |
| 11 | condicoes_pagamento | text | Sim | — |
| 12 | status | text | Não | 'rascunho'::text |
| 13 | itens | jsonb | Sim | '[]'::jsonb |
| 14 | valor_total | numeric(12,2) | Sim | '0'::numeric |
| 15 | observacoes | text | Sim | — |
| 16 | created_at | timestamp without time zone | Sim | now() |
| 17 | updated_at | timestamp without time zone | Sim | now() |
| 18 | ano | integer | Sim | — |
| 19 | elaborado_por | text | Sim | — |
| 20 | aceite_data | text | Sim | — |
| 21 | aceite_assinatura_nome | text | Sim | — |
| 22 | cliente_id | uuid | Sim | — |
| 23 | os_id | uuid | Sim | — |
| 24 | embarcacoes_ids | jsonb | Sim | '[]'::jsonb |
| 25 | renovacao_de_id | uuid | Sim | — |
| 26 | valor_desconto | numeric(12,2) | Sim | '0'::numeric |

### protocol_attachments (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | protocolo_id | uuid | Não | — |
| 3 | resposta_id | uuid | Sim | — |
| 4 | tipo | text | Não | 'comprovante'::text |
| 5 | arquivo_url | text | Não | — |
| 6 | arquivo_nome | text | Não | — |
| 7 | tipo_mime | text | Sim | — |
| 8 | tamanho | integer | Sim | 0 |
| 9 | enviado_por_id | uuid | Sim | — |
| 10 | enviado_por_nome | text | Sim | — |
| 11 | created_at | timestamp without time zone | Sim | now() |

### protocol_dispatch_documents (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | remessa_id | uuid | Não | — |
| 3 | documento_id | uuid | Não | — |
| 4 | versao_id | uuid | Não | — |
| 5 | versao | integer | Não | — |
| 6 | titulo_documento | text | Não | — |
| 7 | resultado | text | Não | 'aguardando_analise'::text |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |

### protocol_dispatches (18 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | protocolo_id | uuid | Não | — |
| 3 | ciclo | integer | Não | 0 |
| 4 | tipo | text | Não | 'inicial'::text |
| 5 | data_envio | text | Não | — |
| 6 | referencia_externa | text | Sim | — |
| 7 | canal | text | Sim | — |
| 8 | destinatario | text | Sim | — |
| 9 | observacao | text | Sim | — |
| 10 | enviado_por_id | uuid | Sim | — |
| 11 | enviado_por_nome | text | Sim | — |
| 12 | created_at | timestamp without time zone | Sim | now() |
| 13 | situacao | text | Não | 'rascunho'::text |
| 14 | comprovante_url | text | Sim | — |
| 15 | comprovante_nome | text | Sim | — |
| 16 | email_destinatario | text | Sim | — |
| 17 | email_message_id | text | Sim | — |
| 18 | enviado_em | timestamp without time zone | Sim | — |

### protocol_events (8 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | protocolo_id | uuid | Não | — |
| 3 | tipo | text | Não | — |
| 4 | descricao | text | Não | — |
| 5 | dados | jsonb | Sim | '{}'::jsonb |
| 6 | autor_id | uuid | Sim | — |
| 7 | autor_nome | text | Sim | — |
| 8 | created_at | timestamp without time zone | Sim | now() |

### protocol_response_documents (6 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | resposta_id | uuid | Não | — |
| 3 | documento_id | uuid | Não | — |
| 4 | resultado | text | Não | — |
| 5 | observacao | text | Sim | — |
| 6 | created_at | timestamp without time zone | Sim | now() |

### protocol_responses (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | protocolo_id | uuid | Não | — |
| 3 | remessa_id | uuid | Não | — |
| 4 | tipo | text | Não | — |
| 5 | data | text | Não | — |
| 6 | motivo | text | Sim | — |
| 7 | registrado_por_id | uuid | Sim | — |
| 8 | registrado_por_nome | text | Sim | — |
| 9 | created_at | timestamp without time zone | Sim | now() |

### protocols (22 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | numero_protocolo | text | Não | — |
| 3 | data_envio | text | Sim | — |
| 4 | embarcacao_id | uuid | Sim | — |
| 5 | embarcacao_nome | text | Sim | — |
| 6 | cliente_nome | text | Sim | — |
| 7 | destinatario | text | Sim | — |
| 8 | orgao_ou_empresa | text | Sim | — |
| 9 | tipo_protocolo | text | Sim | — |
| 10 | responsavel_envio_nome | text | Sim | — |
| 11 | status | text | Não | 'em_trânsito'::text |
| 12 | codigo_rastreio | text | Sim | — |
| 13 | comprovante_url | text | Sim | — |
| 14 | comprovante_nome | text | Sim | — |
| 15 | documentos_incluidos | jsonb | Sim | '[]'::jsonb |
| 16 | observacoes | text | Sim | — |
| 17 | created_at | timestamp without time zone | Sim | now() |
| 18 | updated_at | timestamp without time zone | Sim | now() |
| 19 | os_id | uuid | Sim | — |
| 20 | canal | text | Sim | — |
| 21 | ciclo_atual | integer | Não | 0 |
| 22 | requer_conciliacao | boolean | Não | false |

### receipts (9 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | numero | text | Não | — |
| 3 | data_emissao | text | Sim | — |
| 4 | emissor_nome | text | Sim | — |
| 5 | payment_id | uuid | Sim | — |
| 6 | conta_receber_id | uuid | Sim | — |
| 7 | status | text | Sim | 'ativo'::text |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |

### schedules (11 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | status | text | Não | 'pendente'::text |
| 4 | data | text | Sim | — |
| 5 | horario | text | Sim | — |
| 6 | local | text | Sim | — |
| 7 | contato | text | Sim | — |
| 8 | observacoes | text | Sim | — |
| 9 | tecnico_responsavel_id | uuid | Sim | — |
| 10 | created_at | timestamp without time zone | Sim | now() |
| 11 | updated_at | timestamp without time zone | Sim | now() |

### service_order_item_comments (7 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | item_id | uuid | Não | — |
| 3 | os_id | uuid | Não | — |
| 4 | autor_id | uuid | Sim | — |
| 5 | autor_nome | text | Não | — |
| 6 | texto | text | Não | — |
| 7 | created_at | timestamp without time zone | Sim | now() |

### service_order_items (17 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | os_id | uuid | Não | — |
| 3 | descricao | text | Não | — |
| 4 | quantidade | integer | Sim | 1 |
| 5 | valor_unitario | numeric(12,2) | Sim | '0'::numeric |
| 6 | tipo | text | Sim | 'outro'::text |
| 7 | status | text | Não | 'pendente'::text |
| 8 | created_at | timestamp without time zone | Sim | now() |
| 9 | updated_at | timestamp without time zone | Sim | now() |
| 10 | tecnico_responsavel_id | uuid | Sim | — |
| 11 | relatorio_url | text | Sim | — |
| 12 | relatorio_nome | text | Sim | — |
| 13 | data_agendada | text | Sim | — |
| 14 | horario_agendado | text | Sim | — |
| 15 | local_agendado | text | Sim | — |
| 16 | contato_agendamento | text | Sim | — |
| 17 | observacoes_agendamento | text | Sim | — |

### service_orders (12 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | numero | text | Não | — |
| 3 | proposta_id | uuid | Sim | — |
| 4 | embarcacao_id | uuid | Sim | — |
| 5 | cliente_id | uuid | Sim | — |
| 6 | status | text | Não | 'aguardando_agendamento'::text |
| 7 | responsavel_tecnico_id | uuid | Sim | — |
| 8 | data_aceite | text | Sim | — |
| 9 | data_conclusao | text | Sim | — |
| 10 | observacoes | text | Sim | — |
| 11 | created_at | timestamp without time zone | Sim | now() |
| 12 | updated_at | timestamp without time zone | Sim | now() |

### services (6 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | valor_padrao | numeric(12,2) | Não | '0'::numeric |
| 4 | ativo | boolean | Não | true |
| 5 | created_at | timestamp without time zone | Sim | now() |
| 6 | updated_at | timestamp without time zone | Sim | now() |

### tasks (27 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | embarcacao_id | uuid | Sim | — |
| 3 | titulo | text | Não | — |
| 4 | tipo | text | Não | — |
| 5 | status | text | Não | 'pendente'::text |
| 6 | responsavel_nome | text | Sim | — |
| 7 | data_criacao | text | Sim | — |
| 8 | prazo_vencimento | text | Sim | — |
| 9 | anexos | jsonb | Sim | '[]'::jsonb |
| 10 | protocolo_gerado | boolean | Sim | false |
| 11 | data_conclusao | text | Sim | — |
| 12 | arquivos_recebidos | jsonb | Sim | '[]'::jsonb |
| 13 | historico_notas | jsonb | Sim | '[]'::jsonb |
| 14 | observacoes | text | Sim | — |
| 15 | created_at | timestamp without time zone | Sim | now() |
| 16 | updated_at | timestamp without time zone | Sim | now() |
| 17 | responsavel_id | uuid | Sim | — |
| 18 | responsavel_cargo | text | Sim | — |
| 19 | embarcacao_nome | text | Sim | — |
| 20 | cliente_nome | text | Sim | — |
| 21 | certificadora | text | Sim | — |
| 22 | prazo | text | Sim | — |
| 23 | arquivo_nome | text | Sim | — |
| 24 | arquivo_url | text | Sim | — |
| 25 | atualizado_em | text | Sim | — |
| 26 | os_id | uuid | Sim | — |
| 27 | legacy | boolean | Sim | false |

### user_sessions (3 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | sid | character varying | Não | — |
| 2 | sess | json | Não | — |
| 3 | expire | timestamp without time zone | Não | — |

### users (14 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | email | text | Não | — |
| 4 | role | text | Não | 'tecnico'::text |
| 5 | senha | text | Não | — |
| 6 | avatar_url | text | Sim | — |
| 7 | created_at | timestamp without time zone | Sim | now() |
| 8 | updated_at | timestamp without time zone | Sim | now() |
| 9 | cargo | text | Sim | — |
| 10 | ativo | boolean | Não | true |
| 11 | permissions | jsonb | Sim | '[]'::jsonb |
| 12 | legacy | boolean | Sim | false |
| 13 | password_reset_expires_at | timestamp without time zone | Sim | — |
| 14 | theme_preference | text | Não | 'classic'::text |

### vessels (25 colunas)

| # | Coluna | Tipo físico | Nulo? | DEFAULT |
|---:|---|---|---|---|
| 1 | id | uuid | Não | gen_random_uuid() |
| 2 | nome | text | Não | — |
| 3 | tipo | text | Não | — |
| 4 | cliente_id | uuid | Sim | — |
| 5 | cliente_nome | text | Sim | — |
| 6 | telefone_contato | text | Sim | — |
| 7 | email_contato | text | Sim | — |
| 8 | responsavel_tecnico | text | Sim | — |
| 9 | status | text | Não | 'aberta'::text |
| 10 | etapa_atual | text | Sim | — |
| 11 | prazo_renovacao | text | Sim | — |
| 12 | valor_total | numeric(12,2) | Sim | '0'::numeric |
| 13 | valor_recebido | numeric(12,2) | Sim | '0'::numeric |
| 14 | arquivos_associados | jsonb | Sim | '[]'::jsonb |
| 15 | progresso | integer | Sim | 0 |
| 16 | created_at | timestamp without time zone | Sim | now() |
| 17 | updated_at | timestamp without time zone | Sim | now() |
| 18 | registro | text | Sim | — |
| 19 | certificadora_principal | text | Sim | — |
| 20 | valor_sinal | numeric(12,2) | Sim | '0'::numeric |
| 21 | descricao | text | Sim | — |
| 22 | certificadora_id | uuid | Sim | — |
| 23 | comprimento | numeric(10,2) | Sim | — |
| 24 | boca | numeric(10,2) | Sim | — |
| 25 | pontal | numeric(10,2) | Sim | — |

## 76. Verificação estrutural do documento e consistência do registro de pendências

Foi executada uma verificação automatizada local sobre o Markdown após a inclusão das seções 61–77.

| Verificação | Resultado |
|---|---:|
| Seções numeradas | 77, sem lacunas ou duplicatas |
| Entradas no sumário | 77 |
| IDs únicos de pendência | 180 |
| Sequência de IDs | PEND-001 a PEND-180, sem lacunas |
| Linhas de tabela com IDs de pendência | 192 |
| IDs repetidos | PEND-001 a PEND-012 aparecem duas vezes, como resumo histórico e registro detalhado |
| Tabelas no dicionário físico integral | 48 |
| Colunas no dicionário físico integral | 576 |

**Interpretação:** o total oficial permanece 180 pendências únicas. As 12 linhas repetidas correspondem aos IDs iniciais PEND-001–PEND-012 já destacados no registro histórico da primeira etapa; não representam 12 pendências adicionais. A verificação confirmou que todas as seções 1–77 possuem entrada no sumário e que a sequência de IDs não tem lacunas.

**Limite:** a verificação cobre estrutura, numeração, sumário e integridade do catálogo incorporado. Não valida a correção semântica de cada achado nem substitui revisão funcional, testes de integração ou confirmação do banco de produção.

## 77. Reconciliação AST Drizzle × catálogo físico — colunas ausentes do schema

Foi executada comparação estática do AST TypeScript de `src/db/schema.ts` com o catálogo físico de `information_schema.columns` exportado em transação READ ONLY. O comparador identificou os `pgTable`, nomes físicos de coluna e construtores de tipo declarados no schema, e comparou apenas a existência dos nomes (não inferiu igualdade de tipo/default/constraint).

### 77.1 Resultado quantitativo

| Métrica | Drizzle | PostgreSQL local |
|---|---:|---:|
| Tabelas | 46 | 48 |
| Colunas reconhecidas | 553 | 576 |

- Tabelas físicas sem definição Drizzle: `financial_status_history` (14 colunas) e `user_sessions` (3 colunas).
- Tabelas Drizzle sem correspondente físico: nenhuma.
- Colunas físicas ausentes das definições Drizzle: 6.
- Colunas Drizzle sem correspondente físico: nenhuma.
- Divergência nominal total: 23 colunas (17 nas duas tabelas sem definição + 6 em tabelas existentes).

### 77.2 Colunas físicas ausentes do schema

| Tabela | Coluna física | Tipo físico |
|---|---|---|
| `certifiers` | `portal_url` | text |
| `certifiers` | `setor_destinatario` | text |
| `certifiers` | `endereco` | text |
| `certifiers` | `canal_preferencial` | text |
| `certifiers` | `instrucoes_protocolo` | text |
| `accounts_receivable` | `compromisso_id` | uuid |

### 77.3 Consequências e reconciliação necessária

- A tabela `user_sessions` é configurada em `server.ts` por `connect-pg-simple` com `createTableIfMissing: true`; portanto, sua criação é dinâmica no bootstrap e não uma tabela Drizzle gerenciada por migração convencional. A política de backup, retenção e restore precisa cobrir explicitamente essa tabela ou declarar que sessões são descartáveis.
- `financial_status_history` aparece na migração financeira já rastreada na seção 60, mas não possui definição Drizzle nem consumidor interno localizado no código atual. Não excluir sem verificar jobs, BI e integrações externas.
- As seis colunas adicionais de `certifiers` e `accounts_receivable` existem fisicamente, mas não estão modeladas em `schema.ts`. A origem nos arquivos SQL foi localizada: `accounts_receivable.compromisso_id` em `0009_accounts_receivable_commitment.sql`; as cinco colunas de `certifiers` em `0031_protocol_guided_dispatch.sql`. Ainda falta confirmar a presença dos hashes no histórico físico do banco local e a aplicação correspondente no ambiente de produção; o estado das tags no journal do repositório está discriminado na seção 78. O schema Drizzle continua incompleto em relação ao catálogo físico.
- A comparação foi nominal. Ainda é necessário comparar tipos, precisão, defaults, nulabilidade, PK/FK, índices e constraints por coluna, além de confrontar o histórico de migrations com o banco de produção.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-180 | Reconciliar as seis colunas físicas sem declaração Drizzle e documentar as 17 colunas das tabelas sem schema; confirmar histórico de aplicação e definir gestão explícita de user_sessions | P1 | Origem nos arquivos SQL localizada em migrations 0009 e 0031; journal atual omite 0009 e inclui 0031; hashes no histórico físico local e aplicação em produção não verificados; divergência Drizzle permanece |

**Evidências:** `src/db/schema.ts`; `server.ts` — configuração `connect-pg-simple`; catálogo físico completo na seção 75; resultado automatizado de comparação salvo temporariamente em `C:\Temp\nautilus-schema-physical-reconciliation-20261208.json`.

**Limites:** comparação estática de nomes de tabela/coluna contra o banco local `nautilus_db`. Não houve leitura de dados de negócio, alteração de schema, execução de migration ou acesso ao banco remoto.


## 78. Proveniência das colunas e estado das migrations

A investigação das seis colunas físicas sem declaração Drizzle foi aprofundada diretamente nos arquivos SQL versionados. A proveniência no repositório está identificada, mas a aplicação efetiva no banco local e em produção ainda não foi comprovada.

### 78.1 Origem identificada no código-fonte

| Migration | Alteração relevante | Colunas relacionadas à divergência |
|---|---|---|
| `src/db/migrations/0009_accounts_receivable_commitment.sql` | Adiciona `compromisso_id uuid` em `accounts_receivable`, com referência a `commitments(id)` | `accounts_receivable.compromisso_id` |
| `src/db/migrations/0031_protocol_guided_dispatch.sql` | Adiciona campos de portal, destinatário e instruções em `certifiers`, além de campos de despacho em `protocol_dispatches` | `certifiers.portal_url`, `setor_destinatario`, `endereco`, `canal_preferencial`, `instrucoes_protocolo` |

A leitura integral dos arquivos confirmou as declarações `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`. A migration 0031 também altera `protocol_dispatches` e atualiza `situacao` de registros existentes conforme o estado do protocolo; essa operação de dados não foi executada nesta auditoria.

### 78.2 Integridade dos arquivos e tentativa de confirmar aplicação

Foram calculados SHA-256 diretamente dos dois arquivos presentes no repositório:

| Arquivo | SHA-256 |
|---|---|
| `0009_accounts_receivable_commitment.sql` | `a9a935d8903f8f3374e933defd5933929b2f98775f765a83f266f8f7379d2f3a` |
| `0031_protocol_guided_dispatch.sql` | `91c7ed62adce7071d8b7b5c43fb3e6b7be01d9417f744c57e134510b1295365f` |

A leitura de `src/db/migrations/meta/_journal.json` confirmou 32 entradas: a tag `0031_protocol_guided_dispatch` está presente (`idx: 25`), enquanto `0009_accounts_receivable_commitment` não está no journal. Isso é evidência de inclusão/exclusão no manifesto atual do repositório, não de aplicação efetiva no banco. O hash persistido de `0031` e a situação física da coluna de `0009` continuam sem confirmação, pois dependem do histórico/banco.

A tentativa de consultar a tabela `drizzle.__drizzle_migrations` foi feita por script temporário com transação `BEGIN READ ONLY`. A conexão PostgreSQL foi recusada (`ECONNREFUSED`), portanto a consulta não chegou a ler a tabela de histórico. Não foi tentada inicialização de container, serviço ou banco para contornar a indisponibilidade.

| Verificação | Resultado |
|---|---|
| Arquivos SQL existem e foram lidos | Confirmado |
| Origem de `accounts_receivable.compromisso_id` | Migration 0009 confirmada |
| Origem das cinco colunas adicionais de `certifiers` | Migration 0031 confirmada |
| SHA-256 dos dois arquivos | Calculados e registrados acima |
| Tag 0009 no journal atual | Ausente |
| Tag 0031 no journal atual | Presente, `idx: 25` |
| Presença dos hashes no histórico local `drizzle.__drizzle_migrations` | Não verificada — conexão recusada |
| Correspondência entre migrations e schema físico de produção | Não verificada — banco remoto não acessado |
| Modelagem das seis colunas em `src/db/schema.ts` | Ausente, conforme comparação AST × catálogo da seção 77 |

### 78.3 Decisão de reconstrução

- Tratar as migrations 0009 e 0031 como proveniência confirmada no repositório, não como prova de aplicação em qualquer banco.
- Na reconstrução, estabelecer uma fonte única de verdade para schema e migrations; todas as colunas persistentes devem ter representação tipada e migração versionada, salvo exceção arquitetural documentada.
- A migration 0031 contém também transformação de dados em `protocol_dispatches`; uma futura reconciliação deve validar pré-condições, idempotência e resultado dessa transformação antes de qualquer execução em ambiente com dados reais.
- Antes de implantar, comparar o histórico de migrations e o catálogo real do ambiente-alvo; não inferir estado de produção a partir do banco local nem do código versionado.

**Estado de PEND-180:** origem SQL das seis colunas identificada; divergência Drizzle permanece; confirmação do histórico local bloqueada pela indisponibilidade do PostgreSQL (`ECONNREFUSED`); confirmação de produção permanece fora do alcance desta execução.

**Segurança e limites:** somente leitura dos arquivos SQL e cálculo local de hash. A tentativa de banco foi restrita a SELECT de metadados dentro de transação READ ONLY, mas a conexão falhou antes da consulta. Nenhuma migration, UPDATE, seed, alteração de schema, dado de negócio, container ou serviço foi executado ou modificado.


### 78.4 Verificação documental após a atualização

Após inserir a seção 78, atualizar o sumário e revisar PEND-180, o verificador automatizado foi executado novamente e terminou com código de saída 0.

| Verificação | Resultado |
|---|---:|
| Linhas do Markdown | 4.850 |
| Seções numeradas | 78, sem lacunas ou duplicatas |
| Entradas no sumário | 78 |
| Pendências únicas | 180, de PEND-001 a PEND-180 |
| IDs duplicados | PEND-001 a PEND-012, repetidos apenas no resumo histórico e no registro detalhado |
| Tabelas no dicionário físico integral | 48 |

Essa validação comprova estrutura e consistência de numeração; não atesta completude semântica, execução funcional, estado do banco remoto ou sucesso de qualquer jornada de negócio.


## 79. Rastreabilidade de equipe, navegação e agenda — controles visíveis e contratos reais

Esta etapa cruzou os componentes `TeamView`, `Header`, `Sidebar` e `MyTasks` com o ponto de composição em `App.tsx` e com o handler `src/server/routes/tasks.ts`. O objetivo foi separar callback visual, navegação, chamada HTTP e persistência.

### 79.1 Gestão da equipe — controle prometido sem persistência

| Controle/elemento | Implementação observada | Contrato/efeito real | Resultado da auditoria |
|---|---|---|---|
| Cartão de usuário | Exibe nome, cargo, e-mail, papel e avatar | Dados recebidos por props `users` | Somente leitura |
| Indicador de OS ativa | Filtra `serviceOrders` por `os.responsavelTecnicoId === user.id` e status não finalizado/entregue/cancelado | Não consulta agenda de itens | Métrica parcial; diverge da atribuição usada pela agenda |
| Ação “Resetar Senha” | Chama `onResetUserPassword(user.id)` | `App.tsx` executa `POST /api/users/:id/reset-password` e atualiza a lista de usuários | Operação real; retorno da senha temporária é exibido em texto no `resetMsg` durante cinco segundos |
| Alteração de papel | `TeamView` recebe `onUpdateUserRole`, mas não há controle JSX que o invoque | `App.tsx` implementa callback que apenas chama `setUsers(...)` em memória | Não existe alteração persistida pela UI; callback não é usado pelo componente |

O handler administrativo de usuários possui `PUT /api/users/:id` para alterar papel, cargo, estado ativo e permissões, conforme seção 67. A tela `TeamView` não chama esse endpoint. Portanto, o inventário AST não deve classificar “alteração de papel” como capacidade disponível nessa tela apenas porque uma prop e um callback foram declarados.

O reset é uma operação persistente, mas a interface revela a senha temporária no DOM e no texto de sucesso. A seção 66 já registra que o endpoint devolve a senha temporária em resposta HTTP; a nova evidência confirma que a própria UI a apresenta ao administrador. A reconstrução deve preferir fluxo de convite/reset por link de uso único ou alteração obrigatória no próximo login, sem retornar nem renderizar segredo de autenticação.

### 79.2 Navegação — tela de equipe sem entrada no menu

- `TabType` inclui `team`, e `App.tsx` renderiza `LazyTeamView` quando `activeTab === 'team'`.
- `moduleForTab` associa `team` ao módulo `settings`, cujo acesso é administrativo, conforme a política já descrita na seção 39.
- `Sidebar.tsx` declara 12 itens de navegação, mas não inclui `team`; a tela não é alcançável pelo menu principal observado.
- O componente `Header` recebe `users` e `onSelectUser`; o `App.tsx` fornece `handleSelectUser`, que troca `currentUser` localmente. Entretanto, `Header.tsx` não usa essas props. O bloco visual é apenas identificação da conta atual, perfil, notificações e logout; o comentário “Quick User Role Switcher” não corresponde a um seletor funcional.
- A navegação direta para `/team` pode renderizar a tela para usuário com módulo `settings`, mas isso não substitui uma decisão explícita sobre sua localização, visibilidade e finalidade. Não foi executado browser nem navegação em runtime.

Consequência para o inventário: a gestão de equipe está implementada como componente e rota de estado, porém está ausente da navegação primária. O cabeçalho contém props/callbacks residuais de troca de usuário que não são consumidos.

### 79.3 Agenda da equipe — UI, endpoint e escopo

**Frontend (`MyTasks.tsx`):**
- Chama `GET /api/tasks/agenda` com `period`, `page`, `limit=50` e filtros opcionais `employeeId`, `status` e `q`.
- Oferece períodos hoje, próximos sete dias, próximos trinta dias e histórico; filtros por funcionário/status e busca textual.
- Atualiza manualmente, tenta novamente em erro e atualiza automaticamente a cada 30 segundos; também atualiza ao retornar à aba visível.
- Exibe nome/cargo/avatar do responsável, serviço, OS, embarcação, cliente, data, hora, local, contato e observações. O botão “Abrir Ordem de Serviço” só aparece quando `canOpenServiceOrders` é verdadeiro.

**Backend (`src/server/routes/tasks.ts`, `GET /agenda`):**
- Exige `requireAuth`; o mount `/api/tasks` também está protegido pelo guard global do módulo `tasks`, conforme matriz da seção 74.
- Valida período, status, página e limite (máximo 100), mas aceita `employeeId` fornecido pelo cliente como filtro de consulta, não como escopo de autorização.
- Carrega coleções completas de OS, itens, usuários, embarcações e clientes; monta a agenda em memória e retorna equipe ativa e itens agendados de todos os responsáveis.
- Cada item da agenda é derivado de `service_order_items.tecnico_responsavel_id`, enquanto o cartão de equipe calcula OS ativas por `service_orders.responsavel_tecnico_id`.
- Os dados de contato, local e observações são enviados no DTO da agenda. A política de visibilidade desses campos permanece pendente, como já delimitado em PEND-157.

A UI e a API estão conectadas de fato; não é protótipo. Porém, a agenda coletiva depende de decisão de política e deve usar um único conceito de atribuição ou explicitar a diferença entre responsável da OS e técnico do item. O filtro de funcionário não deve ser confundido com autorização.

### 79.4 Matriz de ações visíveis auditadas nesta etapa

| Área | Ação visível | Destino/efeito identificado | Limite |
|---|---|---|---|
| Header | Logo/início | Navega para dashboard e limpa seleções no `App.tsx` | Navegação local |
| Header | Busca | Atualiza query; Enter seleciona primeiro resultado; clique seleciona item | Busca backend e roteamento estão em `App.tsx`/`search.ts`; escopo por OS pendente em PEND-160 |
| Header | Notificações | Abre modal; modal executa marcação de leitura | Efeito HTTP identificado, sem teste de runtime |
| Header | Perfil | Abre `UserProfileModal` | Contratos de edição estão em seção anterior |
| Header/Sidebar | Logout | Chama `handleLogout` | Não executado nesta auditoria |
| Sidebar | Navegação de módulos | Atualiza `activeTab`, aplica `canAccessTab` e fecha menu mobile | Guards de módulo também existem no backend; não substituem ACL por recurso |
| TeamView | Reset de senha | `POST /api/users/:id/reset-password` | Segredo temporário renderizado na mensagem de sucesso |
| MyTasks | Período/filtros/paginação/atualização | `GET /api/tasks/agenda` | Escopo coletivo e dados sensíveis de agenda ainda dependem de política aprovada |

### 79.5 Pendências novas

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-181 | Implementar alteração de papel/permissões na tela de equipe via `PUT /api/users/:id`, com allowlist, confirmação, autorização e atualização após resposta do servidor | P1 | Prop `onUpdateUserRole` não é usada por nenhum controle; callback em `App.tsx` altera apenas estado React |
| PEND-182 | Unificar ou distinguir formalmente responsável da OS e técnico do item nos indicadores de carga de trabalho e agenda; usar estados terminais canônicos nos contadores e stepper | P1 | `TeamView` usa `service_orders.responsavel_tecnico_id`; agenda usa `service_order_items.tecnico_responsavel_id`; TeamView exclui finalizada/entregue em vez de concluida e stepper não representa cancelada |
| PEND-183 | Definir a navegação oficial da gestão de equipe e remover callbacks/props residuais de troca de usuário no Header | P2 | `team` é renderizada e protegida por settings, mas não aparece no Sidebar; `users`/`onSelectUser` são passados e não consumidos pelo Header |
| PEND-184 | Eliminar a exibição/retorno de senha temporária em texto claro e adotar fluxo de reset por link de uso único ou troca obrigatória sem revelar o segredo | P0 | `TeamView` renderiza `temporaryPassword` em `resetMsg`; endpoint já retorna o valor em resposta |

**Evidências:** `src/components/TeamView.tsx`; `src/components/Header.tsx`; `src/components/Sidebar.tsx`; `src/components/MyTasks.tsx`; `src/App.tsx` — composição das telas, `moduleForTab`, callbacks e `handleResetUserPassword`; `src/server/routes/tasks.ts` — `GET /agenda`; `src/server/routes/users.ts` — endpoint administrativo de reset/edição.

**Limites:** inspeção estática de componentes e handlers. Nenhuma alteração de papel, reset de senha, logout, navegação browser, consulta de agenda com dados operacionais ou ação de usuário foi executada. A confirmação de UI em runtime permanece pendente.


### 79.6 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 79 seções, 79 entradas no sumário e 184 IDs únicos de pendência. A execução após a inclusão da seção 79 retornou código de saída 0: nenhuma seção ausente/duplicada, nenhuma pendência ausente entre PEND-001 e PEND-184 e as 48 tabelas do dicionário físico continuam presentes. Os IDs PEND-001 a PEND-012 aparecem duas vezes por desenho (resumo histórico e registro detalhado); os demais aparecem uma vez.

A verificação confirma estrutura, não execução funcional. A matriz de ações da seção 79 cobre apenas os componentes explicitamente lidos nesta etapa; os 277 botões, 35 formulários e 212 campos do inventário AST ainda não estão todos associados individualmente a contratos, permissões, estados, persistência e testes.


## 80. Rastreabilidade comercial — propostas, aceite e compartilhamento

Esta etapa leu `ProposalsList.tsx`, os callbacks de proposta em `App.tsx` e os endpoints de envio/registro em `src/server/routes/proposals.ts`. O cruzamento confirma que a tela possui integrações reais, mas alguns estados de UI não refletem fielmente o resultado da persistência.

### 80.1 Cadastro e edição de proposta

**Fluxo de formulário em `ProposalsList.tsx`:**
- O editor mantém cliente, uma ou várias embarcações, destinatário, assunto, prazo, observações, condição de pagamento, itens, desconto e elaborador em estado React.
- O catálogo de serviços é carregado por `GET /api/services` ao abrir/reabrir o editor; falha é convertida em lista vazia sem mensagem explícita.
- O total é calculado no frontend pela soma `quantidade * valorUnitario`; o desconto é limitado entre zero e subtotal. A regra de dinheiro/Decimal e validação do servidor já está coberta em PEND-126.
- A criação exige embarcação no frontend; a edição permite salvar sem embarcação selecionada. A lista filtra por número, embarcação e cliente, com paginação local.
- `handleSaveProposal` chama `onCreateProposal` ou `onUpdateProposal` sem `await`, e fecha o modal imediatamente. As assinaturas das props declaram retorno `void`, embora os callbacks reais do `App.tsx` sejam assíncronos.

**Callback em `App.tsx`:**
- `handleCreateProposal` constrói número provisório com `proposals.length + 51`, chama `apiPost('/api/proposals', ...)` e só atualiza a lista após a resposta. Como o componente não aguarda a Promise, erro do POST pode virar rejeição não tratada depois de o modal já ter fechado.
- `handleUpdateProposal` atualiza a lista imediatamente por estado otimista, chama `apiPut` e substitui pelo retorno normalizado se houver sucesso. No `catch`, apenas registra `console.error`; não reverte o estado anterior nem propaga erro para a tela. O usuário pode continuar vendo como salvo um conteúdo que o servidor rejeitou.
- A tela não mantém estado de submissão nem mensagem de falha associada a essas duas operações no fluxo de `handleSaveProposal`.

### 80.2 Aceite formal e reconciliação da tela

- O modal de aceite possui etapas de informação e financeiro; se não houver documento, exibe aviso e ainda permite avançar para a etapa financeira.
- O submit final chama o callback assíncrono `onFormalAcceptance`; o `App.tsx` envia multipart para `POST /api/proposals/:id/accept`, aguarda a resposta e atualiza propostas, financeiro e embarcações.
- Após o aceite, o componente consulta `GET /api/proposals/:id/acceptance` e atualiza a proposta selecionada localmente para `aprovado`.
- O fluxo tem estado de loading e mensagem de erro no modal, diferentemente do salvar comum. As regras transacionais, idempotência, geração de OS e recebível estão detalhadas nas seções 38 e 53.

### 80.3 Envio por e-mail

- O frontend resolve destinatário a partir de cliente/embarcação e permite edição no modal; gera PDFs localmente, converte cada um para Base64 e envia `POST /api/proposals/:id/send-email`.
- O backend escolhe `data.destinatarioEmail` antes do e-mail cadastrado, aceita PDFs Base64 sem limite específico, sem verificação de assinatura PDF/hash e envia e-mail antes de inserir `proposal_deliveries`.
- O backend registra sucesso/falha depois do envio; falha no insert pode ocorrer após o efeito externo. Não há chave de idempotência no contrato observado.
- O frontend exibe resultado de sucesso/erro no modal. A persistência de histórico e a validade da prova de envio permanecem condicionadas à correção PEND-125.

### 80.4 Compartilhamento por WhatsApp

- A interface normaliza telefone e monta mensagem, gera um PDF por embarcação e tenta `navigator.share` com arquivos.
- Se a Web Share API resolver, grava `proposal_deliveries.status = 'enviado'`; a resolução da folha de compartilhamento indica que o sistema operacional/target aceitou o compartilhamento, não prova que o destinatário recebeu ou que a mensagem foi enviada.
- No fallback desktop, baixa os PDFs, abre a conversa pelo link `api.whatsapp.com/send` e registra status `preparado`, corretamente distinguindo preparação de envio.
- O `catch` do compartilhamento só usa `console.error`; cancelamento/falha não gera mensagem visível ao usuário. A rota `POST /:id/deliveries` aceita canal, destinatário, status e erro livres do body, sem allowlist nem prova anexada (ver PEND-124).

### 80.5 Matriz de ações e persistência

| Ação da tela | Contrato/efeito | Persistência/limite |
|---|---|---|
| Abrir nova proposta | Carrega `GET /api/services`; estado local do editor | Nenhum registro até salvar |
| Salvar nova proposta | `POST /api/proposals` via `handleCreateProposal` | Modal fecha sem aguardar Promise; erro pode não ser apresentado |
| Editar proposta | `PUT /api/proposals/:id` via `handleUpdateProposal` | Estado otimista não é revertido em falha |
| Baixar PDF | Geração local por `generateProposalPdf` | Não grava entrega |
| Enviar e-mail | `POST /api/proposals/:id/send-email` | Efeito SMTP seguido de registro de entrega |
| Compartilhar WhatsApp | Web Share API ou download + abertura de conversa; `POST /deliveries` | Status `enviado` não comprova entrega final |
| Registrar aceite | `POST /api/proposals/:id/accept` multipart | Transação de aceite/OS/recebível; UI aguarda resposta |

### 80.6 Pendências novas

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-185 | Tornar salvamento de proposta assíncrono de ponta a ponta: `await`, loading, erro visível e fechamento do modal somente após confirmação do servidor | P1 | `handleSaveProposal` não aguarda callbacks assíncronos e fecha editor imediatamente |
| PEND-186 | Reverter estado otimista de proposta quando `PUT /api/proposals/:id` falhar e propagar erro para a tela | P1 | `handleUpdateProposal` atualiza estado antes da API e no catch apenas registra console.error |
| PEND-187 | Exibir feedback de cancelamento/falha no compartilhamento WhatsApp sem classificar o evento como envio confirmado | P2 | Catch do frontend só registra console.error; Web Share API é registrada como `enviado` após resolver |

**Evidências:** `src/components/ProposalsList.tsx` — `handleSaveProposal`, `handleSendEmail`, `handleWhatsAppShare`, `handleConfirmFormalAcceptance`; `src/App.tsx` — `handleCreateProposal`, `handleUpdateProposal`, `handleFormalAcceptance`; `src/server/routes/proposals.ts` — `POST /:id/send-email`, `POST /:id/deliveries`, `POST /:id/accept`.

**Limites:** nenhuma proposta foi criada/editada/aprovada, nenhum PDF foi gerado para envio, nenhum e-mail foi enviado e nenhum compartilhamento foi iniciado. As conclusões são estáticas; não houve requisição HTTP nem ação de browser.


### 80.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 80 seções, 80 entradas no sumário e 187 IDs únicos de pendência. A execução após a inclusão da seção 80 retornou código de saída 0: nenhuma seção ausente/duplicada, nenhuma pendência ausente entre PEND-001 e PEND-187 e as 48 tabelas do dicionário físico continuam presentes. Os IDs PEND-001 a PEND-012 aparecem duas vezes por desenho (resumo histórico e registro detalhado); os demais aparecem uma vez.

Esta validação comprova estrutura e sequência documental. Não comprova envio de e-mail/WhatsApp, persistência de propostas, execução de aceite ou comportamento de UI em runtime.


## 81. Renovações anuais — contrato de data-base e elegibilidade

Esta etapa cruzou `RenewalsView.tsx` com `src/server/routes/proposals.ts` e a regra de renovação anual descrita na seção 53.

### 81.1 Tela de renovações

- `RenewalsView` carrega `GET /api/proposals/renewals/due` ao montar, exibe propostas vencidas, busca por número/cliente/embarcação e mostra valor original e data de aceite.
- O botão “Gerar Renovação” só aparece quando `canManage` é verdadeiro; a ação chama `POST /api/proposals/:id/renewal`, exibe erro/sucesso e remove o original da lista após resposta bem-sucedida.
- A edição da data-base só aparece para `canManage`; envia `PUT /api/proposals/renewals/:id/base-date` e atualiza a linha local depois da resposta.
- A tela oferece link externo `wa.me` para contato, mas não envia mensagem nem registra entrega.
- A prop `onNavigate` é recebida, mas não é usada; o comentário no fluxo de geração indica que navegar para a proposta criada está desativado.

### 81.2 Elegibilidade no backend

**GET `/renewals/due`:**
- Exige `requireProposalAccess`.
- Busca todas as propostas com status `aprovado` e filtra em memória aquelas com `aceiteData` anterior ou igual a hoje menos 365 dias.
- Exclui linhas que sejam elas próprias renovações (`!proposal.renovacaoDeId`), mas não verifica se a proposta original já possui uma filha com `renovacaoDeId = original.id`. Essa falha já está registrada em PEND-121.

**POST `/:id/renewal`:**
- Exige `requireCommercialAccess`.
- Confirma existência, status `aprovado`, presença de `aceiteData` e que a data calculada mais 365 dias não está no futuro.
- Cria nova proposta em status `rascunho`, copiando dados comerciais/itens e gravando `renovacaoDeId`.
- A checagem de filha existente e a criação não são atômicas; a ausência de unicidade/idempotência também está em PEND-121.

**PUT `/renewals/:id/base-date`:**
- Exige `requireCommercialAccess`.
- Valida somente expressão regular `YYYY-MM-DD`.
- Não valida se o dia/mês realmente existem no calendário (por exemplo, datas impossíveis passam pela regex), não verifica status aprovado nem presença de aceite anterior, e atualiza `aceiteData` diretamente para qualquer ID existente.
- Não registra motivo de correção nem trilha específica da alteração da data-base.
- A UI limita a ação aos itens retornados pela lista de vencidas, mas o controle de visibilidade não substitui a validação de domínio no endpoint.

### 81.3 Requisito de reconstrução

A data de aceite deve ser uma data civil validada de forma estrita (parse round-trip ou tipo date), com timezone/regra de corte anual definida. Alteração deve ser um comando administrativo restrito a proposta aceita, com motivo, autoria, data anterior/nova e evento auditável. A elegibilidade e a criação de renovação devem compartilhar regra canônica no backend e constraint/idempotência por proposta original; o frontend não deve ser a única barreira de operação.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-188 | Validar data civil real, status aprovado e existência de aceite na rota de alteração da data-base; exigir motivo e trilha auditável | P1 | `PUT /renewals/:id/base-date` aceita qualquer string no formato YYYY-MM-DD e atualiza `aceiteData` sem validar estado de negócio |

**Evidências:** `src/components/RenewalsView.tsx`; `src/server/routes/proposals.ts` — `GET /renewals/due`, `POST /:id/renewal`, `PUT /renewals/:id/base-date`; `src/App.tsx` — acesso e navegação da aba renewals.

**Limites:** nenhuma data de aceite foi alterada, nenhuma renovação foi gerada e nenhum contato foi aberto. A inspeção foi estática, sem chamada HTTP ou browser.


### 81.4 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 81 seções, 81 entradas no sumário e 188 IDs únicos de pendência. A execução após a inclusão da seção 81 retornou código de saída 0: nenhuma seção ausente/duplicada, nenhuma pendência ausente entre PEND-001 e PEND-188 e as 48 tabelas do dicionário físico continuam presentes. Os IDs PEND-001 a PEND-012 aparecem duas vezes por desenho (resumo histórico e registro detalhado); os demais aparecem uma vez.

A verificação confirma a consistência documental, não a execução de geração de renovação nem o comportamento de data-base em produção.


## 82. Ordens de serviço — ações do dossiê e remessa de entrega

Esta etapa cruzou `ServiceOrderDetailView.tsx`, os callbacks passados pelo `App.tsx` e os handlers de `src/server/routes/service-orders.ts`. O foco foi o encadeamento real das ações que movem documentos, serviços e entrega.

### 82.1 Ações da tela de detalhe da OS

| Ação/controle | Callback/endpoint | Resultado identificado |
|---|---|---|
| Atualizar detalhe | `onRefresh` | Busca detalhe da OS e notificações; chama atualização da lista de OS |
| Agendar item | `onScheduleItem` → `POST /items/:itemId/schedule` | Persiste agenda e atualiza o detalhe |
| Iniciar/concluir/reabrir serviço | `PUT /items/:itemId` | Atualiza estado do item; reabrir é limitado visualmente a admin |
| Nova versão documental | Upload `/api/upload`, depois `POST /documents/:id/versions` | Duas operações separadas; associação/metadados ocorrem após upload |
| Revisar documento | `POST /documents/:id/review` | Registra revisão aprovada/reprovada |
| Aprovar tecnicamente | `POST /documents/:id/approve` | Comando separado de revisão |
| Abrir dossiê | Navega para `/protocols?osId=...` | Fluxo integrado atual de protocolos |
| Aprovar e concluir OS | `POST /:id/final-review` com `decisao: aprovar` | Backend revalida serviços e bloqueios em transação e registra revisão/evento |

Os controles legados de submissão e resposta externa ainda aparecem no detalhe da OS e são ligados a `handleOsSubmitExternal`/`handleOsExternalResponse`. Os endpoints correspondentes retornam HTTP 410 Gone antes do código legado; a operação correta foi migrada para Protocolos & Entregas. Isso já está no escopo de PEND-101, mas a inspeção do componente confirma que o formulário antigo permanece visível e pode induzir o usuário a acionar uma operação desativada.

### 82.2 Remessa de entrega — cadeia frontend/backend

**Frontend:** o formulário exige comprovante e seleção de arquivos finais aprovados. Ao submeter, executa sequencialmente:
1. `POST /api/upload` com o comprovante;
2. `POST /api/service-orders/:id/delivery/start` para iniciar a tarefa;
3. `POST /api/service-orders/:id/delivery/dispatches` com tipo, data, meio, recebedor, destino, referência, URL/nome do comprovante e IDs dos arquivos;
4. fecha o modal e atualiza o detalhe somente após sucesso nas três etapas.

**Backend:**
- `/delivery/start` abre transação própria, resolve entrega atribuída ao usuário, valida estado, muda para `em_entrega` e registra evento.
- `/delivery/dispatches` abre outra transação, valida campos obrigatórios e arquivos finais pertencentes à OS, cria remessa, associa documentos, atualiza estado da entrega, marca notificação e reconcilia prontidão.
- O upload genérico grava o arquivo fora dessas transações e sem vínculo inicial de OS/entrega; a autorização por objeto do upload/download legado já está em PEND-156.

**Falha parcial possível, derivada da ordem das operações:**
- Se o upload funcionar e `delivery/start` falhar, o comprovante pode ficar órfão no storage.
- Se upload e start funcionarem e `delivery/dispatches` falhar, o arquivo pode ficar órfão e a entrega pode permanecer `em_entrega` sem remessa comprovada.
- Os handlers de cada endpoint são transacionais individualmente, mas não existe uma transação única que cubra upload, início e remessa. O formulário não possui `try/catch` abrangente para exceções de rede inesperadas; respostas HTTP não-OK tratadas explicitamente exibem `alert`, mas falhas de transporte podem resultar em rejeição não tratada e ausência de feedback controlado.

### 82.3 Requisitos de reconstrução

- Substituir a sequência de três chamadas por um comando de domínio idempotente para registrar remessa, com upload em staging/quarentena e confirmação/compensação do objeto físico.
- Só transicionar entrega para `em_entrega` quando houver operação de início intencional separada; se a remessa falhar, permitir retry seguro sem duplicar evento nem deixar estado impossível.
- Criar reconciliação periódica de arquivos temporários/órfãos e limpeza com retenção, nunca exclusão cega.
- Exibir estado por etapa (comprovante recebido, entrega iniciada, remessa gravada, sincronização concluída) e oferecer retry seguro; não fechar o modal até confirmação final.
- Remover/ocultar formulários legados que apontam para rotas 410 ou substituí-los por navegação direta ao dossiê integrado, sem deixar controles que parecem funcionais.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-189 | Tornar upload/comprovante/início/remessa idempotentes e reconciliáveis, com staging/compensação, validação de storageObjectId e recuperação de estado parcial | P0 | Runtime isolado: segundo POST delivery/start no estado em_entrega retornou 200; remessa final duplicada foi rejeitada 409; wipe parcial removeu bytes antes da falha DB. |

**Evidências:** `src/components/ServiceOrderDetailView.tsx` — `handleItemUpload`, formulário de remessa, formulário legado externo e botão de validação final; `src/App.tsx` — `handleOsSubmitExternal`, `handleOsExternalResponse`, `onRefresh` e composição do modal; `src/server/routes/service-orders.ts` — `POST /:id/submit-external` (410), `POST /:id/external-response` (410), `POST /:id/delivery/start`, `POST /:id/delivery/dispatches`, `POST /:id/final-review`; `src/server/routes/uploads.ts`.

**Limites:** nenhuma OS foi aberta em browser, nenhum arquivo foi enviado, nenhuma entrega foi iniciada e nenhuma remessa foi criada. A conclusão é estática e baseada na sequência explícita de chamadas e transações dos handlers.


### 82.4 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 82 seções, 82 entradas no sumário e 189 IDs únicos de pendência. A execução após a inclusão da seção 82 retornou código de saída 0: nenhuma seção ausente/duplicada, nenhuma pendência ausente entre PEND-001 e PEND-189 e as 48 tabelas do dicionário físico continuam presentes. Os IDs PEND-001 a PEND-012 aparecem duas vezes por desenho (resumo histórico e registro detalhado); os demais aparecem uma vez.

A validação é documental e estrutural. Não houve upload, transição de entrega, criação de remessa, alteração de OS nem teste de falha/retry em runtime.


## 83. Embarcações — cadastro, detalhe, ações financeiras e persistência assíncrona

Esta etapa cruzou `VesselsList.tsx`, `VesselDetailModal.tsx`, `App.tsx`, `src/server/routes/vessels.ts`, `tasks.ts`, `clients.ts`, `certifiers.ts` e `RegistrationsView.tsx`. O objetivo foi fechar a cadeia de ações do módulo de embarcações, diferenciando o estado exibido no React da confirmação persistida no backend.

### 83.1 Lista e criação de embarcação

- `VesselsList` recebe a coleção completa de embarcações pelo estado global; busca por nome, cliente e registro, filtros locais por status/certificadora e paginação em memória. A lista não usa `GET /api/vessels/list`, embora a rota paginada exista.
- O formulário contém nome, cliente, tipo (inclui tipo customizado), registro, certificadora principal e observações. O cliente é obrigatório na UI, mas o handler de criação da API não valida schema, campos obrigatórios, tipos, limites ou existência/compatibilidade das referências.
- `handleCreateSubmit` chama `onCreateVessel` sem `await` e fecha/limpa o modal imediatamente. Não há estado de envio nem mensagem de erro local. A Promise rejeitada pode ocorrer depois que o formulário já desapareceu.
- Em `App.tsx`, `handleCreateVessel` pode criar primeiro um cliente via `POST /api/clients` quando não recebe `clienteId`, depois cria a embarcação via `POST /api/vessels` e, se solicitado, cria quatro tarefas com `Promise.all`. São gravações independentes: falha posterior pode deixar cliente/embarcação sem os registros complementares esperados. A UI atual passa `generateTasks=false`, portanto o ramo das quatro tarefas não é acionado por este formulário.
- A função `handleOpenModal` em `VesselsList` busca clientes atualizados, mas o botão efetivo abre o modal diretamente com `setIsModalOpen(true)`; o helper não é usado. O estado de clientes depende da prop sincronizada por efeito.
- O backend oferece `GET /` e `GET /list`, ambos autenticados; `POST /` exige permissão de cadastro. A listagem raiz retorna todas as embarcações e a UI usa esse contrato legado.

### 83.2 Detalhe, edição e mudança de status

- O detalhe apresenta abas Documentos & Laudos, Histórico Financeiro e Propostas; agrega em memória OS, propostas e lançamentos recebidos a partir das coleções passadas por `App.tsx`.
- A edição de dados cadastrais chama `onUpdateVessel`; o callback do App aguarda `PUT /api/vessels/:id`, mas captura a falha apenas com `console.error`. O modal fecha antes de qualquer confirmação porque o componente não aguarda o callback nem recebe estado de erro.
- O botão de status chama `onUpdateVesselStatus`. O App atualiza lista e embarcação selecionada otimisticamente e dispara `apiPut` sem `await`, sem tratamento de rejeição e sem rollback. A regra backend de conclusão já foi detalhada na seção 64 e permanece coberta por PEND-065/PEND-159; os caminhos financeiros derivados continuam em PEND-158.
- A rota `PUT /api/vessels/:id` verifica pré-condições de conclusão (OS ativas, documentos/últimas versões e saldo de recebíveis) antes de atualizar. A consulta e o UPDATE continuam separados, sem transação/lock compartilhado, conforme PEND-065/PEND-159. O endpoint também aceita vários campos cadastrais/financeiros no mesmo body; validação e separação de comandos permanecem em PEND-064/PEND-158.
- Há uma fragilidade adicional de payload parcial: quando `comprimento`, `boca` ou `pontal` são enviados explicitamente como `null`, o handler chama `.toString()` diretamente. Isso pode lançar exceção e responder 500 em vez de aceitar null/retornar 400. A validação central de schema em PEND-064 deve cobrir esse caso.
- O modal não recebe flags específicas para editar embarcação, criar tarefa, lançar pagamento ou gerar proposta. Alguns controles são renderizados sem gate local por capacidade; a autorização real depende do endpoint. Isso pode oferecer ações que o servidor rejeitará para perfis sem a permissão correspondente. A matriz completa continua em PEND-061/PEND-106.

### 83.3 Tarefas e anexos criados a partir do detalhe

- O formulário de novo documento/laudo coleta título, tipo, responsável, certificadora, prazo, arquivo opcional e observações.
- Se houver arquivo, o componente faz primeiro `POST /api/upload`; em seguida chama `onCreateTask` sem `await` e fecha o modal. O App cria a tarefa por `POST /api/tasks` e só então atualiza o estado React.
- Upload e criação da tarefa são operações distintas. Se o upload concluir e a criação da tarefa falhar, o arquivo pode permanecer sem vínculo de negócio; isso amplia o requisito de proveniência/reconciliação de PEND-067. O endpoint de tarefas exige `EXECUTAR_VISTORIA`, mas o modal não recebe um indicador dessa permissão para ocultar/desabilitar o controle.
- O componente marca a tarefa como `pronto` quando recebeu URL do upload, embora o estado represente a existência de anexo e não necessariamente revisão/aprovação técnica. A semântica deve ser separada na máquina de estados de PEND-078.
- A falha HTTP do upload é tratada parcialmente; se o upload falhar, a UI ainda prossegue e registra a tarefa sem anexo após mostrar aviso. A falha de `POST /api/tasks` ocorre em callback assíncrono não aguardado e não é apresentada no modal.

### 83.4 Recebimentos e propostas vinculadas

- O formulário de pagamento coleta valor, tipo, forma e observação e chama `onAddPayment` sem `await`; fecha o modal imediatamente. O App persiste em `POST /api/finance`, atualiza estado e recarrega dados, mas uma rejeição pode ocorrer após o fechamento sem feedback no componente.
- A rota financeira e suas regras de ledger/estorno já foram aprofundadas nas seções 50 e 61; a reconstrução deve evitar que o detalhe da embarcação crie recebimento por caminho paralelo que ignore o agregado canônico de contas a receber. PEND-110, PEND-111 e PEND-158 permanecem aplicáveis.
- A aba de propostas permite gerar proposta e abrir PDF/impressão; o callback navega para o módulo comercial. A integridade do aceite, cálculo e numeração já está coberta por PEND-119, PEND-120 e PEND-126.

### 83.5 Cadastros auxiliares e certificadoras

- `RegistrationsView` carrega clientes, certificadoras, serviços e embarcações em quatro chamadas paralelas; mantém filtros e paginação de clientes no frontend.
- A seção Clientes & Contatos exibe dados de contato e embarcações vinculadas; edição/criação usa `POST/PUT /api/clients`. A seção Outros cadastros permite criar/editar certificadoras e criar/editar/desativar serviços. A UI de certificadoras não apresenta ação de desativação, embora `DELETE /api/certifiers/:id` exista e marque `ativo=false`.
- `GET /api/certifiers` retorna registros ativos e inativos; a UI filtra inativos localmente. A lista de certificadoras usada no cadastro de embarcação e no detalhe é, porém, um conjunto hardcoded de opções, não o catálogo dinâmico cadastrado em `RegistrationsView`. Certificadoras novas podem existir no cadastro sem aparecer nos seletores desses fluxos.
- As regras de exposição de dados pessoais, duplicidade concorrente, validação e semântica PUT de clientes/certificadoras já estão registradas em PEND-171/PEND-172. As inconsistências entre catálogo dinâmico e opções hardcoded são requisito de integração a incluir na reconstrução, sem nova pendência isolada nesta etapa.

### 83.6 Rastreabilidade UI → API → persistência

| Tela/ação | UI / callback | Contrato backend | Persistência/efeito | Estado da evidência |
|---|---|---|---|---|
| Listar embarcações | `VesselsList` via estado global | `GET /api/vessels` | `vessels` | Código estático |
| Buscar/paginar embarcações | Filtros locais | `GET /api/vessels/list` existe, mas não é usado pela tela | Consulta paginada disponível, sem consumidor identificado aqui | Código estático |
| Criar embarcação | `onCreateVessel` → `handleCreateVessel` | `POST /api/vessels`; condicional `POST /api/clients` | `vessels`, possivelmente `clients`; tarefas opcionais em chamadas separadas | Código estático |
| Editar dados | `onUpdateVessel` → `handleUpdateVessel` | `PUT /api/vessels/:id` | `vessels` | Código estático; erro só no console |
| Concluir/reabrir | `onUpdateVesselStatus` | `PUT /api/vessels/:id` | `vessels`, com pré-condições de OS/documentos/recebíveis na conclusão | Código estático; UI otimista sem rollback |
| Criar tarefa/laudo | `onCreateTask` → `handleCreateTask` | `POST /api/tasks` | `tasks` | Código estático; modal não aguarda resposta |
| Anexar arquivo da tarefa | `POST /api/upload`, depois callback de criação/atualização | `POST /api/upload`; `POST /api/tasks` ou `PUT /api/tasks/:id` | Storage físico e metadados da tarefa em operações separadas | Código estático; risco de órfão |
| Lançar pagamento | `onAddPayment` → `handleAddPayment` | `POST /api/finance` | `financial_entries` e reconciliação financeira | Código estático; modal fecha antes da confirmação |
| Clientes/certificadoras/serviços | `RegistrationsView` | GET/POST/PUT/DELETE por módulo | `clients`, `certifiers`, `services` | Código estático |

### 83.7 Requisitos de reconstrução

1. Padronizar todos os formulários assíncronos com estado submitting, bloqueio de duplo envio, await, erro contextual e fechamento somente após confirmação persistida.
2. Transformar criação de embarcação e seus efeitos complementares em comando de domínio transacional/idempotente; não criar cliente incidentalmente sem regra explícita de cadastro/associação.
3. Usar upload em staging e vinculação transacional/reconciliável para tarefas e demais anexos; permitir retry seguro e identificar objetos órfãos.
4. Separar comandos cadastrais, financeiros e de workflow; remover escrita direta de indicadores financeiros e manter um único ledger/saldo canônico.
5. Aplicar autorização por capacidade no frontend para UX e, obrigatoriamente, no servidor; esconder/desabilitar controles sem permissão e testar respostas negativas.
6. Substituir listas hardcoded de certificadoras por catálogo dinâmico validado pelo servidor, mantendo compatibilidade histórica de nomes.
7. Adotar paginação/filtragem server-side na lista de embarcações para coleções grandes e retirar dados completos desnecessários do bootstrap.
8. Validar payloads com schema compartilhado, incluindo null explícito, decimal, enum, referência e limites, antes de qualquer persistência.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-190 | Padronizar submissões assíncronas do módulo de embarcações (criação/edição, tarefa/anexo e recebimento) com await, loading, prevenção de duplicidade, erro visível, confirmação antes de fechar e reconciliação de gravações parciais | P1 | Componentes fecham modais antes de callbacks assíncronos; falha de criação de tarefa após upload pode deixar arquivo órfão; edição/status falhos não têm feedback/rollback consistente |

**Evidências:** `src/components/VesselsList.tsx` — filtros, formulário de cadastro e fechamento imediato; `src/components/VesselDetailModal.tsx` — edição, criação de tarefa/anexo, recebimento, status e ações de proposta; `src/App.tsx` — `handleCreateVessel`, `handleUpdateVessel`, `handleUpdateVesselStatus`, `handleCreateTask`, `handleAddPayment` e montagem dos componentes; `src/server/routes/vessels.ts` — GET, GET /list, POST e PUT; `src/server/routes/tasks.ts` — agenda, GET, POST e PUT; `src/server/routes/clients.ts`; `src/server/routes/certifiers.ts`; `src/components/RegistrationsView.tsx`.

**Limites:** inspeção estática de código; nenhum cliente, certificadora, serviço, embarcação, tarefa, arquivo ou lançamento financeiro foi criado/alterado. Nenhuma rota foi chamada por HTTP, nenhum modal foi aberto no browser e nenhum perfil foi testado. As conclusões sobre falha parcial decorrem da ordem explícita das chamadas e do não aguardamento das Promises, não de reprodução em runtime.

### 83.8 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 83 seções, 83 entradas no sumário e 190 IDs únicos de pendência. A validação deve confirmar sequência contínua de PEND-001 a PEND-190, sem seção ausente/duplicada e com as 48 tabelas do dicionário físico preservadas. Os IDs PEND-001 a PEND-012 continuam duplicados intencionalmente no resumo histórico e no registro detalhado; os demais devem aparecer uma vez.

A validação estrutural não comprova execução de jornadas em runtime nem reconciliação do banco de produção.


## 84. Ordens de serviço — quadro Kanban, filtros terminais e atualização da coleção

Esta etapa cruzou `ServiceOrdersView.tsx`, os efeitos de carregamento de OS no `App.tsx` e as rotas de coleção em `src/server/routes/service-orders.ts`. O foco foi a lista operacional, não o dossiê detalhado já rastreado na seção 82.

### 84.1 Contrato visual do Kanban e grade

- A tela oferece dois modos: Kanban e Grade. Os cartões abrem o detalhe via `onOpenOrder(os.id)`; não há mutação de OS diretamente no cartão.
- A busca local considera número da OS, embarcação, cliente e número da proposta.
- O filtro padrão `all` exclui OS concluídas/canceladas; as pílulas de status permitem selecionar individualmente todos os estados declarados em `ST_LABELS`, incluindo `concluida` e `cancelada`.
- O Kanban declara seis colunas: Agendamento, Em Campo, Laudos & Revisão, Análise Externa, Entrega & Pendências e Validação Final. Nenhuma coluna inclui os estados terminais `concluida` ou `cancelada`.
- Se o usuário selecionar um desses estados enquanto estiver no modo Kanban, `filtered.length` é maior que zero, então a tela não mostra o estado vazio geral; entretanto, todas as seis colunas filtram zero cartões e a OS desaparece visualmente. No modo Grade, o mesmo filtro mostra os cartões. A interface deve incluir uma coluna/área de encerradas ou trocar automaticamente para Grade ao filtrar estado terminal.
- O quadro usa contagens locais sobre a coleção carregada; não existe paginação ou carregamento incremental na própria tela.

### 84.2 Carregamento, escopo e polling

- O `App.tsx` busca `GET /api/service-orders` e `GET /api/service-orders/notifications` em um efeito separado, somente para usuários com acesso ao módulo. O polling de OS executa novamente a cada 10 segundos; o callback `refreshOsList` também busca a coleção raiz completa.
- A rota raiz consulta em paralelo OS, propostas, embarcações, clientes, itens, usuários, entregas e remessas. Depois calcula visibilidade e monta DTOs em memória. Para admin/financeiro retorna todas as OS; para os demais considera atribuição em item ou entrega e limita os itens retornados aos atribuídos.
- A rota `GET /list` já existe como coleção leve e paginada, com filtros por status e texto, mas o componente não a utiliza. A rota raiz carrega relações e resumo de remessa para todas as OS visíveis em cada polling, mesmo quando a tela só precisa dos dados do cartão.
- Há diferença de escopo entre as duas coleções: `GET /` inclui OS em que o usuário é responsável pela entrega; `GET /list` monta o conjunto de IDs somente a partir de itens atribuídos. Migrar o frontend para `/list` sem unificar a política excluiria da lista OS visíveis pelo caminho de entrega.
- O filtro de busca da UI também considera embarcação, cliente e proposta, enquanto a rota paginada atual pesquisa número/status da OS. O contrato paginado precisa oferecer os mesmos campos de busca e ordenação estável antes de substituir a rota raiz.
- A lista de notificações é consultada separadamente e pertence ao usuário autenticado; ela não é a fonte dos cartões.

### 84.3 Rastreabilidade UI → API

| Ação/controle | Implementação | Contrato/efeito |
|---|---|---|
| Alternar Kanban/Grade | Estado local `viewMode` | Sem chamada HTTP |
| Buscar | `searchTerm` e filtro em memória | Sem chamada HTTP |
| Filtrar por status | Estado local `filter` | Sem chamada HTTP |
| Abrir OS | `onOpenOrder` → `openOsDetail` | `GET /api/service-orders/:id`; validação de acesso ao detalhe já documentada na seção 71 |
| Atualizar | `onRefresh` → `refreshOsList` | `GET /api/service-orders`; substitui coleção global |
| Polling | efeito do App a cada 10 segundos | Repete GET da coleção completa e GET de notificações |
| Notificações | efeito do App | `GET /api/service-orders/notifications`, restrito ao usuário |

### 84.4 Requisitos de reconstrução

1. Tornar todos os estados visíveis em Kanban, Grade ou uma área explícita de histórico/encerradas; nenhum filtro válido pode produzir quadro visualmente vazio quando existem resultados.
2. Adotar coleção leve paginada como contrato principal da lista, com filtros e busca equivalentes aos da UX, ordenação estável e contagens por status sem baixar todo o dossiê.
3. Unificar a política de visibilidade por recurso entre `GET /`, `GET /list`, detalhe, notificações e dashboard, incluindo atribuição a item, responsabilidade da OS e responsabilidade da entrega segundo a matriz aprovada.
4. Substituir polling global fixo de 10 segundos por atualização incremental/condicional, invalidação após comandos e intervalo adaptativo; medir carga e latência com dados sintéticos representativos.
5. Preservar o detalhe completo somente em `GET /:id`, com autorização por recurso aplicada antes de retornar dados técnicos/comerciais.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-191 | Tornar OS concluídas e canceladas visíveis no Kanban/histórico ou encaminhar automaticamente filtros terminais para uma visualização que apresente os cartões | P2 | Pílulas incluem estados terminais, mas nenhuma coluna Kanban os aceita; com filtro terminal, a coleção filtrada existe e as seis colunas ficam vazias |
| PEND-192 | Migrar a lista de OS para coleção leve paginada e atualização incremental, preservando busca por embarcação/cliente/proposta e unificando escopo de atribuição entre lista raiz e /list | P1 | App usa GET raiz completo e polling a cada 10s; GET /list existe, mas não é usado e tem escopo mais restrito que a rota raiz |

**Evidências:** `src/components/ServiceOrdersView.tsx` — estados, filtros, colunas Kanban, grade e cartões; `src/App.tsx` — efeito de polling, `refreshOsList`, `openOsDetail` e montagem de `LazyServiceOrdersView`; `src/server/routes/service-orders.ts` — `GET /`, `GET /list` e `GET /notifications`.

**Limites:** inspeção estática. Não houve login, abertura de OS no browser, chamada HTTP, medição de latência/carga, simulação de perfil nem alteração de estado. A ausência de cartões em filtro terminal é deduzida diretamente do conjunto de estados das colunas e da lógica de renderização, não reproduzida visualmente.

### 84.5 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 84 seções, 84 entradas no sumário e 192 IDs únicos de pendência, mantendo a sequência contínua PEND-001 a PEND-192 e as 48 tabelas do dicionário físico. As duplicações intencionais de PEND-001 a PEND-012 permanecem restritas ao resumo histórico e ao registro detalhado.


## 85. Protocolos & Entregas — listagem, remessas, respostas externas e documentos finais

Esta etapa cruzou `ProtocolsView.tsx`, `ProtocolSlipModal.tsx`, callbacks de `App.tsx`, `src/server/routes/protocols.ts` e as rotas genéricas de upload. O objetivo foi fechar a jornada visual e seus contratos reais, distinguindo pacote em rascunho, remessa comprovada, resposta externa, documento final e reabertura suplementar.

### 85.1 Listagem, métricas e busca

- `ProtocolsView` recebe a coleção completa por prop; calcula métricas de total, aguardando análise, exigência e aprovados localmente.
- Busca local percorre número do protocolo, embarcação, órgão/empresa, cliente e nomes de documentos; o filtro de status percorre os estados atuais e alguns estados legados.
- `App.tsx` carrega `GET /api/protocols` no bootstrap de dados quando o usuário tem acesso ao módulo. A rota raiz hidrata todos os protocolos com remessas, documentos de remessa, respostas, anexos, eventos, arquivos finais e estado de entrega.
- `GET /api/protocols/list` já implementa paginação e filtros por status/tipo/número, mas o componente não o utiliza. A busca paginada não reproduz todos os campos pesquisáveis na UI. A listagem raiz e a consulta por ID exigem autenticação, mas não aplicam autorização por OS/participação; isso permanece em PEND-177.
- A tela não possui paginação ou carregamento incremental; métricas e busca dependem da coleção completa hidratada. PEND-194 cobre a migração da lista para consulta server-side sem perder os campos de busca.

### 85.2 Preparação de pacote e congelamento de versões

- O botão `Novo pacote externo` abre formulário com OS, documentos, tipo (certificadora/Capitania-DPC), data, órgão, destinatário/setor, canal, referência e observação.
- A OS é carregada por `GET /api/service-orders/:id`; o componente pré-seleciona documentos cuja última versão está revisada/aprovada internamente e ainda não foi aprovada externamente.
- O submit exige OS e ao menos um documento, ativa `busy`, chama `onCreateProtocol` e fecha o modal somente após a Promise resolver; erro é apresentado por alert.
- `App.tsx` adiciona data padrão e responsável e envia `POST /api/protocols`. O backend exige `REGISTRAR_ENVIO_RESPOSTA_EXTERNA` e cria em transação o protocolo em `rascunho`, a remessa inicial, os vínculos de documentos/versões e o evento de preparação. Também verifica pertencimento dos documentos à OS, versão aprovada/revisada e conclusão dos serviços.
- A tela informa explicitamente que a preparação do pacote não envia os documentos ao órgão; o envio é externo e deve ser comprovado depois. Contudo, o campo `dataEnvio` é persistido já na criação do rascunho, enquanto a confirmação posterior grava `enviadoEm` na remessa. A reconstrução deve distinguir data de preparação, data declarada de envio e instante de confirmação, sem apresentar data de rascunho como prova de envio.
- O botão de criação e ações de estado são exibidos com base no status, não em permissões específicas recebidas como props. O servidor protege mutações com a permissão de protocolo; para perfis sem ela, a UI pode apresentar ações que falharão por autorização. A matriz de controles/perfis permanece em PEND-061/PEND-106.

### 85.3 Confirmação de envio e resposta externa

- Para protocolo em rascunho, `Comprovar envio` abre formulário com canal, referência e comprovante obrigatório. A UI envia o arquivo primeiro por `POST /api/upload`, depois chama `POST /api/protocols/:id/confirm-dispatch`.
- O backend valida canal permitido, comprovante e rastreio para correio; em uma transação valida estado/OS/serviços e atualiza remessa, protocolo, OS, documentos e eventos. O arquivo físico, porém, é criado antes da transação de domínio; falha posterior pode deixar upload órfão, conforme PEND-067/PEND-189.
- Para protocolo aguardando análise, `Registrar resposta` permite resultado aprovado, aprovado com observações ou exigência, documentos afetados, data, motivo e comprovante obrigatório. A UI também faz upload antes de chamar `POST /responses`.
- O backend valida enum, anexos, documentos pertencentes à remessa atual e estado do protocolo; a transação cria resposta/vínculos, atualiza resultados dos documentos, estado do protocolo/OS e eventos. A seleção vazia de documentos é rejeitada pelo backend, mas o formulário não impede o envio antes da chamada.
- A transição de exigência para correção usa `Enviar correção N`; o componente carrega novamente a OS, permite selecionar versões revisadas/aprovadas e chama `POST /resend`. O backend cria nova remessa/ciclo e atualiza documentos, protocolo, OS e eventos em transação.
- O endpoint de reenvio não aplica a mesma allowlist de canal/referência externa da confirmação inicial. PEND-085 já registra a necessidade de padronizar essa validação. PEND-086 cobre idempotência de resposta/reenvio.

### 85.4 Arquivos finais e entrega suplementar

- Após aprovação externa, a tela identifica documentos sem arquivo final e permite anexar um arquivo por documento. Cada arquivo é enviado por `POST /api/upload` e depois vinculado por chamada individual a `POST /final-documents`.
- O backend valida protocolo aprovado, serviços concluídos, documento pertencente à OS e aprovação externa; em transação insere arquivo final, evento, tenta criar tarefa de entrega e reconcilia prontidão. A unicidade por protocolo/documento é verificada por consulta prévia e erro `FINAL_FILE_EXISTS`; PEND-087 permanece aplicável.
- A UI envia vários documentos em sequência, mas o conjunto inteiro não é uma operação atômica. Se um dos uploads/vínculos falhar depois de documentos anteriores terem sido persistidos, o modal apenas exibe alert, não chama `onSaved` e não atualiza o protocolo pai. A lista `pending` continua derivada da prop antiga; ao tentar novamente, pode reenviar primeiro um documento já salvo e receber `FINAL_FILE_EXISTS`, impedindo o avanço aos documentos restantes sem recarregar os dados.
- A ação suplementar aparece somente para admin quando protocolo está aprovado, todos os documentos finais existem e a entrega não está pendente/em andamento. O backend exige papel admin, insere arquivo suplementar, cria ou reabre entrega, atualiza OS, eventos e notificação em transação.
- O fluxo suplementar também faz upload genérico antes do comando; falha de validação/transação pode deixar arquivo sem vínculo. A preservação do arquivo anterior e a reabertura da entrega são comportamento intencional e devem permanecer auditáveis.

### 85.5 Termo, e-mail e WhatsApp

- `ProtocolSlipModal` gera o PDF no cliente e disponibiliza download e impressão local. Falha de geração/download é apresentada no próprio modal.
- Para e-mail, a UI resolve endereço do cliente/embarcação e, se ausente, consulta `GET /api/protocols/:id/email-recipient`. O envio usa `POST /send-email`, com destinatário editável, assunto, mensagem e PDF Base64.
- O backend exige a permissão de protocolo e valida formato do endereço/PDF não vazio; aceita override de destinatário informado no body. PEND-083/PEND-178 continuam aplicáveis para limitar destinatário e provar autorização/proveniência. O evento de envio é gravado após a tentativa do serviço de e-mail, mantendo PEND-068 para outbox/idempotência.
- O compartilhamento WhatsApp usa Web Share API com PDF quando disponível; no fallback baixa o PDF e abre WhatsApp Web com texto para o usuário anexar manualmente. A mensagem de sucesso diz que o termo foi preparado para compartilhamento, não que foi entregue; não é prova de recebimento.
- O endpoint de e-mail do destinatário e as rotas GET do protocolo não verificam participação/escopo da OS antes de consultar os dados. PEND-177 já cobre autorização por recurso.

### 85.6 Rastreabilidade UI → API → persistência

| Jornada | UI/callback | Contrato | Persistência/efeito |
|---|---|---|---|
| Listar protocolos | Props `protocols` do App | `GET /api/protocols` | Hidrata protocolos, remessas, respostas, anexos, eventos, arquivos finais e entregas |
| Preparar pacote | `createProtocol` → `onCreateProtocol` | `POST /api/protocols` | Protocolo rascunho, remessa inicial, documentos/versões e evento em transação |
| Carregar OS | `loadOs` | `GET /api/service-orders/:id` | Leitura do dossiê; autorização incompleta já registrada na seção 71 |
| Comprovar envio | `ConfirmDispatchModal` | `POST /api/upload` → `POST /:id/confirm-dispatch` | Storage primeiro; depois remessa, protocolo, OS, documentos e eventos em transação |
| Registrar resposta | `ResponseModal` | `POST /api/upload` → `POST /:id/responses` | Storage primeiro; depois resposta, vínculos, documentos, estados e eventos em transação |
| Reenviar correção | `ResendModal` | `POST /:id/resend` | Nova remessa/ciclo, documentos, protocolo, OS e eventos em transação |
| Anexar documentos finais | `FinalDocumentsModal` | Repetição de `POST /api/upload` + `POST /:id/final-documents` | Arquivo físico e cada vínculo persistidos separadamente |
| Anexar suplementar | `SupplementalFinalDocumentModal` | `POST /api/upload` → `POST /:id/final-documents/supplemental` | Arquivo físico primeiro; arquivo final/entrega/OS/eventos/notificação em transação |
| Termo por e-mail | `ProtocolSlipModal` | `GET /:id/email-recipient`, `POST /:id/send-email` | E-mail externo e evento de protocolo |
| Termo WhatsApp | `ProtocolSlipModal` | Web Share API ou download + abertura de wa.me | Compartilhamento manual, sem confirmação de entrega |

### 85.7 Requisitos de reconstrução

1. Criar endpoint de lote para anexação de documentos finais, validando e vinculando todos os itens em uma transação; alternativamente, tornar cada item idempotente e reconciliar/atualizar o protocolo pai após qualquer falha parcial.
2. Implementar staging de upload, vínculo de negócio, compensação e rotina de reconciliação de objetos órfãos em todos os fluxos de protocolo.
3. Migrar listagem para `GET /list`, ampliar filtros server-side para os campos da busca atual e calcular métricas sem hidratar toda a história de cada protocolo.
4. Aplicar autorização por OS/participação em listagens, detalhe e consulta de destinatário; limitar ações na UI por permissão e preservar enforcement no servidor.
5. Validar canal, referência, data civil, destinatário e documento/versão em schemas compartilhados nos comandos iniciais e de reenvio.
6. Formalizar estados e datas distintas para pacote preparado, remessa enviada, envio comprovado, resposta recebida, aprovação externa, arquivo final e entrega concluída.
7. Usar outbox para e-mail, idempotência para respostas/reenvios/confirmações e eventos imutáveis para cada mudança.
8. Manter WhatsApp como compartilhamento iniciado/manual, nunca como prova de entrega; registrar somente o que o cliente/usuário realmente confirmou.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-193 | Tornar a anexação de múltiplos documentos finais em lote atômica ou idempotente, com refresh/reconciliação após falha parcial e retomada sem bloquear em FINAL_FILE_EXISTS | P1 | Modal envia e vincula arquivos sequencialmente; falha intermediária deixa documentos anteriores persistidos e protocolo pai desatualizado, fazendo retry reiniciar por item já existente |
| PEND-194 | Migrar a listagem de Protocolos & Entregas para consulta paginada server-side com busca equivalente à UI, métricas agregadas e hidratação sob demanda do histórico | P1 | App usa GET raiz sem paginação e hidrata todos os protocolos; GET /list existe, mas não é consumido e pesquisa apenas número/status/tipo |

**Evidências:** `src/components/ProtocolsView.tsx` — listagem, métricas, criação, resposta, reenvio, anexos finais e suplementares; `src/components/ProtocolSlipModal.tsx` — PDF, destinatário, e-mail e WhatsApp; `src/App.tsx` — `fetchData`, `handleCreateProtocol` e props; `src/server/routes/protocols.ts` — GET raiz/list/detalhe/email-recipient, criação, confirmação, respostas, arquivos finais, suplementar, reenvio e e-mail; `src/server/routes/uploads.ts` — upload genérico.

**Limites:** inspeção estática. Nenhum protocolo foi criado, enviado, respondido, aprovado ou reaberto; nenhum e-mail foi enviado; nenhum arquivo foi carregado; nenhuma chamada HTTP ou teste de perfil foi executado. A falha de retomada em lote é inferida da sequência de chamadas, estado derivado de props e resposta `FINAL_FILE_EXISTS`; não foi reproduzida em runtime.

### 85.8 Verificação estrutural desta etapa

O verificador estrutural será atualizado para exigir 85 seções, 85 entradas no sumário e 194 IDs únicos de pendência, com sequência contínua PEND-001 a PEND-194 e 48 tabelas no dicionário físico. As duplicações intencionais de PEND-001 a PEND-012 permanecem limitadas ao resumo histórico e ao registro detalhado.


## 86. Financeiro — recebíveis, pagáveis, lançamentos, baixas e recibos

Esta etapa cruzou `FinancialView.tsx`, `PaymentReceiptModal.tsx`, callbacks/estado do `App.tsx`, `src/server/routes/finance.ts`, `receivables.ts` e `payables.ts`. O foco foi a experiência financeira real, suas fontes de dados e o caminho de cada ação até o ledger.

### 86.1 Bootstrap e fontes de dados

- Para usuários com acesso ao módulo financeiro, `App.tsx` carrega em paralelo `GET /api/finance`, `GET /api/receivables` e `GET /api/finance/summary`; a tela recebe lançamentos, recebíveis e resumo consolidado como props.
- `FinancialView` usa `financialSummary` do servidor quando disponível; mantém cálculo local de fallback. A posição por embarcação e a lista de recebíveis são calculadas a partir de `accounts_receivable` e pagamentos agregados; histórico usa a coleção de `financial_entries`.
- A aba de contas a pagar faz três requisições adicionais (`GET /api/payables`, `/categories`, `/suppliers`) ao entrar em Resumo ou Pagar. A coleção pagável fica em estado local.
- As listas paginadas do frontend são fatias em memória: `receivablePage`, `entryPage` e `payablePage`. Os endpoints `GET /api/receivables/list`, `GET /api/payables/list` e a paginação condicional de `GET /api/finance` não são utilizados por esta tela.
- `GET /api/receivables` carrega todas as contas, propostas e OS e depois consulta pagamentos individualmente por recebível (N+1). `GET /api/payables` percorre todas as contas e chama `summary(id)` sequencialmente; esse helper consulta lançamentos e pode atualizar status, tornando o GET mutável, já coberto por PEND-151.
- A rota `GET /api/finance/summary` calcula valores agregados no servidor e usa pagamentos ativos para recebíveis; os cálculos de fallback no componente não replicam integralmente todas as regras de ativo/estorno. O resumo do servidor deve ser a única fonte canônica, e os fallbacks devem ser apenas estado de carregamento claramente identificado.

### 86.2 Recebíveis e baixas

- A aba Receber filtra por proposta/OS, embarcação e cliente; oferece status Todos/Pendentes/Pagos, paginação local, detalhes e histórico de pagamentos por `GET /api/receivables/:id`.
- O botão Baixar abre o formulário compartilhado. Em modo de quitação exige uma conta selecionada; valida valor positivo e impede valor maior que o saldo informado pelo estado local. O backend revalida dentro de transação e usa advisory lock por conta, grava `financial_entries` e `payments`, recalcula recebível, atualiza valor recebido da embarcação e reconcilia prontidão da OS.
- A baixa vinculada usa `POST /api/receivables/:id/payments`; entradas não conciliadas/despesas seguem `POST /api/finance`. A distinção é visível na UI, mas a seleção vazia permite deliberadamente lançar entrada sem reduzir saldo de OS.
- O formulário de lançamento pode anexar NF: executa `POST /api/upload` antes de gravar a entrada/pagamento. O upload e a transação financeira não são atômicos; falha posterior pode deixar arquivo órfão. A falha HTTP do upload retorna sem feedback e falha de transporte/API não é capturada por `try/catch`; o botão não tem estado submitting, permitindo tentativas repetidas. PEND-067 e PEND-152 devem incluir esse comportamento de UI.
- A consulta de detalhes não tem estado de erro/loading estruturado; se a chamada falhar, a linha expandida pode permanecer em “Carregando histórico...”.

### 86.3 Contas a pagar

- A tela permite cadastrar conta com descrição, valor original, vencimento, fornecedor e categoria. O estado também contém `competencia`, mas não há campo visual correspondente no formulário; o POST envia esse campo vazio.
- O endpoint `POST /api/payables` exige descrição e valor positivo, mas a UI não tem loading/anti-duplo-submit; mostra mensagem genérica para qualquer resposta não OK.
- A tabela é paginada localmente e não possui filtro/busca. O endpoint paginado existe, mas não é usado.
- O botão Dar Baixa abre `window.prompt` apenas para o valor e envia `POST /api/payables/:id/payments` com `{ valor }`. O backend preenche forma de pagamento como PIX, data atual e observação com a descrição da conta. Portanto, mesmo que o pagamento real tenha ocorrido por transferência, boleto ou cheque, a baixa criada pela UI será registrada como PIX. A tela deve coletar forma/data/referência e comprovante, não assumir PIX.
- O endpoint de baixa calcula saldo por `summary()` antes do INSERT e não agrupa consulta/validação/inserção em uma transação com lock; concorrência e pagamentos em conta cancelada continuam em PEND-042/PEND-043/PEND-152.
- Cancelamento solicita motivo via prompt, mas o handler atualiza apenas `status=cancelado`; não persiste motivo nem autoria no registro. PEND-152 já cobre.
- Os controles de baixa/cancelamento são exibidos somente para admin ou `financeiro_administracao`; demais perfis recebem consulta. A regra visual não substitui a permissão backend.

### 86.4 Histórico, NF-e e recibos

- Histórico permite busca local por embarcação, cliente, observação e NF, filtro por natureza/tipo/embarcação/período, paginação local, anexar/editar NF e abrir recibo PDF. Exportação CSV fica limitada a quem pode administrar; PDF é gerado no cliente.
- `handleSaveNfSubmit` faz upload antes de ativar `isSavingNf` e antes do bloco `try/catch`. Uma falha de transporte pode gerar rejeição não tratada; o botão não fica desabilitado durante o upload. Se o upload conclui e `PUT /api/finance/:id` falha, o arquivo fica sem vínculo, coberto por PEND-067.
- `PaymentReceiptModal` gera PDF localmente. O número exibido é `entry.reciboNumero` ou, na ausência, um identificador derivado do ID do lançamento (`REC-...`). A interface chama `POST /api/finance/:id/send-receipt-email` para e-mail, mas não chama `POST /api/receivables/payments/:id/receipt`, que é o endpoint responsável por criar registro na tabela `receipts` e gerar número sequencial. A busca estática em `src` encontrou a rota somente na declaração backend, sem consumidor frontend.
- Consequentemente, o botão “Recibo Oficial” não garante que exista registro correspondente em `receipts`; o PDF pode ser baixado/compartilhado com número sintético. PEND-153 deve cobrir o vínculo obrigatório entre emissão PDF, registro persistido, allocator e pagamento.
- O botão WhatsApp compartilha arquivo pela Web Share API ou baixa o PDF e abre WhatsApp para anexo manual. A função não exibe feedback próprio de sucesso/falha; erro é enviado apenas a `console.error`. O envio por e-mail usa o endereço cadastrado do cliente/embarcação e apresenta o resultado da API; PEND-115/PEND-116/PEND-179 permanecem aplicáveis.
- O recibo renderizado contém dados empresariais e assinatura configurável; na ausência de configuração, usa fallback de signatário textual. A reconstrução deve definir quando um recibo exige assinatura/autorização e não confundir PDF gerado no browser com documento fiscal/recibo oficialmente emitido.

### 86.5 Rastreabilidade UI → API → ledger

| Jornada | UI/callback | Contrato | Efeito persistido |
|---|---|---|---|
| Bootstrap financeiro | App props | `GET /api/finance`, `GET /api/receivables`, `GET /api/finance/summary` | Lê lançamentos, recebíveis, pagamentos e agregados |
| Detalhes de recebível | `openReceivableDetails` | `GET /api/receivables/:id` | Lê pagamentos e histórico |
| Baixa de recebível | `onRecordReceivablePayment` | `POST /api/receivables/:id/payments` | Transação cria financial_entry + payment, recalcula saldo e prontidão |
| Entrada/despesa não vinculada | `onAddPayment` | `POST /api/finance` | Cria financial_entry e relações/anexos opcionais |
| Criar conta a pagar | Formulário Pagar | `POST /api/payables` | Cria accounts_payable |
| Baixar conta a pagar | Prompt Dar Baixa | `POST /api/payables/:id/payments` | Cria financial_entry tipo despesa ligado à conta |
| Cancelar conta a pagar | Prompt motivo | `POST /api/payables/:id/cancel` | Altera status; motivo não é persistido |
| Anexar NF | Modal NF | `POST /api/upload` → `PUT /api/finance/:id` | Storage e metadados em operações distintas |
| Emitir recibo | `PaymentReceiptModal` | PDF local; endpoint de criação `POST /api/receivables/payments/:id/receipt` sem consumidor UI | PDF não garante linha em `receipts` |
| Enviar recibo | `PaymentReceiptModal` | `POST /api/finance/:id/send-receipt-email` | Envia PDF por e-mail; não cria registro de recibo |
| Exportar | CSV/PDF no browser | Geração local; endpoint CSV também existe | Arquivo baixado no cliente |

### 86.6 Requisitos de reconstrução

1. Usar os endpoints paginados para recebíveis, pagáveis e lançamentos; incluir busca/filtros server-side, agregados por período/status e hidratação sob demanda.
2. Eliminar N+1 de GET de recebíveis/pagáveis com agregações SQL e manter GET sem side effects.
3. Transformar baixa de contas a pagar em formulário que capture forma de pagamento real, data, referência e comprovante; nunca assumir PIX por omissão.
4. Fazer todas as operações financeiras assíncronas com submitting, bloqueio de duplo envio, mensagens de erro e retry seguro; não deixar upload órfão.
5. Separar a criação do compromisso (accounts_payable) da liquidação (financial_entries), com lock/transação, estado cancelado bloqueado e estorno auditável.
6. Implementar comando único de emissão de recibo: reservar número de forma transacional/idempotente, persistir `receipts`, gerar PDF a partir do registro persistido e atrelar envio ao mesmo recibo.
7. Garantir que o PDF de recibo reflita pagamento ativo, dados do pagador/beneficiário, forma, data, número e assinatura autorizada; impedir recibo de despesa/estorno ou pagamento inexistente.
8. Unificar saldo/status de recebíveis/pagáveis, pagamentos ativos, estornos e indicadores de embarcação; não usar fallback divergente como se fosse fonte canônica.

| ID | Pendência | Prioridade | Estado |
|---|---|---|---|
| PEND-195 | Migrar listas financeiras de recebíveis, pagáveis e lançamentos para paginação/busca server-side com agregações em lote, evitando N+1 e carregamento integral no bootstrap | P1 | A UI pagina em memória; endpoints paginados existem, mas não são consumidos; GET raiz de recebíveis/pagáveis faz consultas repetidas por registro |
| PEND-196 | Coletar forma real de pagamento, data, referência e comprovante na baixa de contas a pagar, eliminando default silencioso de PIX e preservando competência | P1 | A UI envia somente valor para /payments; backend preenche PIX/data atual/descrição; formulário de criação não expõe o campo competência |

**Pendências ampliadas nesta etapa:** PEND-006 (competência e metadados financeiros), PEND-017/PEND-043/PEND-152 (concorrência e idempotência de baixa), PEND-044/PEND-153 (emissão/numeração de recibos), PEND-045/PEND-110/PEND-123 (agregados e pagamentos ativos), PEND-067 (uploads órfãos e proveniência), PEND-115/PEND-116/PEND-179 (destinatário e PDF de recibo).

**Evidências:** `src/components/FinancialView.tsx` — abas, filtros, paginação local, formulários, baixa, NF e histórico; `src/components/PaymentReceiptModal.tsx` — geração local, número fallback, e-mail e WhatsApp; `src/App.tsx` — bootstrap e callbacks financeiros; `src/server/routes/finance.ts` — resumo, lançamentos, e-mail, criação/edição e exclusão; `src/server/routes/receivables.ts` — recebíveis, detalhes, pagamentos e endpoint de recibo; `src/server/routes/payables.ts` — categorias, fornecedores, listagem, criação, baixa e cancelamento.

**Limites:** inspeção estática. Nenhuma baixa, conta, NF, recibo, e-mail ou cancelamento foi executado; nenhum dado financeiro operacional foi consultado; nenhuma chamada HTTP ou teste visual foi realizado. A ausência de consumidor do endpoint de recibo foi verificada por busca textual em `src`, mas não por telemetria de runtime. O efeito mutável de GET e os cálculos foram lidos no código.

### 86.7 Verificação estrutural desta etapa

O verificador estrutural será atualizado para exigir 86 seções, 86 entradas no sumário e 196 IDs únicos de pendência, mantendo sequência PEND-001 a PEND-196 e 48 tabelas no dicionário físico. PEND-001 a PEND-012 permanecem duplicados intencionalmente no resumo histórico e no registro detalhado.


## 87. Pendências e compromissos — visibilidade, atribuição, notificações e anexos

Esta etapa cruzou `CommitmentsView.tsx`, `src/server/routes/commitments.ts` e a montagem do componente em `App.tsx`. O foco foi fechar a cadeia entre responsável, destinatários, notificações, status e arquivos anexos, aproveitando as pendências já existentes PEND-058/PEND-059/PEND-060/PEND-166/PEND-167/PEND-168.

### 87.1 Listagem e política de visibilidade

- O componente faz `GET /api/commitments` ao montar, mantém coleção integral em estado local e calcula contadores de ativos, vencidos e resolvidos no browser. Não há busca, filtro, paginação ou carregamento incremental.
- A rota exige autenticação e o mount commitments, mas retorna todos os compromissos, usuários/responsáveis e anexos sem filtrar por `responsavelId` ou `destinatarios`. O escopo global de leitura continua em PEND-166.
- A API de pendências críticas é um recurso distinto; o guard global de módulo não substitui ACL por registro. PEND-168 permanece.
- O seletor de status aparece para todos os usuários na UI. O backend só permite que admin edite todos os campos e que o responsável principal altere exclusivamente status. Destinatários secundários e outros usuários autenticados podem ver o controle, mas receberão 403 ao salvar. A interface deve derivar ações permitidas do contrato de autorização, sem substituir enforcement no servidor.
- A tela é montada pelo App com `currentUser`, `vessels` e `users`; o callback opcional `onRefresh` não é passado. O componente faz sua própria recarga após as operações.

### 87.2 Criação, edição e notificações

- O botão Novo compromisso aparece somente para admin. O formulário inclui título, embarcação, responsável principal, prazo, prioridade, destinatários secundários, status, observações e seleção de PDFs.
- O POST valida título/embarcação/responsável/prazo e existência dos IDs de destinatários; grava o compromisso e depois grava notificações em uma operação separada. Se a inserção de notificações falhar, o endpoint responde 500 embora o compromisso já exista.
- O componente não guarda o ID retornado em estado antes de continuar o fluxo. Se o POST criar o compromisso mas a notificação falhar, o formulário permanece sem `form.id`; repetir o submit envia novo POST e pode criar compromisso duplicado.
- Mesmo quando o POST e as notificações concluem, o componente faz upload dos PDFs em uma segunda chamada. Se o upload falhar, o compromisso já existe, mas o formulário continua sem ID; ao tentar novamente, cria outro compromisso antes de repetir o upload. Esse é um caminho reproduzível pela ordem do código, ainda não testado em runtime, e deve ser incorporado à PEND-167.
- A edição envia primeiro `PUT /api/commitments/:id` e depois `POST /:id/anexos`. Falha no upload deixa os campos editados persistidos, mas a UI apresenta erro como se o conjunto não tivesse sido concluído; retry reenvia PUT e pode anexar os arquivos.
- A rota PUT valida papel/responsável, restringe não-admin a `status` e emite notificações quando o status muda. A atualização do compromisso e as notificações também são operações separadas; falha de notificação pode retornar 500 depois de o status já ter sido atualizado. PEND-058/PEND-167 cobrem transação/outbox e idempotência.

### 87.3 Anexos e ciclo de vida dos arquivos

- O upload usa Multer para gravar diretamente em `process.cwd()/uploads`, limite de 25 MB por arquivo e até 10 arquivos por requisição. O filtro verifica extensão `.pdf`, não assinatura real do conteúdo; PEND-067 exige validação MIME/conteúdo e proveniência.
- A rota `POST /:id/anexos` aplica middleware Multer antes de consultar se o compromisso existe. Portanto, arquivos podem ser gravados fisicamente antes de a rota retornar 404 para ID inexistente; também não há compensação uniforme quando a gravação de metadados falha. PEND-059 cobre cleanup e reconciliação de órfãos.
- A exclusão de anexo remove primeiro o registro em `commitment_attachments` e tenta remover o arquivo físico; erros de `unlinkSync` são ignorados. A exclusão do compromisso depende do CASCADE de metadados e não remove os bytes no filesystem. PEND-060 cobre consistência DB/filesystem.
- Os links dos anexos são renderizados diretamente na lista e abrem `/api/upload/files/:filename`. A autorização por compromisso/destinatário precisa ser aplicada também ao download, não apenas ao endpoint que lista os metadados; PEND-166/PEND-168 e PEND-067 permanecem.
- O formulário aceita somente PDF pelo atributo HTML e extensão do nome; isso não comprova que o conteúdo é PDF válido. O limite do backend é 25 MB, e a UI não informa limite/tamanho antes do upload.

### 87.4 Status, prazos e experiência operacional

- Os estados permitidos são `aberto`, `em_andamento`, `aguardando_retorno` e `resolvido`; prioridades são `normal`, `alta` e `critica`.
- A tela calcula vencimento localmente a partir de `vencimento` e marca como vencido qualquer item não resolvido cuja data final seja anterior ao instante atual. A API aceita data no formato ISO ou converte DD/MM/YYYY por regex, mas não valida data civil real; schema compartilhado e fuso/data-base devem ser definidos.
- O carregamento não verifica `response.ok` nem possui catch/estado de erro; uma resposta de erro em JSON pode ser atribuída a `items` e quebrar os cálculos de contadores. A atualização de status e exclusão também não tratam falhas de transporte com feedback consistente.
- A notificação é um registro interno na tabela `notifications`; não há prova de push, e-mail ou leitura pelo destinatário. O texto “receberão aviso” deve ser entendido como notificação interna, não entrega externa, em linha com PEND-023/PEND-113.

### 87.5 Rastreabilidade UI → API → persistência

| Ação | UI | API | Efeito |
|---|---|---|---|
| Listar | `load` no mount | `GET /api/commitments` | SELECT global de compromissos, usuários e anexos |
| Criar | `save` | `POST /api/commitments` | INSERT compromisso; depois INSERT notificações, fora de transação |
| Editar | `save` | `PUT /api/commitments/:id` | UPDATE compromisso; notificação de status em INSERT separado |
| Anexar PDFs | `save` após POST/PUT | `POST /api/commitments/:id/anexos` | Storage local primeiro; INSERT metadados depois |
| Atualizar status | `updateStatus` | `PUT /api/commitments/:id` | UPDATE se admin ou responsável principal; notificação separada |
| Excluir anexo | Sem controle correspondente nesta tela | `DELETE /:id/anexos/:attachmentId` | DELETE metadado e tentativa de unlink |
| Excluir compromisso | `remove` | `DELETE /api/commitments/:id` | DELETE/CASCADE de metadados; bytes físicos permanecem |
| Abrir anexo | Link no cartão | `GET /api/upload/files/:filename` | Download do arquivo pelo gateway de uploads |

### 87.6 Requisitos de reconstrução

1. Definir ACL por destinatário/responsável/papel para listagem, detalhe, anexos e download, mantendo admin como supervisor global quando aprovado.
2. Criar compromisso, destinatários e eventos/notificações em transação/outbox; retornar ID persistido e manter o formulário associado ao mesmo registro em qualquer falha posterior.
3. Fazer upload em staging, validar conteúdo real, vincular em transação ou comando idempotente e compensar falha de metadata; não permitir que retry crie outro compromisso.
4. Sincronizar exclusão/retention de metadados e bytes físicos; nunca ignorar erro de unlink sem fila de reconciliação.
5. Exibir status/ações conforme autorização efetiva, com erro de rede, loading, retry e prevenção de duplo submit.
6. Validar data civil e fuso de prazo; explicitar se vencimento é data local inclusiva e se notificação é interna, push ou e-mail.
7. Adotar busca/filtros/paginação server-side se o volume de compromissos crescer, sem carregar usuários/anexos desnecessários na lista principal.

**Pendências ampliadas nesta etapa:** PEND-058 (atomicidade/idempotência de compromisso e notificações), PEND-059 (upload antes de validação e falhas de metadata), PEND-060 (remoção de bytes e metadados), PEND-067 (validação de arquivo/ACL/proveniência), PEND-166/PEND-168 (escopo de leitura), PEND-167 (retry duplicado por criação e anexos em chamadas separadas), PEND-023/PEND-113 (semântica de notificação interna e outbox).

**Evidências:** `src/components/CommitmentsView.tsx` — load, save, updateStatus, remove, formulário, destinatários e links; `src/server/routes/commitments.ts` — GET/POST/PUT/DELETE, Multer, notificações e filesystem; `src/App.tsx` — lazy import e montagem com currentUser/vessels/users.

**Limites:** inspeção estática. Nenhum compromisso, notificação ou anexo foi criado/alterado/excluído; nenhum arquivo foi enviado/baixado; nenhuma chamada HTTP ou teste com perfis diferentes foi executado. O risco de duplicação em retry decorre do estado `form.id` não atualizado e da sequência POST → upload; não foi reproduzido com dados.

### 87.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado para exigir 87 seções, 87 entradas no sumário e manter 196 IDs únicos PEND-001 a PEND-196, com 48 tabelas no dicionário físico. Não foi criada pendência nova nesta etapa: os requisitos encontrados ampliam PEND-058/PEND-059/PEND-060/PEND-067/PEND-166/PEND-167/PEND-168/PEND-023/PEND-113.


## 88. Dashboard executivo — pipeline, ações recomendadas e visões desktop/mobile

Esta etapa cruzou `Dashboard.tsx`, `MobileExecutiveDashboard.tsx`, `src/server/routes/dashboard.ts` e o bootstrap de `App.tsx`. O objetivo foi verificar se os dados e as ações exibidos respeitam os mesmos módulos e escopos em desktop e mobile.

### 88.1 Resumo de backend e escopo

- `GET /api/dashboard/summary` exige autenticação e calcula métricas por módulo. Zera total a receber para quem não tem financeiro e só retorna `financialPendencies` para admin/financeiro.
- Para usuários não gerenciais, a rota define OS visíveis quando existe ao menos um item atribuído ao usuário. Porém, depois de obter os IDs das OS, `visibleItems`, `visibleDocuments` e `visibleSchedules` incluem todas as relações dessas OS, não somente itens/documentos/agendamentos atribuídos. Métricas de documentos e prazos podem agregar atividades de terceiros na mesma OS.
- `teamWorkload` limita usuários ao próprio usuário para não gerenciais; gestão recebe equipe ativa. O contador usa itens ativos filtrados pelo técnico atual.
- A rota carrega tabelas completas de embarcações, OS, itens, documentos, agenda, usuários, recebíveis, pagamentos, propostas e entregas antes de filtrar a resposta. O custo de leitura/processamento permanece global.
- Os critérios de visibilidade divergem entre dashboard, GET raiz de OS, /list e detalhe; PEND-091/PEND-175 permanecem.

### 88.2 Dashboard desktop

- Pipeline filtra cartões por módulo, mas o gráfico financeiro usa `vessels.slice(0, 6)` e exibe `valorRecebido` e `valorTotal - valorRecebido` sem gate local `financial`.
- A tabela “Operação por embarcação” também é renderizada sem gate `vessels`; mostra nome, cliente, OS, responsável, prazo, certificadora e status.
- `App.tsx` carrega `GET /api/vessels` para usuários com acesso a vessels, registrations, proposals ou renewals. Portanto, perfil comercial/registro/renovação sem financeiro pode receber campos financeiros da embarcação e vê-los no gráfico. Perfil sem módulo vessels pode ver a tabela operacional.
- “Equipe agora” usa `summary.teamWorkload` ou fallback de tarefas. Pipeline e filtros de equipe contêm nomes fixos (“Deisy”, “Lucas”), não configuração dinâmica.
- A tabela escolhe `vesselOsList[0]` como OS principal sem selecionar explicitamente a OS ativa mais recente ou priorizar estados não terminais; a exibição depende da ordenação da coleção.
- Ações recomendadas para técnico são filtradas pelo papel da ação, não pela atribuição específica da OS. A ação pode aparecer para técnico que não é responsável pelo recurso.

### 88.3 Dashboard mobile

- Mobile usa as mesmas coleções do desktop, mas aplica menos gates locais.
- `myDeliveryOrders` inclui OS com `acaoEntregaPendente` ou status `aguardando_entrega`, sem validar `entregaResumo.responsavelId`. A seção e o botão “Abrir e registrar remessa” aparecem para todos os perfis mobile, sem gate `executar_entregas`. Desktop exige essa permissão e filtra responsável/admin.
- “Frota em Execução” lista embarcações abertas sem gate `hasModuleAccess('vessels')`; a coleção pode ter sido carregada por proposals/registrations/renewals.
- `operationalServices` não aplica filtro local por `currentUser.id`; depende do escopo da rota de OS.
- O cartão financeiro sempre é acrescentado às prioridades. Se o resumo estiver ausente, o fallback calcula saldo a partir de campos financeiros de embarcações; esse fallback não pode contornar autorização do módulo.
- A prop `onStartService` é recebida pela tela mobile, mas não é utilizada; o início do serviço ocorre no Dashboard desktop.


### 88.4 Rastreabilidade UI → API → módulo

| Elemento | Fonte | Gate atual | Lacuna observada |
|---|---|---|---|
| Métricas do pipeline | `GET /api/dashboard/summary` | Backend por módulo | Itens/documentos/agenda são agregados por OS, não por atribuição individual |
| Gráfico financeiro desktop | Campos de `vessels` | Sem gate financeiro local | Exibe recebido/pendente sem `financial` |
| Tabela Operação por Embarcação | `vessels` + `serviceOrders` + `tasks` + `users` | Sem gate local de `vessels` | Exibe cliente, responsável, certificadora e status |
| Equipe agora | `summary.teamWorkload` ou tasks | Backend limita lista para não gerenciais | Carga pode divergir da atribuição de OS/item |
| Minhas entregas desktop | `serviceOrders.entregaResumo` | `executar_entregas` e responsável/admin | Gate coerente no componente |
| Minhas entregas mobile | `serviceOrders.entregaResumo` | Sem gate local nem filtro de responsável | Ação aparece a perfis sem permissão/atribuição |
| Frota mobile | `vessels` | Sem gate local de `vessels` | Mostra embarcações a perfis com outros módulos |

### 88.5 Requisitos de reconstrução

1. Aplicar autorização por módulo no componente e no DTO: não enviar campos financeiros a perfis sem financeiro, nem embarcações a perfis sem acesso autorizado.
2. Condicionar gráfico financeiro a `financial`, tabela/frota a `vessels` e entregas a `executar_entregas` e atribuição de responsável/admin em desktop e mobile.
3. Filtrar item, documento, agenda, entrega e ação recomendada por atribuição/permissão, não apenas pela existência de relação na mesma OS.
4. Unificar escopo de `dashboard/summary`, `service-orders`, `vessels`, agenda, busca, relatórios e documentos.
5. Selecionar OS vigente por embarcação com regra determinística (ativa/prioridade/data), excluindo estados terminais quando houver processo aberto.
6. Tornar áreas responsáveis e filtros de equipe configuráveis, removendo nomes próprios fixos.
7. Remover fallback que exponha campos de módulo restrito quando o resumo falhar; mostrar indisponibilidade em vez de calcular com dados não autorizados.
8. Reduzir consultas globais e agregar somente métricas necessárias ao escopo do usuário.

**Pendência ampliada:** PEND-091 passa a incluir a divergência desktop/mobile e a falta de gates locais para gráfico financeiro, tabela/frota e entregas, além do escopo por OS que agrega itens/documentos/agenda de terceiros.

**Evidências:** `src/components/Dashboard.tsx` — pipeline, smart actions, chart, vessel table, workload e guards; `src/components/MobileExecutiveDashboard.tsx` — prioridades, serviços, entregas e frota; `src/server/routes/dashboard.ts` — GET /summary, visibilidade e métricas; `src/App.tsx` — bootstrap condicional e seleção desktop/mobile.

**Limites:** inspeção estática. Nenhum perfil foi autenticado, nenhuma chamada HTTP foi executada e nenhuma tela foi aberta no browser. As exposições decorrem dos gates/props e da lógica de seleção no código; não houve exploração ou leitura de produção.


### 88.6 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado com sucesso: 88 seções, 88 entradas no sumário, 196 IDs únicos PEND-001 a PEND-196, sem seções ausentes/duplicadas e 48 tabelas no dicionário físico. As únicas duplicações de IDs são PEND-001 a PEND-012, intencionais no resumo histórico e no registro detalhado. Não foi criada nova pendência: os achados ampliam PEND-055/PEND-091/PEND-157/PEND-175/PEND-182 e a política do módulo financeiro.


## 89. Inventário reconciliado dos handlers HTTP — 21 módulos e 127 declarações

Esta etapa refez a contagem diretamente em `src/server/routes/*.ts`, usando somente declarações `router.get/post/put/patch/delete(...)`. O resultado confirma o inventário quantitativo anterior da seção 52: **21 módulos e 127 handlers declarados**. A contagem não inclui métodos de Map/Array/ORM nem chamadas de cliente HTTP.

| Módulo | Handlers | Cobertura/observação |
|---|---:|---|
| auth.ts | 4 | Login, logout, sessão atual e perfil |
| branding.ts | 1 | Logo institucional |
| certifiers.ts | 4 | CRUD lógico; delete desativa |
| clients.ts | 4 | Lista legada, lista paginada, criar e atualizar |
| commitments.ts | 6 | Compromissos, anexos e exclusão |
| critical_pendings.ts | 1 | Consulta de pendências críticas |
| dashboard.ts | 1 | Resumo executivo |
| document-library.ts | 9 | Pastas, upload, conteúdo, lixeira, restore e exclusão |
| finance.ts | 8 | Resumo, lançamentos, e-mail, CSV, CRUD e status |
| payables.ts | 8 | Categorias, fornecedores, contas, baixas e cancelamento |
| proposals.ts | 13 | Propostas, aceite, entregas e renovações |
| protocols.ts | 12 | Protocolos, remessas, respostas, arquivos e e-mail |
| receivables.ts | 5 | Recebíveis, pagamentos e recibo |
| search.ts | 1 | Busca global |
| service-orders.ts | 26 | OS, itens, agenda, documentos, revisão, entrega e transições |
| services.ts | 4 | Catálogo de serviços |
| settings.ts | 6 | Configurações, teste SMTP, backup, restore e wipe |
| tasks.ts | 4 | Agenda e tarefas legadas |
| uploads.ts | 2 | Upload genérico e download |
| users.ts | 4 | Diretório, administração e reset de senha |
| vessels.ts | 4 | Lista legada, lista paginada, criação e atualização |
| **Total** | **127** | **21 arquivos de rota** |

### 89.1 Método e limitações da contagem

- O inventário foi extraído por busca estática de `router.(get|post|put|patch|delete)(` em todos os 21 arquivos TypeScript do diretório.
- Callbacks multilinha, middlewares e wrappers como `safe(async ...)` contam como um handler, não como múltiplos.
- Rotas montadas por `app.use` e prefixos globais precisam ser cruzados com o bootstrap para obter URL efetiva; o path local isolado não é URL completa.
- A contagem de 127 é de declarações no código, não de rotas únicas depois de normalização, nem prova de que cada handler foi exercitado.
- Não houve inicialização do Express, requisição HTTP, autenticação, mutação ou teste de status nesta etapa.

### 89.2 Prioridade para fechamento dos contratos

1. Para cada handler: método/path local e URL montada, parâmetros, query, body, upload, validação, middleware, papel/permissão, escopo por recurso, serviço/regra, tabelas lidas/escritas, transação/locks, efeitos externos, respostas de erro e consumidor UI.
2. Registrar diferenças entre rota raiz e `/list`, aliases, rotas legadas e endpoints sem consumidor.
3. Conferir ordenação dos handlers estáticos quando paths genéricos podem capturar segmentos reservados.
4. Separar handlers somente leitura de handlers mutáveis e assinalar GETs com efeitos colaterais.
5. Vincular cada contrato a testes existentes e classificar cobertura unitária, integração isolada e E2E real.

**Evidência:** varredura PowerShell somente leitura dos 21 arquivos em `src/server/routes`; contagem por módulo totalizou exatamente 127. Os arquivos variam de 17 a 1.551 linhas; `service-orders.ts`, `proposals.ts`, `protocols.ts`, `finance.ts` e `settings.ts` concentram os contratos mais extensos.

**Limites:** a contagem é estática e lexical; não avalia rotas registradas dinamicamente fora desse diretório, aliases criados por subrouters ou middleware global. A extração inicial por regex genérica produziu falsos positivos de métodos de Map/ORM; foi descartada e substituída por regex ancorada em `router.`, cujo total 127 coincide com a seção 52.

### 89.3 Verificação estrutural desta etapa

O verificador estrutural será atualizado para 89 seções, 89 entradas no sumário e 196 pendências únicas; o dicionário físico continua com 48 tabelas. Não foi criada pendência nova nesta etapa.


## 90. Contratos de autenticação, usuários e cadastros mestres — 21 handlers

Esta etapa leu integralmente `auth.ts`, `branding.ts`, `users.ts`, `clients.ts`, `certifiers.ts` e `services.ts`. São 21 handlers dos 127 inventariados. A análise abaixo descreve os paths locais dos subrouters; o prefixo público deve ser lido junto aos mounts do bootstrap.

### 90.1 Autenticação e perfil — 4 handlers

| Método/path local | Guard | Validação/efeito | Respostas e observações |
|---|---|---|---|
| POST `/login` | Sem sessão | Email normalizado; senha obrigatória; consulta usuário por email; verifica Argon2; grava userId/userRole na sessão | 400 campos ausentes; 429 após 8 falhas por IP+email em 15 min; 401 credencial inválida/senha temporária expirada; 403 usuário inativo; 500 erro |
| POST `/logout` | Sem `requireAuth` local | Destrói sessão e limpa cookie `connect.sid` | 500 se destroy falhar; 200 success |
| GET `/me` | `requireAuth` | Lê usuário por `req.session.userId`; serializa | 404 usuário ausente; 500 erro |
| PUT `/me` | `requireAuth` | Valida nome, regex de e-mail e tema; atualiza nome/email/cargo/avatar/tema e senha Argon2 opcional | 400 validação; 409 e-mail único; 500 erro; sem verificação da senha atual |

**Achados contratuais:**
- O rate limit de login é um `Map` em memória por processo. Não é compartilhado entre réplicas, reinicia com o processo e não há limpeza periódica explícita de chaves expiradas. A janela limita apenas falhas de credenciais; usuário inativo e senha temporária expirada retornam antes de incrementar.
- O login não valida formato do e-mail antes da consulta; apenas normaliza. O usuário inativo recebe 403, permitindo distinguir conta existente/inativa de credenciais inválidas.
- O bloqueio de senha temporária só compara `passwordResetExpiresAt` com o relógio; não exige troca obrigatória antes da expiração.
- `PUT /me` permite trocar senha sem informar senha atual e sem política de comprimento/complexidade visível. O avatar é aceito como valor livre; a política de URL/conteúdo deve ser centralizada.
- `PUT /me` atualiza o registro por `req.user.id`, enquanto GET /me consulta `req.session.userId`; o middleware deve manter ambos sincronizados.
- O logout não exige sessão autenticada, comportamento idempotente aceitável, mas o contrato global de CSRF/cookie deve ser verificado no bootstrap.

### 90.2 Branding — 1 handler

- GET `/logo` exige `requireAuth`; lê somente `app_configs.data` com ID `logo`, filtra e retorna `imagemUrl`, `nomeEmpresa`, `subtitulo` e `ativo`.
- O endpoint não expõe SMTP nem outras configurações administrativas; a leitura compartilhada por qualquer usuário autenticado é intencional.
- Erro de banco é convertido em 500 genérico. Não há paginação nem mutação.

### 90.3 Diretório e administração de usuários — 4 handlers

| Método/path local | Guard | Operação | Efeito secundário |
|---|---|---|---|
| GET `/` | `requireAuth` + mount settings (admin-only) | Admin recebe `serializeUser` completo; o ramo de diretório reduzido para não-admin existe no handler, mas é inalcançável com o guard atual | Leitura integral de users |
| POST `/` | `requireRole(admin)` | Cria usuário, senha Argon2, role default técnico, permissões iniciais e acesso de entregador | Insere trilha em `document_library_audit` depois do INSERT |
| PUT `/:id` | `requireRole(admin)` | Atualiza perfil, papel, ativo, senha e permissões; bloqueia auto-bloqueio/auto-rebaixamento do admin | Auditoria de permissões gravada separadamente |
| POST `/:id/reset-password` | `requireRole(admin)` | Gera senha aleatória e validade de 24h; atualiza Argon2 e `passwordResetExpiresAt` | Auditoria separada; retorna `temporaryPassword` em texto ao cliente |

**Achados contratuais:**
- POST usuário e PUT permissões atualizam primeiro `users` e depois gravam auditoria sem transação comum. Falha de auditoria pode retornar 500 após o usuário/permissões já terem sido persistidos; retry pode duplicar ou repetir operação.
- POST não valida enum de `role` nem esquema completo de permissões no handler; inicializa módulos a partir do array recebido. PUT aceita mudanças parciais, mas também não valida enum de papel de forma explícita.
- A regra de entregador força `EXECUTAR_ENTREGAS`; a regra é aplicada tanto na criação quanto na atualização quando cargo normalizado é “entregador”.
- GET carrega todos os usuários. O código contém filtro de ativos/DTO reduzido para não-admin, mas o mount `/api/users` exige settings, que é admin-only; portanto esse ramo não é alcançável no perímetro atual.
- Reset altera a senha antes de gravar auditoria e devolve a senha temporária no JSON. O componente TeamView já documentado na seção 79 mostra esse segredo por alguns segundos; manter PEND-184.
- O próprio admin não pode desativar a própria conta nem mudar seu role para não-admin pelo PUT; a regra não substitui política formal de último administrador.

### 90.4 Clientes — 4 handlers

| Método/path local | Guard | Contrato e persistência |
|---|---|---|
| GET `/` | `requireAuth` | Retorna todos os clientes ordenados por nome, array legado |
| GET `/list` | `requireAuth` | Paginação validada por `parsePagination`; busca parcial por nome, responsável, e-mail e CPF/CNPJ; retorna items + metadata |
| POST `/` | Permissão `CADASTRAR_CLIENTES_EMBARCACOES_PROPOSTAS` | Exige nome; normaliza CPF/CNPJ e valida dígitos; verifica duplicidade por nome em leitura integral; insere cadastro |
| PUT `/:id` | Mesma permissão | Exige nome; valida CPF/CNPJ; atualiza dados de contato/endereço e updatedAt; 404 se não encontrado |

**Achados contratuais:**
- GET raiz não pagina nem limita campos; GET /list existe, mas os consumidores legados precisam ser verificados individualmente.
- A validação de CPF/CNPJ usa dígitos verificadores e rejeita sequências repetidas; e-mail e telefone não recebem validação de formato neste handler.
- A verificação de duplicidade por nome usa SELECT de toda a tabela e comparação em memória, sem lock/constraint demonstrada pelo handler. Duas criações concorrentes podem passar na verificação; PEND-070 já trata duplicidade de cadastros mestres.
- Quando nome já existe, POST retorna o registro existente com status padrão 200, não 409/200 com sinal explícito de reutilização; o consumidor pode interpretar como criação concluída.
- PUT não verifica colisão de nome com outro cliente. Campos email/telefone/whatsapp/endereço usam `data.campo || null`, portanto omissão pode limpar valores em vez de preservar semântica PATCH. CPF/CNPJ omitido também vira null.
- Os erros de GET/POST/PUT são tratados com 500 genérico; a rota não expõe erros de constraint de forma específica.

### 90.5 Certificadoras — 4 handlers

| Método/path local | Guard | Contrato e persistência |
|---|---|---|
| GET `/` | `requireAuth` | Retorna todos os registros ordenados por nome, inclusive inativos |
| POST `/` | Permissão `CADASTRAR_CLIENTES_EMBARCACOES_PROPOSTAS` | Exige nome; procura duplicata em SELECT integral; insere nome, registro, contato, e-mail e ativo |
| PUT `/:id` | Mesma permissão | Atualização parcial dos campos recebidos e updatedAt; 404 se ID não encontrado |
| DELETE `/:id` | Mesma permissão | Soft delete: define `ativo=false`; não remove linha |

**Achados contratuais:**
- POST duplicado retorna registro existente com status 200; a verificação é por nome normalizado em memória, sem proteção contra corrida de concorrência.
- PUT não valida nome não vazio, e-mail, URL de portal, canal preferencial ou demais campos; recebe body sem schema explícito no handler.
- GET não filtra `ativo`; a UI precisa filtrar ou identificar estado inativo.
- DELETE é desativação lógica e retorna 404 para ID inexistente; não deve ser documentado como exclusão física.
- Os quatro handlers convertem erros inesperados em 500, sem contrato uniforme para violação de unicidade/validação.

### 90.6 Serviços — 4 handlers

| Método/path local | Guard | Contrato e persistência |
|---|---|---|
| GET `/` | `requireAuth` | Retorna catálogo integral ordenado por nome |
| POST `/` | Permissão `CADASTRAR_CLIENTES_EMBARCACOES_PROPOSTAS` | Exige nome; checa duplicata por nome; grava valor padrão e ativo |
| PUT `/:id` | Mesma permissão | Atualização parcial de nome/valor/ativo; 404 se inexistente |
| DELETE `/:id` | Mesma permissão | Soft delete: `ativo=false`; não remove registro |

**Achados contratuais:**
- `asNonNegativeMoney` converte valor com `Number(value) || 0` e limita mínimo a zero; valor inválido ou negativo vira zero silenciosamente, sem 400. Não há validação explícita de escala decimal/precisão monetária.
- POST checa duplicidade por leitura integral e retorna 409 se já existe; ainda há corrida entre SELECT e INSERT sem unicidade transacional demonstrada.
- POST usa `ativo !== false`; PUT usa `Boolean(ativo)`. O texto `"false"` é convertido em true no PUT; payload deve ser boolean estrito.
- PUT não verifica duplicidade de nome e aceita valor padrão convertido para zero.
- DELETE é soft delete; GET devolve ativos e inativos sem filtro.
- O catálogo pode ser usado na composição de propostas/OS; a regra de snapshot do preço deve ficar clara para não alterar retroativamente itens já vendidos.

### 90.7 Matriz de efeitos e requisitos

| Módulo | Escritas | Atomicidade observada | Risco/contrato |
|---|---|---|---|
| auth | users + session store | Sessão e perfil em operações distintas | Sem confirmação de senha atual no change password; rate limit em memória |
| branding | Nenhuma | Somente leitura | DTO compartilhado autenticado |
| users | users + document_library_audit | Não transacional | 500 pode ocorrer após usuário/permissão/senha persistida; senha temporária devolvida |
| clients | clients | INSERT/UPDATE individual | Duplicidade por nome em memória; PUT pode limpar campos omitidos |
| certifiers | certifiers | INSERT/UPDATE individual | Duplicidade concorrente; validação parcial; soft delete |
| services | services | INSERT/UPDATE individual | Coerção silenciosa de valor e Boolean não estrito; soft delete |

**Requisitos de reconstrução:**
1. Aplicar schemas Zod compartilhados em todos os corpos e parâmetros; validar enum de papel, permissões, e-mail, URL, boolean, strings, CPF/CNPJ e valores monetários.
2. Fazer INSERT/UPDATE de usuário e trilha de auditoria na mesma transação ou via outbox com chave idempotente.
3. Substituir retorno de senha temporária por fluxo de reset de uso único, armazenado como hash, sem segredo na resposta; exigir troca antes de acesso normal.
4. Rate limit distribuído com TTL e chave de risco apropriada; não depender de Map por processo.
5. Formalizar semântica PUT/PATCH e não limpar campos omitidos acidentalmente; definir se PUT substitui recurso completo ou atualização parcial.
6. Garantir unicidade de nome com índice/constraint normalizado e tratar concorrência; POST duplicado deve ter status/contrato explícito.
7. Aplicar validação monetária decimal com precisão/escala, rejeitar payload inválido em vez de converter silenciosamente para zero.
8. Filtrar inativos conforme caso de uso e manter soft delete como operação distinta de remoção física.

**Pendências ampliadas:** PEND-066/PEND-184 (reset e autenticação), PEND-067 (auditoria/outbox e segurança de uploads no ecossistema), PEND-070 (duplicidade de clientes/certificadoras/serviços), PEND-078 (cadastro e coerência de valores), PEND-106 (matriz de permissão), PEND-158/PEND-159 (persistência e semântica de atualização no frontend).

**Evidências:** `src/server/routes/auth.ts`, `branding.ts`, `users.ts`, `clients.ts`, `certifiers.ts`, `services.ts`; tabelas `users`, `app_configs`, `clients`, `certifiers`, `services`, `document_library_audit`.

**Limites:** leitura estática integral dos seis arquivos. Nenhum login, logout, reset, alteração de perfil, criação/edição de cadastro ou chamada HTTP foi executado. Nenhum dado pessoal foi lido; os contratos foram analisados por código e nomes de campos.

### 90.8 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 90 seções, 90 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. As duplicações PEND-001 a PEND-012 são históricas e intencionais. Não foram criadas pendências novas nesta etapa.


## 91. Contratos de compromissos, pendências críticas, dashboard e biblioteca documental — 17 handlers

Esta etapa leu integralmente `commitments.ts`, `critical_pendings.ts`, `dashboard.ts` e `document-library.ts`. São 17 handlers adicionais: 6 + 1 + 1 + 9. O contrato foi cruzado com as seções 62, 68, 69, 87 e 88 para evitar duplicar riscos já registrados.

### 91.1 Compromissos — 6 handlers

| Método/path local | Guard | Persistência/efeito |
|---|---|---|
| GET `/` | `requireAuth` | Lê compromissos, embarcações, usuários e anexos; serializa a coleção completa |
| POST `/` | `requireRole(admin)` | Valida campos obrigatórios e IDs de destinatários; insere compromisso e depois notificações |
| PUT `/:id` | `requireAuth` + regra admin/responsável | Lê registro, limita responsável a status, atualiza campos e notifica mudança de status em INSERT separado |
| POST `/:id/anexos` | `requireRole(admin)` + Multer | Escreve bytes no diretório uploads antes de verificar compromisso; depois insere metadados |
| DELETE `/:id/anexos/:attachmentId` | `requireRole(admin)` | Exclui metadado e tenta unlink; erro de filesystem é ignorado |
| DELETE `/:id` | `requireRole(admin)` | Exclui compromisso; metadados sofrem CASCADE, bytes não são removidos |

**Validação e autorização:** POST exige título, embarcação, responsável e vencimento; deduplica destinatários e verifica se todos os usuários existem. Não verifica explicitamente se embarcação/responsável existem fora das constraints. PUT valida enum de status, mas não schema de demais campos; responsável principal só pode alterar status e destinatários secundários não têm permissão de edição. Anexos aceitam extensão PDF, até 25 MB por arquivo e 10 arquivos por chamada; não validam assinatura/magic bytes.

**Efeitos e falhas:** POST/PUT gravam compromisso antes das notificações; upload grava arquivo antes de validar ID e depois grava metadados; DELETE remove metadado antes do arquivo e ignora falha de unlink; DELETE do compromisso não limpa arquivos. Falha tardia pode retornar erro HTTP apesar da mutação já ter ocorrido. Esses riscos ampliam PEND-058/PEND-059/PEND-060/PEND-067/PEND-167.

### 91.2 Pendências críticas — 1 handler

- GET `/` exige `requireAuth` no router; o mount `/api/critical-pendings` também exige módulo commitments. Faz SELECT integral em `critical_pendings` e retorna todos os registros sem filtro por usuário, embarcação, equipe ou responsável. A leitura é global dentro do módulo.
- Erros são convertidos em 500 genérico. O handler não implementa criação/edição; a origem e a rotina que alimenta a tabela devem ser rastreadas separadamente.
- A leitura global e ausência de ACL por recurso ampliam PEND-090/PEND-166/PEND-168.

### 91.3 Dashboard summary — 1 handler

- GET `/summary` exige `requireAuth`; identifica acesso aos módulos vessels, service-orders, proposals e financial por `hasModuleAccess`.
- Carrega em paralelo todas as linhas de vessels, service_orders, service_order_items, documents, schedules, users, accounts_receivable, payments ativos, proposals e deliveries. O filtro por usuário acontece depois da leitura global.
- Para perfis não gerenciais, uma OS é considerada visível se possuir ao menos um item atribuído ao usuário. Em seguida todos os itens, documentos e schedules dessa OS são incluídos; agenda/documentos de terceiros na mesma OS podem alimentar prazos e contadores do usuário.
- `financialPendencies` é retornado somente a admin/financeiro; `totalToReceive` e pipeline financeiro são zerados sem módulo financial. Métricas de embarcação, OS e proposta são zeradas conforme módulo.
- Prazos são derivados de schedules não cancelados nos próximos cinco dias, mas não filtram `tecnicoResponsavelId` pelo usuário; a coleção visível é por OS. Carga de equipe é limitada ao usuário para perfis não gerenciais.
- Entregas pendentes são filtradas por `responsavelId` para não gerenciais e sem filtro para gestão; contagem aparece somente se usuário tem módulo OS.
- Erro de qualquer consulta resulta em 500 genérico; não há paginação nem cache no handler.

**Lacuna:** autorização do dashboard precisa ser por relação/registro, não apenas por OS; a API deve enviar somente dados necessários aos módulos autorizados. O gate local ausente na UI desktop/mobile foi detalhado na seção 88. PEND-091/PEND-157/PEND-175 permanecem.

### 91.4 Biblioteca documental — 9 handlers

A rota aplica `router.use(requireAuth)` antes de todos os handlers. O acesso de módulo usa `hasModuleAccess(user, "documents")`; as permissões específicas são `documents_upload` e `documents_delete`. A propriedade do arquivo/pasta, porém, não é aplicada de forma consistente.

| Método/path local | Guards adicionais | Efeito |
|---|---|---|
| GET `/overview` | Módulo documents | Retorna pastas e todos os arquivos não excluídos; lista usuários ativos com módulo |
| GET `/folders/:id` | Módulo documents | Busca pasta por ID e retorna subpastas/arquivos sem validar owner |
| POST `/folders` | Módulo documents | Cria pasta; owner herda do pai ou é usuário/admin escolhido; grava auditoria depois |
| POST `/upload` | Módulo + `documents_upload` | Multer grava em storage; verifica pasta/owner; insere metadados e auditoria |
| GET `/files/:id/content` | Módulo documents | Abre/baixa arquivo por ID sem conferir owner; item na lixeira só admin |
| POST `/files/:id/trash` | Módulo + `documents_delete` | Marca trashedAt/trashedById e audita |
| GET `/trash` | Papel admin | Lista lixeira global |
| POST `/files/:id/restore` | Papel admin | Remove marca de lixeira e audita |
| DELETE `/files/:id` | Papel admin | Exige lixeira e confirmName; remove bytes, registro e depois audita |

**Achados de autorização:**
- `GET /overview` retorna todas as pastas e todos os arquivos ativos da biblioteca a qualquer usuário com módulo documents, sem restringir por `ownerUserId`.
- `GET /folders/:id` aceita ID de pasta de qualquer proprietário; lista subpastas/arquivos associados sem ACL de owner.
- `GET /files/:id/content` exige módulo, mas não exige proprietário/compartilhamento; qualquer usuário do módulo pode baixar arquivo de outro usuário se souber o ID. PEND-062/PEND-166.
- `POST /files/:id/trash` verifica permissão de apagar, mas não confere proprietário. Um usuário com `documents_delete` pode mover arquivo de outro owner para a lixeira. PEND-062/PEND-168.
- Admin tem acesso global à lixeira, restauração e exclusão definitiva; esses três handlers não chamam `guardAccess`, mas exigem role admin. A regra deve ser explícita como exceção administrativa.
- A listagem de usuários do overview retorna nome, e-mail e avatar dos usuários ativos com acesso documental; a UI deve consumir esses dados apenas para seleção/compartilhamento autorizado.

**Upload, filesystem e auditoria:**
- O diretório `uploads/document-library` é criado no carregamento do módulo; nome físico combina timestamp, número aleatório e nome sanitizado. Limite é 25 MB.
- O filtro valida extensão allowlist (PDF, Office, CAD e imagens), não magic bytes/conteúdo real. MIME informado pelo cliente é persistido.
- Multer grava antes do guard de módulo/permissão; em recusa, tenta unlink assíncrono. Erros de unlink são ignorados.
- Upload insere `document_library_files` e depois `document_library_audit`; criação de pasta, trash, restore e delete também gravam auditoria separadamente. Falha de auditoria pode retornar 500 após a ação de negócio já ter sido aplicada.
- Exclusão definitiva remove bytes antes de excluir a linha e gravar auditoria. Se o DELETE no banco ou audit falhar depois do unlink, o registro pode apontar para arquivo inexistente. Se arquivo não existir (ENOENT), o fluxo continua para remover o registro.
- `safeFileName` remove caracteres perigosos e limita nome original; path final usa basename e verifica prefixo de diretório. A proteção de path traversal não substitui ACL de proprietário.
- Não há endpoints de renomear/mover pasta/arquivo, nem listagem paginada; são capacidades ausentes no contrato atual.

### 91.5 Rastreabilidade e requisitos de reconstrução

| Domínio | Entidade/tabela | Ponto crítico |
|---|---|---|
| Compromissos | commitments, commitment_attachments, notifications | Notificações e arquivos não são atômicos com o compromisso |
| Pendências críticas | critical_pendings | Leitura global; origem de escrita ainda precisa ser identificada |
| Dashboard | vessels, service_orders, items, documents, schedules, receivables, payments, proposals, deliveries, users | Consulta global; escopo aplicado depois e só por OS |
| Biblioteca | document_library_folders, document_library_files, document_library_audit, users | Owner existe no schema mas não é aplicado em overview/folder/content/trash |

Requisitos:
1. ACL por owner/compartilhamento em cada leitura, download, trash, restore e delete; autorização sempre no servidor.
2. Fazer auditoria/outbox transacional ou idempotente, com falha auditável sem retornar erro enganoso após sucesso da operação principal.
3. Staging de arquivos, validação real de tipo/conteúdo, hash, limite, cleanup garantido e reconciliação de órfãos.
4. Remoção coordenada entre bytes e metadados, com tombstone/fila de limpeza; não ignorar falha de unlink.
5. Separar papel admin global de permissões de módulo e documentar explicitamente exceções.
6. Agregar dashboard no banco com filtro de atribuição por relação e limitar DTO aos módulos efetivamente autorizados.
7. Identificar a origem dos registros de `critical_pendings` (trigger, job, integração ou módulo externo) antes de reconstruir o domínio.

**Pendências ampliadas:** PEND-023/PEND-058/PEND-059/PEND-060/PEND-067 (atomicidade, notificações, uploads, filesystem e auditoria), PEND-062/PEND-166/PEND-168 (ACL da biblioteca), PEND-090 (pendências críticas), PEND-091/PEND-157/PEND-175 (escopo do dashboard).

**Evidências:** `src/server/routes/commitments.ts`, `critical_pendings.ts`, `dashboard.ts`, `document-library.ts`; tabelas commitments, commitment_attachments, notifications, critical_pendings, vessels, service_orders, service_order_items, documents, schedules, accounts_receivable, payments, proposals, deliveries, document_library_folders, document_library_files, document_library_audit.

**Limites:** inspeção estática integral dos quatro módulos. Nenhuma pasta/arquivo foi criado, baixado, movido à lixeira, restaurado ou excluído; nenhum compromisso/notificação foi alterado; nenhum endpoint foi executado. Nenhum dado pessoal/documental operacional foi lido. A origem de `critical_pendings` ainda não foi localizada.

### 91.6 Verificação estrutural desta etapa

O verificador será atualizado para 91 seções e 91 entradas no sumário, mantendo 196 pendências únicas e 48 tabelas físicas. Não foi criada nova pendência; os achados ampliam IDs existentes.


## 92. Contratos financeiros — lançamentos, contas a pagar, exportação e recibos — 16 handlers

Esta etapa leu integralmente `finance.ts` (8 handlers) e `payables.ts` (8 handlers), cruzando o ledger com `accounts_payable`, `accounts_receivable`, `financial_entries`, `financial_attachments`, `payments`, categorias e fornecedores. Os paths abaixo são locais dos subrouters; ambos aplicam `requireAuth` globalmente, e os comandos mutáveis exigem `FINANCEIRO_ADMINISTRACAO` ou admin.

### 92.1 Finance — 8 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| GET `/summary` | Sessão | Agrega lançamentos, recebíveis, pagamentos ativos e pagáveis; calcula totais, vencidos e lucro líquido |
| GET `/` | Sessão | Filtros por embarcação, OS, tipo, natureza, período e busca; paginação opcional; serializa lançamentos |
| POST `/:id/send-receipt-email` | Financeiro admin | Busca lançamento/embarcação/cliente; bloqueia despesa; aceita destinatário informado no body ou cadastro; envia PDF Base64 |
| GET `/export/csv` | Financeiro admin | Exporta todos os lançamentos em CSV, sem filtros de query |
| POST `/` | Financeiro admin | Valida valor, unicidade de NF e campos de estorno; cria categorias/fornecedores opcionais, lançamento, anexos e notificação |
| PUT `/:id` | Financeiro admin | Atualiza campos permitidos, valida valor/NF, bloqueia alteração de valor/tipo/natureza/estorno para pagamento vinculado a recebível |
| DELETE `/:id` | Admin financeiro | Bloqueia exclusão de pagamento vinculado a recebível; exclui anexos e lançamento em transação |
| GET `/status/:id` | Sessão | Calcula status por embarcação ou OS; query `type` aceita valor livre e default embarcação |

**Leitura e exposição:** além do `requireAuth` local, o bootstrap monta `/api/finance` com `requireModuleAccess("financial")`; usuários sem o módulo são bloqueados antes do router. Dentro do módulo, GET /summary, GET / e GET /status não aplicam ACL por embarcação/OS, portanto qualquer usuário com acesso financeiro recebe agregados e pode consultar lançamentos de outras carteiras. PEND-091/PEND-106/PEND-157.

**Resumo:** carrega todas as linhas de financial_entries, accounts_receivable e accounts_payable e pagamentos ativos; agrega em memória. Despesas somam entries `tipo=despesa` e `isStorno !== true`; saldo pagável soma entries por conta, sem filtrar estornos/tipo em helper local. A regra deve ser reconciliada com o ledger canônico e os estornos. Sem paginação/caching no resumo.

**E-mail de recibo:** permite override de destinatário pelo body sem verificar que o endereço pertence ao cliente; aceita Base64 sem limite específico, sem validar magic bytes ou hash do PDF; número usa `reciboNumero` ou fallback derivado do ID. O envio é efeito externo; não há outbox/idempotência nem registro próprio de envio nesta rota. PEND-115/PEND-116/PEND-153/PEND-179.

**Criação:** bloqueia pagamento vinculado via conta a receber para direcionar baixa à rota específica; valida valor e NF quando issuerId informado; exige motivo e originalPaymentId quando `isStorno`. Não valida existência/estado/valor/natureza do pagamento original nem simetria do estorno. A transação cria entidades e anexos; a notificação é disparada por utilitário dentro do callback transacional, mas a implementação do utilitário deve ser verificada para confirmar se usa o mesmo `tx` ou conexão global. Campos do body não passam por schema completo.

**Atualização/exclusão:** PUT protege pagamentos com contaReceberId, mas atualiza livremente campos como natureza/tipo/estorno de outros lançamentos; não valida consistência entre motivo, originalPaymentId e isStorno. Reset de `notificationSent=false` ocorre em toda edição, embora só NF alterada dispare notificação. DELETE é físico para lançamento não vinculado a recebível, exclui anexos em transação, sem trilha de auditoria explícita no handler.

### 92.2 Payables — 8 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| GET `/categories` | Sessão | Categorias ativas |
| GET `/suppliers` | Sessão | Fornecedores ativos |
| POST `/suppliers` | Financeiro admin | Cria fornecedor após validar somente nome |
| GET `/` | Sessão | Lista todas as contas; chama `summary(id)` sequencialmente |
| GET `/list` | Sessão | Lista paginada; também chama `summary(id)` para cada item |
| POST `/` | Financeiro admin | Cria compromisso a pagar com descrição, valor positivo, datas e IDs opcionais |
| POST `/:id/payments` | Financeiro admin | Cria lançamento de despesa para baixa após consultar saldo |
| POST `/:id/cancel` | Financeiro admin | Exige motivo e atualiza status para cancelado |

**Efeito colateral em GET:** `summary(id)` soma financial_entries ligados à conta e atualiza `accounts_payable.status` quando diverge do cálculo. Portanto GET raiz e /list são mutáveis, e /list pode fazer várias escritas sequenciais. A soma não filtra estorno, situação de conciliação ou natureza. PEND-151/PEND-152.

**Concorrência e estados:** baixa consulta saldo antes do INSERT, sem transação/lock; duas baixas concorrentes podem ultrapassar saldo. Não bloqueia conta cancelada; a próxima baixa pode alterar status cancelado para parcial/pago. Cancelamento não verifica se já houve pagamento nem persiste o motivo solicitado. PEND-042/PEND-043/PEND-152.

**Metadados:** POST conta valida descrição e valor, mas não valida datas civis, competência, fornecedor/categoria/embarcação; não há schema explícito. POST fornecedor não verifica duplicidade nem valida e-mail/documento/telefone. GET categories/suppliers exige somente sessão, sem gate local do módulo financeiro.

**Forma e data da baixa:** a UI envia apenas valor em alguns fluxos; backend usa PIX como default e data atual se omitida. A forma real, comprovante e referência podem não corresponder ao pagamento ocorrido. PEND-196.

### 92.3 Requisitos de reconstrução e reconciliação

1. Aplicar autorização de módulo e escopo por recurso também em GET summary, lançamentos, status, categorias, fornecedores e listas de contas.
2. Tornar GET estritamente read-only: status derivado deve ser calculado sem UPDATE; reconciliação deve ocorrer em comando/job explícito e auditado.
3. Unificar saldo por funções puras compartilhadas e excluir estornos/inativos conforme regra de negócio; representar estorno como evento compensatório imutável, não como edição livre.
4. Executar baixa pagável em transação com lock/controle otimista, validar estado não cancelado e saldo novamente dentro da transação.
5. Persistir motivo/autoria/data do cancelamento; impedir cancelamento incompatível com baixa ou exigir reversão formal.
6. Criar fluxo de recibo que gere número transacional único, persista `receipts`, vincule pagamento ativo, gere PDF server-side e envie por outbox ao destinatário autorizado.
7. Validar PDF/Base64, tamanho máximo, destinatário autorizado e proveniência; registrar message ID e estado de envio sem afirmar entrega.
8. Validar estornos contra pagamento original existente, ativo, valor disponível e não estornado; manter vínculo de origem e trilha de auditoria.
9. Usar schemas compartilhados para data, competência, forma de pagamento, valor decimal, NF, fornecedor e categoria; não aceitar defaults silenciosos que alterem a realidade financeira.

**Pendências ampliadas:** PEND-006/PEND-017/PEND-042/PEND-043/PEND-044/PEND-045/PEND-067/PEND-091/PEND-106/PEND-110/PEND-115/PEND-116/PEND-123/PEND-151/PEND-152/PEND-153/PEND-179/PEND-196.

**Evidências:** `src/server/routes/finance.ts` (523 linhas), `payables.ts` (103 linhas), utilitários `financial-utils.ts`, `financial-balance.ts`, `mailer.ts`; tabelas financial_entries, financial_attachments, accounts_payable, accounts_receivable, payments, receipts, financial_categories e financial_suppliers.

**Limites:** leitura estática integral dos dois módulos. Nenhum resumo foi consultado via HTTP; nenhum lançamento, pagamento, estorno, conta, fornecedor, recibo ou e-mail foi criado/enviado. Não houve leitura de valores financeiros operacionais. A leitura de `src/utils/financial-utils.ts` confirmou que `notifyFinancialUpdate` usa o `db` global, não o `tx` recebido pelo callback; consulta o lançamento e usuários admin/financeiro, insere notificações fora da transação e captura erros sem relançar. A notificação pode ocorrer antes do commit e sobreviver a rollback, ou falhar silenciosamente sem refletir no resultado HTTP.

### 92.4 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 92 seções, 92 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Nenhuma pendência nova foi criada nesta etapa.


## 93. Contratos comerciais — propostas, aceite, entrega por e-mail e renovações — 13 handlers

Esta etapa leu integralmente `proposals.ts` (614 linhas), cruzando os 13 handlers com as seções 38, 53, 80 e 81. Os paths são locais do subrouter; a autorização de proposta em leitura é somente `requireAuth`, enquanto mutações comerciais usam a permissão de cadastro e o aceite usa `REGISTRAR_ACEITE_AGENDAR`.

### 93.1 Listagem, criação e edição — 5 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| GET `/list` | Sessão | Paginação e busca por número, assunto, embarcação e cliente; retorna items + metadata |
| GET `/` | Sessão | Retorna coleção integral ordenada por createdAt |
| POST `/` | Permissão comercial | Exige embarcação principal ou lista; calcula subtotal/desconto/total e cria proposta |
| PUT `/:id` | Permissão comercial | Atualiza status, cliente, embarcação, itens, valores, destinatário, prazo, condições, observações e aceite |
| PUT `/renewals/:id/base-date` | Permissão comercial | Altera aceiteData após regex YYYY-MM-DD |

**Criação/numeração:** POST conta propostas criadas no ano e soma 51 para gerar número `DS NNN/YY`; não usa sequence/lock e aceita número informado no body. A checagem por contagem e INSERT são operações separadas, permitindo colisão concorrente. Também aceita status fornecido pelo cliente; se criado diretamente como aprovado, apenas atualiza `vessels.valorTotal`, sem criar aceite, OS ou recebível. Isso mantém o bypass de workflow registrado na auditoria comercial anterior.

**Valores:** `calculateProposalValues` calcula subtotal por quantidade × valor unitário, limita valores negativos a zero e limita desconto ao subtotal; itens/body não passam por schema decimal completo. Precisão, escala, quantidade inteira, moeda e snapshot de preço precisam ser formalizados.

**Edição:** proposta já aprovada não pode voltar a status diferente, mas o handler ainda permite alterar seus campos enquanto mantém status aprovado, inclusive itens/valor/aceite. Se valor muda sem enviar `status: "aprovado"`, o total derivado da embarcação não é recalculado. A alteração de data-base aceita regex sem validar data civil, status aprovado, existência de aceite ou motivo; PEND-188.

### 93.2 Renovações — 2 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| POST `/:id/renewal` | Permissão comercial | Verifica proposta aprovada/aceita e prazo de 365 dias; cria cópia em rascunho com `renovacaoDeId` |
| GET `/renewals/due` | Sessão | Lista propostas aprovadas com aceite anterior a hoje−365 dias e sem `renovacaoDeId` |

- POST /renewal faz SELECT da original, calcula elegibilidade, consulta todas as propostas para número e insere nova proposta sem transação/lock; duas chamadas concorrentes podem criar renovações duplicadas. Não verifica filha já existente.
- GET /renewals/due exclui propostas que são renovações, mas não exclui originais que já possuem filha; o botão pode continuar sugerindo renovação após criação. PEND-121.
- Data de aceite é armazenada como texto; parse e fuso devem usar data civil canônica e regra de aniversário definida.

### 93.3 Aceite, OS e recebível — 4 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| GET `/:id/acceptance` | Sessão | Retorna proposta, aceite, recebível, último pagamento e OS |
| POST `/:id/accept` | Permissão `REGISTRAR_ACEITE_AGENDAR` + Multer | Registra aceite, cria recebível/pagamento, OS por embarcação, itens, documentos e eventos em transação |
| GET `/:id/acceptance-document/:file` | Sessão | Entrega arquivo assinado associado ao aceite |
| GET `/:id/deliveries` | Sessão | Retorna histórico de entregas da proposta |

**POST /accept:** upload ocorre no middleware antes da validação da proposta; limite 25 MB e allowlist por extensão, sem validação de conteúdo. Arquivo não é removido quando proposta inexistente, aceite já possui OS ou transação falha. A checagem de OS existente torna retry idempotente depois de gravado `proposal.osId`, mas não há lock de linha; duas requisições simultâneas podem passar pela checagem e criar OS duplicadas.

O handler aceita `meio`, responsável, data e situação financeira sem enum/schema compartilhado. Parcial exige valor maior que zero e menor que total; integral compara igualdade numérica exata com total. Situação desconhecida cai no ramo “parcial” para status do recebível, mas não cria pagamento. A forma de pagamento default é PIX.

A transação cria status aprovado, aceite (onConflictDoNothing), recebível (onConflictDoNothing), lançamento financeiro e payment quando há valor, atualiza totais da embarcação, cria uma OS por embarcação, replica itens/documentos, grava eventos, vincula OS ao recebível/pagamentos e atualiza proposal.osId. Em concorrência, `onConflictDoNothing` pode retornar undefined para AR/aceite; a lógica não relê o registro existente antes de seguir. A OS principal fica em proposal.osId e AR é vinculada à primeira OS. A regra de alocação financeira em proposta multibarco precisa ser explícita.

**Leituras e arquivo assinado:** GET acceptance e acceptance-document exigem sessão, mas não verificam atribuição/escopo da proposta ou OS. O arquivo contém assinatura e dados de aceite; conhecer ID/nome do arquivo pode permitir acesso transversal. PEND-177.

### 93.4 Envio e registro de entrega — 2 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| POST `/:id/send-email` | Permissão comercial | Resolve destinatário, aceita PDFs Base64, envia e-mail e registra `proposal_deliveries` |
| POST `/:id/deliveries` | Permissão comercial | Registra canal/destinatário/status informados pelo cliente |

- Envio aceita override de e-mail, PDF(s) Base64 sem limite de tamanho/validação de conteúdo e assunto/mensagem livres. E-mail ocorre antes do INSERT em proposal_deliveries; falha no INSERT retorna 500 após envio e retry pode duplicar mensagem. Sem outbox/idempotência. PEND-125.
- Endpoint manual de deliveries aceita canal/status arbitrários e default `status="enviado"`; pode criar prova interna de envio sem comprovante nem confirmação de transporte.
- GET deliveries só exige sessão local e não confere escopo da proposta; o mount comercial exige o módulo proposals (ou renewals para as rotas de renovação), mas qualquer usuário autorizado nesse módulo pode consultar histórico de outra proposta se conhecer o ID.
- A rota de e-mail grava resultado `enviado` quando serviço SMTP retorna ok, o que prova aceitação pelo serviço, não leitura/recebimento pelo cliente.

### 93.5 Requisitos de reconstrução e testes

1. Numeração de proposta/OS por sequence ou alocador transacional com constraint única e idempotency key; não usar COUNT + 51.
2. Criar proposta aprovada somente por comando de aceite; impedir status aprovado direto no POST e alterações posteriores de valores/itens/aceite.
3. Fazer renovação com lock/constraint que impeça múltiplas filhas; validar data civil, elegibilidade e histórico/motivo de mudança.
4. Validar schemas completos para itens, moeda, desconto, status, data, meio de aceite, situação financeira e forma de pagamento.
5. Implementar aceite como comando idempotente com lock da proposta; tratar conflito de AR/aceite relendo registros existentes e garantindo uma OS por embarcação.
6. Staging e cleanup de upload do aceite em qualquer retorno antecipado/rollback; validar conteúdo real e hash.
7. Aplicar autorização por recurso à consulta de aceite, entregas e download de documento assinado.
8. Outbox de e-mail com idempotência; validar destinatário autorizado, PDF/tamanho e status, sem registrar enviado antes de aceitação do SMTP.
9. Não permitir POST manual de deliveries marcar enviado sem evidência; separar preparado, submetido ao transporte e confirmado pelo destinatário.
10. Cobrir concorrência de aceite, renovação, numeração, reenvio de e-mail, anexos inválidos, status forjado e usuário sem acesso à proposta.

**Pendências ampliadas:** PEND-068/PEND-083/PEND-101/PEND-121/PEND-125/PEND-126/PEND-177/PEND-178/PEND-188 e regras do aceite/OS.

**Evidências:** `src/server/routes/proposals.ts` (614 linhas); tabelas proposals, proposal_acceptances, proposal_deliveries, accounts_receivable, payments, financial_entries, service_orders, service_order_items, documents, os_events e vessels.

**Limites:** leitura estática integral do módulo. Nenhuma proposta, renovação, aceite, OS, recebível, pagamento, documento assinado ou e-mail foi criado/alterado/enviado; nenhum upload foi executado. Não houve teste concorrente nem acesso por perfil. A atomicidade observada do aceite é transacional após upload, mas a idempotência concorrente não foi demonstrada em runtime.

### 93.6 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 93 seções, 93 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova nesta etapa.


## 94. Contratos de protocolos externos — remessas, respostas, arquivos finais e entrega — 12 handlers

Esta etapa leu integralmente `protocols.ts` (423 linhas), incluindo helpers de numeração, hidratação, destinatário e criação de tarefa de entrega. São 12 handlers; a seção 85 já detalhou a jornada da UI e esta seção fecha o contrato HTTP/DB.

### 94.1 Leitura e hidratação — 4 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| GET `/list` | Sessão | Paginação e filtros status/tipo; busca somente número; hidrata remessas, respostas, anexos, eventos, arquivos finais e entrega |
| GET `/` | Sessão | Filtros opcionais osId/status/tipo; sem paginação; hidrata histórico completo |
| GET `/:id/email-recipient` | Sessão | Resolve e-mail do cliente/embarcação |
| GET `/:id` | Sessão | Carrega protocolo por ID e hidrata toda a história |

A distribuição real é 4 GET, 7 POST e 1 PUT, totalizando os 12 handlers declarados no inventário lexical.

- Nenhum GET valida acesso por OS/participação; o mount exige módulo protocols, mas qualquer usuário com esse módulo pode consultar detalhe, destinatário e histórico de outro protocolo se conhecer o ID. PEND-177.
- `/list` filtra por número, enquanto a UI também pesquisa embarcação, órgão, cliente e nomes de documentos; a lista raiz hidrata todos os protocolos e relações. PEND-194.
- `hydrateProtocols` carrega em lote remessas, respostas, anexos, eventos, arquivos finais, entregas e vínculos de documentos; o custo cresce com todo histórico de cada protocolo. O campo entregaStatus escolhe o primeiro delivery encontrado para a OS, sem ordenação explícita.
- `resolveProtocolRecipient` prioriza e-mail do cliente e depois e-mail de contato da embarcação; não valida owner/escopo.

### 94.2 Criação, envio e resposta — 4 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| POST `/` | `REGISTRAR_ENVIO_RESPOSTA_EXTERNA` | Prepara protocolo em rascunho; numera com advisory lock; para tipo externo exige OS, serviços concluídos e documentos/versões revisados/aprovados |
| POST `/:id/send-email` | Mesma permissão | Envia PDF do termo para destinatário informado ou resolvido; registra evento após SMTP |
| POST `/:id/confirm-dispatch` | Mesma permissão | Valida canal/comprovante e atualiza remessa, protocolo, OS, documentos e eventos em transação |
| POST `/:id/responses` | Mesma permissão | Valida resultado, anexos e documentos da remessa; grava resposta, vínculos, estados e eventos em transação |

**Numeração:** `nextProtocolNumber(tx)` usa `pg_advisory_xact_lock` por ano e calcula o maior PROT-NNN/YY; serializa chamadas do mesmo ano, mas varre números de todas as linhas. É mais seguro que COUNT sem lock; constraint única ainda é necessária para integridade e importações externas.

**Criação:** tipo externo é apenas `capitania_dpc` ou `certificadora`; outros valores passam pelo ramo não externo. Para externo, valida OS, serviços concluídos, documento pertencente à OS e versão com revisão/aprovação. Não há schema geral para tipo, canal, data, destinatário e metadados. A criação do protocolo, remessa, vínculos e evento é transacional.

**Confirmação:** aceita portal/presencial/correio; exige comprovante URL/nome e rastreio para correio. Não verifica que o arquivo existe no storage, que pertence ao protocolo/OS ou que foi carregado pelo usuário. O frontend faz upload genérico em chamada anterior. Estado rascunho impede confirmação repetida; transação altera remessa, protocolo, OS, documentos e evento.

**Resposta:** valida `EXTERNAL_RESPONSE_TYPES`, anexos por `isValidProtocolAttachment` e documentos afetados dentro da remessa atual; exige serviços concluídos e estado aguardando análise/correção enviada. Transação registra resposta, vínculos, resultado dos documentos, anexos e eventos; exigência muda OS/protocolo, aprovação calcula status a partir do histórico mais recente. Não há idempotency key para a mesma resposta externa.

**E-mail:** permite override de destinatário e Base64 sem limite específico nem validação de conteúdo PDF; envia primeiro e registra protocol_event depois. Falha de evento pode retornar 500 após envio e retry duplicar e-mail. Sem outbox/idempotência. PEND-068/PEND-083/PEND-178.

### 94.3 Arquivos finais, suplemento e reenvio — 3 handlers

| Método/path | Guard | Contrato |
|---|---|---|
| POST `/:id/final-documents` | Permissão de protocolo | Exige protocolo aprovado, serviços concluídos e documento aprovado; insere arquivo final, evento, tarefa de entrega quando elegível e reconcilia prontidão |
| POST `/:id/final-documents/supplemental` | Admin | Insere arquivo suplementar, cria/reabre entrega, atualiza OS, eventos e notificação em transação |
| PUT `/:id` | Permissão de protocolo | Sempre responde 405; status é derivado do histórico |

- Arquivo final valida documento na OS e status aprovado; verifica duplicidade por SELECT e depois INSERT. Sem constraint/idempotência, duas chamadas concorrentes podem inserir duplicatas. `respostaId` não é validado como pertencente ao protocolo.
- O endpoint recebe `arquivoUrl`, `arquivoNome`, MIME e tamanho no JSON; não valida existência, storage, assinatura, hash ou associação com upload anterior. Upload genérico é uma chamada separada, com risco de órfão já registrado em PEND-067/PEND-189.
- Suplementar não exige serviços concluídos, permite anexar documento aprovado da OS mesmo sem provar que fazia parte da remessa externa; não impede duplicidade e seleciona a última versão do documento sem exigir explicitamente que a versão esteja revisada/aprovada (usa status do documento). A reabertura da entrega é transacional e preserva arquivos anteriores.
- `ensureDeliveryTask` exige documentos aplicáveis à análise externa aprovados e arquivos finais para todos; se houver exatamente um usuário elegível, atribui automaticamente, se zero ou mais de um, deixa sem responsável. Notificação é inserida na mesma transação.
- PUT /:id é deliberadamente 405 para impedir alteração direta de status; o domínio é máquina de estados derivada de eventos e respostas.

### 94.4 Máquina de estados e efeitos

```text
rascunho --confirm-dispatch--> aguardando_analise
aguardando_analise --resposta exigencia--> exigencia_recebida
exigencia_recebida --resend--> correcao_enviada
correcao_enviada --resposta externa--> aprovado | aprovado_com_observacoes | exigencia_recebida
aprovado + todos arquivos finais --ensureDeliveryTask--> entrega pendente
entrega concluída + arquivo suplementar --supplemental--> entrega reaberta
```

As transições mutáveis principais usam transação; upload físico antecede os comandos e não integra a transação. As leituras não aplicam escopo por recurso. E-mail é efeito externo anterior ao evento de auditoria. A entrega depende de elegibilidade de documentos, não apenas de protocolo aprovado.

### 94.5 Requisitos de reconstrução

1. ACL por OS/protocolo/participação para listagem, detalhe, destinatário, histórico e documentos; admin/supervisor com regra explícita.
2. Idempotência/locks para resposta externa, arquivo final e suplementar; constraint única onde o domínio proíbe duplicidade.
3. Validar storage, owner, hash, tamanho, MIME real e vínculo de cada comprovante/arquivo; usar staging e compensação.
4. Outbox de e-mail e eventos com idempotência; não executar SMTP antes de persistir intenção.
5. Validar enum/data/canal/tipo em schemas compartilhados também no reenvio; mesma allowlist da confirmação inicial.
6. Preservar imutabilidade de remessas e respostas; status derivado por máquina de estados, sem PUT livre.
7. Tornar `/list` semanticamente equivalente à busca UI e hidratar detalhes sob demanda; não carregar histórico completo na lista.
8. Definir elegibilidade e atribuição de entrega quando há zero ou múltiplos usuários aptos; auditar reabertura suplementar.

**Pendências ampliadas:** PEND-067/PEND-068/PEND-083/PEND-085/PEND-086/PEND-087/PEND-091/PEND-177/PEND-178/PEND-189/PEND-193/PEND-194.

**Evidências:** `src/server/routes/protocols.ts`, `protocol-workflow.ts`, `delivery-workflow.ts`, `mailer.ts`; tabelas protocols, protocol_dispatches, protocol_dispatch_documents, protocol_responses, protocol_response_documents, protocol_attachments, protocol_events, approved_document_files, deliveries, service_orders, documents, document_versions, os_events e notifications.

**Limites:** leitura estática integral. Nenhum protocolo, remessa, resposta, documento final, entrega ou e-mail foi criado/enviado; nenhum upload ocorreu. Não houve execução de concorrência, teste de perfil ou requisição HTTP. A máquina de estados foi derivada dos handlers/helpers, não validada por runtime.

### 94.6 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 94 seções, 94 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova nesta etapa.


## 95. Contratos de recebíveis, emissão persistida de recibo e busca global — 6 handlers

Esta etapa leu integralmente `receivables.ts` (200 linhas) e `search.ts` (45 linhas): cinco handlers financeiros de recebíveis/recibos e um handler de busca global.

### 95.1 Recebíveis — 5 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| GET `/` | Sessão | Retorna todos os recebíveis, propostas/OS associadas e pagamentos por conta |
| GET `/list` | Sessão | Paginação e filtro por status; agrega pagamentos em lote |
| GET `/:id` | Sessão | Retorna conta e histórico de pagamentos |
| POST `/:id/payments` | `FINANCEIRO_ADMINISTRACAO` | Registra baixa com lock advisory por conta, ledger + payment, recalcula status e prontidão da OS em transação |
| POST `/payments/:id/receipt` | `FINANCEIRO_ADMINISTRACAO` | Cria ou retorna recibo persistido por pagamento |

**Listagens/detalhe:** GET raiz executa N+1: para cada recebível consulta pagamentos individualmente. GET /list corrige isso com uma consulta de pagamentos em lote e paginação. O mount `/api/receivables` aplica `requireModuleAccess("financial")`, mas os handlers não verificam ACL por OS/cliente; qualquer usuário com o módulo pode consultar recebíveis de outras carteiras por lista ou ID. PEND-091/PEND-106/PEND-157.

**Baixa:** valida valor positivo, inicia transação, executa `pg_advisory_xact_lock(hashtext(id))`, relê recebível/pagamentos, impede soma acima do valor original, cria financial_entry e payment, recalcula status, atualiza valor recebido da embarcação e reconcilia prontidão da OS. É o fluxo mais robusto de baixa entre os módulos lidos. Não valida data civil, forma de pagamento ou enum de tipo; PIX é default. Não exige comprovante/referência e não bloqueia explicitamente recebível cancelado. A forma/observação podem ser livres. A transação não emite notificação financeira via `notifyFinancialUpdate` neste handler.

### 95.2 Emissão persistida de recibo

- `POST /payments/:id/receipt` exige permissão financeira; procura pagamento; se já existir recibo retorna-o, caso contrário gera número `REC-AAAA-NNNNNN`, insere `receipts` com emissor, data, paymentId, contaReceberId e status ativo.
- A idempotência é apenas check-then-insert sem transação/lock; duas requisições concorrentes podem gerar o mesmo número. `generateReceiptNumber` carrega todos os recibos e conta os que começam com prefixo do ano; não usa sequence/constraint transacional.
- Não verifica se pagamento está ativo, se é recebimento válido, se foi estornado, se valor é positivo ou se já existe outro recibo cancelado. O contrato não registra hash do PDF nem versão do conteúdo emitido.
- O endpoint não é consumido pelo `PaymentReceiptModal` conforme busca estática registrada na seção 86; a UI gera PDF local e usa número sintético quando `reciboNumero` não existe. Logo, a existência do endpoint não prova emissão oficial em uso. PEND-044/PEND-153.

### 95.3 Busca global — 1 handler

- GET `/` exige `requireAuth`; valida query não vazia e limite inteiro entre 1 e 50; pesquisa clientes, embarcações, propostas, OS, documentos e protocolos conforme `hasModuleAccess`.
- Gate de módulo: clientes para registrations ou vessels; embarcações para vessels; propostas para proposals; OS/documentos para service-orders; protocolos para protocols. Não consulta dados financeiros.
- Cada entidade usa ILIKE e limita individualmente por módulo; depois concatena resultados e corta o conjunto para o limite global. Não há ranking cruzado, paginação, score ou normalização de acentos.
- Busca de documentos consulta `documents.titulo` sem JOIN com service_orders para validar atribuição/escopo. OS e protocolos também são buscados globalmente dentro do módulo, sem filtrar técnico/responsável/participação. Clientes e embarcações não são limitados por carteira/atribuição.
- Query não tem limite máximo de comprimento; caracteres curinga SQL ILIKE podem ampliar a busca. Erro retorna 500 genérico.

**Pendência ampliada:** PEND-065/PEND-091/PEND-157 permanece para busca por módulo + escopo por recurso. A busca não deve revelar a existência/título de documento/OS/protocolo fora da carteira do usuário.

### 95.4 Requisitos de reconstrução

1. Aplicar gate financial e ACL por recurso nas listagens/detalhe de recebíveis; manter consulta paginada e agregação em lote.
2. Preservar lock/transaction da baixa, mas validar enum, data, valor decimal, status cancelado, comprovante e idempotency key.
3. Criar número de recibo com sequence/allocator transacional e constraint única; bloquear recibo de pagamento inativo/estornado.
4. Fazer emissão PDF a partir do registro persistido, armazenar hash/versão e atrelar e-mail/compartilhamento ao mesmo recibo.
5. Fazer busca global com filtro por atribuição/owner em cada entidade, query length limit, paginação/ranking e retorno mínimo necessário.
6. Cobrir concorrência de baixa e emissão, acesso cruzado por ID, recibo para pagamento estornado e busca de documento de OS não atribuída.

**Pendências ampliadas:** PEND-044/PEND-065/PEND-091/PEND-106/PEND-115/PEND-116/PEND-123/PEND-153/PEND-157/PEND-177.

**Evidências:** `src/server/routes/receivables.ts`, `search.ts`, `financial-balance.ts`, `delivery-workflow.ts`; tabelas accounts_receivable, payments, receipts, proposals, service_orders, financial_entries, vessels, clients e documents.

**Limites:** inspeção estática. Nenhum recebível, pagamento, recibo ou e-mail foi criado; nenhuma busca foi executada contra dados operacionais; não houve teste de concorrência ou de acesso por perfil. A ausência de consumidor do endpoint de recibo foi confirmada por busca textual em `src`, não por telemetria de produção.

### 95.5 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 95 seções, 95 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova.


## 96. Contratos de OS — coleção, notificações, itens, agenda e dossiê — 11 handlers

Esta etapa cobre os primeiros 11 handlers de service-orders.ts (1.551 linhas), incluindo coleções, notificações, ações de item, agenda por item, comentários, detalhe e relatório HTML. A contagem total do módulo é 26; os 15 handlers restantes ficam na seção 97.

### 96.1 Coleções e notificações — 6 handlers

| Método/path local | Guard | Contrato e escopo |
|---|---|---|
| GET / | Sessão | Carrega OS, propostas, embarcações, clientes, itens, usuários, entregas e remessas; admin/financeiro vê tudo; demais veem OS com item atribuído ou entrega atribuída |
| GET /pending-actions | Sessão | Retorna globalmente OS aguardando entrega/revisão/correção/envio/resposta externa; sem ACL |
| GET /notifications | Sessão | Lista notificações do próprio req.session.userId |
| GET /list | Sessão | Paginação/filtro status/q; não gerenciais limitados a OS com item atribuído; não considera responsável da OS nem responsável da entrega |
| POST /notifications/read-all | Sessão | Marca como lidas somente notificações do usuário da sessão |
| POST /notifications/:id/read | Sessão | Atualiza notificação somente se pertence ao usuário; 404 se não encontrada |

**Divergência raiz vs /list:** GET raiz inclui OS em que usuário é responsável de item ou de entrega; GET /list inclui somente OS com item atribuído. Assim, o mesmo usuário pode enxergar entrega atribuída na coleção raiz e não encontrá-la na lista paginada. GET raiz também retorna contagem de todos os serviços, itens sem responsável/agenda e tecnicosIds de todos os itens; embora servicos filtre itens atribuídos, os agregados revelam atividade de terceiros. PEND-091/PEND-157/PEND-192.

**Escopo de pending-actions:** a rota lê todas as OS e documentos e não filtra por técnico, responsável ou participação. O mount `/api/service-orders` exige o módulo service-orders, mas qualquer usuário desse módulo pode receber pendências globais. Não foi encontrado consumidor frontend explícito na busca textual atual; precisa ser reconciliado com chamadas indiretas/legacy.

### 96.2 Itens, agendamento e comentários — 3 handlers

| Método/path local | Guard | Regra |
|---|---|---|
| PUT /items/:itemId | Sessão + admin ou técnico atribuído | Atualiza responsável (admin), relatório URL/nome e status pendente/em_execucao/concluido |
| POST /items/:itemId/schedule | Admin | Atribui técnico e grava data/hora/local/contato/observação |
| POST /items/:itemId/comments | Sessão + admin ou técnico atribuído | Insere comentário de até 2.000 caracteres |

- PUT item exige iniciar antes de concluir, exige técnico e agendamento para status ativo/concluído; permite reabrir item concluído para pendente. Técnico atribuído pode enviar URL/nome de relatório sem upload vinculado/validação de storage.
- Após UPDATE, grava evento e notifica stakeholders em operações separadas; notifyOsStakeholders consulta admins, OS, itens e agenda por conexão global e insere notificações uma a uma. Falha posterior pode retornar 500 com o item já atualizado. Não há transação comum nem idempotência.
- Quando todos os itens ficam concluídos, pode avançar OS de visita_agendada/vistoria_em_execucao para documentacao_em_elaboracao, alterar status de documentos que já têm versões e criar evento/notificações; a cadeia também é não transacional.
- Agendamento por item aceita data por regex, mas não valida data civil, técnico ativo/existente, intervalo futuro ou conflito de agenda. Horário aceita somente HH:00/HH:30. Atualiza item e depois OS, evento e notificações separadamente.
- Comentário valida texto não vazio e máximo 2.000; insere comentário, evento e notificações em operações separadas. O conteúdo integral do comentário é copiado para notificação; limite e política de dados devem ser considerados.

### 96.3 Detalhe da OS — 1 handler

- GET /:id exige sessão e permite visualização integral a admin/financeiro; demais precisam estar atribuídos a pelo menos um item, ser responsavelTecnicoId da OS ou responsável da entrega.
- Para não gerenciais, filtra itens e comentários pelos itens atribuídos, mas carrega e retorna todos os documentos e versões, agenda, submissões/respostas externas legadas, protocolos, entregas/remessas, arquivos finais, eventos, proposta, embarcação e técnico responsável.
- O teste de acesso é feito no nível da OS; as relações retornadas não são filtradas por owner/atribuição. Um técnico atribuído a um item pode ver documentos, agenda, protocolos, entrega, anexos e eventos de outros responsáveis da mesma OS. PEND-062/PEND-091/PEND-157/PEND-177.
- A consulta é uma sequência de múltiplos SELECTs, com algumas relações carregadas em lote; não há snapshot transacional, então o dossiê pode refletir estados de instantes diferentes.
- A rota retorna bloqueiosConclusao derivados do workflow, além de proposta/embarcação/contato do técnico. DTO deve ser separado por escopo e finalidade.

### 96.4 Relatório HTML — 1 handler

- GET /:id/relatorio exige somente sessão, sem verificar atribuição ou módulo; carrega OS, todos os itens, usuários, documentos/versões, protocolos, entregas, embarcação e cliente.
- Gera HTML com interpolação direta de campos dinâmicos em texto, título, atributos href e markup. Exemplos incluem nome da embarcação/cliente, descrição do item, nome do técnico, URLs de relatório, título de documento, protocolo, recebedor e destino. Sem escape contextual, permite XSS armazenado/refletido conforme origem do dado. PEND-051/PEND-177.
- Link para anexo usa target=_blank sem rel=noopener; URLs dinâmicas não são validadas por allowlist de esquema/origem.
- O relatório expõe todo o dossiê a qualquer usuário com módulo service-orders que conheça o ID, sem ACL por atribuição. Mobile Dashboard abre esse endpoint em navegador externo; a UX de link não constitui autorização.

### 96.5 Rastreabilidade e requisitos

- Consumidores confirmados por busca em src: App.tsx carrega GET raiz, notificações, detalhe e chama PUT item, POST schedule item, comments, vistoria e versions/review/approve; ProtocolsView carrega detalhe; MobileExecutiveDashboard abre relatório externo; ServiceOrderDetailView chama detalhe, item, comments, final-review e delivery.
- GET /list não apareceu como consumidor da tela principal; o polling do App usa GET raiz a cada 10 segundos. PEND-192.
- Implementar ACL por item/relação, não só por OS; harmonizar GET raiz e /list; limitar agregados a relações autorizadas; restringir pending-actions; usar transações/outbox para evento/notificação; validar datas, técnico e URLs; sanitizar/escapar HTML por contexto ou substituir relatório por template seguro.
- Fazer detalhe e relatório usarem DTO/consulta autorizada compartilhada; não retornar dados de terceiros por serem irmãos da mesma OS.

**Pendências ampliadas:** PEND-023/PEND-051/PEND-058/PEND-062/PEND-067/PEND-091/PEND-106/PEND-157/PEND-166/PEND-168/PEND-177/PEND-182/PEND-192.

**Evidências:** src/server/routes/service-orders.ts linhas 71–843; src/App.tsx; src/components/ServiceOrderDetailView.tsx, ProtocolsView.tsx, MobileExecutiveDashboard.tsx.

**Limites:** leitura estática; busca textual de consumidores. Nenhuma OS, item, comentário, notificação, agendamento ou relatório foi consultado via HTTP ou alterado. Não houve teste com perfis ou tentativa de XSS; vulnerabilidade é confirmada por interpolação sem escape no template.

### 96.6 Verificação estrutural desta etapa

O verificador será atualizado para 96 seções e 96 entradas no sumário, mantendo 196 pendências únicas e 48 tabelas físicas.


## 97. Contratos de OS — vistoria, versões, revisão, aprovação, entregas e encerramento — 15 handlers

Esta etapa fecha os 15 handlers restantes de service-orders.ts e reconcilia as rotas ativas com as legadas 410. O módulo totaliza 26 handlers (11 da seção 96 + 15 desta seção).

### 97.1 Agenda da OS, vistoria e versões — 3 handlers

| Método/path local | Guard | Contrato e efeito |
|---|---|---|
| POST /:id/schedule | Permissão REGISTRAR_ACEITE_AGENDAR | Cria/atualiza primeiro schedule da OS, muda status da OS, registra evento e notifica |
| POST /:id/vistoria | Permissão EXECUTAR_VISTORIA | Inicia ou conclui vistoria; ao concluir exige serviços completos e pode criar documentos a partir dos itens |
| POST /documents/:id/versions | Permissão ANEXAR_EDITAR_VERSOES | Incrementa versaoAtual, insere document_version, altera status do documento/OS e notifica |

- Agendamento da OS não valida schema completo: status, data, horário, técnico, contato e local podem ser arbitrários; não valida data civil, técnico ativo, conflitos ou obrigatoriedade de horário. Se houver mais de um schedule, atualiza apenas o primeiro encontrado. O teste hasFullSchedule exige somente data e status agendado, não horário.
- UPDATE/INSERT de schedule, UPDATE da OS, evento e notificações são operações separadas. Falha tardia deixa estado parcial. O helper notifyOsStakeholders usa db global e insere notificações fora de transação.
- Vistoria permite alternar status com base em truthiness de concluirVistoria; não valida estado anterior nem bloqueia OS cancelada/concluída. Quando concluir, assertServicesCompleted valida itens, mas atualização de OS, eventos, notificações e criação automática de documentos não são transacionais. Documentos são criados apenas se proposta existe e título ainda não existe.
- Nova versão faz incremento atômico de documents.versaoAtual via UPDATE SQL, mas INSERT de document_versions e alterações de documento/OS/eventos/notificações ocorrem depois, fora de transação. Falha de INSERT deixa contador avançado sem versão. O endpoint recebe nome físico/original, MIME, tamanho e URL do cliente, sem provar upload/storage ou validar arquivo real.
- Versão não verifica ACL por OS/documento; a permissão é global. Para documento aplicável à análise externa, pode mudar protocolo mais recente para correcao_em_elaboracao quando há exigência; caso contrário OS vai para revisao_interna. PEND-067/PEND-157.

### 97.2 Revisão e aprovação técnica — 2 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| POST /documents/:id/review | Permissão REVISAR_DOCUMENTOS | Exige serviços completos e última versão; marca revisão como revisado e documento aguardando envio ou em elaboração |
| POST /documents/:id/approve | Permissão APROVAR_TECNICAMENTE | Marca última versão como aprovada e documento aguardando envio; atualiza OS e notifica |

- Revisão define isOk como aprovado !== false; omitir aprovado significa aprovar a revisão. Não exige que versão esteja pendente nem que exista revisão anterior. Quando aprovado, mantém situacaoAprovacao anterior, mas muda documento para aguardando_envio; revisão e aprovação técnica são etapas distintas.
- Aprovação técnica não chama assertServicesCompleted nem exige situacaoRevisao === revisado; pode aprovar versão sem revisão formal e sem conclusão de serviços. Não há validação de comentário/motivo estruturado.
- Ambas alteram versão, documento e OS e depois criam evento/notificações em várias operações sem transação; notificações podem falhar depois da mudança. Nenhuma verifica atribuição/escopo do documento além da permissão global.
- O componente de UI pode oferecer revisão/aprovação a perfis que têm a permissão, mas a política por documento/OS precisa ser centralizada no servidor.

### 97.3 Rotas externas legadas — 2 handlers 410

| Método/path local | Guard | Resultado |
|---|---|---|
| POST /:id/submit-external | Permissão REGISTRAR_ENVIO_RESPOSTA_EXTERNA | Retorna 410; código legado abaixo do return é inalcançável |
| POST /:id/external-response | Mesma permissão | Retorna 410; código legado abaixo do return é inalcançável |

- Os callbacks do App.tsx ainda chamam ambos os endpoints e apresentam a mensagem de erro ao usuário; a UI de detalhe ainda contém formulários legados. PEND-101.
- O código morto abaixo do return não deve ser tratado como funcional nem incluído na reconstrução como contrato ativo; remover somente em refatoração aprovada e após rastrear dependências.
- Os fluxos oficiais atuais são protocols.ts e ProtocolsView, com comprovante obrigatório.

### 97.4 Impressão e execução de entrega — 4 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| POST /:id/print-confirm | Permissão ENTREGAR_CONCLUIR | Cria/atualiza delivery para impresso, grava evento e notifica |
| GET /deliveries/mine | Permissão EXECUTAR_ENTREGAS | Retorna entregas pendentes atribuídas ao usuário atual |
| POST /:id/delivery/start | Permissão EXECUTAR_ENTREGAS + atribuição (admin bypass) | Transação muda delivery para em_entrega e grava os_event |
| POST /:id/delivery/dispatches | Permissão EXECUTAR_ENTREGAS + atribuição (admin bypass) | Valida documentos finais e registra remessa parcial/final, vínculos, estado, notificação lida e evento em transação |

- print-confirm não verifica atribuição, estado, documentos nem pré-condições; cria delivery se não existe, ou altera o primeiro registro para impresso. Não é transacional com evento/notificação; a descrição do evento hardcodes “Lucas” embora o ator seja req.user.
- deliveries/mine filtra por responsavelId e estados para ação; não inclui entregas sem responsável, por definição.
- delivery/start consulta delivery por OS, verifica responsável ou admin e estado pendente; não bloqueia linha com FOR UPDATE nem usa idempotency key. Duas chamadas simultâneas podem observar o mesmo estado antes da atualização.
- dispatches valida tipo parcial/final, data, meio, recebedor, destino, comprovante e lista de arquivos; correio/portal exigem referência. Verifica que IDs existem e que documentos pertencem à OS. Não valida data civil, enum completo de meio, existência/hash/owner do comprovante ou proveniência do upload.
- Remessa e vínculos são transacionais. Define delivery como aguardando_reativacao para parcial ou pronta_validacao para final; mesmo parcial grava concluidaEm. Atualiza notificação de entrega atribuída como lida e registra evento. Sem idempotência, retry pode inserir remessa duplicada.
- O frontend faz upload do comprovante antes de delivery/start e dispatches. Se upload conclui e start falha, arquivo fica órfão; se start conclui e dispatch falha, entrega fica em_entrega sem remessa. PEND-189.

### 97.5 Validação final, conclusão e cancelamento — 4 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| POST /:id/final-review | Admin | Aprova conclusão se status validacao_final, serviços completos e sem blockers; grava delivery concluída, review, evento e reconcilia embarcação |
| POST /:id/deliver | Permissão ENTREGAR_CONCLUIR | Retorna 410; código legado é inalcançável |
| POST /:id/complete | Admin | Verifica status validacao_final e blockers; atualiza OS concluída, evento e notifica |
| POST /:id/cancel | Permissão FINANCEIRO_ADMINISTRACAO | Atualiza OS para cancelada, grava evento e notifica |

- final-review aceita aprovar/devolver, mas a decisão devolver retorna 409 imediatamente antes do bloco de código que faria a devolução; portanto somente aprovação é operacional. A UI atual só chama aprovar.
- Aprovação final é transacional e grava os_finalization_reviews, conclui delivery, muda OS para concluida e chama reconcileVesselCompletion. A regra de blockers vem de delivery-workflow.
- /complete duplica parte da aprovação final, mas não cria os_finalization_reviews, não conclui delivery nem chama reconcileVesselCompletion; grava status primeiro e evento/notificações depois, sem transação. App.tsx ainda tem callback que chama /complete. É um caminho alternativo com efeitos incompletos que pode deixar OS concluída e embarcação/entrega sem reconciliação.
- /cancel não exige motivo, não valida estado, não impede cancelamento após pagamentos/entrega, não encerra delivery/protocolos/tarefas nem registra autoria/motivo em campos próprios; texto do evento é a única trilha. A permissão FINANCEIRO_ADMINISTRACAO não prova que a política de cancelamento é exclusiva de gestão operacional.

### 97.6 Contratos ausentes, helpers e consumidores

- Não existe POST / na rota service-orders.ts; helper generateOsNumber usa COUNT + 1, não tem lock/constraint e não é chamado no arquivo. Criação observada de OS ocorre no aceite de propostas.
- logEvent, notify e notifyOsStakeholders usam db global; não aceitam tx. Em handlers com várias escritas, evento/notificação não é atomicamente persistido com a alteração de domínio.
- Consumidores confirmados: App.tsx chama schedule, vistoria, versions, review, approve, submit-external, external-response, deliver, complete e cancel; ServiceOrderDetailView chama final-review, items, comments e delivery; MobileExecutiveDashboard abre relatorio. Print-confirm e deliveries/mine não apareceram na busca textual de consumidores.
- Rotas antigas 410 ainda são chamadas pelo App; /complete continua ativo mesmo havendo final-review mais completo; /print-confirm pode alterar delivery sem prova/atribuição; /pending-actions não apresentou consumidor direto.

### 97.7 Requisitos de reconstrução e testes

1. Consolidar uma única máquina de estados de OS e documento; impedir caminhos alternativos de conclusão que omitam final review, delivery e reconciliação da embarcação.
2. Fazer comandos de versão/revisão/aprovação/vistoria/agendamento com transação, validação de estado anterior, ACL por recurso e outbox.
3. Tornar uploads de versão e comprovante objetos staged, validar conteúdo e vincular na mesma operação idempotente.
4. Adotar locks de linha/idempotency key em início de entrega, remessa e transições concorrentes.
5. Formalizar enum de canal/data/status/decisão e exigir hora/atribuição válidas no agendamento.
6. Remover rotas 410 e callbacks consumidores após migração; eliminar código legado inalcançável.
7. Eliminar ou substituir print-confirm por evento real de impressão com permissão e atribuição; não permitir que impressão altere estado de entrega sem evidência.
8. Testar perfil sem atribuição, técnico com item parcial, entregador, financeiro e admin; testar concorrência de conclusão/remessa, upload seguido de falha, documento sem revisão e cancelamento de OS com dependências.

**Pendências ampliadas:** PEND-023/PEND-051/PEND-058/PEND-067/PEND-071/PEND-085/PEND-086/PEND-091/PEND-101/PEND-106/PEND-157/PEND-175/PEND-177/PEND-182/PEND-189.

**Evidências:** src/server/routes/service-orders.ts linhas 844–1551; src/App.tsx; ServiceOrderDetailView.tsx; MobileExecutiveDashboard.tsx; delivery-workflow.ts; permissions.ts.

**Limites:** leitura estática integral. Nenhum status, versão, revisão, aprovação, vistoria, remessa, entrega, conclusão ou cancelamento foi executado; nenhum arquivo foi enviado. Não houve teste de concorrência, perfis ou transição em banco descartável. As falhas de atomicidade/escopo são inferidas do código; nenhuma foi reproduzida em runtime.

### 97.8 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 97 seções, 97 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova.


## 98. Contratos administrativos — configurações, SMTP, backup, restore e wipe — 6 handlers

Esta etapa leu integralmente `settings.ts` (363 linhas) e fechou os seis handlers administrativos.

### 98.1 Configurações gerais e e-mail — 3 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| GET /:type | Sessão | Lê app_configs por ID; email passa por toSafeEmailConfig; demais tipos retornam JSON bruto |
| PUT /:type | Admin | Atualiza/insere configuração; email recebe normalização e validação específica |
| POST /email/test | Admin | Valida destino, carrega SMTP, verifica conexão e envia e-mail real de teste |

- GET /:type é protegido pelo mount settings, cujo módulo é admin-only no catálogo de acesso; dentro desse escopo, permite ler qualquer chave de app_configs. Somente email é sanitizado; signature/logo e futuras chaves são retornadas sem schema/filtragem.
- PUT para tipo diferente de email aceita qualquer objeto JSON e qualquer ID de configuração, sem schema/allowlist; admin pode criar chaves arbitrárias.
- PUT email normaliza host/porta/usuário/senha/remetente/TLS/flags. Se senha omitida, preserva senha anterior; removerSenha=true limpa senha e desativa gateway e envios automáticos. Validação de senha só é obrigatória quando ativo. Persistência em app_configs por upsert.
- GET de email usa toSafeEmailConfig e não devolve senha; o segredo SMTP continua persistido em app_configs, sem criptografia de campo demonstrada no handler. A configuração inativa pode permanecer sem credencial para permitir backup.
- POST /email/test envia e-mail externo real ao targetEmail depois de transporter.verify(); não é teste dry-run. O handler não registra trilha de auditoria do envio. Erros EAUTH e 550/553 são traduzidos para mensagens genéricas; detalhes técnicos são escritos no log do servidor.

### 98.2 Backup — 1 handler

- GET /data/backup exige admin e percorre DATA_TABLES, executando SELECT integral em cada tabela presente no schema; devolve um único JSON com todas as linhas.
- DATA_TABLES contém 36 nomes, enquanto o inventário físico contém 48 tabelas; backup não é cópia integral do banco. Omissões de tabelas/relacionamentos e divergências com schema/migrations já estão documentadas nas seções 57, 60 e 77–78.
- Não há paginação, streaming, compressão, criptografia, assinatura/hash, versionamento ou registro de auditoria do backup no handler. O payload pode conter PII, credenciais hash e dados financeiros; o acesso é admin-only, mas o transporte/armazenamento posterior deve ser protegido.
- Se tabela listada não estiver exportada no schema, é ignorada silenciosamente.

### 98.3 Restore — 1 handler

- POST /data/restore exige admin e JSON de até 200 MB; valida que o body é objeto, que as chaves estão em DATA_TABLES e que cada valor é array.
- Abre uma transação, faz TRUNCATE CASCADE somente nas tabelas presentes no arquivo e insere em RESTORE_ORDER em lotes de 100. Pastas da biblioteca são ordenadas parent-first; referências cíclicas/órfãs causam erro.
- O arquivo pode omitir tabelas e não existe verificação de conjunto obrigatório, versão do schema, checksum, origem, timestamp ou integridade referencial prévia. TRUNCATE CASCADE pode limpar tabelas dependentes não presentes no JSON; elas não serão restauradas.
- Cada lote alinha chaves do conjunto e preenche chaves ausentes com null, podendo substituir defaults e causar falha em NOT NULL; conversão de datas depende da inspeção de coluna Drizzle. Erros são capturados e parte da mensagem original é devolvida ao administrador (até 300 caracteres), potencialmente expondo detalhes internos de schema/constraint.
- A transação protege atomicidade do banco, mas não restaura arquivos físicos do diretório uploads; metadados podem voltar apontando para bytes ausentes. Também não há etapa pós-restore de reconciliação/validação de contagens.
- RESTORE_ORDER e DATA_TABLES não incluem todas as tabelas físicas; a restauração não deve ser tratada como disaster recovery completo.

### 98.4 Wipe — 1 handler

- POST /data/wipe exige admin e aceita somente level transactions ou all.
- transactions define lista explícita de tabelas operacionais, incluindo document_library_files/audit/folders; all usa DATA_TABLES exceto users e app_configs. A lista não representa todas as tabelas físicas e TRUNCATE CASCADE pode atingir dependências omitidas.
- Antes da transação, se document_library_files está na lista, consulta storedName e remove os bytes do diretório uploads/document-library. Só depois inicia transação e trunca metadados; se a transação falhar, os arquivos já removidos não são restaurados.
- Dentro da transação define session_replication_role=replica, trunca as tabelas e restaura origin. Isso requer privilégio elevado no PostgreSQL e pode falhar para o usuário de aplicação. Em transactions, zera indicadores financeiros/progresso/status das embarcações.
- Não limpa sistematicamente bytes de uploads genéricos, versões de documentos, comprovantes, anexos de compromissos e protocolos em outros diretórios. Também não apresenta confirmação forte, token de operação, dry-run, backup obrigatório, janela de manutenção ou plano de rollback dos arquivos.
- Wipe e restore são operações destrutivas e não foram invocadas. Nenhuma permissão, arquivo ou estado operacional foi testado.

### 98.5 Requisitos de reconstrução

1. Substituir backup/restore/wipe customizados por artefato versionado e completo, incluindo schema, tabelas, sequences, arquivos e checksums.
2. Validar conjunto obrigatório de tabelas e versão de schema; não aceitar backup parcial como restore total.
3. Restaurar em staging isolado, validar integridade, contagens e hashes, e só então promover com plano de rollback.
4. Coordenar filesystem e banco com manifesto de arquivos, staging, cópia e reconciliação; nunca apagar bytes antes de commit de metadados.
5. Exigir confirmação em duas etapas, motivo, auditoria imutável e privilégios temporários mínimos para restore/wipe.
6. Criptografar backups, controlar retenção, destino, acesso e teste periódico de restore.
7. Separar configurações públicas de segredos; criptografar SMTP em repouso, rotacionar e não retornar segredo.
8. Fazer SMTP test explicitamente identificado como envio real, com confirmação do usuário, auditoria e destino allowlist quando aplicável.

**Pendências ampliadas:** PEND-052/PEND-053/PEND-054/PEND-055/PEND-056/PEND-057/PEND-058/PEND-067 e os achados de backup/restore das seções 54 e 57.

**Evidências:** `src/server/routes/settings.ts`, `src/components/SettingsView.tsx`, `src/server/mailer.ts`; DATA_TABLES e RESTORE_ORDER comparados ao inventário de schema e tabelas físicas.

**Limites:** inspeção estática integral. Não foi gerado backup, enviado e-mail SMTP, executado restore ou wipe; não houve leitura de linhas operacionais nem teste de permissão elevada. Os efeitos destrutivos foram analisados somente por código.

### 98.6 Verificação estrutural desta etapa

O verificador será atualizado para 98 seções e 98 entradas no sumário, mantendo 196 pendências únicas e 48 tabelas físicas. Não foi criada pendência nova.


## 99. Contratos de agenda legada, tarefas, storage genérico e embarcações — 10 handlers

Esta etapa leu integralmente `tasks.ts` (159 linhas), `uploads.ts` (59 linhas) e `vessels.ts` (136 linhas), fechando os 10 handlers restantes do inventário.

### 99.1 Agenda da equipe e tarefas legadas — 4 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| GET /agenda | Sessão | Agenda paginada por período/status/employeeId/q, com contadores e diretório de empregados |
| GET / | Sessão | Lista todas as tasks e associa embarcação |
| POST / | Permissão EXECUTAR_VISTORIA | Cria task a partir do body |
| PUT /:id | Permissão EXECUTAR_VISTORIA | Atualiza status, responsável, certificadora, prazo, arquivo e histórico |

**Agenda:** valida period (today/week/upcoming/history), status, page e limit (máximo 100); usa timezone AGENDA_TIMEZONE e helpers team-agenda. Carrega todas as OS, itens, usuários, embarcações e clientes e monta agenda em memória. O mount tasks exige módulo tasks, mas employeeId é filtro livre do request, não é limitado ao próprio usuário; employees retorna todos os usuários ativos. O DTO inclui local, contato, observações, cliente, embarcação e responsável. Qualquer usuário com módulo tasks pode consultar agenda de todos, inclusive detalhes de compromissos de terceiros. PEND-157/PEND-182.

Contadores são calculados após filtros de employeeId/status/q, não representam necessariamente a equipe inteira quando filtro está ativo. Não há filtro de módulo ou ACL por OS. Query q não tem limite de tamanho. A paginação ocorre em memória após carregar tabelas completas.

**Tasks legadas:** GET / devolve todas as tarefas a qualquer usuário com módulo tasks (o mount aplica requireModuleAccess); POST/PUT exigem EXECUTAR_VISTORIA, mas não validam schema, enum de status, datas, IDs de responsável/embarcação, URLs de arquivos ou tamanho de histórico. POST copia campos do body e não valida referência; PUT atualiza os campos permitidos, sem trilha de auditoria/evento e sem escopo por embarcação. A permissão EXECUTAR_VISTORIA é mais ampla do que um módulo específico de tarefas. Os dados de tasks legadas são distintos dos itens/agendamentos de service_orders; a reconstrução deve decidir se migra ou mantém compatibilidade.

### 99.2 Upload e download genérico — 2 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| POST / | Sessão + Multer | Grava arquivo no diretório uploads e retorna nome/url |
| GET /files/:filename | Sessão | Serve arquivo por filename após basename e validação de path |

- POST aceita extensões PDF, DOC/DOCX, XLS/XLSX, DWG/DXF, PNG/JPEG/GIF/BMP/TIFF, EML/MSG; limite 25 MB. Valida apenas extensão do nome, não magic bytes, MIME real, conteúdo, malware, hash ou política por módulo.
- Nome físico usa timestamp + número aleatório + nome original sanitizado. Não cria metadado de domínio nem vincula o arquivo a OS/proposta/cliente/compromisso; a associação é feita por outro endpoint e pode falhar, deixando órfão.
- GET exige apenas sessão, usa basename e prefixo de diretório para bloquear path traversal, mas não verifica owner, módulo, OS, cliente, tipo de documento ou permissão de download. Qualquer usuário autenticado que conheça o nome físico pode baixar qualquer arquivo legado no diretório uploads.
- O servidor define X-Frame-Options SAMEORIGIN; não há política contextual de Content-Disposition, cache, X-Content-Type-Options/nosniff ou autorização por registro demonstrada no handler. PEND-067/PEND-166/PEND-168.

### 99.3 Embarcações — 4 handlers

| Método/path local | Guard | Contrato |
|---|---|---|
| GET / | Sessão | Retorna todas as embarcações, inclusive valores financeiros |
| GET /list | Sessão | Paginação com busca por nome/registro/cliente, status e clienteId |
| POST / | Permissão CADASTRAR_CLIENTES_EMBARCACOES_PROPOSTAS | Cria embarcação com cadastro, indicadores financeiros e progresso enviados pelo cliente |
| PUT /:id | Mesma permissão | Atualiza cadastro, status, valores financeiros, certificadora, dimensões, arquivos e progresso |

**Leitura:** os handlers não exigem hasModuleAccess(vessels) localmente, mas o mount `/api/vessels` aplica `requireAnyModuleAccess([vessels, registrations, proposals, renewals])`. Portanto usuários sem qualquer um desses módulos são bloqueados; ainda assim, todo usuário que possua qualquer um deles pode consultar a frota completa e campos financeiros, mesmo sem módulo financial. PEND-091/PEND-106.

**Criação:** POST não valida schema nem enum/status; aceita status fornecido pelo cliente, inclusive concluida, sem executar pré-condições de OS/documentos/recebíveis. Converte valores para string, mas não valida decimal, sinal, precisão ou coerência entre total/recebido/sinal; progresso aceita qualquer número. Pode criar embarcação já concluída sem workflow de finalização.

**Atualização/conclusão:** PUT valida quando status=concluida: exige ausência de OS ativas, versões mais recentes revisadas/aprovadas, documentos externos aprovados e saldo de recebíveis não cancelados quitado. Porém os SELECTs e o UPDATE não estão em transação/lock; OS/recebível podem mudar entre validação e escrita. O mesmo PUT aceita alteração direta de valorTotal, valorRecebido e valorSinal, fora do ledger, e status/progresso sem enum/range. Não recalcula saldo a partir de payments quando campos financeiros são enviados. A conclusão também pode ser criada diretamente pelo POST.
- Dimensões são convertidas por .toString(); null explícito pode lançar TypeError e retornar 500. Não há validação de comprimento/escala.
- Não há DELETE nem GET/:id; detalhe é derivado do bootstrap e das coleções.
- A rota não grava evento de OS nem trilha de auditoria da mudança de status/indicadores. PEND-064/PEND-065/PEND-078/PEND-091/PEND-158/PEND-159/PEND-171/PEND-172.

### 99.4 Rastreabilidade e requisitos de reconstrução

- Consumidores: App.tsx carrega vessels/tasks; RegistrationsView usa GET vessels; VesselsList cria/edita; MyTasks usa /tasks/agenda; App cria/edita tasks e faz upload; FinancialView, ProtocolsView, ServiceOrderDetailView e VesselDetailModal usam upload genérico.
- Criar API de agenda por escopo de atribuição, com visão de equipe administrativa separada e permissão explícita para consultar terceiros; não tratar employeeId enviado pelo cliente como autorização.
- Migrar tasks legadas para domínio único ou estabelecer adaptador com contrato e ciclo de vida claros; validar schemas, estados, datas e relacionamentos.
- Storage precisa de metadados, owner, resourceId, hash, MIME real, scanner, ACL por registro, download autorizado e rotina de órfãos; manter upload staged e idempotente.
- Aplicar gate de módulo e escopo por embarcação; DTO sem dados financeiros para quem não tem financial. Proteger indicadores financeiros com ledger como fonte de verdade; impedir POST de embarcação concluída e UPDATE direto de valores derivados.
- Conclusão de embarcação deve ser comando transacional que valida OS/documentos/entregas/recebíveis, trava os recursos e reconcilia estado; não aceitar status terminal em CRUD genérico.

**Pendências ampliadas:** PEND-064/PEND-065/PEND-067/PEND-078/PEND-091/PEND-106/PEND-157/PEND-158/PEND-159/PEND-166/PEND-168/PEND-171/PEND-172/PEND-182.

**Evidências:** `src/server/routes/tasks.ts`, `uploads.ts`, `vessels.ts`; `src/server/team-agenda.ts`, `src/components/MyTasks.tsx`, `VesselsList.tsx`, `RegistrationsView.tsx`, `VesselDetailModal.tsx`, `App.tsx`.

**Limites:** inspeção estática integral dos três módulos e busca textual de consumidores. Nenhuma agenda/tarefa/embarcação foi carregada via HTTP ou alterada; nenhum arquivo foi enviado/baixado; nenhum perfil foi autenticado. Não houve teste de acesso cruzado nem de conclusão concorrente.

### 99.5 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 99 seções, 99 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova.


## 100. Auditoria da suíte existente — 22 testes unitários executados

Esta etapa inspecionou package.json, os oito arquivos de teste incluídos no script npm test e o script legado e2e_test.js. A suíte oficial foi executada novamente, sem iniciar o servidor HTTP e sem executar migrações/seeds.

### 100.1 Resultado real da execução

Comando executado no diretório do projeto:

```powershell
npm test
```

**Resultado: 22 aprovados**

| Arquivo | Casos | Cobertura |
|---|---:|---|
| src/access-control.test.ts | 2 | Defaults de módulos por papel, admin e settings |
| src/theme.test.ts | 2 | Normalização e allowlist de temas |
| src/server/protocol-workflow.test.ts | 4 | Derivação de status, exigência externa, anexo local e ciclo de correção |
| src/server/financial-balance.test.ts | 2 | Saldo, pagamento parcial/total e pagamento inativo |
| src/server/delivery-workflow.test.ts | 2 | Estados de entrega e conclusão de todos os itens |
| src/server/team-agenda.test.ts | 4 | Datas/fuso São Paulo, virada de mês/ano, horários e períodos |
| src/server/mailer.test.ts | 4 | STARTTLS/465, sanitização de senha e validação SMTP |
| src/utils/input-formatters.test.ts | 2 | Máscara e parse de moeda |
| **Total** | **22** | **8 arquivos** |

**Saída observada:** 22 testes, 22 pass, 0 fail, 0 cancelled, 0 skipped, 0 todo; duração aproximada de 2,93 segundos. O processo terminou com sucesso.

### 100.2 O que os testes realmente comprovam

- São testes unitários de funções puras/helpers e regras isoladas; não fazem login HTTP, não montam Express, não chamam handlers, não consultam PostgreSQL e não enviam e-mail.
- delivery-workflow importa tabelas Drizzle para construir queries, mas os casos testados usam helpers puros; não instanciam pool nem executam SQL.
- mailer.test verifica opções/sanitização/validação SMTP; não chama transporter.sendMail nem abre conexão SMTP.
- A suíte não cobre os 127 handlers, guards globais do bootstrap, sessões, ACL por recurso, transações, locks concorrentes, filesystem, upload/download, restore/wipe ou fluxos frontend.
- A aprovação desses 22 testes não prova que proposta, OS, protocolo, recibo, entrega ou encerramento funcionem ponta a ponta.

### 100.3 Script E2E legado — não executado

- e2e_test.js não aparece em nenhum script do package.json; não é parte de npm test.
- O arquivo aponta para http://localhost:3002, contém credenciais literais embutidas e executa uma sequência de POST/PUT/upload/aceite/OS/pagamento/entrega/renovação. Não verifica que o banco seja descartável nem que o servidor seja de teste.
- O script também tenta usar rotas legadas de OS que atualmente retornam 410 e contratos divergentes do backend atual; não é uma suíte E2E confiável para a versão presente.
- Não foi executado. Credenciais embutidas não foram reproduzidas neste documento. O script deve ser tratado como ferramenta operacional insegura até ser reescrito com ambiente isolado, fixtures sintéticas e credenciais efêmeras.

**Evidências:** package.json, oito arquivos *.test.ts, e2e_test.js. A execução npm test foi feita via processo local do CasaPC; nenhum endpoint ou servidor foi iniciado.

**Limites:** não houve teste de rota, banco, browser ou integração externa. A execução comprova somente os 22 casos unitários declarados.


## 101. Isolamento de testes funcionais — bloqueio de segurança e plano executável

A execução de npm test foi segura porque os oito testes importam helpers sem instanciar o servidor nem executar consultas. A análise do bootstrap, do pool e das dependências demonstrou que os handlers HTTP não podem ser exercitados com segurança no ambiente atual sem construir um isolamento explícito.

### 101.1 Evidências de ausência de ambiente de integração isolado

- Não foi encontrado TEST_DATABASE_URL nem DATABASE_TEST_URL. DATABASE_URL e SQL_DB_NAME também não estavam presentes no processo consultado; havia POSTGRES_DB, mas o indicador do nome não correspondia a convenção de banco de teste. O valor não foi exibido.
- package.json não declara supertest, pg-mem, testcontainers ou @testcontainers/postgresql. Não há framework/driver de banco efêmero ou cliente de teste HTTP declarado.
- src/db/index.ts executa dotenv.config() e cria Pool global no import; usa DATABASE_URL ou SQL_HOST/POSTGRES_* e tem fallback de host localhost e banco postgres. Não há assert de ambiente de teste nem bloqueio para impedir conexão com banco operacional.
- Os módulos de rota importam o singleton db; não há factory de dependências para injetar um repositório fake/transaction manager.
- server.ts define startServer(), monta Express, cria sessão PostgreSQL com connect-pg-simple e createTableIfMissing=true, e chama startServer() no fim do módulo. O servidor escuta em 0.0.0.0. Importar o bootstrap em teste pode abrir listener e criar/alterar user_sessions.
- A sessão consulta users por request em requireAuth/requireModuleAccess; testes de handler dependem de DB e sessão persistente. Não existe middleware de teste que injete usuário e pool isolado.
- O script e2e_test.js não comprova isolamento, usa localhost:3002 e credenciais embutidas, e executa operações de negócio. Executá-lo poderia alterar dados reais se houvesse servidor nesse endereço.

**Decisão:** não foram executados testes funcionais HTTP/integração dos 127 handlers. O bloqueio é deliberado e verificável: não há banco de teste identificado, dependência de HTTP test harness ou injeção de DB; iniciar server.ts poderia conectar ao PostgreSQL configurado e criar a tabela de sessão. Não foi iniciada conexão, listener ou mutação para tentar descobrir o destino.

### 101.2 O que foi testado e o que permanece sem prova

| Camada | Evidência | Estado |
|---|---|---|
| Helpers de domínio | 22 testes npm test | Executado, 22/22 aprovados |
| TypeScript | tsc --noEmit anterior (seção 51) | Executado anteriormente, aprovado |
| Build frontend/backend | Vite + esbuild em C:\Temp (seção 51) | Executado anteriormente, aprovado |
| Contagem de handlers | 21 arquivos, 127 router.* | Conferida estaticamente |
| Contratos de handlers | Seções 90–99 | 127/127 descritos por leitura estática |
| Middleware e sessão real | server.ts/auth.ts | Somente leitura estática |
| Rotas HTTP | Nenhuma chamada de handler | Não testado |
| PostgreSQL/transações/locks | Código e helpers | Não testado em DB descartável |
| Upload/download/filesystem | Código | Não testado em storage isolado |
| SMTP e integrações externas | Configuração/helper | Nenhum envio real; não testado |
| Browser/E2E | e2e_test.js inseguro/obsoleto | Não executado |
| Backup/restore/wipe | Código | Não executado por serem operações destrutivas |

### 101.3 Arquitetura mínima para habilitar testes funcionais isolados

1. Separar createApp(dependencies) de startServer(); exportar app sem abrir listener no import. A função de produção só deve chamar listen no entrypoint.
2. Injetar db, pool, sessionStore, clock, storage, mailer e logger. Handlers não devem importar singleton global diretamente.
3. Exigir TEST_DATABASE_URL com allowlist estrita: hostname local/efêmero, database name contendo sufixo _test e flag explícita NAUTILUS_TEST_MODE=true. Se qualquer condição falhar, abortar antes de criar pool.
4. Criar PostgreSQL efêmero por execução, com schema/migrations versionados, usuário sem acesso a produção e teardown automático; não apontar para POSTGRES_DB do projeto.
5. Usar Supertest ou cliente equivalente para requests; sessões em MemoryStore ou tabela exclusiva do banco descartável; fixtures sintéticas e IDs determinísticos.
6. Usar diretório temporário exclusivo para uploads; mock de SMTP/WhatsApp e de integrações externas; congelar relógio para datas e vencimentos.
7. Testar cada grupo de handlers com perfil autorizado, não autorizado, owner, não-owner, admin, estado inválido, payload inválido, duplicidade e falha de dependência.
8. Testar concorrência real em numeração, baixa, aceite, renovação, remessa, arquivo final, recibo e conclusão, com duas conexões e asserts de invariantes.
9. Testar backup/restore/wipe somente em banco efêmero criado pela própria suíte, com snapshot e verificação de bytes em storage temporário.
10. Guardar relatório JUnit/JSON, logs redigidos, versão do schema e hash do build; a suíte deve falhar se detectar host/database fora da allowlist.

### 101.4 Matriz mínima de cenários por domínio

| Domínio | Cenários funcionais isolados obrigatórios |
|---|---|
| Auth/usuários | Login válido/inválido/inativo, rate limit distribuído, sessão, logout, reset one-time, papéis e permissões |
| Cadastros | Duplicidade concorrente, CPF/CNPJ inválido, PUT parcial, soft delete e isolamento por módulo |
| Compromissos/biblioteca | Owner/recipient ACL, upload inválido, arquivo órfão, auditoria/outbox, download transversal |
| Financeiro | Baixa concorrente, estorno, conta cancelada, saldo, recibo único, destinatário, idempotência e GET sem escrita |
| Propostas/renovações | Numeração concorrente, aceite duplicado, proposta aprovada imutável, uma renovação filha |
| Protocolos | Resposta/reenvio idempotente, ciclo, comprovante associado, arquivo final único, e-mail outbox |
| OS/documentos | Atribuição por item, agenda válida, revisão antes de aprovação, transições, final-review, cancelamento |
| Entregas | Responsável, início concorrente, remessa parcial/final, comprovante, reabertura suplementar e conclusão |
| Embarcações | Bloqueios de conclusão, ledger como fonte, nenhuma conclusão por POST CRUD |
| Admin/storage | Backup completo, restore com checksum, wipe com rollback de filesystem, permissões e auditoria |

**Critério para liberar a execução:** o ambiente precisa demonstrar isolamento antes de qualquer conexão. Sem database name de teste, storage temporário e mailer fake, nenhum teste de rota que execute escrita será iniciado.

**Limites desta etapa:** foi executada a suíte unitária existente; a arquitetura de testes funcionais foi especificada, mas não implementada porque exigiria alteração de código/configuração e criação de infraestrutura de teste, fora da restrição vigente de não alterar código-fonte nem dados operacionais.

### 101.5 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 101 seções, 101 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova.


## 102. Reconciliação definitiva do perímetro HTTP — 21 mounts globais × guards locais

Esta etapa cruzou novamente o bootstrap server.ts com os 21 subrouters. A conclusão essencial é que a autorização efetiva resulta da composição mount global + middleware local + regra de recurso; ler somente o router e registrar “sessão” como único guard produz conclusões incorretas.

### 102.1 Matriz dos 21 mounts

| Prefixo | Guard aplicado no app.use | Observação de perímetro |
|---|---|---|
| /api/auth | Nenhum guard global | Login/logout/me aplicam guards locais conforme handler |
| /api/users | requireModuleAccess(settings) | settings é admin-only no catálogo atual; ramo de diretório não-admin do GET não é alcançável |
| /api/clients | requireAnyModuleAccess(registrations, vessels, proposals, renewals) | Qualquer um desses módulos libera a coleção completa; não há carteira/owner no mount |
| /api/vessels | requireAnyModuleAccess(vessels, registrations, proposals, renewals) | Usuários comerciais/registro também recebem DTO com campos financeiros; não exige financial |
| /api/proposals | requireProposalArea | Rota decide proposals ou renewals conforme path; não substitui ACL por proposta |
| /api/tasks | requireModuleAccess(tasks) | Agenda e tasks legadas ficam acessíveis a todo perfil com módulo tasks, sem ACL por funcionário |
| /api/finance | requireModuleAccess(financial) | GETs financeiros têm gate global; ausência identificada é ACL por embarcação/conta, não gate de módulo |
| /api/protocols | requireModuleAccess(protocols) | Leitura protegida por módulo, mas sem ACL por OS/participação |
| /api/critical-pendings | requireModuleAccess(commitments) | Consulta global para usuários do módulo commitments |
| /api/settings | requireModuleAccess(settings) | Módulo admin-only; operações mutáveis ainda exigem role admin local |
| /api/upload | Nenhum guard de módulo | Upload/download genérico exigem somente sessão; sem owner/ACL de recurso |
| /api/service-orders | requireModuleAccess(service-orders) | Guards locais ainda precisam filtrar item, agenda, documento, relatório e entrega por atribuição |
| /api/receivables | requireModuleAccess(financial) | Gate de módulo global; sem ACL por OS/cliente/conta |
| /api/payables | requireModuleAccess(financial) | Gate de módulo global; GET summary pode persistir status |
| /api/commitments | requireModuleAccess(commitments) | Coleção global dentro do módulo; sem ACL por responsável/destinatário |
| /api/certifiers | requireModuleAccess(registrations) | Gate de módulo global |
| /api/services | requireAnyModuleAccess(registrations, proposals) | Catálogo compartilhado entre registro e comercial |
| /api/document-library | requireModuleAccess(documents) | Gate de módulo global; owner/compartilhamento ainda não aplicado em todas as rotas |
| /api/dashboard | Nenhum guard de módulo no mount | GET summary implementa gates por módulo no DTO e deve preservar escopo por relação |
| /api/search | Nenhum guard de módulo no mount | Handler aplica gates por tipo de entidade, mas falta escopo por recurso |
| /api/branding | Nenhum guard de módulo no mount | GET logo exige requireAuth local |

### 102.2 Correções semânticas aplicadas ao documento

- Financeiro: as leituras não são acessíveis a qualquer usuário autenticado; o mount exige módulo financial. O problema é ausência de ACL por embarcação/OS/conta dentro do módulo. Seções 92 e 95 e histórico foram corrigidos.
- Recebíveis/pagáveis: mount financial é obrigatório; não há ACL por cliente/OS e GET de pagáveis permanece mutável. Seção 95 corrigida.
- Embarcações: o mount exige ao menos vessels, registrations, proposals ou renewals; não exige financial. Assim, campos financeiros podem chegar a perfis sem módulo financeiro. Seção 99 corrigida.
- Tarefas/agenda: o mount exige tasks; employeeId continua filtro livre, sem autorização por funcionário. Seção 99 corrigida.
- Settings/users: o mount settings é admin-only; o ramo GET users para não-admin existe no router, mas é inalcançável com o catálogo atual. Seções 90 e 98 corrigidas.
- Services: GET é compartilhado entre registrations/proposals pelo mount, não é público a qualquer usuário autenticado. Seção 69 corrigida.
- Protocols/proposals/critical-pendings/commitments: guards globais exigem seus módulos; os riscos documentados são de ACL por recurso e escopo, não ausência do gate de módulo.
- Upload genérico, dashboard, search e branding não têm gate de módulo global; cada um depende de autenticação e/ou gates internos do handler.

### 102.3 Regra de avaliação de autorização para a reconstrução

1. Registrar sempre o guard efetivo composto: mount, router.use, middleware do handler e regra de owner/atribuição.
2. Distinguir 401 (sem sessão), 403 (sem módulo/permissão), 404 (recurso não encontrado ou ocultado por ACL) e acesso autorizado a recurso próprio.
3. Acesso ao módulo não implica acesso a todas as entidades/linhas daquele módulo; aplicar row-level authorization a OS, documentos, contas, propostas, protocolos, tarefas e arquivos.
4. Não enviar campos de módulo restrito em DTO compartilhado por módulos diferentes; particularmente campos financeiros em vessels.
5. Testar cada mount com usuário sem módulo, com módulo sem permissão, com recurso próprio, recurso de terceiro e admin.
6. Manter o backend como autoridade; gates de componente/Sidebar são UX e não controle de segurança.

**Pendências ampliadas:** PEND-062/PEND-065/PEND-091/PEND-106/PEND-157/PEND-166/PEND-168/PEND-177/PEND-182.

**Evidências:** server.ts linhas 1–85; src/server/auth.ts; src/server/permissions.ts; src/access-control.ts; 21 arquivos em src/server/routes.

**Limites:** leitura estática do bootstrap e guards; nenhum usuário foi autenticado e nenhum endpoint foi executado. A matriz descreve o código no commit/diretório inspecionado, não políticas de proxy externas ou produção remota.

### 102.4 Verificação estrutural desta etapa

O verificador foi atualizado e executado: 102 seções, 102 entradas no sumário, 196 pendências únicas, nenhuma seção/pendência ausente e 48 tabelas físicas. PEND-001 a PEND-012 são duplicações históricas intencionais. Não foi criada pendência nova.


## 103. Rastreabilidade frontend → API — consumidores reais, rotas sem uso e divergências residuais

Esta etapa retomou o cruzamento iniciado nas seções 27, 37 e 79–87, agora com o inventário completo dos 127 handlers como referência. Foram pesquisadas chamadas `fetch('/api/...')`, templates de URL, métodos HTTP e callbacks em `src/**/*.ts` e `src/**/*.tsx`, e comparadas com as declarações `router.get/post/put/patch/delete` em `src/server/routes/*.ts`. O resultado é estático: comprova referências no código, não sucesso em runtime.

### 103.1 Mapa dos consumidores principais

| Área/tela | Consumidor frontend | Contratos utilizados | Observação de integração |
|---|---|---|---|
| Shell/App | `App.tsx` | auth/me, auth/logout, dashboard/summary, branding/logo, users, vessels, clients, proposals, tasks, finance, receivables, protocols, critical-pendings, settings, service-orders, search | Carga inicial condicionada por módulo; polling de OS e notificações; fetchData repete várias coleções ao trocar de aba |
| Cadastros | `RegistrationsView`, `VesselsList`, `VesselDetailModal` | clients, certifiers, services, vessels, upload | As telas usam coleções raiz; endpoints /list não são aproveitados |
| Comercial | `ProposalsList`, `RenewalsView` | services, clients, proposals, acceptance, accept, send-email, deliveries, renewals/due, renewal, renewals/:id/base-date | Aceite e envio têm callbacks no App; WhatsApp é compartilhamento externo/manual, não integração de entrega |
| OS | `ServiceOrdersView`, `ServiceOrderDetailView`, `App.tsx` | service-orders raiz/detalhe, notifications, item update/schedule/comments, vistoria, document versions/review/approve, final-review, delivery/start, delivery/dispatches, complete, cancel, upload | O polling principal usa GET raiz a cada 10 s; detalhe é carregado separadamente; três callbacks antigos continuam conectados a rotas 410 |
| Protocolos | `ProtocolsView`, `ProtocolSlipModal` | protocols raiz, service-orders/:id, create, email-recipient, send-email, confirm-dispatch, responses, final-documents, supplemental, resend | Os caminhos de resposta, remessa e arquivos finais conferem com as declarações atuais; criação de arquivos finais em lote é sequencial |
| Financeiro | `FinancialView`, `PaymentReceiptModal` | payables, categories, suppliers, payments, cancel, receivables/:id, upload, finance/:id/send-receipt-email | Listas são paginadas localmente; recibo PDF é montado no cliente e o envio usa rota de e-mail |
| Biblioteca | `GlobalDocumentSearch` | overview, folders, upload, content, trash, restore, delete | Os endpoints correspondem ao backend; permanecem as lacunas de owner/ACL registradas na seção 91 |
| Agenda | `MyTasks` e `App.tsx` | tasks/agenda, tasks CRUD | O filtro employeeId é dado de consulta, não autorização por funcionário |
| Equipe/admin | `TeamView`, `SettingsView`, modais de perfil | users, reset-password, settings/email/signature/logo, SMTP test, backup/restore/wipe | A alteração de papel exibida em TeamView continua sendo estado local; gestão persistente fica no fluxo administrativo já descrito na seção 79 |

### 103.2 Chamadas obsoletas confirmadas na interface

- `App.tsx` ainda expõe callbacks `handleOsSubmitExternal`, `handleOsExternalResponse` e `handleOsDeliver`, que chamam respectivamente `POST /api/service-orders/:id/submit-external`, `POST /api/service-orders/:id/external-response` e `POST /api/service-orders/:id/deliver`.
- As três declarações do backend respondem 410 Gone. A operação atual de submissão, resposta externa e preservação de documentos finais pertence ao fluxo de Protocolos & Entregas.
- Os callbacks antigos são passados como props para `ServiceOrderDetailView`; portanto, não são apenas funções órfãs: os controles correspondentes continuam alcançáveis na interface e podem apresentar erro previsível ao usuário.
- O achado está coberto por PEND-101. A correção futura deve remover controles, props, callbacks e tipos legados em conjunto, preservando o fluxo atual de protocolos; não reativar os handlers antigos.

### 103.3 Rotas declaradas sem consumidor identificado em src

A busca textual recursiva em `src/**/*.ts(x)` não encontrou consumidores para os seguintes grupos. Isso significa “sem referência frontend identificada neste código-fonte”, não prova de que nenhum cliente externo ou integração privada os utilize.

| Grupo de rota | Declarações sem referência frontend encontrada | Implicação |
|---|---|---|
| Coleções paginadas | `GET /api/clients/list`, `GET /api/vessels/list`, `GET /api/proposals/list`, `GET /api/protocols/list`, `GET /api/receivables/list`, `GET /api/payables/list` | As telas atuais continuam carregando coleções raiz e aplicando paginação/filtros no cliente; verificar contratos antes de adotar os endpoints paginados |
| OS | `GET /api/service-orders/pending-actions`, `GET /api/service-orders/deliveries/mine` | Endpoints sem consumidor identificado; confirmar se são capacidades planejadas, legado ou integração externa |
| Financeiro | `GET /api/finance/status/:id`, `GET /api/finance/export/csv` | Status e exportação não têm ação frontend identificada na busca atual |
| Recibo persistido | `POST /api/receivables/payments/:id/receipt` | A UI gera o PDF localmente e não chama a emissão persistida; a tabela `receipts` não é garantida pelo fluxo de recibo visível. Reforça PEND-196 |
| Listagem paginada de OS | `GET /api/service-orders/list` | O consumidor principal usa a coleção raiz; PEND-192 já registra custo do polling e divergência de escopo entre raiz e /list |

Antes de remover qualquer rota, a reconstrução deve confirmar consumidores externos, automações, integrações e uso administrativo. Rotas não referenciadas não devem ser apagadas apenas por busca textual.

### 103.4 Divergências e riscos de integração confirmados

1. **Contrato UI/HTTP versus estado de negócio:** os três callbacks 410 permanecem conectados à UI; PEND-101.
2. **Paginação não integrada:** a interface usa endpoints raiz em clientes, embarcações, propostas, protocolos, recebíveis, pagáveis e OS, apesar de existirem endpoints /list em parte desses módulos. Isso aumenta payload e transfere paginação para o navegador; em OS, o efeito é agravado por polling de 10 segundos e está coberto por PEND-192.
3. **Recibo persistido separado do recibo apresentado:** `PaymentReceiptModal` gera o PDF no browser e chama somente `POST /api/finance/:id/send-receipt-email` para e-mail. O endpoint `POST /api/receivables/payments/:id/receipt` não possui consumidor identificado em src. A emissão visual/compartilhamento não prova que exista linha em `receipts`; PEND-196.
4. **Fluxo de entrega não atômico:** `ServiceOrderDetailView` faz upload genérico, inicia a entrega e registra a remessa em requests separados. Se a segunda ou terceira chamada falhar, o estado pode ficar parcial ou o arquivo órfão; já coberto por PEND-189.
5. **Protocolos com múltiplos arquivos:** `ProtocolsView` faz upload e POST de cada documento final sequencialmente. Falha intermediária pode deixar apenas parte do lote persistida; retomada/compensação precisa ser idempotente; PEND-193/PEND-194.
6. **Falha de carregamento silenciosa em algumas telas:** existem chamadas que convertem erro em lista vazia ou ignoram a resposta sem feedback consistente; a reconstrução deve padronizar estados loading/empty/error e distinguir “sem dados” de “falha de API”.
7. **Autorização duplicada no frontend:** App condiciona parte das chamadas por módulo e a Sidebar oculta telas, mas isso é somente UX. O backend continua responsável por mount, permission e ACL por recurso, conforme seção 102.

### 103.5 Contratos a preservar na reconstrução

- Definir OpenAPI como fonte única de verdade para método, path, parâmetros, payload, resposta, códigos de erro, paginação e idempotência.
- Gerar cliente tipado para frontend; proibir strings de endpoint dispersas e callbacks com payload `any` em operações críticas.
- Separar comandos de consulta: GET não deve persistir estado, enviar e-mail ou disparar efeitos externos.
- Padronizar listas com cursor/paginação, filtros no servidor, ordenação determinística e DTO limitado ao escopo autorizado.
- Modelar upload como staged upload com owner/resource, checksum, MIME validado, expiração e vínculo transacional ou compensação.
- Definir outbox/idempotency key para e-mail, aceite, resposta externa, remessa e emissão de recibo.
- Manter os fluxos de protocolos e entrega como máquinas de estado únicas; não permitir duas interfaces concorrentes para o mesmo passo de negócio.
- Criar testes de contrato que comparem rotas declaradas, cliente gerado e consumidores; uma rota removida deve falhar no build/teste quando ainda houver referência.

**Pendências ampliadas:** PEND-101/PEND-189/PEND-192/PEND-193/PEND-194/PEND-196; sem criação de novo ID.

**Evidências:** `src/App.tsx`; `src/components/ProposalsList.tsx`; `RenewalsView.tsx`; `ServiceOrdersView.tsx`; `ServiceOrderDetailView.tsx`; `ProtocolsView.tsx`; `ProtocolSlipModal.tsx`; `FinancialView.tsx`; `PaymentReceiptModal.tsx`; `GlobalDocumentSearch.tsx`; `MyTasks.tsx`; declarações em `src/server/routes/*.ts`.

**Limites:** busca textual e leitura estática dos consumidores e declarações; não foram executadas chamadas HTTP, browser, autenticação, upload, e-mail, emissão de recibo nem operações financeiras. A ausência de referência foi avaliada somente no diretório `src`, não em consumidores externos.

### 103.6 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 103 seções no corpo; 103 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 104. Reconciliação de máquinas de estado — OS, protocolos, entregas, propostas e tipagem

Esta etapa comparou os tipos TypeScript, defaults/comentários Drizzle, helpers puros de workflow, serializadores e consumidores de interface. O objetivo foi distinguir estados canônicos realmente escritos pelos handlers de valores históricos ainda aceitos pela UI. As colunas de status são `text` sem CHECK constraint física, portanto as unions TypeScript não impedem valores inválidos vindos de requests, importações ou SQL.

### 104.1 Máquina de estado da OS — vocabulário e stepper

O tipo `OsStatus` em `src/types/index.ts` declara 13 estados: aguardando_agendamento, visita_agendada, vistoria_em_execucao, documentacao_em_elaboracao, revisao_interna, aguardando_envio_externo, em_analise_externa, exigencia_externa, aprovado_externamente, aguardando_entrega, validacao_final, concluida e cancelada.

- `OS_STATUS_LABELS` em `src/server/serializers.ts` contém os mesmos 13 estados; o serializer preserva o status bruto e calcula statusLabel.
- `OsWorkflowStepper.tsx` distribui os estados ativos em seis etapas e inclui validacao_final/concluida na etapa final.
- **Estado terminal cancelada não pertence a nenhuma etapa do stepper.** O algoritmo inicializa currentStepIdx=0 e, sem correspondência, renderiza “1. Agendamento” como etapa atual de uma OS cancelada. A tela de lista conhece cancelada, mas o detalhe não representa visualmente o encerramento cancelado.
- `service_orders.status` é TEXT com default aguardando_agendamento. O comentário Drizzle enumera os estados, mas omite validacao_final, embora o tipo, serializer, helper e handlers utilizem esse estado.
- `delivery-workflow.ts` só promove/rebaixa OS entre aguardando_entrega e validacao_final quando a OS já está em um desses dois estados; não é uma máquina geral de transição. O encerramento definitivo continua sendo comando administrativo separado.

### 104.2 Máquina de estado de documentos e análise externa

- `documents.status` é TEXT, default em_elaboracao; o comentário Drizzle lista em_elaboracao, em_revisao, aguardando_envio, em_analise_externa, exigencia e aprovado.
- `Document.status`, `DocumentVersion.situacaoRevisao` e `DocumentVersion.situacaoAprovacao` são tipados como string, sem unions canônicas. Isso permite que estados arbitrários passem pela fronteira TypeScript.
- O helper `getOsReadinessBlockers` exige versão mais recente com situacaoRevisao=revisado e situacaoAprovacao=aprovado; para documento aplicável à análise externa, também exige status=aprovado e arquivo final preservado.
- O fluxo de protocolos grava estados de documento em_analise_externa, exigencia ou aprovado; a aprovação externa é derivada dos resultados das versões/remessas, não de um status livre informado pelo cliente.
- A UI filtra versões elegíveis usando strings literais e faz parte das validações no browser; a validação autoritativa permanece nos handlers.

### 104.3 Máquina de estado de protocolos — legado versus canônico

- `Protocol.status` declara os estados atuais (rascunho, aguardando_analise, exigencia_recebida, correcao_em_elaboracao, correcao_enviada, aprovado e cancelado) e ainda inclui valores legados.
- `deriveProtocolStatus` retorna somente aguardando_analise, exigencia_recebida ou aprovado; considera aprovado e aprovado_com_observacoes como resultados externos positivos e exigencia como resultado de correção.
- O handler POST de criação grava explicitamente rascunho; confirm-dispatch grava aguardando_analise; responses grava exigencia_recebida ou o resultado derivado; aprovação externa avança a OS para aguardando_entrega.
- **Divergência de representação legada:** o default de `protocols.status` no schema é `em_trânsito` (underscore), enquanto a union TypeScript e o label legado da UI usam `em-trânsito` (hífen). O fluxo atual de criação não aciona o default porque grava rascunho explicitamente, mas a importação de backup/seed repassa `p.status` sem normalização. Um registro legado com o valor do default pode não casar com a union nem com o label da UI.
- O tipo Protocol ainda aceita estados legados (`protocolado`, `exigencia`, `concluido`) junto dos canônicos; a UI mantém labels “Legado”. Falta uma camada explícita de normalização/migração que impeça escrita nova desses estados antigos.
- A tabela de protocolo e tabelas auxiliares usam TEXT sem CHECK; a segurança depende de validação de handler e workflow.

### 104.4 Entrega e encerramento — invariantes observados

O helper `getOsReadinessBlockers` consolida pré-condições de conclusão:

1. A OS deve possuir ao menos um serviço e todos os itens devem estar em concluido.
2. Cada documento deve ter versão mais recente revisada e aprovada tecnicamente.
3. Documento aplicável à análise externa deve estar aprovado externamente e ter arquivo final aprovado preservado.
4. Deve existir registro de entrega e todos os arquivos finais aprovados devem constar em remessas; exige remessa final com status entregue e comprovante.
5. Recebíveis ativos relacionados à OS/proposta devem ter saldo agregado até R$ 0,009.
6. Sem bloqueadores, a OS em aguardando_entrega/validacao_final pode ir para validacao_final; a conclusão efetiva continua dependente de revisão administrativa/handler de complete.
7. A embarcação só é marcada concluida quando todas as OS vinculadas estão concluídas ou canceladas e o saldo dos recebíveis ativos está zerado.

Observações de contrato:
- `isDeliveryActionPending` considera pendentes somente pendente, em_entrega e aguardando_complemento; pronta_validacao/concluida/cancelada não geram ação do entregador. Isso é coerente com a intenção de não atribuir trabalho após envio à validação, mas deve ser representado em um enum compartilhado.
- `Delivery.status` termina com `| string`, tornando a union efetivamente aberta; a compilação não protege contra valores desconhecidos.
- O helper seleciona `deliveryRows[0]` sem impor unicidade de OS na leitura apresentada. Se o domínio permitir múltiplas entregas por OS, a regra de prontidão precisa definir qual entrega agrega remessas e arquivos; se não permitir, a unicidade deve existir no banco.
- A validação de saldo é baseada no ledger de payments e ignora recebíveis cancelados. Esse cálculo é coerente com o helper de saldo, mas deve ser uma regra única compartilhada por baixa, estorno e encerramento.

### 104.5 Inconsistências de estado na UI e no contrato

| Achado | Evidência estática | Efeito |
|---|---|---|
| OS cancelada exibida como etapa de agendamento | `OsWorkflowStepper` não inclui cancelada em nenhuma etapa e o índice padrão é zero | Estado terminal representado como início do fluxo |
| OS concluída contada como ativa na visão de equipe | `TeamView` exclui finalizada, entregue e cancelada, mas o estado canônico terminal é concluida | Contagem de carga de trabalho pode incluir OS encerrada |
| Estados legados e atuais misturados em Protocol | Union Protocol aceita legado e canônico; helper deriva somente canônico; schema default usa `em_trânsito`, type usa `em-trânsito` | Importação/seed pode introduzir valor que não casa com type/label |
| Comentário Drizzle incompleto para OS | Comentário de service_orders omite validacao_final | Documentação do schema contradiz tipo e código |
| Estados de documentos e entregas sem enum estrito | `Document.status`, revisão/aprovação como string; `Delivery.status` aceita string | Falhas de digitação e estados arbitrários não são bloqueados em compile time |
| Status faturado apenas no comentário de proposta | Schema comenta faturado, mas ProposalStatus não o declara e não foi encontrada escrita/uso do literal no src | Resíduo documental sem contrato funcional comprovado |

### 104.6 Contrato TO-BE para estados

- Definir enums TypeScript únicos por agregado: ProposalStatus, ServiceOrderStatus, ServiceItemStatus, DocumentStatus, DocumentReviewStatus, DocumentApprovalStatus, ProtocolStatus, ProtocolResponseResult, DeliveryStatus e DispatchStatus.
- Aplicar validação runtime (Zod ou equivalente) em todo comando de transição; rejeitar status desconhecido com 400 e transição inválida com 409.
- Criar matriz de transições permitidas com estado de origem, comando, pré-condições, estado destino, evento de auditoria, notificação/outbox e compensação.
- Persistir estados como códigos estáveis sem acento/espaço/hífen e traduzir apenas no serializer/UI. Fazer migração explícita e idempotente dos valores legados; não normalizar silenciosamente em leitura.
- Adicionar CHECK constraints ou enums PostgreSQL depois de inventário e saneamento de valores existentes; a ausência atual de CHECKs permite drift.
- Tornar única a relação OS→entrega se o domínio exigir uma única entrega agregadora; caso aceite várias, definir agregação determinística por ciclo e status.
- Incluir estados terminais em todas as visualizações e contadores; cancelada precisa de etapa terminal própria, e TeamView deve excluir concluida/cancelada conforme o contrato canônico.
- Criar testes unitários de tabela de transições e testes de integração concorrentes para aceite, protocolo, reabertura suplementar, remessa, validação final e conclusão.

**Pendências ampliadas:** PEND-085/PEND-086/PEND-182/PEND-189; sem criação de novo ID.

**Evidências:** `src/types/index.ts`; `src/db/schema.ts`; `src/server/protocol-workflow.ts`; `src/server/delivery-workflow.ts`; `src/server/serializers.ts`; `src/server/routes/protocols.ts`; `src/server/routes/service-orders.ts`; `src/components/OsWorkflowStepper.tsx`; `src/components/TeamView.tsx`; `src/components/ProtocolsView.tsx`; `src/db/seed.ts`.

**Limites:** comparação estática de unions, defaults, comentários, helpers, serializers e consumidores. Não foram consultados registros reais para medir incidência de valores legados; não foram executadas migrações, seed, transições ou chamadas HTTP. A unicidade de entrega por OS precisa ser confirmada no catálogo físico/índices antes de qualquer decisão de schema.

### 104.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 104 seções no corpo; 104 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 105. Reconciliação financeira transversal — recebíveis, pagáveis, ledger, aceite e encerramento de embarcação

Esta etapa comparou `financial-balance.ts`, rotas finance/payables/receivables/proposals/vessels/service-orders, schema e helpers de readiness. O achado central é que recebíveis e contas a pagar não usam a mesma fonte de verdade nem a mesma disciplina transacional; além disso, o ledger genérico ainda consegue alterar lançamentos vinculados a contas a pagar.

### 105.1 Fontes de verdade financeiras observadas

| Domínio | Fonte usada no cálculo | Escritas correlatas | Consistência |
|---|---|---|---|
| Recebíveis | `payments` ativos; `paidAmount` ignora payment com ativo=false | `financial_entries` + `payments` na mesma transação; recalcReceivable atualiza status | Rota especializada usa advisory lock por recebível, valida saldo e executa transação |
| Contas a pagar | Soma de `financial_entries.valor` por contaPagarId | POST de baixa insere financial_entries; summary recalcula accounts_payable.status | Sem transação/lock na baixa; GET altera status; soma não filtra estorno |
| Totais da embarcação | Colunas agregadas `vessels.valor_total` e `valor_recebido` | Aceite de proposta e baixa de recebível atualizam SQL agregado; CRUD de embarcação aceita edição direta | Há caminhos derivados e caminhos de edição manual concorrentes |
| Readiness da OS | Recebíveis ativos ligados por osId OU propostaId, pagamentos ativos e blockers de serviço/documento/entrega | `getOsReadinessBlockers` e `reconcileOsReadiness` | Helper compartilhado para OS; não resolve sozinho o vínculo financeiro por embarcação em proposta multi-embarcação |

### 105.2 Recebíveis — fluxo especializado e proteção parcial

- `POST /api/receivables/:id/payments` adquire `pg_advisory_xact_lock(hashtext(id))`, relê a conta e os pagamentos dentro da transação, impede que a soma ativa ultrapasse o valor original + epsilon, cria `financial_entries` e `payments` na mesma transação, recalcula status, atualiza `vessels.valor_recebido` e chama `reconcileOsReadiness`.
- `financial-balance.ts` define uma regra compartilhada: payment é ativo quando `ativo !== false`; saldo é max(0, original − pagamentos ativos); status é pendente/parcial/pago.
- O CRUD genérico de `/api/finance` bloqueia criação com contaReceberId e bloqueia edição de valor/tipo/natureza/isStorno e exclusão de um financial_entry vinculado a recebível. Isso protege a sincronização com `payments`, embora outros metadados ainda possam ser editados.
- A emissão persistida de recibo continua separada e sem consumidor frontend identificado, conforme PEND-196; não é equivalente à geração de PDF local.
- A rota especializada de baixa não foi executada; a conclusão acima decorre de inspeção do código, não de teste de concorrência em PostgreSQL.

### 105.3 Contas a pagar — divergências de ledger e estado

1. **Baixa sem atomicidade/lock:** `POST /api/payables/:id/payments` chama summary, valida o saldo retornado e depois insere financial_entries fora de transação. Duas requisições concorrentes podem ler o mesmo saldo e ambas inserir baixa, ultrapassando o valor original.
2. **GET com escrita:** `GET /` e `GET /list` chamam summary; summary atualiza `accounts_payable.status` quando o valor calculado diverge. A consulta pode alterar estado persistido e produzir escrita concorrente com baixa/cancelamento.
3. **Cancelamento reaberto pelo cálculo:** summary prioriza pago/parcial antes de verificar status cancelado. Uma conta cancelada com qualquer baixa pode voltar a parcial/pago na leitura. A rota de baixa não rejeita explicitamente status cancelado; se houver saldo, pode aceitar nova baixa.
4. **CRUD financeiro genérico contorna o domínio de pagáveis:** `POST /api/finance` aceita contaPagarId e cria financial_entries sem passar pelo handler de payables. `PUT /api/finance/:id` e `DELETE /api/finance/:id` protegem apenas contaReceberId; não bloqueiam lançamento com contaPagarId. Logo, um lançamento de baixa de conta a pagar pode ser alterado ou removido pelo CRUD genérico, sem validação de saldo, lock ou trilha específica de cancelamento.
5. **Estorno não é excluído do cálculo:** summary soma todos os `financial_entries.valor` ligados à conta, sem filtrar `isStorno` nem `originalPaymentId`. O CRUD genérico grava o valor informado sem normalização do sinal. Se um estorno for lançado como valor positivo marcado isStorno, a soma aumenta o pago em vez de reverter o lançamento original.
6. **Cancelamento sem trilha completa:** `POST /:id/cancel` grava status cancelado, mas não persiste motivo/autoria no registro de conta nem impede a recomputação posterior do status. PEND-152 já cobre concorrência/cancelamento e deve incluir estes caminhos de bypass.

### 105.4 Aceite de proposta — vínculo entre proposta, recebível e múltiplas embarcações

- O handler `POST /api/proposals/:id/accept` executa em uma transação: marca proposta aprovada, insere aceite, cria uma única conta a receber por proposta (índice UNIQUE em accounts_receivable.propostaId), registra pagamento opcional e cria uma OS para cada embarcação em `embarcacoesIds`.
- A conta a receber é criada com `embarcacaoId: prop.embarcacaoId`; depois é associada somente à primeira OS criada. A atualização agregada de `vessels.valor_total` e `valor_recebido` também é feita somente para `prop.embarcacaoId`.
- Em proposta com várias embarcações, o mesmo recebível é encontrado no readiness de cada OS porque `getOsReadinessBlockers` consulta por osId OU propostaId. Porém `reconcileVesselCompletion` consulta recebíveis apenas por embarcacaoId. Assim, a embarcação primária enxerga o saldo da proposta e as demais podem não enxergar o mesmo saldo ao fechar; o modelo atual não define rateio ou vínculo financeiro de contrato multi-embarcação.
- A reconstrução deve escolher explicitamente uma regra: recebível de contrato compartilhado associado a todas as embarcações via tabela de alocação, ou contas a receber rateadas por embarcação/OS. Não duplicar o valor total em cada embarcação sem regra de rateio, pois isso duplicaria receita.
- O handler usa `onConflictDoNothing` ao inserir accounts_receivable; se a linha já existir e não for retornada, o bloco de pagamento opcional não executa, mas o código segue para criar OS. Em concorrência de aceite, a checagem prévia de prop.osId e a criação das OS não estão serializadas por lock; permanece o risco de OS duplicada e de aceite sem pagamento correspondente, já tratado nas pendências de idempotência do aceite.

### 105.5 Encerramento de embarcação — três caminhos não equivalentes

| Caminho | Pré-condições observadas | Efeito |
|---|---|---|
| POST /api/vessels | Recebe `status` do body e grava diretamente; não executa validação de conclusão | Pode criar embarcação já concluída sem OS, documentos, entrega ou recebíveis |
| PUT /api/vessels/:id com status concluida | Verifica OS ativas, última versão revisada/aprovada, aprovação externa quando aplicável e saldo de recebíveis; checagens e UPDATE não são uma transação única; não consulta approved_document_files nem remessa final | Caminho próprio, com pré-condições diferentes do helper de readiness |
| `reconcileVesselCompletion` | Todas as OS da embarcação em concluida/cancelada e saldo de recebíveis por embarcacaoId zerado | Atualiza status da embarcação; não verifica documentos/arquivos/remessas diretamente e não usa recebíveis ligados somente por propostaId |

- `POST /api/service-orders/:id/final-review` chama `reconcileVesselCompletion` dentro da transação depois de concluir a OS.
- `POST /api/service-orders/:id/complete` é um caminho separado: valida status validacao_final e blockers, mas atualiza OS fora de transação, não cria registro os_finalization_reviews e não chama reconcileVesselCompletion. A divergência já registrada na seção 97 permanece.
- Como OS cancelada é tratada como terminal pelo helper de embarcação, a política de negócio deve definir se documentos/entregas pendentes de uma OS cancelada bloqueiam ou não o fechamento da embarcação. O código atual não explicita essa decisão.
- A conclusão de embarcação deve ser um único comando transacional, com lock da embarcação e de OS/recebíveis relacionados, usando o mesmo conjunto de pré-condições e persistindo evento/auditoria.

### 105.6 Contrato financeiro e de encerramento recomendado

- Manter `payments` como fonte canônica do saldo de recebíveis; `financial_entries` deve ser ledger imutável/auditável, vinculado por FK e sem CRUD genérico de linhas já associadas a recebíveis ou pagáveis.
- Para contas a pagar, adotar ledger de pagamentos/estornos com estado explícito e saldo derivado; não somar linhas sem semântica de estorno. Baixa e cancelamento devem executar em transação com row lock/advisory lock e revalidar status/saldo no mesmo tx.
- GET deve ser estritamente read-only; reconciliação de status deve ser comando explícito, auditável e idempotente.
- Impedir baixa de conta cancelada e impedir que summary reverta cancelamento; persistir motivo, usuário, data e evento de cancelamento.
- Proibir criação de embarcação em status concluída; bloquear edição direta de valores derivados e recalcular agregados somente a partir do ledger.
- Modelar associação financeira multi-embarcação com alocação explícita, e fazer readiness/encerramento consultarem a mesma regra.
- Unificar `PUT /vessels/:id`, `reconcileVesselCompletion`, `/final-review` e qualquer rota legada em um único serviço de domínio transacional; a API deve retornar blockers estruturados.
- Adicionar testes de concorrência com duas conexões para baixa/cancelamento, aceite duplicado, proposta multi-embarcação, estorno, edição/exclusão genérica de pagamento e encerramento simultâneo.

**Pendências ampliadas:** PEND-064/PEND-065/PEND-120/PEND-123/PEND-151/PEND-152/PEND-182; sem criação de novo ID.

**Evidências:** `src/server/financial-balance.ts`; `src/server/delivery-workflow.ts`; `src/server/routes/finance.ts`; `payables.ts`; `receivables.ts`; `proposals.ts`; `vessels.ts`; `service-orders.ts`; `src/db/schema.ts`.

**Limites:** inspeção estática; nenhuma conta, pagamento, estorno, proposta, OS ou embarcação foi alterada. Nenhuma query de negócio foi executada, nenhum saldo real foi lido e nenhum teste concorrente/HTTP foi iniciado. A regra comercial para rateio de proposta multi-embarcação permanece decisão de domínio não documentada.

### 105.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 105 seções no corpo; 105 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 106. Proveniência e ciclo de vida de arquivos — uploads, versões, anexos, remessas, backup e limpeza

Esta etapa rastreou os pontos de gravação e leitura em `uploads.ts`, `document-library.ts`, `commitments.ts`, `proposals.ts`, `service-orders.ts`, `protocols.ts`, `settings.ts`, schema e `compose.yaml`. Nenhum conteúdo de arquivo de usuário foi aberto; a análise limitou-se a código, caminhos, metadados e contratos.

### 106.1 Topologia de armazenamento observada

| Fluxo | Diretório físico | Metadados | Limite/validação | Leitura |
|---|---|---|---|---|
| Upload genérico | `process.cwd()/uploads` | Sem tabela própria; retorna filename/URL ao cliente | 25 MB; allowlist de extensão | `GET /api/upload/files/:filename`, sessão obrigatória, sem ACL por recurso |
| Anexos de compromisso | `uploads/` | `commitment_attachments.nomeFisico`, url, MIME/tamanho, autor | PDF; 25 MB por arquivo; até 10 | Mesmo endpoint genérico de upload/download |
| Aceite de proposta | `uploads/acceptances` | `proposal_acceptances.documentoUrl/documentoNome` | 25 MB; extensão permitida | `GET /api/proposals/:id/acceptance-document/:file`, requireProposalAccess e comparação de basename |
| Biblioteca documental | `uploads/document-library` | `document_library_files`: owner, folder, original/stored name, MIME, size, uploadedBy, trash | 25 MB; allowlist de extensão | `GET /api/document-library/files/:id/content`, gate de módulo; owner não é aplicado na leitura |
| Versões de documento técnico | Caminho recebido do upload genérico | `document_versions.arquivoNomeFisico`, original, tamanho, MIME, autor | Handler aceita nome/URL do body sem validar objeto físico | Links para `/api/upload/files/:filename` |
| Anexos de resposta externa | Caminho/URL recebido do cliente | `protocol_attachments.arquivoUrl/arquivoNome` | Schema do objeto; sem resolver storage | Hidratação retorna metadados/URL |
| Arquivo final aprovado | Caminho/URL recebido do cliente | `approved_document_files.arquivoUrl/arquivoNome` | Documento deve pertencer à OS e estar aprovado; arquivo não é verificado | Dossiê e remessa usam URL armazenada |
| Comprovante de protocolo/entrega | URL recebido no body | `protocol_dispatches.comprovanteUrl`, `deliveries.comprovanteUrl`, `delivery_dispatches.comprovanteUrl` | Obrigatoriedade textual; sem validar arquivo, owner ou hash | Link é consumido em tela/relatório |

### 106.2 Autenticação de download não equivale a autorização por recurso

- `uploads.ts` exige requireAuth para upload e download e normaliza filename com path.basename, impedindo traversal básico. Porém não há registro de owner/resource no upload genérico; qualquer usuário autenticado que conheça o nome físico consegue acessar o arquivo.
- `commitments.ts` grava anexos na mesma pasta genérica e persiste o filename no compromisso, mas o endpoint de download não recebe compromissoId/attachmentId e não verifica se o arquivo pertence ao compromisso, ao usuário ou à embarcação autorizada.
- `document-library.ts` possui ownerUserId e folderId, mas overview/folder/content não filtram owner na leitura; a falha de ACL já está detalhada na seção 91. A lixeira e restore/delete definitivo são admin-only.
- `proposals.ts` verifica o ID da proposta e compara o filename com o documento de aceite registrado, mas requireProposalAccess é gate de módulo; não foi identificada ACL por participação/owner da proposta.
- O servidor não publica `uploads` por express.static; os downloads passam por rotas autenticadas. Isso reduz exposição anônima, mas não substitui ACL por recurso.

### 106.3 Validação e proveniência insuficientes

1. Os uploaders usam extensão do nome original como filtro; não foi identificada inspeção de magic bytes, validação real de MIME, checksum/hash, antivírus ou classificação de conteúdo.
2. Upload genérico não cria registro central com owner, recurso, finalidade, estado de staging, hash e retenção. O nome físico vira a única referência que circula no frontend e em outras tabelas.
3. `POST /api/service-orders/documents/:id/versions` recebe `arquivoNomeFisico/fileName` no body e persiste em document_versions sem verificar que o arquivo existe, que veio do upload autorizado ou que pertence à OS/documento. A rota incrementa versaoAtual antes de inserir document_versions e as operações subsequentes não estão na mesma transação.
4. `POST /api/protocols/:id/responses` grava URLs/nomes de anexos enviados no body; `confirm-dispatch`, `final-documents` e `final-documents/supplemental` também aceitam comprovante/arquivo por URL e metadados. O handler valida o vínculo do documento ao protocolo/OS, mas não resolve o URL para um objeto de storage controlado, nem verifica owner, hash ou existência física.
5. `POST /api/service-orders/:id/delivery/dispatches` verifica os IDs dos arquivos finais aprovados e seu vínculo documental com a OS, mas aceita `comprovanteUrl` como texto sem validar que o comprovante foi carregado no storage e pertence à remessa.
6. `proposal_acceptances.documentoUrl`, `protocol_attachments.arquivoUrl`, `approved_document_files.arquivoUrl` e comprovantes são referências textuais; não há FK para um registro único de objeto de storage.

### 106.4 Falhas de compensação entre filesystem e banco

| Operação | Ordem atual | Divergência possível |
|---|---|---|
| Upload da biblioteca | Multer grava bytes → INSERT document_library_files → INSERT audit | Se auditoria falhar após INSERT, catch remove bytes, mas não desfaz a linha de metadados |
| Exclusão definitiva da biblioteca | unlink físico → DELETE metadados → INSERT audit | Se DELETE falhar após unlink, metadado fica sem arquivo; se auditoria falhar, ação já foi aplicada e cliente recebe erro |
| Upload de compromisso | Multer grava vários PDFs → INSERT commitment_attachments | Falha do INSERT não executa cleanup dos arquivos enviados |
| Exclusão de anexo de compromisso | DELETE metadado → unlink com erro suprimido | Falha no unlink deixa bytes órfãos; DELETE do compromisso faz cascade nos metadados, sem remover bytes |
| Upload de aceite | Multer grava arquivo antes de iniciar transação de aceite | Rollback da transação comercial não remove arquivo em `uploads/acceptances` |
| Versão de documento | Incrementa documents.versaoAtual → INSERT document_versions → atualiza status/eventos | Falha após incremento pode deixar contador sem versão correspondente; filename não é validado contra storage |
| Upload genérico | Grava bytes e retorna URL, sem persistência de metadados | Não existe rotina confiável de localizar, expirar ou remover órfãos |
| Restore | TRUNCATE/reinsert de linhas em transação | Bytes não são exportados/restaurados; metadados podem apontar para arquivos ausentes no destino |
| Wipe | Remove bytes apenas de document-library antes da transação de TRUNCATE | Falha de transação pode deixar metadados sem bytes; diretório uploads raiz/acceptances permanece com arquivos órfãos |

### 106.5 Backup, restore, Docker e persistência

- `GET /api/settings/data/backup` exporta arrays de linhas das tabelas listadas em DATA_TABLES. Não empacota bytes de `uploads`, não calcula hash de arquivos e não inclui manifesto que associe metadado a objeto físico.
- `POST /api/settings/data/restore` restaura registros do JSON, respeitando ordem de tabelas, mas não restaura arquivos. O banco pode voltar com referências para arquivos inexistentes no host de destino.
- `POST /api/settings/data/wipe` limpa bytes somente da pasta document-library quando a tabela correspondente está no conjunto; uploads genéricos, compromissos, aceite, versões e comprovantes não são limpos.
- `compose.yaml` monta `./uploads:/app/uploads`, portanto o deploy Compose mantém os bytes em diretório bind-mounted do host; isso não é backup nem replicação. O backup de banco continua separado do volume de arquivos.
- O deploy usa caminho relativo ao projeto para o bind mount; mover o projeto, trocar cwd ou restaurar apenas o JSON pode romper referências físicas.
- Nenhum inventário de órfãos, job de retenção, reconciliação periódica banco↔filesystem ou política uniforme de exclusão foi identificado nos arquivos lidos.

### 106.6 Arquitetura TO-BE de storage

- Criar serviço único de Storage com interface `stage → validate → attach → commit → download → trash → purge`; nenhuma rota deve escrever path ou aceitar URL arbitrária diretamente.
- Persistir `storage_objects` com UUID imutável, backend/volume, key, ownerUserId, resourceType/resourceId, purpose, originalName, detectedMime, size, SHA-256, uploadedBy, status, createdAt, expiresAt, deletedAt e audit metadata.
- Gerar URLs internas por ID opaco, nunca por nome físico; download deve validar sessão, módulo, ACL do recurso pai, finalidade e estado do objeto.
- Validar extensão + MIME detectado + magic bytes; limitar tamanho e quantidade; normalizar nome de exibição; executar scanner antimalware quando disponível; rejeitar HTML/SVG ativo onde não houver necessidade explícita.
- Implementar staging com TTL e compensação: upload não anexado expira e é removido; falha de transação desfaz vínculo e limpa staging; falha de limpeza gera fila de reconciliação.
- Anexar arquivo e registro de domínio na mesma transação lógica, com outbox/retry para storage não transacional; usar checksum e idempotency key.
- Arquivos finais aprovados devem referenciar storageObjectId e documentVersionId, além de protocolo/OS; comprovantes de remessa também devem referenciar storageObjectId.
- Exclusão lógica primeiro; purge físico somente após retenção, confirmação de referências zero e auditoria. Exclusão de entidade pai deve executar política de retenção/transferência, não cascade silencioso de metadados sem bytes.
- Backup completo deve gerar manifesto com IDs, hashes, tamanhos e chaves de todos os objetos, empacotar/sincronizar os bytes e validar integridade antes do restore. Restore deve restaurar objetos para staging, verificar hashes e só então publicar metadados.
- Wipe deve separar limpeza lógica de dados e purge de arquivos, apresentar prévia/manifesto e ser transacional/reconciliável; nunca apagar bytes antes de garantir que o commit de metadados ocorreu.

**Pendências ampliadas:** PEND-067/PEND-128/PEND-178/PEND-189; sem criação de novo ID.

**Evidências:** `src/server/routes/uploads.ts`; `commitments.ts`; `document-library.ts`; `proposals.ts`; `service-orders.ts`; `protocols.ts`; `settings.ts`; `src/db/schema.ts`; `server.ts`; `compose.yaml`.

**Limites:** leitura estática de rotas, schema e configuração Docker. Nenhum nome/byte de arquivo de usuário foi enumerado ou aberto; nenhum upload, download, exclusão, backup, restore ou wipe foi executado. A existência de volume persistente foi inferida apenas da declaração Compose, não testada em runtime.

### 106.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 106 seções no corpo; 106 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 107. Segurança operacional e cadeia de deploy — autenticação, sessão, build, seeds e backups

Esta etapa leu `server.ts`, `src/server/routes/auth.ts`, `src/server/auth.ts`, `permissions.ts`, middleware financeiro, `Dockerfile`, `compose.yaml`, `.dockerignore`, `.gitignore`, `seed.ts`, `seed-permissions.ts`, `atualizar_vps.sh`, `DEPLOY.md` e `MANUAL_MIGRACAO_VPS.md`. O arquivo `.env` não foi aberto, copiado, impresso nem inspecionado. Nenhum comando de deploy, migration, seed, backup, restore ou wipe foi executado.

### 107.1 Autenticação, sessão e proteção contra abuso

- Senhas de login são verificadas com Argon2; requireAuth/requireRole/requirePermission consultam o usuário no banco e rejeitam usuário inexistente/inativo em cada request. Esse recheck reduz o tempo de validade de sessão de usuário desativado.
- Rate limit de login é um Map em memória por processo, chaveado por IP + e-mail normalizado: 8 tentativas em 15 minutos. Só incrementa para usuário inexistente ou senha incorreta; não é distribuído entre réplicas, perde estado no restart, não tem limpeza global de chaves expiradas e pode ser contornado com rotação de IPs.
- O login atribui userId/userRole à sessão existente, sem chamar `req.session.regenerate()`; não há rotação explícita do identificador de sessão no momento de autenticação.
- O cookie usa httpOnly e maxAge de 24 horas; `secure` depende de COOKIE_SECURE=true e o atributo `sameSite` não é definido explicitamente. O Compose usa COOKIE_SECURE=false por padrão; o runbook de migração recomenda alterar para true atrás de proxy TLS.
- SESSION_SECRET é obrigatório quando NODE_ENV=production; fora de produção há fallback literal `development-only-secret`. O Dockerfile define production, mas a configuração local precisa continuar separada.
- `TRUST_PROXY` só ativa trust proxy quando o valor é exatamente true. O Compose usa false por padrão; o runbook Nginx orienta true. Se a configuração não acompanhar a topologia, req.ip e detecção de HTTPS atrás do proxy podem ficar incorretos.
- Não foi identificado token CSRF, validação Origin/Referer ou middleware equivalente. Como a autenticação usa cookie de sessão e SameSite não é explícito, a proteção CSRF precisa ser definida e testada.
- PUT /api/auth/me aceita trocar senha sem exigir senha atual e sem política explícita de comprimento/complexidade. O fluxo administrativo de reset já documentado retorna senha temporária na resposta e não há revogação explícita das sessões existentes após reset/troca.
- Não há rate limit global para APIs sensíveis, reset de senha ou SMTP test; a proteção identificada está concentrada no login.

### 107.2 Headers, erros, payloads e disponibilidade

- Headers globais observados: X-Content-Type-Options=nosniff, X-Frame-Options=DENY e X-XSS-Protection=1; mode=block. Não foi identificado Helmet, CSP, HSTS, Referrer-Policy ou Permissions-Policy.
- O error handler global registra `console.error("API Error:", err)` com objeto de erro integral. Isso pode expor detalhes de SQL/infra em logs; padronizar redaction, requestId e mensagens seguras.
- `express.json` aceita payload de até 50 MB globalmente; upload usa limites específicos de 25 MB, mas endpoints JSON que recebem Base64 herdam o limite global.
- `/healthz` responde 200 sem testar pool, query ou dependências críticas; é liveness HTTP, não readiness de banco. O script de deploy pode considerar o app saudável sem validar uma consulta real ao PostgreSQL.
- O servidor escuta em 0.0.0.0 e não há tratamento explícito de SIGTERM/graceful shutdown para fechar HTTP server e pool. O Compose reinicia unless-stopped.
- O middleware requireFinanceRole/requireFinanceWriteAccess/requireAdminAccess é legado por role; o bootstrap efetivo usa gates de módulo e permissions conforme seção 102. Evitar manter dois modelos de autorização concorrentes.

### 107.3 Achado crítico de cadeia de build e seed

**Risco alto — arquivo de dados versionado e incluído no contexto Docker.**

- Foi confirmada a existência de `data/nautilus_db.json` e sua presença no índice do Git (`git ls-files`). O arquivo não foi aberto nem seu conteúdo foi inspecionado; não se afirma aqui quais dados ou credenciais ele contém.
- `.gitignore` não contém regra para `data/`; `.dockerignore` também não exclui `data/`. O Dockerfile executa `COPY . .`, portanto o arquivo versionado entra no contexto e na imagem construída.
- `src/db/seed.ts` procura exatamente `data/nautilus_db.json`; quando a tabela users está vazia, importa os registros desse JSON. Se o arquivo não tiver usuários, cria contas padrão com senha inicial fraca hardcoded.
- `src/db/seed-permissions.ts` também cria usuários operacionais ausentes com senha inicial hardcoded e atualiza permissões de contas conhecidas. Não há evidência de forced password change no primeiro login.
- O Dockerfile define CMD que executa, em toda inicialização do container, `db:migrate`, `db:migrate-os`, `db:migrate-proposal-flow`, `db:seed`, `db:seed-permissions` e só depois `npm start`. Logo, restart/deploy é também uma cadeia de operações mutáveis de schema e seed, não apenas inicialização do processo web.
- `.dockerignore` exclui node_modules, dist, .git, .env, logs e uploads, mas não exclui `data/`, `backups/`, `output/`, `tmp/` nem `modelos-pdf/`. Como o Dockerfile copia o diretório inteiro, artefatos locais e backups podem ser incorporados à imagem mesmo quando estão ignorados pelo Git.
- O risco não foi mitigado nesta auditoria: não foi removido, movido, reescrito ou desversionado o JSON; não foi reconstruída imagem; não foram rotacionadas credenciais; nenhuma alteração de código/configuração foi feita. A contenção exige ação aprovada em etapa separada, com avaliação de histórico Git e destino remoto.

### 107.4 Compose e runbooks de produção

- `compose.yaml` publica o PostgreSQL em 127.0.0.1:5432 (bom isolamento local), mas publica a aplicação como `${APP_PORT:-3000}:3000`, sem IP de bind explícito; por padrão pode escutar em todas as interfaces do host. O runbook configura UFW para liberar apenas 80/443, mas o mapeamento continua exposto na interface e depende do firewall.
- COOKIE_SECURE e TRUST_PROXY têm defaults false no Compose. O manual de migração define ambos como true no VPS atrás de Nginx/TLS; essa configuração precisa ser requisito validado, não apenas instrução textual.
- `DEPLOY.md` e `MANUAL_MIGRACAO_VPS.md` instruem executar `git add -f` em backup SQL e arquivo tar de uploads e enviar esses artefatos ao GitHub. Mesmo com repositório privado, isso replica dados pessoais/financeiros/documentos para o histórico Git e amplia a superfície de acesso/retention; não foi executado.
- `MANUAL_MIGRACAO_VPS.md` contém procedimento de restauração com `DROP SCHEMA public CASCADE`. É uma operação destrutiva que precisa de confirmação inequívoca de host/database alvo, backup restaurável, janela aprovada e proteção contra executar no ambiente errado.
- `atualizar_vps.sh` usa `set -e`, mas não `set -o pipefail`; o pipeline `pg_dump | gzip` pode reportar sucesso pelo gzip mesmo que pg_dump falhe. O primeiro caminho testa arquivo não vazio, mas isso não comprova dump válido; o caminho alternativo após iniciar Postgres não faz a mesma validação.
- O script faz `git pull origin main` sem `--ff-only`, e o healthcheck final consulta somente `/healthz`, sem readiness de banco. Não valida checksum, tamanho mínimo plausível, leitura do dump ou restore drill antes de declarar sucesso.
- O backup automático é gravado em `backups/automaticos`; embora backups esteja no .gitignore, a pasta não está no .dockerignore. Um build posterior com `COPY . .` pode levar esses arquivos para a imagem.

### 107.5 Matriz de risco e correção requerida

| Área | Achado | Correção TO-BE |
|---|---|---|
| Dados no Git/Docker | data/nautilus_db.json está versionado e não é excluído do build context | Avaliar exposição/histórico remoto; retirar dados reais do código; ignorar data/backups/output/tmp/modelos-pdf no Git e Docker; gerar fixtures sintéticas fora da imagem |
| Seed automático | Senhas padrão hardcoded e importação automática de JSON quando users vazio | Separar bootstrap administrativo one-shot, exigir segredo fornecido no deploy, hash Argon2, forced rotation/MFA, nunca importar dataset legado automaticamente em produção |
| Sessão | Sem regenerate no login; SameSite não explícito; CSRF não identificado | Regenerar ID após autenticação/elevação, cookie Secure/HttpOnly/SameSite explícito, CSRF token/Origin check, revogar sessões em reset |
| Rate limit | Map em memória por processo, sem limpeza/coordenação | Rate limit compartilhado no gateway/Redis ou DB, bloqueio progressivo, métricas e limpeza |
| Headers | Sem CSP/HSTS/Referrer-Policy e log de erro bruto | Helmet/CSP com nonce/hash, HSTS no proxy TLS, referrer policy, redaction e requestId |
| Rede | Porta app publicada sem bind localhost | Publicar app somente em 127.0.0.1 atrás de proxy; manter Postgres privado; firewall e TLS como gates de deploy |
| Build | Container roda como root e copia contexto amplo | Multi-stage, usuário node sem privilégios, contexto mínimo e build reproduzível |
| Startup | Migrations e seeds rodam em todo restart | Job de release separado, migrations idempotentes com backup/lock, seed apenas por comando explícito e auditado |
| Backup | SQL/uploads enviados ao GitHub; pipeline não usa pipefail; sem restore drill | Storage privado dedicado/criptografado, versionamento e retenção, pipefail, checksum, dump verify e restore drill automatizado |
| Health | /healthz não verifica DB | Separar liveness e readiness; readiness executa query mínima e checa dependências essenciais |

### 107.6 Limites e ações não executadas

- Não foi aberto `.env`, não foram impressos valores de variáveis, tokens, senhas ou conteúdo de `data/nautilus_db.json`.
- Não foi verificado o conteúdo nem a visibilidade pública/privada do histórico remoto do GitHub; foi comprovado apenas que o arquivo está presente e versionado no checkout local.
- Não foram listados nomes de arquivos em backups/uploads, nem lidos dados de usuários; a análise de Docker context foi feita pelas regras e pelo Dockerfile.
- Nenhuma senha foi alterada, sessão revogada, regra de firewall aplicada, arquivo removido, commit/push executado, migration/seed iniciado ou container reiniciado.

**Pendências ampliadas:** PEND-007/PEND-008/PEND-127/PEND-128/PEND-129/PEND-130; sem criação de novo ID.

**Evidências:** `server.ts`; `src/server/auth.ts`; `src/server/routes/auth.ts`; `src/server/permissions.ts`; `src/server/middleware/requireFinanceRole.ts`; `Dockerfile`; `compose.yaml`; `.dockerignore`; `.gitignore`; `src/db/seed.ts`; `src/db/seed-permissions.ts`; `atualizar_vps.sh`; `DEPLOY.md`; `MANUAL_MIGRACAO_VPS.md`; resultado de `git ls-files data/nautilus_db.json` (somente nome/path, sem conteúdo).

### 107.7 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 107 seções no corpo; 107 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 108. Inventário de variáveis e segredos — origem, consumidores e exposição em backup

Esta etapa complementa a seção 107 com uma varredura de nomes de variáveis e referências a segredos, sem imprimir valores. O arquivo `.env` não foi aberto; nenhum valor de senha, token, chave ou credencial foi exibido.

### 108.1 Variáveis de ambiente encontradas no código

A busca por referências `process.env.*` em arquivos TypeScript/JavaScript versionados encontrou estes nomes:

| Variável | Consumidor identificado | Uso |
|---|---|---|
| `PORT` | `server.ts` | Porta do listener HTTP |
| `NODE_ENV` | `server.ts`, `src/db/index.ts` e build | Modo produção/desenvolvimento |
| `SESSION_SECRET` | `server.ts` | Assinatura da sessão Express |
| `TRUST_PROXY` | `server.ts` | Confiança em proxy reverso |
| `COOKIE_SECURE` | `server.ts` | Flag Secure do cookie |
| `DATABASE_URL` | `src/db/index.ts` | Conexão PostgreSQL por URL |
| `SQL_HOST` | `src/db/index.ts`, scripts de migração | Host PostgreSQL alternativo |
| `SQL_USER` | `src/db/index.ts`, scripts de migração | Usuário PostgreSQL alternativo |
| `SQL_PASSWORD` | `src/db/index.ts`, scripts de migração | Senha PostgreSQL alternativa |
| `SQL_DB_NAME` | `src/db/index.ts`, scripts de migração | Banco PostgreSQL alternativo |
| `POSTGRES_USER` | `src/db/index.ts`, Compose, seeds/migrations | Usuário PostgreSQL no Compose |
| `POSTGRES_PASSWORD` | `src/db/index.ts`, Compose | Senha PostgreSQL no Compose |
| `POSTGRES_DB` | `src/db/index.ts`, Compose | Banco PostgreSQL no Compose |
| `DISABLE_HMR` | configuração Vite | Desativação do hot reload |

Não foram encontradas referências `process.env.SMTP_*`; o SMTP é configurado no banco via `app_configs`. A tabela de variáveis acima é inventário de nomes, não prova de que todas estejam definidas em produção.

### 108.2 Arquivos de ambiente e varredura de candidatos

- `git ls-files .env* **/.env*` retornou apenas `.env.example` e `.env.docker.example`; nenhum arquivo chamado `.env` está versionado no checkout.
- `.env` não foi lido nem testado quanto à existência local; o fato de não estar versionado não significa que esteja ausente do host.
- Uma busca ampla de palavras-chave sensíveis em arquivos versionados retornou 18 arquivos candidatos, entre código de autenticação/configuração, seeds, telas administrativas e scripts de teste. Essa busca inclui falsos positivos (por exemplo, nomes de campos e fixtures); não classifica automaticamente todos como segredo.
- A varredura não imprimiu linhas nem valores. `e2e_test.js` já foi identificado como script operacional com credenciais literais e operações mutáveis; `test-db.js` e `test_restore.ts` são artefatos de teste/restore que também não devem ser executados contra ambientes reais sem isolamento.
- A classificação final de cada candidato deve ser feita por revisão redigida, com valores ocultos, e comparação com o inventário de credenciais ativas; qualquer segredo real já versionado exige rotação e tratamento do histórico Git, não apenas remoção no HEAD.

### 108.3 Segredo SMTP em repouso e no backup

- `mailer.ts` carrega `app_configs.data` da linha id=email como `StoredEmailConfig`; o campo `senha` é consumido diretamente pelo Nodemailer.
- A senha SMTP é persistida em `app_configs.data` como JSONB sem criptografia de aplicação identificada. A segurança em repouso depende exclusivamente da proteção do volume/disco PostgreSQL.
- Há um controle positivo importante: `toSafeEmailConfig()` remove o campo `senha` e retorna apenas `senhaConfigurada`; GET e PUT de configuração de e-mail usam essa projeção segura. O segredo não é enviado pela API normal de leitura.
- Porém `settings.ts` inclui `app_configs` no DATA_TABLES do backup JSON. O backup de banco por pg_dump também contém a linha completa. Assim, a senha SMTP é exportada em claro nos artefatos de backup, apesar de ser redigida no endpoint de configuração.
- Os runbooks que instruem `git add -f` e push de backup SQL/JSON para GitHub podem levar esse segredo ao histórico Git. Não foi verificado se um backup real foi enviado nem se o remoto é privado; não se afirma exposição pública.
- `data/nautilus_db.json` pode conter credenciais ou dados pessoais, mas seu conteúdo não foi inspecionado. Sua presença versionada e inclusão no Docker context já estão confirmadas na seção 107.

### 108.4 Política TO-BE para segredos

1. Separar segredos de configuração funcional; usar secret manager ou arquivo montado fora do build context, com ACL mínima e rotação.
2. Criptografar senha SMTP em repouso com envelope encryption/KMS; manter chave fora do banco e dos backups; descriptografar somente no processo de envio.
3. Gerar backups criptografados antes de persistir/transmitir; garantir que app_configs/email e quaisquer tokens estejam protegidos. A restauração deve validar chave e integridade antes de gravar.
4. Nunca armazenar backup SQL, JSON de banco ou uploads em histórico Git. Usar storage privado com versionamento/imutabilidade, retenção e auditoria.
5. Excluir `data/`, `backups/`, `output/`, `tmp/`, `modelos-pdf/`, arquivos temporários, dumps e credenciais de `.dockerignore`; o build deve aceitar somente allowlist de artefatos.
6. Executar secret scanning no CI e pre-commit; bloquear novos segredos e identificar falsos positivos por allowlist explícita, sem imprimir o valor no log.
7. Rotacionar segredos reais que tenham sido versionados ou incluídos em backups compartilhados; revogar sessões/tokens quando aplicável.
8. Manter `.env.example` e `.env.docker.example` somente com placeholders não funcionais e validar que nenhum segredo real seja usado como default.

**Pendências ampliadas:** PEND-007/PEND-127/PEND-128; sem criação de novo ID.

**Evidências:** busca `process.env` (nomes somente); `git ls-files .env*`; `git grep -I -l` de palavras-chave (caminhos somente); `src/server/mailer.ts`; `src/server/routes/settings.ts`; `src/db/schema.ts`; `src/db/seed.ts`; `src/db/seed-permissions.ts`; `Dockerfile`; `.dockerignore`; `DEPLOY.md`; `MANUAL_MIGRACAO_VPS.md`.

**Limites:** não foi aberto `.env`, `.env.example`, `.env.docker.example` ou `data/nautilus_db.json`; não foram impressos valores de configuração. A lista de arquivos candidatos é baseada em palavras-chave e requer triagem manual sem exposição dos valores. Não foi consultado o histórico remoto GitHub.

### 108.5 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 108 seções no corpo; 108 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 109. Matriz consolidada de riscos e bloqueadores P0/P1 — evidência, dependência e aceite

Esta seção consolida os achados das seções 1–108 em uma matriz executável para a reconstrução. A prioridade não significa que o defeito já tenha causado incidente; a coluna “classe da evidência” separa comportamento comprovado por código de risco condicionado, falta de evidência de produção e decisão de negócio ainda não tomada.

### 109.1 Matriz P0 — bloqueia segurança, integridade ou aceite da reconstrução

| ID(s) | Domínio / risco | Classe da evidência | Impacto se não corrigido | Dependência/decisão | Critério de aceite verificável |
|---|---|---|---|---|---|
| PEND-007/127/128 | Dados e segredos no Git/build/backup: JSON legado versionado; Docker COPY inclui data/backups; senha SMTP em app_configs entra em backup; runbooks enviam dumps ao GitHub | Confirmado no checkout/código; conteúdo do JSON e visibilidade remota não inspecionados | Exposição de dados e credenciais, persistência em histórico Git e imagem, dificuldade de revogação | Dono deve autorizar revisão do histórico remoto e rotação de credenciais; sem remover dados automaticamente | Build de produção contém somente allowlist; nenhum dado real/segredo em Git, imagem ou logs; backup criptografado; secret scan bloqueia; evidência de rotação e restore |
| PEND-007/090/091/157/178 | ACL por recurso: biblioteca, arquivos, dossiê OS, relatórios, protocolos e anexos não escopam sempre por owner/atribuição | Confirmado estaticamente em handlers e mounts | Usuário autenticado com acesso ao módulo pode obter dados/arquivos de terceiros | Aprovar matriz por recurso: owner, equipe, responsável OS, técnico de item, admin e financeiro | Testes com usuário A/B: A recebe 403/404 para OS, documento, arquivo, compromisso e protocolo de B; consultas retornam apenas DTO autorizado; relatório sem HTML injetável |
| PEND-067/128/178/189 | Storage sem registro único: filename/URL textual, upload sem owner, bytes/metadados não atômicos, backup sem arquivos | Confirmado estaticamente; incidência de órfãos não medida | Perda, troca, vazamento ou referência quebrada de documento/comprovante | Definir retenção, owner, finalidade, política de exclusão e armazenamento oficial | Toda referência aponta para storageObjectId; MIME/hash validados; ACL por recurso; falha de transação compensa; restore verifica todos os hashes e nenhum órfão crítico |
| PEND-151/152/006/017/123 | Integridade de recebíveis/pagáveis/ledger: pagáveis sem lock, CRUD genérico contorna baixa, GET escreve, cancelamento sobrescrito, estorno somado | Confirmado por leitura estática; concorrência não executada | Overpayment, saldo incorreto, cancelamento revertido e trilha contábil divergente | Responsável financeiro aprova regra de estorno, competência, conta cancelada e ledger | Duas baixas concorrentes não excedem saldo; conta cancelada não recebe pagamento; CRUD genérico não altera lançamento vinculado; estorno reverte; GET é read-only; ledger reconcilia |
| PEND-064/065/120/123 | Aceite, proposta multi-embarcação e fechamento: uma conta a receber vinculada à embarcação primária; fechamento por caminhos com pré-condições diferentes; POST aceita concluída | Confirmado por leitura estática; regra comercial de rateio não definida | Embarcação pode fechar sem refletir dívida compartilhada; OS/aceite duplicados em concorrência | Dono define contrato compartilhado versus rateio por embarcação/OS | Aceite idempotente sob concorrência; alocação soma exatamente valor do contrato; todas as embarcações consultam o saldo compartilhado; nenhum POST cria status concluído sem readiness |
| PEND-003/005/085/086/189 | Máquina de estados: transições inconsistentes, legado de protocolo, final-review/complete divergentes, estados terminais ausentes na UI | Confirmado por código; regras de exceção ainda dependem do dono | Saltos de etapa, estados impossíveis, bloqueios ou falsa conclusão | Aprovar matriz de transições e política de OS cancelada, reaberta, suplementar e entrega parcial | Teste de tabela para cada transição permitida/proibida; um único serviço de domínio; estados canônicos; stepper/contadores representam concluida e cancelada corretamente |
| PEND-001/013/018 | Proveniência schema/migrations e banco de produção: divergência Drizzle/migrations/journal e tabela física fora do schema; remoto não validado | Schema local e arquivos inspecionados; produção não consultada | Migração incorreta, perda de dados ou diferença de comportamento no corte | Acesso read-only autorizado ao banco de produção e snapshot sanitizado; aprovação de janela | Diff de schema de produção, migrations aplicadas e journal reconciliados; todas as tabelas/constraints/indexes explicados; migração testada em clone restaurado |
| PEND-015/101 | Ausência de testes HTTP/integração: 127 handlers não executados; server inicia no import e DB singleton impede isolamento | Bloqueio técnico confirmado; 22 testes unitários aprovados | Erros de integração e regressões escapam antes do aceite | Aprovar infraestrutura descartável e refatoração de app factory/DI; sem DB operacional | Testes HTTP em PostgreSQL efêmero, SMTP fake e storage temporário cobrem ACL, concorrência, aceite, protocolos, entregas, financeiro, backup/restore; 0 conexão a produção |
| PEND-127/129/130/131 | Recuperação/deploy: dump pipeline sem pipefail, backup sem restore drill, migrations/seeds no startup, restore com DROP SCHEMA | Confirmado em Dockerfile/runbooks/scripts; não executado | Backup inválido, inicialização mutável, restauração destrutiva no alvo errado | Definir RPO/RTO, operador, aprovação e ambiente alvo | Pipeline falha se pg_dump falhar; dump validado; restore drill completo banco+arquivos; migrations como release job; seed one-shot; wipe exige confirmação dupla e alvo visível |
| PEND-007/008 | Sessão e segurança HTTP: login sem regenerate, CSRF não identificado, SameSite não explícito, rate limit em memória, headers incompletos | Confirmado por leitura estática | Fixation/CSRF/abuso de login e hardening insuficiente | Aprovar MFA, duração de sessão, política de senha e trust proxy/TLS | ID de sessão muda no login; CSRF/Origin validado; Secure/HttpOnly/SameSite explícitos; rate limit distribuído; CSP/HSTS; testes automatizados |

### 109.2 Matriz P1 — bloqueia qualidade operacional, performance e previsibilidade

| ID(s) | Domínio / risco | Classe da evidência | Impacto | Critério de aceite verificável |
|---|---|---|---|---|
| PEND-101/192 | Interface mantém três ações de OS ligadas a rotas 410; polling baixa coleção raiz | Confirmado em App e handlers | Ações falham e consumo/payload excessivos | Nenhum controle aponta para 410; polling incremental/paginado; contrato UI/API testado |
| PEND-193/194/178 | Protocolos: lote de arquivos sequencial, sem retomada/compensação e comprovante sem storage ID | Confirmado estaticamente | Lote parcial e evidência inválida | Upload múltiplo idempotente, retomável e com manifesto; comprovante ligado ao objeto e remessa |
| `PEND-196` | Recibo PDF gerado no cliente sem persistência garantida | Confirmado no consumidor; endpoint persistido sem referência UI | Documento enviado pode não existir no histórico oficial | Um comando cria recibo persistido, PDF com hash/numeração e outbox; reenvio idempotente |
| `PEND-182` | TeamView usa responsável da OS e técnico do item sem regra unificada; estados legados no contador | Confirmado estaticamente | Indicadores de equipe incorretos | Matriz de atribuição aprovada; contadores excluem concluida/cancelada; agenda e dashboard usam mesma definição |
| PEND-067/078/158/159/171/172 | Uploads de tarefas e cadastros desacoplados da entidade e modais fecham antes de confirmar persistência | Confirmado em componentes/handlers | Arquivos/entidades órfãos e perda aparente de dados | Comandos aguardam API, mostram erro, compensam upload e mantêm formulário aberto até confirmação |
| PEND-002/121/125/126 | Regras comerciais, numeração, desconto, renovação e aceite ainda têm decisões/concorrência pendentes | Mistura de achado estático e decisão do dono | Proposta divergente do contrato ou duplicidade | Regras assinadas, cálculos determinísticos e constraints/idempotência testadas |
| PEND-010/191/192/195 | Paginação, filtros e estados de erro inconsistentes em telas | Confirmado em consumidores | Navegação lenta, vazios confundidos com falha | Loading/empty/error padronizados; server-side pagination; filtros persistentes e acessíveis |
| PEND-008/127 | Docker build context amplo, container root, porta app sem bind local e healthz sem DB | Confirmado por configuração | Superfície de ataque e deploy falso-positivo | Container non-root; build multi-stage; contexto allowlist; app bind localhost atrás do proxy; readiness DB |
| PEND-009/014 | Retenção, LGPD, exclusão e inventário de órfãos sem política formal | Lacuna de evidência/decisão | Retenção indevida ou exclusão não rastreável | Política aprovada, relatório de retenção, export/delete por titular e reconciliação de objetos |

### 109.3 Decisões que não devem ser inventadas pela reconstrução

1. Regra de preço, desconto, arredondamento, validade, aditivo, renovação e cancelamento de proposta.
2. Se um recebível de proposta multi-embarcação é compartilhado, rateado por embarcação ou dividido por OS.
3. Quem pode ver/editar documentos e OS por owner, equipe, responsável, técnico, certificadora e financeiro.
4. Quais estados e exceções permitem reabertura, cancelamento, entrega parcial/suplementar, exigência e encerramento.
5. Política de estorno, competência, forma de pagamento, conciliação e numeração oficial de recibos.
6. Retenção, anonimização, exclusão física/lógica, armazenamento oficial e RPO/RTO.
7. Canais oficiais de certificadoras, evidências aceitas, autoridade de aprovação e integrações externas.
8. Quais artefatos do repositório e histórico remoto contêm dados/segredos reais e qual rotação/revogação deve ocorrer.

### 109.4 Sequência recomendada de reconstrução

| Ordem | Entrega | Gate para avançar |
|---|---|---|
| 0 | Contenção de dados/segredos, definição do ambiente e proteção do repositório/build | Inventário de exposição, backup seguro, segredos rotacionados conforme aprovação e build context limpo |
| 1 | Contratos de domínio e decisões comerciais/financeiras/operacionais | Decisões do dono documentadas e estados/cálculos aprovados |
| 2 | Modelo de dados e migrações versionadas | Schema físico reconciliado, constraints e invariantes aprovadas |
| 3 | Núcleo de identidade, sessão, autorização e storage | Testes negativos de ACL e segurança aprovados |
| 4 | Domínio comercial e financeiro transacional | Concorrência, ledger, idempotência e reconciliação aprovados |
| 5 | OS, documentos, protocolos, entrega e conclusão | Máquinas de estado e readiness com testes de transição aprovados |
| 6 | Frontend por jornada com cliente tipado | Cada ação tem contrato, loading/error/empty e permissão coerentes |
| 7 | Backup/restore, deploy, observabilidade e recuperação | Restore drill banco+arquivos, readiness e rollback comprovados |
| 8 | E2E, migração piloto e aceite de produção | Jornadas críticas em clone, dados reconciliados e aprovação formal |

### 109.5 Gate geral de aceite

A reconstrução não deve ser considerada pronta apenas por compilar ou renderizar as telas. O aceite exige simultaneamente:

- **Segurança:** testes de ACL por recurso, sessão/CSRF, upload/download, secret scan e hardening de deploy aprovados.
- **Integridade:** transações, locks, idempotência, constraints e cálculos financeiros testados sob concorrência.
- **Paridade:** 127 contratos HTTP reconciliados; nenhuma ação UI apontando para rota inexistente/410; nenhuma rota crítica sem consumidor ou justificativa.
- **Dados:** migração validada em cópia restaurada, reconciliação de totais e arquivos, rollback e restore drill.
- **Operação:** readiness DB, logs redigidos, monitoramento, RPO/RTO e procedimentos de incidente.
- **Experiência:** jornadas desktop/mobile, acessibilidade, loading/empty/error, filtros, paginação e estados terminais verificados visualmente.
- **Evidência:** comandos, resultados, screenshots, IDs de testes e versão do build registrados; nenhum teste pode ser declarado sem execução.

**Status da matriz:** consolidação documental; não é aprovação de negócio nem execução corretiva. Os 196 PENDs continuam como backlog detalhado e permanecem abertos até aceite individual.

### 109.6 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 109 seções no corpo; 109 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.

## 110. Blueprint técnico TO-BE — arquitetura, módulos, contratos, dados, segurança e operação

Este blueprint transforma os achados e a matriz P0/P1 em uma arquitetura implementável. A recomendação é preservar o stack-base já conhecido (TypeScript, React/Vite, Node.js/Express e PostgreSQL/Drizzle) e reconstruir como **monólito modular**, com fronteiras de domínio e contratos explícitos. Não há justificativa demonstrada para começar com microserviços; a prioridade é consistência transacional, segurança e capacidade de teste.

### 110.1 Princípios arquiteturais

1. **Monólito modular:** um deploy principal, módulos de domínio independentes, dependências unidirecionais e banco PostgreSQL único no primeiro ciclo.
2. **Domain-first:** regras de proposta, OS, documentos, protocolos, entregas e finanças vivem em serviços de domínio/use cases, não em componentes React nem em handlers HTTP.
3. **Ports and adapters:** domínio não importa Express, Drizzle, filesystem, SMTP ou SDK externo; adapters implementam portas de persistência, storage, e-mail, relógio, ID e fila.
4. **Transação explícita:** cada comando de negócio define uma unidade transacional e locks necessários; consulta GET não altera estado.
5. **Contrato único:** schemas runtime, OpenAPI e cliente TypeScript são derivados de contratos compartilhados versionados.
6. **Segurança por padrão:** negação por padrão, ACL por recurso, storage privado, secrets fora do repositório, logs redigidos e menor privilégio.
7. **Idempotência e auditabilidade:** comandos externos e financeiros aceitam idempotency key; eventos relevantes têm ator, timestamp, correlação e antes/depois.
8. **Testabilidade:** app factory sem listener automático, dependências injetáveis e ambiente de teste descartável obrigatório.
9. **Evolução incremental:** migrar jornadas e dados em etapas, sem reescrever regras comerciais por suposição.
10. **Evidência de aceite:** cada requisito tem teste, captura de UI ou reconciliação de dados reproduzível.

### 110.2 Topologia lógica

- **Frontend React/Vite:** App Shell, navegação, design system e features por domínio: clientes/embarcações; catálogo/certificadoras; propostas/renovações; OS/agenda; documentos; protocolos/entregas; financeiro/recibos; compromissos/tarefas/notificações; administração/auditoria.
- **API HTTP Express versionada:** autenticação e autorização por recurso; controllers para parse/validate/serialize; application use cases; domain services/state machines; portas para Repository, Storage, Mailer, Clock, Queue e Audit.
- **Adapters:** Drizzle/PostgreSQL, filesystem ou object storage, SMTP, worker e integrações externas.
- **PostgreSQL:** identidade/permissões/auditoria; cadastros/comercial; OS/documentos/protocolos/entregas; recebíveis/pagáveis/ledger; storage metadata/outbox/jobs; migrations e constraints.
- **Workers:** outbox/e-mail/notificações; expiração de uploads em staging; reconciliação de ledger/storage; backup e verificação de restore.

### 110.3 Estrutura de diretórios sugerida

- src/app: create-app, start-server, config e middleware.
- src/modules/identity: domain, application, infrastructure e http.
- src/modules/access-control, clients, vessels, catalog, proposals, renewals, service-orders, scheduling, documents, protocols, deliveries, receivables, payables, ledger, receipts, commitments, tasks, notifications, document-library, storage, settings e audit.
- src/shared: domain, application, infrastructure, http, validation e observability.
- src/db: schema, migrations e repositories.
- src/workers: workers de outbox, limpeza e reconciliação.
- src/web: app, routes, features, components, design-system, api-client, hooks e tests.
- tests: unit, integration, contract, e2e, fixtures e support.
- docs: architecture, decisions, runbooks e api.

As pastas representam fronteiras lógicas, não obrigação de criar um pacote npm para cada módulo. Cada módulo deve expor uma API pública interna; importações diretas de tabelas/repos de outro módulo são proibidas fora de interfaces definidas.

### 110.4 Responsabilidade dos módulos de domínio

| Módulo | Responsabilidade exclusiva | Não deve fazer |
|---|---|---|
| Identity | Login, sessão, senha, reset, MFA e lifecycle de conta | Decidir acesso a recurso de negócio |
| Access Control | Roles, permissions, policies e ACL por recurso | Duplicar regra em cada componente |
| Clients | Cadastro, contatos, endereços e documentos de cliente | Atualizar valores financeiros derivados |
| Vessels | Embarcação, proprietário, dados técnicos e ciclo de vida | Concluir embarcação por UPDATE livre |
| Catalog | Serviços, categorias, preços-base, certificadoras e regras versionadas | Aplicar preço sem snapshot na proposta |
| Proposals | Composição, preço, validade, envio, aceite, aditivo e revisão | Criar OS sem comando de aceite idempotente |
| Renewals | Elegibilidade, datas-base, versões e trilha de renovação | Reescrever proposta aprovada sem nova versão |
| Service Orders | OS, itens, atribuições, agenda, vistoria e transições | Enviar e-mail ou escrever arquivo diretamente |
| Documents | Documento técnico, versões, revisão, aprovação e arquivos finais | Aceitar URL arbitrária como arquivo |
| Protocols | Envio externo, resposta, exigência, correção, remessa e comprovantes | Alterar estado de OS fora de serviço de domínio |
| Deliveries | Plano de entrega, remessas, destinatários, evidências e validação | Marcar entregue sem arquivo/comprovante validado |
| Receivables | Conta a receber, pagamentos, estornos e saldo | Calcular saldo a partir de campos agregados da embarcação |
| Payables | Conta a pagar, baixas, cancelamentos e estornos | Permitir CRUD genérico do ledger |
| Ledger | Lançamentos imutáveis, reversões, competência e conciliação | Excluir lançamento conciliado |
| Receipts | Numeração, PDF, hash, envio e reemissão | Gerar apenas PDF local sem persistência |
| Storage | Staging, validação, vínculo, download, retenção e purge | Expor path/nome físico como contrato público |
| Notifications/Outbox | Eventos, tentativas, entrega, retry e deduplicação | Marcar mensagem enviada sem confirmação do provider |
| Commitments/Tasks | Compromissos, tarefas, atribuição e conclusão | Consultar/alterar dados de outros usuários sem policy |
| Audit | Eventos imutáveis de ator, ação, recurso, correlação e diff | Depender de INSERT fora da transação crítica |
| Settings | Preferências, marca, SMTP e parâmetros administrativos | Retornar segredo em GET ou backup sem criptografia |

### 110.5 Camadas e fluxo de comando

Exemplo de comando de aceite de proposta:

1. Controller recebe request, autentica e valida schema; não executa SQL.
2. Policy autoriza o usuário sobre a proposta específica.
3. Use case abre transação, adquire lock/valida versão e verifica idempotency key.
4. Domain service calcula snapshot do preço, valida aceite e define a alocação financeira aprovada.
5. Repository grava aceite, OS, vínculos, recebível/alocações e evento de auditoria na mesma transação.
6. Outbox grava e-mail/notificação a enviar após commit.
7. Response retorna DTO e IDs estáveis; cliente atualiza cache por resposta do servidor.
8. Worker processa outbox com retry, backoff, idempotência e status de entrega do provider.

Para upload, o comando segue stage → inspect → attach → commit; o domínio nunca recebe path arbitrário. Para conclusão de OS/embarcação, o use case aplica um único serviço de readiness e grava transição, review, auditoria e atualização derivada na mesma unidade transacional.

### 110.6 Contrato HTTP e validação

- Prefixo /api/v1; cada operação tem método/path estável, request schema, response DTO, erros e permissões documentados em OpenAPI 3.1.
- Schemas runtime (Zod ou biblioteca equivalente) validam body, params, query e enums; não confiar em union TypeScript isolada.
- Envelope de erro uniforme: code, message, details sanitizados e requestId; nunca incluir stack, SQL, token ou segredo.
- Status HTTP coerentes: 400 input inválido, 401 não autenticado, 403 sem permissão, 404 fora do escopo quando necessário para evitar enumeração, 409 conflito/transição/versão, 422 regra de negócio, 429 rate limit.
- Listas usam cursor ou paginação server-side, filtros allowlisted, sort determinístico e DTO mínimo; limites máximos de page size.
- GET é read-only; exportação é consulta controlada e auditada; operações mutáveis são POST/PATCH/DELETE explícitas.
- Comandos não idempotentes recebem Idempotency-Key; o servidor persiste chave, hash do request, estado e resposta para replay seguro.
- O frontend consome cliente gerado; strings de endpoint não ficam dispersas em componentes.

### 110.7 Modelo de dados alvo e invariantes

- Identidade: users, roles, permissions, user_roles, role_permissions, user_permissions, sessions, password_reset_tokens e audit_events.
- Cadastros: clients, client_contacts, vessels, vessel_owners, service_catalog, service_price_versions e certifiers.
- Comercial: proposals, proposal_versions, proposal_items, proposal_vessels, proposal_acceptances, renewal_cases e renewal_events.
- Operação: service_orders, service_order_items, service_assignments, schedules, inspections, documents, document_versions e document_reviews.
- Certificação/entrega: protocols, protocol_dispatches, protocol_responses, protocol_documents, approved_document_files, deliveries, delivery_dispatches e delivery_documents.
- Financeiro: accounts_receivable, accounts_payable, payments, payment_reversals, financial_entries append-only, financial_allocations, receipts e financial_periods.
- Arquivos: storage_objects, storage_links, storage_events, upload_sessions e retention_policies.
- Integração/operação: outbox_messages, background_jobs, notification_events, system_settings e migration_audit.
- Proposta multi-embarcação: contrato e recebível podem ser compartilhados, mas a alocação deve ser explícita por vessel/OS. A soma das alocações deve ser exatamente o valor do contrato; nenhum agregado deve inferir rateio por primeira embarcação.
- Valores monetários usam NUMERIC/decimal no banco e decimal/string no contrato; nunca float binário para cálculo financeiro.
- Estados usam códigos canônicos sem acento/espaço/hífen e CHECK/enum no banco; migrations normalizam legado antes de impor constraint.
- FKs e ON DELETE são deliberados por agregado; histórico financeiro, auditoria, recibos e evidências não são apagados em cascade.
- Toda baixa/estorno usa transação, lock e chave idempotente; saldo é derivado de ledger/pagamentos ativos, não de campo manual.
- Todos os objetos físicos possuem storageObjectId, owner/resource, hash e política de retenção; URL/path público não é fonte de verdade.

### 110.8 Segurança e privacidade por desenho

- Autenticação com Argon2id, MFA opcional/obrigatório conforme perfil, sessão regenerada após login/elevação, cookie Secure/HttpOnly/SameSite explícito, CSRF/Origin check e revogação por reset/desativação.
- Autorização em três níveis: módulo, ação e recurso; policy central recebe principal + recurso + contexto; backend é autoritativo.
- Proteção de PII e financeiro: DTO mínimo, exportação auditada, mascaramento, retenção e exclusão/anonimização formal.
- Secrets manager para DB/SMTP/session; nenhum segredo em Git, build context, imagem, JSON de backup ou log.
- Upload com magic bytes/MIME/hash, antivírus quando disponível, limite por tipo, staging TTL e download com ACL do recurso.
- Headers CSP, HSTS no TLS, Referrer-Policy, Permissions-Policy, nosniff e frame-ancestors; CORS explícito quando houver cliente cross-origin.
- Rate limit distribuído para login, reset, e-mail, busca e operações custosas; logs com redaction e correlation ID.
- Relatórios HTML devem ser renderizados com template seguro e escape contextual; preferir PDF server-side controlado.

### 110.9 Frontend e experiência de uso

- App Shell responsivo com navegação por módulos, busca global autorizada, breadcrumbs, notificações e perfil.
- Design system: tokens de cor/spacing/typography, componentes de formulário, tabela, modal, drawer, toast, badge, stepper, skeleton, empty/error states e confirmação de ação destrutiva.
- Feature folders por módulo; cada tela tem query hooks, mutation hooks, schemas e testes.
- Cache remoto central (ex.: TanStack Query) com invalidação por recurso e optimistic update apenas quando houver rollback confiável.
- Formulários com validação compartilhada com backend, salvamento explícito, estado dirty, proteção contra perda, feedback de erro e idempotência.
- Ações financeiras e de aprovação mostram valores, origem, efeito e estado final antes de confirmar; nunca inferem forma de pagamento.
- Kanban, calendário e dashboard compartilham os mesmos filtros, estados e policies do backend.
- Acessibilidade WCAG 2.2 AA: teclado, foco, contraste, labels, mensagens e alvos touch.
- Visual QA obrigatório em desktop e mobile com capturas de telas críticas; screenshot não substitui teste funcional.

### 110.10 Testes, qualidade e gates de CI

| Camada | Ferramenta/estratégia | Gate mínimo |
|---|---|---|
| Unitário de domínio | Vitest/Node test runner | Regras de preço, saldo, transições e readiness com casos limite |
| Integração de repository | PostgreSQL efêmero/Testcontainers ou serviço descartável | Migrations up/down, constraints, FK, locks e transações |
| HTTP/contract | Supertest + OpenAPI schema | Todos os endpoints críticos e ACL por recurso |
| Concorrência | Duas ou mais conexões simultâneas | Aceite, baixa, estorno, numeração, remessa e conclusão idempotentes |
| Storage | filesystem temporário/S3 fake | upload, MIME, hash, owner, rollback, orphan cleanup e restore |
| Integração externa | SMTP fake e adapters fake | outbox retry, dedupe, erro e confirmação do provider |
| E2E | Playwright com fixtures sintéticas | Jornadas completas por papel e dispositivos |
| Visual/accessibility | screenshots + axe/WCAG | Layouts críticos, estados e acessibilidade |
| Segurança | secret scan, dependency audit, SAST, DAST | Zero segredo novo; findings críticos resolvidos ou formalmente aceitos |
| Build/deploy | build reproduzível, container non-root, migrations job | Health/readiness, rollback e restore drill |

CI deve falhar se houver any em fronteira crítica sem justificativa, rota UI sem contrato, enum divergente, migration sem teste, secret detectado, cobertura de ACL faltando ou dependência vulnerável crítica sem exceção aprovada.

### 110.11 Deploy, observabilidade e recuperação

- Imagem Docker multi-stage, non-root, filesystem mínimo, build context allowlist e dependências de runtime apenas.
- App atrás de reverse proxy TLS; porta da aplicação bind em localhost; PostgreSQL privado; secrets montados via secret manager.
- Migration como job de release com lock e backup validado; seed de bootstrap executado uma única vez com credencial gerada/rotacionada, nunca em todo restart.
- Processos web e worker separados logicamente; graceful shutdown; readiness consulta DB e dependências, liveness apenas verifica processo.
- Logs estruturados (Pino ou equivalente), redaction, requestId, userId interno não sensível, resourceId, audit correlation; nunca registrar senha, token, documento ou payload completo.
- Métricas: latência/erro por endpoint, pool DB, filas/outbox, falhas de e-mail, upload/restore, concorrência e readiness.
- Backups criptografados e versionados de banco + objetos, manifesto SHA-256, retenção, cópia offline/imutável e restore drill periódico.
- Runbooks para deploy, rollback, incidente de credencial, falha de storage, fila parada, restore e wipe com confirmação dupla.
- RPO/RTO e responsáveis operacionais definidos antes de produção.

### 110.12 Migração evolutiva do sistema atual

1. Congelar escopo e decisões; produzir inventário de dados e mapeamento AS-IS→TO-BE.
2. Proteger repositório/segredos e preparar clone restaurável; não usar banco operacional em testes.
3. Criar migrations e schema alvo; validar em banco vazio e cópia restaurada.
4. Construir identidade, ACL, audit e storage antes de migrar telas de negócio.
5. Migrar cadastros mestres e validar contagens, chaves e relacionamentos.
6. Migrar propostas/renovações e snapshot de preços; reconciliar totais e status.
7. Migrar OS/itens/agenda/documentos/versões/protocolos/remessas; validar cada cadeia e arquivo por hash.
8. Migrar financeiro com reconciliação por conta, pagamento, estorno, ledger e recibo; diferenças devem ser zero ou justificadas.
9. Executar piloto paralelo em cópia/ambiente controlado; comparar relatórios e resultados sem dupla escrita em produção.
10. Fazer cutover com janela aprovada, backup verificado, plano de rollback e reconciliação pós-corte.
11. Manter legado em read-only pelo período de retenção aprovado; só desativar após aceite formal.

### 110.13 Decisões e entregáveis ainda necessários

- Aprovação das regras comerciais, multi-embarcação, cancelamento/reabertura, estorno e retenção.
- Aprovação do modelo de permissão por recurso e matriz de dados sensíveis.
- Definição de storage oficial (filesystem persistente ou object storage), região, criptografia e retenção.
- Definição de MFA, SSO, provedor de e-mail, WhatsApp oficial e integrações de certificadoras.
- Confirmação de banco/ambiente de produção e autorização para snapshot read-only sanitizado.
- Infraestrutura descartável de teste, secrets manager, CI/CD e observabilidade.
- Plano de migração, piloto, janela de cutover e rollback.
- Critérios de aceite por jornada, papel e dispositivo assinados pelo responsável do negócio.

**Status do blueprint:** recomendação técnica fundamentada na auditoria; não é alteração implementada, decisão comercial aprovada nem autorização para executar migração. A implementação deve iniciar somente após o gate de contenção de dados/segredos e aprovação das decisões de domínio.

### 110.14 Verificação estrutural desta etapa

O verificador estrutural foi atualizado e executado em 2026-12-09: 110 seções no corpo; 110 entradas no sumário; nenhuma seção ausente ou duplicada; 196 IDs únicos PEND-001 a PEND-196; nenhuma pendência ausente; 48 tabelas no dicionário físico; métricas e faixa de PEND aprovadas. PEND-001 a PEND-012 aparecem duas vezes intencionalmente no resumo histórico e no registro detalhado. Resultado JSON registrado no processo CasaPC desta sessão.


## 111. Pré-flight de contenção — dados versionados, backups, Docker build context e sequência segura

### 111.1 Escopo e método

Esta etapa foi estritamente read-only sobre o repositório e metadados Git. Foram consultados nomes de caminhos versionados, regras de ignore, Dockerfile, instruções de deploy, histórico local de commits e metadados de tamanho/data dos artefatos candidatos. Não foram abertos os bytes/conteúdos de `data/nautilus_db.json`, `backups/deploy/database.sql`, `backups/deploy/uploads.tar.gz`, arquivos `.env`, nem qualquer backup operacional. Nenhum remoto foi consultado.

### 111.2 Evidências de versionamento e histórico

| Artefato | Estado no índice Git local | Evidência de histórico local | Tamanho observado |
|---|---|---|---:|
| `data/nautilus_db.json` | Versionado | Presente em 2 commits locais identificados (03/08 e 04/08/2026) | 25.085 bytes |
| `backups/deploy/database.sql` | Versionado | Presente em 12 commits locais identificados entre 21/08 e 04/09/2026 | 201.332 bytes |
| `backups/deploy/uploads.tar.gz` | Versionado | Presente em 12 commits locais identificados entre 21/08 e 04/09/2026 | 11.709.170 bytes |

O repositório tem 56 commits alcançáveis pelas referências locais consultadas. Isso não equivale ao histórico remoto completo: URL, visibilidade, refs remotas, permissões e conteúdo efetivamente publicado não foram verificados. A existência dos objetos no histórico local é confirmada; a presença em GitHub/VPS continua sendo risco condicionado até validação autorizada do remoto.

Os comandos `git check-ignore` não produziram regra aplicável aos três caminhos. Para backups, isso não prova ausência da regra `backups/` no .gitignore: os arquivos já são rastreados, e arquivos rastreados não aparecem normalmente como ignorados. O runbook instrui explicitamente `git add -f backups/deploy/database.sql backups/deploy/uploads.tar.gz`, o que força a inclusão mesmo com ignore.

### 111.3 Build context Docker

O `.dockerignore` atual exclui `node_modules`, `dist`, `.git`, `.env`, `npm-debug.log*` e `uploads`; não exclui `data/`, `backups/`, `*.sql`, `*.tar.gz` nem padrões `.env.*`. O Dockerfile executa `COPY . .`. Portanto, pelos arquivos e regras observados, `data/nautilus_db.json` e `backups/deploy/*` estão elegíveis para entrar no build context e serem copiados para a imagem. Não foi inspecionada imagem construída nem cache de registry, portanto não se afirma que uma imagem publicada específica contenha esses bytes.

O Dockerfile também executa migrations e seeds no comando de inicialização do container. A auditoria estática anterior identificou seed que importa o JSON legado quando não encontra usuários. A contenção deve separar build, migration e bootstrap: nenhum dado operacional ou seed com credencial fixa deve ser empacotado na imagem ou reexecutado indiscriminadamente em restart.

### 111.4 Runbook de deploy e risco de propagação

O `DEPLOY.md` contém instruções explícitas para:
- gerar `backups/deploy/database.sql` via pg_dump;
- empacotar `uploads` em `backups/deploy/uploads.tar.gz`;
- executar `git add .` e depois `git add -f` para ambos os backups;
- commitar e enviar o backup ao GitHub.

O próprio documento descreve o repositório como privado e declara que o backup contém dados do sistema. Isso confirma uma prática operacional documentada de colocar snapshots de banco e uploads no histórico Git; não comprova que os commits chegaram ao remoto nem que o repositório é atualmente privado. Mesmo que o arquivo seja removido do HEAD, commits anteriores continuam contendo objetos até reescrita do histórico e expiração/limpeza dos clones, forks, caches e artefatos derivados.

### 111.5 Classificação por evidência

| Achado | Classe | Severidade preliminar | O que está confirmado | O que ainda não está confirmado |
|---|---|---|---|---|
| JSON de dados legado versionado | Exposição confirmada no Git local | P0 se contiver PII/credenciais ativas; caso contrário P1 | Caminho rastreado em 2 commits e tamanho/metadados | Natureza dos registros, segredos ativos, publicação remota |
| Backup SQL versionado | Exposição confirmada no Git local | P0 se contiver PII/segredos ativos | Caminho rastreado em 12 commits | Conteúdo, validade de credenciais, alcance remoto |
| Arquivo de uploads compactado versionado | Exposição confirmada no Git local | P0 se contiver documentos pessoais/confidenciais | Caminho rastreado em 12 commits | Tipos de documento, dados pessoais, alcance remoto |
| Docker build context inclui data/backups | Risco de propagação confirmado pela configuração | P0/P1 conforme conteúdo | `.dockerignore` sem exclusões e `COPY . .` | Conteúdo de imagem/registry e pipelines históricos |
| Runbook força backup para Git | Prática insegura documentada | P0/P1 conforme conteúdo e acesso | Comandos e instrução presentes em DEPLOY.md | Se foram executados em remoto acessível e quem teve acesso |
| Segredo SMTP em JSONB/backups | Inclusão em export/backup confirmada pela auditoria anterior | P0 se credencial ativa ou reutilizada | Redação no endpoint normal não se aplica ao dump integral | Se o backup versionado contém o valor atual e se ainda é válido |
| Segredos em imagens/cache de build | Risco condicionado | P1 | Build context permite alguns arquivos não excluídos | Se algum segredo real entrou em imagem publicada |

### 111.6 Sequência segura recomendada — ainda não executada

1. **Conter novas propagações:** suspender, por decisão operacional do responsável, o uso do runbook que força backups ao Git; corrigir o processo para backup cifrado fora do repositório e fora do build context. Não executar deploy durante esta auditoria.
2. **Preservar evidência:** obter autorização e snapshot forense protegido do repositório/refs e inventário dos remotos, imagens, registries, caches e clones. Não sobrescrever o único backup válido.
3. **Avaliar conteúdo em ambiente restrito:** inspecionar os artefatos apenas por operador autorizado, em cópia isolada, com redaction; classificar PII, documentos, hashes de credenciais e validade. Não imprimir valores secretos no relatório.
4. **Rotacionar credenciais:** após classificar exposição, rotacionar SMTP, tokens, senhas de seed/bootstrap, session secrets e qualquer credencial potencialmente contida nos backups. Revogar credenciais antigas e revisar sessões. Rotação requer aprovação operacional e coordenação com o provedor.
5. **Remover do HEAD e build context:** adicionar exclusões explícitas para diretórios/artefatos operacionais (por exemplo `data/`, `backups/`, `*.sql`, `*.dump`, `*.tar.gz`, `.env*` com allowlist mínima de exemplos sem segredos), mantendo apenas fixtures sintéticas deliberadas. Corrigir Dockerfile para copiar allowlist de artefatos de runtime; não usar `COPY . .` indiscriminado.
6. **Reescrever histórico Git quando autorizado:** remover blobs sensíveis de todas as refs pertinentes, atualizar refs remotas com coordenação e revisar tags/releases; a operação é destrutiva para clones/branches divergentes e exige janela, backup e comunicação. Não executar sem aprovação explícita.
7. **Limpar derivados:** avaliar imagens de container, registry, caches CI, artifacts, releases, mirrors, forks e clones; remover/reconstruir os que carreguem dados, conforme política do provedor.
8. **Verificar:** secret scan e path scan em todas as refs; provar que o build context não contém dados/backups/segredos; inspecionar manifestos/imagem final por allowlist; validar backup cifrado e restore drill em ambiente descartável; registrar evidências sem revelar valores.
9. **Revisar processo:** proibir backup de banco/uploads no Git; armazenar backups cifrados em destino controlado, com acesso mínimo, retenção, hash/manifesto, cópia imutável e restore testado.

### 111.7 Dependências e limites de autorização

Esta etapa não executou nenhuma remoção, rotação, force-push, alteração de ignore, edição de Dockerfile, deploy, build, acesso ao remoto, abertura de backup ou inspeção de dados pessoais. Reescrever histórico, invalidar credenciais, remover snapshots, publicar imagens ou alterar rotina de produção são ações com impacto irreversível/operacional e dependem de autorização explícita, inventário de destinos e plano de rollback. A correção local do build context e do runbook deve ocorrer em uma etapa de implementação aprovada, depois da preservação da evidência.

### 111.8 Critérios verificáveis de aceite da contenção

- Nenhum dado operacional, dump, arquivo de upload ou segredo real está no HEAD nem em qualquer ref Git autorizada como limpa.
- Histórico remoto, tags, releases, forks/espelhos e clones sob controle foram tratados e verificados; itens fora de controle estão registrados como risco residual.
- Credenciais potencialmente expostas foram rotacionadas e as antigas revogadas; sessões relevantes invalidadas.
- Build context demonstravelmente exclui dados, backups, uploads e segredos; imagem final contém somente allowlist de runtime.
- Runbook não instrui `git add -f` de dumps/uploads nem commit de backup operacional.
- Backups passam a usar destino cifrado, controle de acesso e retenção; restore drill em ambiente descartável passa.
- Secret/path scan de todas as refs retorna zero achados não aceitos; exceções têm proprietário e prazo.

**Status:** pré-flight concluído; contenção ainda NÃO EXECUTADA. A evidência local confirma artefatos de dados e backup rastreados e instruções de propagação, mas não permite afirmar exposição pública/remota nem conteúdo sensível específico sem inspeção autorizada.



### 111.9 Revisão final de consistência documental — etapa 69

- Revisão read-only retomada exclusivamente pelo aplicativo CasaPC. Nenhuma interação com mouse, teclado, foco, browser ou monitor foi necessária.
- Reconciliados os indicadores da seção 1 com o sumário e o corpo: 111 seções numeradas e 111 entradas no sumário. A leitura atual confirmou que a tabela já contém 111/111; não foi necessária alteração dessa métrica.
- Verificador oficial executado novamente: `node C:\\Temp\\nautilus-verify-document.mjs`, código de saída 0. Resultado: 7.458 linhas; 111 seções; nenhuma seção ausente ou duplicada; 111 entradas no sumário; 196 IDs PEND únicos; nenhum PEND ausente; 48 tabelas no dicionário; métricas e verificações históricas aprovadas. PEND-001 a PEND-012 aparecem duplicadas por desenho histórico no resumo e no registro detalhado, conforme o próprio verificador.
- `git diff --check`: código 0, sem erro de whitespace. O Git emitiu apenas aviso de conversão LF→CRLF em `DEPLOY.md`, arquivo já modificado antes e não editado nesta etapa.
- `git status --short`: `M DEPLOY.md` (alteração pré-existente, não tocada); `?? ESTADO.md`; `?? PLANO-RECONSTRUCAO-osvaldo-naval.md`.
- Diff de nomes de arquivos para código, configuração e migrations (`*.ts/*.tsx/*.js/*.jsx/*.json/*.sql/*.yml/*.yaml/.dockerignore/Dockerfile/.gitignore`) vazio. Nenhum código, configuração, migration ou artefato operacional foi alterado.
- Limites mantidos: nenhum conteúdo de .env, JSON de dados, dump SQL, uploads ou backup foi aberto; nenhum segredo/PII foi exibido; nenhum remoto foi consultado; nenhuma remoção, rotação, force-push, build, deploy, migration, seed, teste HTTP/E2E, restore ou wipe foi executado.
- Conclusão documental: estrutura, sumário, registro de pendências e dicionário físico passaram no verificador. A auditoria continua **PARCIAL**, não funcionalmente concluída: faltam testes HTTP/integração em ambiente descartável, validação autorizada de produção, reconciliação das migrations sem correspondência, inspeção controlada dos artefatos sensíveis e confirmação de âncoras em renderer compatível.

**Pronto quando (etapa 69):** verificador oficial retorna código 0 com 111/111 seções/sumário, 196/196 PENDs e 48/48 tabelas do dicionário; `git diff --check` retorna 0; diff de código/configuração/migrations permanece vazio; e todos os limites de segurança acima permanecem respeitados. A reconstrução ainda não está liberada para implementação nem a auditoria funcional pode ser rotulada como completa.


## 112. Reconciliação documental das migrations e preparação fail-closed do harness HTTP isolado

### 112.1 Escopo e salvaguardas

Esta etapa combinou leitura estática de SQL/journal/snapshots, metadados e histórico Git exclusivamente local, com a preparação de um preflight de testes fora do repositório. Nenhum remoto foi consultado. Nenhuma conexão PostgreSQL foi aberta nesta etapa; não foram lidos dados de negócio nem valores de variáveis de ambiente. Não houve execução de migration, seed, servidor, container, build ou teste HTTP.

Backups prévios dos documentos e do verificador foram criados e conferidos por tamanho e SHA-256 antes da edição:
- PLANO: C:\\Temp\\PLANO-RECONSTRUCAO-osvaldo-naval.20261209-0130.prep.bak — 753.892 bytes.
- ESTADO: C:\\Temp\\ESTADO.20261209-0130.prep.bak — 57.510 bytes.
- Verificador: C:\\Temp\\nautilus-verify-document.20261209-0130.prep.bak.mjs — 1.765 bytes.

### 112.2 Reconciliação do conjunto SQL × journal × histórico Git

A inspeção read-only atual confirmou:
- 38 arquivos SQL, sem lacunas numéricas, de 0000 a 0037.
- 32 entradas no journal atual, índices 0–31, versão 7 e dialeto PostgreSQL.
- Tags atuais: 0000–0004 e 0011–0037. Não há tag no journal atual para 0005–0010.
- Nenhuma tag do journal atual aponta para arquivo SQL inexistente.
- Apenas um snapshot Drizzle está presente em meta: 0000_snapshot.json. O snapshot declara versão 7/PostgreSQL; não existe uma cadeia de snapshots para as etapas posteriores.
- Um manifesto externo com SHA-256 dos 38 arquivos foi gerado em C:\\Temp\\nautilus-test-harness-prep\\migration-sha256-manifest.txt (38 linhas de hash). Hash do manifesto: 9B6D72A3132C8E25D4AD0E3CD4A162DCE1B5F4C45F8EFCAAADD87A641E2EBD22.

| Faixa/arquivo | Presença no diretório atual | Journal atual | Evidência histórica local e interpretação |
|---|---|---|---|
| 0000–0004 | Sim | Sim | A cadeia atual começa com 0004_cadastros_base. O histórico local mostra outras migrations numeradas 0004 em commits anteriores. |
| 0005–0010 | Sim | Não | Os seis arquivos permanecem no diretório e no histórico local, mas foram retirados do journal corrente. |
| 0011–0020 | Sim | Sim | As dez tags constam no journal atual; a comparação histórica anterior com os hashes da tabela local registrou divergência para essa faixa. |
| 0021–0037 | Sim | Sim | Presentes no conjunto SQL e no journal corrente. |

A evolução do próprio journal no histórico Git local esclarece quando a cadeia foi reescrita:
- No commit local e83dd94 (18/08/2026), o journal tinha 11 entradas e incluía 0004_financial_refactor e 0005–0010.
- No commit local 6eb9bc5 (19/08/2026), o journal passou a ter 15 entradas e listava 0004_cadastros_base e 0011–0020; 0005–0010 deixaram de constar.
- Em commits seguintes, as entradas 0021–0037 foram acrescentadas até o journal atual de 32 entradas.
- O histórico local também registra variantes históricas com prefixo 0004, incluindo 0004_commitments, 0004_financial_refactor e 0004_cadastros_base. No estado atual, somente 0004_cadastros_base.sql existe no diretório. A numeração repetida/reutilizada é incompatível com a expectativa de migrations imutáveis e identificadores únicos ao longo do tempo.

A migration 0014_restore_commitments_portable cria novamente commitments e commitment_attachments e adiciona campos de destinatários/prioridade/vínculo em notifications, sobrepondo parte do objetivo das migrations 0005–0008. Porém, a inspeção estática não encontrou em 0014 equivalência para:
- 0009_accounts_receivable_commitment.sql: adiciona accounts_receivable.compromisso_id;
- 0010_backfill_commitment_notification_links.sql: preenche vínculos de notificações legadas.

A coluna accounts_receivable.compromisso_id foi observada no catálogo PostgreSQL local consultado em etapa anterior, mas não está modelada no schema Drizzle atual conforme a reconciliação AST/catálogo já registrada. Isso demonstra que a coluna pode existir em um banco legado mesmo quando a cadeia corrente do journal não a cria; não prova que todos os ambientes tenham a mesma estrutura.

### 112.3 Reconciliando os hashes históricos sem tocar no banco

A auditoria anterior, documentada nas seções 18 e 43, registrou 39 linhas na tabela local drizzle.__drizzle_migrations e uma comparação SHA-256 na qual 22 dos 38 arquivos tinham correspondência e 16 não tinham. A faixa sem correspondência registrada é 0005–0020. Os IDs históricos observados estavam em duas faixas (1–17 e 50–71), diferentes dos índices 0–31 do journal atual.

Esses dados são resultados de uma consulta READ ONLY anterior. Nesta etapa, por restrição explícita, não houve reconexão nem leitura da tabela de histórico. Assim, os números históricos foram preservados como evidência anterior, não atualizados ou certificados novamente. O manifesto SHA-256 atual permite comparação futura controlada, mas não substitui a comparação com cada hash persistido por ambiente.

Interpretação:
1. 0005–0010 estão presentes no repositório, ausentes do journal atual e foram substituídas parcialmente por 0014; a equivalência semântica não é completa.
2. 0011–0020 estão no journal atual, mas constavam entre os hashes sem correspondência na observação local anterior. Não se pode assumir que Drizzle as reconheça como já aplicadas.
3. 39 linhas no histórico local versus 32 entradas no journal não significam automaticamente sete migrations pendentes; há reescrita histórica, IDs em faixas distintas e checksums divergentes.
4. Os arquivos 0026, 0027, 0030 e 0032 contêm transformações/backfills de dados; 0032/0033 incluem atualização de identidade/atribuição baseada em literal. 0034 remove um índice UNIQUE e cria índice não único. Não são scripts intercambiáveis nem seguros para reexecução avulsa.
5. O migrator atual importa o singleton DB, e drizzle.config.ts mantém fallback para variáveis SQL/POSTGRES e valores padrão. Não há gate de ambiente explícito ou verificação de checksum/pré-condição no entrypoint observado.

**Decisão:** bloquear db:migrate, Drizzle Kit generate/push e qualquer tentativa de “alinhar” journal/histórico em bancos existentes até obter snapshot e inventário por ambiente, reconciliar cada migration por checksum e efeito semântico, e aprovar um plano de baseline/forward-fix. Não inserir novamente 0005–0010 no journal nem executar 0014 ou backfills por tentativa. Para o sistema reconstruído, criar baseline novo, imutável e independente do legado; migrar dados por pipeline separado, com reconciliação e validação.

### 112.4 Preparação física do harness isolado — artefatos fora do repositório

Foi criado C:\\Temp\\nautilus-test-harness-prep, sem modificar o projeto, contendo:
- README.md: arquitetura-alvo, sequência de implementação, matriz de bloqueios e regras de isolamento.
- assert-test-env.ps1: preflight PowerShell fail-closed.
- test.env.example: exemplo sem credenciais reais.
- migration-sha256-manifest.txt: hashes atuais dos 38 SQL.

O preflight valida, sem abrir conexão:
- NAUTILUS_TEST_MODE=1;
- TEST_MAILER=memory, TEST_SESSION_STORE=memory e TEST_INTEGRATIONS=disabled;
- TEST_RUN_ID hexadecimal de oito caracteres;
- TEST_DATABASE_URL com host loopback, usuário nautilus_test e database nautilus_test_<run-id>;
- TEST_STORAGE_DIR contido em C:\\Temp\\nautilus-test-runs\\<run-id>;
- ausência de variáveis operacionais herdadas (DATABASE_URL, SQL_*, POSTGRES_*, SMTP_*).

Verificação executada no script: parser PowerShell com zero erros; execução sem configuração explícita retornou BLOCKED e exit code 2, com sete requisitos ausentes/inválidos. Nenhum valor de segredo foi exibido. O resultado demonstra comportamento fail-closed, não conectividade nem isolamento real.

**Limite importante:** o preflight não prova que o PostgreSQL seja efêmero, não verifica container/network e não abre conexão. Nenhum banco ou container foi criado. Não foram instalados Supertest/Testcontainers, não existe createApp/dependency injection no produto e nenhum handler HTTP foi exercitado. Portanto, a infraestrutura foi preparada em nível de scaffold e gate; o harness funcional ainda não está implementado.

### 112.5 Arquitetura e sequência para concluir os testes HTTP

A implementação futura deverá ocorrer em branch/cópia descartável, nunca no working tree operacional:
1. Separar createApp(deps) do startServer(); importar o app não pode abrir listener, criar pool, executar dotenv, criar sessão ou gravar arquivos.
2. Injetar DB/transaction, session store, storage, mailer, clock, logger e integrações externas.
3. Remover fallback para DATABASE_URL/POSTGRES_*/SQL_* no caminho de teste. O runner recebe exclusivamente TEST_DATABASE_URL e falha antes de criar pool se o gate não passar.
4. Criar PostgreSQL efêmero por execução, com DB/role exclusivos, rede isolada, container identificado pelo runner e teardown verificável. A identidade do destino deve ser validada pelo runner, não apenas por variável declarada.
5. Usar storage temporário por run-id, session store em memória, mailer fake e integrações bloqueadas.
6. Aplicar schema/migrations somente no DB recém-criado. Antes dos testes de domínio, validar catálogo esperado, versão, checksums e ausência de dados/objetos preexistentes.
7. Executar primeiro smoke de isolamento; depois suites HTTP de auth/ACL, cadastros, compromissos/biblioteca, financeiro, propostas, protocolos, OS, entrega e administração.
8. Exercitar concorrência com duas conexões no DB efêmero; backup/restore/wipe somente em DB/storage efêmeros.
9. Guardar JUnit/JSON, hashes de build/schema, logs redigidos e evidência de teardown; CI deve repetir o gate e falhar se qualquer variável operacional estiver herdada.

### 112.6 Resultado e critérios verificáveis

- Reconciliação estática: 38 SQL, 32 tags journal, seis SQL sem tag atual (0005–0010), cadeia histórica do journal alterada em commits locais, uma única snapshot, e sobreposição parcial 0005–0008 por 0014; a semântica de 0009/0010 não foi reproduzida na cadeia atual.
- Manifesto SHA-256: 38/38 arquivos incluídos e arquivo de manifesto criado fora do repositório.
- Harness: três artefatos de preparação mais manifesto criados fora do repositório; parser sem erros; preflight bloqueou com exit 2 quando não havia configuração explícita.
- Não executado: conexão ao banco, migration, seed, servidor, container, teste HTTP/E2E, instalação de dependência ou alteração de código/configuração do produto.
- Pendências PEND-073 e PEND-075 ampliadas conceitualmente por esta evidência; nenhum ID novo foi criado. O total permanece 196.

**Pronto quando (etapa 70):** a documentação identifica exatamente a lacuna 38/32/39, a reescrita histórica e os efeitos não equivalentes de 0005–0010/0014; o manifesto contém hashes dos 38 arquivos; o preflight externo passa na análise sintática e falha fechado sem configuração; nenhum ambiente operacional foi acessado ou alterado. A auditoria funcional permanece PARCIAL até a reconciliação por ambiente e a execução de testes HTTP em PostgreSQL comprovadamente efêmero.


## 113. Harness HTTP em cópia descartável, execução dos 127 handlers e reconciliação por objeto das migrations

### 113.1. Escopo da cópia e alterações de arquitetura exclusivamente temporárias

- Criada a cópia de trabalho em `C:\Temp\nautilus-http-isolated-20261209`, separada do repositório original e sem criar branch Git. O `.git`, diretório raiz `data`, `backups`, `uploads`, `.env*`, `dist`, `output` e outros artefatos operacionais foram excluídos. O diretório `src\data` foi copiado separadamente por conter código-fonte.
- As dependências já instaladas foram reutilizadas por junction para `node_modules`; nenhuma dependência foi instalada e nenhum package manifest do produto foi alterado.
- Backups internos à cópia foram criados antes das alterações em `server.ts`, `src/db/index.ts`, `src/db/drizzle.config.ts` e `src/server/mailer.ts`. Os hashes desses backups coincidem com os arquivos correspondentes do repositório original ao final da etapa.
- Na cópia, `server.ts` passou a exportar `createApp()`; `startServer()` ficou separado e o import não inicia listener quando `NAUTILUS_TEST_MODE=1`. O listener de teste é iniciado explicitamente em `127.0.0.1`.
- Em modo de teste, `src/db/index.ts` exige `TEST_DATABASE_URL` e `TEST_RUN_ID` de oito caracteres, valida host loopback, role `nautilus_test` e nome `nautilus_test_<run-id>`; rejeita variáveis operacionais herdadas (`DATABASE_URL`, `SQL_*`, `POSTGRES_*`, `SMTP_*`). Também exige `TEST_MAILER=memory`, `TEST_SESSION_STORE=memory` e `TEST_INTEGRATIONS=disabled`.
- O modo de teste usa o MemoryStore do Express e substitui `sendEmail` por coletor em memória. O modo de produção mantém o store PostgreSQL e o comportamento de envio já existente. Essas mudanças não foram copiadas de volta nem integradas ao produto.
- O runner `tests/http/run-http-audit.mjs` usa HTTP nativo do Node, extrai as declarações das rotas dos 21 módulos e exige contagem exata de 127. Não foi necessário instalar Supertest.

### 113.2. PostgreSQL efêmero e evidência de isolamento

- Container criado exclusivamente para esta execução: `nautilus-test-pg-a57fe8d2`, imagem `postgres:16-alpine`, com `--rm`, sem volume persistente e diretório de dados em `tmpfs` de 1 GiB. A inspeção Docker confirmou `AutoRemove=true`, `Mounts=[]` e o tmpfs configurado.
- Rede Docker dedicada: `nautilus-test-net-a57fe8d2`, subnet `10.254.6.0/24`, sem outros containers anexados. A porta do PostgreSQL foi publicada somente em `127.0.0.1:55446`; a aplicação HTTP de teste também escutou apenas em loopback.
- Banco criado vazio e exclusivo: `nautilus_test_a57fe8d2`. A role de aplicação `nautilus_test` foi criada com `NOSUPERUSER`, `NOCREATEDB` e `NOCREATEROLE`. CONNECT público foi revogado em `postgres`, `template1` e no banco de teste, concedendo-se CONNECT apenas à role de teste.
- O runner consultou a identidade do servidor e confirmou database, role, OID, endereço do servidor, flags de superusuário/CREATE DATABASE/CREATE ROLE e `has_database_privilege(..., 'postgres', 'CONNECT')=false`. Portanto, a aplicação não podia conectar ao banco administrativo `postgres`.
- A rede é bridge dedicada, não `internal`: a tentativa anterior de usar rede Docker `internal` comprovou que o host Windows não alcançava a porta publicada nesse modo. Assim, o isolamento confirmado é por rede dedicada, porta loopback, role sem privilégios administrativos, DB exclusivo e armazenamento tmpfs; **não se afirma bloqueio global de egress do container**. Nenhum SMTP ou integração externa foi configurado, e o mailer do processo foi substituído por fake em memória.
- O schema vazio foi provisionado com `drizzle-kit push` usando exclusivamente o schema Drizzle atual e a URL de teste. Isso **não executou os 38 arquivos SQL de migration**, não executou seed e não representa migração de produção.
- Após a coleta de evidências, o container foi parado e removido automaticamente e a rede dedicada foi removida. Relatório e metadados não secretos foram preservados em `C:\Temp\nautilus-test-runs\a57fe8d2\`.

### 113.3. Resultado dos probes HTTP e jornadas selecionadas

| Verificação | Resultado | Interpretação |
|---|---:|---|
| Declarações de rota enumeradas | 127/127 | Contagem conferida nos 21 módulos |
| Pares método/caminho únicos | 127/127 | Nenhuma duplicidade |
| Probes HTTP executados | 127/127 | Uma requisição por declaração |
| Probes sem resposta 5xx | 127/127 | Zero 5xx; respostas 4xx controladas, 404, 409 e 410 não são tratadas como sucesso funcional do fluxo |
| Jornadas selecionadas | 21/21 | Todos os asserts definidos pelo runner passaram |
| Testes unitários existentes | 22/22 | Executados novamente na cópia |
| TypeScript `--noEmit` | PASS | Sem erros |
| Build Vite + esbuild | PASS | Build produzido somente na cópia |

Jornadas exercitadas com dados sintéticos:

1. GET de saúde e negação de acesso sem sessão a clientes e resumo financeiro (401).
2. Login com senha inválida (401), login válido e leitura da sessão autenticada.
3. Criação de cliente e leitura posterior.
4. Criação e atualização de embarcação vinculada ao cliente.
5. Criação e atualização de tarefa vinculada à embarcação.
6. Criação de proposta e aceite transacional.
7. Leitura da OS criada pelo aceite.
8. Criação de protocolo interno em rascunho vinculado à OS e leitura posterior.
9. Leitura do recebível criado pelo aceite, baixa transacional, emissão de recibo e leitura do recebível após o pagamento.

O critério dos 127 probes é deliberadamente limitado: cada declaração recebeu uma requisição e nenhuma terminou em 5xx. Um handler que retornou 400 por payload inválido, 404 por entidade sintética inexistente ou 410 por rota legada foi sondado, mas isso não valida todos os seus ramos de negócio. As 21 jornadas validam somente os fluxos enumerados acima.

### 113.4. Alertas e limites de runtime

- Durante o fluxo de baixa do recebível foi observado aviso de depreciação do pacote `pg`: `Client.query()` foi chamado enquanto outra query do mesmo client ainda estava em andamento. O stack aponta para a sessão PostgreSQL do Drizzle; a inspeção estática encontrou `Promise.all` dentro da transação em `src/server/routes/receivables.ts` (consulta da proposta e embarcação). A associação é consistente com o aviso, embora o stack de depreciação não identifique sozinho a rota. O código atual serializa a fila de queries, mas o padrão deve ser substituído por consultas sequenciais na mesma transação antes da adoção de versões futuras do `pg` que removam esse comportamento.
- O build concluiu, mas emitiu aviso de chunk JavaScript acima de 500 kB. Não é falha de build; requer revisão de code-splitting/performance.
- Não foram cobertos: branches completos de todos os handlers; concorrência e idempotência sob carga; ACL por proprietário com múltiplos usuários e múltiplos recursos; upload/download real e bytes de storage; SMTP ou integrações externas; resposta externa de certificadora; aprovação final e entrega física; backup/restore/wipe com payload válido; browser/E2E visual; nem produção.
- O relatório JSON registra status por rota sem armazenar corpo de resposta ou credenciais: `C:\Temp\nautilus-test-runs\a57fe8d2\http-audit-report.json`. O metadata de isolamento está em `isolation-metadata.json` na mesma pasta. Os diretórios `uploads` e `backups` criados na cópia permaneceram sem arquivos.

### 113.5. Matriz documental de 38 migrations: arquivo → journal → snapshot → schema → efeito

A reconciliação foi feita estaticamente, lendo SQL, journal, snapshot e schema Drizzle na cópia. O resultado não afirma quais migrations foram aplicadas em produção.

- Existem 38 arquivos SQL numerados continuamente de `0000` a `0037`.
- O journal atual contém 32 entradas (índices 0–31), com tags `0000–0004` e `0011–0037`. Os seis arquivos `0005–0010` existem, mas não têm tag no journal atual.
- Existe somente `meta/0000_snapshot.json`; não há cadeia de snapshots para as migrations posteriores.
- O schema Drizzle declara 46 tabelas. A inspeção READ ONLY anterior do banco PostgreSQL local encontrou 48 tabelas físicas, com `financial_status_history` e `user_sessions` fora do schema Drizzle. `user_sessions` é criada pelo store PostgreSQL de sessão em runtime.
- A matriz abaixo resume o efeito principal de cada arquivo. “Snapshot —” significa que não há snapshot individual posterior; não significa que o arquivo não tenha sido aplicado em algum ambiente.

| Migration | Journal | Efeito estático principal | DML/backfill | Divergência observada no schema Drizzle |
|---|---|---|---|---|
| `0000_grey_nocturne` | Sim; snapshot 0000 | Baseline: app_configs, clients, critical_pendings, financial_entries, proposals, protocols, tasks, users, vessels | Não | Snapshot inicial único |
| `0001_restore_ai_studio_fields` | Sim | Campos de users, vessels, tasks e proposals | Não | Sem divergência de colunas detectada |
| `0002_os_flow` | Sim | deliveries, document_versions, documents, external_responses/submissions, notifications, os_events, schedules, service_order_items/service_orders e campos correlatos | Não | Sem divergência de colunas detectada |
| `0003_proposal_flow` | Sim | accounts_receivable, financial_entries, payments, proposal_acceptances/deliveries e receipts | Não | Sem divergência de colunas detectada |
| `0004_cadastros_base` | Sim | certifiers, clients e vessels | Não | Sem divergência de colunas detectada |
| `0005_commitments` | **Não** | Cria commitments e commitment_attachments | Não | Ausência de tag no journal atual |
| `0006_commitment_recipients` | **Não** | Adiciona destinatários a commitments | Não | Ausência de tag no journal atual |
| `0007_notification_priority` | **Não** | Adiciona prioridade a notifications | Não | Ausência de tag no journal atual |
| `0008_notification_commitment_link` | **Não** | Adiciona vínculo de compromisso a notifications | Não | Ausência de tag no journal atual |
| `0009_accounts_receivable_commitment` | **Não** | Adiciona vínculo de compromisso a accounts_receivable | Não | `accounts_receivable.compromisso_id` ausente do schema Drizzle |
| `0010_backfill_commitment_notification_links` | **Não** | Liga notificações legadas aos compromissos correspondentes | UPDATE | Ausência de tag no journal atual; backfill não é reproduzido por 0014 |
| `0011_operational_gaps` | Sim | embarcacoes_ids em proposals e técnico responsável em service_order_items | Não | Sem divergência de colunas detectada |
| `0012_annual_renewals` | Sim | renovacao_de_id em proposals | Não | Sem divergência de colunas detectada |
| `0013_item_reports` | Sim | Campos de relatório em service_order_items | Não | Sem divergência de colunas detectada |
| `0014_restore_commitments_portable` | Sim | Recria commitments/attachments e campos de notifications de forma portátil | Não | Reconstituição parcial; não inclui 0009 nem backfill 0010 |
| `0015_services_and_proposal_discount` | Sim | Cria services e adiciona desconto em proposals | INSERT de serviços padrão | Sem divergência de colunas detectada |
| `0016_service_order_delivery_fields` | Sim | Campos de impressão em deliveries | Não | Sem divergência de colunas detectada |
| `0017_document_version_pdf_url` | Sim | pdf_url em document_versions | Não | Sem divergência de colunas detectada |
| `0018_service_order_commercial_number` | Sim | Normaliza/atribui número comercial de OS | UPDATE | Backfill precisa ser preservado no baseline novo |
| `0019_service_order_item_comments` | Sim | Cria comentários de itens e índice | Não | Sem divergência de colunas detectada |
| `0020_service_item_scheduling` | Sim | Campos de agendamento em service_order_items | UPDATE | Backfill precisa ser preservado no baseline novo |
| `0021_financial_refactor` | Sim | financial_attachments, issuer_id e financial_status_history | Não | financial_status_history não está modelada no Drizzle |
| `0022_financial_operations` | Sim | accounts_payable, financial_categories, financial_suppliers e campos financeiros | INSERT/UPDATE | Sem divergência de colunas detectada |
| `0023_document_library` | Sim | document_library_audit, files e folders com índices | Não | Sem divergência de colunas detectada |
| `0024_security_hardening` | Sim | password_reset_expires_at em users | Não | Sem divergência de colunas detectada |
| `0025_integrated_protocol_workflow` | Sim | dispatches, responses, attachments, documents, events e campos de protocols | UPDATE | Sem divergência de colunas detectada |
| `0026_backfill_integrated_protocol_history` | Sim | Migra histórico legado para o workflow integrado de protocolos | INSERT/UPDATE | Backfill dependente de dados existentes |
| `0027_unify_receivable_payments` | Sim | Liga payments a financial_entries e adiciona flag ativo | INSERT/UPDATE | Campos financial_entry_id e ativo estão modelados |
| `0028_normalize_receivable_payment_links` | Sim | Normaliza vínculos entre payments e financial_entries | UPDATE | Backfill dependente de dados existentes |
| `0029_financial_reconciliation_status` | Sim | situacao_conciliacao em financial_entries | UPDATE | Sem divergência de colunas detectada |
| `0030_reconcile_new_unlinked_income` | Sim | Reconcilia receitas sem vínculo entre recebíveis, pagamentos, ledger e embarcações | INSERT/UPDATE | Backfill dependente de dados existentes |
| `0031_protocol_guided_dispatch` | Sim | Campos de despacho e dados de certificadora | UPDATE | Cinco campos de certifiers ausentes: portal_url, setor_destinatario, endereco, canal_preferencial e instrucoes_protocolo |
| `0032_delivery_final_validation` | Sim | approved_document_files, delivery_dispatches/documents, os_finalization_reviews e campos de deliveries | INSERT/UPDATE | Backfill inclui atribuição condicional de papel baseada em identificador literal; não reproduzir sem parametrização |
| `0033_assign_delivery_roles` | Sim | Atribui responsável de entrega quando a seleção de usuário ativo é inequívoca | UPDATE | Backfill depende da cardinalidade de usuários ativos elegíveis |
| `0034_delivery_supplemental_documents` | Sim | Permite documentos suplementares removendo índice UNIQUE e criando índice não único | Não | A unicidade de negócio precisa ser garantida por lock/idempotência no handler |
| `0035_user_theme_preference` | Sim | theme_preference em users | Não | Sem divergência de colunas detectada |
| `0036_list_query_indexes` | Sim | Índices de listagem em contas, clientes, biblioteca, ledger, notificações, pagamentos, propostas, protocolos, OS e vessels | Não | Sem divergência de colunas detectada |
| `0037_client_responsavel` | Sim | responsavel em clients | Não | Sem divergência de colunas detectada |

A contagem estática identifica 14 arquivos com DML: `0010`, `0015`, `0018`, `0020`, `0022`, `0025`, `0026`, `0027`, `0028`, `0029`, `0030`, `0031`, `0032` e `0033`. Eles exigem estratégia de backfill e validação de cardinalidade/estado, não apenas criação de tabelas.

### 113.6. Reconciliação semântica e decisão segura

1. O journal foi reescrito historicamente: os commits locais já documentados mostram uma cadeia antiga com `0004_financial_refactor` e `0005–0010`, seguida por reescrita para `0004_cadastros_base` e `0011–0020`. Também há variantes históricas com identificador `0004`; migration não deve ser tratada como arquivo mutável nem como sequência numérica suficiente.
2. `0014_restore_commitments_portable` recupera parte do objetivo de `0005–0008`, mas não reproduz a coluna `accounts_receivable.compromisso_id` de `0009` nem o backfill de `0010`. Reintroduzir tags ausentes ou executar `0014` por tentativa pode duplicar efeitos ou deixar ambientes divergentes.
3. `0021` cria `financial_status_history`, ausente do schema Drizzle atual; a auditoria anterior não encontrou consumidor, trigger ou função correspondente no schema `public`. Sua retenção/uso precisa de decisão antes de baseline novo.
4. `0031` está no journal, mas os cinco campos de certificadoras citados na matriz não estão no schema Drizzle. O schema atual não é uma representação completa de todos os efeitos históricos.
5. A observação READ ONLY anterior registrou 39 linhas em `drizzle.__drizzle_migrations`, 22 hashes correspondentes e 16 sem correspondência entre os 38 arquivos, concentrados em `0005–0020`. Essa leitura não foi repetida nesta etapa. Não se interpreta a diferença como número de migrations pendentes e não se infere qualquer estado de produção.
6. Nenhuma migration SQL, seed, `db:migrate`, Drizzle Kit push em banco existente, restore ou wipe foi executado. O único `drizzle-kit push` foi contra o banco novo e descartável descrito em 113.2.
7. Decisão técnica: não tentar reparar a cadeia histórica por edição do journal, reintrodução de tags ou execução oportunista de arquivos. A reconstrução deve produzir baseline novo, plano de backfill versionado, verificação por ambiente (hash + efeito semântico), backup restaurável e forward-fix aprovado.

### 113.7. Estado de entrega e critério de pronto

- Entregue: cópia isolada com app factory e gates de teste; PostgreSQL efêmero comprovado e já removido; 127/127 probes sem 5xx; 21/21 jornadas selecionadas; 22/22 unit tests; TypeScript e build aprovados; matriz documental de 38 migrations e diferenças de schema registradas.
- Preservado: código, configuração, migrations, banco, dados operacionais, histórico Git, remotos, serviços e containers do Nautilus original. Os hashes dos quatro arquivos de código comparados com os backups da cópia permaneceram idênticos; o diff de código/configuração/migrations no repositório original permaneceu vazio.
- PENDs existentes ampliadas: PEND-073 e PEND-075. Nenhum ID novo foi criado; o total permanece 196.
- **Pronto quando (etapa 71):** o ambiente descartável foi comprovado por identidade PostgreSQL, role sem privilégios, rede dedicada, porta loopback, ausência de volume e tmpfs; cada um dos 127 pares método/caminho recebeu probe; as 21 jornadas listadas passaram; testes unitários, TypeScript e build passaram; a matriz 38/38 foi reconciliada com journal/snapshot/schema; container e rede temporários foram removidos.
- **Classificação final da auditoria: PARCIAL.** Os resultados comprovam os caminhos exercitados em cópia, mas não substituem cobertura de todos os ramos/ACLs, concorrência, storage e integrações reais, E2E visual, nem validação autorizada do banco de produção. Nenhuma conclusão sobre produção é feita.

## 114. Ampliação de runtime HTTP — ACL por recurso, concorrência e ciclo integrado de protocolo e entrega

### 114.1. Escopo, cópia e prova do ambiente descartável

A ampliação foi executada exclusivamente na cópia C:\Temp\nautilus-http-isolated-20261209, sem integrar alterações temporárias ao repositório original. O runner HTTP foi ampliado apenas nessa cópia para criar dois técnicos sintéticos, exercitar autorização por recurso, simular uploads e percorrer um ciclo externo de protocolo até a conclusão administrativa da OS.

Execução final identificada por run-id=f5a91c2e:
- Container próprio: nautilus-http-audit-pg-f5a91c2e, imagem postgres:16-alpine, opção --rm.
- Rede bridge dedicada: nautilus-http-audit-net-f5a91c2e, subnet 10.254.77.0/24, com exatamente um container anexado durante a execução.
- Publicação PostgreSQL limitada a 127.0.0.1:55452; o endereço interno observado foi 10.254.77.2/32.
- Banco: nautilus_test_f5a91c2e, OID 16385; role nautilus_test com rolsuper=false, rolcreatedb=false, rolcreaterole=false e has_database_privilege(...,'postgres','CONNECT')=false.
- docker inspect confirmou AutoRemove=true, Mounts=[] e diretório de dados em tmpfs de 1 GiB.
- O banco foi criado vazio e recebeu somente o schema atual via drizzle-kit push --config=src/db/drizzle.config.ts. Nenhum dos 38 arquivos SQL de migration, seed, restore de dados ou dump operacional foi executado.
- Mailer em memória, session store MemoryStore e integrações desabilitadas. Os uploads sintéticos do app ficaram sob process.cwd()/uploads dentro da cópia descartável; C:\Temp\nautilus-test-runs\f5a91c2e foi usado para o relatório e artefatos da execução. O teste de envio de e-mail do protocolo foi interceptado pelo mailer fake; nenhum SMTP ou destinatário externo foi acionado.
- A rede era dedicada, mas não internal; portanto não se afirma bloqueio global de egress. O isolamento demonstrado é por rede exclusiva, porta loopback, banco/role dedicados, privilégios mínimos, tmpfs, ausência de volumes e integrações/mailer desabilitados.
- Após a coleta, o container --rm e a rede foram removidos. Verificação posterior: container e rede temporários ausentes. Os containers operacionais osvaldo-naval-app-1 e osvaldo-naval-postgres-1 permaneceram em execução e não foram reiniciados ou inspecionados internamente.

Relatório JSON sem URL de conexão ou credenciais: C:\Temp\nautilus-test-runs\f5a91c2e\http-audit-report.json. Os arquivos de runner, patches, backups e orquestração ficaram em C:\Temp\nautilus-http-isolated-20261209\tests\http, fora do produto original.

### 114.2. Reexecução dos probes e interpretação correta da cobertura

- 127/127 pares método/caminho únicos foram novamente sondados; 0 duplicidades e 0 respostas 5xx nos probes.
- Distribuição das respostas dos 127 probes: 47 × 200, 1 × 201, 28 × 400, 46 × 404, 1 × 405, 1 × 409 e 3 × 410.
- As respostas 400/404/405/409/410 são resultados de probes genéricos sem payload/estado prévio ou rotas legadas. O critério do probe é ausência de exceção 5xx, não sucesso funcional. Portanto, 127/127 probes aprovados não significa que 127 jornadas de negócio foram aprovadas.
- As 21 jornadas selecionadas do runner anterior foram repetidas e permaneceram 21/21 aprovadas. Elas continuam sendo uma seleção, não uma prova exaustiva de todos os ramos.
- O runner ampliado adicionou 39 verificações de cenário: 32 corresponderam ao resultado esperado e 7 falharam deliberadamente asserções de segurança/atomicidade, reproduzindo problemas reais descritos abaixo.
- O relatório contém expandedScenarioTests=39, expandedScenarioPassed=32, expandedScenarioFailed=7 e securityFindings=7. As falhas não foram mascaradas como sucesso.

### 114.3. Achados reproduzidos de autorização e isolamento por recurso

| Cenário sintético | Resultado observado | Resultado esperado | Conclusão |
|---|---:|---:|---|
| Técnico B abre pasta pertencente ao técnico A em GET /api/document-library/folders/:id | 200 | 403 | ACL por proprietário ausente no detalhe da pasta |
| Técnico B baixa conteúdo de arquivo do técnico A em GET /api/document-library/files/:id/content | 200 | 403 | Conteúdo de arquivo de outro proprietário foi acessível |
| Técnico B consulta GET /api/document-library/overview | 200 e pasta alheia presente | Pasta não listada | Overview enumera pastas/arquivos de outro proprietário |
| Técnico B baixa arquivo genérico enviado pelo técnico A em GET /api/upload/files/:filename | 200 | 403 | A autenticação é exigida, mas não há ACL por proprietário/recurso |
| Técnico B consulta detalhe de protocolo associado a outra OS em GET /api/protocols/:id | 200 | 403 | Leitura de protocolo alheio reproduzida apesar do guard de módulo |
| Técnico B consulta detalhe de OS atribuída ao técnico A em GET /api/service-orders/:id | 403 | 403 | Neste cenário, a rota de detalhe da OS negou acesso; isso não encerra a revisão de ACL dos demais endpoints/relacionamentos |

Os dois técnicos tinham sessões válidas e acesso ao módulo necessário; a diferença era o proprietário/atribuição do recurso. Os arquivos eram sintéticos e foram gravados somente no storage da cópia. Os cenários de overview, pasta, conteúdo e upload genérico reproduziram exposição entre proprietários; a leitura cruzada de protocolo também foi confirmada. A leitura cruzada de detalhe de OS foi negada neste cenário específico.

**Implicação:** o guard global por módulo não substitui ACL por proprietário, OS, participação ou atribuição. Corrigir o perímetro de leitura/download e aplicar a mesma política ao overview, pastas, conteúdo, protocolos, busca e demais agregações. Evidência adicionada às pendências existentes PEND-155, PEND-067, PEND-177 e PEND-178; nenhum ID novo.

### 114.4. Concorrência financeira e transições repetidas

- Foi criada uma proposta/aceite sintéticos de R$ 1.000,00 no banco efêmero.
- Duas requisições simultâneas de pagamento parcial de R$ 600,00 foram enviadas para o mesmo recebível.
- Resultado: uma baixa respondeu 201 e a concorrente respondeu 400; a soma persistida foi R$ 600,00, sem ultrapassar o saldo original.
- Este teste confirma o comportamento do par concorrente exercitado e é compatível com o advisory lock/transação já observado. Não constitui teste de carga, stress, deadlock ou concorrência em múltiplas instâncias.

Foi reproduzida uma falha distinta de idempotência de entrega:
- O técnico responsável iniciou uma entrega e recebeu 200.
- A mesma chamada foi repetida no mesmo estado em_entrega e recebeu novamente 200, quando a expectativa de transição única era 409 ou uma resposta idempotente sem novo evento.
- O helper isDeliveryActionPending considera em_entrega um estado ainda acionável; a rota insere novo evento a cada chamada. A repetição pode duplicar histórico/notificações e precisa de chave idempotente ou transição condicional/lock.
- A remessa final, em contraste, foi aceita uma vez (201) e a repetição foi rejeitada (409). A confirmação de despacho de protocolo repetida retornou 409; a resposta externa repetida retornou 400; o arquivo final repetido retornou 409.

Evidência adicionada às pendências existentes PEND-189 e PEND-178. A concorrência financeira exercitada passou; a idempotência de início de entrega falhou.

### 114.5. Ciclo sintético completo de protocolo e entrega

Foi criado um segundo cenário sintético independente, com OS sem recebível, um serviço concluído, documento técnico e uma versão com revisão/aprovação técnica concluídas. A sequência HTTP executada foi:

1. Criar protocolo externo com documento selecionado: 201.
2. Enviar termo por e-mail usando mailer fake em memória e endereço example.invalid: 200, sem SMTP real.
3. Confirmar despacho com canal e comprovante sintéticos: 200.
4. Repetir a confirmação do despacho: 409.
5. Registrar resposta externa aprovado com anexo sintético e documento afetado: 200.
6. Repetir a resposta externa: 400, sem duplicar a transição.
7. Anexar arquivo final aprovado: 200.
8. Repetir o arquivo final: 409.
9. Confirmar criação da tarefa de entrega com estado pendente e responsável elegível.
10. Iniciar a entrega pelo técnico atribuído: 200.
11. Registrar remessa final com o arquivo aprovado, recebedor, destino e comprovante sintéticos: 201.
12. Repetir a remessa final: 409.
13. reconcileOsReadiness avançou a OS para validacao_final após todos os pré-requisitos sintéticos.
14. Aprovação administrativa da validação final: 200; estado persistido da OS: concluida.

**Conclusão limitada:** o caminho positivo de protocolo → resposta externa aprovada → arquivo final → entrega final → validação administrativa foi exercitado e concluiu no banco descartável. Isso não valida integração com certificadora, validade jurídica dos comprovantes, bytes reais de PDFs, assinatura digital, envio externo ou todas as variantes de exigência/correção/reabertura.

O cenário adicional de devolução da validação final continuou respondendo 409, conforme a limitação já registrada: o ramo devolver retorna antes de executar a atualização esperada. A decisão de negócio e a implementação da reabertura permanecem pendentes.

### 114.6. Backup, restore e wipe — resultados e limites

- GET /api/settings/data/backup respondeu 200 no banco sintético. O teste não certificou round-trip completo nem integridade de todos os bytes/objetos.
- POST /api/settings/data/wipe foi invocado somente no banco descartável com role sem privilégios elevados. A transação falhou em SET session_replication_role = 'replica' com permissão negada (42501), como esperado para a role restrita.
- Apesar da falha transacional, o arquivo sintético da Biblioteca de Documentos já havia sido removido antes da transação. A resposta HTTP foi 500, o estado de banco não foi limpo pelo wipe e o arquivo físico foi perdido. É uma reprodução direta de efeito parcial filesystem/DB; não houve exclusão de arquivo real.
- POST /api/settings/data/restore recebeu fixture sintética válida { users: [] } e respondeu 200, truncando users e registros dependentes somente no banco descartável. Isso prova a execução do handler com fixture, não um backup→restore integral validado.
- Não foi concedido SUPERUSER à role de teste para forçar o wipe a concluir. Nenhum privilégio de produção foi alterado. O wipe bem-sucedido permanece não testado.

O resultado reforça PEND-067 e PEND-189: filesystem e banco precisam de staging, transação/outbox, compensação/reconciliação e teardown seguro. O endpoint de wipe deve validar capacidade antes de remover bytes e oferecer atomicidade observável.

### 114.7. Avisos de execução

- Reexecutados na cópia após a ampliação: npm test 22/22 pass, 0 fail; TypeScript tsc --noEmit PASS; npm run build PASS. Vite transformou 2.549 módulos e o esbuild gerou dist/server.cjs; permaneceu o aviso de chunk principal com 834,83 kB (>500 kB).

- O aviso do connect.session() MemoryStore é esperado no harness e não representa uso do store em produção.
- O driver pg emitiu novamente depreciação por Client.query() chamado enquanto outra query ainda está em execução. O stack aponta Drizzle/PostgreSQL; a hipótese estática já registrada é Promise.all dentro da transação de recebíveis em src/server/routes/receivables.ts. Sequenciar queries dependentes dentro da mesma transação e retestar.
- A segunda resposta externa duplicada gera log INVALID_STATE no catch da rota embora o HTTP esperado seja 400; o log de erro pode ser rebaixado para evento de domínio esperado, sem ocultar erros inesperados.
- O wipe emitiu erro 42501 por falta de privilégio de session_replication_role. Esse bloqueio é coerente com a role least-privilege e foi preservado.

### 114.8. Integridade do repositório original e pendências

- Alterações de arquitetura e de runner permaneceram exclusivamente em C:\Temp\nautilus-http-isolated-20261209. Não houve cherry-pick, cópia de volta, merge, commit ou alteração no branch original.
- Nenhuma migration SQL, seed, banco operacional, dump, upload real, .env, credencial ou dado pessoal foi lido ou alterado nesta etapa.
- Nenhum remoto GitHub foi consultado; histórico Git não foi reescrito.
- Containers e rede temporários foram removidos. Os containers operacionais observados antes/depois permaneceram running.
- Git status do repositório original continuou limitado a M DEPLOY.md (pré-existente e não tocado), ?? ESTADO.md e ?? PLANO-RECONSTRUCAO-osvaldo-naval.md. O diff filtrado para código, configuração, migrations, Docker e ignore permaneceu vazio.
- Pendências existentes ampliadas com evidência de runtime: PEND-055, PEND-067, PEND-155, PEND-177, PEND-178 e PEND-189. Nenhum ID novo; total continua 196.
- Verificador estrutural oficial executado após a edição: exit 0; 7.827 linhas; 114 seções e 114 entradas no sumário; 196 IDs PEND únicos sem lacunas; 48 tabelas no dicionário; duplicações históricas PEND-001 a PEND-012 preservadas; métricas históricas aprovadas.
- git diff --check: exit 0; único aviso LF→CRLF refere-se a DEPLOY.md, modificação pré-existente e não tocada. Os documentos PLANO e ESTADO ficaram com zero linhas de trailing whitespace.
- Git status final: M DEPLOY.md (pré-existente), ?? ESTADO.md e ?? PLANO-RECONSTRUCAO-osvaldo-naval.md. Diff filtrado de código/configuração/migrations/Docker/ignore vazio.
- SHA-256 dos quatro arquivos originais server.ts, src/db/index.ts, src/db/drizzle.config.ts e src/server/mailer.ts coincidiu com os backups pré-isolamento da cópia. O relatório JSON não contém URL de conexão nem marcadores de credenciais; container/rede de teste ausentes após cleanup.

### 114.9. Critério de pronto e classificação

**Pronto quando (etapa 72):**
- ambiente PostgreSQL efêmero comprovado por identidade, OID, role restrita, privilégio negado ao banco administrativo, rede dedicada, porta loopback, tmpfs, ausência de volumes e teardown confirmado;
- 127/127 probes e 21/21 jornadas repetidos, com resultados e limitações explicitados;
- 39 cenários adicionais registrados, com 32 resultados esperados e sete falhas reproduzidas sem mascaramento;
- ciclo sintético positivo de protocolo/entrega concluído até concluida;
- concorrência financeira do cenário exercitado sem sobrepagamento;
- evidências de ACL e atomicidade anexadas às PENDs existentes;
- plano, checkpoint e verificador estrutural atualizados para 114 seções e 114 entradas no sumário, mantendo 196 IDs únicos e 48 tabelas no dicionário;
- código, banco, dados operacionais, histórico e deploy originais inalterados.

**Classificação da auditoria: PARCIAL — avançou a cobertura de runtime isolado, mas não é auditoria integral nem aceite de produção.** Permanecem sem cobertura: todos os ramos dos 127 handlers, ACL completa por papel/owner/OS/equipe, concorrência sob carga e múltiplas instâncias, storage real/antivírus/MIME/bytes, SMTP e integrações reais, browser E2E, backup/restore round-trip, wipe bem-sucedido com política privilegiada, reconciliação de migrations por ambiente, validação autorizada de produção e contenção de dados/segredos versionados. Nenhum desses itens é presumido como aprovado.

## 115. Fechamento da fase segura — base de reconstrução, direção de UX e decisões reservadas

### 115.1. Declaração de encerramento e critério de verdade

Esta seção encerra a **fase segura da engenharia reversa documental e de runtime isolado**. O encerramento significa que foi consolidada a base AS-IS/TO-BE disponível dentro dos limites autorizados, que os contratos declarados foram inventariados e que uma seleção ampliada de jornadas foi exercitada em ambiente descartável. Não significa auditoria funcional integral, aceite do produto, autorização para migrar dados, aprovação do proprietário, nem certificação de produção.

A reconstrução deve partir do documento completo, não de uma leitura isolada da seção mais recente. Preservar os fluxos e invariantes de negócio observados, corrigir os achados confirmados e revalidar cada comportamento com testes de domínio, integração, contrato e E2E. Não reproduzir automaticamente defeitos, estados legados, tabelas órfãs ou contratos sem consumidor.

### 115.2. Base quantitativa consolidada

| Dimensão | Estado consolidado | Interpretação |
|---|---:|---|
| Seções numeradas e sumário | 115 / 115 | Sequência estrutural documentada |
| Pendências únicas | 196 (PEND-001 a PEND-196) | Não significa 196 resolvidas |
| Tabelas do dicionário físico local | 48 | Observação histórica/local, não schema de produção |
| Módulos HTTP | 21 | Inventário estático |
| Handlers declarados e contratos estáticos | 127 / 127 | Contrato declarado, não cobertura de todos os ramos |
| Probes método/caminho | 127 / 127 | Zero 5xx nos probes genéricos |
| Jornadas selecionadas | 21 / 21 | Passaram no harness descartável |
| Cenários adicionais | 39 | 32 resultados esperados; 7 falhas reproduzidas |
| Testes unitários | 22 / 22 | Passaram na cópia de teste |
| TypeScript e build | PASS / PASS | Na cópia; aviso de chunk acima de 500 kB permanece |
| Migrations SQL | 38 arquivos | Reconciliação semântica por ambiente ainda pendente |

Os 7 cenários que falharam asserções são achados confirmados e permanecem abertos. Os 127 probes sem 5xx não equivalem a 127 testes funcionais aprovados. Os 21 caminhos positivos não cobrem todas as variantes de estado, perfil, concorrência ou integração.

### 115.3. Direção de reconstrução — produto, arquitetura e qualidade

- **Identidade do produto:** preservar o nome empresarial/identidade verbal “Osvaldo Naval” e a referência de produto “Nautilus” conforme decisão final de marca. A nova logomarca, paleta, tipografia e sistema visual são possibilidades de redesign, não aprovações existentes. Não reutilizar automaticamente ativos antigos sem avaliação de direitos, legibilidade e adequação.
- **Arquitetura:** adotar a direção de monólito modular descrita na seção 22/110, com fronteiras de domínio explícitas, camadas de apresentação/aplicação/domínio/infraestrutura, contratos tipados, validação no servidor, autorização por recurso e persistência transacional. Evitar microserviços prematuros; extrair serviços somente quando escala, isolamento ou operação justificarem.
- **Domínios:** separar Comercial/Propostas, Clientes e Embarcações, Ordens de Serviço, Execução Técnica e Documentos, Protocolos Externos, Entregas, Financeiro/Ledger, Compromissos/Agenda, Biblioteca Documental, Identidade/Acesso, Notificações e Administração. Cada domínio deve possuir invariantes, comandos, consultas, eventos e política de acesso explícitos.
- **Dados:** definir modelo canônico novo e migrações versionadas a partir de baseline revisado. Usar tipos monetários exatos, constraints/índices que reflitam invariantes, chaves idempotentes para comandos repetíveis, auditoria append-only onde aplicável e estratégia de arquivos com staging/compensação. Não transportar cegamente schema, migrations ou registros legados.
- **Integrações:** encapsular SMTP, storage, assinatura, certificadoras e canais de comunicação em adaptadores. Em teste, usar fakes e contratos; em produção, habilitar por configuração segura, observabilidade, retry/outbox e reconciliação.
- **Qualidade:** exigir matriz papel × recurso × ação; testes de autorização negativa; invariantes financeiros; concorrência e idempotência; ciclo completo de OS/protocolo/entrega; round-trip de backup/restore; testes de arquivos sintéticos; E2E desktop/mobile; acessibilidade; performance e recuperação operacional.
- **Migração:** manter o legado read-only até existir inventário de dados autorizado, mapeamento origem/destino, classificação de PII/segredos, plano de reconciliação, backup restaurável, ensaio de migração, rollback e aceite formal. Nenhum corte ou sincronização é autorizado por este documento.

### 115.4. Direção de UX/UI e design system proposto

A interface nova deve ser concebida como ERP operacional moderno, não como simples troca de cores. Direção recomendada, ainda sujeita a validação do proprietário e usuários:

1. **Hierarquia e navegação:** shell consistente com navegação lateral recolhível, cabeçalho contextual, breadcrumbs, busca global com escopo autorizado e ações primárias previsíveis. Agrupar por jornada e papel, sem esconder capacidades críticas em menus inconsistentes.
2. **Dashboard por papel:** visão executiva com pipeline e indicadores financeiros; visão técnica com OS atribuídas, agenda, bloqueios e documentos; visão comercial com propostas/renovações; visão de entrega com tarefas e remessas. Todos os cartões devem abrir a lista filtrada que fundamenta o indicador.
3. **OS como dossiê central:** timeline auditável e progressiva, status com significado inequívoco, checklist de pré-requisitos, documentos/versionamento, protocolos, exigências, entrega e situação financeira. Exibir bloqueios com causa, responsável e próxima ação.
4. **Fluxos guiados:** propostas → aceite → OS; execução → revisão/aprovação → protocolo; resposta/exigência → correção → novo envio; arquivo final → entrega → validação; financeiro com baixa/estorno e recibos. Mostrar etapas concluídas, pendentes e bloqueadas sem permitir transições inválidas.
5. **Tabelas e formulários:** filtros persistentes, paginação real, ordenação, colunas configuráveis, estados vazios úteis, validação inline, confirmação proporcional ao risco e prevenção de perda de formulário. Evitar polling integral e atualizações otimistas sem rollback.
6. **Feedback e rastreabilidade:** estados de carregamento, sucesso, falha recuperável, conflito e operação em andamento; mensagens com linguagem de negócio; histórico de alterações e autoria visíveis conforme permissão. Não confundir “solicitado”, “enviado”, “recebido” e “confirmado”.
7. **Visual:** estética profissional e técnica, alto contraste, superfícies neutras, tipografia legível, densidade informacional controlada, ícones consistentes e cores semânticas acessíveis. Paleta escura/naval pode ser explorada como direção criativa, mas cor primária, logomarca e tema claro/escuro dependem de validação; não há identidade visual aprovada nesta auditoria.
8. **Responsividade e acessibilidade:** desktop como estação operacional de alta densidade; tablet para execução em campo; celular para consulta, agenda, captura e confirmação. WCAG 2.2 AA como alvo, navegação por teclado, foco visível, labels, contraste e alvos de toque adequados.
9. **Sistema de design:** tokens de cor, tipografia, espaçamento, raio, elevação, estados, breakpoints e componentes reutilizáveis; documentar padrões e critérios de uso antes de multiplicar telas.

### 115.5. Decisões reservadas ao proprietário — não presumidas

| Decisão | Recomendação técnica para avaliação | Situação |
|---|---|---|
| Nome empresarial, marca e logomarca final | Preservar “Osvaldo Naval” e “Nautilus” como nomes de referência até aprovação; propor identidade nova em etapa de design | Não aprovado nesta auditoria |
| Paleta, tipografia e tema | Apresentar alternativas com protótipo e teste de contraste | Não aprovado |
| Papéis e escopos de acesso | Aprovar matriz formal por papel, recurso, ação, OS, equipe e propriedade | Decisão de negócio pendente |
| Regras financeiras | Formalizar ledger, competência, estorno, baixa parcial, recibo, arredondamento e fechamento | Decisão de negócio pendente |
| Regras de OS/protocolo/entrega | Validar transições, devolução, reabertura, idempotência, evidências e responsáveis | Decisão de negócio pendente |
| Política de agenda e compromissos | Definir visibilidade, delegação, destinatários e limites por equipe | Decisão de negócio pendente |
| Retenção, auditoria e eliminação | Definir retenção legal, trilha imutável, anonimização e exclusão autorizada | Decisão jurídica/operacional pendente |
| Migração e corte | Aprovar origem, janela, reconciliação, rollback e aceite | Não autorizado |
| Integrações externas | Aprovar fornecedores, credenciais, escopos, dados compartilhados e contingência | Não autorizado |
| Ambiente e produção | Identificar ambientes oficiais e autorizar plano específico de validação | Não confirmado |

Nenhuma escolha visual ou de regra de negócio nesta seção deve ser interpretada como consentimento do proprietário.

### 115.6. Limites que permanecem parciais ou bloqueados

- **Runtime:** nem todos os ramos dos 127 handlers foram exercitados. Permanecem variantes de perfis, estados, erros, concorrência sob carga, múltiplas instâncias, limites de taxa e recuperação.
- **Segurança:** os sete achados de ACL/idempotência/atomicidade permanecem sem correção no produto original. A matriz completa de autorização e a contenção sensível de artefatos versionados exigem escopo e autorização próprios; nenhum segredo ou dado pessoal foi aberto nesta fase.
- **Persistência e arquivos:** backup→restore integral, verificação de bytes, antivírus/MIME real, staging e compensação filesystem/DB não foram certificados. O wipe bem-sucedido com política privilegiada não foi executado.
- **Migrations:** 38 arquivos e journal foram reconciliados estaticamente; seis SQL sem tag atual, divergências de schema e histórico físico por ambiente continuam exigindo decisão e validação autorizada. Nenhuma migration foi executada nesta fase final.
- **Integrações:** SMTP real, certificadoras, assinatura digital, storage externo, mensageria e outros provedores não foram acionados; os testes usaram fake ou integração desabilitada.
- **Produção:** não foi identificada nem validada por esta etapa. Não há afirmação sobre saúde, schema, dados, containers ou deploy de produção.
- **UX:** não houve protótipo visual validado com usuários; a direção é especificação, não aceite visual.
- **Cobertura global:** não há percentual total confiável; a contagem de arquivos e inspeção sensível de histórico/artefatos não foram realizadas.

### 115.7. Próximos passos para a fase de reconstrução

1. Obter decisões do proprietário listadas em 115.5 e aprovar escopo, papéis, regras financeiras e workflows.
2. Fazer workshop de UX e protótipo navegável, validar nome/identidade visual e testar desktop/tablet/mobile com usuários.
3. Converter as 196 PENDs em backlog priorizado por risco, dependência e aceite; preservar IDs e registrar resolução com evidência, sem apagar histórico.
4. Construir matriz de autorização e modelo canônico de domínio; desenhar contratos API e eventos antes da implementação.
5. Implementar baseline novo em ambiente separado, com migrações novas, fixtures sintéticas e pipeline de testes fail-closed.
6. Corrigir e testar regressões dos sete achados no produto reconstruído; incluir testes de ACL negativa, idempotência e atomicidade.
7. Completar testes financeiros, backup/restore, storage, integrações fake, concorrência, E2E, acessibilidade e performance.
8. Somente após autorização específica: inventário e migração de dados, reconciliação por ambiente, ensaio de cutover, rollback e aceite operacional.

### 115.8. Integridade, histórico e verificação documental

- Esta consolidação altera somente PLANO-RECONSTRUCAO-osvaldo-naval.md, ESTADO.md e o verificador documental externo em C:\Temp. Nenhum arquivo de código, configuração, migration, banco, dado operacional, serviço, container, deploy ou histórico Git do produto foi alterado.
- Nenhum remoto foi consultado; nenhum segredo, PII, dump, upload ou JSON operacional foi aberto; nenhuma credencial foi rotacionada; nenhum artefato versionado foi removido.
- O total de pendências permanece 196 IDs únicos. A seção 115 não cria PENDs novas nem declara pendências resolvidas.
- O dicionário de 48 tabelas é observação histórica do banco local, não schema de produção.
- O encerramento é documental e de fase segura. A auditoria funcional e a prontidão de produção permanecem PARCIAIS/CONDICIONADAS.
- Critério estrutural: 115 seções numeradas, 115 entradas no sumário, 196 IDs únicos sem lacunas, 48 tabelas do dicionário, métricas alinhadas, sem seções duplicadas e sem trailing whitespace; verificador oficial deve sair com código 0.

**Declaração:** FASE SEGURA DA ENGENHARIA REVERSA ENCERRADA. O ERP Nautilus NÃO está declarado integralmente auditado, aprovado ou pronto para produção. A reconstrução pode iniciar como projeto novo somente após decisões do proprietário e respeitando os gates e limites acima.

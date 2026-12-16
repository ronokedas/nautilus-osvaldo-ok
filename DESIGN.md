# DESIGN.md — Especificação visual do sistema Nautilus

> **Fonte de verdade visual** do sistema novo, junto do `PLANO-EXECUCAO.md` (ordem de
> execução) e do `AGENTS.md` (negócio). Leia este arquivo **antes** da E01 (tokens
> básicos) e de novo na E04 (login) e na E05 (design system/shell). Nenhuma tela é
> considerada pronta só por funcionar: ela precisa passar no **gate visual** da §9.

## 1. Referências (imagens em `logo2/`)

As imagens são **mockups de referência de layout/identidade** — copie a estrutura,
as cores e a hierarquia; **nunca** copie textos miúdos gerados por IA, números,
pessoas ou dados fictícios delas (tudo vem da API/dados reais, em PT-BR limpo).

| Imagem | Tela-alvo | Etapa do plano |
|---|---|---|
| `logo2/login-tela.jpg` | `/login` (split foto + formulário) | E04 (tokens desde E01) |
| `logo2/dashboard.jpeg` | `/painel` — Painel Geral / Visão Executiva | esqueleto real em E05, completo em E15 |
| `logo2/clientes.jpeg` | `/clientes` + drawer Cadastrar/Editar Cliente | E06 |
| `logo2/embarcações.jpeg` | `/embarcacoes` + drawer Cadastrar Embarcação | E06 |
| `logo2/propostas.jpeg` | `/propostas` + drawer Nova Proposta Comercial | E07 |
| `logo2/ordens de servico.jpeg` | `/os` + drawer Nova OS (+ detalhe/timeline/kanban) | E09 |
| `logo2/logo-ok.png` | marca oficial (sidebar, login, PDF, favicon) | copiar em E01/E05 |

- `logo2/` é **intocável**: não mover, não apagar, não usar como pasta de assets do
  build. Copie a logo para `apps/web/public/brand/logo-nautilus.png` (e dela derive
  favicon/mark compacto). Nunca distorcer, recolher nem trocar as cores da marca.

## 2. Design tokens (congelar em E01, revisar só na E05 com aprovação)

### 2.1 Cores

| Token | Valor | Uso |
|---|---|---|
| `--sidebar-from` / `--sidebar-to` | `#0A2239` → `#0E3050` | fundo da sidebar (degradê vertical) |
| `--sidebar-active` | `#155E75` (pill) | item ativo do menu |
| `--sidebar-text` / `--sidebar-muted` | `#EAF2F8` / `#8FA6BC` | texto do menu / secundário |
| `--app-bg` | `#F2F5F9` | fundo da área de conteúdo |
| `--surface` | `#FFFFFF` | cards, tabelas, drawers |
| `--surface-hover` | `#F8FAFC` | hover de linha/item |
| `--border` | `#E3EAF2` | bordas de card/input/tabela |
| `--navy` | `#0C2D4D` | títulos, botão primário, logo |
| `--navy-hover` | `#123A63` | hover do primário |
| `--teal` | `#0E7A86` | links, foco, progresso, destaques |
| `--teal-bright` | `#14B8A6` | ponta do degradê de progresso/onda da logo |
| `--text` | `#1E3348` | texto principal |
| `--text-muted` | `#7A8CA3` | secundário, placeholders, helper |
| `--success-bg/text` | `#E5F5EC` / `#15803D` | aprovado, concluído, pago |
| `--warning-bg/text` | `#FEF3C7` / `#B45309` | pendente, em revisão, parcial |
| `--danger-bg/text` | `#FDECEC` / `#B91C1C` | crítico, exigência, atrasado |
| `--info-bg/text` | `#E3EEFF` / `#1D4ED8` | aguardando externo, enviado |
| `--neutral-bg/text` | `#EEF2F7` / `#475569` | rascunho, cancelado, neutro |

Regra: **nada de hex solto no componente**. Cor fora da tabela só via novo token
aprovado (§9.3). Contraste AA obrigatório em texto/fundo (§8).

### 2.2 Tipografia, espaçamento, forma

- Fonte: **Inter** (fallback system-ui). Base 14px; pequeno 12–13px; título de página
  26–28px semibold navy; título de card/drawer 16–18px semibold; rótulo de seção de
  formulário 11–12px, caixa-alta, `--text-muted`, espaçamento de letra leve.
- Espaçamento: escala 4-based (4/8/12/16/24/32). Padding de conteúdo 24px (desktop);
  respiro interno de card 20–24px; gap de grid 16–24px.
- Raio: card 14px, input/botão 8–10px, chip pill (999px), drawer 0 (colado à direita).
- Sombra: só sutil em card (`0 1px 2px rgba(12,45,77,.05)`) e mais forte em drawer/modal.
- Ícones: **Lucide** (nunca emoji como ícone de UI). Tamanho 18–20px no menu, 16px inline.

### 2.3 Breakpoints

Desktop ≥1024px (denso) · tablet 768–1023 (sidebar recolhida/ícones) · mobile <768
(bottom nav + cockpit, §7). O design é **desktop-first nas telas operacionais** e
**mobile-first no cockpit/field** (Osvaldo/técnicos em campo).

## 3. Shell (todas as telas logadas)

- **Sidebar** fixa à esquerda, 264px, degradê navy (§2.1):
  - Topo: lockup da logo (marca “N” + NAUTILUS / ENGENHARIA NAVAL em caixa-alta pequena).
  - Menu, nesta ordem (labels PT dos mockups → rota do Anexo E do plano → ícone):
    Painel Geral `/painel` (LayoutGrid) · Clientes `/clientes` (Users) · Embarcações
    `/embarcacoes` (Ship) · Propostas Comerciais `/propostas` (FileText) · Ordens de
    Serviço (OS) `/os` (ClipboardList) · Agenda & Equipe `/agenda` (CalendarRange) ·
    Engenharia Documental `/documentos` (FolderOpen) · Protocolos & Certificadoras
    `/protocolos` (Stamp) · Entregas Técnicas `/entregas` (PackageCheck) · Financeiro
    `/financeiro` (CircleDollarSign) · Biblioteca de Arquivos `/biblioteca`
    (Archive/FolderArchive) · Compromissos `/compromissos` (CalendarClock) ·
    Configurações `/configuracoes` (Settings, só admin).
  - Item ativo: pill `--sidebar-active`, texto branco, ícone teal claro. Item sem
    permissão: **não renderiza** (a segurança real é no servidor — §11 do `AGENTS.md`).
  - Recolhível em tablet; no mobile vira bottom nav (§7), sem sidebar.
- **Header** branco, ~68px, borda inferior `--border`:
  - Busca global à esquerda/centro (placeholder: “Buscar clientes, embarcações, OS,
    propostas, documentos…”), com atalho Ctrl+K/⌘K visível. Até E15 ela fica
    **desabilitada com aviso**, nunca fake clicável.
  - À direita: ajuda `?`, **sino inteligente** (badge com contagem; cor por severidade:
    vermelho crítico, laranja execução, roxo revisão, âmbar normal — sempre com
    ícone+texto no tooltip, nunca só cor), avatar com nome + papel (ex.: “Osvaldo Naval
    / Administrador”) e chevron de menu (Perfil, Tema, Sair).
- **Conteúdo:** fundo `--app-bg`, padding 24px, largura fluida (sem container estreito
  centralizado — produto operacional denso). Breadcrumb pequeno acima do título
  (ex.: “Cadastros › Clientes”).

## 4. Padrões de página e formulário

### 4.1 Página de lista (Clientes, Embarcações, Propostas, OS…)

1. `PageHeader`: título (ex.: “Clientes — Gestão de Clientes”) + breadcrumb; **um**
   botão primário navy à direita (“+ Novo Cliente”, “+ Nova Proposta”, “+ Nova OS”).
   Nunca dois primários disputando atenção.
2. Card branco contendo: toolbar (busca textual à esquerda, botão de filtros ícone à
   direita) e a tabela/lista.
3. `DataTable`: header em `--surface-hover` com texto 12px semibold `--text-muted`;
   linhas com separador `--border`, hover `--surface-hover`; célula primária com
   título semibold navy + subtítulo muted pequeno (CPF/CNPJ, cliente da embarcação…);
   status em chip (§5); ações de linha só com handler real (menu “…” quando houver
   muitas). Paginação server-side sempre visível quando aplicável.
4. Estados obrigatórios: skeleton/loading, vazio com ação (“Nenhum cliente ainda —
   Cadastrar o primeiro”), erro com retry, sem-permissão.

### 4.2 Drawer de cadastro/edição (padrão principal dos mockups)

- Painel **lateral direito**, largura `min(560px, 94vw)`, altura total, sombra forte:
  header com título (“Cadastrar Cliente”) + subtítulo de uma linha + `X` fechar;
  corpo rolável; rodapé fixo com **Cancelar** (ghost/borda) e ação primária navy
  (“✓ Salvar Cliente”, “✓ Salvar Embarcação”, “Salvar e Gerar PDF / Enviar”, “Emitir
  Ordem de Serviço”). Botão desabilita durante o envio (anti-duplo-clique).
- Corpo em **seções agrupadas** com rótulo caixa-alta (§2.2). Campos em grid de
  2 colunas no desktop (1 col no mobile); obrigatório com `*`; erro inline sob o campo
  + resumo no topo se bloquear o salvar; máscaras de CPF/CNPJ, telefone, moeda
  (`R$ 1.234,56`) e datas com calendário.
- Campos compostos frequentes: lista editável com “Adicionar outro e-mail” (um marcado
  “Principal”), itens removíveis com lixeira, dropzone de anexos com chips de arquivo
  (nome + tamanho + remover), vinculação a registro existente por select/busca.
- Fechar com alteração não salva pede confirmação. `Esc` fecha (com a mesma regra).

### 4.3 Modal (uso pontual)

Só para decisões curtas e destrutivas/irreversíveis: confirmar exclusão, aceitar
proposta, registrar resposta externa (aprovação × exigência), passos da entrega do
Lucas. Nunca usar modal para formulário longo — isso é papel do drawer.

## 5. Sistema de status (chips)

Chip = pill com **ícone Lucide + texto** na cor semântica (§2.1). Cor nunca é o único
indicador. Mapeamento mínimo (estados canônicos do Plano §6):

| Contexto | Estados → chip |
|---|---|
| Proposta | Rascunho (neutro, FilePen) · Enviada (info, Send) · Aceita (success, CheckCircle2) · Faturada (teal, Receipt) · Recusada/Expirada/Cancelada (danger/neutral, XCircle/Ban) |
| OS | Aguardando Agendamento (warning, Clock) · Agendada (info, CalendarCheck) · Vistoria em Execução (teal, Wrench) · Elaboração Documental (warning, FileEdit) · Revisão Interna (warning, Eye) · Análise Externa (info, Building2/Stamp) · Exigência (danger, AlertTriangle) · Aguardando Entrega (warning, Package) · Pronta p/ Entrega (success, PackageCheck) · Concluída (success, CheckCircle2) · Cancelada (neutral, Ban) |
| Documento/Protocolo | Em elaboração · Em revisão · Aprovado internamente · Em análise externa · Aprovado externamente (success) · Exigência externa (danger) |
| Entrega | Pendente · Impressa · Em entrega · Entregue parcial · Entregue (success) · Confirmada |
| Financeiro | Pendente (warning) · Parcial (warning, Percent) · Pago (success) · Cancelado (neutral) · Exigência/Estorno (danger, Undo2) |
| Notificação (sino) | Crítico (vermelho, AlertOctagon) · Execução (laranja, Wrench) · Revisão (roxo `#7C3AED`/`#F3E8FF`, FileSearch) · Normal (âmbar, Bell) |

Progresso de item/etapa usa barra fina (`--border` de trilho, degradê teal de
preenchimento) + ícone de estado à direita — como nos cards do dashboard/OS.

## 6. Telas de referência (o que replicar de cada imagem)

### 6.1 Login — `logo2/login-tela.jpg` (E04)

- Desktop em duas colunas: **esquerda (~44%)** foto de porto/navio em tela cheia com
  overlay navy em degradê na base, headline branco grande (“Projetando o futuro da
  navegação”) + subtítulo + linha de serviços; **direita** painel claro com nav superior
  mínima (Sobre nós · Serviços · Projetos · Contato · PT | EN), logo central grande,
  título “Acesse a Plataforma”, subtítulo, campos E-mail/Usuário (ícone Mail) e Senha
  (ícone Lock + olho de mostrar/ocultar), linha “Lembrar-me” / “Esqueceu a senha?”,
  botão **Entrar** navy largura total, ajuda (“Suporte Técnico ou Suporte ao
  Colaborador”) e rodapé miúdo de acesso restrito/©.
- Foto: usar imagem própria/licenciada ou gerada para o projeto (a do mockup é
  referência de composição, não asset final). Mobile: só o formulário (foto some),
  logo no topo.
- Erros inline por campo; erro de credencial sem revelar se a conta existe; botão
  navegável por teclado; foco visível.

### 6.2 Painel Geral — `logo2/dashboard.jpeg` (E05 mínimo real → E15 completo)

- KPIs em 4 cards (grid 4 col desktop; 2 col tablet; 1–2 col mobile): Faturamento &
  Contratos (valor grande, variação `+14.2%` verde, sparkline, chip “8 Propostas
  Aceitas”) · Embarcações em Andamento (número + barra de progresso + legendas) ·
  Ordens de Serviço Ativas (chips por etapa) · Protocolos Externos (número + “4
  Exigências Ativas” + órgãos DPC, ABS, Lloyd’s, RBNA). Ação global no topo direito:
  “+ Nova OS / Proposta”.
- **Pipeline de OS (kanban resumido):** 5 colunas com header em degrau/chevron
  (Aguardando Agendamento → Vist
...[truncated 11083 chars]
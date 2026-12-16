# QWEN.md — Nautilus Engenharia Naval (Osvaldo Naval)

> Este arquivo existe para o **Qwen Code** carregar o briefing completo do projeto
> automaticamente em toda sessão. O conteúdo normativo está em `AGENTS.md`
> (importado abaixo) — ele vale integralmente, sem exceção.

@AGENTS.md

@PLANO-EXECUCAO.md

@DESIGN.md

## Ritual de início (obrigatório)
1. Ler `EXEC-STATE.json` → `currentStage`.
2. Ler só a seção dessa etapa no `PLANO-EXECUCAO.md` + §2, §3, §6, §7.
3. Ler `CHECKPOINT.md` se a etapa estiver em andamento.
4. Executar apenas essa etapa, provar com comandos reais, marcar como concluída
   (painel do plano + EXEC-STATE.json + CHECKPOINT.md) e anunciar a próxima.

## Como o Qwen deve começar neste repositório

1. Rode a partir da **raiz do repositório clonado** (`nautilus-osvaldo-ok/`).
   O Qwen lê os arquivos de contexto do disco local, subindo da pasta atual até a
   raiz do Git — ele **não** busca o projeto no GitHub por conta própria.
2. Leia `@AGENTS.md` por inteiro (importado acima) e siga a ordem de leitura da
   seção 2 dele:
   - `logo2/SUGESTOES_MELHORIA.md` (completo);
   - `logo2/PLANO-RECONSTRUCAO-osvaldo-naval.md` **por seções** (§1, §3, §4, §7,
     §8, §9, §21–§24) — nunca despeje o arquivo inteiro no contexto;
   - todas as imagens em `logo2/` (mockups de referência visual do sistema-alvo;
     dados nelas são fictícios, só layout).
3. Se `AGENTS.md` ou qualquer arquivo de `logo2/` estiver ausente, **pare e
   reporte** — não simule leitura nem invente conteúdo.
4. Execute o kickoff da seção 13 do `AGENTS.md`: plano curto + fatia 1 (bootstrap)
   com build/lint/teste verdes, registrando tudo em `CHECKPOINT.md`.

## Comandos úteis do sistema novo (quando existirem)

- Dev: `npm run dev` · Build: `npm run build` · Testes: `npm test` · Lint de tipos: `npm run lint`
- Antes de declarar qualquer fatia pronta, rode esses comandos e mostre a saída real.
- Nunca commitar `.env`, dumps, backups ou uploads reais (repositório público).

# Segundo cérebro — Leo

Um vault que guarda **como eu desenvolvo**, e não o que a internet já explica.
Tem dois leitores: eu e a IA. A IA segue o contrato em `AGENTS.md`.

## O princípio

> Se uma IA saberia isso sem o meu vault, não entra.

Documentação pública vira **link + o que eu tirei dela**. O que entra é o que é meu: decisões, convenções, aprendizados, refatorações e checklists.

## Estrutura

| Pasta | Para quê |
|---|---|
| `00-inbox/` | Capturas rápidas durante o dev (minhas e da IA). Ninguém organiza nada aqui. |
| `10-backend/` | Região backend: convenções, decisões, patterns, aprendizados, refatorações |
| `20-frontend/` | Região frontend: mesma estrutura do backend |
| `30-arquitetura/` | Decisões que atravessam regiões e princípios de arquitetura |
| `40-requisitos/` | Checklists e aprendizados de levantamento de requisitos |
| `50-projetos/` | Uma nota por projeto, que liga decisões e convenções ao contexto |
| `90-arquivo/` | Material antigo de referência. Fica fora da busca e a IA ignora. |
| `_meta/` | Mapa, taxonomia, templates, revisão semanal e painel |

## Meus 6 eixos → onde cada um mora

| Eixo | Tipo de nota | Onde |
|---|---|---|
| Estruturação | `convencao` (tag `estrutura`) | `10-backend/convencoes/`, `20-frontend/convencoes/` |
| Refatoração | `refatoracao` | `*/refatoracoes/` |
| Codificação | `convencao` (tag `codificacao`) | `*/convencoes/` |
| Levantamento de requisitos | `checklist` | `40-requisitos/` |
| Patterns | `pattern` | `*/patterns/` |
| Arquitetura | `decisao` (ADR) | `*/decisoes/` ou `30-arquitetura/decisoes/` |

E o tipo `aprendizado` (bug ou TIL) alimenta todos os eixos.

## O fluxo

1. **Capturar:** durante o dev, eu ou a IA jogamos no `00-inbox/`. Rápido e feio mesmo.
2. **Revisar:** uma vez por semana (~30 min), sigo `_meta/revisao-semanal.md`. Promovo, junto com outra nota ou descarto.
3. **Consultar:** antes de codar, a IA lê o mapa, o projeto e as convenções da stack.

## Primeiros passos

1. Abra esta pasta como vault no Obsidian.
2. Em *Configurações → Plugins principais*, confirme que **Templates** e **Bases** estão ativos. A pasta de templates já vem configurada como `_meta/templates`. O painel (`_meta/painel.base`) precisa do Obsidian 1.9+.
3. Do vault antigo, copie as pastas `sources/` para `90-arquivo/`. **Não migre** as notas resumidas (circuit-breaker, retry etc.). Reescreva cada uma com o template `pattern` só quando usar o pattern em código real.
4. **Regra das 2 primeiras semanas:** nota nova só se veio de algo que fiz naquele dia.

## Próximo passo: IA escrevendo durante o dev

O `AGENTS.md` já funciona como especificação. Seja qual for o caminho (MCP de Obsidian, skill, ou o Claude Code apontando para a pasta), o comportamento da IA é definido por ele: gatilhos, o que não escrever, o formato da captura e a regra de só escrever no inbox.

O `CLAUDE.md` fica como garantia: ele importa o `AGENTS.md` com `@AGENTS.md`, então o Claude Code carrega o contrato mesmo onde não lê o `AGENTS.md` sozinho. **Não remova essa linha.** Se existir um `CLAUDE.md` sem o import, o Claude Code lê só ele e ignora o `AGENTS.md`.

Quando chegar a hora de RAG com embeddings, siga `_meta/rag-embeddings.md`: quando migrar, qual modelo escolher e por quê, e como avaliar.

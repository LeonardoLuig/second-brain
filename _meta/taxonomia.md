---
tipo: indice
---
# Taxonomia

Poucas regras, seguidas sempre. É isso que faz a busca da IA funcionar.

## Tipos de nota

| Tipo | Responde a pergunta | Pasta | Título |
|---|---|---|---|
| `captura` | "O que aconteceu agora?" | `00-inbox/` | `AAAA-MM-DD-titulo-curto` |
| `decisao` | "Por que escolhemos X e não Y?" | `*/decisoes/` ou `30-arquitetura/decisoes/` | A decisão: `usar-outbox-para-eventos-de-pedido` |
| `convencao` | "Como X é feito aqui?" | `*/convencoes/` ou `30-arquitetura/principios/` | Uma afirmação: `erros-de-dominio-viram-result-nao-exception` |
| `pattern` | "Como e quando o pattern X é usado AQUI?" | `*/patterns/` | Nome do pattern: `idempotency-key` |
| `aprendizado` | "O que esse problema ensinou?" | `*/aprendizados/` ou `40-requisitos/` | A lição: `pool-do-pg-esgota-sem-release-no-finally` |
| `refatoracao` | "O que foi melhorado, como e por quê?" | `*/refatoracoes/` | O que mudou: `extrair-mapper-do-controller-de-pedidos` |
| `checklist` | "O que não pode ser esquecido em X?" | `40-requisitos/` ou região | `checklist-...` |
| `projeto` | "Qual o contexto deste projeto?" | `50-projetos/` | Nome do projeto: `portal-vendas` |
| `indice` | Navegação | `_index.md`, `_meta/` | — |

Um pattern ou decisão que vale para backend e frontend vai na região principal e recebe link na outra. Se não houver região principal, vai para `30-arquitetura/`.

## Frontmatter

| Campo | Valores | Obrigatório |
|---|---|---|
| `tipo` | um dos tipos acima | sim |
| `dominio` | `backend`, `frontend`, `arquitetura`, `requisitos` | sim |
| `stack` | lista do vocabulário abaixo, ex.: `[node, nestjs, typescript]` | quando se aplica |
| `status` | `rascunho`, `ativo`, `obsoleto` | sim (exceto captura) |
| `tags` | vocabulário abaixo | sim, mesmo que vazio |
| `projetos` | lista de links: `["[[portal-vendas]]"]` | quando se aplica |
| `fontes` | lista de URLs | quando há fonte externa |
| `substituida_por` | link para a nota nova | só quando `obsoleto` |
| `criado` / `atualizado` | `AAAA-MM-DD` | sim |

Toda nota nasce como `rascunho` (os templates já vêm assim). Só vira `ativo` depois que o dev confere, porque a IA segue nota `ativo` acima do conhecimento geral dela.

### Campos exclusivos

| Campo | Tipo de nota | Valores | Obrigatório |
|---|---|---|---|
| `alvo` | `captura` | tipo que a captura vai virar: `decisao`, `convencao`, `pattern`, `aprendizado`, `refatoracao`, `checklist` | sim |
| `origem` | `captura` | `ia` ou `dev` | sim |
| `nota_existente` | `captura` | caminho da nota que a captura atualiza | quando a captura mescla em nota existente |
| `projeto` | `captura` | nome do projeto, texto solto, ex.: `portal-vendas` | quando se aplica |
| `repo` | `projeto` | URL do repositório | quando há repo |

Na captura, `projeto` é texto solto e singular, para capturar rápido. Ao promover a captura, ele vira `projetos`, uma lista de links.

## Vocabulário de tags

Use só estas. Tag nova entra aqui primeiro.

- **Eixo:** `estrutura`, `codificacao`, `refatoracao`, `requisitos`, `pattern`, `arquitetura`
- **Tema:** `dados`, `api`, `mensageria`, `resiliencia`, `performance`, `seguranca`, `testes`, `observabilidade`, `infra`

## Vocabulário de stack

Use no campo `stack`, não em `tags`. Valor novo entra aqui primeiro.

- **Backend (stack principal):** `node`, `nestjs`, `typescript`
- **Frontend:** a definir quando a região começar a receber notas.

A stack principal é o norte do vault. Escreva **Regra** e **Por quê** sem depender da stack e deixe o específico em **Como é aplicada**. Assim, a IA consegue transpor a nota para outra stack (ver `AGENTS.md`).

## Regras de escrita

1. **Uma ideia por nota.** Se o título precisa de "e", são duas notas.
2. **O título diz o conteúdo.** "Erros de domínio viram Result" é melhor que "Tratamento de erros".
3. **O porquê é obrigatório.** Nota sem "por quê" é só uma regra solta, que a IA não sabe quando quebrar.
4. **Linke.** Toda nota aponta para pelo menos um projeto, decisão ou convenção relacionada.
5. **Não apague, torne obsoleto.** O histórico de por que algo mudou também é conhecimento.
6. **Exemplos de código vêm do seu código real**, curtos. Nada de exemplo genérico de tutorial.

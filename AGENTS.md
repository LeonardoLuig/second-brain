# Contrato da IA com este vault

Este é um segundo cérebro de desenvolvimento. Neste contrato, **o dev é a pessoa que está trabalhando com você nesta sessão**.
Você, IA, é a principal leitora deste vault. Ele existe para guardar o que você **não saberia sozinha**: as decisões, as convenções, os aprendizados e o contexto do dev.

---

## Regra de ouro

Antes de escrever qualquer coisa, pergunte: **"uma IA saberia isso sem este vault?"**

- **Sim** → não escreva. No máximo, um link em `fontes:` de uma nota que já existe.
- **Não** → é material deste vault.

Nunca copie nem resuma documentação pública (RFCs, docs de framework, artigos, catálogos de patterns). Registre o link e **o que o dev tirou dela**, aplicado ao contexto do dev.

---

## Como ler (antes de trabalhar)

1. Comece por `_meta/mapa.md` para se localizar.
2. Se a tarefa for de um projeto, leia a nota dele em `50-projetos/`.
3. Busque convenções e decisões da stack ou do tema da tarefa: notas com `tipo: convencao` ou `tipo: decisao`, filtrando por `stack`, `dominio` e `tags`.
4. Ignore `90-arquivo/` (material antigo de referência, não é conhecimento do dev) e `_meta/templates/`.

**Prioridade:** uma nota com `status: ativo` vale mais que o seu conhecimento geral. Se a nota contradiz o que você faria, siga a nota. Se achar que ela está errada ou desatualizada, diga isso ao dev e pergunte. Não ignore a nota em silêncio.

Notas com `status: obsoleto` explicam o passado. Não as siga; procure a nota em `substituida_por`.

---

## Quando escrever (gatilhos)

Durante o desenvolvimento, crie uma **captura** quando acontecer uma destas situações:

| Gatilho | Tipo-alvo |
|---|---|
| O dev escolheu entre alternativas com trade-off real (lib, modelagem, abordagem, estrutura) | `decisao` |
| O dev te corrigiu sobre estilo ou jeito de fazer ("aqui a gente faz assim") | `convencao` |
| Um bug teve causa não óbvia ou levou bem mais tempo do que devia | `aprendizado` |
| Uma refatoração foi concluída (smell identificado → ação → resultado) | `refatoracao` |
| Um pattern foi aplicado em código real ou se mostrou errado para o caso | `pattern` |
| Apareceu um requisito escondido, uma pergunta que faltou fazer ou um caso de borda esquecido | `checklist` |

> A correção do dev é o gatilho mais valioso. Se o dev precisou te corrigir, a convenção ainda não está escrita.

---

## Quando NÃO escrever

- Conhecimento genérico ou documentação pública.
- Estado passageiro da tarefa ("falta testar X", "PR aberto"). Isso fica no código, no PR ou no board.
- O que já está no código, no README ou nos comentários do projeto.
- Segredos, credenciais, tokens, connection strings, dados de clientes ou dados pessoais. **Nunca.**
- Algo que uma nota existente já cobre. Nesse caso, faça a captura apontando para ela em `nota_existente`.
- Especulação sua que o dev não confirmou.

---

## Quando o dev pedir uma nota sobre um conceito

Pedidos como "cria uma nota sobre SOLID", "documenta DDD" ou "faz uma nota de Clean Architecture" **não são** pedidos de explicação do conceito. Este vault guarda como o dev aplica o conceito, não o que ele é.

1. **Não escreva a explicação do conceito.** Você já sabe o que é, e qualquer IA também.
2. **Entreviste o dev** com perguntas curtas e concretas, de 3 a 5 por vez:
   - Que nomes você usa (pastas, camadas, classes)?
   - Onde você aplica sempre? Onde conscientemente não aplica?
   - Como você garante isso (ferramenta, lint, revisão)?
   - Que regra você tirou disso, e por quê?
   - Já deu errado alguma vez? O que aconteceu?
3. **Quebre em notas atômicas.** Um conceito grande (DDD, SOLID) vira várias convenções ou decisões curtas com título afirmativo, nunca uma nota única com o nome do conceito.
4. **Monte as notas só com as respostas do dev**, no template do tipo, com `status: rascunho`. O que ficou sem resposta fica de fora; não preencha com conhecimento genérico.
5. **Peça a conferência do dev** antes de mudar para `status: ativo`.

Se o dev insistir na explicação genérica, responda na conversa e não salve no vault.

---

## Como escrever

### Durante o desenvolvimento: só em `00-inbox/`

Capturar é barato e rápido; organizar vem depois.

- Nome do arquivo: `AAAA-MM-DD-titulo-curto.md` (kebab-case, sem acento).
- Formato:

```markdown
---
tipo: captura
alvo: convencao        # decisao | convencao | pattern | aprendizado | refatoracao | checklist
dominio: backend       # backend | frontend | arquitetura | requisitos
stack: [node, postgres]
projeto:               # opcional, ex.: portal-vendas
nota_existente:        # opcional: caminho da nota que esta captura atualiza
origem: ia             # ia | dev
criado: AAAA-MM-DD
---

## O que aconteceu
Uma ou duas frases de contexto.

## O que foi decidido / aprendido
O conteúdo em si, com as palavras e escolhas do dev.

## Por quê
O motivo que o dev deu. Se não ficou claro, deixe "a confirmar" e pergunte.
```

Regras:
- Escreva o que o dev decidiu e disse, não o que você acha. Se o porquê não ficou claro, pergunte em uma linha em vez de inventar.
- Não interrompa o fluxo do dev no meio da tarefa. Junte as capturas e avise no fim, em uma linha: `Registrei no inbox: <título>.`
- Uma captura = uma ideia. Duas ideias viram duas capturas.

### Fora do inbox: só com pedido explícito

Notas fora de `00-inbox/` só mudam quando o dev pede, normalmente na revisão semanal (`_meta/revisao-semanal.md`). Nesse caso:
1. Use o template do tipo em `_meta/templates/`.
2. Siga `_meta/taxonomia.md` (pasta, nome, frontmatter, tags).
3. Atualize o `_index.md` da região.
4. Quando uma nota substitui outra, marque a antiga com `status: obsoleto` e `substituida_por: [[nova-nota]]`. Não apague.

---

## Fechamento de sessão

Ao concluir uma tarefa de desenvolvimento, confira a tabela de gatilhos.
Se nenhum aconteceu, não escreva nada. Sessão sem captura é normal e esperado.

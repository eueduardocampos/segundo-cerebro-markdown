---
tipo: governanca
atualizado: 2026-12-20
---

# Hierarquia numerada

← [[00-governanca/00-governanca-indice]]

## Regra

Toda pasta que tem pastas irmãs recebe um número na frente (`01-`, `02-`, `03-`), na ordem de prioridade e uso, não em ordem alfabética. Vale em todos os níveis.

- `00-` é reservado para índice e governança.
- `01-` em diante vai do mais central para o mais periférico.
- Sempre dois dígitos, para a ordem não quebrar quando passar de nove.

## Faixas da raiz

| Faixa | Uso |
|---|---|
| `01` a `09` | Conteúdo do projeto |
| `10` | Estudos |
| `11` | Método |
| `12` | Sistemas |
| `96` | Repositórios de código |
| `99` | Obsoletos |

A faixa reservada cresce do `99` para baixo e a de conteúdo cresce do `01` para cima. As duas nunca se encontram, então criar um bloco novo nunca obriga a renumerar os outros.

## Ao criar uma pasta nova

1. Decidir a prioridade dela frente às irmãs.
2. Se ela empurrar a numeração, renumerar as afetadas sem deixar número repetido.
3. Corrigir todos os links que apontavam para os caminhos antigos.
4. Atualizar o índice do nível.

Número aposentado não volta a ser usado: conversas e arquivos antigos ainda podem citar o caminho.

Atualizado em 2026-12-20.

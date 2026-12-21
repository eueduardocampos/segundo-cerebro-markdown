---
titulo: Skill: ordem das pastas e numeração
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Ordem das pastas e numeração

## Quando usar

Vai numerar uma pasta ou arquivo, ou encaixar um novo entre dois que já existem.

## A regra

Toda pasta e todo arquivo que tem irmãos recebe um número na frente, **de 10 em 10**: `00`, `10`, `20`, `30`, `40`, `50`...

- `00` é sempre o índice (e a governança, na raiz).
- Quanto menor o número, mais central ou mais lido.
- A ordem é de **prioridade e uso**, não alfabética.
- `90` em diante é reservado para o que é de arquivo ou apoio (`90-arquivo`).

## Como encaixar um novo

Use o **número do meio** entre os dois vizinhos.

| Vizinhos | Novo | Por quê |
|---|---|---|
| `40` e `50` | `45` | Meio do caminho |
| `45` e `50` | `47` ou `48` | Ainda cabe um inteiro |
| `45` e `46` | `455` | Acabaram os inteiros: acrescente um dígito |
| `455` e `46` | `458` | Continua cabendo, para sempre |

Funciona porque as listas se ordenam como texto: `45` vem antes de `455`, que vem antes de `46`. Dá para dividir o espaço **infinitas vezes**, sem renumerar nada.

## Regras de segurança

1. **Nunca renumere o que existe.** Renumerar quebra links, histórico e a memória de quem já usou o caminho.
2. **Número aposentado não volta a ser usado.** Se a `30` foi arquivada, a próxima pasta não é a `30`.
3. Pastas irmãs de um mesmo nível usam a mesma quantidade de dígitos sempre que possível.
4. Depois de encaixar, atualize o índice do nível (e [[00-cerebro-indice]] se for na raiz).

## Passo a passo

1. Liste os irmãos e seus números.
2. Decida a posição pela prioridade.
3. Calcule o número do meio.
4. Crie e atualize o índice.

## Checklist final

- [ ] Nenhum número repetido no mesmo nível.
- [ ] Nenhum item existente foi renumerado.
- [ ] Índice do nível em dia.

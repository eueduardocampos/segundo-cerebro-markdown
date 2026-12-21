---
titulo: Skill: nomenclatura
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Nomenclatura

## Quando usar

Vai nomear ou renomear uma pasta ou um arquivo.

## O padrão

`NN-nome-em-minusculas.md`

- **`NN`**: número de dois dígitos, de 10 em 10. Ver [[10-skills/60-ordem-das-pastas]].
- **Minúsculas**, sem acento, sem espaço, sem caractere especial. Palavras separadas por hífen (`tom-de-voz`).
- **Nome que diz o conteúdo.** `20-publico.md`, não `20-arquivo2.md`.
- **Singular ou plural pelo uso:** a pasta que guarda vários, plural (`30-projetos`); o arquivo que descreve um, singular.

## Casos especiais

| Caso | Padrão | Exemplo |
|---|---|---|
| Índice de pasta | `00-nome-da-pasta-indice.md` | `00-projetos-indice.md` |
| Peça ou projeto concreto (pasta) | `AAAA-MM-DD-nome` sem número de ordem | `2026-12-21-lancamento-do-curso` |
| Arquivo de raiz | Nome em maiúsculas, sem número | `README.md`, `AGENTS.md`, `LICENSE` |
| Modelo | `NN-modelo-tipo.md` | `10-modelo-nota.md` |

Peças e projetos usam data, não número, porque o que importa é a ordem de criação e eles não competem por prioridade.

## Nomes únicos

Dê a cada arquivo um nome **único na pasta inteira** (por isso os índices levam o nome da pasta). Assim o Obsidian e a IA nunca confundem dois arquivos.

## Passo a passo para renomear

1. Escolha o novo nome no padrão.
2. Renomeie.
3. Procure o nome antigo na pasta inteira e corrija cada link.
4. Atualize o índice.
5. Registre em "Histórico" do arquivo.

## Checklist final

- [ ] Só minúsculas e hífens.
- [ ] Número de dois dígitos (ou três, se foi preciso encaixar).
- [ ] Nome único.
- [ ] Links corrigidos.

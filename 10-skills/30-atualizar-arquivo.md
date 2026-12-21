---
titulo: Skill: atualizar arquivo
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Atualizar arquivo

## Quando usar

Uma informação mudou, ou o arquivo ficou incompleto ou errado.

## Passo a passo

1. **Leia o arquivo inteiro** antes de mudar uma linha.
2. **Mude só o que precisa.** Não reescreva o arquivo todo para trocar um trecho.
3. **Se a mudança altera uma regra ou decisão**, escreva o motivo na seção "Histórico" do arquivo, com a data.
4. **Atualize o cabeçalho:** `atualizado` com a data de hoje. Suba a `versao` conforme [[10-skills/40-versionar]].
5. **Se o nome ou o lugar mudou**, renomeie conforme [[10-skills/50-nomenclatura]] e corrija **todos** os links que apontavam para o caminho antigo (procure pelo nome antigo na pasta inteira).
6. **Se o assunto mudou de natureza** (virou obsoleto), use [[10-skills/90-arquivar-obsoleto]].
7. **Atualize o índice da pasta** se o título ou a descrição mudou.
8. Releia com [[10-skills/15-nao-guardar-dado-sensivel]] em mente.

## Checklist final

- [ ] `atualizado` e `versao` corretos.
- [ ] Nenhum link quebrado depois da mudança.
- [ ] Índice em dia.
- [ ] Informação nova não contradiz outro arquivo. Se contradiz, corrija os dois.

## Erros comuns

- Criar `arquivo-v2.md` em vez de atualizar o original.
- Deixar a mesma informação em dois lugares.

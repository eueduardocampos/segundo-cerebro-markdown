---
titulo: Skill: criar pasta nova
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Criar pasta nova

## Quando usar

Um assunto novo não cabe em nenhuma pasta existente.

## Antes de criar, pergunte

1. Cabe em uma pasta que já existe, como subpasta? Então vire subpasta.
2. Vai ter pelo menos três arquivos? Se for só um, deixe numa pasta existente.
3. O nome é claro para alguém que nunca viu o cérebro?

## Passo a passo

1. Escolha o **nível** (raiz ou dentro de uma pasta).
2. Escolha o **número** com [[10-skills/60-ordem-das-pastas]].
3. Escolha o **nome** com [[10-skills/50-nomenclatura]].
4. Crie a pasta **com o índice dentro**: `NN-nome/00-nome-indice.md`, a partir de [[00-governanca/modelos/10-modelo-nota]]. Pasta sem índice não existe para a IA. (Não use arquivos vazios como `.gitkeep`: o índice cumpre esse papel e só Markdown vive aqui.)
5. No índice, escreva uma frase dizendo **o que entra** e **o que não entra**.
6. Acrescente a pasta ao índice do nível acima e ao [[00-cerebro-indice]], se for na raiz.
7. Se a pasta nova vai guardar arquivos de outros formatos, crie o lugar deles **fora** do cérebro e registre em [[60-recursos/10-registro-de-arquivos-externos]].
8. Se a pessoa pedir para registrar no histórico, use um [[10-skills/40-versionar|commit próprio]] com o tipo `estrutura`.

## Checklist final

- [ ] Número do meio, sem renumerar ninguém.
- [ ] Índice criado e ligado ao nível acima.
- [ ] Nenhum arquivo que não seja `.md`.

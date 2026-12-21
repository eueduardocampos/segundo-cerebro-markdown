---
titulo: Skill: arquivar obsoleto
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Arquivar obsoleto

## Quando usar

Um arquivo perdeu a validade: o projeto acabou, a regra foi trocada, a informação foi substituída.

## Passo a passo

1. **Confirme com a pessoa** antes de arquivar. Arquivar não apaga, mas tira do caminho da IA.
2. No cabeçalho, mude `status` para `obsoleto` e `atualizado` para hoje. Escreva em "Histórico" o motivo e **o que o substitui**, com link.
3. **Mova** para `90-arquivo/`, mantendo o caminho de origem como subpasta (assim dá para saber de onde veio). Exemplo: `30-projetos/2026-01-10-x/` vai para `90-arquivo/30-projetos/2026-01-10-x/`.
4. **Corrija os links** que apontavam para o arquivo: aponte para o substituto ou remova a referência.
5. **Tire do índice** da pasta de origem e acrescente ao [[90-arquivo/00-arquivo-indice]].
6. Registre em [[10-skills/40-versionar|commit]] com o tipo `arquivo`.
7. Os arquivos externos ligados (do registro) seguem existindo: marque a linha como "arquivado" em vez de apagar.

## Regras

- `90-arquivo/` só é lido quando a pessoa pedir.
- Apagar de vez é decisão da pessoa, nunca da IA.

## Checklist final

- [ ] Status e motivo registrados.
- [ ] Links corrigidos.
- [ ] Índices atualizados.

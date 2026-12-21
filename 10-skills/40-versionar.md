---
titulo: Skill: versionar
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Versionar

## Quando usar

Depois de criar ou mudar um arquivo, e quando a pasta usa git.

## Duas camadas

1. **No arquivo:** os campos `versao`, `atualizado` e a seção "Histórico".
2. **Na pasta:** o git, que guarda todas as versões antigas. Por isso **nunca** se guarda cópia como `-v2`, `-final` ou `-antigo`.

## Número de versão (campo `versao`)

| Mudança | Como sobe | Exemplo |
|---|---|---|
| Correção de texto, link ou formatação | Número depois do ponto sobe | 1.0 vira 1.1 |
| Mudou o sentido, uma regra ou uma decisão | Número antes do ponto sobe | 1.3 vira 2.0 |
| Arquivo novo | Começa em | 1.0 |

## Passo a passo

1. Atualize `versao` e `atualizado` no cabeçalho.
2. Se mudou o sentido, acrescente uma linha em "Histórico": `AAAA-MM-DD: o que mudou e por quê`.
3. Se a pasta usa git, faça um commit **só quando a pessoa pedir**. Mensagem no padrão:

   `tipo: o que mudou, em uma linha`

   Tipos: `novo`, `ajuste`, `regra`, `estrutura`, `arquivo` (arquivamento), `limpeza`. Exemplo: `regra: ordem das pastas passa a aceitar três dígitos`.
4. Mudanças de estrutura (pasta nova, renomeação em lote) vão em **commit próprio**, separado do conteúdo.
5. Para marcar um momento importante, crie uma etiqueta (tag) com a data: `2026-12-21`.

## Checklist final

- [ ] Cabeçalho atualizado.
- [ ] Histórico escrito se o sentido mudou.
- [ ] Commit só com autorização, com mensagem no padrão.
- [ ] Nenhuma cópia paralela do arquivo.

## Erros comuns

- Commit gigante misturando estrutura e conteúdo.
- Subir `versao` sem mudar `atualizado`, ou o contrário.

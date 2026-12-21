---
titulo: Skill: não guardar dado sensível
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Não guardar dado sensível

## Quando usar

Sempre, antes de salvar qualquer informação nova. Ainda mais se a pasta for sincronizada, versionada ou publicada.

## O que nunca entra no cérebro

- Senhas, chaves de API, tokens, códigos de recuperação.
- Documentos pessoais (CPF, RG, passaporte), dados bancários e de cartão.
- Dados pessoais de terceiros: telefone, e-mail, endereço, saúde, salário.
- Nome de cliente, contrato, preço ou faturamento que não possam ser públicos.
- Conversa privada copiada na íntegra.

## O que fazer em vez disso

- Guarde o segredo no **gerenciador de senhas** e escreva no cérebro só onde ele está: "a chave do serviço X está no item Y do gerenciador".
- Para dado de pessoa, escreva o papel ("a cliente do projeto A"), não o nome.
- Se a informação é útil mas sensível, deixe fora do cérebro e registre a **existência** dela em [[60-recursos/10-registro-de-arquivos-externos]].

## Passo a passo

1. Antes de salvar, leia o texto e procure os itens da lista acima.
2. Se achar algum, **não salve**. Troque por uma referência ou peça decisão à pessoa.
3. Se já estava salvo, remova, avise e veja se o histórico do git também precisa ser limpo.
4. Antes de publicar ou compartilhar a pasta, faça a varredura: procure por `senha`, `token`, `chave`, `@`, números longos e nomes próprios.

## Checklist final

- [ ] Nenhum segredo no texto.
- [ ] Nenhum dado de terceiro identificável.
- [ ] Se vai ser público, alguém releu a pasta inteira.

## Erros comuns

- "É só um rascunho": rascunho também vai para o histórico do git.
- Colar o texto de uma conversa sem reler.

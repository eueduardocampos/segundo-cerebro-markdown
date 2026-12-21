---
titulo: Skill: conferir atualizações do modelo
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: ativo
---

# Conferir atualizações do modelo

## Quando usar

- Na **rotina quinzenal** que a pessoa aprovou na instalação (ver [[10-skills/10-instalar-e-personalizar]]).
- Quando a pessoa perguntar "o modelo tem novidade?".

## O que esta skill faz e não faz

Ela **só lê** o repositório do modelo e **mostra** o que há de novo. Nada é aplicado sem a pessoa aprovar, e **nada do cérebro dela é enviado para fora**: nunca faça push, comentário ou pull request no repositório do modelo.

## Passo a passo

1. Leia [[60-recursos/30-versao-do-modelo]]: repositório, branch instalada, data da instalação e da última checagem.
2. Busque a versão atual **da mesma branch** fora da pasta do cérebro (um clone temporário ou a leitura direta das páginas do repositório).
3. Leia o arquivo `00-governanca/30-novidades-do-modelo.md` da versão atual e separe as entradas **posteriores à última checagem**.
4. Para cada novidade, escreva em linguagem simples: o que é, o que muda para a pessoa e se mexe em algo que ela já personalizou. Se existir uma branch mais indicada para o uso dela, diga em uma frase.
5. **Mostre a lista e pergunte o que aplicar.** Sem resposta, não aplique nada.
6. Aplique só o aprovado. Arquivos novos e skills novas entram direto. Em arquivo que a pessoa já editou, mostre a diferença e pergunte antes. Nunca sobrescreva.
7. Registre em [[60-recursos/30-versao-do-modelo]]: data da checagem, novidades aplicadas e ignoradas. Atualize o histórico dos arquivos alterados ([[10-skills/40-versionar]]).
8. Sem novidade: diga em uma linha e só registre a data.
9. Sem acesso ao repositório: avise em uma linha e tente na próxima rotina.

## Checklist final

- [ ] Nada aplicado sem aprovação.
- [ ] Nenhum arquivo personalizado foi sobrescrito.
- [ ] Data da checagem registrada.
- [ ] Nada saiu do cérebro para o repositório.

## Erros comuns

- Aplicar tudo "porque é só melhoria".
- Trocar de branch sem a pessoa pedir.

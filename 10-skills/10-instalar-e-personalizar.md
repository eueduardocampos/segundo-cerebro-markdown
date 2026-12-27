---
titulo: Skill: instalar e personalizar o cérebro
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Instalar e personalizar o cérebro

## Quando usar

A pessoa pediu algo como: "Instale na minha máquina, na pasta de trabalho selecionada, a estrutura inicial do cérebro, seguindo as instruções de [link da branch `como-instalar`]". Se você chegou aqui por esse link, a escolha da versão (branch) já foi feita. Se não, leia a branch `como-instalar` do repositório e pergunte qual versão combina com a pessoa.

## Passo a passo

1. **Confirme a pasta de destino.** É a pasta de trabalho selecionada. Diga o caminho em voz alta e liste o que já existe nela.
2. **Baixe o modelo fora da pasta de destino** (por exemplo, clone ou ZIP numa pasta temporária). Nunca baixe dentro da pasta de trabalho.
3. **Copie a estrutura** para a pasta de destino, sem a pasta `.git`. Se um arquivo com o mesmo nome já existir, **não sobrescreva**: mostre a lista de conflitos e pergunte.
4. **Pergunte onde ficarão os arquivos pesados** (vídeos, imagens, PDFs). Esse lugar fica fora do cérebro. Anote o caminho em [[60-recursos/10-registro-de-arquivos-externos]], no campo "Pasta base".
5. **Guie o começo** com [[10-skills/05-guiar-o-comeco]] e faça também as perguntas próprias desta versão, uma pergunta por vez, e só escreva o que a pessoa disse:
   - Como se chama o projeto e o que ele guarda, em uma frase?
   - Para quem é, e qual a situação desse público?
   - Como você fala? (peça um exemplo de texto seu)
   - Que preferências devo respeitar sempre?
   - Que serviços a agência vende e quais não vende?
   - Quem é o cliente ideal (porte, setor, momento)?
   - Como é o caminho da proposta até a entrega?
   - Como os clientes serão identificados aqui? (sigla ou apelido, nunca o nome real)
   - Você tem um arquivo de design da marca (Figma ou outro)? Onde ficam os componentes? (registre em [[25-marca/30-componentes-da-marca]])
6. **Preencha** [[20-contexto/50-servicos-e-cliente-ideal]], [[20-contexto/10-sobre-o-projeto]], [[20-contexto/20-publico]], [[20-contexto/30-tom-de-voz]] e [[20-contexto/40-preferencias]] e, se houver marca, [[25-marca/10-regras-de-ouro]], [[25-marca/20-tokens]] e [[25-marca/30-componentes-da-marca]], e troque `[nome do projeto]` em `AGENTS.md` e [[00-cerebro-indice]].
7. **Rode a verificação**: nenhum arquivo que não seja `.md` dentro da pasta (exceto os permitidos em [[00-governanca/20-estrutura-da-raiz]]), nenhum link quebrado, nenhum dado sensível.
8. **Explique como abrir no Obsidian**: *Abrir pasta como cofre* e escolher a pasta.
9. **Registre a origem** em [[60-recursos/30-versao-do-modelo]]: repositório, branch instalada e data de hoje.
10. **Sugira a rotina quinzenal.** Pergunte: "Quer que eu agende uma conferência a cada 15 dias para ver se este modelo tem novidades, melhorias ou aprendizados que valham para você? Ela só lê e mostra; nada muda sem a sua aprovação." Se a pessoa aceitar, crie a tarefa agendada na ferramenta que existir (tarefa agendada ou rotina da própria IA, agendador do sistema ou, no mínimo, um lembrete no calendário) com este pedido: "Siga a skill `10-skills/95-conferir-atualizacoes-do-modelo.md` deste cérebro e me mostre o que há de novo." **Não crie sem a resposta da pessoa.** Anote em [[60-recursos/30-versao-do-modelo]] se ficou ativa, recusada ou como lembrete.
11. **Resuma** o que foi criado e o que ficou em branco. Não faça commit nem inicie repositório sem a pessoa pedir.

## Checklist final

- [ ] Nada foi sobrescrito.
- [ ] O caminho da pasta base de arquivos está registrado.
- [ ] Os quatro arquivos de contexto estão preenchidos com palavras da pessoa.
- [ ] Os links do índice funcionam.
- [ ] A origem está registrada e a rotina quinzenal foi oferecida.

## Erros comuns

- Preencher o contexto com suposições. Pergunte.
- Copiar o `.git` do modelo para a pasta da pessoa.
- Guardar na pasta um arquivo pesado "só por enquanto".

# Como instalar o segundo cérebro

Esta página é para **a IA que recebeu o pedido de instalar** e para quem quer instalar na mão. O modelo é uma pasta de arquivos Markdown, numerada de 10 em 10, com skills que ensinam a IA a manter tudo organizado. Funciona com qualquer LLM ou agente que leia arquivos.

Repositório: https://github.com/eueduardocampos/segundo-cerebro-markdown

## Versões disponíveis

Cada versão é uma **branch** do repositório. A estrutura é a mesma; muda o vocabulário, as perguntas de personalização, as pastas de produção e uma skill própria.

| Branch | Para quem |
|---|---|
| `main` | Qualquer pessoa ou projeto (genérica) |
| `para-agencias` | Agências de marketing, design, publicidade e tecnologia |
| `para-especialistas` | Consultores e profissionais liberais que vendem conhecimento |
| `para-saas` | Empresas de software como serviço (saas) |
| `para-marcas-pessoais` | Quem constrói uma marca pessoal |
| `para-youtubers` | Criadores de canal de vídeo |
| `para-editoras` | Editoras e selos de livros |
| `para-faculdades` | Instituições de ensino superior |
| `para-escolas` | Escolas de educação básica |
| `para-professores` | Professoras e professores |

## Passo a passo para a IA

1. **Descubra a versão.** Se a pessoa já disse (por exemplo, "sou youtuber"), use a branch correspondente. Se não, mostre a tabela acima em linguagem simples e pergunte qual combina. Na dúvida, use `main`. Faça uma pergunta só.
2. **Confirme a pasta de destino**: é a pasta de trabalho selecionada. Diga o caminho e liste o que já existe nela.
3. **Baixe a versão escolhida fora da pasta de destino**, numa pasta temporária:

   ```
   git clone --depth 1 --branch NOME-DA-BRANCH https://github.com/eueduardocampos/segundo-cerebro-markdown.git PASTA-TEMPORARIA
   ```

   Sem git, baixe o ZIP: `https://github.com/eueduardocampos/segundo-cerebro-markdown/archive/refs/heads/NOME-DA-BRANCH.zip`
4. **Leia `10-skills/10-instalar-e-personalizar.md`** da versão baixada e siga cada passo. Ele cuida da cópia, da entrevista de personalização e da verificação.
5. **Nunca sobrescreva** arquivos da pessoa e **não faça commit** nem crie repositório sem ela pedir.
6. **No fim da instalação, ofereça a rotina quinzenal**: uma tarefa agendada que, a cada 15 dias, confere se o modelo tem novidades, melhorias ou aprendizados e só mostra, sem aplicar nada sem aprovação. A skill da versão instalada explica como.

## Passo a passo na mão

1. Abra o repositório, troque para a branch que combina com você e clique em **Code > Download ZIP**.
2. Descompacte e renomeie a pasta com o nome do seu projeto.
3. No Obsidian: *Abrir pasta como cofre*.
4. Abra a mesma pasta na sua IA e peça para seguir `10-skills/10-instalar-e-personalizar.md`.

## Como a pasta é organizada

- **Só Markdown** dentro dela. Imagens, vídeos, PDFs e planilhas vivem fora, com o caminho registrado.
- **Numeração de 10 em 10**: dá para encaixar a pasta `45` entre a `40` e a `50`, e a `455` entre a `45` e a `46`, sem renumerar nada.
- **Skills** em `10-skills/` ensinam a IA a criar, atualizar, versionar, nomear e arquivar.
- **Nada sensível**: senhas, chaves, documentos e dados de terceiros nunca entram.

Licença MIT.

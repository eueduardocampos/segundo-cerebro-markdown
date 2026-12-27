# Segundo cérebro em Markdown, para qualquer IA

*A plain-Markdown folder template for a second brain that works with any LLM or AI agent (Claude, ChatGPT, Gemini and others) and opens in Obsidian. In Portuguese.*

Uma pasta pronta, só de texto, que serve para qualquer projeto, trabalho ou área da vida e funciona com **qualquer IA que leia arquivos** (Claude, ChatGPT, Gemini, Cursor, agentes locais). A IA lê as regras da pasta antes de agir, então ela cria, atualiza e organiza arquivos do mesmo jeito toda vez, sem você precisar explicar de novo.

> **Versão `para-especialistas`**: esta é a mesma estrutura da `main`, ajustada para consultores e profissionais liberais que vendem conhecimento. A versão genérica está na branch `main`.

## A sua IA vira o guia

Depois de instalado, você não precisa ler nada. A IA conduz o começo (uma foto de como ela responde hoje, seis perguntas, o cérebro preenchido e um teste numa conversa nova) e cuida da manutenção quando você pede:

- "Guarde isso no meu cérebro."
- "O que eu tenho sobre tal assunto?"
- "Vamos fazer a revisão da semana."
- "Arquive isso."

Isso é automático com uma IA que grava arquivos. Só pela conversa, ela devolve o arquivo atualizado e você troca no projeto.

Método de [Eduardo Campos](https://github.com/eueduardocampos).

## Instalar com a IA (jeito mais fácil)

Abra a sua IA com acesso a arquivos (por exemplo, Claude Code, Codex ou Gemini CLI) na pasta onde você quer o seu cérebro e peça:

> Instale na minha máquina, na pasta de trabalho selecionada, a estrutura inicial do cérebro, seguindo as instruções de: https://github.com/eueduardocampos/segundo-cerebro-markdown/tree/como-instalar

A IA lê a explicação, pergunta qual **versão** combina com você (veja a tabela abaixo), copia a estrutura sem apagar nada seu e faz algumas perguntas para personalizar. O passo a passo dela está em [`10-skills/10-instalar-e-personalizar.md`](10-skills/10-instalar-e-personalizar.md).

## Instalar na mão

1. Clique em **Use this template** (ou **Code > Download ZIP**) e baixe a pasta.
2. Troque o nome da pasta pelo nome do seu projeto (por exemplo, `meu-cerebro`).
3. No **Obsidian**: *Abrir pasta como cofre*. Ative a visualização em gráfico para ver as notas se ligando.
4. Na sua **IA**: abra a mesma pasta e peça para ela seguir [`10-skills/10-instalar-e-personalizar.md`](10-skills/10-instalar-e-personalizar.md).

## A ideia

1. O cérebro é uma **pasta de arquivos no seu computador**, não um aplicativo nem um serviço na nuvem.
2. **Só existe Markdown (`.md`) dentro dela.** Imagem, vídeo, áudio, PDF, planilha e código vivem em outro lugar, e o caminho de cada um fica registrado aqui.
3. As pastas têm **números de 10 em 10** (`00`, `10`, `20`...). Precisa de uma pasta entre a `40` e a `50`? Crie a `45`. Sem renumerar nada, para sempre.
4. A pasta `10-skills/` ensina a IA a criar, atualizar, versionar, nomear e arquivar. Se a regra mudar, você muda o arquivo e a IA passa a seguir a nova.
5. O `AGENTS.md` da raiz é a **porta de entrada**: toda sessão começa por ele. É o nome que a maioria das ferramentas de IA já procura. Se a sua pedir outro (`CLAUDE.md`, `GEMINI.md`), copie o conteúdo com esse nome.
6. **Nada sensível mora aqui.** Senha, chave, documento pessoal e dado de terceiros ficam fora. Ver [`10-skills/15-nao-guardar-dado-sensivel.md`](10-skills/15-nao-guardar-dado-sensivel.md).

## Estrutura

| Pasta | Para que serve |
|---|---|
| `00-governanca/` | As regras da própria pasta e os modelos de arquivo |
| `10-skills/` | Os passos que a IA segue para mexer no cérebro |
| `15-expertise/` | Só nesta versão: métodos de trabalho em passo a passo para especialistas |
| `20-contexto/` | Quem é você ou o projeto: sobre, público, tom de voz, preferências |
| `25-marca/` | Identidade da marca em texto: regras, tokens e o registro dos componentes |
| `30-projetos/` | Uma pasta por projeto ou peça em andamento |
| `40-conhecimento/` | O que você aprendeu e quer reaproveitar: estudos, referências, métodos |
| `50-producao/` | O que você produz e entrega, com o passo a passo |
| `60-recursos/` | Ferramentas, sistemas e o registro dos arquivos que vivem fora do cérebro |
| `90-arquivo/` | O que ficou obsoleto. A IA só lê se você pedir |

Os nomes são genéricos de propósito. Troque, acrescente e reordene com a skill [`10-skills/70-criar-pasta-nova.md`](10-skills/70-criar-pasta-nova.md).

## Versões disponíveis

A `main` é a versão **genérica**. Cada branch abaixo é a mesma estrutura, ajustada para um tipo de uso: perguntas de personalização, pastas de produção e uma skill própria.

| Branch | Para quem |
|---|---|
| `main` | Qualquer pessoa ou projeto (genérica) |
| `para-agencias` | Agências de marketing, design, publicidade e tecnologia |
| `para-especialistas` | Consultores e profissionais liberais que vendem conhecimento |
| `para-saas` | Empresas de software como serviço |
| `para-marcas-pessoais` | Quem constrói uma marca pessoal |
| `para-youtubers` | Criadores de canal de vídeo |
| `para-editoras` | Editoras e selos de livros |
| `para-faculdades` | Instituições de ensino superior |
| `para-escolas` | Escolas de educação básica |
| `para-professores` | Professoras e professores |
| `como-instalar` | Só as instruções de instalação, para a IA escolher a versão |

## Licença

MIT. Use, copie e adapte à vontade.

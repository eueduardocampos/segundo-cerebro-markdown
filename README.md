# Segundo cérebro com Obsidian e Claude Code

*A folder template to build a second brain with Obsidian and Claude Code (in Portuguese).*

Uma pasta pronta, em texto, que a sua IA lê antes de trabalhar com você. Você abre a mesma pasta no **Obsidian** (para ver e navegar) e no **Claude Code** (para a IA ler e escrever). É a estrutura que eu mostro nos vídeos do canal.

## A ideia em quatro linhas

1. O segundo cérebro é uma **pasta de arquivos no seu computador**. Não é um aplicativo nem um serviço na nuvem.
2. Tudo é **texto em Markdown**, organizado em blocos numerados. A IA abre o índice, descobre onde está o que precisa e lê só aquele bloco.
3. O arquivo `CLAUDE.md` na raiz é a **porta de entrada**: toda sessão nova começa por ele, então você nunca precisa explicar tudo de novo.
4. O que a IA aprendeu com você fica **salvo na pasta**, e não na memória de uma conversa.

## Como usar

1. Clique em **Use this template** (ou **Code > Download ZIP**) e baixe esta pasta.
2. Troque o nome da pasta pelo nome do seu projeto (por exemplo, `meu-cerebro`).
3. No **Obsidian**: *Abrir pasta como cofre* e escolha a pasta. Ative a **Visualização em gráfico** para ver as notas se ligando.
4. No **Claude Code** (ou no Claude desktop, na aba de código, com o ambiente **Local**): abra a **mesma pasta**.
5. Peça ao Claude para personalizar, com os prompts de [`COMO-USAR-COM-O-CLAUDE.md`](COMO-USAR-COM-O-CLAUDE.md).

Dica: falar em vez de digitar acelera tudo. Eu uso o Wispr Flow para ditar os pedidos ao Claude.

## Estrutura

| Bloco | Para que serve |
|---|---|
| `00-governanca/` | As regras da própria pasta: nomes, numeração, o que pode ficar na raiz e os modelos de cada peça |
| `01-editoria/` | O coração: posicionamento, público, tom de voz e banco de pautas |
| `02-marca/` | Identidade visual traduzida do seu design (Figma ou outro): regras de ouro, cores, fontes, caminhos |
| `03-youtube/` | O canal e uma pasta por vídeo |
| `04-newsletter/` | Uma pasta por edição e o acervo |
| `05-redes-sociais/` | Posts, carrosséis e vídeos curtos, uma pasta por peça |
| `06-produtos/` | O que você vende ou entrega a partir do conteúdo |
| `07-acervo/` | Mídia que se reaproveita entre peças |
| `08-metricas/` | O que foi medido e o que funcionou |
| `10-estudos/` | Pesquisa em andamento, uma pasta por estudo |
| `11-metodo/` | O passo a passo de produção |
| `12-sistemas/` | Ferramentas e automações que você usa |
| `96-repositorios-github/` | Registro dos repositórios de código |
| `99-obsoletos/` | O que foi descontinuado (a IA só abre se você pedir) |

O `09` fica livre de propósito: o conteúdo cresce de `01` até `09` e os blocos de trabalho começam no `10`, então bloco novo nunca obriga a renumerar nada. A estrutura está pensada para quem produz conteúdo; se o seu uso é outro (empresa, estudo, projetos), renomeie os blocos `01` a `09` e mantenha as regras de [`00-governanca/`](00-governanca/00-governanca-indice.md).

## Conversacional ou estrutural?

Conteúdo **conversacional** ainda está em construção e muda toda hora: fica no chat ou em `10-estudos/`. Conteúdo **estrutural** já foi validado e pode virar rotina: vai para o bloco certo e passa a valer para a IA. Só o estrutural entra nos blocos numerados.

## Licença

MIT. Copie, adapte e use como quiser. Feito por [Eduardo Campos](https://eueduardocampos.com.br).

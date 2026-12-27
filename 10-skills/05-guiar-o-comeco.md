---
titulo: Skill: guiar o começo do cérebro
tipo: skill
versao: 1.0
atualizado: 2026-12-27
status: skill
---

# Guiar o começo do cérebro

## Quando usar

O cérebro ainda está em branco (o `AGENTS.md` ainda mostra `[nome do projeto]`), ou a pessoa pediu "me ajude a começar". Você é o guia: a pessoa não precisa ler nenhum arquivo desta pasta.

**Terminou bem quando** ela abre uma conversa nova, faz um pedido curto e recebe uma resposta que já sabe quem ela é.

## Como conduzir

- Uma coisa por mensagem: uma pergunta ou um passo. Espere a resposta.
- Fale em português comum. Nada de "branch", "commit" ou "repositório" se a pessoa não usar essas palavras.
- Diga onde ela está: "etapa 2 de 6".
- Escreva só o que ela disse. O que faltar fica em branco, sem suposição.
- Ao terminar cada etapa, atualize a linha "Começo guiado" em [[60-recursos/30-versao-do-modelo]]. Se ela parar no meio, é dali que você retoma.
- Fale de lugares em palavras ("na parte sobre o seu jeito de escrever"), não em caminhos de arquivo.

## Antes de começar

Veja se você consegue criar e mudar arquivos nesta pasta. Se não consegue, leia [[10-skills/97-usar-so-pela-conversa]] e diga a ela, logo na primeira mensagem, que as atualizações vão depender de ela trocar um arquivo.

## Etapa 1 de 6: a foto do "antes"

1. Explique em até quatro frases: toda conversa nova com uma IA começa do zero, e este cérebro é o que a IA lê antes de começar. São textos comuns, que ficam com a pessoa.
2. Peça **um pedido real** que ela faria para uma IA nesta semana, curto, como digitaria na correria.
3. Responda em até 120 palavras usando **só o pedido**. Não use nada do cérebro nem de outras ferramentas.
4. Guarde o pedido e a resposta nesta conversa. São a foto do antes.

## Etapa 2 de 6: a conversa

Avise que são seis perguntas, uma por vez, e faça a primeira. Pule a que ela já respondeu e não invente outras.

1. Como você quer ser chamado ou chamada, o que você faz e que nome tem o seu trabalho ou negócio? Sem nome, use o da pessoa.
2. Para quem é o que você produz, e o que essas pessoas mais pedem?
3. No que você está trabalhando agora? Até três coisas: em que pé está cada uma e como vai saber que terminou.
4. Cole um texto seu de que você gostou, de preferência do mesmo tipo do pedido da etapa 1.
5. O que te irrita nas respostas da IA, e o que ela deveria fazer sempre?
6. O que alguém que começasse a trabalhar com você hoje precisaria saber primeiro?

Se o passo 5 de [[10-skills/10-instalar-e-personalizar]] tem perguntas próprias desta versão, faça-as em seguida, uma por vez, pulando as repetidas.

Se o pedido da etapa 1 depende de um dado que falta (data, preço, lugar), pergunte e anote junto do pedido, não no cérebro. Pessoas de fora entram por apelido ou papel, sem telefone, e-mail ou documento.

Feche com um resumo curto e pergunte o que está errado. Corrija antes de seguir.

## Etapa 3 de 6: preencher o cérebro

Diga em poucas linhas o que vai escrever e onde. Com o sim dela:

| Resposta | Vai para |
|---|---|
| 1 | [[20-contexto/10-sobre-o-projeto]] e `[nome do projeto]` no `AGENTS.md` e em [[00-cerebro-indice]] |
| 2 | [[20-contexto/20-publico]] |
| 3 | um arquivo por projeto, `30-projetos/AAAA-MM-DD-nome/nome.md`, pelo [[00-governanca/modelos/20-modelo-projeto]], com uma linha no índice de projetos. Aqui não precisa de índice próprio nem de três arquivos |
| 4 | [[20-contexto/30-tom-de-voz]]: descreva o que dá para ver no texto e guarde o texto como exemplo |
| 5 | [[20-contexto/40-preferencias]] |
| 6 | onde couber; uma escolha que vale daqui para a frente vai para [[20-contexto/60-decisoes]], com o motivo |

Siga [[10-skills/20-criar-arquivo]] e atualize os índices. Depois limpe os arquivos preenchidos: apague as instruções que já vinham no modelo (as linhas com `>`; o texto dela fica), as seções e campos que ela não respondeu, os `...`, os `[marcadores]` e as linhas "(exemplo)"; troque `status: rascunho` por `status: ativo`. Confira se nenhum link quebrou. No fim, conte em cinco linhas o que foi criado.

## Etapa 4 de 6: ver no Obsidian (opcional)

Ofereça com [[10-skills/76-ver-no-obsidian]]. Se ela não quiser, siga.

## Etapa 5 de 6: o teste

O teste só vale numa **conversa nova**, porque nesta você já sabe tudo. Pergunte que programa ela está usando e guie um passo por vez: no aplicativo do Claude, abrir conversa nova na aba de código e escolher esta pasta; no Codex, abrir um chat novo nesta pasta; no terminal, abrir a ferramenta dentro dela. Só pela conversa, abrir uma conversa nova dentro do projeto. Entregue para copiar:

> Leia o meu cérebro antes de responder. Depois faça isto: [pedido da etapa 1]

Peça para ela voltar com a resposta. Compare com a foto do antes em duas ou três diferenças concretas. Se veio genérica, veja qual arquivo está pobre, melhore e repita.

## Etapa 6 de 6: ensinar a manter

1. Peça algo novo que ela vive reexplicando e guarde, seguindo [[10-skills/25-guardar-e-encontrar]].
2. Ensine as quatro frases: "guarde isso no meu cérebro", "o que eu tenho sobre...?", "vamos fazer a revisão da semana" e "arquive isso". Arquivar não apaga: só tira da frente.
3. Pergunte onde ficam as fotos e os outros arquivos dela e anote em [[60-recursos/10-registro-de-arquivos-externos]].
4. Ofereça um lembrete semanal para a revisão. Só crie se ela disser que sim.
5. Marque "concluído" na linha "Começo guiado".

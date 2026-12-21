---
titulo: Skill: arquivos que não são Markdown
tipo: skill
versao: 1.0
atualizado: 2026-12-21
status: skill
---

# Arquivos que não são Markdown

## A regra

**Dentro do cérebro só existe `.md`.** Imagem, vídeo, áudio, PDF, planilha, apresentação, código, zip e qualquer outro formato **vivem em outro lugar**. O cérebro guarda apenas o **caminho** e uma descrição.

Exceções: os arquivos de configuração da raiz (`.gitignore`, `LICENSE`, pasta `.obsidian/`).

## Por que

- A IA lê texto muito melhor do que binário.
- Arquivo pesado deixa o git, o backup e a sincronização lentos.
- Cada coisa em um lugar só: se o arquivo muda de lugar, você corrige uma linha no registro, não dezenas de notas.

## Quando usar

Apareceu um arquivo que não é `.md`: alguém anexou, a IA gerou, ou uma nota precisa citar um.

## Passo a passo

1. **Não salve dentro do cérebro.** Guarde na **pasta base de arquivos** (definida em [[60-recursos/10-registro-de-arquivos-externos]]), numa subpasta que espelhe a do cérebro. Exemplo: nota em `30-projetos/2026-12-21-lancamento` pede arquivos em `{pasta base}/30-projetos/2026-12-21-lancamento/`.
2. **Registre no [[60-recursos/10-registro-de-arquivos-externos|registro]]**, uma linha por arquivo ou por conjunto: nome, tipo, caminho a partir da pasta base, descrição, nota a que pertence e data.
3. **Na nota**, escreva uma seção "Arquivos" com o nome e um link para o registro. Não cole o caminho completo em vários lugares.
4. **Se a IA precisa do conteúdo** (por exemplo, um PDF ou uma planilha), peça para ela converter para Markdown, salve o `.md` no cérebro e registre o original como fonte.
5. **Se o arquivo mudar de lugar**, corrija só a linha do registro.

## Como registrar o caminho

- Use o caminho **relativo à pasta base** (`30-projetos/.../capa.png`). A pasta base é a única linha com caminho absoluto.
- Em computadores diferentes a pasta base pode ser outra: por isso só ela muda.

## Checklist final

- [ ] Nenhum arquivo não-`.md` dentro do cérebro.
- [ ] Linha no registro.
- [ ] Nota com link para o registro.

## Erros comuns

- Soltar uma imagem na pasta da nota "para facilitar".
- Registrar o caminho completo em cada nota.

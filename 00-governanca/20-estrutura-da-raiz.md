---
titulo: Estrutura da raiz
tipo: regra
versao: 1.0
atualizado: 2026-12-21
status: regra
---

# Estrutura da raiz

← [[00-governanca/00-governanca-indice]]

Na raiz só pode haver:

| Item | Para que serve |
|---|---|
| `README.md` | Apresenta o modelo para quem chega pelo GitHub |
| `AGENTS.md` | Porta de entrada da IA (instruções para qualquer LLM) |
| `CLAUDE.md` | Só um ponteiro para o `AGENTS.md`, para ferramentas que procuram esse nome |
| `LICENSE` | Licença, se a pasta for publicada |
| `metodologia-segundo-cerebro.pdf` | A metodologia do modelo, para a pessoa ler. É a única exceção ao "só Markdown" |
| `00-cerebro-indice.md` | O mapa geral |
| Pastas numeradas (`00-`, `10-`, `20-`...) | Todo o resto |
| Arquivos de configuração (`.gitignore`, `.obsidian/`) | Ferramentas |

Qualquer outra coisa vai para a pasta numerada que combina com o conteúdo. Se nenhuma combina, use a skill [[10-skills/70-criar-pasta-nova]].

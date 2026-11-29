---
name: lorran-orquestrador
description: Use em todo pedido de conteúdo do Lorran (@lorrandev) que mexa no fluxo de produção - anotar ideia, montar a semana, roteirizar algo da pauta, "o que tenho hoje?", "gravei", "postei, deu X", revisão da semana, ou ver o quadro. Abre o repo lorrandev-content (estado de tudo) e segue o CLAUDE.md de lá; a criação passa pela lorran-conteudo.
---

# Orquestrador de conteúdo · @lorrandev

## O que faz
O estado da produção de conteúdo do Lorran (ideias, pauta, roteiros, status, resultados, aprendizados) vive no repo privado `lorransantosdev/lorrandev-content`, que também é o vault do Obsidian dele. Esta skill só conecta esse repo e passa o comando para o `CLAUDE.md` de lá. Assim qualquer chat, no celular ou no notebook, começa sabendo de tudo.

## Como trabalhar
1. **Conectar o repo.**
   - Se a sessão já está dentro do repo (Claude Code aberto nele, ou a pasta `lorrandev-content` já existe com `.git`), use ela e rode `git pull --rebase`.
   - Senão, chame a ferramenta de adicionar repositório com `owner: lorransantosdev`, `repo: lorrandev-content`, acesso **push**, e clone como ela indicar (normalmente `git clone --depth 1 https://github.com/lorransantosdev/lorrandev-content`).
   - Se não houver como acessar o GitHub nesta sessão, diga isso em uma linha, ajude com o pedido do mesmo jeito e no fim entregue o conteúdo pronto pra ele colar no arquivo certo.
2. **Ler e seguir `CLAUDE.md` do repo.** Ele tem o roteamento (o que ele diz → o que fazer), o ciclo de status, as regras de commit e a divisão com a skill `lorran-conteudo`. Se o `CLAUDE.md` conflitar com esta skill, vale o `CLAUDE.md`.
3. **Fechar.** Commit + push (um commit por interação, mensagem em inglês com Conventional Commits) e responda curto: o que mudou + o próximo passo.

## Regras
- Nunca apagar arquivo do repo; descartar = `status: arquivado`.
- Nunca inventar número, vaga, prazo ou métrica.
- Vídeo, foto e áudio bruto não entram no repo: só o link do Drive.
- Git em sessão nova: configure `user.name "Lorran Santos"` e `user.email "lorransantosdev@users.noreply.github.com"` se não houver identidade.

# Trazer App Existente (`fab-trazer-app-existente`)

## Edição terminal

Skill para agentes que trabalham pelo terminal (Claude Code, Codex, OpenCode, Cursor, Gemini CLI) com o CLI
`@fabappai/cli`. Só existe nesta edição: no Studio, trazer um app de fora é a importação de código da própria
plataforma, feita pela IA do Studio. No plano Dev, que não inclui essa IA, quem traz o app é o agente do dono, e
esta skill é o roteiro.

Faz o agente trazer para a Fabapp um app escrito fora dela (repositório do GitHub, ZIP, projeto do Lovable, Bolt, v0
ou Replit, app em Next.js ou Vite com Supabase ou Firebase): inventário em `MIGRACAO.md`, tabela "de, para" com o que
muda e o que não atravessa, aprovação do dono antes de construir, reconstrução na ordem dados, marca, imagens, rotas, telas,
servidor e registros, conferência tela por tela contra o original e entrega com o que ficou de fora.

- **Categoria:** other
- **Etapas:** edit
- **Arquivos:** `SKILL.md`, `references/de-para.md` (equivalências) e `references/fabapp-cli.md` (o contrato da
  plataforma, copiado por `scripts/sync-cli-reference.sh`).

## Origem

Escrita pela Equipe Fabapp a partir do que a importação de código da plataforma faz (leitura do projeto, plano,
reconstrução tela por tela, relatório) e do contrato do CLI. Sem material de terceiros.

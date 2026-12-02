# Como trabalhar com a equipa NEXO no Microsoft Edge

## Separador/ferramenta para cada função

1. GitHub — repositório privado, Issues, branches, Pull Requests, diffs e histórico. É a fonte oficial do código.
2. Google AI Studio — Gemini Build Mode. Liga o projecto ao repositório pela área Settings > GitHub, se essa opção estiver disponível na conta. Usa a sincronização para trazer/enviar alterações, sempre verificando branch e diff.
3. Gemini Web (`gemini.google.com`) — pode importar um repositório para análise; essa importação é uma fotografia do estado no momento e não sincroniza alterações nem escreve no GitHub. Para editar/sincronizar, usa AI Studio Build Mode.
4. Claude Code Web (`claude.ai/code`) — liga a GitHub App e concede acesso apenas ao repositório NEXO. Atribui tarefas independentes; revê o branch/PR criado.
5. Codex (`chatgpt.com/codex`) — liga o GitHub e prepara ambiente para o repositório. Cada tarefa usa um workspace isolado; revê o resultado e guarda alterações importantes no Git.
6. ChatGPT — usa esta conversa para arquitectura, planeamento, prompts, revisão de PRs e decisões. A ligação GitHub do ChatGPT, quando disponível e autorizada, serve para consultar o repositório; não presumir que pode escrever/push.
7. GitHub Copilot — no repositório, usa Copilot Chat para perguntas, explicações e revisão. As funções de agente no GitHub.com dependem do plano e da disponibilidade da conta.

## Preparação do navegador
- Abre o Microsoft Edge e inicia sessão nas contas certas.
- Cria uma pasta de Favoritos chamada `NEXO ANGOLA`.
- Guarda os endereços do GitHub repo, Google AI Studio, Gemini, Claude Code, Codex e ChatGPT.
- Mantém uma janela ou separador por serviço; não partilhes credenciais entre sessões.
- Usa perfis Edge separados se tiveres contas pessoais e de projecto diferentes.

## Rotina de trabalho por tarefa
1. No GitHub, cria uma Issue com objectivo, escopo, critérios de aceitação e testes.
2. Escolhe um único agente para implementar. Atribui-lhe uma branch própria, por exemplo `feat/catalog-stock-freshness` ou `fix/firestore-admin-list`.
3. Outro agente pode fazer revisão independente, preferencialmente em modo read-only, sem tocar nos mesmos ficheiros.
4. O agente implementador entrega um Pull Request e lista os testes reais executados.
5. No GitHub, compara o diff, verifica CI, segredos e alterações em regras/índices.
6. Traz para ChatGPT o link/descrição do PR e as observações do revisor. Decide-se se está pronto.
7. Só o proprietário aprova e faz merge. Depois, sincroniza o branch principal com Google AI Studio.

## Regras para evitar conflitos
- Nunca deixar dois agentes editar a mesma branch simultaneamente.
- Nunca mandar Gemini, Claude e Codex fazerem a mesma alteração e depois substituir ficheiros uns dos outros.
- Para revisão independente, pedir análise sem editar.
- Não colar tokens, passwords, `.env`, chaves privadas ou service-account JSON nos chats.
- Nunca autorizar deploy ou merge automático sem revisão humana.
- Ao retomar trabalho, cada agente deve ler `AGENTS.md`, `NEXO-TEAM-BRIEF.md` e o estado mais recente do branch.

## Nota sobre Microsoft Edge e Claude
Claude Code Web funciona no browser em `claude.ai/code`. Separadamente, Claude Code também pode integrar-se com o Edge através da extensão Claude in Chrome, que é uma funcionalidade para testar e controlar páginas no navegador a partir de uma sessão Claude Code local; não é necessária para a colaboração GitHub/PR normal.

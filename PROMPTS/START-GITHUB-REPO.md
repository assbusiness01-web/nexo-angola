# Instrução inicial para o repositório GitHub

Este repositório é a fonte oficial do código do NEXO ANGOLA. O projecto é uma plataforma modular para Angola, começando comercialmente pelo NEXO Abastece, uma solução B2B de abastecimento entre pequenos comerciantes e fornecedores.

A versão 1.0 utiliza React, TypeScript, Vite/PWA, Express, Firebase Authentication, Cloud Firestore e IndexedDB. A visão de longo prazo inclui outros módulos, mas estes permanecem fora do âmbito comercial da v1.0.

Regras de colaboração:
- Proteger `main`; todas as alterações entram por Pull Request.
- Exigir revisão humana antes do merge.
- Usar branches separadas para Gemini, Claude Code, Codex e outras ferramentas.
- Não guardar `.env`, tokens, chaves privadas, credenciais Firebase ou dados pessoais reais.
- Activar verificações CI para testes de domínio, servidor, TypeScript, lint e build.
- Alterações a `firestore.rules`, índices, autenticação, autorização e operações transaccionais requerem revisão técnica reforçada.
- Não permitir deploy ou merge automático sem aprovação do proprietário.

Os ficheiros `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md` fornecem instruções aos diferentes agentes. `NEXO-TEAM-BRIEF.md` é o briefing comum.

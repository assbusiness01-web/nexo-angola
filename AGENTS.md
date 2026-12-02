# Instruções comuns para agentes de IA — NEXO ANGOLA

Antes de qualquer trabalho, lê `NEXO-TEAM-BRIEF.md`, `README.md`, `docs/PRD.md`, `docs/SECURITY.md`, `docs/DATABASE.md` e `docs/EXECUTION_PLAN.md`.

## Contexto
O primeiro produto comercial é o NEXO Abastece, plataforma B2B de abastecimento para pequenos comerciantes angolanos. O âmbito exacto e as exclusões estão em `NEXO-TEAM-BRIEF.md` e `docs/PRD.md`.

## Regras de trabalho
- Confirma o estado real dos ficheiros antes de concluir que uma tarefa está implementada.
- Não reescrevas a stack actual (React + TypeScript + Vite PWA + Express + Firebase Authentication + Cloud Firestore + IndexedDB) sem autorização e justificação.
- Não trabalhes directamente na `main`; usa uma branch exclusiva e prepara Pull Request.
- Não alteres ficheiros fora do âmbito atribuído sem explicar e pedir autorização.
- Não coloques segredos ou dados pessoais reais no código, logs, testes ou commits.
- Não confies em funções enviadas pelo frontend. Valida identidade e autorização no servidor e nas regras Firestore.
- Não enfraqueças regras de segurança para fazer testes passar.
- Mantém operações de cotação/encomenda transaccionais e idempotentes.
- Não faças efeitos externos dentro de callbacks de transacções que possam ser repetidos.
- Não declares uma operação offline como concluída antes da confirmação do servidor.
- Distingue dados demonstrativos, declarados e verificados.
- Não implementes pagamentos próprios, carteira, USSD real, NEXO Resolve, NEXO Circular ou outros módulos fora da v1.0.
- Não faças deploy, não publiques, não fundas PRs e não alteres Firebase de produção sem aprovação humana explícita.

## Qualidade obrigatória
Antes de entregar:
1. Executa os testes relevantes.
2. Executa `npm test`, `npm run test:server`, `npx eslint firestore.rules`, `npx tsc --noEmit` e `npm run build` quando a alteração os afectar.
3. Executa `npm run test:rules` quando Java e Firebase Emulator estiverem disponíveis. Se não estiverem, declara explicitamente que ficou pendente.
4. Revê o diff, possíveis segredos e efeitos nas permissões.
5. Actualiza a documentação quando a implementação mudar.

## Formato da entrega
Indica objectivo, abordagem, ficheiros alterados, testes e resultados exactos, itens não testados, riscos e branch/PR. Não inventes resultados.

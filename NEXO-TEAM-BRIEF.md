# NEXO ANGOLA — Briefing comum da equipa

## 1. Missão

Construir uma plataforma digital angolana, modular e acessível, que ligue consumidores, comerciantes, fornecedores, prestadores de serviços e, futuramente, instituições. O produto inicial e único foco comercial da versão 1.0 é o **NEXO Abastece**: uma plataforma B2B de abastecimento que permite a pequenos comerciantes criar listas de compra multi-artigo, pedir cotações a fornecedores, comparar propostas, aceitar uma cotação e acompanhar a encomenda e a entrega.

O propósito de longo prazo é suportar vários serviços e sectores em Angola. A expansão só acontece depois de o primeiro fluxo comercial demonstrar procura e funcionar com segurança.

## 2. Âmbito da versão 1.0

### Incluído
- Contas e perfis de compradores/comerciantes e fornecedores.
- Registo e estados de fornecedores: demonstração, registado, em análise, verificado ou rejeitado, conforme o modelo actual do código.
- Catálogo de produtos com unidade, preço, quantidade mínima, disponibilidade declarada, fornecedor, zona de entrega e data da última actualização.
- Pedidos de cotação com vários artigos (`items[]`).
- Cotações por fornecedor, comparação de preços e condições.
- Aceitação atómica de uma única cotação por pedido.
- Encomendas, estados, eventos, prova de entrega quando aplicável, reclamações e avaliações.
- Painel administrativo com permissões por função.
- PWA responsiva e rascunhos offline com sincronização idempotente.

### Fora do âmbito comercial da versão 1.0
- Carteira digital própria ou custódia de dinheiro dos clientes.
- Processamento de pagamentos próprio. Na fase inicial, pagamento directo entre comprador e fornecedor.
- USSD real, até existir acordo técnico e comercial com uma operadora/agregador.
- NEXO Resolve, NEXO Circular e outros módulos comerciais.
- Empréstimos, crédito ou serviços financeiros regulados.

As vistas demonstrativas podem continuar visíveis se já existirem, mas têm de estar claramente identificadas como demonstração e não podem parecer ofertas comerciais reais.

## 3. Arquitectura de referência actual

Não reescrever nem migrar a stack sem uma justificação técnica demonstrada e aprovação do responsável pelo produto.

- Frontend: React, TypeScript, Vite e PWA.
- Backend: Node.js e Express, APIs REST e validação Zod.
- Identidade: Firebase Authentication (Google, conforme configuração actual).
- Dados: Cloud Firestore e regras Firestore.
- Sessão de servidor: fluxo Firebase ID token → verificação no servidor → sessão HMAC, conforme implementação actual; confirmar sempre o código real antes de alterar.
- Offline: IndexedDB, fila local e sincronização idempotente.
- Testes: testes unitários de domínio, integração Express, testes de regras Firestore no Emulator Suite e testes manuais de ponta a ponta.

Ficheiros e documentação essenciais a consultar antes de alterar o projecto:
- `README.md`
- `docs/PRD.md`
- `docs/SECURITY.md`
- `docs/DATABASE.md`
- `docs/EXECUTION_PLAN.md`
- `docs/AUDITORIA_E_ARQUITECTURA_NEXO_ABASTECE.md`
- `firestore.rules`
- `firestore.indexes.json`
- `firestore.rules.test.ts`
- `server/firebaseJwt.ts`, `server/auth.ts`, `server/routes.ts`
- `src/lib/firebase.ts`, `src/lib/firestoreStore.ts`, `src/lib/offlineDb.ts`

A documentação é contexto, não prova. Quando houver divergência, inspeccionar código, regras, configuração e testes; corrigir a documentação para reflectir a realidade e explicar a divergência.

## 4. Estado técnico reportado na última execução do Gemini

Este é o estado descrito no relatório mais recente, ainda sujeito a revisão independente no repositório:
- `npm test`: 9/9 testes de domínio aprovados.
- `npm run test:server`: 6/6 testes de integração Express aprovados, incluindo testes reportados para Firebase JWT, HMAC, RBAC, revogação, suspensão e DEMO_MODE.
- `npx eslint firestore.rules`: aprovado.
- `tsc --noEmit`: aprovado.
- `npm run build`: aprovado sem avisos depois de code splitting.
- Bundle de entrada reportado: cerca de 90 kB (23,2 kB gzip), mais chunks sob demanda e bibliotecas vendor.
- `npm run test:rules`: ainda não executado no ambiente Gemini, por ausência de Java.
- Pendente: executar testes Firestore Emulator localmente; autenticar três contas Google reais (comprador, fornecedor e administrador secundário); testar concorrência real, sincronização offline e PWA de produção num Android; configurar App Check, restringir chave Web aos domínios autorizados e rever requisitos do plano Firebase.

Não declarar os itens pendentes como aprovados. Não declarar a aplicação pronta para produção ou lançamento público com base apenas em build e testes unitários.

## 5. Objectivos comerciais da validação

Piloto limitado em Luanda, sem presumir procura validada:
- Entrevistar 20 comerciantes.
- Contactar 5 fornecedores.
- Identificar 10–20 produtos de compra frequente.
- Recolher preços, unidades, quantidades mínimas, disponibilidade e condições de entrega com data e fonte.
- Conseguir pelo menos 2 fornecedores interessados em testar e realizar um primeiro conjunto de pedidos reais.

Não inventar empresas, preços, stock, procura ou acordos. Distinguir sempre dados demonstrativos, dados declarados e dados verificados.

## 6. Princípios obrigatórios de engenharia

1. O repositório GitHub é a fonte oficial do código; não existem versões paralelas sem identificação.
2. Nunca trabalhar directamente na `main`. Usar branches e Pull Requests.
3. Não colocar segredos, `.env`, tokens, service-account keys ou dados pessoais reais no Git.
4. Nunca confiar em papéis/permissões enviados pelo frontend. A autorização tem de ser derivada de uma fonte confiável e validada no servidor/regras.
5. Não enfraquecer regras de segurança para fazer testes passar.
6. As operações críticas têm de ser seguras contra concorrência e repetição; não criar encomendas duplicadas.
7. Não executar chamadas externas com efeitos colaterais dentro de callbacks de transacções Firestore que possam ser repetidos.
8. Dados offline são rascunhos/pendentes até o servidor confirmar a operação.
9. Nunca apresentar fornecedor de demonstração como verificado ou como oferta real.
10. Criar/actualizar testes para cada alteração relevante.
11. Executar os testes adequados e informar exactamente o que correu e o que não foi possível executar.
12. Preferir alterações pequenas, reversíveis e focadas. Não refactorizar grandes áreas sem necessidade.
13. Não acrescentar módulos fora do âmbito v1.0 sem autorização explícita.
14. Não publicar, fazer deploy, fundir PRs ou alterar dados de produção sem aprovação humana explícita.
15. Documentar decisões de arquitectura e riscos.

## 7. Fluxo de trabalho entre agentes

- O proprietário do projecto é o utilizador. Só ele aprova decisões de produto, acesso, merge e lançamento.
- ChatGPT: coordenação, decomposição de tarefas, investigação, requisitos, revisão independente e explicação ao fundador. Não presumir acesso directo a sessões externas.
- Gemini no Google AI Studio: manutenção do projecto Build Mode e sincronização GitHub quando configurada; trabalhar apenas na tarefa atribuída e apresentar diff/testes.
- Claude Code: exploração/implementação de tarefas atribuídas numa branch própria e criação de PR.
- OpenAI Codex: implementação ou revisão independente numa branch/workspace próprio e criação de PR/relatório.
- GitHub Copilot: apoio contextual ao repositório, explicação, sugestões e revisão; capacidades de agente dependem do plano/ambiente disponível.
- Nenhum agente presume que outro agente executou algo. Consultar commits, PRs, diffs e logs.
- Nunca dois agentes escrevem simultaneamente na mesma branch ou nos mesmos ficheiros sem coordenação explícita.

## 8. Protocolo de tarefa

Toda a tarefa tem de especificar:
- Objectivo e problema que resolve.
- Âmbito e ficheiros autorizados.
- O que não deve ser alterado.
- Critérios de aceitação verificáveis.
- Testes a executar.
- Riscos e plano de reversão.
- Branch e PR de destino.

Cada agente entrega:
1. Resumo do que fez.
2. Lista de ficheiros alterados.
3. Decisões tomadas.
4. Comandos executados e resultados exactos.
5. Testes não executados e motivo.
6. Riscos remanescentes.
7. Link/número do PR ou commit, quando aplicável.

## 9. Regra de integração

`main` deve permanecer estável. Só integrar alterações depois de:
- Rever o diff.
- Confirmar ausência de segredos.
- Verificar testes e CI.
- Verificar regras de segurança quando aplicável.
- Resolver conflitos.
- Aprovação explícita do proprietário.

A prioridade imediata é fechar os testes do Firestore Emulator e os testes reais de autenticação/PWA, e depois preparar um piloto fechado. Não lançar publicamente antes disso.

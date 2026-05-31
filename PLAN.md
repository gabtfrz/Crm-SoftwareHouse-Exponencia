# PLAN.md

## Sprint 1 — Todos os 8 critérios de aceitação do SPEC passam com `npm run dev` rodando localmente

---

### Fase 1 — Scaffold
> Dependências: nenhuma
> Paralelismo: task única, sem paralelismo

#### Task 1.1 — Inicialização do projeto
- Agent: setup
- Input: SPEC.md, CLAUDE.md, Node.js instalado
- Output:
  - `package.json` com dependências: `next@14`, `typescript`, `tailwindcss`, `prisma`, `@prisma/client`, `next-auth`, `@hello-pangea/dnd`, `bcryptjs`, `@types/bcryptjs`
  - `tsconfig.json` com `strict: true` e path alias `@/*`
  - `tailwind.config.ts` com `content` apontando para `src/**`
  - `.env.example` com chaves: `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
  - `src/types/index.ts` exportando: `enum Role { ADMIN, GESTOR, VENDEDOR }`, `enum DealStage { LEAD, PROPOSTA, NEGOCIACAO, GANHO, PERDIDO }`, `interface User`, `interface Deal`
- Testes críticos:
  - [ ] `npm run dev` inicia sem erros e responde em `http://localhost:3000`
  - [ ] `npx tsc --noEmit` retorna 0 erros com os tipos definidos em `src/types/index.ts`

---

### Fase 2 — Banco de dados
> Dependências: Fase 1
> Paralelismo: task única, sem paralelismo

#### Task 2.1 — Schema P
risma + migração inicial
- Agent: database
- Input: `src/types/index.ts` (enums Role e DealStage definidos), `DATABASE_URL` no `.env`
- Output:
  - `prisma/schema.prisma` com modelos:
    - `User { id, name, email, password, role: Role, managerId: String?, active: Boolean, createdAt }`
    - `Deal { id, clientName, value: Float, expectedDate, serviceType: String, stage: DealStage, sellerId: String, createdAt, updatedAt }`
    - Relação `User.manager` → `User` (self-relation para gestor-vendedor)
    - Relação `Deal.seller` → `User`
  - `prisma/dev.db` gerado após `npx prisma migrate dev --name init`
  - `src/lib/prisma.ts` singleton do `PrismaClient`
- Testes críticos:
  - [ ] `npx prisma migrate dev --name init` completa sem erros e cria `prisma/dev.db`
  - [ ] `npx prisma studio` abre e exibe tabelas `User` e `Deal` com todas as colunas do schema

---

### Fase 3 — Módulo auth
> Dependências: Fase 2
> Paralelismo: Tasks 3.1 e 3.2 rodam em paralelo (arquivos disjuntos)

#### Task 3.1 — Configuração NextAuth + rotas de API
- Agent: auth-backend
- Input: `prisma/schema.prisma` com modelo `User`, `src/lib/prisma.ts`
- Output:
  - `src/lib/auth.ts` — configuração NextAuth com `CredentialsProvider`, senha via `bcryptjs.compare`, session strategy `jwt`, callback `session` e `jwt` incluindo `id` e `role` do usuário
  - `src/app/api/auth/[...nextauth]/route.ts` — exporta `GET` e `POST` via `NextAuth(authOptions)`
  - `src/app/api/auth/register/route.ts` — `POST` cria usuário; primeiro cadastro recebe `role: ADMIN`, demais recebem `role: VENDEDOR`; senha hasheada com `bcryptjs.hash`
- Testes críticos:
  - [ ] `POST /api/auth/register` com e-mail único retorna `201` e cria usuário no banco com senha hasheada (não plain-text)
  - [ ] `POST /api/auth/signin` com credenciais inválidas retorna erro de autenticação; com credenciais válidas retorna token de sessão

#### Task 3.2 — Páginas de login e cadastro
- Agent: auth-ui
- Input: rotas `/api/auth/register` e `/api/auth/signin` definidas na Task 3.1
- Output:
  - `src/app/(auth)/login/page.tsx` — formulário com campos `email`, `password`; chama `signIn('credentials', ...)` do NextAuth; redireciona para `/kanban` em caso de sucesso
  - `src/app/(auth)/register/page.tsx` — formulário com campos `name`, `email`, `password`; faz `POST /api/auth/register`; redireciona para `/login` em caso de sucesso
  - `src/app/(auth)/layout.tsx` — layout centrado, sem sidebar
- Testes críticos:
  - [ ] `GET /login` retorna status 200 e renderiza formulário com campos `email` e `password`
  - [ ] `GET /register` retorna status 200 e renderiza formulário com campos `name`, `email` e `password`

---

### Fase 4 — API de domínio + permissões
> Dependências: Fase 3
> Paralelismo: Tasks 4.1, 4.2 e 4.3 rodam em paralelo (arquivos disjuntos)

#### Task 4.1 — API de usuários (módulo users)
- Agent: users-api
- Input: `src/lib/prisma.ts`, `src/lib/auth.ts`, `src/types/index.ts`
- Output:
  - `src/app/api/users/route.ts` — `GET` lista usuários (somente Admin); `PATCH` altera `role` e `managerId` (somente Admin)
  - `src/app/api/users/[id]/route.ts` — `PATCH` altera `active` e `role` (somente Admin); `DELETE` desativa usuário (somente Admin)
  - Toda rota retorna `{ error: 'Unauthorized' }` com status `401` se sem sessão ou `403` se papel insuficiente
- Testes críticos:
  - [ ] `GET /api/users` sem sessão retorna `401`; com sessão de Vendedor retorna `403`; com sessão de Admin retorna array de usuários
  - [ ] `PATCH /api/users/[id]` com Admin altera `role` de `VENDEDOR` para `GESTOR` e persiste no banco

#### Task 4.2 — API de negócios (módulo deals)
- Agent: deals-api
- Input: `src/lib/prisma.ts`, `src/lib/auth.ts`, `src/lib/permissions.ts` (Task 4.3)
- Output:
  - `src/app/api/deals/route.ts` — `GET` retorna negócios filtrados por papel via `getVisibleDeals`; `POST` cria negócio com `sellerId` = usuário logado
  - `src/app/api/deals/[id]/route.ts` — `PATCH` atualiza stage ou campos do negócio; `DELETE` exclui negócio; ambos verificam se o usuário tem permissão sobre o negócio
- Testes críticos:
  - [ ] `GET /api/deals` com sessão de Vendedor retorna apenas negócios com `sellerId` igual ao seu `id`
  - [ ] `GET /api/deals` com sessão de Gestor retorna apenas negócios dos vendedores com `managerId` igual ao seu `id`; com sessão de Admin retorna todos os negócios

#### Task 4.3 — Helper de permissões (módulo deals + users)
- Agent: permissions
- Input: `src/types/index.ts`, `src/lib/prisma.ts`
- Output:
  - `src/lib/permissions.ts` exportando:
    - `getVisibleDeals(session): Promise<Deal[]>` — filtra por `sellerId` (VENDEDOR), por time (GESTOR via `managerId`) ou sem filtro (ADMIN)
    - `canAccessDeal(session, dealId): Promise<boolean>` — retorna `true` se o usuário tem visibilidade sobre o negócio
    - `isAdmin(session): boolean`, `isGestor(session): boolean`, `isVendedor(session): boolean`
- Testes críticos:
  - [ ] `getVisibleDeals` chamado com sessão de Vendedor retorna somente negócios do próprio vendedor, nunca de outros
  - [ ] `getVisibleDeals` chamado com sessão de Gestor sem vendedores associados retorna array vazio

---

### Fase 5 — Módulos de UI
> Dependências: Fase 4
> Paralelismo: Tasks 5.1, 5.2 e 5.3 rodam em paralelo (arquivos disjuntos)

#### Task 5.1 — Kanban (módulo kanban)
- Agent: kanban-ui
- Input: `GET /api/deals`, `PATCH /api/deals/[id]`, `POST /api/deals`, `src/types/index.ts`
- Output:
  - `src/components/kanban/KanbanBoard.tsx` — container com `DragDropContext` do `@hello-pangea/dnd`
  - `src/components/kanban/KanbanColumn.tsx` — `Droppable` para cada `DealStage`; exibe título e contagem de cards
  - `src/components/kanban/DealCard.tsx` — `Draggable`; exibe `clientName`, `value` formatado em R$, `expectedDate`, `serviceType`; botões editar e excluir
  - `src/components/kanban/DealModal.tsx` — formulário de criação/edição com campos do SPEC
  - `src/app/(app)/kanban/page.tsx` — busca deals via `GET /api/deals`; renderiza `KanbanBoard`
- Testes críticos:
  - [ ] Ao mover um card para outra coluna, `PATCH /api/deals/[id]` é chamado com o novo `stage`; após recarregar a página o card aparece na coluna correta
  - [ ] Criação de novo negócio via modal envia `POST /api/deals` e o card aparece na coluna `LEAD` sem recarregar a página

#### Task 5.2 — Dashboard (módulo dashboard)
- Agent: dashboard-ui
- Input: `GET /api/deals` (todos os deals visíveis ao usuário logado)
- Output:
  - `src/components/dashboard/StageCounters.tsx` — 5 contadores (um por `DealStage`) com valor numérico e label
  - `src/components/dashboard/ConversionRate.tsx` — exibe `(Ganhos / total) * 100` formatado em `%`; trata divisão por zero
  - `src/components/dashboard/SellerRanking.tsx` — lista de vendedores ordenada por `count(stage === GANHO)` decrescente
  - `src/app/(app)/dashboard/page.tsx` — busca deals; calcula agregações no cliente; renderiza os 3 componentes acima
- Testes críticos:
  - [ ] `ConversionRate` com 10 negócios (3 GANHO) renderiza `30%`; com 0 negócios renderiza `0%` sem erro
  - [ ] `SellerRanking` ordena vendedores corretamente: quem tem mais GANHO aparece primeiro

#### Task 5.3 — Painel admin (módulo users)
- Agent: admin-ui
- Input: `GET /api/users`, `PATCH /api/users/[id]`
- Output:
  - `src/components/admin/UserTable.tsx` — tabela com colunas: nome, e-mail, papel, gestor vinculado, ativo; cada linha tem ações
  - `src/components/admin/RoleSelector.tsx` — dropdown `VENDEDOR | GESTOR`; ao alterar chama `PATCH /api/users/[id]` com novo `role`
  - `src/components/admin/ManagerSelector.tsx` — dropdown de gestores disponíveis para vincular a um vendedor
  - `src/app/(app)/admin/page.tsx` — busca usuários; renderiza `UserTable`; acessível somente para Admin
- Testes críticos:
  - [ ] Usuário com papel VENDEDOR ou GESTOR que acessa `/admin` é redirecionado para `/kanban`
  - [ ] Admin altera papel de um usuário via `RoleSelector`; tabela atualiza sem recarregar e banco persiste a mudança

---

### Fase 6 — Integração e proteção de rotas
> Dependências: Fase 5
> Paralelismo: task única, sem paralelismo

#### Task 6.1 — Middleware de autenticação + layout do app
- Agent: integration
- Input: todas as páginas e rotas das Fases 3–5
- Output:
  - `src/middleware.ts` — intercepta todas as rotas exceto `/(auth)` e `/api/auth`; redireciona para `/login` se sem sessão válida
  - `src/app/(app)/layout.tsx` — sidebar com links: Kanban, Dashboard, Admin (visível só para Admin); header com nome do usuário e botão Logout
  - `src/app/page.tsx` — redireciona `/` para `/kanban` se autenticado, para `/login` se não
  - `prisma/seed.ts` — cria 1 Admin, 2 Gestores, 4 Vendedores (2 por gestor) e 10 Deals distribuídos entre os vendedores
- Testes críticos:
  - [ ] Requisição não autenticada para `/kanban`, `/dashboard` e `/admin` redireciona para `/login` (status 307)
  - [ ] Usuário autenticado acessa `/kanban` sem redirecionamento; logout limpa sessão e redireciona para `/login`

---

## Resumo de paralelismo

| Fase | Tasks paralelas                   | Agents simultâneos |
|------|-----------------------------------|--------------------|
| 1    | 1.1 (sequencial)                  | 1                  |
| 2    | 2.1 (sequencial)                  | 1                  |
| 3    | 3.1 ‖ 3.2                        | 2                  |
| 4    | 4.1 ‖ 4.2 ‖ 4.3                  | 3                  |
| 5    | 5.1 ‖ 5.2 ‖ 5.3                  | 3                  |
| 6    | 6.1 (sequencial)                  | 1                  |

**Total de tasks:** 11
**Máximo de agents simultâneos:** 3 (Fases 4 e 5)
**Agents distintos necessários:** 11 (um por task, reaproveitáveis entre fases)

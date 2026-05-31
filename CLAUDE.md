# CRM Software House
> CRM local para software houses que centraliza o pipeline de vendas e dá visibilidade sobre o desempenho do time comercial por papel (Admin, Gestor, Vendedor).

## Stack
| Camada        | Tecnologia                     |
|---------------|--------------------------------|
| Framework     | Next.js 14 (App Router)        |
| Linguagem     | TypeScript                     |
| Banco         | SQLite via Prisma ORM          |
| Auth          | NextAuth.js (JWT strategy)     |
| Estilo        | Tailwind CSS                   |
| Drag-and-drop | @hello-pangea/dnd              |
| Runtime       | Node.js (local)                |

## Estrutura de pastas
```
crm-software-house/
├── prisma/
│   ├── schema.prisma        # modelos: User, Deal
│   └── dev.db               # banco SQLite gerado pelo Prisma
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/       # página de login
│   │   │   └── register/    # página de cadastro
│   │   ├── (app)/
│   │   │   ├── kanban/      # página do Kanban
│   │   │   ├── dashboard/   # página do Dashboard
│   │   │   └── admin/       # gestão de usuários (Admin only)
│   │   └── api/
│   │       ├── auth/        # rotas NextAuth
│   │       ├── deals/       # CRUD de negócios
│   │       └── users/       # CRUD de usuários
│   ├── components/
│   │   ├── kanban/          # KanbanBoard, KanbanColumn, DealCard
│   │   ├── dashboard/       # StageCounter, ConversionRate, SellerRanking
│   │   ├── admin/           # UserTable, RoleSelector
│   │   └── ui/              # componentes genéricos (Button, Input, Modal)
│   ├── lib/
│   │   ├── prisma.ts        # singleton do PrismaClient
│   │   ├── auth.ts          # configuração do NextAuth
│   │   └── permissions.ts   # helper de visibilidade por papel
│   └── types/
│       └── index.ts         # tipos globais (Role, DealStage, etc.)
```

## Como rodar localmente
```bash
# 1. Instalar dependências
npm install

# 2. Criar o banco e aplicar o schema
npx prisma migrate dev --name init

# 3. (Opcional) Popular com dados de exemplo
npx prisma db seed

# 4. Iniciar o servidor de desenvolvimento
npm run dev
```
Acesse em `http://localhost:3000`. Não há backend separado — tudo roda na mesma porta via Next.js.

## Padrões de código
- **Nomenclatura de arquivos:** `kebab-case` para pastas e arquivos de rota; `PascalCase` para componentes React (ex: `DealCard.tsx`)
- **Nomenclatura de variáveis e funções:** `camelCase` para variáveis e funções; `PascalCase` para tipos e interfaces
- **Estrutura de endpoints:** REST sob `/api/[recurso]/[id]`; métodos HTTP semânticos (GET, POST, PATCH, DELETE); retorno sempre `{ data }` ou `{ error }`
- **Estrutura de componentes:** um componente por arquivo; props tipadas com `interface`; sem lógica de negócio dentro de componentes — usar hooks ou server actions
- **Tipagem:** TypeScript estrito (`strict: true`); sem `any`; tipos de domínio centralizados em `src/types/index.ts`

## TDD
- **Framework backend:** a definir
- **Framework frontend:** a definir
- **Onde ficam os testes:** `src/__tests__/`
- **Regra:** a definir
- **Testes críticos deste projeto:**
  - [ ] Vendedor autenticado só recebe negócios próprios na listagem de deals
  - [ ] Gestor só recebe negócios dos vendedores associados ao seu time
  - [ ] Admin recebe todos os negócios independente do vendedor
  - [ ] Rota protegida retorna 401 para requisição sem sessão válida
  - [ ] Primeiro usuário cadastrado recebe papel Admin automaticamente
  - [ ] Movimentação de estágio de um card persiste no banco após PATCH
  - [ ] Taxa de conversão é calculada corretamente (Ganhos / total criados)

## Nunca fazer
- Nunca expor dados de negócios de um vendedor para outro vendedor, mesmo que ambos pertençam ao mesmo gestor
- Nunca permitir que um Vendedor ou Gestor acesse rotas do módulo `admin`
- Nunca retornar senhas ou hashes de senha em nenhuma resposta de API
- Nunca depender de serviços externos (cloud, e-mail, APIs de terceiros) — o sistema deve funcionar 100% offline
- Nunca criar rotas ou páginas acessíveis sem autenticação (toda rota exige sessão válida)

## Decisões em aberto
- [ ] **Tipo de serviço:** campo de texto livre ou lista pré-definida (ex: Site, App Mobile, Sistema Web, API)?
- [ ] **Recuperação de senha:** fluxo de "esqueci minha senha" é necessário na v1?
- [ ] **Gestor sem time:** gestor recém-criado sem vendedores associados — exibe Kanban vazio ou mensagem orientativa?

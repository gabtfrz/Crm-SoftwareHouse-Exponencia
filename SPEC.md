# SPEC.md — CRM Software House

## Problema

A software house não tem visibilidade sobre o time comercial: não é possível saber quantas oportunidades cada vendedor tem em aberto, se follow-ups estão sendo feitos, ou comparar o desempenho entre vendedores. O CRM resolve isso centralizando o pipeline de vendas com controle de acesso por papel.

---

## Usuários

| Papel     | Descrição                                                                 |
|-----------|---------------------------------------------------------------------------|
| Admin     | Dono do sistema. Vê todos os negócios, todos os vendedores, todos os gestores. Gerencia usuários. |
| Gestor    | Supervisiona vendedores do seu próprio time. Vê apenas os negócios do seu time. |
| Vendedor  | Gerencia seus próprios negócios. Vê apenas os próprios cards no Kanban.   |

Cadastro é feito pelo próprio usuário; o papel (Gestor ou Vendedor) é atribuído pelo Admin após o cadastro. O primeiro usuário cadastrado é automaticamente Admin.

---

## Funcionalidades

### Essenciais

#### Autenticação
- Cadastro com e-mail e senha
- Login com e-mail e senha
- Sessão persistente (JWT)
- Logout

#### Gestão de Usuários (Admin)
- Listar todos os usuários cadastrados
- Alterar papel de um usuário (Vendedor ↔ Gestor)
- Associar vendedores a um gestor
- Ativar / desativar usuário

#### Kanban
- Colunas fixas: **Lead → Proposta → Negociação → Ganho → Perdido**
- Criar negócio com: nome do cliente, valor (R$), data prevista de fechamento, tipo de serviço
- Mover card entre colunas (drag-and-drop)
- Editar e excluir negócio
- Visibilidade por papel:
  - Vendedor: apenas seus próprios cards
  - Gestor: cards de todos os vendedores do seu time
  - Admin: todos os cards

#### Dashboard
- Total de negócios por estágio (gráfico ou contadores)
- Taxa de conversão (Ganhos / total de negócios criados)
- Ranking de vendedores por negócios ganhos
- Visibilidade respeita o papel (mesmo filtro do Kanban)

### Fora do escopo

- Integração com WhatsApp ou qualquer canal de comunicação
- Envio de e-mails automáticos
- Gestão de contratos
- Módulo financeiro
- Notificações / alertas
- Histórico de atividades por negócio
- Upload de arquivos
- API pública

---

## Módulos

| Módulo          | Responsabilidade                                                      |
|-----------------|-----------------------------------------------------------------------|
| `auth`          | Cadastro, login, logout, sessão JWT                                   |
| `users`         | CRUD de usuários, atribuição de papel, associação gestor-vendedor     |
| `deals`         | CRUD de negócios, movimentação de estágio, filtro por papel           |
| `dashboard`     | Agregações: contadores por estágio, taxa de conversão, ranking        |
| `kanban`        | Interface visual de arrastar e soltar sobre os dados de `deals`       |

---

## Stack

| Camada       | Tecnologia                        |
|--------------|-----------------------------------|
| Framework    | Next.js 14 (App Router)           |
| Linguagem    | TypeScript                        |
| Banco        | SQLite via Prisma ORM             |
| Auth         | NextAuth.js (JWT strategy)        |
| Estilo       | Tailwind CSS                      |
| Drag-and-drop| @hello-pangea/dnd (ou dnd-kit)    |
| Runtime      | Node.js (local)                   |

---

## Constraints técnicas

- **Roda exclusivamente local** — sem dependência de serviços cloud
- Banco de dados é um arquivo `.sqlite` na raiz do projeto
- Não requer Docker ou qualquer serviço externo
- Deve funcionar com `npm run dev` em uma única porta

---

## Critérios de aceitação

1. Um usuário consegue se cadastrar, fazer login e ser redirecionado para o Kanban
2. O Admin consegue alterar o papel de um usuário e associá-lo a um gestor
3. Um Vendedor vê apenas seus próprios cards; ao criar um card, ele aparece só para ele e para seu Gestor
4. Um Gestor vê os cards de todos os vendedores do seu time, mas não dos demais times
5. O Admin vê todos os cards de todos os vendedores
6. Um card pode ser movido entre colunas via drag-and-drop e a mudança persiste ao recarregar a página
7. O Dashboard exibe total por estágio, taxa de conversão e ranking de vendedores com dados reais do banco
8. Nenhuma rota do sistema é acessível sem autenticação

---

## Decisões em aberto

- **Tipo de serviço**: campo livre (texto) ou lista pré-definida? *(não definido na entrevista)*
- **Senha esquecida**: fluxo de recuperação necessário na v1? *(não mencionado)*
- **Gestor sem time**: um gestor recém-criado sem vendedores associados vê um Kanban vazio — comportamento esperado?

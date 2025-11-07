# Econectada - Sistema de Gerenciamento Financeiro e Operacional

Sistema completo de gerenciamento financeiro e operacional para a agencia Econectada.

## Fase 1 - Fundacao (COMPLETA)

### Tecnologias
- **Frontend**: Next.js 14+ (App Router) + TypeScript + React 18+
- **UI**: Tailwind CSS + shadcn/ui
- **Backend**: Supabase (Database + Auth + Storage)
- **Formularios**: React Hook Form + Zod
- **Estado**: Zustand
- **Notificacoes**: Sonner

### Funcionalidades Implementadas

#### Autenticacao
- Login tradicional (email + senha)
- Magic Link (autenticacao por email)
- Logout
- Protecao de rotas (middleware)
- Usuario admin criado: joel.leal@econectada.com.br / Ee65903256@

#### RBAC (Controle de Acesso)
- Roles: admin, financeiro, vendas, operacional
- Middleware de autorizacao por role
- Verificacao de permissoes

#### Database (Supabase)
- profiles (perfis de usuarios)
- transactions (transacoes financeiras)
- cost_centers (centros de custo)
- prospects (CRM)
- clients (clientes)
- RLS (Row Level Security) configurado

#### Layout
- **Header**:
  - Logo Econectada
  - Busca global (estrutura)
  - Notificacoes
  - Avatar do usuario + dropdown

- **Sidebar Colapsavel**:
  - Dashboard
  - Financeiro (Transacoes, Centros de Custo, Metas)
  - CRM (Prospects, Clientes)
  - Contratos
  - Tarefas
  - Propostas
  - Indicacoes
  - Configuracoes (admin only)

#### Dashboard
- Cards de metricas (estrutura preparada):
  - Receita do Mes
  - Despesas do Mes
  - Lucro Liquido
  - Contas a Receber
  - Contas a Pagar
- Area para graficos (Fase 2)
- Atividades recentes (Fase 2)

#### Design
- Cores: Azul escuro (#1e40af) + Laranja (#f97316)
- Logo integrada
- Responsivo (mobile/tablet/desktop)
- Componentes UI: Button, Input, Card, Badge

### Estrutura de Pastas
```
econectada/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── auth/callback/
│   ├── dashboard/
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/
│   └── layout/
├── hooks/
│   └── useAuth.tsx
├── lib/
│   ├── supabase/
│   └── utils.ts
├── types/
│   └── database.types.ts
└── public/
    └── logo.png
```

### Deploy

#### Vercel (Recomendado)
1. Conecte o repositorio ao Vercel
2. Configure as variaveis de ambiente:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
3. Deploy automatico

#### Manual
```bash
pnpm install
pnpm run build
pnpm run start
```

### Variaveis de Ambiente
Copie `.env.example` para `.env.local` e configure:
- `NEXT_PUBLIC_SUPABASE_URL`: URL do projeto Supabase
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Chave publica Supabase

### Acesso
- **Usuario Admin**: joel.leal@econectada.com.br
- **Senha**: Ee65903256@

### Proximas Fases
- **Fase 2**: Modulos financeiros funcionais + graficos
- **Fase 3**: CRM completo + gestao de contratos
- **Fase 4**: Sistema de tarefas (Kanban) + indicacoes
- **Fase 5**: Integracoes (Asaas + ClickSign)
- **Fase 6**: Aplicativo Mobile

### Suporte
Para duvidas ou suporte, contate: joel.leal@econectada.com.br

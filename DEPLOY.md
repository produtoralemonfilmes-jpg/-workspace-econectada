# Deploy no Vercel - Instrucoes

## Opcao 1: Deploy via Vercel CLI (Recomendado)

### 1. Instalar Vercel CLI
```bash
npm install -g vercel
```

### 2. Fazer login no Vercel
```bash
vercel login
```

### 3. Deploy do projeto
```bash
cd econectada
vercel
```

### 4. Seguir o assistente
- Conectar ao seu projeto Vercel ou criar novo
- Confirmar configuracoes
- Aguardar deploy

### 5. Configurar variaveis de ambiente no Vercel Dashboard
Apos o deploy, adicione no dashboard:
- `NEXT_PUBLIC_SUPABASE_URL`: https://muqqyksdgmnbpoeqmlus.supabase.co
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im11cXF5a3NkZ21uYnBvZXFtbHVzIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjI1MTA0NzMsImV4cCI6MjA3ODA4NjQ3M30.9jfDN69ags7WOIiG3xPpyCtYWmtS9kt08Gvcd1wH-iU

### 6. Re-deploy para aplicar variaveis
```bash
vercel --prod
```

## Opcao 2: Deploy via Vercel Dashboard

### 1. Acessar Vercel Dashboard
- Ir para https://vercel.com
- Fazer login

### 2. Importar Projeto
- Clicar em "New Project"
- Importar repositorio Git (GitHub/GitLab/Bitbucket)
- Ou fazer upload manual dos arquivos

### 3. Configurar Projeto
- Framework Preset: Next.js
- Root Directory: ./
- Build Command: `pnpm run build`
- Output Directory: `.next`
- Install Command: `pnpm install`

### 4. Adicionar Variaveis de Ambiente
No dashboard do projeto:
- `NEXT_PUBLIC_SUPABASE_URL`: https://muqqyksdgmnbpoeqmlus.supabase.co
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im11cXF5a3NkZ21uYnBvZXFtbHVzIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjI1MTA0NzMsImV4cCI6MjA3ODA4NjQ3M30.9jfDN69ags7WOIiG3xPpyCtYWmtS9kt08Gvcd1wH-iU

### 5. Deploy
- Clicar em "Deploy"
- Aguardar build
- Acessar URL gerada

## Opcao 3: Deploy Manual (Outros Provedores)

### Railway
```bash
railway login
railway init
railway up
```

### Render
1. Conectar repositorio
2. Configurar:
   - Build Command: `pnpm install && pnpm run build`
   - Start Command: `pnpm run start`
3. Adicionar variaveis de ambiente

## Apos o Deploy

### 1. Testar o Sistema
- Acesse a URL de producao
- Faca login: joel.leal@econectada.com.br / Ee65903256@
- Teste navegacao e funcionalidades

### 2. Configurar Dominio (Opcional)
- No dashboard do Vercel: Settings > Domains
- Adicionar dominio customizado
- Configurar DNS

### 3. Monitoramento
- Configurar Vercel Analytics
- Configurar Sentry para error tracking
- Configurar logs

## Solucao de Problemas

### Build falha
- Verificar se todas as dependencias estao no package.json
- Verificar variaveis de ambiente
- Verificar logs de build

### Site nao carrega
- Verificar se variaveis de ambiente estao configuradas
- Verificar logs de runtime
- Verificar se Supabase esta acessivel

### Erro de autenticacao
- Verificar SUPABASE_URL e SUPABASE_ANON_KEY
- Verificar se usuario admin foi criado
- Verificar RLS policies no Supabase

## Suporte
Para problemas, contate: joel.leal@econectada.com.br

# Lista de Tarefas (CRUD) - Avaliação AV2

## Arquivos incluídos
- `supabase_setup.sql`: Script SQL para criar a tabela `tarefas` e desativar RLS no Supabase.
- `todo-backend/`: API Node.js + Express (`index.js`, `package.json`, `vercel.json`).
- `todo-frontend/`: Interface web HTML/JS pura (`index.html`).

## Como publicar
1. **Supabase**: Rode o `supabase_setup.sql` no SQL Editor e copie a `Project URL` e a `anon public key`.
2. **Backend**: Preencha as chaves no `todo-backend/index.js`, suba no GitHub e publique na Vercel.
3. **Frontend**: Cole a URL do backend na constante `API_URL` do `todo-frontend/index.html`, suba em outro repositório no GitHub e publique na Vercel.

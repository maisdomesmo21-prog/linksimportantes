# Setup Supabase - Passo a Passo

## Status das suas chaves
✅ **Publishable key (anon)**: `sb_publishable_<SUA_CHAVE>`
✅ **Secret key (service_role)**: `sb_secret_<SUA_CHAVE_SERVICE_ROLE>`
✅ **Project ID**: `<seu-projeto>`

---

## 🔧 Passo 1: Obter DATABASE_URL (PostgreSQL Connection String)

1. No painel Supabase, acesse **Settings → Database**
2. Procure por **"Connection string"** ou **"Connection pooling"**
3. Copie a string que começa com `postgresql://`
4. **Importante**: substitua `[YOUR-PASSWORD]` pela senha do seu banco Postgres

Exemplo:
```
postgresql://postgres.cwuzwygeqfjbmwcliyze:sua_senha@aws-0-us-east-1.pooling.supabase.com:6543/postgres
```

---

## 📦 Passo 2: Criar Buckets no Supabase Storage

1. No painel Supabase, acesse **Storage**
2. Clique em **"Create a new bucket"**
3. Crie dois buckets:
   - **Nome**: `uploads` (para imagens/vídeos)
   - **Nome**: `pdfs` (para arquivos PDF)
4. Deixe ambos como **Public** (permissões públicas para leitura)

---

## 🔐 Passo 3: Variáveis de Ambiente

Você precisará configurar essas variáveis **localmente** e **no Vercel**.

### Variáveis obrigatórias:
```
SUPABASE_URL=https://<seu-projeto>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sb_secret_<SUA_CHAVE_SERVICE_ROLE>
DATABASE_URL=postgresql://postgres.<SEU_PROJETO>:SUA_SENHA@aws-0-us-east-1.pooling.supabase.com:6543/postgres
SECRET_KEY=uma_chave_secreta_muito_forte_aqui
```

### Variáveis opcionais:
```
SUPABASE_UPLOAD_BUCKET=uploads          # padrão: uploads
SUPABASE_PDF_BUCKET=pdfs                # padrão: pdfs
```

---

## 🚀 Passo 4: Testar Localmente

### 4.1 Instalar dependências
```bash
pip install -r requirements.txt
```

### 4.2 Criar arquivo `.env` (não versionar para Git!)
```
SUPABASE_URL=https://<seu-projeto>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sb_secret_<SUA_CHAVE_SERVICE_ROLE>
DATABASE_URL=postgresql://postgres.<SEU_PROJETO>:SUA_SENHA@aws-0-us-east-1.pooling.supabase.com:6543/postgres
SECRET_KEY=sua_chave_secreta_flask
```

### 4.3 Inicializar banco de dados
```bash
python -c "import database; database.init_db()"
```

### 4.4 Executar localmente
```bash
python app.py
```

---

## ☁️ Passo 5: Deployer no Vercel

### 5.1 Conectar repositório Git
1. Push do código para GitHub
2. No Vercel, clique **"Add New" → "Project"**
3. Selecione o repositório

### 5.2 Configurar Variáveis de Ambiente
No painel do Vercel → **Settings → Environment Variables**:

| Variável | Valor |
|----------|-------|
| `SUPABASE_URL` | `https://<seu-projeto>.supabase.co` |
| `SUPABASE_SERVICE_ROLE_KEY` | `sb_secret_<SUA_CHAVE_SERVICE_ROLE>` |
| `DATABASE_URL` | Sua connection string PostgreSQL |
| `SECRET_KEY` | Chave secreta forte |

### 5.3 Deploy
```bash
vercel deploy
```

---

## ✅ Checklist Final

- [ ] DATABASE_URL obtida e testada
- [ ] Buckets `uploads` e `pdfs` criados
- [ ] Variáveis de ambiente configuradas localmente
- [ ] `python -c "import database; database.init_db()"` executado com sucesso
- [ ] Flask rodando localmente com Supabase
- [ ] Variáveis configuradas no Vercel
- [ ] Deploy realizado

---

## 🆘 Troubleshooting

**Erro: "SUPABASE_URL ou SUPABASE_SERVICE_ROLE_KEY não configurados"**
→ Verifique se as variáveis de ambiente estão corretas no `.env` ou Vercel.

**Erro: "psycopg2.OperationalError"**
→ A `DATABASE_URL` está incorreta ou a senha do Postgres está errada.

**Erro: "bucket not found"**
→ Os buckets `uploads` e `pdfs` não existem. Crie-os no painel Storage do Supabase.

---

## 📝 Próximos passos
1. Compartilhe a **DATABASE_URL** (sem a senha) ou confirme que obteve
2. Confirme que os buckets foram criados
3. Vamos testar a inicialização do banco de dados

# Imob Rank 🏠

Sistema de ranking de corretores por alcance de vídeos no Instagram.

---

## Estrutura do projeto

```
imob-ranking/
├── src/
│   ├── server.js       ← Servidor Express + todas as rotas
│   ├── db.js           ← Banco de dados SQLite
│   └── instagram.js    ← Integração com Instagram Graph API
├── public/
│   ├── index.html      ← Ranking público (todos veem)
│   ├── corretor.html   ← Página do corretor (após login)
│   └── admin.html      ← Painel do gestor
├── .env.example        ← Copie para .env e preencha
├── package.json
└── README.md
```

---

## Passo a passo para colocar no ar

### 1. Criar o App no Meta for Developers

1. Acesse [developers.facebook.com](https://developers.facebook.com)
2. Clique em **"My Apps"** → **"Create App"**
3. Selecione tipo **"Business"**
4. Em **"Add Products"**, adicione **Instagram Graph API**
5. Vá em **Settings → Basic** e copie o **App ID** e **App Secret**

### 2. Configurar permissões do App

Em **App Review → Permissions**, solicite:
- `instagram_basic` — perfil e mídia
- `instagram_manage_insights` — alcance e métricas
- `pages_show_list` — necessário para vincular páginas

> ⚠️ Em modo de desenvolvimento, só funciona com contas adicionadas como "Testers" no painel do app. Para produção, o app precisa passar pelo App Review do Meta.

### 3. Instalar e configurar localmente

```bash
# Clone ou copie os arquivos
cd imob-ranking

# Instale as dependências
npm install

# Copie o arquivo de configuração
cp .env.example .env

# Edite o .env com seus dados
nano .env
```

Preencha no `.env`:
```
INSTAGRAM_APP_ID=seu_app_id
INSTAGRAM_APP_SECRET=seu_app_secret
BASE_URL=http://localhost:3000
SESSION_SECRET=qualquer_string_longa_e_aleatoria
ADMIN_PASSWORD=senha_do_gestor
```

### 4. Adicionar o Redirect URI no Meta

No painel do app Meta:
**Instagram → Basic Display → OAuth Redirect URIs**

Adicione:
```
http://localhost:3000/auth/callback
```

Para produção (Vercel, por exemplo):
```
https://seu-dominio.vercel.app/auth/callback
```

### 5. Rodar o servidor

```bash
# Desenvolvimento (com auto-reload)
npm run dev

# Produção
npm start
```

Acesse:
- **Ranking público**: http://localhost:3000
- **Login corretor**: http://localhost:3000/auth/instagram
- **Painel admin**: http://localhost:3000/admin.html

---

## Deploy na Vercel (gratuito)

1. Instale a CLI: `npm i -g vercel`
2. Na pasta do projeto: `vercel`
3. Configure as variáveis de ambiente no painel da Vercel
4. Atualize o `BASE_URL` no `.env` com a URL gerada pela Vercel
5. Adicione a nova URL no Redirect URI do app Meta

> **Atenção**: A Vercel é serverless, então o SQLite não persiste entre deploys. Para produção real, use um banco como **PlanetScale** (MySQL) ou **Supabase** (PostgreSQL) — ambos gratuitos no plano básico. Posso gerar a versão adaptada se precisar.

---

## Fluxo de uso

### Para o corretor
1. Acessa `seu-site.com/auth/instagram`
2. Faz login com a conta **Business ou Creator** do Instagram
3. Autoriza o app uma única vez
4. Os vídeos são sincronizados automaticamente
5. Pode ver suas métricas em `/corretor.html`

### Para o gestor
1. Acessa `/admin.html`
2. Entra com a senha definida em `ADMIN_PASSWORD`
3. Pode sincronizar todos ou corretores individuais
4. Pode remover corretores da plataforma

---

## Observações importantes

- **Contas pessoais não funcionam** — o Meta só permite acesso via API a contas Business ou Creator
- O token do Instagram dura **60 dias**. Quando expirar, o corretor precisa se reconectar
- Em modo de desenvolvimento no Meta, só contas adicionadas como **Testers** conseguem fazer login
- Para usar com todos os corretores, o app precisa passar pelo **App Review** do Meta (processo gratuito, leva ~5 dias úteis)

---

## Rotas da API

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/ranking` | Ranking público de todos os corretores |
| GET | `/api/corretor/:id/videos` | Melhores vídeos de um corretor |
| GET | `/api/me` | Status e dados do corretor logado |
| GET | `/auth/instagram` | Inicia login OAuth com Instagram |
| GET | `/auth/callback` | Callback do OAuth (Meta redireciona aqui) |
| POST | `/api/admin/login` | Login do gestor |
| POST | `/api/admin/sincronizar` | Sincroniza todos os corretores |
| POST | `/api/admin/sincronizar/:id` | Sincroniza um corretor específico |
| DELETE | `/api/admin/corretor/:id` | Remove um corretor |
| POST | `/api/logout` | Logout |

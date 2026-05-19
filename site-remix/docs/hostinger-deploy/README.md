# Deploy El Vape Brasil — Hostinger Compartilhado

## Visão Geral

Este projeto tem duas partes:
- **Frontend** (React/Vite) — pode ser hospedado no plano compartilhado normal
- **API/Backend** (Node.js/Express) — requer plano com suporte a Node.js (ex: Hostinger VPS ou Business Hosting com Node.js ativo)

---

## PARTE 1 — Build do Frontend (React/Vite)

### Passo 1 — Fazer o build localmente

No terminal do projeto (Replit ou máquina local), execute:

```bash
pnpm --filter @workspace/elfvape run build
```

Isso cria a pasta `artifacts/elfvape/dist/` com os arquivos estáticos prontos.

### Passo 2 — Fazer upload no Hostinger

1. Acesse o **hPanel** (painel do Hostinger): https://hpanel.hostinger.com
2. Vá em **Gerenciador de Arquivos** → pasta `public_html`
3. Exclua o conteúdo existente (ou faça backup)
4. Faça upload de **todo o conteúdo** da pasta `artifacts/elfvape/dist/` para `public_html`
   - Use o botão "Upload" do gerenciador ou FTP (FileZilla)

### Passo 3 — Configurar .htaccess para SPA

Como este é um app de página única (SPA), todas as rotas devem redirecionar para `index.html`.

Crie um arquivo `.htaccess` dentro de `public_html` com o conteúdo:

```apache
Options -MultiViews
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.html [QSA,L]
```

**Como criar o arquivo:**
1. No Gerenciador de Arquivos → clique em "Novo Arquivo"
2. Nome: `.htaccess`
3. Cole o conteúdo acima
4. Salve

---

## PARTE 2 — Deploy da API (Node.js)

### Opção A — Hostinger VPS (recomendado)

1. Acesse seu VPS via SSH:
   ```bash
   ssh root@SEU_IP_VPS
   ```

2. Instale Node.js e pnpm:
   ```bash
   curl -fsSL https://fnm.vercel.app/install | bash
   source ~/.bashrc
   fnm use --install-if-missing 20
   npm install -g pnpm
   ```

3. Clone ou faça upload do projeto:
   ```bash
   git clone SEU_REPOSITORIO /var/www/elvape
   cd /var/www/elvape
   pnpm install
   ```

4. Configure as variáveis de ambiente:
   ```bash
   nano artifacts/api-server/.env
   ```
   Adicione:
   ```
   NODE_ENV=production
   PORT=3001
   ADMIN_PASSWORD=Ruan@98825834
   JWT_SECRET=elvape-jwt-secret-production-TROQUE-ISSO
   ```

5. Faça o build da API:
   ```bash
   pnpm --filter @workspace/api-server run build
   ```

6. Configure o PM2 para manter a API rodando:
   ```bash
   npm install -g pm2
   pm2 start artifacts/api-server/dist/index.mjs --name elvape-api
   pm2 save
   pm2 startup
   ```

7. Configure o Nginx como proxy reverso (cria arquivo `/etc/nginx/sites-available/elvape`):
   ```nginx
   server {
       listen 80;
       server_name seu-dominio.com.br www.seu-dominio.com.br;

       # Frontend estático
       root /var/www/elvape-frontend;
       index index.html;

       location / {
           try_files $uri $uri/ /index.html;
       }

       # Proxy para a API
       location /api {
           proxy_pass http://localhost:3001;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

   Ative o site:
   ```bash
   ln -s /etc/nginx/sites-available/elvape /etc/nginx/sites-enabled/
   nginx -t
   systemctl reload nginx
   ```

8. (Opcional) Configure SSL com Certbot:
   ```bash
   apt install certbot python3-certbot-nginx
   certbot --nginx -d seu-dominio.com.br -d www.seu-dominio.com.br
   ```

---

### Opção B — Hostinger Business Hosting (com Node.js)

1. No hPanel → **Node.js** → clique em "Criar Aplicação"
2. Configure:
   - **Versão do Node.js:** 20.x
   - **Modo da Aplicação:** Production
   - **Arquivo de Entrada:** `artifacts/api-server/dist/index.mjs`
   - **Pasta Raiz:** `/home/usuario/domains/seu-dominio.com.br`

3. Faça upload do projeto via FTP (exceto `node_modules`)
4. No terminal SSH do hPanel, execute:
   ```bash
   pnpm install
   pnpm --filter @workspace/api-server run build
   ```
5. Reinicie a aplicação Node.js no hPanel

---

## PARTE 3 — Apontar o Domínio

1. No hPanel → **Domínios** → seu domínio → **DNS Zone**
2. Certifique-se que o registro A aponta para o IP do seu servidor
3. Aguarde até 24h para propagação DNS

---

## PARTE 4 — Variáveis de Ambiente Importantes

| Variável | Valor |
|---|---|
| `NODE_ENV` | `production` |
| `PORT` | `3001` (ou conforme o painel) |
| `ADMIN_PASSWORD` | `Ruan@98825834` |
| `JWT_SECRET` | Crie uma string aleatória longa e secreta |

> ⚠️ **IMPORTANTE:** Troque o `JWT_SECRET` por uma string aleatória em produção. Nunca use o valor padrão em ambiente público.

---

## Checklist Final

- [ ] Build do frontend executado (`pnpm --filter @workspace/elfvape run build`)
- [ ] Arquivos de `dist/` enviados para `public_html`
- [ ] `.htaccess` criado com regras de SPA
- [ ] API rodando no servidor (PM2 ou painel Node.js)
- [ ] Variáveis de ambiente configuradas no servidor
- [ ] Domínio apontando para o servidor correto
- [ ] SSL ativo (HTTPS)

---

## Suporte

- Documentação Hostinger: https://www.hostinger.com.br/tutoriais
- Painel: https://hpanel.hostinger.com

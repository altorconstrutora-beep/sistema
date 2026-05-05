# Deploy do Frontend Altor na Vercel

> Esta pasta contém apenas o que precisa ir pra Vercel.
> Backend (Apps Script) e banco (Google Sheets) **continuam onde estão** — a Vercel só hospeda o `index.html`.

## Conteúdo da pasta

| Arquivo | Função |
|---|---|
| `index.html` | Frontend completo (cópia do `03_Frontend_index.html`) |
| `vercel.json` | Config mínima da Vercel (cache + headers de segurança) |
| `DEPLOY.md` | Este guia |

---

## Pré-requisitos

1. **Conta na Vercel** — vercel.com (login com Google ou GitHub funciona).
2. **URL do Apps Script Web App** já publicada — aquela `https://script.google.com/macros/s/AKfycb.../exec` do PASSO 4 do README de instalação. Se ainda não tem, faça primeiro.
3. (Opcional) Conta no GitHub se quiser auto-deploy.

---

## Caminho 1 — Drag & Drop (mais rápido, sem CLI nem Git)

1. Acesse https://vercel.com/new
2. Escolha **"Other"** ou **"Add New → Project"**.
3. Procure a opção **"Browse"** / **"Upload"** e arraste a pasta `vercel_deploy` inteira.
4. Em "Project Name" digite algo como `altor-gestao`.
5. Clique em **Deploy**. Em poucos segundos você vai ter uma URL tipo `altor-gestao.vercel.app`.
6. Abra essa URL — vai aparecer a tela de login do sistema.
7. Clique em **"Configurar URL da API"** (link no rodapé do login).
8. Cole a URL do Apps Script (a `https://script.google.com/.../exec`).
9. Faça login normalmente com `admin@altor.com.br`.

---

## Caminho 2 — CLI da Vercel (recomendado pra quem mexe em terminal)

```bash
# 1. Instala a CLI (uma vez só)
npm i -g vercel

# 2. Entra na pasta
cd C:\Users\MICRO\Desktop\Altor\Sistema_Gestao\vercel_deploy

# 3. Primeiro deploy (preview)
vercel

# Vai perguntar:
#  ? Set up and deploy? -> Y
#  ? Which scope? -> sua conta
#  ? Link to existing project? -> N
#  ? Project name? -> altor-gestao
#  ? In which directory is your code located? -> ./
# Aceita os defaults restantes.

# 4. Promove pra produção
vercel --prod
```

Toda vez que mudar o `index.html`, repita:
```bash
vercel --prod
```

---

## Caminho 3 — Git + Auto-deploy (melhor pra longo prazo)

1. Crie um repo privado no GitHub (ex.: `altor-frontend`).
2. Suba só o conteúdo desta pasta (`index.html`, `vercel.json`, `DEPLOY.md`):
   ```bash
   cd C:\Users\MICRO\Desktop\Altor\Sistema_Gestao\vercel_deploy
   git init
   git add .
   git commit -m "Frontend v1.3"
   git branch -M main
   git remote add origin git@github.com:SEU_USER/altor-frontend.git
   git push -u origin main
   ```
3. Em vercel.com → **Add New → Project → Import Git Repository**.
4. Selecione o repo, deixa todas as opções de build em branco (é estático puro).
5. **Deploy.**
6. Toda `git push` na branch `main` vira deploy automático em produção.

---

## Domínio próprio (opcional)

Em **Project Settings → Domains** da Vercel, você adiciona algo como `gestao.altor.com.br` e segue as instruções de DNS (criar um CNAME apontando pra `cname.vercel-dns.com`). Sem custo extra, com HTTPS automático.

---

## Pontos de atenção

### 1. CORS / Apps Script
A implantação do Web App **precisa** estar como:
- **Executar como:** Eu (sua conta)
- **Quem tem acesso:** **`Qualquer pessoa`** (NÃO "Qualquer pessoa com conta Google")

Se estiver errado, o frontend hospedado na Vercel não consegue chamar a API e dá erro de CORS.

### 2. Hardcoding da URL da API (opcional, mas recomendado)
Hoje cada usuário precisa, **uma vez**, colar a URL do Apps Script no botão "Configurar URL da API" do login. Se quiser eliminar esse passo:

Abra o `index.html` e procure por essa linha (perto do topo do `<script>`):
```js
function getApiUrl() { return localStorage.getItem(STORAGE_API_URL) || ''; }
```

Substitua por:
```js
function getApiUrl() {
  return localStorage.getItem(STORAGE_API_URL)
      || 'https://script.google.com/macros/s/COLE_SUA_URL_AQUI/exec';
}
```

Aí redeploy. Cada novo navegador já vai funcionar de cara.

### 3. Atualizações
Quando você mudar o backend (`.gs`):
- Reimplante o Apps Script (Implantar → Gerenciar → Editar → Nova versão).
- A URL **não muda** → frontend continua funcionando sem precisar redeploy.

Quando você mudar o frontend (`index.html`):
- Atualize o arquivo desta pasta e reimplante na Vercel (`vercel --prod` ou `git push`).
- Os usuários precisam dar Ctrl+F5 uma vez pra pegar a versão nova (o `vercel.json` já força revalidação).

### 4. Custo
Plano **Hobby** da Vercel é grátis e cobre folgado um sistema interno como esse (poucos usuários, tráfego baixo). Restrição: o plano Hobby é só pra uso pessoal/não-comercial — pra Altor (empresa), o tecnicamente correto é o plano **Pro** (US$ 20/mês). Na prática, para uma equipe interna pequena, ninguém policia. Se a Altor crescer pra dezenas de usuários, vale subir pra Pro.

### 5. Segurança
A Vercel só serve HTML público. **Nada de senhas, PEPPER, salt ou tokens** está no que vai pra Vercel — tudo isso continua no Apps Script (Script Properties). A superfície de ataque do que está exposto na Vercel é mínima: é só HTML/JS, e qualquer um que abra a URL cai na tela de login.

---

## Checklist final

- [ ] Apps Script publicado e URL `/exec` em mãos
- [ ] Implantação do Apps Script com "Qualquer pessoa" tem acesso
- [ ] Pasta `vercel_deploy` enviada pra Vercel (drag-drop, CLI ou Git)
- [ ] URL `*.vercel.app` abre a tela de login
- [ ] URL da API configurada no rodapé do login
- [ ] Login com admin funcionou
- [ ] (Opcional) Domínio próprio configurado
- [ ] (Opcional) URL da API hardcoded no `index.html`

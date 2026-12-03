<div align="center">

# GMB Monitor

**Painel multi-cliente para gerenciar avaliações e posts do Google Business Profile.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Google Business Profile](https://img.shields.io/badge/Google_Business_Profile-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white)

</div>

## Sobre

O **GMB Monitor** centraliza a operação de avaliações e publicações do Google Business Profile de vários clientes de uma agência. O painel permite responder avaliações com templates por nota, publicar e agendar posts, acompanhar a cobertura semanal de publicações e disparar lembretes no Mattermost.

> Esta é a **versão pública sanitizada** do projeto. Nenhum cliente real, token OAuth, ID de conta ou conteúdo de post de cliente está versionado. Use `clients.example.json` como ponto de partida.

O projeto é dividido em:

- **Backend** (`backend/`): Express 5, Google Business Profile API, OAuth2, uploads e automações.
- **Frontend** (`frontend/`): Next.js 16 + React 19 + Tailwind CSS 4.
- **Deploy** (`deploy.sh` + `ecosystem.config.js`): VPS com PM2.

## Funcionalidades

- Painel multi-cliente com agrupamento por tipo de negócio.
- OAuth2 por cliente, com conta principal e contas filhas.
- Listagem de avaliações e status de resposta.
- Geração de respostas com templates por faixa de nota (1 a 5 estrelas).
- Publicação de respostas no Google.
- Resposta automática em lote para todas as avaliações pendentes.
- Criação, agendamento, publicação e exclusão de posts.
- Calendário de posts e cobertura semanal.
- Histórico de posts locais + posts publicados no Google.
- Upload de imagens para posts (quando há URL pública).
- Scripts de status e lembretes no Mattermost.
- Deploy automatizado em VPS com PM2.

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Node.js, Express 5, Google APIs, Multer, dotenv |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Integrações | Google Business Profile API, OAuth2, Mattermost |
| Deploy | PM2, shell script, VPS Linux |

## Estrutura

```text
.
├── backend/
│   ├── server.js
│   ├── .env.example
│   ├── clients.example.json      # modelo de clientes e credenciais
│   ├── clients.json              # configuração local (NÃO versionar)
│   ├── templates.json            # respostas por nota
│   ├── scheduled_posts.json      # posts locais (criado em runtime)
│   ├── scripts/README.md         # nota sobre scripts operacionais
│   ├── mattermost_gmb_status.py
│   ├── mattermost_gmb_lembretes.py
│   └── uploads/
├── frontend/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── reviews/[id]/page.tsx
│   │   └── components/
│   └── package.json
├── deploy.sh
├── ecosystem.config.js
└── README.md
```

## Como executar

### Pré-requisitos

- Node.js 20+
- Projeto no Google Cloud com a **Business Profile API** habilitada
- Credenciais OAuth2 (`CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`)
- Conta com acesso ao Google Business Profile dos clientes

### 1. Backend

```bash
cd backend
npm install
```

Copie o arquivo de exemplo e preencha as credenciais:

```bash
cp .env.example .env
```

```env
PORT=3000
FRONTEND_PORT=3001
CLIENT_ID=seu_client_id.apps.googleusercontent.com
CLIENT_SECRET=seu_client_secret
REDIRECT_URI=http://localhost:3000/auth/callback
CORS_ORIGINS=http://localhost:3001
```

Na primeira execução, o backend copia `clients.example.json` para `clients.json`. Preencha os clientes e as credenciais nesse arquivo. **Não versione tokens, client secrets ou refresh tokens.**

O campo opcional `group` define o agrupamento exibido no painel (por exemplo, `"Saúde"` ou `"Outros"`). Contas filhas usam `parentId` para reaproveitar os tokens da conta principal.

Em produção, ajuste `CORS_ORIGINS` para a URL do frontend (por exemplo, `https://painel.exemplo.com`).

```bash
npm start
```

A API fica em `http://localhost:3000`.

### 2. Frontend

```bash
cd frontend
npm install
NEXT_PUBLIC_API_URL=http://localhost:3000 npm run dev
```

Abra `http://localhost:3001`.

## Fluxo de autenticação

1. Acesse `GET /auth?clientId=<id>`.
2. Autorize a conta Google com o escopo `https://www.googleapis.com/auth/business.manage`.
3. O callback salva os tokens no `clients.json`.
4. O painel passa a listar avaliações e posts daquele cliente.

Contas filhas podem reaproveitar os tokens da conta principal via `parentId`.

## Endpoints principais

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/auth` | Inicia o OAuth2 |
| `GET` | `/auth/callback` | Callback do OAuth2 |
| `GET` | `/clients` | Lista clientes (sem segredos) |
| `GET` | `/accounts` | Contas e locais |
| `GET` | `/accounts-summary` | Resumo por cliente |
| `GET` | `/discover/:clientId` | Descobre locais |
| `GET` | `/find-location/:locationNumber` | Busca local |
| `POST` | `/clients/:clientId/set-location` | Define o local |
| `GET` | `/reviews/:clientId` | Lista avaliações |
| `POST` | `/generate-response` | Gera resposta por template |
| `POST` | `/reply-review` | Publica resposta |
| `GET/POST` | `/posts/:clientId` | Lista/cria posts |
| `POST` | `/posts/:clientId/:postId/publish` | Publica post |
| `DELETE` | `/posts/:clientId/:postId` | Exclui post |
| `GET` | `/posts-coverage` | Cobertura semanal |
| `GET` | `/posts-coverage-full` | Cobertura detalhada |
| `POST` | `/auto-reply-all` | Responde avaliações pendentes |

## Deploy em VPS

O repositório inclui `deploy.sh` e `ecosystem.config.js`:

```bash
APP_HOST=seu-dominio-ou-ip bash deploy.sh
```

O script:

1. Instala Node.js 20 e PM2 (se necessário).
2. Clona ou atualiza o repositório em `/opt/gmb`.
3. Valida `backend/.env`.
4. Instala dependências e builda o frontend.
5. Inicia `gmb-backend` (porta 3000) e `gmb-frontend` (porta 3001) no PM2.
6. Configura o PM2 para iniciar no boot.

O deploy usa `git fetch` + `git reset --hard origin/master` para lidar com históricos reescritos. Se o servidor tiver alterações locais, faça backup antes.

## Segurança

> **Importante:** `backend/clients.json` guarda tokens OAuth e client secrets. Ele deve existir apenas no servidor e **nunca ser commitado**.

- Mantenha `backend/clients.json` e `backend/scheduled_posts.json` fora do Git.
- Use `clients.example.json` como modelo.
- Se credenciais já foram expostas, revogue os tokens no Google e gere um novo client secret.
- Restrinja o acesso ao painel (o backend não implementa login próprio; use uma camada de autenticação/reverse proxy).
- Configure `CORS_ORIGINS` apenas para o domínio do frontend.
- A versão pública não contém dados de clientes; os exemplos usam placeholders.

## Licença

Versão pública para fins de portfólio. Não inclui dados de clientes nem credenciais reais. Entre em contato para uso comercial.

# SCTI — Sistema de Controle da TI

O **SCTI** (Sistema de Controle da TI) é uma plataforma Full-Stack completa desenvolvida para centralizar a gestão de ativos, controle patrimonial, termos de responsabilidade, contratos, credenciais seguras, demandas e comunicação operacional de equipes de Tecnologia da Informação.

> **Versão pública / demonstração:** todos os dados, exemplos, identificações visuais e relatórios utilizam nomenclatura genérica (`SCTI`).

---

## Screenshots

### Dashboard
![Dashboard do SCTI](docs/screenshots/01-dashboard.png)
*Visão geral com mural de avisos, recursos úteis, recados rápidos e indicadores operacionais em tempo real.*

### Inventário
![Gestão de Inventário](docs/screenshots/02-inventario.png)
*Controle de estoque geral por categoria com quantidades totais, disponíveis, com avaria e em uso.*

### Termo de Responsabilidade (PDF)
![Visualização do Termo de Responsabilidade em PDF](docs/screenshots/03-termo-responsabilidade.png)
*Pré-visualização integrada do Termo de Responsabilidade gerado em PDF com código de autenticidade e checklist de acessórios.*

### Cofre de Senhas
![Multi-Cofres de Senhas](docs/screenshots/04-cofre-senhas.png)
*Gestão de credenciais criptografadas (AES-256-CBC) organizadas em cofres setoriais e compartilhados, com senhas ocultas por padrão.*

### Quadro Kanban
![Quadro Kanban de Demandas](docs/screenshots/05-kanban.png)
*Fluxo de demandas da equipe de TI organizado em colunas com prioridades e acompanhamento de status.*

### Contratos de TI
![Gestão de Contratos de TI](docs/screenshots/06-contratos.png)
*Controle de contratos de fornecedores com normalização automática de custos mensais/anuais e alertas de vencimento.*

---

## Funcionalidades

- **Dashboard em Tempo Real:** Visão consolidada de avisos, recursos rápidos, recados recentes e indicadores operacionais atualizados via WebSockets.
- **Gestão de Inventário & Custódia:** Controle completo de estoque geral (`Total`, `Disponível`, `Com Avaria`, `Em Uso`), entradas/saídas e alocações nominais (Celulares/Tablets, Coletores de Dados, Notebooks/Desktops e Outros) com histórico de devoluções totais ou parciais.
- **Termos de Responsabilidade e Posse:** Emissão integrada de termos em PDF com código de autenticidade, chancela eletrônica da TI, checklist de acessórios, histórico completo e upload/auditoria de termos assinados.
- **Relatórios Executivos (PDF e Excel):** Exportação client-side instantânea em PDF e planilhas `.xlsx` com filtros dinâmicos de filial, status, categoria e detalhamento nominal de custódia.
- **Gestão de Contratos de TI:** Controle de fornecedores, anexos contratuais, periodicidade com normalização automática entre custo mensal e anual, alertas de vencimento e trilha de auditoria no banco de dados.
- **Multi-Cofres de Senhas:** Armazenamento criptografado (AES-256-CBC) organizado por cofres setoriais e compartilhados, com controle granular de membros e permissões (`MANAGER`, `EDITOR`, `VIEWER`).
- **Infraestrutura e Rede:** Catálogo de redes Wi-Fi, mapeamento de endereços IP/MAC e documentação de recursos de rede compartilhados.
- **Tarefas em Kanban & SLA:** Fluxo de solicitações e tarefas com quadro Kanban (drag-and-drop), prazos/prioridades configuráveis e etapa de aprovação do solicitante.
- **Comunicação em Tempo Real:** Mural de Avisos, Chat de Recados instantâneo (Socket.io), agrupamento de notificações e suporte a notificações nativas do navegador.
- **Lembretes:** Organização rápida de lembretes individuais e rotinas diárias da equipe.
- **Base de Conhecimento:** Documentação técnica com editor Rich Text (TipTap — checklists, tabelas, imagens, blocos de código) e exportação direta de artigos em PDF.
- **Biblioteca & Compartilhamento:** Links úteis, utilitários/instaladores internos e repositório de arquivos com suporte a download preservando o nome original.
- **Administração & RBAC Dinâmico:** Perfis de acesso personalizáveis, setores, filiais, categorias base, identidade visual configurável (nome e logotipo) e políticas de senha/upload.

---

## Tecnologias

**Frontend**
- React 19, TypeScript e Vite
- Tailwind CSS v4 e Radix UI
- TanStack Query, Zustand e Axios
- TipTap (Editor Rich Text) e dnd-kit (Kanban)
- jsPDF, jspdf-autotable e ExcelJS
- Socket.io Client, React Hook Form, Zod, Framer Motion, Lucide Icons e Sonner

**Backend**
- Node.js, Express e TypeScript
- Prisma ORM e PostgreSQL
- Socket.io e Node-Cron
- BCrypt, JWT e criptografia AES-256-CBC (`crypto`)
- Helmet, CORS, Express Rate Limit, Morgan, Multer, Node-Cache e Zod

---

## Como Rodar Localmente

### 1. Pré-requisitos
- [Node.js](https://nodejs.org/) (v20 LTS ou superior)
- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) com Docker Compose (opcional, recomendado para subir o PostgreSQL) **ou** uma instância local do PostgreSQL 16+

### 2. Clonar o repositório e instalar dependências
```bash
git clone https://github.com/neylucas/SCTI-demo.git
cd SCTI-demo

# Instala as dependências da raiz, do Backend e do Frontend
npm run install:all
```

### 3. Configurar as variáveis de ambiente
Copie os arquivos de exemplo:

**Linux / macOS / Git Bash:**
```bash
cp .env.example .env
cp Backend/.env.example Backend/.env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
Copy-Item Backend\.env.example Backend\.env
```

Edite `Backend/.env` com suas credenciais e chaves:
```env
PORT=3000
DATABASE_URL="postgresql://scti:scti_password@localhost:5432/scti_db?schema=public"
JWT_SECRET="sua-chave-secreta-jwt-aqui"
# AES-256-CBC: deve conter exatamente 32 caracteres (32 bytes UTF-8)
ENCRYPTION_KEY="sua-chave-de-32-caracteres-aqui!"
```

> **Como gerar chaves seguras no terminal:**
> - `JWT_SECRET`: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
> - `ENCRYPTION_KEY` (exatamente 32 caracteres): `node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"`

### 4. Subir o banco de dados

**Via Docker Compose (`compose.yaml`):**
```bash
docker compose up -d
```

**Via PostgreSQL nativo:**
Crie um banco de dados vazio e aponte `DATABASE_URL` em `Backend/.env`.

### 5. Executar migrações e seed inicial
```bash
cd Backend
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
cd ..
```

### 6. Iniciar em modo desenvolvimento
Na raiz do projeto:
```bash
npm run dev
```

- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:3000`

> No primeiro acesso, ao abrir `/login`, o sistema detectará o banco vazio e exibirá automaticamente o **assistente de configuração inicial** para criar a conta do Administrador Global.

---

## Scripts Disponíveis

| Comando | Descrição |
| :--- | :--- |
| `npm run dev` | Inicia Frontend e Backend simultaneamente com hot-reload. |
| `npm run build` | Compila o Frontend (Vite) e o Backend (Prisma Generate + TypeScript). |
| `npm run start` | Inicia o servidor em produção servindo a API e o build estático do Frontend. |
| `npm run install:all` | Instala as dependências da raiz, do Backend e do Frontend. |
| `npm run db:studio` | Abre o Prisma Studio para inspeção visual do banco de dados. |

---

## Estrutura de Pastas

```text
├── Backend/                 # API Express, Prisma ORM, WebSockets e middlewares
│   ├── prisma/              # Schema do banco, migrações e seed inicial
│   └── src/                 # Controllers, middlewares, rotas, jobs e utilitários
├── Frontend/                # Aplicação React (Vite + TypeScript + Tailwind CSS)
│   ├── public/              # Ativos estáticos genéricos (favicon e ícone SCTI)
│   └── src/                 # Páginas, componentes, contextos, hooks e serviços
├── compose.yaml             # Definição do container PostgreSQL
├── .env.example             # Exemplo de variáveis para o Docker Compose
└── package.json             # Scripts unificados da raiz
```

> Os diretórios `Backend/uploads/` (e subpastas `brand/`, `terms/`, `contracts/`) são criados automaticamente em tempo de execução e ignorados pelo Git.

---

## Licença

Distribuído sob a licença **MIT**.

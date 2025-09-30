# 🍽️ Bistro - Sistema de Gestão por Setores

Sistema completo de gestão empresarial organizado por setores, desenvolvido como monorepo com frontend React e backend Node.js.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Execução](#execução)
- [Setores e Permissões](#setores-e-permissões)
- [API Endpoints](#api-endpoints)
- [Testes Manuais](#testes-manuais)
- [Deploy](#deploy)

## 🎯 Visão Geral

O Bistro é um sistema de gestão empresarial que organiza funcionalidades por setores específicos:

- **Nutrição**: Gestão de cardápios, contratos e propostas
- **Financeiro**: Controle financeiro e departamental
- **RH/DP**: Gestão de recursos humanos e departamento pessoal

Cada setor possui permissões específicas e acesso controlado às suas funcionalidades.

## 🚀 Tecnologias

### Frontend
- **React 18** - Interface de usuário
- **Vite** - Build tool e dev server
- **Tailwind CSS** - Estilização
- **React Router DOM** - Roteamento
- **Axios** - Cliente HTTP
- **Lucide React** - Ícones

### Backend
- **Node.js 20+** - Runtime JavaScript
- **Express** - Framework web
- **Prisma** - ORM e gerenciamento de banco
- **PostgreSQL** - Banco de dados
- **JWT** - Autenticação
- **bcryptjs** - Hash de senhas
- **CORS** - Controle de acesso

## 📁 Estrutura do Projeto

```
Bistro/
├── frontend/                 # Aplicação React
│   ├── src/
│   │   ├── api/             # Configuração Axios
│   │   ├── components/      # Componentes React
│   │   ├── pages/           # Páginas da aplicação
│   │   ├── permissions/     # Sistema de permissões
│   │   └── utils/           # Utilitários
│   ├── public/              # Arquivos estáticos
│   └── package.json
├── backend/                 # API Node.js
│   ├── src/
│   │   ├── controllers/     # Controladores
│   │   ├── middlewares/     # Middlewares
│   │   ├── routes/          # Rotas da API
│   │   └── lib/             # Bibliotecas (Prisma, JWT)
│   ├── prisma/              # Schema e seeds
│   └── package.json
├── package.json             # Configuração do monorepo
├── .gitignore
└── README.md
```

## 🔧 Instalação

### Pré-requisitos
- Node.js 20 ou superior
- PostgreSQL 12 ou superior
- npm ou yarn

### 1. Clone o repositório
```bash
git clone <url-do-repositorio>
cd Bistro
```

### 2. Instale as dependências
```bash
# Instalar dependências de todos os projetos
npm run install:all

# Ou instalar individualmente
npm install                    # Dependências do monorepo
cd frontend && npm install     # Dependências do frontend
cd ../backend && npm install   # Dependências do backend
```

## ⚙️ Configuração

### 1. Configuração do Backend

Copie o arquivo de exemplo e configure as variáveis:
```bash
cd backend
cp .env.example .env
```

Edite o arquivo `.env`:
```env
DATABASE_URL="postgresql://usuario:senha@localhost:5432/bistro_db"
JWT_SECRET="seu_jwt_secret_super_seguro_aqui"
PORT=3001
NODE_ENV=development
FRONTEND_URL="http://localhost:5173"
```

### 2. Configuração do Frontend

```bash
cd frontend
cp .env.example .env
```

Edite o arquivo `.env`:
```env
VITE_API_URL=http://localhost:3001
```

### 3. Configuração do Banco de Dados

```bash
cd backend

# Gerar cliente Prisma
npm run db:generate

# Executar migrações
npm run db:migrate

# Popular banco com dados iniciais
npm run db:seed
```

## 🏃‍♂️ Execução

### Desenvolvimento (Ambos os serviços)
```bash
# Na raiz do projeto
npm run dev
```

### Desenvolvimento (Serviços separados)
```bash
# Backend (porta 3001)
npm run dev:backend

# Frontend (porta 5173)
npm run dev:frontend
```

### Produção
```bash
# Build de ambos os projetos
npm run build

# Executar backend em produção
cd backend && npm start
```

## 🔐 Setores e Permissões

### Usuários de Teste

| Setor | Email | Senha | Permissões |
|-------|-------|-------|------------|
| Nutrição | nutricao@bistro.com | 123456 | Cardápios, Contratos, Propostas |
| Financeiro | financeiro@bistro.com | 123456 | Sistema Financeiro, Departamento |
| RH/DP | rhdp@bistro.com | 123456 | Gestão de Pessoal |

### Sistema de Permissões

O sistema utiliza o componente `FeatureGuard` para controlar acesso:

```jsx
import FeatureGuard from '../components/FeatureGuard';
import { FEATURES } from '../permissions/setores';

<FeatureGuard feature={FEATURES.EDICAO_CARDAPIO}>
  <CardapioEditor />
</FeatureGuard>
```

## 🌐 API Endpoints

### Autenticação
- `POST /auth/login` - Login do usuário
- `GET /auth/me` - Dados do usuário logado

### Health Checks
- `GET /health` - Status geral da API
- `GET /financeiro/health` - Status do setor financeiro
- `GET /diag/financeiro` - Diagnóstico financeiro (requer auth)

### Setores (Protegidas por autenticação)
- `GET /cardapio/*` - Rotas de nutrição
- `GET /financeiro/*` - Rotas financeiras
- `GET /rhdp/*` - Rotas de RH/DP

## 🧪 Testes Manuais

### 1. Health Check da API
```bash
curl http://localhost:3001/health
# Resposta esperada: {"ok": true}
```

### 2. Login
```bash
curl -X POST http://localhost:3001/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"financeiro@bistro.com","senha":"123456"}'
```

### 3. Acesso Protegido
```bash
# Use o token retornado no login
curl http://localhost:3001/financeiro/dashboard \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

### 4. Teste de Permissões
- Faça login com usuário de Nutrição
- Tente acessar `/financeiro/dashboard`
- Deve retornar erro 403 (Acesso Negado)

### 5. Frontend
1. Acesse http://localhost:5173
2. Faça login com qualquer usuário de teste
3. Verifique se o redirecionamento funciona
4. Teste navegação entre páginas permitidas

## 🚀 Deploy

### Preparação para Produção

1. **Configurar variáveis de ambiente de produção**
2. **Configurar banco PostgreSQL em produção**
3. **Executar migrações no banco de produção**
4. **Build dos projetos**

### Comandos de Deploy
```bash
# Build
npm run build

# Migrações em produção
cd backend && npm run db:migrate

# Iniciar em produção
cd backend && npm start
```

### Variáveis de Ambiente Importantes
- `NODE_ENV=production`
- `DATABASE_URL` - URL do banco em produção
- `JWT_SECRET` - Chave secreta forte
- `FRONTEND_URL` - URL do frontend em produção

## 📝 Scripts Disponíveis

### Monorepo (Raiz)
- `npm run dev` - Inicia frontend e backend
- `npm run build` - Build de ambos os projetos
- `npm run install:all` - Instala todas as dependências

### Backend
- `npm run dev` - Servidor de desenvolvimento
- `npm run start` - Servidor de produção
- `npm run db:generate` - Gerar cliente Prisma
- `npm run db:migrate` - Executar migrações
- `npm run db:seed` - Popular banco com dados
- `npm run db:reset` - Resetar banco de dados

### Frontend
- `npm run dev` - Servidor de desenvolvimento
- `npm run build` - Build para produção
- `npm run preview` - Preview do build

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🆘 Suporte

Para suporte, entre em contato através dos issues do GitHub ou envie um email para suporte@bistro.com.

---

**Desenvolvido com ❤️ pela equipe Bistro**
# DeliveryPro - Sistema de Gestão de Delivery

Sistema completo para gestão de pedidos, produtos e clientes para restaurantes e lanchonetes.

## 🚀 Início Rápido

### Pré-requisitos

- Node.js 18+ ou Bun
- npm, yarn ou bun

### Instalação

```bash
# Clone ou baixe o projeto
cd deliverypro

# Instale as dependências
npm install
# ou
bun install

# Crie o arquivo de ambiente (opcional - funciona sem ele em modo mock)
cp .env.example .env

# Inicie o servidor de desenvolvimento
npm run dev
# ou
bun dev
```

### Acesse o sistema

Abra [http://localhost:8080](http://localhost:8080) no navegador.

## 🔐 Login para Testes

O sistema está configurado em **modo mock** (sem banco de dados).
Use qualquer email e senha para fazer login:

- **Email:** qualquer email válido (ex: `demo@example.com`)
- **Senha:** qualquer senha (ex: `123456`)

O usuário mock é configurado como **Super Admin** com acesso total ao sistema.

## 📁 Estrutura do Projeto

```
src/
├── components/          # Componentes React
│   ├── dashboard/       # Componentes do dashboard
│   ├── layout/          # Layouts e estrutura
│   └── ui/              # Componentes UI (shadcn)
├── hooks/               # Custom hooks
├── lib/                 # Utilitários e API mock
├── pages/               # Páginas da aplicação
│   ├── admin/           # Páginas administrativas
│   └── ...
└── types/               # Definições de tipos TypeScript
```

## 🎯 Funcionalidades

### Usuário Admin
- ✅ Dashboard com estatísticas
- ✅ Gestão de Produtos (CRUD completo)
- ✅ Gestão de Pedidos com status
- ✅ Gestão de Clientes
- ✅ Remarketing

### Super Admin
- ✅ Gestão de Usuários (ativar, suspender, cancelar)
- ✅ Gestão de Revendedores (aprovar, rejeitar)
- ✅ Registro de Pagamentos
- ✅ Exclusão de Usuários/Revendedores

## 🛠 Scripts Disponíveis

```bash
npm run dev      # Servidor de desenvolvimento
npm run preview  # Preview do build
npm run build    # Build de produção
npm run lint     # Verificar código com ESLint
```

## 🔧 Modo Mock vs Backend Real

O sistema está configurado para funcionar em **modo mock** por padrão. 
Todos os dados são armazenados em memória e resetam ao recarregar a página.

Para conectar a um backend real:
1. Configure as variáveis de ambiente no `.env`
2. Descomente as chamadas API em `src/lib/api.ts`
3. Configure o servidor backend correspondente

## 📱 Tecnologias

- **React 18** - Framework UI
- **TypeScript** - Tipagem estática
- **Vite** - Build tool
- **Tailwind CSS** - Estilos
- **shadcn/ui** - Componentes UI
- **React Router** - Roteamento
- **TanStack Query** - Gerenciamento de estado
- **Sonner** - Toasts/Notificações

## 📝 Licença

Este projeto é privado e de uso exclusivo.

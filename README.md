# DriveCar

Aplicação web desenvolvida para gerenciamento de veículos e reservas, com funcionalidades de autenticação, cadastro de usuários e consulta de veículos.

O projeto utiliza uma arquitetura dividida entre backend e frontend, com comunicação entre as aplicações por meio de rotas e serviços.

## Funcionalidades

- **Autenticação de usuários:** gerenciamento de login e autenticação.
- **Cadastro de usuários:** criação de contas na plataforma.
- **Gerenciamento de perfil:** interface para visualização e gerenciamento dos dados do usuário.
- **Consulta de veículos:** visualização dos veículos disponíveis.
- **Detalhes dos veículos:** apresentação de informações individuais dos carros.
- **Reservas:** estrutura para gerenciamento de reservas de veículos.
- **Proteção de rotas:** middleware para controle de autenticação e acesso.

## Tecnologias utilizadas

- **Node.js:** ambiente de execução do backend.
- **Express.js:** framework para criação das rotas e serviços da aplicação.
- **JavaScript:** linguagem utilizada no backend e frontend.
- **Vue.js:** framework para construção da interface.
- **SQL:** recursos para comunicação e manipulação de dados no banco de dados.
- **Sequelize:** ferramenta de mapeamento objeto-relacional (ORM).
- **JWT:** autenticação baseada em tokens.
- **Bcrypt:** biblioteca para criptografia de senhas.

## Estrutura do projeto

```text
DriveCar/
│
├── controllers/
│   └── authControllers.js
│
├── db/
│   ├── config.js
│   └── db.js
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   │
│   └── src/
│       ├── assets/
│       │   ├── imagens
│       │   └── style.css
│       │
│       ├── components/
│       │   ├── carDetail.vue
│       │   ├── Home.vue
│       │   ├── Login.vue
│       │   ├── Profile.vue
│       │   └── Register.vue
│       │
│       ├── router/
│       │   └── index.js
│       │
│       ├── views/
│       │   └── HomeView.vue
│       │
│       ├── App.vue
│       └── main.js
│
├── middlewares/
│   └── authMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   ├── bookingRoutes.js
│   ├── carRoutes.js
│   └── userRoutes.js
│
├── schemas/
│   ├── bookingSchema.js
│   ├── carSchema.js
│   └── userSchema.js
│
├── utils/
│   └── sqlFunctions.js
│
├── .env.example
├── .gitignore
├── package.json
└── server.js
```

## Organização da aplicação

O projeto está dividido em duas aplicações principais:

### Backend

Desenvolvido com Node.js e Express.js, é responsável pelo processamento das requisições, autenticação e comunicação com o banco de dados.

- **controllers:** contém a lógica de controle das operações.
- **db:** reúne os arquivos de configuração e conexão com o banco de dados.
- **middlewares:** implementa mecanismos intermediários, como a verificação de autenticação.
- **routes:** define as rotas relacionadas à autenticação, usuários, veículos e reservas.
- **schemas:** reúne os esquemas utilizados na estruturação dos dados.
- **utils:** concentra funções auxiliares para operações SQL.
- **server.js:** arquivo principal de inicialização do servidor.

### Frontend

Desenvolvido com Vue.js, é responsável pela interface e interação com os usuários.

- **assets:** armazena imagens e arquivos de estilização.
- **components:** reúne os componentes reutilizáveis da interface.
- **router:** gerencia a navegação entre as páginas.
- **views:** contém as visualizações principais da aplicação.
- **App.vue:** componente principal da aplicação.
- **main.js:** ponto de entrada do frontend.

## Como executar o projeto

### Pré-requisitos

- Node.js instalado.
- npm instalado.
- Banco de dados configurado conforme os parâmetros do projeto.

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/DriveCar.git
```

### 2. Configurar o backend

Acesse a pasta principal do projeto:

```bash
cd DriveCar
```

Instale as dependências:

```bash
npm install
```

Configure as variáveis de ambiente utilizando o arquivo `.env.example` como referência.

Crie um arquivo `.env` na raiz do projeto e preencha os parâmetros necessários para a conexão com o banco de dados e execução do servidor.

### 3. Iniciar o backend

Execute o comando definido nos scripts do `package.json` para iniciar o servidor.

### 4. Configurar o frontend

Abra outro terminal e acesse a pasta do frontend:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

### 5. Iniciar o frontend

Execute:

```bash
npm run serve
```

O endereço local de acesso será apresentado no terminal após a inicialização do servidor de desenvolvimento.

## Objetivo

O projeto tem como objetivo aplicar conhecimentos de desenvolvimento web, organização de aplicações cliente-servidor, autenticação de usuários e integração com banco de dados na construção de uma plataforma para gerenciamento de veículos e reservas.

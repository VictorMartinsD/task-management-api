# Task Management API

🚧 **[EM MANUTENÇÃO]** Este projeto está passando por ajustes em sua estrutura e implementação. A documentação, os recursos e as instruções de execução podem sofrer alterações durante esse processo.

API REST para gerenciamento de tarefas e equipes, com autenticação JWT, controle de acesso por perfil e acompanhamento do progresso das tarefas.

## Sobre o projeto

O **Task Management API** é uma API REST desenvolvida com Node.js e TypeScript para gerenciamento de usuários, equipes e tarefas.

A aplicação permite organizar tarefas em equipes, atribuir responsabilidades a membros específicos e acompanhar seu andamento por meio de status e níveis de prioridade.

O sistema também contempla autenticação e autorização baseada em perfis de acesso, diferenciando as permissões de administradores e membros.

## Funcionalidades

### Autenticação e autorização

- Cadastro e autenticação de usuários.
- Autenticação baseada em JSON Web Tokens (JWT).
- Controle de acesso baseado em funções (_Role-Based Access Control_).
- Perfis de acesso: administrador (`admin`) e membro (`member`).
- Proteção de rotas por autenticação e autorização.

### Gerenciamento de usuários e equipes

- Criação, consulta, edição e exclusão de equipes.
- Adição e remoção de membros das equipes.
- Consulta dos membros pertencentes a uma equipe.
- Gerenciamento de usuários e equipes pelo administrador.

### Gerenciamento de tarefas

- Operações CRUD de tarefas.
- Atribuição de tarefas a membros específicos.
- Associação de tarefas às respectivas equipes.
- Classificação por status:
  - Pendente (`pending`)
  - Em progresso (`in_progress`)
  - Concluído (`completed`)
- Classificação por prioridade:
  - Alta (`high`)
  - Média (`medium`)
  - Baixa (`low`)
- Filtragem de tarefas por status e prioridade.
- Registro e consulta do histórico de alterações de status.

### Regras de acesso

| Permissão                      | Administrador | Membro |
| ------------------------------ | :-----------: | :----: |
| Gerenciar usuários             |       ✓       |   —    |
| Criar e editar equipes         |       ✓       |   —    |
| Adicionar e remover membros    |       ✓       |   —    |
| Visualizar tarefas das equipes |       ✓       |   ✓    |
| Gerenciar todas as tarefas     |       ✓       |   —    |
| Editar tarefas atribuídas a si |       ✓       |   ✓    |

## Tecnologias utilizadas

As seguintes tecnologias e ferramentas fazem parte do escopo do projeto:

| Tecnologia                                      | Utilização                                    |
| ----------------------------------------------- | --------------------------------------------- |
| [Node.js](https://nodejs.org/)                  | Ambiente de execução                          |
| [TypeScript](https://www.typescriptlang.org/)   | Tipagem estática                              |
| [Express](https://expressjs.com/)               | Framework para construção da API              |
| [PostgreSQL](https://www.postgresql.org/)       | Banco de dados relacional                     |
| [Prisma](https://www.prisma.io/)                | ORM e gerenciamento de migrações              |
| [Zod](https://zod.dev/)                         | Validação de dados                            |
| [JWT](https://jwt.io/)                          | Autenticação baseada em tokens                |
| [Jest](https://jestjs.io/)                      | Testes automatizados                          |
| [Supertest](https://github.com/ladjs/supertest) | Testes de endpoints HTTP                      |
| [Docker](https://www.docker.com/)               | Containerização e ambiente de desenvolvimento |
| [ESLint](https://eslint.org/)                   | Análise estática e padronização do código     |
| [Prettier](https://prettier.io/)                | Formatação de código                          |
| [dotenv](https://github.com/motdotla/dotenv)    | Gerenciamento de variáveis de ambiente        |
| [Render](https://render.com/)                   | Hospedagem e deploy da API                    |

## Estrutura do projeto

A organização do projeto seguirá uma separação de responsabilidades, facilitando a manutenção e a evolução da aplicação.

```text
task-management-api/
├── prisma/
│   ├── migrations/
│   └── schema.prisma
├── src/
│   ├── controllers/
│   ├── services/
│   ├── routes/
│   ├── middlewares/
│   ├── schemas/
│   ├── utils/
│   ├── config/
│   └── server.ts
├── tests/
├── .env.example
├── .gitignore
├── .prettierrc
├── eslint.config.js
├── docker-compose.yml
├── Dockerfile
├── package.json
├── tsconfig.json
└── README.md
```

_A estrutura poderá ser ajustada conforme as necessidades da implementação._

## Banco de dados

O PostgreSQL será utilizado para armazenar os dados da aplicação, com o Prisma como ferramenta de mapeamento objeto-relacional (ORM).

O modelo de dados prevê as seguintes entidades:

| Entidade        | Descrição                                     |
| --------------- | --------------------------------------------- |
| `users`         | Usuários, credenciais e níveis de acesso      |
| `teams`         | Equipes cadastradas no sistema                |
| `team_members`  | Relacionamento entre usuários e equipes       |
| `tasks`         | Tarefas, responsáveis, status e prioridades   |
| `tasks_history` | Histórico de alterações de status das tarefas |

Os relacionamentos entre as entidades serão definidos no schema do Prisma, com chaves estrangeiras e restrições de integridade referencial.

## Como executar o projeto

### Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/)
- npm
- [Docker](https://www.docker.com/) e Docker Compose
- [PostgreSQL](https://www.postgresql.org/) (caso não utilize o ambiente disponibilizado pelo Docker)

### 1. Clone o repositório

```bash
git clone https://github.com/SEU_USUARIO/task-management-api.git
```

Acesse a pasta do projeto:

```bash
cd task-management-api
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto, utilizando o `.env.example` como referência.

Exemplo de configuração:

```env
PORT=3333

DATABASE_URL="postgresql://postgres:postgres@localhost:5432/task_management?schema=public"

JWT_SECRET="sua-chave-secreta"
JWT_EXPIRES_IN="1d"
```

Ajuste os valores conforme a configuração do seu ambiente.

**Importante:** não compartilhe o arquivo `.env` nem exponha credenciais ou chaves secretas no repositório.

### 4. Inicie o banco de dados

Caso utilize Docker Compose:

```bash
docker compose up -d
```

### 5. Execute as migrações

Após configurar o banco de dados e a conexão com o PostgreSQL, execute:

```bash
npx prisma migrate dev
```

Gere o Prisma Client:

```bash
npx prisma generate
```

### 6. Execute a aplicação

```bash
npm run dev
```

A API estará disponível em:

```text
http://localhost:3333
```

_Os comandos de execução e os scripts podem ser ajustados conforme a configuração final do projeto._

## Testes

O projeto utilizará Jest para execução de testes automatizados e Supertest para testes de integração com os endpoints HTTP.

A cobertura de testes prevista contempla:

- Cadastro e autenticação de usuários.
- Autorização e controle de acesso por perfil.
- Gerenciamento de equipes e membros.
- Operações de gerenciamento de tarefas.
- Validação de dados e regras de negócio.
- Registro e consulta do histórico de tarefas.

Para executar os testes, será utilizado:

```bash
npm test
```

## Deploy

O deploy da API está previsto para a plataforma [Render](https://render.com/).

**Status:** em preparação.

URL de produção: a ser disponibilizada após a conclusão do deploy.

## Status do desenvolvimento

O projeto está sendo desenvolvido de forma incremental, seguindo os requisitos e o checklist do desafio.

- [ ] Configuração inicial do Node.js com TypeScript e Express.
- [ ] Configuração do ESLint e Prettier.
- [ ] Configuração das variáveis de ambiente.
- [ ] Configuração do PostgreSQL e Prisma.
- [ ] Configuração do Docker e Docker Compose.
- [ ] Definição dos modelos e relacionamentos do banco de dados.
- [ ] Implementação do cadastro e login de usuários.
- [ ] Implementação da autenticação JWT.
- [ ] Implementação dos middlewares de autenticação e autorização.
- [ ] Implementação do gerenciamento de equipes e membros.
- [ ] Implementação do gerenciamento de tarefas.
- [ ] Implementação das regras de acesso por perfil.
- [ ] Implementação do histórico de alterações de status.
- [ ] Validação de dados com Zod.
- [ ] Implementação dos testes automatizados.
- [ ] Configuração do deploy no Render.
- [ ] Documentação dos endpoints.
- [ ] Revisão final dos requisitos.

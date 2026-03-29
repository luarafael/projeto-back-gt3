# API Geração Tech 3.0 — E-commerce Backend

API RESTful para um sistema de e-commerce, desenvolvida como projeto final do programa Geração Tech 3.0. Oferece gerenciamento completo de usuários, categorias e produtos, com autenticação JWT e documentação interativa via Swagger.

## Tecnologias Utilizadas

| Tecnologia     | Versão      | Descrição                                         |
| -------------- | ----------- | ------------------------------------------------- |
| **Node.js**    | 22+         | Ambiente de execução JavaScript                   |
| **Express**    | 5.x         | Framework web para criação da API                 |
| **Sequelize**  | 6.x         | ORM para modelagem e acesso ao banco de dados     |
| **PostgreSQL** | —           | Banco de dados relacional (hospedado no Supabase) |
| **JWT**        | —           | Autenticação via JSON Web Token                   |
| **Swagger**    | OpenAPI 3.0 | Documentação interativa da API                    |
| **bcryptjs**   | 3.x         | Hash seguro de senhas                             |
| **dotenv**     | 17.x        | Gerenciamento de variáveis de ambiente            |

## Pré-requisitos

- [Node.js](https://nodejs.org/) versão 18 ou superior
- [npm](https://www.npmjs.com/) (incluído com o Node.js)
- Uma instância PostgreSQL acessível (ex: [Supabase](https://supabase.com/))

## Instalação

1. Clone o repositório:

```bash
git clone https://github.com/luarafael/projeto-back-gt3.git
cd projeto-back-gt3
```

2. Instale as dependências:

```bash
npm install
```

3. Crie o arquivo `.env` na raiz do projeto com as variáveis de ambiente (veja a seção abaixo).

## Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
PORT=3001

JWT_SECRET=sua-chave-secreta-aqui
JWT_EXPIRES_IN=1d

DB_HOST=seu-host-do-banco
DB_USER=seu-usuario
DB_PASSWORD=sua-senha
DB_NAME=postgres
DB_PORT=5432
DB_DIALECT=postgres
```

| Variável         | Descrição                                                                   |
| ---------------- | --------------------------------------------------------------------------- |
| `PORT`           | Porta em que o servidor será executado                                      |
| `JWT_SECRET`     | Chave secreta para assinar os tokens JWT (use uma string longa e aleatória) |
| `JWT_EXPIRES_IN` | Tempo de expiração do token (ex: `1d`, `12h`, `15m`)                        |
| `DB_HOST`        | Host do banco de dados PostgreSQL                                           |
| `DB_USER`        | Usuário do banco de dados                                                   |
| `DB_PASSWORD`    | Senha do banco de dados                                                     |
| `DB_NAME`        | Nome do banco de dados                                                      |
| `DB_PORT`        | Porta do banco de dados                                                     |
| `DB_DIALECT`     | Dialeto do banco (`postgres`)                                               |

> **Nota:** Se estiver usando Supabase, utilize o host do **Connection Pooler** (ex: `aws-0-sa-east-1.pooler.supabase.com`) para evitar problemas de conexão via IPv6.

## Como Executar

**Modo desenvolvimento** (com hot-reload via Nodemon):

```bash
npm run dev
```

**Modo produção:**

```bash
npm start
```

Após iniciar, o servidor estará disponível em `http://localhost:3001`.

A documentação Swagger estará acessível em: **http://localhost:3001/api-docs**

## Estrutura de Pastas

```
project-root/
├── src/
│   ├── app.js                  # Configuração do Express, middlewares e rotas
│   ├── server.js               # Ponto de entrada — inicia o servidor e sincroniza o banco
│   ├── config/
│   │   └── database.js         # Configuração de conexão com o PostgreSQL (Sequelize)
│   ├── controllers/
│   │   ├── AuthController.js   # Lógica de autenticação (geração de token JWT)
│   │   ├── CategoryController.js # CRUD de categorias
│   │   ├── ProductController.js  # CRUD de produtos (delega ao ProductService)
│   │   └── UserController.js     # CRUD de usuários
│   ├── database/
│   │   └── index.js            # Inicialização do Sequelize e registro dos models
│   ├── middleware/
│   │   └── auth.js             # Middleware de autenticação JWT
│   ├── models/
│   │   ├── Category.js         # Model de categorias
│   │   ├── Product.js          # Model de produtos (com associações)
│   │   ├── ProductImage.js     # Model de imagens de produtos
│   │   ├── ProductOption.js    # Model de opções de produtos (tamanho, cor, etc.)
│   │   └── User.js             # Model de usuários (com hash de senha)
│   ├── routes/
│   │   ├── categoryRoutes.js   # Rotas de categorias (com documentação Swagger)
│   │   ├── productRoutes.js    # Rotas de produtos (com documentação Swagger)
│   │   └── userRoutes.js       # Rotas de usuários e autenticação (com Swagger)
│   └── services/
│       └── ProductService.js   # Regras de negócio de produtos (busca, criação, etc.)
├── .env                        # Variáveis de ambiente (não versionado)
├── .gitignore
├── package.json
└── package-lock.json
```

## Endpoints da API

A API utiliza o prefixo `/v1` em todas as rotas. Rotas protegidas exigem o header `Authorization: Bearer <token>`.

### Autenticação

| Método | Rota                | Descrição                                   | Auth |
| ------ | ------------------- | ------------------------------------------- | ---- |
| POST   | `/v1/usuario/token` | Gera um token JWT a partir de email e senha | Não  |

**Exemplo de requisição:**

```json
POST /v1/usuario/token
{
  "email": "usuario@exemplo.com",
  "password": "senha123"
}
```

**Resposta:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### Usuários

| Método | Rota              | Descrição                | Auth |
| ------ | ----------------- | ------------------------ | ---- |
| GET    | `/v1/usuario/:id` | Busca um usuário pelo ID | Não  |
| POST   | `/v1/usuario`     | Cria um novo usuário     | Não  |
| PUT    | `/v1/usuario/:id` | Atualiza um usuário      | Sim  |
| DELETE | `/v1/usuario/:id` | Remove um usuário        | Sim  |

---

### Categorias

| Método | Rota                     | Descrição                                | Auth |
| ------ | ------------------------ | ---------------------------------------- | ---- |
| GET    | `/v1/categoria/pesquisa` | Busca categorias (paginada, com filtros) | Não  |
| GET    | `/v1/categoria/:id`      | Busca uma categoria pelo ID              | Não  |
| POST   | `/v1/categoria`          | Cria uma nova categoria                  | Sim  |
| PUT    | `/v1/categoria/:id`      | Atualiza uma categoria                   | Sim  |
| DELETE | `/v1/categoria/:id`      | Remove uma categoria                     | Sim  |

**Query params da busca:**

- `limit` — Itens por página (padrão: 12, use -1 para todos)
- `page` — Número da página
- `fields` — Campos retornados (ex: `nome,slug`)
- `use_in_menu` — Filtra categorias exibidas no menu (`true`/`false`)

---

### Produtos

| Método | Rota                   | Descrição                                      | Auth |
| ------ | ---------------------- | ---------------------------------------------- | ---- |
| GET    | `/v1/produto/pesquisa` | Busca avançada de produtos (paginada, filtros) | Não  |
| GET    | `/v1/produto/:id`      | Busca um produto pelo ID (com associações)     | Não  |
| POST   | `/v1/produto`          | Cria um novo produto                           | Sim  |
| PUT    | `/v1/produto/:id`      | Atualiza um produto                            | Sim  |
| DELETE | `/v1/produto/:id`      | Remove um produto                              | Sim  |

**Query params da busca:**

- `limit` — Itens por página (padrão: 12, use -1 para todos)
- `page` — Número da página
- `fields` — Campos retornados (ex: `nome,slug,preco`)
- `match` — Busca por texto no nome e descrição
- `category_ids` — Filtro por categorias (ex: `15,24`)
- `price-range` — Faixa de preço (ex: `100-200`)
- `option[ID]` — Filtro por opções do produto (ex: `option[1]=P,M`)

## Scripts Disponíveis

| Comando       | Descrição                                  |
| ------------- | ------------------------------------------ |
| `npm start`   | Inicia o servidor em modo produção         |
| `npm run dev` | Inicia o servidor com Nodemon (hot-reload) |

## Licença

ISC

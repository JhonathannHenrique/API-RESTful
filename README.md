# API RESTful de pedidos

API em Node.js e Express para gerenciar usuários, categorias, produtos e pedidos, com MySQL via Sequelize e autenticação por JWT.

## Sobre

Projeto desenvolvido como trabalho final da disciplina de Desenvolvimento Backend. A ideia é reproduzir a base de um backend de loja: cadastro de usuários com senha criptografada, login que devolve um token JWT e CRUD de categorias, produtos, pedidos e itens de pedido.

O código segue uma separação em camadas:

- **routes**: define os caminhos HTTP de cada recurso;
- **API**: lê a requisição, chama o controller e devolve o status HTTP;
- **controllers**: valida os dados obrigatórios e conversa com o banco;
- **models**: define as tabelas no Sequelize.

As tabelas são criadas automaticamente na subida do servidor com `sequelize.sync()`.

## Funcionalidades

- Cadastro de usuário com hash de senha (`bcrypt`, 10 salt rounds).
- Login que confere a senha com `bcrypt.compare` e devolve um token JWT.
- Middleware que exige o cabeçalho `Authorization: Bearer <token>` em todas as rotas, exceto `/`, `POST /login` e `POST /users`.
- CRUD de categorias, produtos, pedidos e itens de pedido.
- Validação de campos obrigatórios com mensagens de erro em português.
- Pipeline de segurança no GitHub Actions com o [Horusec](https://github.com/ZupIT/horusec), executado a cada push.

## Endpoints

Todas as rotas aceitam e devolvem JSON. Erros de validação ou de token voltam com status `400` e o corpo `{ "error": "mensagem" }`.

### Públicas

| Método | Rota | O que faz | Corpo |
| --- | --- | --- | --- |
| GET | `/` | Verifica se a aplicação está no ar | — |
| POST | `/users` | Cadastra um usuário (senha salva com hash) | `nome`, `email`, `senha` |
| POST | `/login` | Autentica e devolve `{ token }` | `email`, `senha` |

### Protegidas (exigem `Authorization: Bearer <token>`)

| Método | Rota | O que faz | Corpo |
| --- | --- | --- | --- |
| GET | `/users` | Lista os usuários | — |
| PUT | `/users/:id` | Atualiza um usuário (gera novo hash da senha) | `nome`, `email`, `senha` |
| DELETE | `/users/:id` | Remove um usuário | — |
| POST | `/categorys` | Cria uma categoria | `name` |
| GET | `/categorys` | Lista as categorias | — |
| PUT | `/categorys/:id` | Atualiza uma categoria | `name` |
| DELETE | `/categorys/:id` | Remove uma categoria | — |
| POST | `/products` | Cria um produto | `name`, `price`, `idCategory` |
| GET | `/products` | Lista os produtos | — |
| PUT | `/products/:id` | Atualiza um produto | `name`, `price`, `idCategory` |
| DELETE | `/products/:id` | Remove um produto | — |
| POST | `/orders` | Cria um pedido para um usuário | `idUser` |
| GET | `/orders` | Lista os pedidos | — |
| PUT | `/orders/:id` | Troca o usuário de um pedido | `idUser` |
| DELETE | `/orders/:id` | Remove um pedido | — |
| POST | `/orderItem` | Adiciona um produto a um pedido | `idOrder`, `idProduct` |
| GET | `/orders/:id/items` | Lista os itens de pedido (hoje devolve todos, sem filtrar pelo `id`) | — |
| PUT | `/orderItem/:id` | Altera um item de pedido | `idOrder`, `idProduct` |
| DELETE | `/orderItem/:id` | Remove um item de pedido | — |

Status de sucesso: `201` na criação, `200` em listagem e atualização, `204` na exclusão.

### Exemplo de uso

```bash
# 1. Cadastrar
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"nome":"Maria","email":"maria@exemplo.com","senha":"minha-senha"}'

# 2. Fazer login e copiar o token
curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"maria@exemplo.com","senha":"minha-senha"}'

# 3. Usar o token nas rotas protegidas
curl http://localhost:3000/products -H "Authorization: Bearer <token>"
```

## Modelo de dados

| Tabela | Campos |
| --- | --- |
| `users` | `id`, `nome`, `email`, `senha` |
| `categorys` | `id`, `name` |
| `products` | `id`, `name`, `price`, `idCategory` |
| `orders` | `id`, `idUser`, `idOrdemItem` |
| `order_items` | `id`, `idOrder` (FK para `orders`), `idProduct` (FK para `products`) |

`order_items` é a tabela intermediária que liga pedidos e produtos (N:N), declarada com `belongsTo` para `Order` e `Product`. O Sequelize também adiciona `createdAt` e `updatedAt` em todas as tabelas.

## Tecnologias

| Tecnologia | Uso no projeto |
| --- | --- |
| Node.js | Ambiente de execução |
| Express 5 | Servidor HTTP e rotas |
| Sequelize 6 | ORM e criação das tabelas |
| MySQL (`mysql2`) | Banco de dados |
| bcrypt | Hash de senhas |
| jsonwebtoken | Geração e validação do token JWT |
| GitHub Actions + Horusec | Análise de segurança a cada push |

## Como rodar

Pré-requisitos: Node.js e um servidor MySQL local (por exemplo, o do XAMPP).

1. Crie no MySQL o banco usado pela aplicação (o nome, o usuário e a senha ficam em `src/config/database.js`; ajuste se o seu ambiente for diferente):

   ```sql
   CREATE DATABASE bd_restfull;
   ```

2. Instale as dependências e suba o servidor. O `package.json` com as dependências da API fica dentro de `src/`:

   ```bash
   cd src
   npm install
   node server.js
   ```

3. A API sobe em `http://localhost:3000` e cria as tabelas na primeira execução.

A chave do JWT vem da variável `JWT_SECRET`: copie `src/.env.example` para `src/.env` e preencha antes de subir a API. A conexão com o banco ainda está em `src/config/database.js` (veja "Próximos passos").

## Estrutura de pastas

```
.
├── .github/workflows/main.yml   # Análise de segurança com Horusec
├── package.json                 # Manifesto da raiz (só cors)
└── src/
    ├── API/                     # Camada HTTP: lê a requisição e devolve a resposta
    ├── config/database.js       # Conexão Sequelize + MySQL
    ├── controllers/             # Validação e regras de cada recurso
    ├── docs/swagger.yml         # Rascunho de especificação OpenAPI (usuários, produtos, categorias)
    ├── models/                  # Tabelas do Sequelize
    ├── routes/                  # Rotas agrupadas por recurso
    ├── package.json             # Dependências da API
    └── server.js                # Ponto de entrada
```

## Próximos passos

Melhorias que ainda não estão no código:

- Ler também os dados do banco de variáveis de ambiente.
- Fazer `GET /orders/:id/items` filtrar os itens pelo pedido.
- Aguardar (`await`) o `save()` e o `destroy()` nos controllers antes de responder.
- Servir a documentação Swagger (`swagger-ui-express`) e completar a especificação de pedidos.
- Remover dependências instaladas que não são usadas (`mongoose`, `pg`, `pg-hstore`, `dotenv`, `cors`) e adicionar testes automatizados.

## Autor

**Jhonathan Henrique**

- Site: [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br)
- LinkedIn: [linkedin.com/in/jhonathannhenrique](https://www.linkedin.com/in/jhonathannhenrique/)

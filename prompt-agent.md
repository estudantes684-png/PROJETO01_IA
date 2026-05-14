# Objetivo da feature/API/sistema

Construir uma API REST para gerenciamento de tarefas (To-Do API) com autenticação JWT, organização por usuários e persistência em banco de dados.

A API deve permitir:

* cadastro e login de usuários;
* criação, listagem, atualização e remoção de tarefas;
* marcação de tarefas como concluídas;
* filtragem por status;
* validação de dados e tratamento de erros.

Requisitos técnicos:

* Node.js + TypeScript;
* arquitetura organizada por camadas;
* autenticação via JWT;
* testes automatizados;
* suporte a Docker;
* logs básicos e variáveis de ambiente.

---

# Estrutura atual do projeto / arquivos existentes

Projeto ainda não iniciado.

Estrutura inicial sugerida:

src/
├── app.ts
├── server.ts
├── routes/
├── controllers/
├── services/
├── repositories/
├── middlewares/
├── schemas/
├── utils/
├── config/
├── types/
└── tests/

Arquivos principais esperados:

* package.json
* tsconfig.json
* .env
* .env.example
* Dockerfile
* docker-compose.yml
* eslint.config.js
* prettier.config.js

---

# Regras importantes de negócio

* Cada usuário só pode acessar as próprias tarefas.
* JWT obrigatório nas rotas privadas.
* Senhas devem ser armazenadas com hash seguro (bcrypt/argon2).
* Títulos de tarefas são obrigatórios.
* Não permitir tarefas vazias.
* Retornar mensagens de erro padronizadas.
* Soft delete não será usado inicialmente.
* API deve seguir padrão REST.
* Datas devem usar UTC.
* Rate limit recomendado para autenticação.
* Logs não podem expor senha/token.

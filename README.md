# Site Prints Jogos

Site para publicar e navegar por prints de jogos. Qualquer pessoa vê a galeria; quem cria conta e faz login envia as próprias imagens. O repositório tem as duas partes do projeto: o site em React (`frontend/`) e a API em Spring Boot com JWT e Amazon S3 (`backend/`).

Demonstração estática no GitHub Pages: https://daniel-macedo-dev.github.io/Site-Prints-Jogos/. Ela publica só o frontend: sem a API, a galeria mostra os dados de exemplo de `frontend/src/mockData.js`.

## O que o projeto faz

- Galeria pública com busca por texto e filtros por jogo e por usuário, com ordenação por mais recente, mais antigo ou alfabética.
- Visualização ampliada da imagem, com navegação pelo teclado (setas e Esc) e contador de posição.
- Cadastro e login com JWT. O token fica no `localStorage`.
- Upload autenticado com pré-visualização, barra de progresso e validação no cliente (tipo de imagem e limite de 10 MB).
- A galeria recarrega sozinha depois de um upload. Se a API não responde, ela usa os dados de exemplo.
- A API grava os dados no MySQL, envia as imagens para o S3 e guarda as senhas com BCrypt.

Rotas do site: `/` (upload, se logado, e galeria) e `/auth` (login e cadastro; redireciona para `/` se já houver sessão).

## Estrutura

```
frontend/             app React + Vite (package.json, src/)
backend/              API Spring Boot (pom.xml, src/, Dockerfile, docs/)
.github/workflows/    um workflow para cada lado
```

## Stack

- **Frontend:** React 19, Vite 7, React Router 6, Axios, CSS próprio (sem framework de UI), ESLint e `gh-pages` para o deploy.
- **Backend:** Java 21, Spring Boot 3.5 (Web, Data JPA, Security, Validation), MySQL (H2 nos testes), AWS SDK v2 para S3, jjwt 0.11.5, Lombok e Maven (wrapper incluído).

## Como rodar

Requisitos: Node.js com npm, JDK 21, um MySQL acessível e, para o upload, credenciais AWS válidas para o bucket (o SDK usa a cadeia padrão, por exemplo `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY`).

Terminal 1, a API em `http://localhost:8080`:

```bash
cd backend
export DB_PASSWORD=...        # obrigatório
export JWT_SECRET=...         # obrigatório: string aleatória longa, com 32+ caracteres
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

Terminal 2, o site em `http://localhost:5173`:

```bash
cd frontend
npm install
npm run dev
```

## Variáveis de ambiente

| Variável | Lado | Padrão | Uso |
| --- | --- | --- | --- |
| `DB_URL` | backend | `jdbc:mysql://localhost:3306/upload_db?...` | URL do banco |
| `DB_USERNAME` | backend | `upload_user` | usuário do banco |
| `DB_PASSWORD` | backend | sem padrão | senha do banco |
| `JWT_SECRET` | backend | sem padrão | chave de assinatura do JWT (32+ caracteres) |
| `JWT_EXPIRATION_MS` | backend | `86400000` (24 h) | validade do token |
| `S3_BUCKET_NAME` | backend | `prints-jogos` | bucket de destino |
| `S3_REGION` | backend | `sa-east-1` | região do S3 |
| `VITE_API_URL` | frontend, em tempo de build | `http://localhost:8080` | URL da API |

O schema é criado e atualizado pelo Hibernate (`ddl-auto=update`). O limite de upload é 10 MB por arquivo e por requisição. Há exemplos em `backend/.env.example` e `frontend/.env.example` (a API lê variáveis de ambiente; ela não carrega o arquivo `.env` sozinha).

## Endpoints

Rotas públicas: `/auth/**`, `GET /prints` e `GET /prints/**`. As demais exigem `Authorization: Bearer <token>`.

| Grupo | Rotas |
| --- | --- |
| Auth | `POST /auth/signup`, `POST /auth/login` (devolve o JWT), `GET /auth/teste-token` |
| Upload | `POST /api/upload` (`file`): envia um arquivo ao S3 e devolve a URL |
| Prints | `POST /prints/upload` (`file`, `game`, `description`), `GET /prints`, `GET /prints/{id}`, `GET /prints/user/{userId}`, `PUT /prints/{id}`, `PATCH /prints/{id}/description`, `DELETE /prints/{id}`, `DELETE /prints/all` |
| Usuários | `POST /user`, `GET /user`, `GET /user/{id}`, `PATCH /user/{id}`, `DELETE /user/{id}` |

O contrato completo está em [`backend/docs/api-contract.md`](backend/docs/api-contract.md).

CORS libera apenas `http://localhost:5173` e `http://127.0.0.1:5173`. Para outro frontend, ajuste `SecurityConfig`. O acesso à URL de um arquivo no S3 depende da política do bucket.

## Testes

```bash
cd backend
./mvnw test          # H2 em memória; sem MySQL e sem AWS

cd frontend
npm run lint
npm run build
```

O frontend não tem testes automatizados.

## CI

`.github/workflows/frontend.yml` (lint e build) e `.github/workflows/backend.yml` (`./mvnw test`) rodam em push e pull request para `main`, cada um só quando a sua pasta (ou o próprio workflow) muda.

## Deploy

O GitHub Pages serve a branch `gh-pages`. Para publicar uma nova versão do site:

```bash
cd frontend
npm run deploy       # gera o build e publica dist/ na branch gh-pages
```

Num deploy com a API no ar, defina `VITE_API_URL` com a URL pública dela antes do build e libere a origem do site no CORS do backend.

O `backend/Dockerfile` hoje não compila: a imagem base `openjdk:21-jdk` não existe mais no Docker Hub.

## Licença

MIT. Veja [LICENSE](LICENSE).

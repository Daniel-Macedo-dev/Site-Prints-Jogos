# Site Prints Jogos

Frontend em React e Vite para publicar e navegar por prints de jogos. Qualquer pessoa vê a galeria; quem cria conta e faz login envia as próprias imagens. O backend é a [upload-api](https://github.com/Daniel-Macedo-dev/upload-api) (Spring Boot, JWT, Amazon S3).

Demonstração estática no GitHub Pages: https://daniel-macedo-dev.github.io/Site-Prints-Jogos/. Lá a API não está acessível, então a galeria mostra os dados de exemplo de `src/mockData.js`.

## O que o app faz

- Galeria pública com busca por texto e filtros por jogo e por usuário, com ordenação por mais recente, mais antigo ou alfabética.
- Visualização ampliada da imagem, com navegação pelo teclado (setas e Esc) e contador de posição.
- Cadastro e login com JWT. O token fica no `localStorage`.
- Upload autenticado com pré-visualização, barra de progresso e validação no cliente (tipo de imagem e limite de 10 MB).
- A galeria recarrega sozinha depois de um upload.
- Se a API não responde, a galeria cai nos dados de `mockData.js`.

## Stack

React 19, Vite 7, React Router 6, Axios, CSS próprio (sem framework de UI), ESLint e `gh-pages` para o deploy.

## Estrutura

O app fica na pasta `Site-Prints-Jogos/`; os comandos abaixo partem dela.

```
Site-Prints-Jogos/
├── .env.example
├── package.json
├── vite.config.js
└── src/
    ├── api.js            # URL base da API e tradução de erros HTTP
    ├── App.jsx           # layout, rotas e estado de login
    ├── main.jsx
    ├── mockData.js       # dados usados quando a API não responde
    ├── components/       # Navbar, Footer, Gallery, Upload, Login, Signup
    ├── pages/            # HomePage, AuthPage
    └── styles/main.css
```

Rotas: `/` (upload, se logado, e galeria) e `/auth` (login e cadastro; redireciona para `/` se já houver sessão).

## Como rodar

Requisitos: Node.js e npm. Para o fluxo completo, a upload-api precisa estar rodando em `http://localhost:8080`.

```bash
cd Site-Prints-Jogos
cp .env.example .env.local     # opcional; VITE_API_URL padrão: http://localhost:8080
npm install
npm run dev                    # http://localhost:5173
```

| Script | Função |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento do Vite |
| `npm run build` | Build de produção em `dist/` |
| `npm run preview` | Serve o build localmente |
| `npm run lint` | ESLint |
| `npm run deploy` | Gera o build e publica `dist/` na branch `gh-pages` |

Num deploy real, defina `VITE_API_URL` com a URL pública da API e libere a origem do frontend no CORS do backend.

## Endpoints da API usados

| Método | Rota | Autenticação |
| --- | --- | --- |
| `POST` | `/auth/signup` | não |
| `POST` | `/auth/login` | não |
| `GET` | `/prints` | opcional |
| `POST` | `/prints/upload` | Bearer token |

## Licença

MIT. Veja [LICENSE](LICENSE).

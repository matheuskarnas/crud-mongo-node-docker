# Atividade 1 — Docker (Mongo) + Node Local com CRUD

## Estrutura
```
atv1/
├── models/
│   └── Item.js          # Schema Mongoose
├── routes/
│   └── items.js         # Rotas CRUD
├── public/
│   └── index.html       # Frontend
├── server.js            # Servidor Express
├── package.json
└── README.md
```

## Passo a Passo

### 1. Sobe o MongoDB no Docker
```bash
docker run -d \
  --name mongo-crud \
  -p 27017:27017 \
  mongo:latest
```

### 2. Instala dependências e roda o Node local
```bash
npm install
npm run dev     # com nodemon (recomendado)
# ou
npm start       # sem hot reload
```

### 3. Acessa no navegador
```
http://localhost:3000
```

## Endpoints da API

| Método | Rota              | Descrição          |
|--------|-------------------|--------------------|
| GET    | /api/items        | Lista todos        |
| GET    | /api/items/:id    | Busca por ID       |
| POST   | /api/items        | Cria novo item     |
| PUT    | /api/items/:id    | Atualiza item      |
| DELETE | /api/items/:id    | Remove item        |

## Exemplo de body (POST/PUT)
```json
{
  "nome": "Notebook Dell",
  "descricao": "Modelo XPS 15",
  "quantidade": 3
}
```

## Parar o container
```bash
docker stop mongo-crud
docker rm mongo-crud
```

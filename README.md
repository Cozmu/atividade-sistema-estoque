# ALUNOS RESPONSAVEIS:

## - JORGE WELLINGTON - 04212774

## - JOAO PEDRO - 04209019

# API de Estoque

API publicada no Render: **https://atividade-sistema-estoque.onrender.com**

O banco é um MySQL hospedado no Aiven. O plano gratuito do Render coloca o serviço para dormir quando fica parado, então a primeira requisição pode levar de 30 a 50 segundos.

A lista completa de rotas, bodies e regras está em [ROTAS.md](ROTAS.md).

## Testando as rotas

Rotas `GET` podem ser abertas direto no navegador, por exemplo:

- https://atividade-sistema-estoque.onrender.com/categorias
- https://atividade-sistema-estoque.onrender.com/produtos
- https://atividade-sistema-estoque.onrender.com/produtos/estoque-baixo

Para `POST`, `PUT`, `PATCH` e `DELETE` o navegador não serve: use um cliente HTTP como Postman, Insomnia, Thunder Client (extensão do VS Code) ou `curl`. Envie o body em JSON com o header `Content-Type: application/json`.

### Exemplos com curl

```bash
API=https://atividade-sistema-estoque.onrender.com

curl -X POST $API/categorias \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Bebidas","descricao":"Sucos e refrigerantes"}'

curl -X PUT $API/categorias/1 \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Limpeza","descricao":"Produtos de limpeza e higiene pessoal"}'

curl -X PATCH $API/produtos/1/ativo \
  -H 'Content-Type: application/json' \
  -d '{"ativo":false}'

curl -X POST $API/movimentacoes \
  -H 'Content-Type: application/json' \
  -d '{"produtoId":8,"tipo":"ENTRADA","quantidade":5,"motivo":"Compra do mês"}'

curl -X DELETE $API/categorias/ID_DA_CATEGORIA
```

No `DELETE`, troque `ID_DA_CATEGORIA` pelo `id` de uma categoria sem produtos vinculados, como a criada no primeiro exemplo. Categorias com produtos respondem `409`.

### No Postman ou Insomnia

1. Crie uma requisição e escolha o método (`POST`, `PUT`, `PATCH` ou `DELETE`).
2. Coloque a URL, por exemplo `https://atividade-sistema-estoque.onrender.com/categorias`.
3. Na aba **Body**, escolha **raw** e **JSON** e cole o corpo da requisição.
4. Envie. Criação responde `201`, edição `200` e remoção `204`.

## Rodando localmente

Crie um `.env` na raiz com as variáveis listadas abaixo e rode:

```bash
npm install
npm run db:up          # sobe o MySQL no Docker
npm run db:migrate
npm run db:seed
npm run dev
```

Variáveis: `APP_PORT`, `CORS_ORIGIN`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_ROOT_PASSWORD` (só para o Docker) e `DB_SSL` (`true` para bancos que exigem SSL, como o Aiven).

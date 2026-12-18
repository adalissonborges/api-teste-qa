# API de Teste — QA

![Testes](https://github.com/adalissonborges/api-teste-qa/actions/workflows/testes.yml/badge.svg)

API REST simples de usuários, feita para estudar e praticar testes de API.
Python puro, sem dependências: não precisa instalar nada.

## Como rodar

```bash
python3 api.py
# API em http://localhost:8000
```

## Endpoints

| Método | Rota            | Descrição                                  | Status |
|--------|-----------------|--------------------------------------------|--------|
| GET    | `/health`       | Status da API                              | 200    |
| GET    | `/usuarios`     | Lista todos os usuários                    | 200    |
| GET    | `/usuarios/{id}`| Busca um usuário (404 se não existir)      | 200    |
| POST   | `/usuarios`     | Cria `{"nome": "...", "email": "..."}`    | 201    |
| PUT    | `/usuarios/{id}`| Atualiza nome e/ou email                   | 200    |
| DELETE | `/usuarios/{id}`| Remove o usuário                           | 204    |

Erros: `400` quando falta `nome` ou `email` no POST; `404` para usuário ou rota inexistente.

## Exemplos com curl

```bash
curl localhost:8000/health
curl localhost:8000/usuarios
curl -X POST localhost:8000/usuarios -H "Content-Type: application/json" \
  -d '{"nome": "Teste", "email": "teste@exemplo.com"}'
curl -X DELETE localhost:8000/usuarios/3
```

## Testes automatizados

Com a API rodando, em outro terminal:

```bash
python3 test_api.py
# ou, se tiver pytest:
python3 -m pytest test_api.py -v
```

São 6 testes: health, listagem, criar + buscar, erro 400, erro 404 e atualizar + deletar.

## Ideias para praticar

- Testar os mesmos cenários no Postman/Insomnia e exportar a coleção
- Adicionar validação de formato de email e testar o 400
- Adicionar autenticação por token e testar o 401
- Adicionar paginação em `GET /usuarios?pagina=1&limite=10`

## Postman / Insomnia

Importe `api-teste-qa.postman_collection.json`: já vem com as 7 requisições
(health, listar, buscar, criar, criar sem email → 400, atualizar e deletar)
e a variável `baseUrl` apontando para `http://localhost:8000`.

## Roteiro de estudos

Veja `EXERCICIOS.md`: 11 exercícios em 3 níveis, de explorar no Postman
a evoluir a API (validação de email, paginação, autenticação) testando cada passo.

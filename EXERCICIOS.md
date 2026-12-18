# Exercícios de prática — API de Teste

Roteiro curto para estudar testando, do básico ao que um QA mostra em portfólio.
Suba a API (`python3 api.py`) e use a coleção do Postman ou os testes em `test_api.py`.

## Nível 1 — explorar (Postman/Insomnia)

1. Importe `api-teste-qa.postman_collection.json` e rode cada requisição.
   Anote método, rota, status e corpo de cada resposta.
2. Busque o usuário `9999`. O que a API responde? Faz sentido?
3. Crie um usuário sem `email` e outro sem `nome`. Compare os erros.
4. Delete um usuário e busque o mesmo id em seguida. O que muda?

## Nível 2 — automatizar

5. Rode `python3 test_api.py` e leia cada teste: o que ele monta, o que ele afirma.
6. Escreva um teste novo: criar usuário com email repetido. O que a API faz hoje?
   (Spoiler: ela aceita. Isso é um bug ou uma decisão? Anote sua conclusão.)
7. Escreva um teste para `PUT` em usuário inexistente (esperado: 404).
8. Quebre um teste de propósito (troque um status esperado) e veja a falha.
   Saber ler a falha é metade do trabalho.

## Nível 3 — evoluir a API e testar

9. Adicione validação de formato de email no `POST` (sem `@` → 400) e um teste para isso.
10. Adicione paginação em `GET /usuarios?pagina=1&limite=10` e testes de página vazia.
11. Adicione autenticação por token (`Authorization: Bearer ...`) nas rotas de escrita
    e testes para 401 sem token e com token errado.

## Para o portfólio

- Cada exercício feito vira um commit com mensagem clara (`test: cobre PUT inexistente`).
- No README, registre o que você aprendeu em cada nível — recrutador lê isso.

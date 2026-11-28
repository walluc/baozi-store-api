# Baozi Store – API REST

Trabalho da disciplina **Desenvolvimento Web Back-End** – UNINTER
Aluno: Wallace Lucas Almeida

API REST em **Java + Spring Boot + Spring Data JPA + MySQL** para controlar clientes, produtos e pedidos da Baozi Store.

O código-fonte está na pasta **[baozi-store-api](baozi-store-api)**, organizado no padrão MVC do Spring:

- `model` – entidades JPA (Cliente, Produto, Pedido)
- `repository` – interfaces Spring Data JPA
- `controller` – endpoints REST (POST, GET, GET /{id}, DELETE /{id})

Como executar, lista de endpoints e exemplos de JSON: veja o [README do projeto](baozi-store-api/README.md).

A coleção do Postman usada nos testes está em `baozi-store-api/BaoziStore.postman_collection.json`.

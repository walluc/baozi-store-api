# Baozi Store – API REST

Trabalho da disciplina **Desenvolvimento Web Back-End** (Profa. Luciane Kanashiro).
API REST simples para controlar **clientes**, **produtos** e **pedidos** da Baozi Store, uma loja de pão chinês.

## Tecnologias

- Java 17+
- Spring Boot 4.1 (Spring Web MVC + Spring Data JPA / Hibernate)
- MySQL (banco principal) — H2 em memória como alternativa
- Postman para os testes

## Estrutura (padrão MVC do Spring)

```
src/main/java/br/com/baozistore
├── BaoziStoreApplication.java      # classe principal
├── model/                          # entidades JPA
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
├── repository/                     # interfaces Spring Data JPA
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/                     # endpoints REST (JSON)
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

## Como executar

### Opção 1 – MySQL (padrão)

1. Tenha o MySQL rodando em `localhost:3306`.
2. Ajuste usuário e senha em `src/main/resources/application.properties`
   (`spring.datasource.username` / `spring.datasource.password`).
3. Rode a classe `BaoziStoreApplication` pela IDE, ou `mvn spring-boot:run`.

O banco `baozi_store` e as tabelas `cliente`, `produto` e `pedido` são criados automaticamente.

### Opção 2 – H2 em memória (sem instalar banco)

Ative o perfil `h2`:

- IntelliJ: *Run > Edit Configurations > Active profiles* = `h2`
- Terminal: `mvn spring-boot:run -Dspring-boot.run.profiles=h2`

Os dados somem quando a aplicação é parada.

A API sobe em **http://localhost:8080**.

## Entidades

| Entidade | Campo | Tipo | Observação |
|---|---|---|---|
| Cliente | `id` | Long | Chave primária, gerada automaticamente |
| | `nome` | String | Nome do cliente |
| | `clienteDesde` | LocalDate | Data de cadastro (se omitida, usa a data de hoje) |
| Produto | `id` | Long | Chave primária, gerada automaticamente |
| | `nome` | String | Nome do produto |
| | `preco` | BigDecimal | Valor unitário (2 casas decimais) |
| | `estoque` | Boolean | Disponível em estoque |
| Pedido | `id` | Long | Chave primária, gerada automaticamente |
| | `clienteId` | Long | Referência ao Cliente |
| | `produtoId` | Long | Referência ao Produto |
| | `quantidade` | Integer | Quantidade comprada (maior que zero) |

## Endpoints

| Método | Rota | Descrição | Respostas |
|---|---|---|---|
| POST | `/clientes` | Cria um cliente | 201 |
| GET | `/clientes` | Lista todos os clientes | 200 |
| GET | `/clientes/{id}` | Consulta um cliente | 200, 404 |
| DELETE | `/clientes/{id}` | Remove um cliente | 204, 404, 409 |
| POST | `/produtos` | Cria um produto | 201 |
| GET | `/produtos` | Lista todos os produtos | 200 |
| GET | `/produtos/{id}` | Consulta um produto | 200, 404 |
| DELETE | `/produtos/{id}` | Remove um produto | 204, 404, 409 |
| POST | `/pedidos` | Registra um pedido | 201, 400 |
| GET | `/pedidos` | Lista todos os pedidos | 200 |
| GET | `/pedidos/{id}` | Consulta um pedido | 200, 404 |
| DELETE | `/pedidos/{id}` | Remove um pedido | 204, 404 |

- **400**: ao registrar um pedido com cliente/produto inexistente ou quantidade inválida.
- **409**: ao tentar excluir um cliente ou produto que ainda tem pedidos (exclua o pedido antes).

## Exemplos de JSON (estudo de caso)

`POST /clientes`
```json
{ "nome": "Wallace1565534", "clienteDesde": "2026-11-28" }
```

`POST /produtos`
```json
{ "nome": "Baozi de Carne de Porco", "preco": 8.50, "estoque": true }
```

`POST /pedidos`
```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 4 }
```

## Testes no Postman

Importe o arquivo `BaoziStore.postman_collection.json` (Postman > *Import*).
As requisições já estão na ordem dos testes: cadastros → listagens → consultas por ID → exclusões.

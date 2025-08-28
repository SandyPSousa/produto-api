            # API de Gerenciamento de Produtos

Um projeto para praticar a criação de uma API com Spring Boot. Ele permite cadastrar, consultar, atualizar e deletar produtos.

## O que foi usado
* Java 17
* Spring Boot
* Maven
* Banco de Dados H2 (que roda em memória, sem precisar instalar nada)

## Como rodar o projeto

Primeiro, você precisa ter o Java 17 instalado na sua máquina.

1.  Baixe ou clone este repositório.
2.  Abra um terminal na pasta do projeto.
3.  Execute o comando: `mvn spring-boot:run`

A API estará rodando no endereço `http://localhost:8080`.

## Como usar a API

O endereço base para as requisições é `http://localhost:8080/api/produtos`.

* **POST /api/produtos**
    * Cria um novo produto.

* **GET /api/produtos**
    * Lista todos os produtos.

* **GET /api/produtos/{id}**
    * Busca um produto pelo seu ID.

* **PUT /api/produtos/{id}**
    * Atualiza um produto.

* **DELETE /api/produtos/{id}**
    * Deleta um produto.
# Projeto Baozi Store - API REST

Repositório destinado ao trabalho prático da disciplina de Desenvolvimento Web Back-End (UNINTER).

A aplicação consiste em um sistema de gerenciamento de pedidos para uma loja de pães artesanais.

---

## Visão Geral

A API foi desenvolvida em Java utilizando o framework Spring Boot, seguindo o padrão de arquitetura MVC (Model-View-Controller).

O sistema permite:

- Cadastro de clientes
- Cadastro de produtos
- Registro de pedidos vinculando clientes e produtos
- Exclusão de registros utilizando o método DELETE

---

## Especificações Técnicas

- Linguagem: Java 17
- Framework: Spring Boot 3.x
- Persistência: Spring Data JPA
- Banco de Dados: H2 Database
- Gerenciador de Dependências: Maven

---

## Estrutura de Endpoints

A aplicação disponibiliza os seguintes recursos para manipulação via Postman ou Insomnia:

### Clientes
- Cadastro de clientes
- Listagem de clientes
- Informações contendo Nome e RU para fins avaliativos

### Produtos
- Cadastro de produtos
- Controle de preços e itens do cardápio

### Pedidos
- Registro de pedidos integrando clientes e produtos

### Exclusão
- Remoção de registros utilizando o método DELETE

---

## Instruções de Execução

1. Importar o projeto em uma IDE compatível:
   - Eclipse
   - IntelliJ IDEA

2. Aguardar o download automático das dependências Maven

3. Executar a classe principal do projeto

A aplicação será iniciada na porta padrão:

```txt
http://localhost:8080

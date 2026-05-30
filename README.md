# Database Access with JDBC

In this module, I studied how to access relational databases in Java using JDBC (Java Database Connectivity).

The goal was to understand how Java applications communicate directly with databases and how to organize data access code using the DAO pattern.

## Topics Covered
- JDBC (Java Database Connectivity)
- MySQL integration
- Database connection management
- Properties file configuration
- Custom exceptions
- Statement
- PreparedStatement
- ResultSet
- INSERT operations
- UPDATE operations
- DELETE operations
- Transactions
- Commit and Rollback
- DAO (Data Access Object) Pattern
- Factory Pattern
- Entity classes
- Data persistence

## Key Concepts
- JDBC is the standard Java API for database access.
- Database connections can be centralized through helper classes.
- PreparedStatement helps prevent SQL injection and improves query handling.
- ResultSet is used to navigate query results.
- Transactions guarantee data consistency through commit and rollback operations.
- DAO separates business logic from data access logic.
- Factory classes simplify object creation and dependency management.

## Exercises
The exercises focused on implementing database operations using JDBC and MySQL.

Some examples included:

- Connecting a Java application to a MySQL database
- Reading data using SQL queries
- Inserting records into database tables
- Updating existing records
- Deleting records
- Handling integrity exceptions
- Working with transactions using commit and rollback
- Implementing the DAO pattern manually
- Creating DAO interfaces and JDBC implementations

One of the most interesting parts of the module was implementing the DAO pattern, separating data access responsibilities from the rest of the application.

These exercises helped reinforce how Java applications interact with relational databases in real-world scenarios.

---

## 📌 Resumo (Português)

Neste módulo estudei acesso a banco de dados com JDBC, aprendendo como aplicações Java se conectam diretamente a bancos relacionais como o MySQL.

Aprendi a realizar operações de consulta, inserção, atualização e remoção de dados utilizando classes como Statement, PreparedStatement e ResultSet.

Também estudei transações com commit e rollback, além da criação de exceções personalizadas para tratamento de erros relacionados ao banco de dados.

A parte mais interessante foi a implementação manual do padrão DAO (Data Access Object), que ajuda a organizar melhor o código separando as responsabilidades de acesso aos dados.

Os exercícios permitiram colocar em prática a comunicação entre Java e banco de dados, aproximando bastante do que é utilizado em aplicações reais.

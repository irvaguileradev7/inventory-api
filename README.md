# Inventory Management API

A robust RESTful API built with **Spring Boot**, **Spring Security (JWT)**, **Hibernate/JPA**, and **PostgreSQL** designed for secure inventory and product management.

---

## Features

* **User Authentication & Authorization**: Secure registration and login leveraging JSON Web Tokens (JWT) and Spring Security.
* **Role-Based Access Control**: Support for roles such as `USER` and `ADMIN`.
* **Database Integration**: Dynamic schema creation and entity mapping using Hibernate ORM connected to PostgreSQL.
* **RESTful Architecture**: Clean endpoints for managing inventory data efficiently.

---

## Tech Stack

* **Java**: 17
* **Framework**: Spring Boot 4 (Spring Web, Spring Data JPA, Spring Security)
* **Database**: PostgreSQL
* **Build Tool**: Maven

---

## Getting Started

### Prerequisites

* Java Development Kit (JDK 17 or higher) installed.
* PostgreSQL running locally or on a remote server.

### Database Setup

Connect to your PostgreSQL server and execute the following SQL commands to set up the database and user:

```sql
CREATE DATABASE inventario_db;
CREATE USER inventario_user WITH ENCRYPTED PASSWORD '12345678';
GRANT ALL PRIVILEGES ON DATABASE inventario_db TO inventario_user;

\c inventario_db
GRANT USAGE, CREATE ON SCHEMA public TO inventario_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO inventario_user;

```

### Configuration

Verify or update your `src/main/resources/application.properties` file:

```properties
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/inventario_db?currentSchema=public
spring.datasource.username=inventario_user
spring.datasource.password=12345678
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

application.security.jwt.secret-key=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
application.security.jwt.expiration=86400000

```

### Running the Application

Using Maven wrapper:

```bash
./mvnw spring-boot:run

```

The application will start on port `8080`.

---

---

# API de Gestion de Inventario

Una API RESTful robusta construida con **Spring Boot**, **Spring Security (JWT)**, **Hibernate/JPA** y **PostgreSQL**, disenada para la gestion segura de inventarios y productos.

---

## Caracteristicas

* **Autenticacion y Autorizacion de Usuarios**: Registro y inicio de sesion seguro mediante JSON Web Tokens (JWT) y Spring Security.
* **Control de Acceso Basado en Roles**: Soporte para roles como `USER` y `ADMIN`.
* **Integracion con Base de Datos**: Creacion dinamica de esquemas y mapeo de entidades utilizando Hibernate ORM conectado a PostgreSQL.
* **Arquitectura RESTful**: Endpoints limpios para gestionar los datos del inventario de manera eficiente.

---

## Tecnologias Utilizadas

* **Java**: 17
* **Framework**: Spring Boot (Spring Web, Spring Data JPA, Spring Security)
* **Base de Datos**: PostgreSQL
* **Herramienta de Construccion**: Maven

---

## Puesta en Marcha

### Prerrequisitos

* Kit de Desarrollo de Java (JDK 17 o superior) instalado.
* PostgreSQL ejecutandose de manera local o en un servidor remoto.

### Configuracion de la Base de Datos

Conectate a tu servidor PostgreSQL y ejecuta los siguientes comandos SQL para configurar la base de datos y el usuario:

```sql
CREATE DATABASE inventario_db;
CREATE USER inventario_user WITH ENCRYPTED PASSWORD '12345678';
GRANT ALL PRIVILEGES ON DATABASE inventario_db TO inventario_user;

\c inventario_db
GRANT USAGE, CREATE ON SCHEMA public TO inventario_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO inventario_user;

```

### Configuracion del Proyecto

Verifica o actualiza tu archivo `src/main/resources/application.properties`:

```properties
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/inventario_db?currentSchema=public
spring.datasource.username=inventario_user
spring.datasource.password=12345678
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

application.security.jwt.secret-key=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
application.security.jwt.expiration=86400000

```

### Ejecucion de la Aplicacion

Usando el wrapper de Maven:

```bash
./mvnw spring-boot:run

```

La aplicacion se iniciara en el puerto `8080`.

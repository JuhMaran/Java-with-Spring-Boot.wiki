# 📖 Guia de Uso

## 📌 Introdução

Bem-vindo ao repositório do projeto! Este documento contém informações essenciais para configurar, rodar e contribuir
para o projeto.

## 🛠️ Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- [Java 17+](https://adoptium.net/)
- [Maven 3.8+](https://maven.apache.org/)
- [Docker](https://www.docker.com/) (opcional, se necessário para bancos de dados ou outros serviços)
- [PostgreSQL/MySQL](https://www.postgresql.org/) (se aplicável)
- [Git](https://git-scm.com/)

## 🚀 Instalação e Configuração

### 1️⃣ Clonar o Repositório

```sh
$ git clone https://github.com/seu-usuario/seu-repositorio.git
$ cd seu-repositorio
```

### 2️⃣ Configuração do Banco de Dados

- Configure o banco de dados no arquivo `application.yml` ou use variáveis de ambiente:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/seu-banco
    username: seu-usuario
    password: sua-senha
  jpa:
    hibernate:
      ddl-auto: update
```

- Para rodar um banco de dados via Docker:

```sh
$ docker-compose up -d
```

### 3️⃣ Construção do Projeto

```sh
$ mvn clean install
```

### 4️⃣ Executando a Aplicação

```sh
$ mvn spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080`

## 📡 Documentação da API

Acesse a documentação no Swagger após iniciar a aplicação:

- [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

## 🧪 Rodando Testes

Para executar os testes unitários:

```sh
$ mvn test
```


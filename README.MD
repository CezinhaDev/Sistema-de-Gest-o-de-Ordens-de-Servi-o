# Sistema de Gestão de Ordens de Serviço

API REST desenvolvida em Java com Spring Boot para gerenciamento de ordens de serviço, com controle de clientes, técnicos e do ciclo de vida das ordens (status, data de abertura e data de fechamento).

## Tecnologias

- Java 21
- Spring Boot 4.0.1 (Spring Web MVC)
- Spring Data JPA / Hibernate
- Bean Validation
- PostgreSQL (driver JDBC; o `pom.xml` também inclui H2 em escopo de runtime)
- Lombok
- Springdoc OpenAPI (Swagger UI)
- Maven (com Maven Wrapper)

## Funcionalidades

- Cadastro, listagem e busca por ID de clientes
- Cadastro, listagem e busca por ID de técnicos
- Criação, listagem e busca por ID de ordens de serviço
- Atualização do status da ordem
- Registro automático da data de abertura; a ordem nasce com status `ABERTA`

Status possíveis de uma ordem (`StatusOS`): `ABERTA`, `EM_ANDAMENTO`, `CONCLUIDA` e `CANCELADA`.

## Arquitetura

O projeto segue a separação em camadas:

- **Controller** → exposição dos endpoints REST
- **Service** → regras de negócio
- **Repository** → persistência com JPA
- **DTO / Mapper** → transferência e conversão de dados
- **Entity** → modelo das tabelas

## Pré-requisitos

- JDK 21
- PostgreSQL em execução localmente

## Como rodar

1. Clone o repositório:

   ```bash
   git clone https://github.com/CezinhaDev/Sistema-de-Gest-o-de-Ordens-de-Servi-o.git
   cd Sistema-de-Gest-o-de-Ordens-de-Servi-o
   ```

2. Crie o banco de dados no PostgreSQL:

   ```sql
   CREATE DATABASE "orderService";
   ```

3. Configure a conexão em `src/main/resources/application.properties`, usando as suas credenciais locais (não versione senhas reais):

   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/orderService
   spring.datasource.username=seu_usuario
   spring.datasource.password=sua_senha
   spring.datasource.driver-class-name=org.postgresql.Driver
   spring.jpa.hibernate.ddl-auto=update
   ```

4. Execute a aplicação:

   ```bash
   ./mvnw spring-boot:run
   ```

A API ficará disponível em `http://localhost:8080`.

## Endpoints

### Clientes

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/clientes` | Criar cliente |
| `GET` | `/clientes` | Listar clientes |
| `GET` | `/clientes/{id}` | Buscar cliente por ID |

### Técnicos

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/tecnicos` | Criar técnico |
| `GET` | `/tecnicos` | Listar técnicos |
| `GET` | `/tecnicos/{id}` | Buscar técnico por ID |

### Ordens de serviço

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/ordens-servico` | Criar ordem de serviço |
| `GET` | `/ordens-servico` | Listar ordens de serviço |
| `GET` | `/ordens-servico/{id}` | Buscar ordem por ID |
| `PATCH` | `/ordens-servico/{id}/status?status=EM_ANDAMENTO` | Atualizar o status da ordem |

Exemplo de criação de ordem de serviço:

```json
{
  "descricao": "Troca de equipamento",
  "cliente": { "id": 1 },
  "tecnico": { "id": 1 }
}
```

Os endpoints foram testados com o Postman, validando a criação das entidades, a atualização de status e a persistência no PostgreSQL.

## Autor

César Henrique — Desenvolvedor Java Jr

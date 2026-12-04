# 🦟 API de Casos de Dengue

API REST para **registrar e consultar casos de dengue**, com os dados do paciente, sintomas, local de internação e evolução do caso. Desenvolvida com **Spring Boot**, **Spring Data JPA** e **MySQL**.

Projeto prático da disciplina de **DAD 2025** (IFAM).

## 🎯 Finalidade

Centralizar em um banco de dados as informações sobre casos de dengue e permitir cadastrar, consultar, atualizar e remover esses registros por meio de uma API. Serve de base para o acompanhamento da doença e de back-end para outras aplicações (sites, apps, painéis).

Também é um projeto de aprendizado: aplica uma API REST em camadas (controller, model, repository) com persistência em banco relacional.

## 🧩 Entidades

| Entidade | Papel no sistema |
|---|---|
| `CasoDengue` | Registro principal do caso de dengue |
| `Sintoma` | Sintomas apresentados pelo paciente |
| `EstadoCivil` | Estado civil do paciente |
| `LocalInternacao` | Onde o paciente ficou internado |
| `Evolucao` | Desfecho/evolução do caso |

<!-- confirmar: campos de cada entidade e relacionamentos (ex.: CasoDengue → Sintoma, EstadoCivil, LocalInternacao, Evolucao) -->

## 🧠 Como funciona

O cliente (Postman, front-end, app) envia requisições HTTP com dados em JSON. A API processa e grava no MySQL.

```
Cliente (Postman / app)
      ↓ HTTP + JSON
  Controller   → recebe a requisição e devolve a resposta
      ↓
  Repository   → acesso ao banco (Spring Data JPA)
      ↓
  MySQL        → tabelas das entidades acima
```

- Cada entidade tem seu próprio controller com o CRUD básico.
- As tabelas são geradas pelo Hibernate a partir das classes do pacote `model`. <!-- confirmar ddl-auto -->
- O `HomeController` responde a rota inicial da aplicação. <!-- confirmar o que retorna -->

| Operação | Método HTTP | O que faz |
|---|---|---|
| Criar | `POST` | Cadastra um registro |
| Ler | `GET` | Lista ou busca registros |
| Atualizar | `PUT` | Altera um registro existente |
| Excluir | `DELETE` | Remove um registro |

## 🛠️ Tecnologias

- Java 17
- Spring Boot 3.3.13
- Spring Web
- Spring Data JPA (Hibernate)
- MySQL (`mysql-connector-j`)
- Maven (wrapper incluso)

## ✅ Pré-requisitos

- JDK 17 ou superior
- MySQL em execução
- Postman (ou outro cliente HTTP)
- Git

## ⚙️ Configuração

1. Clone o projeto:

```bash
git clone https://github.com/iwesleyneves/casos-de-dengue-api-spring-boot.git
cd casos-de-dengue-api-spring-boot
```

2. Configure `src/main/resources/application.properties` com os dados do seu MySQL:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/casos_dengue?createDatabaseIfNotExist=true&useSSL=false
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

<!-- confirmar: nome do banco e propriedades reais -->

## ▶️ Como executar

Na raiz do projeto:

```bash
./mvnw spring-boot:run
```

No Windows:

```bash
mvnw.cmd spring-boot:run
```

A API ficará disponível em **http://localhost:8080**.

Para gerar o `.jar`:

```bash
./mvnw clean package
java -jar target/aplicacao-spring-boot-2025-0.0.1-SNAPSHOT.jar
```

## 🔌 Como usar (Postman)

1. Abra o Postman e crie uma nova requisição.
2. Escolha o método e a URL do recurso, por exemplo `http://localhost:8080/sintomas`.
3. Para `POST` e `PUT`, use **Body → raw → JSON**:

```json
{
  "nome": "Febre alta"
}
```

<!-- confirmar: campos reais de cada entidade -->

4. Clique em **Send** e confira a resposta.

### Endpoints

<!-- confirmar rotas conforme cada controller -->

| Recurso | Base da rota | Operações |
|---|---|---|
| Casos de dengue | `/casos` | `POST`, `GET`, `PUT`, `DELETE` |
| Sintomas | `/sintomas` | `POST`, `GET`, `PUT`, `DELETE` |
| Estado civil | `/estados-civis` | `POST`, `GET`, `PUT`, `DELETE` |
| Locais de internação | `/locais-internacao` | `POST`, `GET`, `PUT`, `DELETE` |
| Evoluções | `/evolucoes` | `POST`, `GET`, `PUT`, `DELETE` |
| Home | `/` | `GET` |

### Fluxo sugerido

1. Cadastre os dados de apoio: **sintomas**, **estados civis**, **locais de internação** e **evoluções**.
2. Cadastre o **caso de dengue**, vinculando esses dados.
3. Consulte com `GET`, corrija com `PUT` e remova com `DELETE`.

## 📁 Estrutura

```
.
├── .mvn/wrapper
├── src
│   └── main
│       ├── java/edu/ifam/dad/aplicacao_spring_boot_2025
│       │   ├── controle    # CasoDengue, EstadoCivil, Evolucao, Home,
│       │   │               # LocalInternacao e Sintoma Controller
│       │   ├── model       # CasoDengue, EstadoCivil, Evolucao,
│       │   │               # LocalInternacao e Sintoma
│       │   └── ...         # repositórios <!-- confirmar -->
│       └── resources       # application.properties
├── pom.xml
└── mvnw / mvnw.cmd
```

## 👤 Autor

**Wesley Neves** — [github.com/iwesleyneves](https://github.com/iwesleyneves)
# 🦟 API de Casos de Dengue

API REST para **registrar e consultar casos de dengue**, com dados do paciente, endereço, sintomas, local de internação e evolução do caso. Desenvolvida com **Spring Boot**, **Spring Data JPA** e **MySQL**, com preenchimento de endereço pela API pública **ViaCEP**.

Projeto prático da disciplina de **DAD 2025** (IFAM). O front-end em React está em [caso-dengue-frondend](https://github.com/iwesleyneves/caso-dengue-frondend).

## 🎯 Finalidade

Centralizar em um banco de dados as informações sobre casos de dengue e permitir cadastrar, consultar, atualizar e remover esses registros por meio de uma API. Serve de base para o acompanhamento da doença e de back-end para outras aplicações (sites, apps, painéis).

Também é um projeto de aprendizado: aplica uma API REST em camadas (controller, service, repository, model e DTO), persistência em banco relacional com relacionamentos e consumo de uma API externa.

## 🧩 Modelo de dados

**`CasoDengue`** é a entidade principal:

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | Long | Identificador (gerado automaticamente) |
| `nome` | String | Nome do paciente |
| `dataNascimento` | Data | Data de nascimento |
| `idade` | Integer | Idade |
| `sexo` | String | Sexo |
| `cep`, `logradouro`, `numero`, `complemento`, `bairro`, `municipio`, `estado` | String | Endereço |
| `dataInicioSintomas` | Data | Data de início dos sintomas |
| `sintomas` | Lista | Sintomas do paciente (muitos-para-muitos) |
| `evolucao` | Objeto | Evolução do caso (muitos-para-um) |
| `localInternacao` | Objeto | Local de internação (muitos-para-um) |
| `estadoCivil` | Objeto | Estado civil (muitos-para-um) |

**Tabelas de apoio:** `Sintoma`, `Evolucao`, `LocalInternacao` e `EstadoCivil`. A relação entre casos e sintomas usa a tabela intermediária `caso_sintoma`.

## 🧠 Como funciona

O cliente (Postman, front-end, app) envia requisições HTTP com dados em JSON. A API processa o pedido e grava no MySQL.

```
Cliente (Postman / app)
      ↓ HTTP + JSON
  Controller   → recebe a requisição e devolve a resposta
      ↓
  Service      → regras de negócio
      ↓
  Repository   → acesso ao banco (Spring Data JPA)
      ↓
  MySQL        → tabelas das entidades
```

- **Controller:** um por entidade, mais o `HomeController` (rota inicial).
- **Service:** regras de cada entidade. No cadastro e na atualização de casos, o service converte o `CasoDengueDTO` em entidade, buscando sintomas, evolução, local de internação e estado civil pelos ids informados.
- **Repository:** interfaces Spring Data JPA, uma por entidade.
- **DTO:** `CasoDengueDTO` (entrada de casos) e `ViaCepResponseDTO` (resposta do ViaCEP).
- As tabelas são geradas pelo Hibernate a partir das classes do pacote `model`.
- CORS liberado para qualquer origem (`@CrossOrigin(origins = "*")`), o que facilita o uso por um front-end.

### 📮 Integração com o ViaCEP

O `ViaCepService` consulta a API pública [ViaCEP](https://viacep.com.br) e devolve o endereço de um CEP em `ViaCepResponseDTO`. A rota `GET /api/casos/viacep/{cep}` permite buscar o endereço antes de cadastrar o caso.

Resposta (campos do `ViaCepResponseDTO`):

```json
{
  "cep": "69036-110",
  "logradouro": "...",
  "complemento": "",
  "bairro": "...",
  "localidade": "Manaus",
  "uf": "AM"
}
```

No cadastro do caso, `localidade` corresponde a `municipio` e `uf` corresponde a `estado`.

> Requer acesso à internet.

## 🛠️ Tecnologias

- Java 17
- Spring Boot 3.3.13
- Spring Web
- Spring Data JPA (Hibernate)
- MySQL (`mysql-connector-j`)
- API ViaCEP
- Maven (wrapper incluso)

## ✅ Pré-requisitos

- JDK 17 ou superior
- MySQL em execução
- Postman (ou outro cliente HTTP)
- Git
- Conexão com a internet (para o ViaCEP)

## ⚙️ Configuração

1. Clone o projeto:

```bash
git clone https://github.com/iwesleyneves/casos-de-dengue-api-spring-boot.git
cd casos-de-dengue-api-spring-boot
```

2. Em `src/main/resources/application.properties`, ajuste usuário e senha do seu MySQL:

```properties
spring.application.name=aplicacao-spring-boot-2025

# data source
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost/dengue_banco?createDatabaseIfNotExist=true&useSSL=false
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

# jpa properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true
```

O banco `dengue_banco` e as tabelas são criados automaticamente na primeira execução.

## ▶️ Como executar

Na raiz do projeto:

```bash
./mvnw spring-boot:run
```

No Windows:

```bash
mvnw.cmd spring-boot:run
```

A API ficará disponível em **http://localhost:8080**. Ao acessar a rota inicial (`GET /`), ela responde `Web service Restful executando`.

Para gerar o `.jar`:

```bash
./mvnw clean package
java -jar target/aplicacao-spring-boot-2025-0.0.1-SNAPSHOT.jar
```

## 🔌 Endpoints

### Casos de dengue — `/api/casos`

| Método | Endpoint | Descrição | Respostas |
|---|---|---|---|
| `GET` | `/api/casos` | Lista todos os casos | `200` com a lista, `204` se vazio |
| `GET` | `/api/casos/{id}` | Busca um caso pelo ID | `200`, `404` |
| `POST` | `/api/casos` | Cadastra um caso | `201`, `400`, `500` |
| `PUT` | `/api/casos/{id}` | Atualiza um caso | `200`, `404`, `500` |
| `DELETE` | `/api/casos/{id}` | Exclui um caso | `204`, `404`, `500` |
| `GET` | `/api/casos/viacep/{cep}` | Consulta endereço pelo CEP | `200` |

### Tabelas de apoio

| Método | Endpoint | Descrição | Respostas |
|---|---|---|---|
| `GET` | `/api/sintomas` | Lista os sintomas | `200` com a lista, `204` se vazio |

<!-- confirmar: rotas de evolução, local de internação e estado civil (mesmo padrão: GET /api/<recurso>) -->

### Rota inicial

| Método | Endpoint | Retorno |
|---|---|---|
| `GET` | `/` | `Web service Restful executando` |

## 🧪 Como usar (Postman)

### 1. Tenha os dados de apoio no banco

Para cadastrar um caso é preciso informar **ids** de sintomas, evolução, local de internação e estado civil, então essas tabelas (`sintoma`, `evolucao`, `local_internacao` e `estado_civil`) precisam ter registros. Confira os ids disponíveis com:

```http
GET http://localhost:8080/api/sintomas
```

### 2. Consultar um CEP (opcional)

```http
GET http://localhost:8080/api/casos/viacep/69036110
```

### 3. Cadastrar um caso

```http
POST http://localhost:8080/api/casos
Content-Type: application/json
```

```json
{
  "nome": "Maria da Silva",
  "dataNascimento": "1990-05-20",
  "idade": 35,
  "sexo": "F",
  "cep": "69036110",
  "logradouro": "Rua Exemplo",
  "numero": "100",
  "complemento": "Casa",
  "bairro": "Compensa",
  "municipio": "Manaus",
  "estado": "AM",
  "sintomasIds": [1, 2],
  "dataInicioSintomas": "2025-03-10",
  "evolucaoId": 1,
  "localInternacaoId": 1,
  "estadoCivilId": 1
}
```

As datas usam o formato `AAAA-MM-DD`.

### 4. Consultar, atualizar e excluir

- `GET /api/casos` — lista todos
- `GET /api/casos/1` — busca o caso de ID 1
- `PUT /api/casos/1` — corpo JSON igual ao do cadastro
- `DELETE /api/casos/1` — remove o caso

## 📁 Estrutura

```
.
├── .mvn/wrapper
├── src
│   └── main
│       ├── java/edu/ifam/dad/aplicacao_spring_boot_2025
│       │   ├── controlle    # CasoDengue, EstadoCivil, Evolucao, Home,
│       │   │                # LocalInternacao e Sintoma Controller
│       │   ├── service      # regras de negócio + ViaCepService
│       │   ├── repository   # interfaces JPA
│       │   ├── model        # entidades
│       │   └── dto          # CasoDengueDTO e ViaCepResponseDTO
│       └── resources        # application.properties
├── pom.xml
└── mvnw / mvnw.cmd
```

## 👤 Autor

**Wesley Neves** — [github.com/iwesleyneves](https://github.com/iwesleyneves)
# 🦟 API de Casos de Dengue

API REST para **registrar e consultar casos de dengue**, com dados do paciente, endereço, sintomas, local de internação e evolução do caso. Desenvolvida com **Spring Boot**, **Spring Data JPA** e **MySQL**, com preenchimento de endereço pela API pública **ViaCEP**.

Projeto prático da disciplina de **DAD 2025** (IFAM).

## 🎯 Finalidade

Centralizar em um banco de dados as informações sobre casos de dengue e permitir cadastrar, consultar, atualizar e remover esses registros por meio de uma API. Serve de base para o acompanhamento da doença e de back-end para outras aplicações (sites, apps, painéis).

Também é um projeto de aprendizado: aplica uma API REST em camadas (controller, service, repository, model e DTO), persistência em banco relacional com relacionamentos e consumo de uma API externa.

## 🧩 Modelo de dados

**`CasoDengue`** é a entidade principal:

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | Long | Identificador (gerado automaticamente) |
| `nome` | String | Nome do paciente |
| `dataNascimento` | Date | Data de nascimento |
| `idade` | Integer | Idade |
| `sexo` | String | Sexo |
| `cep`, `logradouro`, `numero`, `complemento`, `bairro`, `municipio`, `estado` | String | Endereço |
| `dataInicioSintomas` | Date | Data de início dos sintomas |
| `sintomas` | Lista | Sintomas do paciente (muitos-para-muitos) |
| `evolucao` | Objeto | Evolução do caso (muitos-para-um) |
| `localInternacao` | Objeto | Local de internação (muitos-para-um) |
| `estadoCivil` | Objeto | Estado civil (muitos-para-um) |

**Tabelas de apoio:** `Sintoma`, `Evolucao`, `LocalInternacao` e `EstadoCivil`.

A relação entre casos e sintomas usa a tabela intermediária `caso_sintoma`.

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

- **Controller:** um por entidade, com o CRUD, mais o `HomeController` (rota inicial). <!-- confirmar o que o Home retorna -->
- **Service:** regras de cada entidade. No cadastro e na atualização de casos, o `CasoDengueController` usa `CasoDengueDTO`, que o service converte em entidade.
- **Repository:** interfaces Spring Data JPA, uma por entidade.
- **DTO:** `CasoDengueDTO` (entrada de casos) e `ViaCepResponseDTO` (resposta do ViaCEP).
- As tabelas são geradas pelo Hibernate a partir das classes do pacote `model`.
- CORS liberado para qualquer origem (`@CrossOrigin(origins = "*")`), o que facilita o uso por um front-end.

### 📮 Integração com o ViaCEP

O `ViaCepService` consulta a API pública [ViaCEP](https://viacep.com.br) e devolve o endereço de um CEP em `ViaCepResponseDTO`. A rota `GET /api/casos/viacep/{cep}` permite buscar o endereço antes de cadastrar o caso, para preencher logradouro, bairro, município e estado.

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

<!-- confirmar rotas conforme cada controller -->

| Recurso | Base da rota |
|---|---|
| Sintomas | `/api/sintomas` |
| Estado civil | `/api/estados-civis` |
| Locais de internação | `/api/locais-internacao` |
| Evoluções | `/api/evolucoes` |

## 🧪 Como usar (Postman)

### 1. Cadastrar os dados de apoio

Cadastre antes os sintomas, estados civis, locais de internação e evoluções, para poder vinculá-los ao caso.

### 2. Consultar um CEP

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
  "dataInicioSintomas": "2025-03-10",
  "sintomas": [1, 2],
  "evolucao": 1,
  "localInternacao": 1,
  "estadoCivil": 1
}
```

<!-- confirmar: nomes e formato dos campos do CasoDengueDTO (ex.: ids de sintomas, evolução, local e estado civil) -->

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
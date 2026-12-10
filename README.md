# RestSpring — API REST com Spring Boot e MySQL

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.0.6-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> API REST em **Java com Spring Boot** para cadastro e gerenciamento de **pessoas**, persistidas em **MySQL** com Spring Data JPA. Projeto de estudo — criado a partir do template inicial do Spring Boot ("Demo project for Spring Boot").

## Sobre o projeto

A API expõe um CRUD de pessoas (`Pessoa`) sob o recurso `/api`, organizada em camadas:

- **Controller** — recebe as requisições HTTP e delega ao serviço.
- **Service** — regras de negócio e respostas HTTP.
- **Repository** — acesso ao banco via Spring Data JPA.
- **Model** — entidade `Pessoa` mapeada para o MySQL.

## Endpoints

Base: `http://localhost:8080` (porta padrão do Spring Boot)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api` | Retorna todas as pessoas |
| `GET` | `/api/{codigo}` | Retorna uma pessoa pelo código (ID) |
| `POST` | `/api` | Cadastra uma pessoa |
| `DELETE` | `/api/{codigo}` | Exclui uma pessoa pelo código (ID) |

Exemplos:

```bash
# Listar todas as pessoas
curl http://localhost:8080/api

# Buscar uma pessoa pelo código
curl http://localhost:8080/api/1

# Cadastrar uma pessoa
curl -X POST http://localhost:8080/api \
  -H "Content-Type: application/json" \
  -d '{"nome": "Maria", "idade": 30}'

# Excluir uma pessoa
curl -X DELETE http://localhost:8080/api/1
```

> Os nomes exatos dos campos do JSON de `Pessoa` não foram confirmados no código lido (o exemplo acima usa `nome` e `idade` como ilustração, com base nos métodos do serviço). Confira a entidade em `src/main/java/br/com/projetos/api/model/Pessoa.java` antes de consumir a API.

## Tecnologias

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| Java | 17 | Linguagem |
| Spring Boot | 3.0.6 | Framework (starter parent) |
| Spring Web | 3.0.6 | API REST |
| Spring Data JPA | 3.0.6 | Persistência |
| MySQL Connector/J | 8.0.33 | Driver do MySQL |
| Lombok | 1.18.22 | Redução de boilerplate |
| Spring Boot DevTools | — | Recarregamento em desenvolvimento |
| Maven | — | Build (com wrapper `mvnw`) |

## Como rodar

### Pré-requisitos

- JDK 17
- Maven (ou use o wrapper `mvnw` incluído no repositório)
- MySQL rodando

### 1. Configurar o banco de dados

A conexão está em `src/main/resources/application.properties`:

```properties
spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/api_db
spring.datasource.username=root
spring.datasource.password=<redacted>
```

Crie o banco `api_db` no MySQL e ajuste as credenciais (o `ddl-auto=update` cria/atualiza as tabelas automaticamente). A variável `MYSQL_HOST` permite apontar para outro host — por padrão, `localhost`.

### 2. Executar

```bash
git clone https://github.com/Benevanio/RestSpring.git
cd RestSpring
./mvnw spring-boot:run
```

A API estará em `http://localhost:8080`.

### Outros comandos

```bash
./mvnw clean package   # gera o .jar em target/
./mvnw test            # testes (spring-boot-starter-test)
```

## Estrutura do projeto

```
RestSpring/
├── src/
│   ├── main/
│   │   ├── java/br/com/projetos/api/
│   │   │   ├── ApiApplication.java       # Classe principal Spring Boot
│   │   │   ├── controller/
│   │   │   │   └── Controller.java       # Endpoints REST (/api)
│   │   │   ├── model/
│   │   │   │   └── Pessoa.java           # Entidade
│   │   │   ├── repository/
│   │   │   │   └── Repositorio.java      # Spring Data JPA
│   │   │   └── service/
│   │   │       └── Servico.java          # Regras de negócio
│   │   └── resources/
│   │       └── application.properties    # Datasource MySQL e JPA
│   └── test/                             # Testes
├── pom.xml
├── mvnw / mvnw.cmd                       # Maven Wrapper
├── HELP.md                               # Ajuda gerada pelo Spring Initializr
└── thunder-tests/                        # Coleção de testes (Thunder Client)
```

## Como contribuir

1. Faça um fork do projeto.
2. Crie uma branch para sua alteração (`git checkout -b feature/nova-feature`).
3. Faça commit das mudanças (`git commit -m 'Adiciona nova feature'`).
4. Envie para a branch (`git push origin feature/nova-feature`).
5. Abra um Pull Request.

## Referência

- [Documentação do Spring Framework](https://docs.spring.io/spring-framework/docs/current/javadoc-api/)
- [Documentação do Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/)

## Licença

O README original do repositório indica licença MIT (com link para a licença), mas **não há arquivo `LICENSE`** na raiz do repositório — a licença formal não pôde ser confirmada por arquivo.

---

Autor: [Benevanio](https://github.com/Benevanio) — Repositório: [github.com/Benevanio/RestSpring](https://github.com/Benevanio/RestSpring)

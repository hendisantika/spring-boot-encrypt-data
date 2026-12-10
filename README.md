# spring-boot-encrypt-data

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-encrypt-data/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-encrypt-data/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen?logo=springboot)
![Dependabot](https://img.shields.io/badge/Dependabot-enabled-blue?logo=dependabot)

Encrypt PII ( Personally Identifiable Information ) sensitive data in the database using Spring Boot AttributeConverter
with direct search capabilities

### Tech Stack

| Component        | Version / Notes                                   |
|------------------|---------------------------------------------------|
| Java             | 25 (Temurin / Corretto)                           |
| Spring Boot      | 4.2.0                                             |
| Persistence      | Spring Data JPA (Hibernate, `jakarta.persistence`) |
| Database         | PostgreSQL (default profile) or MySQL             |
| DB Migration     | Flyway                                            |
| Test Database    | H2 in-memory (no external DB needed for tests)    |
| Build Tool       | Maven Wrapper (`./mvnw`)                          |

### Prerequisites

- JDK 25
- PostgreSQL or MySQL (only to run the application — tests use H2)
- Docker (optional)

### Things todo list

1. Clone this repository: `git clone https://github.com/hendisantika/spring-boot-encrypt-data.git`
2. Navigate to the folder: `cd spring-boot-encrypt-data`
3. Change your DB Credentials with your own in `src/main/resources/application.yml`
   (the active profile is `postgresql`; switch to `mysql` if needed)
4. Run the application: `./mvnw clean spring-boot:run`
5. Import POSTMAN Collection: `Spring Boot Encrypt Data.postman_collection.json`

### Build & Test

```shell
# Build and run all tests (uses in-memory H2, no external DB required)
./mvnw clean verify
```

### Run with Docker

```shell
./mvnw clean package -DskipTests
docker build -t spring-boot-encrypt-data .
docker run -p 8080:8080 spring-boot-encrypt-data
```

> The image is based on `eclipse-temurin:25-jre`. Make sure the database configured in `application.yml` is reachable
> from the container (e.g. override `SPRING_DATASOURCE_URL`).

### CI/CD & Dependency Updates

- **GitHub Actions** (`.github/workflows/maven.yml`) builds and tests the project on JDK 25 for every push and pull
  request to `main`, then submits the Maven dependency graph to GitHub.
- **Dependabot** (`.github/dependabot.yml`) keeps dependencies up to date:
    - **Maven** — daily, grouped into `spring-boot`, `database`, `maven-plugins` and `minor-and-patch` updates.
    - **GitHub Actions** — weekly, grouped into a single PR.
    - **Docker** base image — weekly.

### Objective

Enable encryption of certain fields in a datastore.
The data will be encrypted when persisting in the database and will be decrypted when it’s being read from the DB into
the entity object.
The repository methods should work seamlessly without requiring the service layer to explicitly encrypt and pass for
matching or lookup.

### Define the AttributeConverter

An AttributeConverter is a specific interface that provides the capability to transform an attribute ( field ) before
persisting and also while retrieving from the database. We will be defining an AttributeConverter that will encrypt the
data before persisting to DB and also the logic to decrypt the field when retrieving.

Once defined, an AttributeConverter can be mapped into an entity field using @Converter annotation and Spring will
invoke the AttributeConverter whenever the field is being persisted or retrieved to or from DB respectively.

### Saving the customer

Let’s call the API to save the customer and ensure that the mobile and name fields are encrypted and persisted in the
database.

![Saving the customer](img/add.png "Saving the customer")

```shell
curl --location --request POST 'localhost:8080/customers' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "naruto",
    "mobile": "081321411500"
}'
```

### Read the profile using mobile (findBy)

Let’s call the API to find the customer by mobile. Note that here we pass the search string as plain text and JPA will
do the encryption and matching internally.

![Read the profile using mobile (findBy)](img/find.png "Read the profile using mobile (findBy)")

```shell
curl --location --request GET 'localhost:8080/customers/find/mobile/081321411500'
```

### Read the profile using mobile (JPQL query)

![Read the profile using mobile (JPQL query)](img/jql.png "Read the profile using mobile (JPQL query)")

```shell
curl --location --request GET 'localhost:8080/customers/find/mobile/jql/081321411500'
```

#### Encrypting / Decrypting in DB

If there are cases where you want to have the data encrypted or decrypted in the DB during select, that is also possible
if you know the secret key. Usually, it’s recommended to have the key and decryption only managed by the application
only. But for cases like encrypting an existing database field, we can use the built-in methods available in the
respective DB engine.

For example, in the case of MySQL, I can issue the below commands for encrypting and decrypting using the key. Note that
I am using the aes specific methods.

```sql
-- Encrypt an existing DB field
UPDATE CUSTOMERS SET name=CAST(to_base64(aes_encrypt(name,"secret-key-12345")) AS char) WHERE id = 10;

-- Decrypt and select the encrypted fields
SELECT id,name,mobile,
CAST(aes_decrypt(from_base64(name),"secret-key-12345") AS char) AS 'Decrypted Name',
CAST(aes_decrypt(from_base64(mobile),"secret-key-12345") AS char) AS 'Decrypted Mobile' FROM `pii-encrypt-demo`.CUSTOMERS;
```

### Pitfalls and limitations

So far we have seen that the encryption of specific data fields setup is simple and largely transparent to the
developer. We can save them as encrypted fields and also match them again by passing plain text that will be encrypted
by the JPA. There are certainly some pitfalls and limitations

If you are trying to do a like keyword or a partial match, this will fail. Lookups can only be done with a direct match.
This may not be an issue in most of the use cases, but if you require this capability, I would suggest using alternate
methods.
Ensure that the key for the encryption is not stored on the code. This need to be taken from secure secret storage that
is only accessible to the application from the production environments.
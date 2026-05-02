# REST Assured Local API Automation

A REST API test automation framework built with **REST Assured**, **TestNG**, and **Allure** reporting. Tests run against a local [json-server](https://github.com/typicode/json-server) instance.

---

## Prerequisites

| Tool          | Version |
| ------------- | ------- |
| Java          | 18+     |
| Maven         | 3.8+    |
| Node.js / npm | Any LTS |

---

## Setting Up the Local API Server

1. Install json-server globally:

   ```bash
   npm install -g json-server
   ```

2. Create a `db.json` file in the project root with the following structure:

   ```json
   {
     "users": [
       { "id": 1, "firstName": "Alice", "lastName": "Smith", "subjectId": 1 },
       { "id": 2, "firstName": "Bob", "lastName": "Jones", "subjectId": 2 },
       { "id": 3, "firstName": "Carol", "lastName": "White", "subjectId": 1 },
       { "id": 4, "firstName": "Dave", "lastName": "Black", "subjectId": 2 },
       { "id": 5, "firstName": "Eve", "lastName": "Green", "subjectId": 1 }
     ],
     "subjects": [
       { "id": 1, "name": "Automation" },
       { "id": 2, "name": "DevOps" }
     ]
   }
   ```

3. Start the server:

   ```bash
   json-server --watch db.json
   ```

4. Verify it is running at: `http://localhost:3000/`

---

## Project Structure

```
RestAssured_LocalAutomation/
├── pom.xml
├── testng.xml
├── db.json                  ← local json-server database (create manually)
└── src/test/java/APIRequests/
    ├── DataForTest.java     ← shared TestNG @DataProviders
    ├── TestCase1.java       ← GET / POST / PATCH / PUT / DELETE (static data)
    ├── TestCase2.java       ← POST + DELETE with inline data providers
    ├── TestCase3.java       ← POST + DELETE using shared DataForTest providers
    └── TestCase4.java       ← POST + DELETE using inherited DataForTest providers
```

---

## Test Classes

### `DataForTest`

Shared base class providing two reusable `@DataProvider` methods:

- **`DataForPost`** — supplies `(firstName, lastName, subjectId)` rows for POST tests.
- **`DeleteData`** — supplies `userId` values for DELETE tests.

### `TestCase1` — Static Data Tests

Tests each HTTP verb once with hard-coded values. Annotated with Allure `@Feature` / `@Story` tags.

| Priority | Method | Endpoint                    | Expected Status |
| -------- | ------ | --------------------------- | --------------- |
| 1        | GET    | `/users`                    | 200             |
| 2        | GET    | `/subjects?name=Automation` | 200             |
| 3        | POST   | `/users`                    | 201             |
| 4        | PATCH  | `/users/4`                  | 200             |
| 5        | PUT    | `/users/4`                  | 200             |
| 6        | DELETE | `/users/4`                  | 200             |

### `TestCase2` — Inline Data-Driven Tests

Defines its own data providers inside the class.

| Priority | Method | Endpoint      | Data Provider          | Runs |
| -------- | ------ | ------------- | ---------------------- | ---- |
| 1        | POST   | `/users`      | `DataForPost` (inline) | 2    |
| 2        | DELETE | `/users/{id}` | `DeleteData` (inline)  | 2    |

### `TestCase3` — External Data Provider (Inheritance)

Extends `DataForTest` to consume shared data providers.

| Priority | Method | Endpoint      | Data Provider |
| -------- | ------ | ------------- | ------------- |
| 1        | POST   | `/users`      | `DataForPost` |
| 2        | DELETE | `/users/{id}` | `DeleteData`  |

### `TestCase4` — External Data Provider (Inheritance)

Identical structure to `TestCase3`; extends `DataForTest`.

| Priority | Method | Endpoint      | Data Provider |
| -------- | ------ | ------------- | ------------- |
| 1        | POST   | `/users`      | `DataForPost` |
| 2        | DELETE | `/users/{id}` | `DeleteData`  |

---

## Running the Tests

**Run all tests via TestNG suite:**

```bash
mvn clean test
```

**Generate and open the Allure report:**

```bash
mvn allure:serve
```

**Build the Allure report without serving:**

```bash
mvn allure:report
# Report is generated at: target/site/allure-maven-plugin/index.html
```

---

## Dependencies

| Library       | Version | Purpose                            |
| ------------- | ------- | ---------------------------------- |
| rest-assured  | 5.3.1   | HTTP request/response DSL          |
| testng        | 7.8.0   | Test runner and data providers     |
| json-simple   | 1.1.1   | JSON serialization via `JSONValue` |
| hamcrest-all  | 1.3     | Assertion matchers                 |
| allure-testng | 2.24.0  | Allure test reporting integration  |
| aspectjweaver | 1.9.20  | Required by Allure at runtime      |

# Patients API

A lightweight REST API for managing patient records, built with **Spring Boot**. Records are kept in memory and saved to a JSON file, so it runs with no database. It was an early prototype of the patient service that later became [CareHMS API](https://github.com/25RMD/HMS_API).

## Tech stack

Java 17 · Spring Boot 3.3 (Spring Web) · Jackson · Gradle

## Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/patients` | List all patients |
| GET | `/api/patients/{id}` | Get a patient by index |
| POST | `/api/patients` | Add a patient |
| PUT | `/api/patients/{id}` | Insert or replace a patient at an index |
| DELETE | `/api/patients/{id}` | Remove a patient |

A patient looks like this:

```json
{ "name": "Jane Smith", "mrNumber": "MR002" }
```

## Running locally

```bash
./gradlew bootRun
```

The API starts on `http://localhost:8080`. Seed data is in `src/main/resources/data.json`.

```bash
curl http://localhost:8080/api/patients
curl -X POST http://localhost:8080/api/patients \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada Obi","mrNumber":"MR006"}'
```

> Run the API from the project root: it reads and writes `src/main/resources/data.json` relative to the working directory.

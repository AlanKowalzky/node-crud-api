# Simple CRUD API (in-memory)

This repository contains a simple REST CRUD API backed by an in-memory database. It was implemented to satisfy the assignment requirements (CRUD endpoints, validation, cluster mode and tests).

## Requirements

- Node.js >= 24.x
- Allowed libraries/tools: nodemon, dotenv, cross-env, typescript, ts-node, ts-node-dev, eslint (and plugins), bundlers/loaders, prettier, uuid, @types/* and testing libraries (jest, supertest).

## Installation

1. Clone the repository and go to the project folder:
  ```bash
  cd node-crud-api
  ```
2. Install dependencies:
  ```bash
  npm install
  ```

## Environment

There is a sample environment file `.env.example` committed to the repo. Do not commit your real `.env`. To use it:

```bash
cp .env.example .env
# edit .env to change PORT if needed
```

Default content of `.env.example`:

```
PORT=4000
```

## npm scripts

- `npm run start:dev` — development mode (auto-reload with ts-node-dev)
- `npm run start:prod` — build and run compiled app (standalone)
- `npm run start:multi` — run in cluster mode without build (dev cluster)
- `npm run start:prod:multi` — build and run in cluster mode (production)
- `npm run build` — compile TypeScript to `dist` (`rm -rf dist && tsc`)
- `npm test` — run tests (Jest)
- `npm run test:multi` — build then run tests (useful for cluster tests)

Examples:

```bash
# development
npm run start:dev

# production (standalone)
npm run start:prod

# production (clustered)
npm run start:prod:multi
```

## API Endpoints (summary)

- `GET /api/users` — returns all users (200)
- `GET /api/users/{userId}` — returns user by UUID (200) / 400 if invalid UUID / 404 if not found
- `POST /api/users` — creates a new user (201) / 400 if required fields are missing or invalid
- `PUT /api/users/{userId}` — updates a user (200) / 400/404 accordingly
- `DELETE /api/users/{userId}` — deletes a user (204) / 400/404 accordingly

User object shape:

```json
{
  "id": "<uuid>",
  "username": "string",
  "age": 30,
  "hobbies": ["string", ...]
}
```

## Error handling

- Non-existing endpoints return 404 with a human-friendly message.
- Server errors return 500 with a human-friendly message.

## Cluster mode and state consistency

The project contains a simple cluster-mode implementation based on the Node.js Cluster API. The primary process acts as a load-balancer (round-robin) and routes mutating operations to a single source of truth (primary memory). Workers communicate with primary via IPC.

Note: I added a 5s timeout and safer listener cleanup in the IPC helper to avoid workers hanging if the primary doesn't answer.

## Tests

Integration tests live in `src/__tests__` and cover:

- basic CRUD lifecycle (POST, GET, PUT, DELETE)
- validation errors (invalid UUID, missing fields)
- cluster-mode data consistency

Run tests:

```bash
npm test
# or verbose
npm run test:verbose
```

## Changes made in this repository (short)

- `package.json`: set `engines.node` to `>=24.0.0` and changed `build` to `rm -rf dist && tsc` (Unix-friendly)
- Added `.env.example` with `PORT=4000`
- In `src/userController.ts` added IPC timeout and safe listener cleanup to prevent worker hangs

If you want, I can move the IPC timeout to an environment variable, add example curl/httpie requests, or create a test that simulates IPC timeout.

---

Additionally a Polish version of README is available as `README.pl.md`.

## Prosty CRUD API (in-memory)

Repozytorium zawiera prostą implementację REST API (in-memory) zgodną z wymaganiami zadania.

## Wymagania
- Node.js >= 24.x
- Dozwolone narzędzia / biblioteki: nodemon, dotenv, cross-env, typescript, ts-node, ts-node-dev, eslint i jego pluginy, bundler/loader'y, prettier, uuid, @types/* oraz biblioteki testowe (jest, supertest).

## Instalacja
1. Sklonuj repozytorium i przejdź do katalogu projektu:
```bash
cd node-crud-api
```
2. Zainstaluj zależności:
```bash
npm install
```

## Plik konfiguracyjny środowiska
Plik z wartością portu został dodany jako `.env.example` (nie commitujemy `.env`). Skopiuj plik i zmień wartość jeśli potrzeba:
```bash
cp .env.example .env
# edytuj .env jeśli chcesz zmienić PORT
```

.env.example zawiera domyślnie:
```
PORT=4000
```

## Skrypty npm
- `npm run start:dev` — tryb deweloperski (ts-node-dev, autoreload)
- `npm run start:prod` — buduje (`build`) i uruchamia skompilowaną aplikację (standalone)
- `npm run start:multi` — uruchamia aplikację w trybie klastra (CLUSTER_MODE=true) bez budowania (dla dev-cluster)
- `npm run start:prod:multi` — buduje i uruchamia w trybie klastra (produkcyjny)
- `npm run build` — kompiluje TypeScript do `dist` (`rm -rf dist && tsc`)
- `npm test` — uruchamia testy (Jest)
- `npm run test:multi` — buduje i uruchamia testy (przydatne dla testów klastrowych)

Przykłady uruchomienia:
```bash
# tryb deweloperski
npm run start:dev

# produkcja (standalone)
npm run start:prod

# produkcja (klaster z load-balancer'em)
npm run start:prod:multi
```

## Endpoints (skrót)
- `GET /api/users` — zwraca listę użytkowników (200)
- `GET /api/users/{userId}` — pobiera użytkownika po UUID (200) / 400 jeśli niepoprawny UUID / 404 jeśli nie znaleziono
- `POST /api/users` — tworzy użytkownika (201) / 400 gdy brak wymaganych pól lub błędne typy
- `PUT /api/users/{userId}` — aktualizuje użytkownika (200) / 400/404 odpowiednio
- `DELETE /api/users/{userId}` — usuwa użytkownika (204) / 400/404 odpowiednio

Struktura użytkownika:
```json
{
  "id": "<uuid>",
  "username": "string",
  "age": 30,
  "hobbies": ["string", ...]
}
```

## Obsługa błędów
- Nieistniejące endpointy zwracają 404 i czytelną wiadomość.
- Błędy po stronie serwera (nieprzewidziane) zwracają 500 i czytelną wiadomość.

## Tryb klastrowy i spójność stanu
Projekt zawiera prosty mechanizm uruchamiania w trybie multi-worker (Cluster API). Główny proces pełni rolę load-balancera (round-robin) i przekazuje operacje mutujące do pamięci współdzielonej (primary). Workers komunikują się z primary przez IPC.

Uwaga: dodałem timeout (5s) i bezpieczne usuwanie listenerów w funkcji IPC, aby worker nie wisiał w przypadku braku odpowiedzi primaria.

## Testy
Testy integracyjne znajdują się w `src/__tests__` i pokrywają:
- podstawowy cykl CRUD (POST, GET, PUT, DELETE),
- walidację błędnych UUID i brakujących pól,
- spójność danych w trybie klastrowym.

Uruchamianie testów:
```bash
npm test
# lub (bardziej szczegółowe)
npm run test:verbose
```

## Zmiany wykonane w repozytorium (krótkie)
- `package.json`: ustawiono `engines.node` na `>=24.0.0` oraz zmieniono `build` na `rm -rf dist && tsc` (Unix-friendly)
- Dodano `.env.example` z `PORT=4000`
- W `src/userController.ts` dodano timeout oraz bezpieczne czyszczenie listenerów dla komunikacji IPC (zapobiega zawieszaniu workerów)

Jeśli chcesz, mogę:
- przenieść wartość timeoutu IPC do zmiennej środowiskowej,
- dopisać fragment w README opisujący przykładowe requesty (curl / httpie),
- dodać test sprawdzający scenariusz timeoutu IPC.

---

Jeśli chcesz dalszych zmian w README (np. dodanie diagramu architektury lub przykładowych zapytań), napisz które sekcje rozszerzyć.

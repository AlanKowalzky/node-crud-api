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

---

Jeśli chcesz, mogę dodać przykładowe zapytania curl/httpie, diagram architektury lub przenieść timeout IPC do zmiennej środowiskowej.

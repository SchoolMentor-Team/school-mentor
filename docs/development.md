# Uruchomienie projektu

Projekt znajduje się na etapie planowania. Instrukcja uruchomienia zostanie uzupełniona po utworzeniu aplikacji i ustaleniu wersji zależności.

## Planowane wymagania środowiskowe

- JDK 21 i Maven lub Maven Wrapper do budowania backendu
- Node.js i npm do budowania frontendu
- PostgreSQL do przechowywania danych aplikacji

## Konfiguracja

Konfiguracja Spring Boot w `application.yml` będzie odczytywać dane dostępowe do PostgreSQL i sekret JWT ze zmiennych środowiskowych. Plik `.env.example` będzie zawierał przykładowe nazwy zmiennych konfiguracyjnych, bez rzeczywistych sekretów.

Instrukcja będzie obejmowała instalację zależności, konfigurację PostgreSQL, migracje Flyway, wczytanie danych demonstracyjnych, uruchomienie frontendu i backendu oraz wykonanie testów.

Zobacz też [planowaną strukturę repozytorium](architecture.md#planowana-struktura-repozytorium) i [projekt bazy danych](database.md).

[Powrót do README](../README.md)

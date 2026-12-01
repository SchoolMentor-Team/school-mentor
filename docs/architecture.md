# Architektura systemu

Aplikacja będzie oparta na architekturze klient–serwer. Frontend będzie komunikował się z backendem przez REST API, wykorzystując format JSON. Backend będzie jedyną częścią aplikacji z dostępem do [bazy PostgreSQL](database.md).

```mermaid
flowchart TD
    U[Użytkownik] --> F[React + TypeScript]
    F <-->|HTTP / JSON| B[Spring Boot REST API]
    B <--> P[(PostgreSQL)]
```

Backend będzie podzielony na pakiety funkcjonalne: `Auth`, `Users`, `Subjects`, `Tutors`, `Availability`, `Bookings`, `Reviews` i `Admin`. Kontrolery (`@RestController`) będą obsługiwały żądania HTTP, serwisy (`@Service`) logikę biznesową, a repozytoria Spring Data (`JpaRepository`) operacje bazodanowe. DTO oddzielą kontrakt API od encji JPA. Wstrzykiwanie zależności będzie realizowane przez konstruktor.

## Stos technologiczny

| Warstwa | Technologia | Zastosowanie |
| --- | --- | --- |
| Frontend | React + TypeScript | Komponenty interfejsu, formularze, listy, terminarz i komunikacja z API. |
| Backend | Spring Boot + Java 21 | REST API, logika biznesowa, uwierzytelnianie, autoryzacja i walidacja. |
| Baza danych | PostgreSQL | Konta, kategorie, oferty, terminy, rezerwacje i opinie. |
| Środowisko wykonawcze | Node.js | Uruchamianie narzędzi frontendowych. |
| Kontrola wersji | Git / GitHub | Historia zmian i przechowywanie kodu projektu. |

Planowane narzędzia pomocnicze:

- **Vite, React Router** – budowanie frontendu i nawigacja.
- **Spring Web (Spring MVC)** – kontrolery REST i obsługa żądań HTTP.
- **Spring Security + JWT** – uwierzytelnianie i autoryzacja.
- **Spring Data JPA + Hibernate** – dostęp do PostgreSQL i mapowanie obiektowo-relacyjne.
- **Jakarta Bean Validation** – walidacja DTO.
- **Flyway** – wersjonowanie schematu PostgreSQL, w tym indeksów częściowych i ograniczeń wykluczających.
- **Maven** – zarządzanie zależnościami i budowanie backendu.
- **springdoc-openapi / Swagger UI** – dokumentacja REST API.
- **JUnit 5, Mockito i Spring Boot Test** – testy jednostkowe i integracyjne backendu.
- **Vitest** – testy frontendu.

Backend będzie uruchamiany w środowisku JVM (Java 21). Dobór zgodnych wersji Spring Boot i bibliotek zostanie potwierdzony podczas implementacji.

## Planowana struktura repozytorium

```text
school-mentor/
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── types/
├── backend/
│   ├── pom.xml
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/pl/schoolmentor/
│   │   │   │   ├── SchoolMentorApplication.java
│   │   │   │   ├── config/
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── subjects/
│   │   │   │   ├── tutors/
│   │   │   │   ├── availability/
│   │   │   │   ├── bookings/
│   │   │   │   ├── reviews/
│   │   │   │   └── admin/
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       └── db/migration/
│   │   └── test/java/pl/schoolmentor/
├── docs/
│   ├── api.md
│   ├── architecture.md
│   ├── database.md
│   ├── development.md
│   ├── requirements.md
│   ├── security.md
│   └── ui.md
├── .gitignore
├── .env.example
└── README.md
```

## Dokumentacja technologii

- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Java](https://docs.oracle.com/en/java/javase/21/)
- [Spring Boot](https://docs.spring.io/spring-boot/)
- [Spring Security](https://docs.spring.io/spring-security/reference/)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [Maven](https://maven.apache.org/guides/)
- [PostgreSQL](https://www.postgresql.org/docs/)

[Powrót do README](../README.md)

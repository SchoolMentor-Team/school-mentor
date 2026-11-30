# Giełda korepetycji szkolnych

**Rodzaj projektu:** aplikacja internetowa (full-stack)  
**Status:** dokumentacja wstępna – projekt planowany do realizacji  
**Autorzy:** Leu Kuzmich, Aleksiej Fiedosow, Oleksandr Chub
**Wersja dokumentacji:** 1.1

## 1. Opis projektu

Giełda korepetycji szkolnych to aplikacja internetowa umożliwiająca uczniom wyszukiwanie korepetytorów według przedmiotów szkolnych, przeglądanie ich profili i opinii oraz rezerwowanie terminów zajęć za pomocą terminarza.

Korepetytorzy będą mogli tworzyć własne profile, określać nauczane przedmioty, udostępniać terminy zajęć oraz zarządzać rezerwacjami. Aplikacja będzie pośredniczyć w organizacji korepetycji, bez realizowania samych zajęć ani obsługi płatności.

## 2. Cel projektu

Głównym celem projektu jest uproszczenie procesu wyszukiwania korepetytorów i umawiania zajęć poprzez zgromadzenie najważniejszych informacji w jednym miejscu.

Cele szczegółowe:

- umożliwienie wyszukiwania korepetytorów według przedmiotów szkolnych;
- ułatwienie porównywania ofert na podstawie opisów, cen i ocen;
- umożliwienie rezerwowania dostępnych terminów;
- wyeliminowanie podwójnych rezerwacji tego samego terminu;
- umożliwienie wystawiania opinii po zakończonych zajęciach;
- praktyczne wykorzystanie technologii frontendowych, backendowych oraz relacyjnej i dokumentowej bazy danych.

## 3. Grupa docelowa i role użytkowników

| Rola          | Opis                                                   | Uprawnienia                                                                                        |
| ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Gość          | Osoba niezalogowana                                    | Przeglądanie kategorii, profili i publicznych opinii; rejestracja i logowanie.                     |
| Uczeń         | Zarejestrowany użytkownik poszukujący korepetycji      | Funkcje gościa, rezerwowanie i anulowanie własnych zajęć, historia rezerwacji, wystawianie opinii. |
| Korepetytor   | Zarejestrowany użytkownik oferujący zajęcia            | Zarządzanie własnym profilem, ofertą, dostępnością i rezerwacjami swoich zajęć.                    |
| Administrator | Osoba odpowiedzialna za utrzymanie porządku w systemie | Zarządzanie kategoriami, blokowanie kont i ukrywanie nieodpowiednich opinii.                       |

Na potrzeby pierwszej wersji konto będzie posiadało jedną rolę. Rola administratora nie będzie dostępna podczas publicznej rejestracji. Korepetytor nie musi być nauczycielem zatrudnionym w szkole.

## 4. Wymagania funkcjonalne – opis funkcji

Poniższe funkcje określają planowane zachowanie systemu. Identyfikatory umożliwiają powiązanie wymagań z testami akceptacyjnymi.

| ID  | Funkcja                           | Użytkownik                | Opis działania i reguły biznesowe                                                                                                                                                                                            |
| --- | --------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F01 | Rejestracja                       | Gość                      | Utworzenie konta z adresem e-mail, nazwą użytkownika, hasłem i wyborem roli ucznia lub korepetytora. System sprawdza poprawność danych i unikalność adresu e-mail.                                                           |
| F02 | Logowanie i wylogowanie           | Wszyscy posiadający konto | Uwierzytelnienie na podstawie e-maila i hasła. Po zalogowaniu użytkownik otrzymuje dostęp zgodny z rolą. Wylogowanie usuwa dane sesji po stronie klienta.                                                                    |
| F03 | Przeglądanie kategorii            | Wszyscy                   | Wyświetlenie listy przedmiotów, np. matematyka, język polski, fizyka i język angielski. Wybór kategorii otwiera listę korepetytorów oferujących dany przedmiot.                                                              |
| F04 | Wyszukiwanie i filtrowanie        | Wszyscy                   | Wyszukiwanie korepetytorów według nazwy oraz filtrowanie według przedmiotu i zakresu cen. Sortowanie według ceny lub średniej oceny. Brak wyników powoduje wyświetlenie odpowiedniego komunikatu.                            |
| F05 | Wyświetlanie profilu korepetytora | Wszyscy                   | Prezentacja nazwy, opisu, nauczanych przedmiotów, cen, średniej ocen, liczby opinii oraz dostępnych terminów. Dane prywatne, takie jak e-mail, nie są publiczne.                                                             |
| F06 | Zarządzanie profilem i ofertą     | Korepetytor               | Dodawanie i edycja własnego opisu, przedmiotów oraz cen za godzinę. Korepetytor nie może modyfikować profili innych osób.                                                                                                    |
| F07 | Zarządzanie dostępnością          | Korepetytor               | Dodawanie przyszłych, godzinnych terminów zajęć oraz usuwanie terminów niezarezerwowanych. Terminy jednego korepetytora nie mogą się nakładać.                                                                               |
| F08 | Rezerwacja zajęć                  | Uczeń                     | Wybór przedmiotu i wolnego terminu, sprawdzenie danych rezerwacji oraz jej zatwierdzenie. Backend ponownie sprawdza dostępność i zapisuje rezerwację w sposób atomowy. Zajęty termin nie może zostać zarezerwowany ponownie. |
| F09 | Przeglądanie rezerwacji           | Uczeń, korepetytor        | Wyświetlenie własnych nadchodzących i historycznych zajęć wraz z datą, przedmiotem, ceną, uczestnikami i statusem.                                                                                                           |
| F10 | Anulowanie rezerwacji             | Uczeń, korepetytor        | Anulowanie własnej przyszłej rezerwacji przed rozpoczęciem zajęć. Termin zostaje ponownie udostępniony, a anulowana rezerwacja pozostaje w historii.                                                                         |
| F11 | Oznaczenie zajęć jako zakończone  | Korepetytor               | Po upływie terminu korepetytor może oznaczyć swoje zarezerwowane zajęcia jako zakończone. Zajęcia anulowane nie mogą zostać zakończone.                                                                                      |
| F12 | Dodawanie opinii                  | Uczeń                     | Po zakończonych zajęciach uczeń może wystawić ocenę od 1 do 5 oraz opcjonalny komentarz. Na jedną rezerwację przypada maksymalnie jedna opinia.                                                                              |
| F13 | Przeglądanie opinii               | Wszyscy                   | Wyświetlanie publicznych opinii o korepetytorze, średniej arytmetycznej ocen oraz liczby ocen. Brak opinii jest oznaczany jako „Brak ocen”, a nie jako ocena 0.                                                              |
| F14 | Administracja                     | Administrator             | Dodawanie i edycja kategorii, dezaktywacja kategorii, blokowanie kont i ukrywanie opinii naruszających zasady. Operacje wymagają uprawnień administratora.                                                                   |

### 4.1. Szczegółowy przypadek użycia – rezerwacja korepetycji

**Aktor:** zalogowany uczeń.  
**Warunki początkowe:** konto jest aktywne, korepetytor posiada aktywną ofertę i wolny przyszły termin.

Przebieg podstawowy:

1. Uczeń wybiera kategorię przedmiotu.
2. System wyświetla listę korepetytorów.
3. Uczeń otwiera profil wybranego korepetytora.
4. System prezentuje dostępne terminy.
5. Uczeń wybiera przedmiot i termin oraz zatwierdza rezerwację.
6. Backend weryfikuje uprawnienia, dostępność terminu oraz poprawność oferty.
7. System zapisuje rezerwację i cenę obowiązującą w chwili jej dokonania.
8. Rezerwacja pojawia się w panelach obu uczestników, a termin przestaje być dostępny dla innych uczniów.

Przebiegi alternatywne:

- Użytkownik niezalogowany zostaje skierowany do logowania.
- Jeżeli termin został wcześniej zajęty, system odrzuca rezerwację i odświeża dostępność.
- Jeżeli termin już minął lub oferta została dezaktywowana, rezerwacja zostaje odrzucona.
- W przypadku błędu zapisu system nie potwierdza rezerwacji i wyświetla komunikat o niepowodzeniu.

**Warunek końcowy:** istnieje dokładnie jedna nowa aktywna rezerwacja wybranego terminu albo operacja nie zmienia stanu rezerwacji.

### 4.2. Statusy rezerwacji

| Status      | Znaczenie                                                            |
| ----------- | -------------------------------------------------------------------- |
| `CONFIRMED` | Rezerwacja została utworzona i potwierdzona automatycznie.           |
| `CANCELLED` | Rezerwacja została anulowana przed rozpoczęciem zajęć.               |
| `COMPLETED` | Korepetytor oznaczył zajęcia jako zakończone po upływie ich terminu. |

Dozwolone przejścia: `CONFIRMED → CANCELLED` oraz `CONFIRMED → COMPLETED`. Statusy końcowe nie podlegają dalszym zmianom w ramach MVP.

## 5. Wymagania niefunkcjonalne

| ID  | Obszar                | Wymaganie                                                                                                                                            |
| --- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| N01 | Bezpieczeństwo        | Hasła przechowywane wyłącznie jako bezpieczne skróty, np. Argon2id lub bcrypt.                                                                       |
| N02 | Autoryzacja           | Backend sprawdza rolę, aktywność konta oraz własność zasobów przy każdej chronionej operacji.                                                        |
| N03 | Walidacja             | Dane wejściowe są walidowane po stronie serwera; frontend zapewnia dodatkową walidację dla wygody użytkownika.                                       |
| N04 | Spójność danych       | Jednoczesne próby rezerwacji tego samego terminu nie mogą utworzyć dwóch aktywnych rezerwacji.                                                       |
| N05 | Responsywność         | Podstawowe funkcje dostępne na telefonach i komputerach, w tym przy szerokości ekranu 360 px.                                                        |
| N06 | Użyteczność           | Czytelne formularze, komunikaty błędów, stany ładowania i informacja o braku wyników.                                                                |
| N07 | Wydajność             | Docelowo odpowiedź typowego endpointu odczytu poniżej 1 s w lokalnym środowisku testowym przy 100 profilach i 10 równoległych klientach; pomiar p95. |
| N08 | Prywatność            | Minimalizacja danych osobowych; brak publicznego ujawniania adresów e-mail i haseł.                                                                  |
| N09 | Utrzymywalność        | Modularny kod TypeScript na frontendzie i Java na backendzie, podział na warstwy i dokumentacja API.                                                 |
| N10 | Dostępność interfejsu | Formularze z etykietami, obsługa klawiaturą i widoczny fokus elementów interaktywnych.                                                               |
| N11 | Konfiguracja          | Dane dostępowe i sekrety w zmiennych środowiskowych, poza repozytorium. W środowisku publicznym komunikacja przez HTTPS.                             |

Wymagania wydajnościowe są celami projektowymi, a nie wynikami przeprowadzonych pomiarów.

## 6. Stos technologiczny

| Warstwa                 | Technologia           | Zastosowanie                                                             |
| ----------------------- | --------------------- | ------------------------------------------------------------------------ |
| Frontend                | React + TypeScript    | Komponenty interfejsu, formularze, listy, terminarz i komunikacja z API. |
| Backend                 | Spring Boot + Java 21 | REST API, logika biznesowa, uwierzytelnianie, autoryzacja i walidacja.   |
| Relacyjna baza danych   | PostgreSQL            | Konta, kategorie, oferty, terminy i rezerwacje.                          |
| Dokumentowa baza danych | MongoDB               | Dokumenty opinii i ocen korepetytorów.                                   |
| Środowisko wykonawcze   | Node.js               | Uruchamianie narzędzi frontendowych.                                     |
| Kontrola wersji         | Git / GitHub          | Historia zmian i przechowywanie kodu projektu.                           |

Planowane narzędzia pomocnicze:

- **Vite, React Router** – budowanie frontendu i nawigacja.
- **Spring Web (Spring MVC)** – kontrolery REST i obsługa żądań HTTP.
- **Spring Security + JWT** – uwierzytelnianie i autoryzacja.
- **Spring Data JPA + Hibernate** – dostęp do PostgreSQL i mapowanie obiektowo-relacyjne.
- **Spring Data MongoDB** – dostęp do dokumentów opinii.
- **Jakarta Bean Validation** – walidacja DTO.
- **Flyway** – wersjonowanie schematu PostgreSQL, w tym indeksów częściowych i ograniczeń wykluczających.
- **Maven** – zarządzanie zależnościami i budowanie backendu.
- **springdoc-openapi / Swagger UI** – dokumentacja REST API.
- **JUnit 5, Mockito i Spring Boot Test** – testy jednostkowe i integracyjne backendu.
- **Vitest** – testy frontendu.

Backend będzie uruchamiany w środowisku JVM (Java 21). Dobór zgodnych wersji Spring Boot i bibliotek zostanie potwierdzony podczas implementacji.

## 7. Architektura systemu

Aplikacja będzie oparta na architekturze klient–serwer. Frontend będzie komunikował się z backendem przez REST API, wykorzystując format JSON. Dostęp do baz danych będzie możliwy wyłącznie za pośrednictwem backendu.

```mermaid
flowchart TD
    U[Użytkownik] --> F[React + TypeScript]
    F <-->|HTTP / JSON| B[Spring Boot REST API]
    B <--> P[(PostgreSQL)]
    B <--> M[(MongoDB)]
```

Backend będzie podzielony na pakiety funkcjonalne: `Auth`, `Users`, `Subjects`, `Tutors`, `Availability`, `Bookings`, `Reviews` i `Admin`. Kontrolery (`@RestController`) będą obsługiwały żądania HTTP, serwisy (`@Service`) logikę biznesową, a repozytoria Spring Data (`JpaRepository`, `MongoRepository`) operacje bazodanowe. DTO oddzielą kontrakt API od encji JPA i dokumentów MongoDB. Wstrzykiwanie zależności będzie realizowane przez konstruktor.

## 8. Projekt baz danych

### 8.1. PostgreSQL

| Tabela               | Najważniejsze pola                                                                                                 | Przeznaczenie                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| `users`              | `id`, `email`, `password_hash`, `display_name`, `role`, `is_active`, `created_at`                                  | Konta użytkowników.                     |
| `tutor_profiles`     | `user_id`, `description`                                                                                           | Dane profilowe korepetytorów.           |
| `subjects`           | `id`, `name`, `is_active`                                                                                          | Kategorie przedmiotów.                  |
| `tutor_subjects`     | `id`, `tutor_id`, `subject_id`, `hourly_rate`, `is_active`                                                         | Oferty korepetytorów i ceny za godzinę. |
| `availability_slots` | `id`, `tutor_id`, `starts_at`, `ends_at`                                                                           | Godzinne przedziały dostępności.        |
| `bookings`           | `id`, `student_id`, `slot_id`, `tutor_subject_id`, `price`, `status`, `created_at`, `cancelled_at`, `completed_at` | Rezerwacje i ich historia.              |

```mermaid
erDiagram
    USERS ||--o| TUTOR_PROFILES : posiada
    TUTOR_PROFILES ||--o{ TUTOR_SUBJECTS : oferuje
    SUBJECTS ||--o{ TUTOR_SUBJECTS : klasyfikuje
    TUTOR_PROFILES ||--o{ AVAILABILITY_SLOTS : udostepnia
    USERS ||--o{ BOOKINGS : rezerwuje
    AVAILABILITY_SLOTS ||--o{ BOOKINGS : dotyczy
    TUTOR_SUBJECTS ||--o{ BOOKINGS : okresla
```

Reguły integralności:

- Klucze główne w postaci UUID; klucze obce dla relacji między tabelami.
- Unikalny znormalizowany adres e-mail, nazwa kategorii oraz para korepetytor–przedmiot.
- Cena dodatnia, przechowywana jako `NUMERIC`, nie jako liczba zmiennoprzecinkowa.
- Terminy mają długość 60 minut; ograniczenie wykluczające nakładające się przedziały jednego korepetytora.
- Częściowy indeks unikalny na `bookings.slot_id` dla statusów `CONFIRMED` i `COMPLETED` zabezpiecza przed podwójną rezerwacją. Anulowane rezerwacje pozostają w historii.
- Rezerwacja i anulowanie wykonywane w transakcji PostgreSQL (`@Transactional` z menedżerem transakcji JPA) z blokadą pesymistyczną odpowiedniego terminu. Backend weryfikuje zgodność korepetytora terminu i oferty oraz zapobiega nakładaniu się aktywnych rezerwacji ucznia (serializacja operacji dla danego ucznia).
- Terminy z historią rezerwacji nie są fizycznie usuwane; niepotrzebne wolne terminy bez historii można usunąć, a pozostałe wycofać z dostępności przez dodatkowe pole `is_active`.
- Daty przechowywane jako `TIMESTAMPTZ`, prezentowane w strefie `Europe/Warsaw`.

### 8.2. MongoDB

Kolekcja `reviews` będzie przechowywać opinie. Przykładowy dokument (dane ilustracyjne):

```json
{
  "bookingId": "550e8400-e29b-41d4-a716-446655440000",
  "studentId": "550e8400-e29b-41d4-a716-446655440001",
  "tutorId": "550e8400-e29b-41d4-a716-446655440002",
  "rating": 5,
  "comment": "Zrozumiałe wyjaśnienie materiału.",
  "createdAt": "2026-11-30T10:00:00Z",
  "isHidden": false
}
```

MongoDB automatycznie nada dokumentowi `_id`. Pole `createdAt` będzie zapisywane jako BSON Date. Ocena będzie liczbą całkowitą od 1 do 5, komentarz opcjonalny (maksymalnie 1000 znaków). Unikalny indeks na `bookingId` uniemożliwi wielokrotne ocenienie jednej rezerwacji. Indeks na `tutorId` i `isHidden` usprawni pobieranie opinii. Średnia ocen będzie obliczana na podstawie nieukrytych dokumentów.

### 8.3. Uzasadnienie wykorzystania dwóch baz danych

PostgreSQL odpowiada za dane wymagające relacji, transakcji i silnej integralności, szczególnie rezerwacje. MongoDB odpowiada za niezależne dokumenty opinii i umożliwia elastyczne rozszerzanie ich struktury.

W projekcie o tej skali jedna relacyjna baza danych również byłaby wystarczająca. Wykorzystanie dwóch baz wynika z założonego stosu technologicznego oraz celu edukacyjnego, jakim jest poznanie dwóch modeli przechowywania danych.

PostgreSQL pozostaje źródłem prawdy o kontach i rezerwacjach. Przed zapisaniem opinii backend sprawdza w PostgreSQL, czy rezerwacja jest zakończona i należy do ucznia. Identyfikatory użytkowników i rezerwacji w MongoDB są referencjami logicznymi, nie kluczami obcymi. System nie zakłada wspólnej transakcji obu baz. Konta i rezerwacje powiązane z opiniami nie będą fizycznie usuwane w MVP. W razie niedostępności MongoDB operacja dodawania opinii zwróci błąd bez zmiany rezerwacji, a interfejs nie będzie przedstawiał niedostępnych ocen jako braku opinii.

## 9. Planowane REST API

Bazowy prefiks: `/api/v1`. Poniższe endpointy stanowią projekt kontraktu, nie opis istniejącej implementacji.

| Metoda | Endpoint                    | Funkcja                                 | Dostęp                       |
| ------ | --------------------------- | --------------------------------------- | ---------------------------- |
| POST   | `/auth/register`            | Rejestracja                             | Publiczny                    |
| POST   | `/auth/login`               | Logowanie                               | Publiczny                    |
| GET    | `/users/me`                 | Dane własnego konta                     | Zalogowany                   |
| GET    | `/subjects`                 | Lista kategorii                         | Publiczny                    |
| GET    | `/tutors`                   | Lista i filtrowanie korepetytorów       | Publiczny                    |
| GET    | `/tutors/{id}`              | Profil korepetytora                     | Publiczny                    |
| PATCH  | `/tutors/me`                | Edycja własnego profilu                 | Korepetytor                  |
| POST   | `/tutors/me/offers`         | Dodanie oferty                          | Korepetytor                  |
| PATCH  | `/tutors/me/offers/{id}`    | Edycja lub dezaktywacja oferty          | Korepetytor                  |
| GET    | `/tutors/{id}/availability` | Wolne terminy                           | Publiczny                    |
| POST   | `/availability`             | Dodanie terminu                         | Korepetytor                  |
| DELETE | `/availability/{id}`        | Usunięcie lub wycofanie wolnego terminu | Korepetytor                  |
| POST   | `/bookings`                 | Rezerwacja zajęć                        | Uczeń                        |
| GET    | `/bookings/me`              | Własne rezerwacje                       | Uczeń, korepetytor           |
| PATCH  | `/bookings/{id}/cancel`     | Anulowanie                              | Uczestnik rezerwacji         |
| PATCH  | `/bookings/{id}/complete`   | Zakończenie zajęć                       | Korepetytor danej rezerwacji |
| POST   | `/reviews`                  | Dodanie opinii                          | Uczeń                        |
| GET    | `/tutors/{id}/reviews`      | Publiczne opinie                        | Publiczny                    |
| POST   | `/admin/subjects`           | Dodanie kategorii                       | Administrator                |
| PATCH  | `/admin/subjects/{id}`      | Edycja lub dezaktywacja kategorii       | Administrator                |
| PATCH  | `/admin/users/{id}`         | Zmiana aktywności konta                 | Administrator                |
| PATCH  | `/admin/reviews/{id}`       | Zmiana widoczności opinii               | Administrator                |

Przykładowe żądanie rezerwacji: `POST /api/v1/bookings` z polami `slotId` i `tutorSubjectId`. Identyfikator ucznia pochodzi z uwierzytelnionej sesji, a cena z bazy danych, nie z danych przekazanych przez klienta.

Planowane kody odpowiedzi HTTP: `200` – sukces, `201` – utworzenie zasobu, `204` – sukces bez treści, `400` – niepoprawne dane, `401` – brak uwierzytelnienia, `403` – brak uprawnień, `404` – brak zasobu, `409` – konflikt (np. zajęty termin), `500` – nieoczekiwany błąd serwera, `503` – niedostępna zależność.

## 10. Projekt interfejsu użytkownika

| Widok                   | Zawartość                                                       |
| ----------------------- | --------------------------------------------------------------- |
| Strona główna           | Kategorie przedmiotów i wyszukiwarka.                           |
| Lista korepetytorów     | Karty profili, ceny, oceny, filtry i sortowanie.                |
| Profil korepetytora     | Opis, oferta, opinie, terminarz i przycisk rezerwacji.          |
| Rejestracja i logowanie | Formularze konta oraz komunikaty walidacyjne.                   |
| Panel ucznia            | Nadchodzące zajęcia, historia, anulowanie i wystawianie opinii. |
| Panel korepetytora      | Edycja profilu, oferty, terminarza i obsługa rezerwacji.        |
| Panel administratora    | Zarządzanie kategoriami, kontami i opiniami.                    |

## 11. Bezpieczeństwo i prywatność

Planowane jest uwierzytelnianie za pomocą krótkotrwałego tokenu JWT przekazywanego w nagłówku `Authorization: Bearer`. W MVP token będzie przechowywany w pamięci aplikacji frontendowej; odświeżenie strony może wymagać ponownego logowania. Wylogowanie usuwa token z pamięci klienta, a jego kopia pozostaje ważna do upływu terminu ważności. Backend będzie dodatkowo weryfikował aktywność konta.

Spring Security będzie weryfikował token JWT, rolę i aktywność konta. Hasła będą haszowane za pomocą `PasswordEncoder` (bcrypt lub Argon2id). System będzie stosował walidację DTO za pomocą Jakarta Bean Validation (`@Valid`), kontrolę dostępu na poziomie zasobów, parametryzowane zapytania, ograniczenie liczby prób logowania oraz ograniczoną konfigurację CORS. Komentarze będą wyświetlane jako tekst, bez wykonywania kodu HTML użytkownika. Hasła i tokeny nie będą zapisywane w logach.

Projekt szkolny będzie testowany z wykorzystaniem fikcyjnych danych. Publiczne wdrożenie dla rzeczywistych uczniów, w tym osób niepełnoletnich, wymagałoby dodatkowej analizy ochrony danych osobowych, zasad korzystania z platformy i bezpieczeństwa kontaktów. Projekt nie deklaruje pełnej zgodności prawnej na etapie dokumentacji wstępnej.

## 12. Planowana struktura repozytorium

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
├── .gitignore
├── .env.example
└── README.md
```

## 13. Uruchomienie projektu

Projekt znajduje się na etapie planowania. Instrukcja uruchomienia zostanie uzupełniona po utworzeniu aplikacji i ustaleniu wersji zależności. Planowane wymagania środowiskowe to JDK 21, Maven (lub Maven Wrapper), Node.js, npm, PostgreSQL oraz MongoDB. Konfiguracja Spring Boot w `application.yml` będzie odczytywać dane dostępowe do baz i sekret JWT ze zmiennych środowiskowych. Plik `.env.example` będzie zawierał przykładowe nazwy zmiennych konfiguracyjnych, bez rzeczywistych sekretów. Dokumentacja końcowa będzie obejmowała instalację zależności, konfigurację baz, migracje, dane demonstracyjne, uruchomienie obu części aplikacji i wykonanie testów.

## 14. Dokumentacja technologii

- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Java](https://docs.oracle.com/en/java/javase/21/)
- [Spring Boot](https://docs.spring.io/spring-boot/)
- [Spring Security](https://docs.spring.io/spring-security/reference/)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/)
- [Maven](https://maven.apache.org/guides/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [MongoDB](https://www.mongodb.com/docs/)

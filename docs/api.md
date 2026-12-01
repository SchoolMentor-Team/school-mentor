# Planowane REST API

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

Zobacz też [statusy rezerwacji](requirements.md#statusy-rezerwacji) i [zasady uwierzytelniania](security.md).

[Powrót do README](../README.md)

# Projekt bazy danych

PostgreSQL będzie jedyną bazą danych aplikacji. Flyway będzie wersjonował schemat, w tym ograniczenia i indeksy.

## Tabele i relacje

| Tabela | Najważniejsze pola | Przeznaczenie |
| --- | --- | --- |
| `users` | `id`, `email`, `password_hash`, `display_name`, `role`, `is_active`, `created_at` | Konta użytkowników. |
| `tutor_profiles` | `user_id`, `description` | Dane profilowe korepetytorów. |
| `subjects` | `id`, `name`, `is_active` | Kategorie przedmiotów. |
| `tutor_subjects` | `id`, `tutor_id`, `subject_id`, `hourly_rate`, `is_active` | Oferty korepetytorów i ceny za godzinę. |
| `availability_slots` | `id`, `tutor_id`, `starts_at`, `ends_at`, `is_active` | Godzinne przedziały dostępności. |
| `bookings` | `id`, `student_id`, `slot_id`, `tutor_subject_id`, `price`, `status`, `created_at`, `cancelled_at`, `completed_at` | Rezerwacje i ich historia. |
| `reviews` | `id`, `booking_id`, `rating`, `comment`, `created_at`, `is_hidden` | Oceny i komentarze po zajęciach. |

```mermaid
erDiagram
    USERS ||--o| TUTOR_PROFILES : posiada
    TUTOR_PROFILES ||--o{ TUTOR_SUBJECTS : oferuje
    SUBJECTS ||--o{ TUTOR_SUBJECTS : klasyfikuje
    TUTOR_PROFILES ||--o{ AVAILABILITY_SLOTS : udostepnia
    USERS ||--o{ BOOKINGS : rezerwuje
    AVAILABILITY_SLOTS ||--o{ BOOKINGS : dotyczy
    TUTOR_SUBJECTS ||--o{ BOOKINGS : okresla
    BOOKINGS ||--o| REVIEWS : ma
```

## Integralność rezerwacji i pozostałych danych

- Klucze główne w postaci UUID; klucze obce dla relacji między tabelami.
- Unikalny znormalizowany adres e-mail, nazwa kategorii oraz para korepetytor–przedmiot.
- Cena dodatnia, przechowywana jako `NUMERIC`, nie jako liczba zmiennoprzecinkowa.
- Terminy mają długość 60 minut; ograniczenie wykluczające nakładające się przedziały jednego korepetytora.
- Częściowy indeks unikalny na `bookings.slot_id` dla statusów `CONFIRMED` i `COMPLETED` zabezpiecza przed podwójną rezerwacją. Anulowane rezerwacje pozostają w historii.
- Rezerwacja i anulowanie wykonywane w transakcji PostgreSQL (`@Transactional` z menedżerem transakcji JPA) z blokadą pesymistyczną odpowiedniego terminu. Backend weryfikuje zgodność korepetytora terminu i oferty oraz zapobiega nakładaniu się aktywnych rezerwacji ucznia (serializacja operacji dla danego ucznia).
- Terminy z historią rezerwacji nie są fizycznie usuwane; niepotrzebne wolne terminy bez historii można usunąć, a pozostałe wycofać z dostępności przez pole `is_active`.
- Daty przechowywane jako `TIMESTAMPTZ`, prezentowane w strefie `Europe/Warsaw`.

## Opinie

- `reviews.booking_id` jest wymaganym, unikalnym kluczem obcym do `bookings.id`. Baza zagwarantuje maksymalnie jedną opinię na rezerwację, także przy równoczesnych próbach zapisu.
- Backend zapisze opinię w transakcji po sprawdzeniu, czy rezerwacja ma status `COMPLETED` i należy do zalogowanego ucznia. Uczeń zostanie powiązany z opinią przez `bookings.student_id`, a korepetytor przez ofertę wskazaną w `bookings.tutor_subject_id`.
- `rating` to wymagana liczba całkowita od 1 do 5, sprawdzana ograniczeniem `CHECK`. `comment` jest opcjonalny i ma limit 1000 znaków. Pole `is_hidden` domyślnie ma wartość `false`.
- Publiczna lista opinii, średnia ocen i liczba opinii uwzględnią wyłącznie widoczne wpisy. Interfejs pokaże „Brak ocen” po udanym odczycie, jeśli korepetytor nie ma widocznych opinii.
- Konta i rezerwacje powiązane z opiniami pozostaną w bazie w ramach MVP.

[Powrót do README](../README.md)

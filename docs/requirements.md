# Wymagania projektu

## Cel projektu

Głównym celem projektu jest uproszczenie procesu wyszukiwania korepetytorów i umawiania zajęć poprzez zgromadzenie najważniejszych informacji w jednym miejscu.

Cele szczegółowe:

- umożliwienie wyszukiwania korepetytorów według przedmiotów szkolnych;
- ułatwienie porównywania ofert na podstawie opisów, cen i ocen;
- umożliwienie rezerwowania dostępnych terminów;
- wyeliminowanie podwójnych rezerwacji tego samego terminu;
- umożliwienie wystawiania opinii po zakończonych zajęciach;
- praktyczne wykorzystanie technologii frontendowych, backendowych oraz relacyjnej bazy danych.

## Grupa docelowa i role użytkowników

| Rola          | Opis                                                   | Uprawnienia                                                                                        |
| ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Gość          | Osoba niezalogowana                                    | Przeglądanie kategorii, profili i publicznych opinii; rejestracja i logowanie.                     |
| Uczeń         | Zarejestrowany użytkownik poszukujący korepetycji      | Funkcje gościa, rezerwowanie i anulowanie własnych zajęć, historia rezerwacji, wystawianie opinii. |
| Korepetytor   | Zarejestrowany użytkownik oferujący zajęcia            | Zarządzanie własnym profilem, ofertą, dostępnością i rezerwacjami swoich zajęć.                    |
| Administrator | Osoba odpowiedzialna za utrzymanie porządku w systemie | Zarządzanie kategoriami, blokowanie kont i ukrywanie nieodpowiednich opinii.                       |

Na potrzeby pierwszej wersji konto będzie posiadało jedną rolę. Rola administratora nie będzie dostępna podczas publicznej rejestracji. Korepetytor nie musi być nauczycielem zatrudnionym w szkole.

## Wymagania funkcjonalne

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

### Szczegółowy przypadek użycia – rezerwacja korepetycji

**Aktor:** zalogowany uczeń.\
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

### Statusy rezerwacji

| Status      | Znaczenie                                                            |
| ----------- | -------------------------------------------------------------------- |
| `CONFIRMED` | Rezerwacja została utworzona i potwierdzona automatycznie.           |
| `CANCELLED` | Rezerwacja została anulowana przed rozpoczęciem zajęć.               |
| `COMPLETED` | Korepetytor oznaczył zajęcia jako zakończone po upływie ich terminu. |

Dozwolone przejścia: `CONFIRMED → CANCELLED` oraz `CONFIRMED → COMPLETED`. Statusy końcowe nie podlegają dalszym zmianom w ramach MVP.

## Wymagania niefunkcjonalne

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

[Powrót do README](../README.md)

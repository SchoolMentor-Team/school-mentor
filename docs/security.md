# Bezpieczeństwo i prywatność

Planowane jest uwierzytelnianie za pomocą krótkotrwałego tokenu JWT przekazywanego w nagłówku `Authorization: Bearer`. W MVP token będzie przechowywany w pamięci aplikacji frontendowej; odświeżenie strony może wymagać ponownego logowania. Wylogowanie usuwa token z pamięci klienta, a jego kopia pozostaje ważna do upływu terminu ważności. Backend będzie dodatkowo weryfikował aktywność konta.

Spring Security będzie weryfikował token JWT, rolę i aktywność konta. Hasła będą haszowane za pomocą `PasswordEncoder` (bcrypt lub Argon2id). System będzie stosował walidację DTO za pomocą Jakarta Bean Validation (`@Valid`), kontrolę dostępu na poziomie zasobów, parametryzowane zapytania, ograniczenie liczby prób logowania oraz ograniczoną konfigurację CORS. Komentarze będą wyświetlane jako tekst, bez wykonywania kodu HTML użytkownika. Hasła i tokeny nie będą zapisywane w logach.

Projekt szkolny będzie testowany z wykorzystaniem fikcyjnych danych. Publiczne wdrożenie dla rzeczywistych uczniów, w tym osób niepełnoletnich, wymagałoby dodatkowej analizy ochrony danych osobowych, zasad korzystania z platformy i bezpieczeństwa kontaktów. Projekt nie deklaruje pełnej zgodności prawnej na etapie dokumentacji wstępnej.

[Powrót do README](../README.md)

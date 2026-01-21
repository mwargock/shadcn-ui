# System Ankiet - Instrukcja Użytkownika

## Spis Treści
1. [Wprowadzenie](#wprowadzenie)
2. [Pierwsze Kroki](#pierwsze-kroki)
3. [Funkcje Systemu](#funkcje-systemu)
4. [Zarządzanie Ankietami](#zarządzanie-ankietami)
5. [Dystrybucja Ankiet](#dystrybucja-ankiet)
6. [Raporty i Analiza](#raporty-i-analiza)
7. [Administracja](#administracja)

## Wprowadzenie

System Ankiet to kompleksowe narzędzie do tworzenia, dystrybucji i analizy ankiet online. Umożliwia:
- Tworzenie ankiet z różnymi typami pytań
- Dystrybucję ankiet do odbiorców
- Zbieranie i analizę odpowiedzi
- Generowanie raportów i statystyk
- Zarządzanie uprawnieniami użytkowników

## Pierwsze Kroki

### Logowanie

1. Otwórz aplikację w przeglądarce
2. Wprowadź dowolny adres email
3. Wprowadź dowolne hasło
4. Kliknij "Zaloguj się"

**Tryb Demo**: W wersji demonstracyjnej możesz użyć dowolnych danych logowania. Pierwsze logowanie utworzy konto administratora.

### Panel Główny

Po zalogowaniu zobaczysz panel główny z:
- Statystykami ankiet (łącznie, aktywne, zakończone, szkice)
- Listą ostatnio utworzonych ankiet
- Szybkim dostępem do głównych funkcji

## Funkcje Systemu

### Role Użytkowników

System obsługuje cztery role:

1. **Administrator**
   - Pełny dostęp do wszystkich funkcji
   - Zarządzanie użytkownikami i uprawnieniami
   - Tworzenie, edycja i usuwanie ankiet
   - Dostęp do wszystkich raportów

2. **Edytor**
   - Tworzenie i edycja ankiet
   - Dystrybucja ankiet
   - Dostęp do raportów

3. **Przeglądający**
   - Tylko odczyt ankiet
   - Dostęp do raportów
   - Brak możliwości edycji

4. **Respondent**
   - Wypełnianie ankiet przez linki
   - Brak dostępu do panelu administracyjnego

## Zarządzanie Ankietami

### Tworzenie Nowej Ankiety

1. Kliknij "Ankiety" w menu bocznym
2. Kliknij przycisk "Utwórz ankietę"
3. Wypełnij szczegóły ankiety:
   - **Tytuł**: Nazwa ankiety (wymagane)
   - **Opis**: Krótki opis celu ankiety
   - **Kategoria**: General, HR, Operations, Marketing
   - **Data wygaśnięcia**: Opcjonalna data zakończenia

### Dodawanie Pytań

System obsługuje 7 typów pytań:

1. **Krótki tekst**: Jednoliniowa odpowiedź tekstowa
2. **Długi tekst**: Wieloliniowa odpowiedź tekstowa
3. **Wybór wielokrotny**: Wybór jednej opcji z listy
4. **Checkbox**: Wybór wielu opcji z listy
5. **Ocena**: Skala 1-5 gwiazdek
6. **Data**: Wybór daty z kalendarza
7. **Email**: Pole do wprowadzenia adresu email

#### Dodawanie Pytania

1. W edytorze ankiety kliknij "Dodaj pytanie"
2. Wprowadź treść pytania
3. Wybierz typ pytania
4. Dla pytań wielokrotnego wyboru/checkbox dodaj opcje
5. Zaznacz "Wymagane" jeśli odpowiedź jest obowiązkowa
6. Powtórz dla kolejnych pytań

### Import Pytań z JSON

Możesz zaimportować pytania z pliku JSON:

1. Przejdź do "Import pytań"
2. Wklej JSON lub prześlij plik
3. Kliknij "Parsuj JSON"
4. Sprawdź poprawność pytań
5. Kliknij "Zapisz i utwórz ankietę"

**Format JSON:**
```json
[
  {
    "question_text": "Jak się nazywasz?",
    "question_type": "text",
    "required": true
  },
  {
    "question_text": "Jak oceniasz naszą usługę?",
    "question_type": "rating",
    "required": true
  },
  {
    "question_text": "Które funkcje używasz?",
    "question_type": "checkbox",
    "options": ["Funkcja A", "Funkcja B", "Funkcja C"],
    "required": false
  }
]
```

### Zapisywanie Ankiety

- **Zapisz jako szkic**: Ankieta nie jest aktywna, można ją edytować
- **Zapisz i aktywuj**: Ankieta staje się aktywna i gotowa do dystrybucji

### Edycja Ankiety

1. Przejdź do listy ankiet
2. Kliknij ikonę ołówka przy ankiecie
3. Wprowadź zmiany
4. Zapisz ankietę

### Usuwanie Ankiety

1. Przejdź do listy ankiet
2. Kliknij ikonę kosza (tylko dla administratorów)
3. Potwierdź usunięcie

**Uwaga:** Usunięcie ankiety usuwa również wszystkie powiązane pytania i odpowiedzi.

## Dystrybucja Ankiet

### Tworzenie Listy Email

1. Przejdź do "Listy email"
2. Wprowadź adresy email (jeden na linię lub oddzielone przecinkami)
3. Lub prześlij plik CSV/TXT z adresami
4. Kliknij "Parsuj emaile"
5. Sprawdź poprawność adresów
6. Kliknij "Zapisz listę"

### Wysyłanie Ankiety

1. Przejdź do "Dystrybucja"
2. Wybierz ankietę z listy
3. Wybierz listę odbiorców
4. Kliknij "Dystrybuuj ankietę"

**Tryb Demo:** Emaile nie są faktycznie wysyłane. System generuje unikalne linki, które możesz skopiować i udostępnić ręcznie.

### Kopiowanie Linków

1. Po dystrybucji zobaczysz listę odbiorców
2. Kliknij "Kopiuj link" przy każdym odbiorcy
3. Udostępnij link respondentowi (email, komunikator, SMS)

### Śledzenie Statusów

System śledzi status każdego odbiorcy:
- **Oczekujący**: Link został utworzony, ale nie wysłany
- **Wysłany**: Link został wysłany (w trybie demo: utworzony)
- **Otwarty**: Respondent otworzył ankietę
- **Ukończony**: Respondent wypełnił ankietę
- **Wygasły**: Ankieta przekroczyła datę wygaśnięcia

## Raporty i Analiza

### Przeglądanie Raportów

1. Przejdź do "Raporty"
2. Wybierz ankietę z listy rozwijanej
3. System wyświetli:
   - Łączną liczbę odbiorców
   - Liczbę ukończonych ankiet
   - Wskaźnik ukończenia (%)
   - Szczegółową analizę każdego pytania

### Analiza Pytań

#### Pytania Wyboru (Multiple Choice, Rating)
- Wykres słupkowy z procentami
- Liczba odpowiedzi dla każdej opcji
- Procent wyboru każdej opcji

#### Pytania Checkbox
- Lista wszystkich wybranych opcji
- Liczba wyborów dla każdej opcji
- Procent respondentów, którzy wybrali każdą opcję

#### Pytania Tekstowe
- Lista wszystkich odpowiedzi (do 10 pierwszych)
- Łączna liczba odpowiedzi
- Możliwość przewijania wszystkich odpowiedzi

### Export Danych

1. W sekcji Raporty kliknij "Eksportuj CSV"
2. Plik CSV zostanie pobrany z:
   - Adresami email odbiorców
   - Statusami odpowiedzi
   - Datami ukończenia
   - Wszystkimi odpowiedziami na pytania

### Analiza w Excel

Po wyeksportowaniu CSV możesz:
1. Otworzyć plik w Excel/Google Sheets
2. Tworzyć własne wykresy i tabele przestawne
3. Filtrować i sortować dane
4. Przeprowadzać zaawansowane analizy

## Administracja

### Zarządzanie Użytkownikami

**Tylko dla administratorów**

1. Przejdź do "Panel admina"
2. Zobacz listę wszystkich użytkowników
3. Zmień rolę użytkownika z listy rozwijanej
4. Zmiany są zapisywane automatycznie

### Opisy Ról

- **Admin**: Pełny dostęp - zarządzanie użytkownikami, ankietami i wszystkimi funkcjami
- **Edytor**: Tworzenie, edycja i dystrybucja ankiet
- **Przeglądający**: Dostęp tylko do odczytu ankiet i raportów
- **Respondent**: Może tylko wypełniać ankiety przez linki

### Statystyki Systemu

Panel admina pokazuje:
- Łączną liczbę użytkowników
- Łączną liczbę ankiet
- Łączną liczbę odpowiedzi
- Liczbę aktywnych ankiet

## Najlepsze Praktyki

### Projektowanie Ankiet

1. **Bądź zwięzły**: Krótkie ankiety mają wyższy wskaźnik ukończenia
2. **Jasne pytania**: Unikaj wieloznaczności
3. **Logiczna kolejność**: Grupuj powiązane pytania
4. **Testuj**: Wypełnij ankietę samodzielnie przed wysłaniem
5. **Opcjonalne pytania**: Nie wszystkie pytania muszą być wymagane

### Dystrybucja

1. **Segmentacja**: Wysyłaj ankiety do odpowiednich grup
2. **Timing**: Wybierz odpowiedni czas wysyłki
3. **Follow-up**: Wyślij przypomnienie po kilku dniach
4. **Personalizacja**: Dodaj osobistą notatkę w emailu

### Analiza Danych

1. **Regularnie sprawdzaj**: Monitoruj odpowiedzi na bieżąco
2. **Szukaj wzorców**: Identyfikuj trendy w odpowiedziach
3. **Działaj na podstawie danych**: Wykorzystuj wyniki do podejmowania decyzji
4. **Udostępniaj wyniki**: Podziel się wnioskami z zespołem

## Rozwiązywanie Problemów

### Nie mogę się zalogować
- Sprawdź połączenie internetowe
- Wyczyść cache przeglądarki
- Spróbuj innej przeglądarki

### Dane znikają po zamknięciu przeglądarki
- Sprawdź ustawienia przeglądarki (cookies/localStorage)
- Nie używaj trybu incognito
- Utwórz backup danych (patrz INSTALACJA.md)

### Ankieta nie wyświetla się poprawnie
- Odśwież stronę (F5)
- Sprawdź konsolę przeglądarki (F12) w poszukiwaniu błędów
- Sprawdź, czy ankieta jest aktywna

### Link do ankiety nie działa
- Sprawdź, czy ankieta nie wygasła
- Sprawdź, czy ankieta jest aktywna
- Sprawdź, czy link został skopiowany poprawnie

## Wskazówki i Triki

### Skróty Klawiszowe
- **Ctrl/Cmd + S**: Zapisz (w edytorze ankiety)
- **Esc**: Zamknij modalne okna
- **Tab**: Nawigacja między polami

### Szybkie Akcje
- Kliknij dwukrotnie ankietę, aby ją edytować
- Użyj filtrów, aby szybko znaleźć ankiety
- Eksportuj dane regularnie jako backup

### Optymalizacja
- Używaj kategorii do organizacji ankiet
- Twórz szablony często używanych pytań (JSON)
- Regularnie archiwizuj zakończone ankiety

## Często Zadawane Pytania

**P: Czy mogę edytować ankietę po jej aktywacji?**
O: Tak, ale może to wpłynąć na już zebrane odpowiedzi. Zalecamy tworzenie nowej wersji ankiety.

**P: Ile ankiet mogę utworzyć?**
O: Nie ma limitu liczby ankiet w trybie demo.

**P: Czy dane są bezpieczne?**
O: Dane są przechowywane lokalnie w przeglądarce. Dla produkcyjnego użycia zalecamy konfigurację Supabase.

**P: Czy mogę używać systemu na wielu urządzeniach?**
O: Tak, ale dane nie są automatycznie synchronizowane. Użyj funkcji backup/restore lub skonfiguruj Supabase.

**P: Czy system działa offline?**
O: Tak, po pierwszym załadowaniu system działa offline. Dane są przechowywane lokalnie.

## Kontakt i Wsparcie

W przypadku pytań lub problemów:
- Sprawdź plik INSTALACJA.md
- Sprawdź konsolę przeglądarki (F12)
- Utwórz backup danych przed wprowadzaniem zmian

## Aktualizacje

System jest regularnie aktualizowany. Aby otrzymać najnowszą wersję:
1. Pobierz nowe pliki
2. Zastąp stare pliki
3. Zachowaj dane (localStorage)
4. Uruchom ponownie aplikację

---

**Wersja:** 1.0.0  
**Data:** 2025-12-11  
**Utworzone przez:** MGX Platform
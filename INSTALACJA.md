# Instrukcja Instalacji Systemu Ankiet na OneDrive

## Wymagania Systemowe

- Konto Microsoft OneDrive (osobiste lub biznesowe)
- Przeglądarka internetowa (Chrome, Firefox, Edge, Safari)
- Połączenie z internetem

## Opcja 1: Instalacja Plików Statycznych na OneDrive

### Krok 1: Przygotowanie Plików

1. Pobierz folder `dist` zawierający skompilowane pliki aplikacji
2. Zmień nazwę folderu `dist` na `system-ankiet`

### Krok 2: Upload do OneDrive

1. Zaloguj się do swojego konta OneDrive (https://onedrive.live.com)
2. Utwórz nowy folder o nazwie `Aplikacje` (jeśli jeszcze nie istnieje)
3. Wejdź do folderu `Aplikacje`
4. Przeciągnij i upuść folder `system-ankiet` do OneDrive
5. Poczekaj, aż wszystkie pliki zostaną przesłane

### Krok 3: Udostępnienie Aplikacji

1. Kliknij prawym przyciskiem myszy na folder `system-ankiet`
2. Wybierz "Udostępnij"
3. Kliknij "Każdy, kto ma link, może wyświetlać"
4. Skopiuj wygenerowany link

### Krok 4: Dostęp do Aplikacji

1. Wklej skopiowany link w przeglądarce
2. OneDrive wyświetli zawartość folderu
3. Kliknij na plik `index.html`, aby uruchomić aplikację

**Uwaga:** Ta metoda ma ograniczenia - OneDrive nie obsługuje bezpośredniego hostingu aplikacji webowych z routingiem.

## Opcja 2: Hosting Lokalny z Synchronizacją OneDrive (Zalecane)

### Wymagania Dodatkowe
- Node.js (wersja 18 lub nowsza)
- Aplikacja OneDrive Desktop zainstalowana na komputerze

### Krok 1: Instalacja Aplikacji OneDrive Desktop

1. Pobierz i zainstaluj aplikację OneDrive Desktop z:
   - Windows: https://www.microsoft.com/pl-pl/microsoft-365/onedrive/download
   - Mac: https://www.microsoft.com/pl-pl/microsoft-365/onedrive/download
2. Zaloguj się do swojego konta OneDrive
3. Wybierz folder synchronizacji (domyślnie: `C:\Users\[Użytkownik]\OneDrive`)

### Krok 2: Instalacja Systemu Ankiet

1. Skopiuj cały folder projektu `shadcn-ui` do folderu OneDrive:
   ```
   C:\Users\[Użytkownik]\OneDrive\system-ankiet
   ```

2. Otwórz Terminal/Wiersz polecenia w folderze projektu:
   ```bash
   cd C:\Users\[Użytkownik]\OneDrive\system-ankiet
   ```

3. Zainstaluj zależności:
   ```bash
   npm install -g pnpm
   pnpm install
   ```

### Krok 3: Uruchomienie Aplikacji

1. W terminalu uruchom serwer deweloperski:
   ```bash
   pnpm run dev
   ```

2. Aplikacja będzie dostępna pod adresem: `http://localhost:5173`

3. Otwórz przeglądarkę i przejdź do powyższego adresu

### Krok 4: Budowanie Wersji Produkcyjnej

1. Aby zbudować wersję produkcyjną:
   ```bash
   pnpm run build
   ```

2. Pliki produkcyjne zostaną utworzone w folderze `dist`

3. Aby przetestować wersję produkcyjną lokalnie:
   ```bash
   pnpm run preview
   ```

## Opcja 3: Deployment na Platformie Hostingowej (Najbardziej Zalecane)

Dla pełnej funkcjonalności zalecamy deployment na jednej z platform:

### Vercel (Darmowy)
1. Utwórz konto na https://vercel.com
2. Zainstaluj Vercel CLI:
   ```bash
   npm install -g vercel
   ```
3. W folderze projektu uruchom:
   ```bash
   vercel
   ```
4. Postępuj zgodnie z instrukcjami

### Netlify (Darmowy)
1. Utwórz konto na https://netlify.com
2. Przeciągnij folder `dist` na stronę Netlify
3. Aplikacja zostanie automatycznie wdrożona

### GitHub Pages (Darmowy)
1. Utwórz repozytorium na GitHub
2. Prześlij kod do repozytorium
3. W ustawieniach repozytorium włącz GitHub Pages
4. Wybierz branch i folder `dist`

## Struktura Danych

System używa `localStorage` przeglądarki do przechowywania danych:

- **Ankiety**: Wszystkie utworzone ankiety
- **Pytania**: Pytania przypisane do ankiet
- **Odpowiedzi**: Odpowiedzi użytkowników
- **Użytkownicy**: Informacje o użytkownikach
- **Odbiorcy**: Lista odbiorców ankiet

**Ważne:** Dane są przechowywane lokalnie w przeglądarce. Aby przenieść dane na inne urządzenie:

1. Otwórz Narzędzia Deweloperskie (F12)
2. Przejdź do zakładki "Application" > "Local Storage"
3. Skopiuj wszystkie klucze i wartości
4. Wklej je na nowym urządzeniu

## Backup Danych

### Ręczny Backup
1. Otwórz konsolę przeglądarki (F12)
2. Wpisz:
   ```javascript
   const backup = {};
   for (let i = 0; i < localStorage.length; i++) {
     const key = localStorage.key(i);
     backup[key] = localStorage.getItem(key);
   }
   console.log(JSON.stringify(backup));
   ```
3. Skopiuj wynik i zapisz w pliku tekstowym

### Przywracanie z Backupu
1. Otwórz konsolę przeglądarki (F12)
2. Wklej backup JSON
3. Wpisz:
   ```javascript
   const backup = {/* wklej tutaj backup */};
   Object.keys(backup).forEach(key => {
     localStorage.setItem(key, backup[key]);
   });
   ```

## Synchronizacja Między Urządzeniami

Ponieważ dane są przechowywane w `localStorage`, nie są automatycznie synchronizowane między urządzeniami. Aby synchronizować dane:

1. **Opcja A - Ręczna synchronizacja:**
   - Eksportuj dane z jednego urządzenia (backup)
   - Importuj na drugim urządzeniu

2. **Opcja B - Użyj Supabase (wymaga konfiguracji):**
   - Utwórz konto na https://supabase.com
   - Skonfiguruj projekt Supabase
   - Podłącz aplikację do Supabase (kliknij przycisk Supabase w aplikacji)

## Rozwiązywanie Problemów

### Aplikacja nie uruchamia się
- Sprawdź, czy Node.js jest zainstalowany: `node --version`
- Sprawdź, czy wszystkie zależności są zainstalowane: `pnpm install`
- Wyczyść cache: `pnpm store prune`

### Dane znikają po zamknięciu przeglądarki
- Sprawdź ustawienia przeglądarki - czy nie czyści cookies/localStorage
- Upewnij się, że nie używasz trybu incognito

### Błędy podczas budowania
- Usuń folder `node_modules` i `pnpm-lock.yaml`
- Zainstaluj ponownie: `pnpm install`
- Spróbuj ponownie: `pnpm run build`

## Wsparcie Techniczne

W przypadku problemów:
1. Sprawdź konsolę przeglądarki (F12) w poszukiwaniu błędów
2. Sprawdź plik `README.md` w projekcie
3. Zrestartuj serwer deweloperski

## Aktualizacje

Aby zaktualizować system:
1. Pobierz nową wersję plików
2. Zastąp stare pliki nowymi (zachowaj dane w localStorage)
3. Uruchom ponownie: `pnpm install && pnpm run dev`

## Bezpieczeństwo

- **Tryb Demo**: Obecna wersja to tryb demonstracyjny
- Dane są przechowywane tylko lokalnie
- Nie udostępniaj linków do ankiet publicznie bez odpowiedniego zabezpieczenia
- Regularnie twórz kopie zapasowe danych

## Licencja

System Ankiet - wersja demonstracyjna
Utworzony przez MGX Platform
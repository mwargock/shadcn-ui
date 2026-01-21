# Instrukcja Pobierania i Instalacji Systemu Ankiet

## 📦 Plik do Pobrania

Plik instalacyjny systemu znajduje się w lokalizacji:
```
/workspace/shadcn-ui/system-ankiet-instalacja.tar.gz
```

**Rozmiar pliku:** 1.4 MB

## 📥 Jak Pobrać Plik

### Metoda 1: Przez Edytor Plików MGX
1. W prawym górnym rogu kliknij przycisk **"Editor"**
2. W drzewie plików znajdź plik `system-ankiet-instalacja.tar.gz`
3. Kliknij prawym przyciskiem myszy na plik
4. Wybierz **"Download"** lub **"Pobierz"**

### Metoda 2: Przez Przycisk Share/Export
1. Kliknij przycisk **"Share"** w prawym górnym rogu
2. Wybierz **"Export"**
3. Pobierze się paczka ZIP ze wszystkimi plikami projektu
4. Rozpakuj i znajdź plik `system-ankiet-instalacja.tar.gz`

## 📂 Zawartość Archiwum

Archiwum zawiera:
- **dist/** - Skompilowana aplikacja gotowa do uruchomienia
- **src/** - Kod źródłowy aplikacji
- **public/** - Pliki statyczne (obrazy, ikony)
- **INSTALACJA.md** - Szczegółowa instrukcja instalacji
- **README_PL.md** - Pełna dokumentacja użytkownika
- **package.json** - Zależności projektu
- **Pliki konfiguracyjne** - vite.config.ts, tailwind.config.ts, itp.

## 🔧 Instalacja po Pobraniu

### Krok 1: Rozpakowanie
```bash
# Windows (PowerShell)
tar -xzf system-ankiet-instalacja.tar.gz

# Linux/Mac
tar -xzf system-ankiet-instalacja.tar.gz
```

### Krok 2: Instalacja Zależności
```bash
cd shadcn-ui
npm install -g pnpm
pnpm install
```

### Krok 3: Uruchomienie
```bash
# Tryb deweloperski
pnpm run dev

# Lub zbuduj wersję produkcyjną
pnpm run build
pnpm run preview
```

## 🌐 Instalacja na OneDrive

### Opcja A: Tylko Pliki Statyczne (Najprostsza)
1. Rozpakuj archiwum
2. Skopiuj folder **dist/** do OneDrive
3. Zmień nazwę na `system-ankiet`
4. Udostępnij folder i otwórz `index.html`

### Opcja B: Pełna Instalacja z Synchronizacją (Zalecana)
1. Rozpakuj archiwum do folderu OneDrive:
   ```
   C:\Users\[TwojaNazwa]\OneDrive\system-ankiet\
   ```
2. Otwórz Terminal w tym folderze
3. Zainstaluj zależności: `pnpm install`
4. Uruchom: `pnpm run dev`
5. Pliki będą automatycznie synchronizowane z OneDrive

## 📖 Dokumentacja

Po rozpakowaniu przeczytaj:
1. **INSTALACJA.md** - Szczegółowe opcje instalacji
2. **README_PL.md** - Kompletna instrukcja użytkowania

## ⚠️ Wymagania Systemowe

- **Node.js** 18 lub nowszy (dla opcji B)
- **Przeglądarka** Chrome, Firefox, Edge, Safari
- **OneDrive Desktop** (dla synchronizacji)
- **Połączenie internetowe** (tylko do instalacji zależności)

## 🆘 Pomoc

Jeśli masz problemy:
1. Sprawdź plik **INSTALACJA.md** - sekcja "Rozwiązywanie Problemów"
2. Upewnij się, że Node.js jest zainstalowany: `node --version`
3. Wyczyść cache: `pnpm store prune` i zainstaluj ponownie

## 🎯 Szybki Start

Dla niecierpliwych:
```bash
# 1. Rozpakuj
tar -xzf system-ankiet-instalacja.tar.gz

# 2. Wejdź do folderu
cd shadcn-ui

# 3. Zainstaluj
pnpm install

# 4. Uruchom
pnpm run dev

# 5. Otwórz w przeglądarce
# http://localhost:5173
```

---

**Powodzenia z instalacją! 🚀**

System jest w pełni funkcjonalny i gotowy do użycia.
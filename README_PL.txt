FLEXO RECIPE MANAGER — PROTOTYP PWA

Co jest w paczce:
- index.html, style.css, app.js — aplikacja
- manifest.json, sw.js — instalacja PWA i podstawowe działanie offline
- ORIGINAL_FARBY_CIEZAR.xlsx — kopia arkusza źródłowego, do referencji

WAŻNE: To prototyp, nie narzędzie zwalidowane produkcyjnie. Wprowadzone procenty bazowe z arkusza 466U: Rubine 14,4%, White 12%, CX3 64,8%, H2O 8,8% (pozostałe 0%). Masa bazowa 5,022 kg. Zweryfikuj te dane w arkuszu i w realnej recepturze. Obliczenia przy dodatkach są masowym bilansem składników. Program nie rekomenduje jeszcze składnika do korekty koloru na podstawie Lab.

JAK URUCHOMIĆ NA TELEFONIE (najprostsza metoda publikacji):
1. Na komputerze załóż konto GitHub (github.com) lub zaloguj się.
2. Utwórz nowe repozytorium. Nazwa np. flexo-adjuster. Jeśli chcesz udostępniać aplikację innym, repozytorium z kodem będzie publiczne; nie umieszczaj w nim poufnych danych, nazw klientów ani receptur.
3. Wgraj zawartość tego folderu (pliki, nie sam folder nadrzędny) do repozytorium: Add file > Upload files, przeciągnij pliki, Commit changes.
4. Repozytorium > Settings > Pages. W sekcji Build and deployment wybierz Deploy from a branch; Branch: main, folder: /(root); Save.
5. Poczekaj kilka minut. GitHub pokaże adres strony (zwykle https://NAZWA.github.io/flexo-adjuster/).
6. Otwórz ten adres na telefonie.
7. Android/Chrome: menu ⋮ > Install app lub Add to Home screen.
   iPhone/Safari: Share > Add to Home Screen.
8. Otwórz aplikację z ikonki. Po pierwszym uruchomieniu aplikacja może być dostępna offline.

OBSŁUGA:
- Nazwa receptury i masa bazowa są edytowalne.
- Zielone pola: procent receptury i kg dodane. Zmiany przeliczają masę i nowe procenty.
- Zapisz: zapisuje stan receptury w pamięci przeglądarki na tym urządzeniu.
- Reset dodatków: zeruje wpisane dodatki.
- Drukuj/PDF: użyj dialogu drukowania urządzenia/przeglądarki, wybierz zapis PDF.
- Eksport CSV: zapisuje tabelę do pliku CSV.
- Lab: zapisuje pomiar i notatkę w lokalnej historii urządzenia.

OGRANICZENIA:
- Dane są lokalne dla przeglądarki/urządzenia; nie ma synchronizacji ani kopii w chmurze.
- Nie kasuj danych przeglądarki, jeśli zależy Ci na zapisanej historii.
- Nie ma jeszcze importu Excel, kont użytkowników, współdzielenia, automatycznych rekomendacji korekt Lab ani pełnego modułu drukowania raportu.
- Zawsze zweryfikuj obliczenia na niezależnym przykładzie przed zastosowaniem produkcyjnym.
\n\nNAZWA I OZNACZENIE:\nNazwa aplikacji: FLEXO Recipe Manager\nOpis: System do zarządzania recepturami farb fleksograficznych\nAutor: Jakub S.\n
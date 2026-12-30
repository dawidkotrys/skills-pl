# Bramka w aplikacji Tauri: czego dev build nie potrafi

Dotyczy aplikacji desktopowej w Tauri. Scenariusz, którego środowisko bramki nie umie odtworzyć, wraca jako „bez werdyktu” i zjada czas właściciela bez żadnego sygnału. Znane ograniczenia:

- **Serwer MCP z podstawieniem ścieżki zasobów nie startuje pod `tauri dev` z worktree.**
  `app.path().resource_dir()` zawodzi, więc integracja zgłasza `RESOURCE_DIR_UNAVAILABLE`
  albo podobny błąd, a agent melduje, że jest niedostępna. Dotyczy **wyłącznie** serwerów,
  których argumenty niosą podstawienie ścieżki; pozostałe startują normalnie.
  **Konsekwencja:** scenariusz wymagający takiej integracji opieraj na narzędziu lokalnym
  (odczyt pliku, `bash`) albo odłóż do buildu produkcyjnego.
- **DevTools bywają za flagą.** Sprawdź w `package.json`, czy projekt ma osobne polecenie
  z `--features devtools` (np. `npm run tauri:dev`). Jeśli scenariusz każe cokolwiek
  odczytać z konsoli, odpal tę wersję, zanim wystawisz bramkę.
- **Tylko jedna instancja `tauri dev` naraz**, gdy port jest stały (`strictPort`). Dwie
  gałęzie do przetestowania to dwa przebiegi po kolei.
- **Cmd+R to nie restart aplikacji**, przeładowuje tylko warstwę front. Scenariusz
  o odzyskiwaniu po restarcie wymaga Cmd+Q i ponownego otwarcia.
- **Dev przejmuje globalne skróty i ubija MCP zainstalowanej aplikacji.** Jeśli właściciel
  rozmawia z Tobą przez terminal w wersji produkcyjnej tej aplikacji, uprzedź go albo ubij
  dev, gdy bramka się skończy.

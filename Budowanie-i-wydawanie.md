# Budowanie i wydawanie

Zastępuje strony [RO – budowanie](RO-7-Budowanie-i-Wydawanie) i
[R – budowanie](R-6-Budowanie) w sprawach repo, wersji i instalatora. Wiedza
o kompilacji z Teklą z tamtych stron nadal obowiązuje.

## Wymagania

- .NET Framework 4.8 SDK (`net48`, x64)
- Tekla Structures 2025 lokalnie (testy, licencja)
- Inno Setup 6 — tylko instalator
- Internet przy pierwszym buildzie (NuGet: `Tekla.Structures*` 2025.0.0)

## Budowanie

```
taskkill /F /IM HFTTeklaTools.exe        # jeśli działa - zamyka też program operatora
dotnet build HFTTeklaTools.csproj -c Debug -p:Platform=x64
"%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe" installer\setup.iss
```

- `-p:Platform=x64` wymagane — inaczej ścieżka wyjścia nie zgadza się z
  `setup.iss`.
- `bin\` nie jest w gicie — przed `ISCC` trzeba zbudować.
- `TSAppConfigPatcherTask` musi zostać w `.csproj`, inaczej
  `GetConnectionStatus()` zawsze zwraca `false`.
- Normalne przy każdym buildzie: `MSB3277` (konflikty wersji zależności
  Tekli) i `CS0618` w `NotchPilot` (przestarzały konstruktor atrybutów —
  ten sprawdzony na żywo).
- `MSB3027`/`MSB3021` = program uruchomiony, plik zablokowany.
- Sprawdź, że build się udał, zanim uruchomisz — nieudany build zostawia
  stary `.exe`.

## Instalator

`installer\setup.iss` instaluje tylko własne pliki do
`%LOCALAPPDATA%\Programs\HFTTeklaTools\` (obok starych programów, nowe
`AppId`), potem `fetch-dependencies.ps1` pobiera biblioteki Tekli z nuget.org
na komputerze użytkownika. Bibliotek Tekli nie ma ani w repo, ani w
instalatorze — EULA Trimble zabrania redystrybucji.

**Zainstalowana kopia to nie zbudowana.** Przebudowanie projektu nie
aktualizuje `%LOCALAPPDATA%\Programs\HFTTeklaTools\`.

## Wersja

Musi się zgadzać w **trzech** miejscach, bo `UpdateCheck` porównuje wersję
assembly z tagiem:

1. `<Version>` w `HFTTeklaTools.csproj`
2. `MyAppVersion` w `installer\setup.iss`
3. tag release na GitHubie

Release na GitHubie tworzy operator.

## Git

- `dev` — domyślna, robocza. `release` — potwierdzony kod. Obie chronione
  (PR wymagany, także dla admina).
- Zmiana: gałąź tematyczna → PR do `dev`. Wydanie: PR `dev → release`, tag na
  `release`.
- **Merge PR-ów klika operator** (klasyfikator auto mode blokuje merge przez
  API).
- `README.md` bez numerów rysunków (repo publiczne).
- Po każdej zmianie zachowania: zaktualizować tę wiki od razu po commicie w
  kodzie (`https://github.com/HoldFort-Bananza/HFT-Tekla-Tools-2025.wiki.git`,
  kopia robocza w `..\HFT Tekla Tools.wiki`). Wiki nie ma ochrony gałęzi —
  push prosto na `master`.

## Tryb konsolowy (bez GUI, tylko odczyt)

Automatyzacja nie klika w przyciski, więc `DiagRunner` RO i Stylu jest
trwałą częścią aplikacji. Log na `stdout` w cp1250 — czytać przez
`iconv -c -f cp1250 -t utf-8`.

```
HFTTeklaTools.exe --diag-active                      # RO: aktywny rysunek, wszystkie widoki, reguła „Usuń” w dry-run
HFTTeklaTools.exe --diag-mark "[Mark]"               # RO: otwiera rysunek po Mark, potem jak wyżej
HFTTeklaTools.exe --diag-notch                       # RO: geometria bryły, kandydat na wymiar wcięcia
HFTTeklaTools.exe --diag-dimension-style             # RO: styl/położenie istniejących wymiarów
HFTTeklaTools.exe --diag-notch-fill-dryrun "[Mark]"  # RO: co wstawiłby przycisk
HFTTeklaTools.exe --diag-find-candidates [plik]      # RO: skan modelu (> 1 h bez pliku)
HFTTeklaTools.exe --style-diag-active                # Styl: połączenie, zaznaczenie, katalogi i pliki .vi
HFTTeklaTools.exe --dump-style <nazwa>               # Styl: zawartość pliku .vi
HFTTeklaTools.exe --test-other-drawing               # Styl: SZUKA i PRZEŁĄCZA rysunki (w praktyce nieużywane)
```

Pozostałe przełączniki RO (`--diag-notch-match`, `--diag-notch-insert-dryrun`,
`--diag-notch-raw`, `--diag-view-objects`, `--diag-view-bounds`,
`--diag-connection`): [RO – diagnostyka](RO-6-Diagnostyka). Zakładka R nie ma
trwałego trybu konsolowego — [R – diagnostyka](R-7-Diagnostyka).

- Tryby z `"[Mark]"` **otwierają rysunek na ekranie operatora** — nie
  puszczać w trakcie jego testu.
- Nieznany przełącznik `--…` albo brak `[Mark]` kończy z kodem 1 i
  komunikatem (od 2026-10-19; dawniej uruchamiał GUI, które blokowało
  polecenie do timeoutu).

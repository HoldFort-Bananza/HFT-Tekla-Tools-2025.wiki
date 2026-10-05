# Mapa zmian: stare programy → HFT Tekla Tools

Strony `RO-*` i `R-*` oraz `AGENTS.md` zakładek opisują stare repo. Czytaj je
przez tę tabelę.

| W starej dokumentacji | Tutaj |
|---|---|
| `MainForm.cs` danego programu | `RoAxis\RoAxisTab.cs`, `RadiusMover\RadiusTab.cs`, `StyleChanger\StyleTab.cs` (`UserControl`, logika kliknięć bez zmian) |
| `RoAxisDimensionRemover.exe` / `RadiusDimensionMover.exe` / `StyleChanger.exe` | `HFTTeklaTools.exe` |
| `Program.cs` każdego programu | jeden `Program.cs` z przełącznikami obu `DiagRunner` |
| `--diag-active` Style Changera | `--style-diag-active` (konflikt nazwy z RO; przełączniki RO bez zmian) |
| `UpdateCheck.cs` per program, pasek nad przyciskiem | jeden `UpdateCheck.cs` (repo `HFT-Tekla-Tools-2025`), pasek nad zakładkami w `MainForm.cs` |
| `Activated` w każdym oknie | `MainForm` woła `RefreshState()` widocznej zakładki przy fokusie okna i zmianie zakładki |
| Radius: `FormClosing` zdejmuje zdarzenia Tekli | `Disposed` zakładki |
| log RO i Radius: `logs\session_<czas>.log` | RO: `logs\session_<czas>_ro.log`. Radius i Styl: tylko w oknie |
| `installer\` per program, osobne `AppId` | jeden `installer\`, nowe `AppId`, instalacja do `%LOCALAPPDATA%\Programs\HFTTeklaTools\` — **obok** starych programów |
| `bin\x64\Debug\net48\*.exe` śledzone w gicie | `bin\` ignorowany — przed `ISCC` trzeba zbudować |
| wersje, tagi, gałęzie (`main`, `dev`), release'y starych repo | [Budowanie i wydawanie](Budowanie-i-wydawanie) |
| linki do kodu na GitHubie starych repo | wskazują stan sprzed przeniesienia; ten sam kod jest w katalogu zakładki |

## Stan kopii kodu

- RO: PR #80 (`5b4132a`), zmergowany w starym repo jako `11d663a` bez
  różnic w plikach.
- Radius: `main` = `079f32f`.
- Style Changer: `dev` = `44f516f`.

## Stan kopii wiki

- RO: wiki `RO-Axis-Dimension-Remover`, commit `8842bc5`.
- Radius: wiki `Radius-Dimention-Mover`, commit `650a4d2`.
- Style Changer nie miał wiki — strona [Styl widoku](Styl-widoku) powstała
  z jego `AGENTS.md`.

Stare wiki zostają przy starych repo i nie są już aktualizowane.

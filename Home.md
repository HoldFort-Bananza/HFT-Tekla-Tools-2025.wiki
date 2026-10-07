# HFT Tekla Tools

Jedna aplikacja (`HFTTeklaTools.exe`) dla **Tekla Structures 2025**, po
jednej zakładce na narzędzie do rysunków. Zewnętrzny program WinForms, nie
wtyczka — łączy się przez Tekla Open API z uruchomioną Teklą. Złożona
2026-10-05 z trzech wcześniej osobnych programów; logika każdego skopiowana
1:1.

Stan na **2026-10-07, wydanie v0.2.0**. 2026-10-05 operator potwierdził przez
GUI na żywym rysunku, że **działają wszystkie trzy zakładki** (v0.1.0).

---

## Historia wersji

| Wersja | Data | Zmiana |
|---|---|---|
| v0.2.0 | 2026-10-07 | RO: krótszy wymiar wcięcia stoi bliżej rury niż dłuższy. Gdy wybrany rząd wypada za dłuższym wymiarem zachodzącym zakresem — najdalszy wolny rząd przed nim (≥ 5 mm papieru od części), a gdy go brak, krótszy zajmuje rząd dłuższego, a ten i dalsze rzędy w tę stronę idą o rząd dalej (`Fixed`). **Pierwszy raz program przesuwa istniejące wymiary Tekli.** Brama przeszła na trzech rysunkach. Szczegóły: `RoAxis\AGENTS.md`, NA DALEJ pkt 32 (PR #7) |
| v0.1.0 | 2026-10-05 | Trzy programy złożone w jedną aplikację z zakładkami, logika bez zmian |

---

## Zakładki

| Zakładka | Co robi | Dawny program | Dokumentacja |
|---|---|---|---|
| **RO – wymiary do osi** | „Posprzątaj wymiary”: kasuje wymiary do teoretycznej osi rury przy skośnym cięciu i wstawia wymiar wcięcia | RO Axis Dimension Remover 0.3.13 | [RO – start](RO-Home) |
| **Wymiary R** | Rozstawia wymiary promieni tak, żeby tekst nie kolidował z częścią i opisami | Radius Dimension Mover 1.11.0 | [R – start](R-Home) |
| **Styl widoku** | „Pokaż sąsiadów”: podmienia zaznaczonym widokom View Properties na wybrany styl `.vi` | Style Changer 0.1.0 | [Styl widoku](Styl-widoku) |

Strony `RO-*` i `R-*` to **dosłowne kopie** wiki starych programów — pisane
dla starych repo. Nazwy plików, `.exe`, przełączniki, wersje i instalator
tłumaczy [Mapa zmian](Mapa-zmian).

---

## ⚠️ Zanim cokolwiek zrobisz

- **Zakładka RO naprawdę kasuje.** `dryRun` w `RoAxisTab.CleanupButton_Click`
  jest `false`; `RoAxis\DiagRunner.cs` ma `dryRun: true` na sztywno, na
  zawsze. Każda zmiana reguły kasowania/wstawiania = nowa
  [brama bezpieczeństwa](RO-8-Brama-Bezpieczenstwa) od zera. Sprawdź `dryRun`
  wprost w kodzie, nie ufaj temu opisowi.
- **Wymiary R:** `Distance` jest w mm papieru, `ArcPoint*` w jednostkach
  modelu. Przed zmianą rozstawiania przeczytaj
  [Ślepe uliczki](R-4-Slepe-uliczki) — 18 podejść, które nie działają.
- **Styl widoku:** `Identifier.GUID` widoków to same zera — identyfikacja po
  `Identifier.ID`.
- Wszędzie: dane tylko z Tekla Open API, nigdy zrzuty ekranu ani piksele.

---

## Dla kogo jest ta dokumentacja

| Sytuacja | Strona |
|---|---|
| Przejmujesz projekt | ta strona → [Mapa zmian](Mapa-zmian) → start zakładki, którą ruszasz |
| Budujesz, wydajesz, robisz PR | [Budowanie i wydawanie](Budowanie-i-wydawanie) |
| Coś działa nie tak | [Tryb konsolowy](Budowanie-i-wydawanie#tryb-konsolowy-bez-gui-tylko-odczyt), potem [RO – diagnostyka](RO-6-Diagnostyka) / [R – diagnostyka](R-7-Diagnostyka) |

---

## Architektura w skrócie

| Plik | Zawartość |
|---|---|
| `Program.cs` | punkt wejścia: GUI albo tryb konsolowy `--diag-*` |
| `MainForm.cs` | okno z zakładkami; przy fokusie okna i zmianie zakładki woła `RefreshState()` widocznej zakładki; pasek nowszej wersji |
| `UpdateCheck.cs` | w tle sprawdza najnowszy release tego repo; bez internetu milczy |
| `RoAxis\` | `RoAxisTab`, `RoAxisDimensionService`, `NotchPilot`, `DiagRunner`, `TeklaWindowFocus` |
| `RadiusMover\` | `RadiusTab`, `RadiusDimensionService` |
| `StyleChanger\` | `StyleTab`, `StyleChangerService`, `DiagRunner` |
| `installer\` | Inno Setup + `fetch-dependencies.ps1` (biblioteki Tekli z nuget.org na komputerze użytkownika — EULA zabrania redystrybucji) |

Przestrzenie nazw zostały stare (`RoAxisDimensionRemover`,
`RadiusDimensionMover`, `StyleChanger`), żeby diff ze starym repo był
czytelny.

---

## Repozytorium

- Kod: [github.com/HoldFort-Bananza/HFT-Tekla-Tools-2025](https://github.com/HoldFort-Bananza/HFT-Tekla-Tools-2025)
- Instalator: [Releases](https://github.com/HoldFort-Bananza/HFT-Tekla-Tools-2025/releases) — aktualnie **v0.2.0**
- Pełna baza wiedzy (z numerami rysunków testowych): `AGENTS.md` w repo oraz
  `AGENTS.md` w katalogu każdej zakładki.
- Stare repo (`RO-Axis-Dimension-Remover`, `Radius-Dimention-Mover`,
  `Tekla-Style-Changer`) to archiwum — tylko do odczytu.

> Wiki jest osobnym repozytorium git. Aktualizuje się ją **od razu po**
> commicie w kodzie.

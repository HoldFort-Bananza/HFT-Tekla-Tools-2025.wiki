# Styl widoku

Zakładka podmienia zaznaczonym widokom styl (View Properties) jednym
kliknięciem. Zastępuje ręczne: zaznacz widok → View Properties → szukaj na
liście → zatwierdź. Kod: `StyleChanger\StyleTab.cs`,
`StyleChanger\StyleChangerService.cs`. Pełna historia: `StyleChanger\AGENTS.md`.

## Jak używać

1. W edytorze rysunku zaznacz widok albo dowolny obiekt w widoku (wymiar,
   część). Można kilka widoków naraz.
2. Na liście jest domyślnie `W_View_Railing_Neighbour`; można wybrać inny styl.
3. Kliknij **Pokaż sąsiadów**.
4. Log: `Gotowe - zastosowano styl "…" na N/M widok(ach).`

Program **nie** rozpoznaje, czy widok „ma sąsiada” — nakłada wybrany styl na
to, co zaznaczone. Heurystyka nie jest potrzebna (ustalone z operatorem).

## Jak to działa

| Krok | Kod | API |
|---|---|---|
| Lista stylów (raz na sesję) | `GetAvailableStyles` | `TeklaStructuresFiles.GetFileDictionaryByExtension("vi", modelPath)` |
| Widoki z zaznaczenia | `ResolveTargetViews` | `GetDrawingObjectSelector().GetSelected()`; obiekt to `View` albo `obj.GetView()`; deduplikacja po `Identifier.ID` |
| Nałożenie stylu | `ApplyStyleToViews` | `view.Attributes = new View.ViewAttributes(nazwa)` → `view.Modify()` → jedno `drawing.CommitChanges()` |

Niepowodzenie jednego widoku trafia do logu i nie przerywa pozostałych.

## Fakty o API (zmierzone)

- **Pliki stylu widoku to `*.vi`** w `attributes\` modelu i katalogach
  firmowych/projektowych (`PropertyFileDirectories`). Obok bywa `.vi.copt` —
  sidecar, nie ruszać.
- **`GetFileDictionaryByExtension` chce rozszerzenia BEZ kropki** (`"vi"`).
  Z kropką zwraca 0 wyników. Metoda statyczna, zwraca nazwa → pełna ścieżka.
- **`GetStandardPropertyFileDirectories()` jest `internal`** w 2025.0.0 mimo
  publicznej dokumentacji XML — zamiast niej
  `new TeklaStructuresFiles(modelPath).PropertyFileDirectories`.
- **`View.ViewAttributes(nazwa)`** — nazwa pliku bez rozszerzenia.
- **`Identifier.GUID` obiektów `View` to zawsze same zera.** Deduplikacja po
  GUID myliła dowolne dwa widoki z jednym — przy dwóch zaznaczonych
  zmieniał się tylko pierwszy. Naprawione kluczem `Identifier.ID`
  (unikalny w obrębie rysunku). **Nie używać GUID do identyfikacji widoków.**
- Zaznaczenie widoku w edytorze daje `obj is View == true`.

## Co zmienia `W_View_Railing_Neighbour`

Zmierzone pełnym zrzutem atrybutów przed i po kliknięciu: **tylko**
`ViewExtensionForNeighbourParts`, 0 → 50. `Scale`, `LocationBy`,
`FixedViewPlacing`, `PartialProfileOffset`, `DatumLevel` i reszta bez zmian.
Na rysunku pojawia się niebieska zakreskowana ramka rozszerzenia i
sąsiednia część. Wizualne „przesunięcie części” i nachodzenie rozszerzonej
ramki na sąsiedni widok to skutek większego widoku, nie błąd.

## Log zamiast etykiety

Wynik operacji zawsze trafia do logu (`SetResult`). Etykietę statusu
nadpisuje `RefreshState()` przy fokusie okna — Tekla na chwilę bierze fokus
przy `CommitChanges()`, więc sam sukces w etykiecie znikał bez śladu.

## Weryfikacja

- 2026-09-23 (Style Changer): trzy różne rysunki, w tym dwa zaznaczone
  widoki naraz — oba dostały rozszerzenie.
- 2026-10-05 (HFT Tekla Tools, GUI): dwa zaznaczone widoki → 2/2.

## Diagnostyka

```
HFTTeklaTools.exe --style-diag-active        # połączenie, zaznaczenie i jego atrybuty, katalogi i pliki .vi
HFTTeklaTools.exe --dump-style <nazwa>       # zawartość pliku .vi (odczyt)
HFTTeklaTools.exe --test-other-drawing       # SZUKA i PRZEŁĄCZA rysunki — w praktyce nieużywane
```

`DiagRunner` nigdy nie woła `Modify()` ani `CommitChanges()`.

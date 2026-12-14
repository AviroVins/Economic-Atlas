# Economic Atlas – instrukcje dla Claude Code

## Projekt
Atlas atrakcyjności ekonomicznej 18 miast wojewódzkich na podstawie GUS BDL.
Zespół: Mati (`AviroVins`), Maja (`majaszot`). **Termin całości (Lab 1–6): 2026-12-22.**

- **Zrobione:** pipeline danych (Lab 2–3): pobieranie BDL, przetwarzanie, kontrole, testy.
- **Do zrobienia:** domknięcie Lab 2, Lab 4 (eksperyment: prognoza wskaźnika, baseline vs metoda),
  Lab 5 (architektura, ADR, diagramy), Lab 6 (MVP jednego przypadku użycia od wejścia do wyniku).
- **Zakres MVP do 22.12:** UC-01 „porównanie miast według indeksu” – Python + pandas, PostgreSQL,
  interfejs CLI (Streamlit tylko jeśli starczy czasu).
- **Poza zakresem MVP** (nie implementuj bez wyraźnej prośby): mapa i PRG, Django REST, Vue,
  wdrożenie, wszystkie miasta Polski, logowanie użytkowników.

## Środowisko
- Windows, PowerShell, VS Code, Python 3.14 (przez `uv`), venv `.EA` (`.EA\Scripts\Activate.ps1`)
- Zależności: `requirements.txt`

## Struktura
| Ścieżka              | Zawartość                                              |
|----------------------|--------------------------------------------------------|
| `config/`            | `cities.json` (18 jednostek BDL), `indicators.json`    |
| `scripts/`           | pobieranie (BDL), przetwarzanie, kontrole jakości      |
| `data/raw/`          | surowe odpowiedzi API – NIE edytować ręcznie           |
| `data/processed/`    | wynik `prepare_data.py`                                |
| `data/test/`         | kopie testowe (błędna kopia, porównanie powtarzalności)|
| `docs/`              | dokumentacja laboratoriów                              |
| `docs/prompts/`      | treść promptów (P-XXX.md) – zapis pracy z agentem      |
| `tests/`             | pytest, dane syntetyczne, bez internetu                |
| `src/`               | (planowane) moduły MVP: indeks, prognoza, baza, CLI     |
| `results/lab4/`      | (planowane) wyniki eksperymentu Lab 4                   |
| `docs/decisions/`    | (planowane) ADR – decyzje architektoniczne              |
| `examples/lab6/`     | (opcjonalne) ćwiczenia z instrukcji – oddzielnie od kodu|

## Komendy
```powershell
python -m pytest
python scripts/prepare_data.py data/raw data/processed/observations.csv
python scripts/checks.py data/processed/observations.csv
```

## Zasady (obowiązkowe)
1. **Nie wykonuj operacji zapisu w git** (commit, push, merge, rebase, reset, zmiana gałęzi).
   Zmiany zatwierdza człowiek – historia commitów pokazuje, kto odpowiada za daną część.
2. **Nie wymyślaj faktów.** ID zmiennych BDL, limity API, licencje, źródła, cytaty i liczby
   tylko z rzeczywistego wyniku zapytania lub dokumentu. Czego nie da się sprawdzić –
   oznacz `**DO WERYFIKACJI:** ...` i wypisz w podsumowaniu.
3. **Brak danych ≠ 0.** Nie uzupełniaj braków bez jawnej decyzji opisanej w `docs/processing.md`.
4. Nie zmieniaj plików w `data/raw/`. Nowe pobrania zapisuj pod nowymi nazwami.
5. Pliki tekstowe zapisuj w **UTF-8** (polskie znaki). Nie używaj przekierowań `>` w PowerShellu
   do zapisu wyników – zapisuj z Pythona.
6. Nie zapisuj kluczy API ani haseł w repozytorium (klucz BDL tylko w `.env`).
7. Po każdej zmianie kodu uruchom `python -m pytest` i podaj wynik.
8. Rób tylko to, o co prosi prompt. Zmiany poza zakresem – zaproponuj, nie wykonuj.
9. Statusy w dokumentacji muszą odpowiadać faktom („potwierdzone” tylko z dowodem).
10. Błędne lub brakujące wejście → czytelny komunikat z przyczyną i niezerowy kod wyjścia
    (lub właściwy kod HTTP). Nigdy pusty raport ani fikcyjna wartość. Nie nadpisuj istniejących
    plików wynikowych bez jawnej decyzji.
11. Diagnostyka przez `logging` (stderr), wynik dla użytkownika na stdout / do pliku.
12. Nie dodawaj nowych zależności ani usług bez uzasadnienia; jeśli dodajesz – dopisz do `requirements.txt`.
13. Dla każdej zmiany zachowania podaj przypadek poprawny i co najmniej jeden błędny:
    dane wejściowe, polecenie, wynik oczekiwany i otrzymany (do opisu PR).

## Na koniec każdej sesji podaj
- listę zmienionych plików,
- co zostało sprawdzone automatycznie (komendy + wynik),
- co człowiek musi sprawdzić ręcznie przed commitem,
- elementy oznaczone DO WERYFIKACJI.

# Przetwarzanie danych

### Dobór narzędzi
- Źródło i format danych: API REST GUS BDL, odpowiedzi JSON
- Narzędzie główne: Python 3.14 + pandas (skrypty w `scripts/`)
- Dlaczego pasuje do tego źródła i zadania: powtarzalny skrypt, łatwe testy, późniejszy import do PostgreSQL
- Narzędzie pomocnicze (jeśli potrzebne): VS Code Data Wrangler do podglądu CSV
- Wynik zapisany w repozytorium: `data/processed/observations.csv`

## Kroki
| Krok | Operacja | Powód | Wpływ na dane |
|---|---|---|---|
| 1 | Spłaszczenie JSON do wierszy | format tabelaryczny | wiersz = jednostka-wskaźnik-rok |
| 2 | Ujednolicenie typów (year -> int, value -> liczba) | spójność typów | wartości nienumeryczne -> puste (liczba raportowana: non_numeric_values: 0) |
| 3 | Ograniczenie do 18 miast (po `unit_id`) | zakres projektu | odrzucone pozostałe powiaty (z 79772 do 3780) |
| 4 | Usunięcie identycznych duplikatów | klucz musi być unikalny | 0 duplikatów (duplicates_dropped: 0) |
| 5 | Agregacja 12 miesięcy do średniej rocznej; brak roku, gdy brakuje któregokolwiek miesiąca | stabilniejszy wskaźnik roczny i szereg czasowy dla Lab 4 | 12 wierszy miesięcznych stóp bezrobocia agregowanych do 1 wiersza rocznego `bezrobocie_rok` (monthly_to_annual_rows: 270; wszystkie 270 par miasto-rok mają komplet 12 miesięcy) |
| 6 | Flaga `is_missing`, bez uzupełniania braków | brak danych != 0 | puste wartości pozostają puste (missing_values: 0) |

## Kontrole jakości (automatyczne, `scripts/checks.py`)
| Kontrola | Warunek poprawności |
|---|---|
| Unikalny klucz | 0 powtórzeń (unit_id, indicator_code, year) |
| Znane jednostki | wszystkie unit_id należą do config/cities.json |
| Wartości nieujemne | 0 wartości < 0 |
| Spójność flagi braków | is_missing == value jest puste |

**Próba na błędnej kopii** (`data/test/observations-invalid.csv`):
- **Oczekiwany wynik:** naruszenia 3 rodzajów (powtórzony klucz, ujemna wartość, nieznana jednostka) i kod wyjścia 1.
- **Uzyskany wynik (2026-12-15, dane 2011–2025):** kod wyjścia `1`, wykryto `4` naruszenia (3 rodzaje błędów):
  - `powtórzony klucz: 062013761000/bezrobocie_rok/2011`
  - `powtórzony klucz: 062013761000/bezrobocie_rok/2011`
  - `nieznana jednostka: 000000000000`
  - `ujemna wartość: 062013761000/bezrobocie_rok/2012=-5.0`

## Podsumowanie jakości
| Kontrola | Wynik | Działanie lub ograniczenie |
|---|---|---|
| Liczba rekordów | records_raw: 79772 (14 plików, 5698 wartości na zmienną), records_after_city_filter: 3780, monthly_to_annual_rows: 270, records_final: 810 | 810 = 3 wskaźniki x 18 miast x 15 lat (2011–2025): 270 bezrobocie_rok + 270 wynagrodzenie_wzgledne + 270 podmioty_regon |
| Brakujące wartości | missing_values: 0 (non_numeric_values: 0); val = null w danych surowych dla 18 miast: 0 | 270/270 par miasto-rok z kompletem 12 miesięcy, więc reguła "niepełny rok = brak" nie zadziałała ani razu (patrz ograniczenie 6). Zmienne 461689–461691 kończą się w katalogu na 2025, ale zakres pobrania też kończy się na 2025 |
| Duplikaty | duplicates_dropped: 0 | Brak zduplikowanych rekordów w danych wejściowych |
| Zakresy i jednostki | Naruszeń: 0 (kod wyjścia 0) | checks.py: unikalny klucz, znane jednostki z config/cities.json, wartości nieujemne, spójność is_missing |
| Testy jednostkowe | `python -m pytest`: 4 passed | - |
| Powtarzalność przetwarzania (2026-12-15) | identyczne: SHA-256 obu plików `C8003F59CB56276B152CB4A43A0D9D0962221221DD12A8A85E020F60DB44734F`, `cmp` bez różnic, 811 wierszy (810 + nagłówek) w obu plikach | Procedura: kopia wyniku do `data/test/observations-run1.csv`, usunięcie `data/processed/observations.csv`, ponowne uruchomienie `prepare_data.py`, porównanie hashy |

## Ograniczenia
1. **Brak kwotowych danych o wynagrodzeniach w zł na poziomie miast**: W BDL na poziomie powiatów/miast na prawach powiatu (poziom 5) nie jest publikowane przeciętne miesięczne wynagrodzenie brutto w złotych (dostępne jest na poziomie podregionów NUTS 3 lub województw NUTS 2). Zamiast tego wykorzystano jedyny dostępny na poziomie 5 wskaźnik relatywny: przeciętne miesięczne wynagrodzenie brutto w relacji do średniej krajowej (`wynagrodzenie_wzgledne`, Polska=100, var_id: 64429).
2. **Agregacja roczna bezrobocia**: Stopa bezrobocia rejestrowanego w BDL publikowana jest w cyklu miesięcznym (`bezrobocie_01`–`bezrobocie_12`). W celu uzyskania spójnego szeregu rocznego na potrzeby indeksu wyliczono średnią arytmetyczną z 12 miesięcy (`bezrobocie_rok`). Zastosowano regułę konserwatywną: brak wartości w którymkolwiek miesiącu skutkuje brakiem wartości (`NaN`) dla całego roku.
3. **Zakres szeregu czasowego (2011–2025)**: 15 lat, kompletnych dla wszystkich trzech wskaźników i 18 miast (0 braków). Początek wyznacza dostępność miesięcznych stóp bezrobocia 461680–461691 (od 2011), koniec - zmienne 461689–461691 (październik–grudzień, do 2025) oraz 64429 i 60530 (do 2025). 15 punktów rocznych to nadal krótki szereg dla modeli prognostycznych (Lab 4).
4. **Jednostka `podmioty_regon`**: API zwraca `measureUnitName: "-"`; jednostka "podmioty na 10 tys. ludności" wynika z nazwy zmiennej w BDL; rząd wielkości wartości jest z nią zgodny. Katalog BDL podaje dla 60530 poziom 6, ale API zwraca dane dla poziomu 5 (dowód: `docs/audit/regon-60530-level5-2023.json`).
5. **Zielona Góra - połączenie z gminą wiejską od 1 stycznia 2015 (nieciągłość szeregu)**: dane BDL dla jednostki `020811462000` nie są przeliczone wstecz na nowe granice. Liczby (dane pobrane 2026-12-14 23:38 UTC):

   | Rok | bezrobocie_rok (%) | wynagrodzenie_wzgledne (PL=100) | podmioty_regon (na 10 tys.) |
   |---|---|---|---|
   | 2011 | 8.17 | 89.6 | 1342 |
   | 2012 | 8.56 | 89.5 | 1446 |
   | 2013 | 8.04 | 86.7 | 1497 |
   | 2014 | 7.62 | 89.4 | 1506 |
   | 2015 | 7.58 | 89.9 | 1509 |
   | 2016 | 5.38 | 91.4 | 1517 |
   | 2017 | 3.78 | 92.2 | 1529 |
   | 2018 | 3.39 | 91.4 | 1509 |
   | 2019 | 2.91 | 94.4 | 1552 |
   | 2020 | 3.43 | 94.4 | 1622 |
   | 2021 | 3.99 | 94.9 | 1689 |
   | 2022 | 3.06 | 96.4 | 1747 |
   | 2023 | 2.87 | 98.6 | 1812 |
   | 2024 | 2.98 | 100.6 | 1881 |
   | 2025 | 3.48 | 99.2 | 1922 |

   - **Bezrobocie - nieciągłość widoczna.** Miesięcznie: XII 2014 = 7.3%, I 2015 = 9.1%, czyli +1.8 pkt proc. - największy skok wśród 18 miast (mediana XII→I: +0.2, drugi Gorzów Wlkp. +0.5; rok wcześniej XII 2013→I 2014 w Zielonej Górze +0.7). Rocznie: 2014→2015 zmiana -0.04 pkt proc., najmniejszy spadek z 18 miast (mediana -1.20, zakres -2.15…-0.04). Wynik: średnia 2015 jest zawyżona względem trendu, a spadek 2015→2016 (-2.19, największa zmiana r/r Zielonej Góry w latach 2012–2025) częściowo odzwierciedla wygasanie efektu, a nie tylko poprawę rynku pracy.
   - **Podmioty REGON - możliwy efekt rozcieńczenia.** 2014→2015: +3 na 10 tys., najmniejszy przyrost z 18 miast (mediana +21.5, zakres +3…+91). Nie da się z samych danych rocznych oddzielić efektu zmiany granic od trendu.
   - **Wynagrodzenie względne - brak widocznej nieciągłości.** 2014→2015: +0.5 (mediana 18 miast +0.35, zakres -3.10…+3.10; 13. miejsce z 18 pod względem wartości bezwzględnej zmiany).
   - **Znaczenie dla Lab 4:** przy prognozach dla Zielonej Góry rok 2015 (a dla bezrobocia także 2015→2016) jest punktem strukturalnej zmiany; zalecane: zaczynać szereg uczący od 2015 albo dodać zmienną znacznikową dla zmiany granic i raportować błąd prognozy dla tego miasta osobno.
6. **Reguła "rok bez kompletu 12 miesięcy = brak" nie ma dowodu działania**: na prawdziwych danych 2011–2025 nie zadziałała ani razu (270/270 par miasto-rok kompletnych, missing_values: 0). Nie sprawdza jej też żaden test automatyczny: fixture `tests/fixtures/bdl_TEST_1.json` ma kod `TEST_ind`, a nie `bezrobocie_01`…`bezrobocie_12`, więc testy w `tests/test_pipeline.py` nie przechodzą przez agregację miesięczną; próba na błędnej kopii (`make_invalid_copy.py`) modyfikuje gotowy `observations.csv` (duplikat, wartość ujemna, nieznana jednostka) i również nie dotyczy agregacji. Obecnie poprawność reguły wynika wyłącznie z przeglądu kodu (`scripts/prepare_data.py`: `rok.loc[rok["n"] < 12, "value"] = NaN`). Do uzupełnienia: test z danymi syntetycznymi z 11 miesiącami dla jednego roku, oczekujący pustej wartości i `is_missing = True`.

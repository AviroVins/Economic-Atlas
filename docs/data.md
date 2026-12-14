# Dane

## Plan pozyskania danych
| Element | Ustalenie zespołu |
|---|---|
| Źródło lub sposób pomiaru | GUS - Bank Danych Lokalnych, API REST (`bdl.stat.gov.pl/api/v1`) |
| Właściciel danych | Główny Urząd Statystyczny |
| Zakres danych | 18 miast wojewódzkich (poziom: powiat/miasto na prawach powiatu), 3 wskaźniki w danych przetworzonych: `bezrobocie_rok` (z 12 zmiennych miesięcznych 461680–461691), `wynagrodzenie_wzgledne` (64429), `podmioty_regon` (60530) |
| Okres i częstotliwość | 2011–2025 (roczne; bezrobocie publikowane miesięcznie i agregowane do roku); do 2026-11 zakres wynosił 2019–2023 |
| Jednostka obserwacji | miasto-rok-wskaźnik |
| Dobór obserwacji i liczebność próby | wszystkie 18 jednostek, wszystkie dostępne lata z wybranego zakresu |
| Sposób pobrania | `python scripts/fetch_bdl.py --years 2011-2025 --force` (parametry: `--years 2011-2025`, `unit-level 5`; `--force` nadpisuje pliki z wersji 2019–2023, która pozostaje w historii gita); pobrano 14 plików `bdl_*.json` do `data/raw/` (56 zapytań, 4 strony na zmienną, 0 odpowiedzi 429): 2026-12-14 23:38:06–23:38:56 UTC. Wcześniejsze pobrania: próbka: 2026-11-02 (22:56 UTC); pełny zestaw 2019–2023: 2026-11-02 23:00-23:05 UTC = 2026-11-03 czasu lokalnego - stąd dwie daty w dokumentacji |
| Limit, koszt lub uprawnienia | bezpłatnie, klucz opcjonalny; limity anonimowe 5/1 s, 100/15 min, 1000/12 h, 10 000/7 dni (Opis metod API BDL v1, sekcja 2.3; kopia: docs/audit/Opis_metod_API_BDL_v1.pdf) |
| Licencja i zasady publikacji | brak licencji typu CC/ODbL; obowiązują Regulamin korzystania z usługi (sekcja 3 "Opisu metod API BDL v1") i strona Copyright GUS (https://stat.gov.pl/copyright) - publikacja dozwolona pod warunkiem podania źródła: "Źródło: GUS, Bank Danych Lokalnych" przy każdym wskaźniku i w README; indeks i interpretacje oznaczamy jako własne opracowanie na danych GUS. Sprawdzono: 2026-12-15 |
| Osoba odpowiedzialna za pozyskanie | Maja |
| Plan awaryjny | zawęzić do wspólnych wskaźników; dane z plików eksportu BDL (CSV) zamiast API |

## Tabela źródeł
| Źródło | Co można pobrać? | Czy odpowiada potrzebom? | Dowód sprawdzenia | Braki lub ryzyko |
|---|---|---|---|---|
| GUS BDL API | wskaźniki dla powiatów/miast | tak | data/raw/sample.json | limity, poziom terytorialny |
| Geoportal / PRG - Państwowy Rejestr Granic (drugie źródło; wydawca: GUGiK), usługa WFS `https://mapy.geoportal.gov.pl/wss/service/PZGIK/PRG/WFS/AdministrativeBoundaries` | granice administracyjne jako warstwy WFS 2.0.0, m.in. `ms:A01_Granice_wojewodztw`, `ms:A02_Granice_powiatow` (także `ms:A00_Granice_panstwa`, `ms:A03_Granice_gmin`, `ms:A04_Granice_miast`); łącznie 52 warstwy w odpowiedzi GetCapabilities | obsługuje R6 (mapa) - poza zakresem MVP do 2026-12-22 | `docs/audit/prg-getcapabilities.xml` - GetCapabilities (service=WFS, request=GetCapabilities), 2026-12-15, HTTP 200, `Content-Type: text/xml; charset=UTF-8`, poprawny XML (`wfs:WFS_Capabilities`, wersja 2.0.0) | format GML (outputFormat w odpowiedzi: wyłącznie warianty GML 2.1.2/3.1.1/3.2) - wymaga konwersji do GeoJSON; układ współrzędnych EPSG:2180 (DefaultCRS wszystkich warstw) - wymaga transformacji do WGS84 dla mapy webowej; brak informacji o limitach w odpowiedzi usługi |

## Opis wybranego źródła
| Element | Wynik sprawdzenia |
|---|---|
| Źródło i właściciel | GUS, BDL |
| Link lub sposób dostępu | https://bdl.stat.gov.pl/api/v1 + dokumentacja Swagger |
| Wymaganie, które źródło obsługuje | R1, R2 |
| Data pobrania | próbka: 2026-11-02 (22:56 UTC); pełny zestaw: 2026-11-02 23:00-23:05 UTC = 2026-11-03 czasu lokalnego - stąd dwie daty w dokumentacji. Aktualny zestaw 2011–2025 (14 plików): 2026-12-14 23:38 UTC = 2026-12-15 czasu lokalnego - stąd data 2026-12-15 przy porównaniu z poprzednim pobraniem i audytach w tym dokumencie |
| Format i kodowanie | JSON, UTF-8 |
| Liczba rekordów w próbce | 380 rekordów jednostek (totalRecords=380, 4 strony w pages, 380 wartości val dla roku 2023) |
| Nazwy pól i ich znaczenie | Opakowanie: `indicator` (definicja wskaźnika), `years_requested` (żądane lata), `pages` (strony z API: `request_url`, `retrieved_at`, `rate_limit_headers`, `response`). Odpowiedź API: `totalRecords`, `links`, `variableId`, `measureUnitId`, `aggregateId`, `lastUpdate`, `results` (`id` - 12-znakowy kod jednostki BDL, `name` - nazwa powiatu/miasta, `values` z polami `year` - rok, `val` - wartość wskaźnika, `attrId` - identyfikator atrybutu/jakości); szczegółowe znaczenia do potwierdzenia w dokumentacji BDL |
| Format dat i jednostki | rok jako tekst "2023" (typ str); jednostka miary: % (measureUnitId=50) |
| Brakujące wartości lub rekordy | 0 wartości null na 380 obserwacji w próbce; brak brakujących rekordów. Pełny zestaw 2011–2025: 79772 wartości we wszystkich jednostkach (5698 na zmienną; 380 jednostek x 15 lat = 5700, czyli 2 pary jednostka-rok poza naszymi 18 miastami nie mają wpisu), 3780 wartości dla 18 miast, 0 wartości null |
| Limit zapytań, klucz i koszt | Dostęp bezpłatny, klucz opcjonalny. Limity anonimowe: 5/1 s, 100/15 min, 1000/12 h, 10 000/7 dni; z kluczem rejestrowanym: 10/1 s, 500/15 min, 5000/12 h, 50 000/7 dni (Opis metod API BDL v1, sekcja 2.3, api.stat.gov.pl; kopia: docs/audit/Opis_metod_API_BDL_v1.pdf). Klucz to 36-znakowy ciąg z formularza rejestracyjnego, przekazywany w nagłówku X-ClientId; w projekcie trzymany w .env (poza repozytorium). Pełne pobranie (14 zmiennych x 4 strony, 56 zapytań; 2026-12-15 bez żadnej odpowiedzi 429) mieści się w limicie anonimowym. Zaobserwowane empirycznie: po przekroczeniu limitu serwer zwraca 429 z nagłówkiem Retry-After w formacie "N sek" (np. "140 sek"), obsłużone w scripts/bdl_client.py; regulamin API tego zachowania nie opisuje. Sprawdzono: 2026-12-15. |
| Licencja i ograniczenia wykorzystania | GUS nie publikuje dla BDL licencji typu CC/ODbL. Obowiązują dwa dokumenty: (1) Regulamin korzystania z usługi (sekcja 3 "Opisu metod API BDL v1") - dostęp bezpłatny, korzystanie z usługi oznacza akceptację regulaminu, zakaz działań mogących przeciążyć system, GUS nie odpowiada za utracone korzyści ani za skutki korzystania niezgodnego ze specyfikacją techniczną; regulamin nie ogranicza ponownego wykorzystania ani zastosowań komercyjnych. (2) Strona Copyright GUS (https://stat.gov.pl/copyright) - GUS nie zgłasza zastrzeżeń do kopiowania plików i stron, sporządzania wydruków i linkowania pod warunkiem podania źródła, i nie odpowiada za opracowania osób trzecich zmieniające jego dane. Wniosek dla projektu: dane można publikować w aplikacji, z adnotacją "Źródło: GUS, Bank Danych Lokalnych" przy każdym wskaźniku i w README; indeks i interpretacje oznaczamy jako własne opracowanie na danych GUS, a nie oficjalny wskaźnik GUS. Sprawdzono: 2026-12-15. |
| Próba ponownego pobrania | (1) wykonano; wynik: zawartość odpowiedzi API (response) w 100% identyczna (zgodność payloadu), różnią się wyłącznie znaczniki czasu retrieved_at w metadanych. (2) 2026-12-15: porównano wartości dla 18 miast i lat 2019–2023 z pobrania 2026-11-02/03 z pobraniem 2026-12-15 (13 zmiennych, klucz zmienna-jednostka-rok): 1170 porównanych wartości, 0 rozbieżności `val`, 0 rozbieżności `attrId`, 0 brakujących w nowym pobraniu - GUS nie zrewidował żadnej wartości w tym okresie; dodatkowo REGON (60530): 270 wartości 2011–2025 z pobrania 2026-12-14 23:35 UTC vs 23:38 UTC - 0 rozbieżności |
| Brakujące dane | 0 braków w próbce dla roku 2023 (380/380 wypełnionych wartości val). `data/processed/observations.csv` (2011–2025): 810 rekordów (3 wskaźniki x 18 miast x 15 lat), missing_values: 0; bezrobocie: 270/270 par miasto-rok z kompletem 12 miesięcy |
| Plan awaryjny | eksport CSV z BDL |
| Wybrany pomysł realizacji | skrypt Python pobierający dane z API + przetwarzanie pandas |
| Odrzucony pomysł i powód | ręczne pobieranie plików z portalu (niepowtarzalne); objęcie wszystkich miast Polski - brak sprawdzonych, porównywalnych wskaźników dla wszystkich jednostek i zbyt duży zakres na pierwszą wersję; rozszerzenie po uruchomieniu MVP |

## Sprawdzenie ID w BDL
| ID zmiennej | Nazwa zwrócona przez API | Poziom (level) | Jednostka miary | Dostępne lata | Status weryfikacji |
|---|---|---|---|---|---|
| 461680 | styczeń - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461681 | luty - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461682 | marzec - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461683 | kwiecień - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461684 | maj - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461685 | czerwiec - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461686 | lipiec - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461687 | sierpień - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461688 | wrzesień - stopa bezrobocia rejestrowanego | 5 | % | 2011–2026 | Zgodny (oczekiwano poziom 5, %) |
| 461689 | październik - stopa bezrobocia rejestrowanego | 5 | % | 2011–2025 | Zgodny (oczekiwano poziom 5, %) |
| 461690 | listopad - stopa bezrobocia rejestrowanego | 5 | % | 2011–2025 | Zgodny (oczekiwano poziom 5, %) |
| 461691 | grudzień - stopa bezrobocia rejestrowanego | 5 | % | 2011–2025 | Zgodny (oczekiwano poziom 5, %) |
| 64429 | przeciętne miesięczne wynagrodzenia brutto w relacji do średniej krajowej (Polska=100) | 5 | % | 2002–2025 | Zgodny (oczekiwano poziom 5, %) |
| 60530 | podmioty wpisane do rejestru REGON na 10 tys. ludności | katalog: 6; API zwraca dane dla unit-level 5 | API: `measureUnitName: "-"` (opisowo: podmioty na 10 tys. ludności) | 2002–2025 | Zgodny dla poziomu 5 - patrz audyt REGON niżej |

### Audyt REGON (zmienna 60530), 2026-12-15
- **Rozbieżność:** katalog BDL (`GET https://bdl.stat.gov.pl/api/v1/variables/60530?format=json&lang=pl`, HTTP 200) podaje `level: 6` (gminy), a API zwraca dane dla jednostek poziomu 5. Katalog wskazuje najniższy dostępny szczebel, nie jedyny. Dowód metadanych: `docs/audit/regon-60530-variable.json`.
- **Zapytanie testowe:** `GET https://bdl.stat.gov.pl/api/v1/data/by-variable/60530?format=json&lang=pl&unit-level=5&year=2023&page=0&page-size=100` przez `scripts/bdl_client.py`; HTTP 200, `totalRecords: 380`, `measureUnitId: 1`, `aggregateId: 1`; pobrano 2026-12-14 23:34 UTC. Dowód: `docs/audit/regon-60530-level5-2023.json`.
- **Wynik:** wartości dla miast na prawach powiatu są dostępne (na stronie 0 m.in. Kraków 2195, Katowice 1975, Gorzów Wielkopolski 1629, Zielona Góra 1812 za 2023). Zmienna dopisana do `config/indicators.json` jako `podmioty_regon` (`higher_is_better`); w pełnym pobraniu 2011–2025 komplet: 18 miast x 15 lat = 270 wartości, 0 braków.
- **Jednostka:** jednostka "podmioty na 10 tys. ludności" wynika z nazwy zmiennej w BDL ("podmioty wpisane do rejestru REGON na 10 tys. ludności"), bo API zwraca `measureUnitName: "-"`; rząd wielkości wartości (dla 18 miast: 1414–2969 w 2023, 1065–3209 w latach 2011–2025) jest z nią zgodny.

### Rozważone i odrzucone wskaźniki dodatkowe (2026-12-15)
Audyt katalogu: `docs/audit/dochody.txt` (hasło "dochody"), `docs/audit/migracje.txt` (hasło "saldo migracji").
| ID | Nazwa (z API) | Jednostka | Decyzja |
|---|---|---|---|
| 196566 | dochody razem | zł | odrzucone |
| 60504 | dochody własne | zł | odrzucone |
| 149135 | dochody własne - udziały w podatkach stanowiących dochody budżetu państwa podatek dochodowy od osób fizycznych | zł | odrzucone |
| 149134 | dochody własne - udziały w podatkach stanowiących dochody budżetu państwa podatek dochodowy od osób prawnych | zł | odrzucone |
| 1649965 | udziały w podatkach stanowiących dochody budżetu państwa razem | zł | odrzucone |
| 202545 | saldo migracji \| ogółem | osoba | odrzucone |
| 396239 | saldo migracji \| w wieku produkcyjnym | osoba | odrzucone |
| 396244 | saldo migracji \| w wieku przedprodukcyjnym | osoba | odrzucone |
| 396234 | saldo migracji \| w wieku poprodukcyjnym | osoba | odrzucone |
| 269580 | 1-3 kwartały \| saldo migracji wewnętrznych | osoba | odrzucone |

**Powód odrzucenia:** to wartości bezwzględne (zł, osoby) - porównanie miast o różnej liczbie ludności wymagałoby przeliczenia na mieszkańca, czyli dodatkowej zmiennej (ludność) i zmian w `scripts/prepare_data.py`, co jest poza zakresem do 2026-12-22. Projekt zostaje przy trzech wskaźnikach: `bezrobocie_rok`, `wynagrodzenie_wzgledne`, `podmioty_regon`.

**Szukanie wariantów "na 1 mieszkańca" (2026-12-15):**
- `python scripts/discover.py variables --name "na 1 mieszkańca" --max-pages 10 --out docs/audit/na-mieszkanca.txt` - pierwsza próba przerwana błędem połączenia (`RemoteDisconnected`, bez kodu HTTP); ponowienie: 1000 wierszy (limit 10 stron x 100 - wynik obcięty), w tym poziom 3: 945, poziom 4: 12, poziom 5: 9, poziom 6: 34. Wśród 9 pozycji poziomu 5 brak zmiennych o dochodach lub wydatkach samorządu (są: zużycie energii elektrycznej, nakłady inwestycyjne i wartość środków trwałych w przedsiębiorstwach, kapitał zagraniczny, 148607/148608 "wg PKD ... na 1 mieszkańca"); wszystkie 78 trafień z "dochod" mają poziom 3.
- Jedyna próba zapasowa (2026-12-15): `python scripts/discover.py variables --name "dochody własne na 1" --max-pages 10` - 0 wyników (pusty plik wynikowy nie jest przechowywany; dowodem jest ten wpis). Na tym zakończono szukanie.
- Wynik: wariantu finansów samorządu "na 1 mieszkańca" na poziomie 5 nie znaleziono w ramach time-boxu. Brak takiej zmiennej nie jest dowiedziony: wynik pierwszej frazy był obcięty limitem 10 stron (1000 wierszy), więc dalsze strony nie zostały przejrzane.

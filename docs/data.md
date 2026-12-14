# Dane

## Plan pozyskania danych
| Element | Ustalenie zespołu |
|---|---|
| Źródło lub sposób pomiaru | GUS - Bank Danych Lokalnych, API REST (`bdl.stat.gov.pl/api/v1`) |
| Właściciel danych | Główny Urząd Statystyczny |
| Zakres danych | 18 miast wojewódzkich (poziom: powiat/miasto na prawach powiatu), 4-6 wskaźników |
| Okres i częstotliwość | 2019–2023 (roczne) |
| Jednostka obserwacji | miasto-rok-wskaźnik |
| Dobór obserwacji i liczebność próby | wszystkie 18 jednostek, wszystkie dostępne lata z wybranego zakresu |
| Sposób pobrania | `python scripts/fetch_bdl.py --years 2019-2023` (parametry: `--years 2019-2023`, `unit-level 5`; pobrano 13 plików `bdl_*.json` do `data/raw/`; próbka: 2026-11-02 (22:56 UTC); pełny zestaw: 2026-11-02 23:00-23:05 UTC = 2026-11-03 czasu lokalnego - stąd dwie daty w dokumentacji) |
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
| Data pobrania | próbka: 2026-11-02 (22:56 UTC); pełny zestaw: 2026-11-02 23:00-23:05 UTC = 2026-11-03 czasu lokalnego - stąd dwie daty w dokumentacji |
| Format i kodowanie | JSON, UTF-8 |
| Liczba rekordów w próbce | 380 rekordów jednostek (totalRecords=380, 4 strony w pages, 380 wartości val dla roku 2023) |
| Nazwy pól i ich znaczenie | Opakowanie: `indicator` (definicja wskaźnika), `years_requested` (żądane lata), `pages` (strony z API: `request_url`, `retrieved_at`, `rate_limit_headers`, `response`). Odpowiedź API: `totalRecords`, `links`, `variableId`, `measureUnitId`, `aggregateId`, `lastUpdate`, `results` (`id` - 12-znakowy kod jednostki BDL, `name` - nazwa powiatu/miasta, `values` z polami `year` - rok, `val` - wartość wskaźnika, `attrId` - identyfikator atrybutu/jakości); szczegółowe znaczenia do potwierdzenia w dokumentacji BDL |
| Format dat i jednostki | rok jako tekst "2023" (typ str); jednostka miary: % (measureUnitId=50) |
| Brakujące wartości lub rekordy | 0 wartości null na 380 obserwacji w próbce; brak brakujących rekordów |
| Limit zapytań, klucz i koszt | Dostęp bezpłatny, klucz opcjonalny. Limity anonimowe: 5/1 s, 100/15 min, 1000/12 h, 10 000/7 dni; z kluczem rejestrowanym: 10/1 s, 500/15 min, 5000/12 h, 50 000/7 dni (Opis metod API BDL v1, sekcja 2.3, api.stat.gov.pl; kopia: docs/audit/Opis_metod_API_BDL_v1.pdf). Klucz to 36-znakowy ciąg z formularza rejestracyjnego, przekazywany w nagłówku X-ClientId; w projekcie trzymany w .env (poza repozytorium). Pełne pobranie (13 zmiennych x 4 strony, ok. 52 zapytania) mieści się w limicie anonimowym. Zaobserwowane empirycznie: po przekroczeniu limitu serwer zwraca 429 z nagłówkiem Retry-After w formacie "N sek" (np. "140 sek"), obsłużone w scripts/bdl_client.py; regulamin API tego zachowania nie opisuje. Sprawdzono: 2026-12-15. |
| Licencja i ograniczenia wykorzystania | GUS nie publikuje dla BDL licencji typu CC/ODbL. Obowiązują dwa dokumenty: (1) Regulamin korzystania z usługi (sekcja 3 "Opisu metod API BDL v1") - dostęp bezpłatny, korzystanie z usługi oznacza akceptację regulaminu, zakaz działań mogących przeciążyć system, GUS nie odpowiada za utracone korzyści ani za skutki korzystania niezgodnego ze specyfikacją techniczną; regulamin nie ogranicza ponownego wykorzystania ani zastosowań komercyjnych. (2) Strona Copyright GUS (https://stat.gov.pl/copyright) - GUS nie zgłasza zastrzeżeń do kopiowania plików i stron, sporządzania wydruków i linkowania pod warunkiem podania źródła, i nie odpowiada za opracowania osób trzecich zmieniające jego dane. Wniosek dla projektu: dane można publikować w aplikacji, z adnotacją "Źródło: GUS, Bank Danych Lokalnych" przy każdym wskaźniku i w README; indeks i interpretacje oznaczamy jako własne opracowanie na danych GUS, a nie oficjalny wskaźnik GUS. Sprawdzono: 2026-12-15. |
| Próba ponownego pobrania | wykonano; wynik: zawartość odpowiedzi API (response) w 100% identyczna (zgodność payloadu), różnią się wyłącznie znaczniki czasu retrieved_at w metadanych |
| Brakujące dane | 0 braków w próbce dla roku 2023 (380/380 wypełnionych wartości val) |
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

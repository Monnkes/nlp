# Model Card: lokalny LLM do klasyfikacji sentymentu i ekstrakcji (gemma3:4b-it-q8_0)

## Model

| parametr | wartość |
|---|---|
| tag Ollamy | `gemma3:4b-it-q8_0` |
| rodzina | gemma3 |
| liczba parametrów | 3.88 mld |
| kwantyzacja | Q8_0 (efektywnie 10.29 bita na wagę) |
| parametry generowania | `temperature=0`, `seed=42`, `num_ctx=4096` |

## Środowisko

| element | wartość |
|---|---|
| system | Windows 11 |
| CPU | Intel Core i5-14600K (14 rdzeni, 20 wątków) |
| RAM | 32 GB |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16 GB VRAM |
| Ollama | 0.40.21 |

## Pamięć i rozmiar

| miara | wartość |
|---|---:|
| rozmiar pliku | 4.99 GB |
| rozmiar wag w FP16 (dla porównania) | 7.76 GB |
| pamięć według `/api/ps` | 4.52 GB (w całości na GPU) |
| przyrost VRAM po załadowaniu | 5.67 GB |
| przyrost RAM po załadowaniu | 1.00 GB |

Przyrost VRAM jest większy niż `/api/ps`, bo poza wagami dochodzi KV cache, bufory obliczeniowe i narzut CUDA. Przyrost RAM to prawdopodobnie głównie proces Ollamy. To pojedynczy pomiar, więc wartość RAM jest przybliżona.

## TTFT i tokeny/s

| miara | mediana (min–max) |
|---|---:|
| `load_s` (cold start) | 2.634 s (2.627–2.641) |
| TTFT (cold start) | 4.739 s (4.734–4.745) |
| TTFT (stan ciepły) | 2.078 s (2.048–2.084) |
| czas odpowiedzi, 128 tokenów (stan ciepły) | 2.936 s (2.900–2.958) |
| tokeny/s | 148.1 (145.5–150.2) |

Czasy mierzone po stronie klienta (TTFT, czas odpowiedzi) zawierają stały narzut ok. 2 s, widoczny jako niemal identyczny ciepły TTFT dla wszystkich modeli. `load_s` i tokeny/s raportuje serwer, więc narzut ich nie dotyczy.

## Wyniki klasyfikacji

Próbka: 100 dokumentów z walidacji PolEmo 2.0 (po 25 na klasę), zero-shot, jedna wspólna instrukcja.

| metryka | wartość |
|---|---:|
| accuracy | 0.820 |
| macro-F1 | 0.821 (95% CI 0.736–0.890) |
| F1 negatywna | 0.863 |
| F1 pozytywna | 0.851 |
| F1 neutralna | 0.800 |
| F1 niejednoznaczna | 0.772 |
| odpowiedzi `INVALID` | 0% |
| czas na dokument (mediana) | 2.187 s |

## Wyniki wyjścia strukturalnego

Ekstrakcja osoby, organizacji i lokalizacji z 6 zdań.

| tryb | poprawny JSON | zgodność ze schematem | poprawne pola | poprawne rekordy |
|---|---:|---:|---:|---:|
| `free` | 0% | 0% | 0% | 0/6 |
| `json` | 100% | 100% | 72% | 3/6 |
| `schema` | 100% | 100% | 72% | 3/6 |

W trybie `free` model owija JSON w blok ```` ```json ````, więc odpowiedzi nie da się sparsować. Tryby `json` i `schema` dają identyczne odpowiedzi.

## Porównanie z baseline'em

| system | macro-F1 | ms/dokument | rozmiar na dysku | pamięć po załadowaniu |
|---|---:|---:|---:|---:|
| TF-IDF word + Linear SVM | 0.775 | 0.11 | 3.6 MB | 26.2 MB (RAM) |
| TF-IDF char + LR | 0.761 | 0.76 | 3.3 MB | 18.0 MB (RAM) |
| gemma3:4b-it-q8_0 | 0.821 | 2187 | 4991 MB | 5671 MB (VRAM) |

Porównanie nie jest symetryczne: modele klasyczne były trenowane na oznaczonych danych PolEmo (tylko `train`), a LLM działa zero-shot. Próbka pochodzi z walidacji, na której w lab. 2 wybierano model, więc wynik modeli klasycznych może być lekko zawyżony.

## Dominujące błędy (analiza 20 przypadków)
- recenzje mieszane z przewagą wad oznaczane jako negatywne,
- teksty neutralne (informacje prasowe, felietony) oznaczane jako pozytywne lub negatywne na podstawie tonu tekstu,
- rzeczowe recenzje pozytywne bez emocji oznaczane jako neutralne,
- zbyt łatwe wybieranie „niejednoznaczna” przy tekstach wyraźnie negatywnych lub neutralnych, na których Q4_K_M odpowiada poprawnie,
- w ekstrakcji: zamiana nazw na mianownik („Gdańsk” zamiast „Gdańska”) i funkcja wzięta za osobę („Prezes Orlenu”).

## Zastosowanie
Rekomendowany do:
- klasyfikacji sentymentu polskich recenzji bez danych treningowych,
- ekstrakcji informacji z `format="json"` lub schematem, z dodatkową walidacją treści.

Nie należy go wybierać do:
- klasyfikacji o dużej przepustowości, gdy są dane treningowe (model klasyczny jest ok. 1000× mniejszy na dysku i ok. 20 000× szybszy przy podobnej jakości),
- ekstrakcji wymagającej dokładnej formy z tekstu bez dodatkowej korekty,
- wyjścia strukturalnego bez parametru `format`.

## Ograniczenia
- **Dane:** 100 dokumentów w klasyfikacji i 6 zdań w ekstrakcji, dwie domeny (hotele i medycyna). Część etykiet wzorcowych w klasie niejednoznacznej jest dyskusyjna.
- **Benchmark:** jedna, niestrojona instrukcja i jedna rodzina modeli. Czasy po stronie klienta zawyżone o ok. 2 s.
- **Model:** szerokie przedziały ufności, a przewaga nad tańszym Q4_K_M jest niepewna. Poprawny format nie gwarantuje poprawnej treści (połowa rekordów z poprawnym JSON ma błędne pola).

## Uzasadnienie wyboru
Model ma najwyższe macro-F1 spośród testowanych LLM-ów i jako jedyny przewyższa modele klasyczne na tej próbce. Względem gemma3:4b w Q4_K_M macro-F1 jest wyższe o 0.081 (sparowany 95% CI [0.004, 0.163]). Oba warianty dały tę samą predykcję na 82 ze 100 dokumentów, a z pozostałych Q8_0 częściej poprawia błąd Q4 (12 razy) niż go wprowadza (5 razy). W ekstrakcji oba warianty są identyczne. Kosztem jest ok. 1.4 GB więcej VRAM i ok. 27% wolniejsze generowanie, co przy 16 GB VRAM nie jest ograniczeniem. gemma3:1b odpada z macro-F1 0.326 i bez ani jednego poprawnego rekordu w ekstrakcji.

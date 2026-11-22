# Model Card: klasyfikator sentymentu PolEmo 2.0 (transformer)

## Model

| | model główny | model polski (zad. 8) |
|---|---|---|
| checkpoint | `distilbert/distilbert-base-multilingual-cased` | `allegro/herbert-base-cased` |
| typ architektury | DistilBERT, enkoder transformerowy: 6 warstw, 12 głów uwagi, stan ukryty 768 | BERT, enkoder transformerowy: 12 warstw |
| głowa klasyfikacyjna | `pre_classifier` (768→768) + `classifier` (768→4) na wektorze `[CLS]` | `classifier` (768→4) |
| liczba parametrów | 135 327 748 (sam enkoder 134 734 080, w tym 68,1% to embeddingi słów) | 124 445 956 |

Oba modele: `AutoModelForSequenceClassification`, `transformers` 5.22.2.

## Tokenizator
- Checkpoint: ten sam co model (`distilbert/distilbert-base-multilingual-cased`, `BertTokenizer`, słownik 119 547 tokenów).
- `MAX_LENGTH = 512`.
- Decyzja z zad. 2: długości tokenowe w `train` to mediana 222, p90 416, p95 524, maksimum 1807. Przy 128 obcinanych byłoby 84,3% tekstów, czyli w większości recenzji model nie zobaczyłby końcowego podsumowania. Wybrano 512, czyli maksymalną długość modelu.
- Procent tekstów obciętych przy `MAX_LENGTH = 512`: 5,4% (`train`).
- Porównanie z HerBERT-em (próbka 500 dokumentów z `train`):

| tokenizator | tokeny na słowo | mediana tokenów | p90 | obcięte przy 512 |
|---|---:|---:|---:|---:|
| DistilBERT-multi | 2,17 | 215 | 412 | 7% |
| HerBERT | 1,47 | 146 | 283 | 1% |

- Padding i obcinanie: obcinanie końca tekstu do `MAX_LENGTH` (`truncation=True`), dynamiczny padding do najdłuższego tekstu w batchu (`DataCollatorWithPadding`). Tokeny paddingu są maskowane przez `attention_mask`.

## Zadanie
- Klasyfikacja sentymentu całych recenzji do 4 klas: `amb`, `minus`, `plus`, `zero`.
- `label2id`: `{'amb': 0, 'minus': 1, 'plus': 2, 'zero': 3}`
- `id2label`: `{0: 'amb', 1: 'minus', 2: 'plus', 3: 'zero'}`

## Dane

| split | n | użycie |
|---|---:|---|
| train | 5783 | uczenie |
| validation | 723 | porównanie wariantów i wybór finalisty |
| test | 722 | jedna ocena końcowa |

- Bez ograniczania liczby przykładów (`TRAIN_LIMIT = None`): wszystkie eksperymenty na pełnym `train`.
- Model finalny trenowany od nowa na `train + validation` (6506 tekstów).

## Trening

| wariant | learning rate | parametry trenowalne |
|---|---:|---:|
| frozen DistilBERT (zamrożony enkoder, trenowana tylko głowa) | 1e-3 | 593 668 (0,44%) |
| fine-tuned DistilBERT | 2e-5 | 135 327 748 |
| fine-tuned HerBERT | 2e-5 | 124 445 956 |

Wspólne ustawienia: batch size 16 (ewaluacja 32), 3 epoki, `weight_decay=0.01`, `warmup_steps=0.1`, seed 42. Model finalny: fine-tuned HerBERT z tymi samymi hiperparametrami, bez ewaluacji w trakcie treningu.

## Wyniki
Walidacja (wszystkie modele trenowane na `train`):

| model | accuracy | macro-F1 | macro-F1 CI95 |
|---|---:|---:|---|
| TF-IDF char + LR (`FINAL_char_lr`, Lab 2) | 0.830 | 0.805 | [0.777, 0.834] |
| frozen DistilBERT | 0.728 | 0.685 | [0.651, 0.717] |
| fine-tuned DistilBERT | 0.833 | 0.809 | [0.781, 0.838] |
| fine-tuned HerBERT | 0.895 | 0.882 | [0.859, 0.906] |

- Jako baseline klasyczny użyto finalisty Lab 2 (`FINAL_char_lr`, TF-IDF na n-gramach znakowych + regresja logistyczna) zamiast `TF-IDF + Linear SVM`, bo to najlepszy model klasyczny z Lab 2 i ten sam, z którym porównywany jest wynik testowy.
- Różnica macro-F1 HerBERT − DistilBERT (paired bootstrap): +0.074, CI95 [+0.047, +0.103].

Finalny wynik testowy (trening na `train + validation`):

| model | accuracy | macro-F1 | macro-F1 CI95 |
|---|---:|---:|---|
| fine-tuned HerBERT | 0.899 | 0.880 | [0.855, 0.904] |
| TF-IDF char + LR (Lab 2) | 0.839 | 0.820 | [0.791, 0.849] |

- Różnica macro-F1 HerBERT − Lab 2 (paired bootstrap): +0.060, CI95 [+0.029, +0.090].
- F1 na teście według klas:

| klasa | HerBERT | TF-IDF char + LR |
|---|---:|---:|
| amb | 0.676 | 0.592 |
| minus | 0.922 | 0.874 |
| plus | 0.927 | 0.846 |
| zero | 0.996 | 0.969 |

## Koszt
- Urządzenie: GPU (`cuda`).

| model | czas treningu | ms/dokument |
|---|---:|---:|
| TF-IDF char + LR | 7.1 s | 0.51 |
| frozen DistilBERT | 56.0 s | 2.77 |
| fine-tuned DistilBERT | 141.0 s | 2.85 |
| fine-tuned HerBERT | 277.0 s | 8.27 |
| fine-tuned HerBERT (finalny, `train + validation`) | 228.5 s | 4.66 (test) |

ms/dokument dla walidacji to średnia z 10 predykcji na całym zbiorze walidacyjnym (batch 32). Na teście to pojedynczy pomiar. Czasy treningu to pojedyncze pomiary, więc wartości są orientacyjne.

## Błędy
- Fine-tuned HerBERT (trenowany tylko na `train`) myli się w 76 z 723 przykładów walidacyjnych. Analiza 12 losowych błędów:

| typ błędu | liczba |
|---|---:|
| `MIXED_SENTIMENT` | 5 |
| `AMBIGUOUS_GOLD` | 3 |
| `IRONY_SARCASM` | 2 |
| `LEXICAL_TRAP` | 1 |
| `LONG_CONTEXT` | 1 |

- Prawie wszystkie pomyłki dotyczą granicy z klasą `amb`. Najczęstszy kierunek to `minus` → `amb` (6 z 12): model łagodzi negatywną opinię, gdy pojawi się w niej pochwała.
- Żaden z 12 tekstów nie był obcięty przez `MAX_LENGTH`.
- W 6 z 12 przypadków pomylił się też TF-IDF char + LR.

## Zastosowanie
- **Transformer (HerBERT) jest uzasadniony**, gdy najważniejsza jest jakość (+6 punktów macro-F1 na teście względem Lab 2), dostępne jest GPU, a kilka milisekund na dokument nie jest problemem.
- **Prostszy baseline jest lepszym wyborem**, gdy liczy się niski koszt, szybki trening (sekundy na CPU) i szybka inferencja (ok. 0,5 ms/dokument). Wielojęzyczny DistilBERT nie daje przewagi nad TF-IDF char + LR (0.809 wobec 0.805 na walidacji), a kosztuje ok. 20× więcej czasu treningu.

## Ograniczenia
- **Dane:** jeden zbiór (PolEmo 2.0, recenzje lekarzy i hoteli), teksty wstępnie stokenizowane (np. `Był em`), dyskusyjne etykiety w klasie `amb`.
- **Eksperyment:** jeden seed, jeden podział danych, brak strojenia hiperparametrów transformerów, czasy z pojedynczych pomiarów, statystyki tokenizacji na próbce 500 tekstów, analiza tylko 12 błędów.
- **Czego wyniki nie pozwalają stwierdzić:**
  - że transformer jest ogólnie lepszy od modeli klasycznych;
  - że przewagę HerBERT-a wyjaśnia tokenizacja (modele różnią się też korpusem pretreningu i liczbą warstw);
  - jak model zachowa się w innych domenach.

# Karta systemu: ekstrakcja osób do anonimizacji (HerBERT NER)

## System

| parametr | wartość |
|---|---|
| podejście | NER (wstępnie wytrenowany model) |
| model | `pczarnik/herbert-base-ner` (HerBERT `allegro/herbert-base-cased` dostrojony na polskiej części WikiANN) |
| źródło | Hugging Face |
| wersja | pełna precyzja, bez kwantyzacji; `pipeline("ner", aggregation_strategy="simple")` |
| próg pewności | 0.50 (wybrany na DEV) |
| licencja | CC BY 4.0 (model `pczarnik/herbert-base-ner` i model bazowy `allegro/herbert-base-cased`) |

Format zwracanych encji:

```json
{"text": "Olga Tokarczuk", "label": "PER", "start": 0, "end": 14, "score": 0.99}
```

Etykiety IOB2 (`B-PER`, `I-PER` itd.) są mapowane na `PER`, `ORG`, `LOC`, a pozostałe odrzucane.

## Zadanie

Rozpoznawane klasy: `PER` (osoba), `ORG` (organizacja), `LOC` (lokalizacja).

Wytyczne anotacji:
- **PER**: imię i/lub nazwisko osoby; **ORG**: nazwana instytucja, firma, uczelnia lub fundacja (także skrótowce); **LOC**: miasto, kraj lub region jako samodzielne miejsce.
- Encja to dokładnie ciąg z tekstu, w formie fleksyjnej i bez przyimka: „w Warszawie” → `Warszawie`.
- Rzeczownik pospolity przed nazwą nie należy do encji: „Firma CD Projekt” → `CD Projekt`.
- Stanowisko nie należy do PER: „Prezydent Warszawy Rafał Trzaskowski” → `Rafał Trzaskowski` (PER) i `Warszawy` (LOC).
- „w X” należy do ORG tylko wtedy, gdy jest częścią oficjalnej nazwy: `Muzeum Narodowe w Krakowie`. Po skrócie to osobna LOC: `AGH` + `Krakowie`.
- Bez zagnieżdżeń: miasta w nazwie instytucji nie oznaczamy jako LOC (`Politechnice Warszawskiej` to jedna encja ORG).

Konwencja zakresów: `text[start:end]`, gdzie `start` to indeks pierwszego znaku encji, a `end` indeks pierwszego znaku po niej (wyłączny).

## Dane

| split | dokumenty | encje | encje / dok. |
|---|---:|---:|---:|
| DEV | 10 | 25 | 2.50 |
| TEST | 20 | 52 | 2.60 |

Rozkład klas:

| split | PER | ORG | LOC |
|---|---:|---:|---:|
| DEV | 7 (28.0%) | 12 (48.0%) | 6 (24.0%) |
| TEST | 13 (25.0%) | 22 (42.3%) | 17 (32.7%) |

## Ewaluacja (na TEST)

| metryka | precision | recall | F1 |
|---|---:|---:|---:|
| exact | 0.980 | 0.923 | 0.950 |
| relaxed | 1.000 | 0.942 | 0.970 |

| klasa | F1 (exact) |
|---|---:|
| PER | 1.000 |
| ORG | 0.878 |
| LOC | 1.000 |

Błędy granic: 1.

## Koszt

- Średni czas: 5.5 ms na dokument (pomiar na GPU, bez pierwszego wywołania). To pojedynczy pomiar na 20 krótkich zdaniach, więc wartość jest orientacyjna. Porównania z regułami i spaCy (liczonymi na CPU) pokazują rząd wielkości, a nie dokładne proporcje.
- Wymagania: biblioteki `transformers` i `torch`, pobranie modelu ok. 0.5 GB.

## Błędy

Wszystkie 4 błędy modelu na TEST trafiły do analizy 12 przypadków:
- `FN_MISSED` (3): pominięte nazwy firm „Google”, „Samsung”, „OpenAI”. Wszystkie są jednowyrazowe i anglojęzyczne, a dwie stoją na początku zdania, więc przy trzech przypadkach nie da się rozstrzygnąć, która z tych cech jest przyczyną;
- `BOUNDARY` (1): „Mimo” zamiast „Mimo Wszystko”.

Wszystkie błędy dotyczą klasy `ORG`. Model nie zwrócił żadnej encji z błędną klasą.

## Zastosowanie

Rekomendowany do anonimizacji danych osobowych: PER recall = 1.000 (PER F1 też 1.000), czyli wszystkie 13 osób w TEST zostało znalezionych bez błędów. spaCy ma wyższe exact F1 (0.961 wobec 0.950), ale PER F1 0.923. Przy 13 osobach ta różnica wynika z jednej osoby, więc przewaga HerBERT-a w PER nie jest pewna.

Inne podejście należy wybrać, gdy:
- trzeba szybko oznaczać znane organizacje i lokalizacje w dużym strumieniu tekstu: reguły ze słownikiem (0.016 ms na dokument na CPU, LOC F1 0.970);
- schemat encji często się zmienia: LLM (zmiana promptu zamiast ponownego trenowania, 100% poprawnego JSON-a, exact F1 0.902).

## Ograniczenia

- **Zbiór:** TEST ma tylko 20 dokumentów i 52 encje, w tym 13 osób. Zdania są krótkie, mają po jednym fakcie i dotyczą znanych osób i instytucji. Model uczył się na Wikipedii, więc wyniki mogą być zawyżone względem tekstów z innych dziedzin.
- **Metryki:** przy tak małym zbiorze przedział ufności exact F1 jest szeroki ([0.902, 0.990]) i nakłada się z przedziałami spaCy i LLM. Relaxed liczy jako trafienie także uciętą encję („Mimo”), co w anonimizacji oznaczałoby częściowe ujawnienie danych.
- **System:** dominującym błędem są pominięcia, które w anonimizacji oznaczają wyciek danych. W TEST dotyczyły tylko organizacji, ale PER F1 = 1.000 opiera się na 13 osobach. Podniesienie progu do 0.90 obniża recall z 0.948 do 0.883 (DEV + TEST).

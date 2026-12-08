**opencode · DeepSeek V4.1 Flash Free · Low**

https://github.com/Przemek221/miob-2026

# 1. Uzgodniony plan oraz Twoje uzasadnienie przyjęcia lub korekty, zapisane przed eksperymentem.

Cel laboratorium: zbudować model klasyfikujący emaile do klas ham oraz spam.

Ponieważ założeniem projektu jest brak ingerencji w kod oraz dane, nie pozostaje nic innego jak po prostu wytrenować model i go sprawdzić na zbiorze testowym

Uzgodniony plan:

1. Potwierdzenie integralności danych i przygotowanie środowiska

Sprawdzić, że dane są oryginalne (zgodne z manifestem/hashami), że dostępne są podziały train i validation, oraz przygotować środowisko. Na końcu uruchomić testy jednostkowe kodu.

2. Trening modelu na zbiorze treningowym

Wytrenować model (skalowanie + regresja logistyczna z ustalonym C, sześć cech liczbowych) na wierszach z podziału train. Zapisanie modelu i konfiguracji w nowym, unikalnym katalogu przebiegu.

3. Predykcja na zbiorze walidacyjnym

Użyć zapisanego modelu do wygenerowania oszacowań prawdopodobieństwa i etykiet dla wszystkich 60 maili z validation. Zapisanie predykcji wraz z ich metadanymi (który model, jaki zbiór, jaki hash danych i pliku predykcji).

4. Ocena predykcji przez porównanie z etykietami walidacji

Połączyć zapisane predykcje z etykietami referencyjnymi po identyfikatorze wiadomości i policzyć liczbę trafień oraz pomyłek w czterech kategoriach: TP, TN, FP, FN, a także łączną liczbę błędów.

5. Interpretacja i opis wyniku

Odczytać liczbę błędów na 60 wiadomościach, wskazać konkretne pomyłki (identyfikator, oszacowane prawdopodobieństwo, prawdziwa etykieta) i opisać je w kontekście ograniczeń danych i modelu.


# 2. Katalog wyników, wykonane polecenia i wyniki sprawdzeń. Pokaż w sesji konfigurację, istotne pola metadanych opisane w części „Wyjaśnij wynik” i metryki; wskaż ewentualne odstępstwo od planu i jego powód.

### Przygotowanie środowiska

Środowisko zostało poprawnie przygotowane. Agent utworzył wirtualne środowisko oraz odpalił testy jednostkowe oraz zweryfikował integralność danych.

![alt text]({AA875F44-4B51-437F-9A32-0640ECFDE953}.png)


### Trening modelu

Trening modelu, predykcja oraz walidacja przebiegły poprawnie. Wskazuje na to utworzony katalog runs/lab2-baseline:

![alt text]({CD4FD318-F1AD-436C-88BE-7D106F524408}.png)

Model został wytrenowany na danych treningowych. Wskazuje na to właściwość `"training_data": "train"` w pliku metadata.json.

### Konfiguracja modelu

Model jest stały i zapisany w `runs/lab2-baseline/model.joblib`. Konfiguracja modelu w `runs/lab2-baseline/config.json`:

| Pole | Wartość |
|---|---|
| Model | `StandardScaler + LogisticRegression` |
| `C` | `0.01` |
| Próg decyzyjny | `0.5` (`p_spam >= 0.5` → `spam`) |
| Cechy | `free_rate`, `money_rate`, `remove_rate`, `exclamation_rate`, `dollar_rate`, `capital_run_mean` |

### Metadane przebiegu

`metadata.json` potwierdza trening na podziale treningowym i zapisuje sumy kontrolne:

| Pole | Wartość |
|---|---|
| `training_data` | `train` |
| `train_rows` | `180` |
| `train_sha256` | `5ac354bedc6feb0566047a48eee9ce318c82a924e5c6363f696c5032ac9024ab` |
| `model_sha256` | `f7005de6586b890a970b6cc57647bf0d1aeb8f760fb2129bff11e738b4332fc7` |
| `config_sha256` | `85eed89ab14ee1effa2b9a1cdbebf6a5821656406da6b84ea73feeaaa1a786ec` |
| `python` | `3.15.0` |
| `sklearn` | `1.9.1` |

`source_sha256` obejmuje snapshot pięciu plików źródłowych (`components.py`, `train.py`, `predict.py`, `evaluate.py`, `check_run.py`). Pliki `evaluation-metadata.json` i `prediction-metadata.json` wskazują na `validation` i te same sumy: `reference_sha256`/`data_sha256` = `c6d97307f4e85e1d344f2002371cb434b2a1fd9db07d39b6e6b1767fbc2199ce`, `predictions_sha256` = `eb9015b57c03dbb615796aef3fd92ccfa5c0ed9873d83430251b493e00ad2c86`.

Metryki z `metrics.json`: `{"n": 60, "tp": 6, "tn": 40, "fp": 0, "fn": 14, "errors": 14}` — pełna macierz pomyłek znajduje się w sekcji 3.

### Odstępstwo od planu

Pierwsze uruchomienie `train.py` zakończyło się błędem `ImportError: DLL load failed while importing _distance_wrap` — Windows Application Control (Smart App Control) zablokował bibliotekę SciPy. Po ponownej weryfikacji importów i powtórzeniu treningu model powstał poprawnie; nie zmieniano kodu, danych ani zależności. Środowisko działało na Pythonie 3.15.0, podczas gdy `README.md` opisuje sprawdzony setup na Pythonie 3.14 i wymaga pilotażu dla innych wersji — instalacja `scikit-learn 1.9.1` i cały przebieg zakończyły się jednak sukcesem.

# 3. Liczba ocenionych wiadomości, FP, FN i suma pomyłek oraz omówione przykłady decyzji: ID, etykieta, przewidywanie, znaczenie.

Model ocenił 60 wiadomości (`"n": 60,` z pliku metrics.json). Poniżej zaprezentowano wyniki oceny modelu:

![alt text]({2127EA66-EEFC-4E68-87BC-DB5548CD123A}.png)

Oraz przykładowe wiadomości z ich klasyfikacją:

![alt text]({EFA695A5-7F5E-4AD2-A6CB-9C8E5812DBED}.png)

Wyniki ewaluacji wskazują na to, że klasyfikacja odbywa się bardzo zachowawczo. Wskazuje na to niski współczynnik recall oraz wysoka precyzja dla spamu. Model jest lepszy jedynie o ok. 10% od założenia, że "wszystkie wiadomości to ham", ponieważ taki model na zbiorze testowym otrzymałby accuracy na poziomie ok. 66%.

# 4. Jedno zdanie: na jakie pytanie odpowiada wynik i czego nie potwierdza.
Wynik odpowiada na pytanie: "Jak dobrą predykcję model przeprowadza na zbiorze walidacyjnym?", jednak nie potwierdza skuteczności tego modelu w rzeczywistości.

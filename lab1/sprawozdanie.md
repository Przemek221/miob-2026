**opencode · DeepSeek V4.1 Flash Free · Low**
https://github.com/Przemek221/miob-2026

## Etap 1 — pierwsze uruchomienie i test

### 1. Rozpoznaj projekt
Lab1 jest częścią prototypu klasyfikacji wiadomości mailowych na podstawie zbioru Apache SpamAssassin. Na tym etapie nie trenujemy modelu ani nie klasyfikujemy wiadomości — `describe_data.py` odczytuje istniejące etykiety i tylko je zlicza.

Skrypt `describe_data.py` czyta wskazany plik CSV z folderu `data/`, sprawdza jego strukturę (kolumny `message_id`, `text`, `label`, unikalność identyfikatorów i poprawność etykiet), a następnie zapisuje raport do folderu `results/` w formacie JSON. Raport zawiera m.in. liczbę wiadomości ogółem, liczbę wiadomości `spam` oraz liczbę wiadomości `ham`, czyli normalnych. Skrypt nie trenuje modelu i nie decyduje, czy wiadomość jest spamem.

Aby uruchomić projekt, wymagany jest Python w wersji min. 3.10. Następnie należy wykonać w zależności od celu:

1. Uruchomienie na danych ćwiczeniowych

    `py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json`

    Raport zostanie zapisany w results/exercise-summary.json (katalog tworzy się sam, a stary raport jest nadpisywany).
2. Wersja demonstracyjna prowadzącego

    `py -3 describe_data.py --data data/demo.csv --out results/demo-summary.json`
3. Test działający na trzech syntetycznych wiadomościach (2 ham, 1 spam), raport tworzy w katalogu tymczasowym i go usuwa

    `py -3 -m unittest discover -s tests -v`

Podczas uruchomienia role dzielą się następująco: model wybiera polecenie → aplikacja (OpenCode) obsługuje narzędzie terminala → komputer wykonuje skrypt → wynik wraca do modelu. W tej sesji polecenia wykonywał mój komputer z Windows i Pythonem 3.15.0, a nie zdalne środowisko aplikacji; potwierdza to m.in. pole `runtime` w raporcie.

### 3. Zleć wykonanie i odczyt raportu oraz odbierz wynik

Analiza została poprawnie wykonana. Wskazuje na to data modyfikacji pliku raportu która wskazuje na chwilę po wykonaniu polecenia przez agenta. Dodatkowo wskazuje na to fragment konwersacji:

![alt text]({06FA2E2A-EC28-475D-A0BC-BB8E566396B3}.png)

Agent wywołuje polecenia w swojej sesji terminala i obserwuje ich wynik.

Istnieje jednak problem zw. z rozbieżnością sha256 pliku `exercise.csv` oraz deklaracją tego sha256 w pliku `data/manifest.json`. Oznacza to że plik został zmodyfikowany trakcie przygotowania danych. Analiza uwzględniała wszystkie 8 wiadomości, jednak wg. `manifest.json` niepoprawnie przypisała etykiety. Powinno być 5 ham i 3 spam a jest 4 ham i 4 spam. Po sprawdzeniu pliku `exercise.csv` okazało się że exercise-001 ma etykietę spam, a powinno mieć "ham" zgodnie z `manifest.json`. "input_file" zgadza się z tym co zostało podane w poleceniu.

### 5. Odczytaj wynik gotowego testu

Test został wykonany i zakończył się sukcesem. Dowodem na to jest fragment konwersacji:

![alt text]({6C46F709-1A6C-4982-A809-CEAC39FB8CDC}.png)

Test uruchamia jako podproces pełnoprawny raport, jednak z przykładowymi wiadomościami umieszczonymi w `tests/fixtures/messages.csv`. Następnie zapisuje plik do katalogu tymczasowego a po zakończeniu testu ten katalog jest usuwany (służy to tego blok `with`). Następnie weryfikuje czy analiza zakończyła się sukcesem, czy raport jest poprawnym JSONem oraz czy dotyczy odpowiedniego pliku wejściowego a następnie sprawdza czy etykiety są zgodne z oczekiwaniami.

## Etap 2 — dane się zmieniły

W pliku `exercise.csv` zmieniona została etykieta wiadomości `exercise-003`. Nowa etykieta to "spam" (wcześniej "ham"). 

Dane zostały poprawnie zmienione za pomocą agenta. Zgodnie z konwersacją aktualny raport ma stosunek ham do spam 4:4, natomiast dane po zmianie wskazują na stosunek 3:5. Liczba wszystkich wiadomości nie zmieni się. Zmieni się stosunek liczby etykiet. Aby ponownie uzyskać aktualny raport trzeba jeszcze raz odpalić analizę.

Ponowna analiza została wykonana:
![alt text]({04AD2A83-EA9C-49AB-8058-5878CCDECBBE}.png)

Przewidywane wyniki są zgodne z aktualnymi. Cel laboratorium został osiągnięty.
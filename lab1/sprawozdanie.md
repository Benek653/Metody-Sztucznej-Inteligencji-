[Repozytorium na GitHubie](https://github.com/Benek653/Metody-Sztucznej-Inteligencji-)

**Codex · GPT-6.2 · wysoki poziom rozumowania**

# Laboratorium 1

## 1. Zlecenie i granice pracy

Chciałem otrzymać raport JSON z liczbą wiadomości i etykiet `ham` oraz `spam` dla `project/data/exercise.csv`. Identyfikator, treść i etykieta to pola wejściowego CSV. W pierwszym etapie zleciłem uruchomienie projektu bez zmian w kodzie, danych i testach. W drugim dopuściłem zmianę jednej etykiety i odświeżenie raportu. Do odbioru poprosiłem o ścieżkę i treść raportu, wskazanie użytych danych i polecenia oraz wyniki uruchomienia i gotowego testu. Agent miał też wskazać ewentualne niewykonane kroki.

## 2. Uruchomienie i raport

Zleciłem wykonanie polecenia z README. Model dobrał jego postać, Codex przekazał je do terminala PowerShell, a Python 3.14.5 wykonał skrypt na moim komputerze z Windows w katalogu `lab1/project`. Ponieważ wywołanie `py -3` zgłosiło błąd dostępu, agent użył bezpośredniej ścieżki do interpretera:

```powershell
& 'C:\Users\Benek\AppData\Local\Python\bin\python.exe' describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

Terminal zwrócił ścieżkę zapisu, liczebności i kod wyjścia `0`. Po uruchomieniu odczytaliśmy zapisany raport, a ja porównałem jego pole `input_file` z wejściem podanym w poleceniu. [Końcowy raport](project/results/exercise-summary.json) zawiera **8 wiadomości: 4 z etykietą `ham` i 4 z etykietą `spam`**.

## 3. Odczyt wielowierszowego CSV

Wybrałem linie 14–15 funkcji `describe` w [`describe_data.py`](project/describe_data.py#L14-L15). Skrypt odczytuje bajty pliku, dekoduje je jako UTF-8 i za pomocą `io.StringIO` udostępnia tekst parserowi `csv.DictReader`. Parser rozpoznaje, że znak nowej linii wewnątrz cudzysłowów należy do treści wiadomości.

Przewidziałem, że po użyciu `splitlines()` trzeba będzie uwzględnić brak znaku nowej linii. Sprawdziliśmy to na dwóch przykładowych wiadomościach, używając kopii skryptu w osobnym folderze `sprawdzenie-csv`. Obie wersje odczytały po dwa rekordy. Oryginalna zachowała w polu `text` wartość `Pierwsza linia\nDruga linia`, a zmieniona zwróciła `Pierwsza liniaDruga linia`. Parser złożył pole w obu przypadkach, a `splitlines()` usunęło znak nowej linii.

## 4. Gotowy test

Z katalogu `lab1/project` uruchomiliśmy:

```powershell
& 'C:\Users\Benek\AppData\Local\Python\bin\python.exe' -B -m unittest discover -s tests -v
```

Wynik to `Ran 1 test`, `OK` i kod wyjścia `0`. Test podał skryptowi plik `tests/fixtures/messages.csv` z trzema syntetycznymi wiadomościami. Sprawdził kod wyjścia skryptu, zapis i odczyt tymczasowego JSON-a oraz zgodność ścieżki wejściowej i liczebności z oczekiwaniem zapisanym w teście: **3 wiadomości, 2 `ham` i 1 `spam`**.

## 5. Zmiana etykiety i ponowne uruchomienie

Zmieniliśmy etykietę wiadomości `exercise-001` z `ham` na `spam`. Po samej edycji raport nadal opisywał wcześniejsze dane. Przewidziałem, że liczba `ham` spadnie o jeden, liczba `spam` wzrośnie o jeden, a liczba wiadomości pozostanie taka sama.

Zleciłem ponowne uruchomienie `describe_data.py` tym samym poleceniem, żeby skrypt odczytał zmieniony CSV i ponownie zapisał raport. Proces zakończył się kodem `0`. Odczyt potwierdził przewidywanie:

| Liczebność | Przed zmianą | Po zmianie |
|---|---:|---:|
| `ham` | 5 | 4 |
| `spam` | 3 | 4 |
| Łącznie | 8 | 8 |

Ścieżka wejściowa pozostała ta sama, a nowa suma SHA-256 różniła się od pierwotnej i zgadzała się z aktualnym CSV.

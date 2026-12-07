[Repozytorium na GitHubie](https://github.com/Benek653/Metody-Sztucznej-Inteligencji-)

**Codex · GPT-6.2 Sol · Średni (przygotowanie folderu), Wysoki (praca nad zadaniem)**

# Laboratorium 2. Plan lokalnego prototypu rozpoznawania spamu

## 1. Cel i zakres

Prototyp ma przyjąć tekst pojedynczej wiadomości, obejmujący temat i treść, i zwrócić etykietę `spam` albo `ham` (prawidłowa poczta). Wynik ma pomóc ocenić, czy w tym zbiorze da się rozpoznawać spam na podstawie słów. Prototyp będzie działał lokalnie, bez dostępu do skrzynki i bez usuwania wiadomości. Laboratorium obejmuje plan budowy i oceny.

## 2. Podejście i uzasadnienie

Jeden rekord CSV odpowiada jednej wiadomości. Kolumna `text` zawiera temat i treść, `label` podaje znaną kategorię, a `message_id` pozwala powiązać wiadomość z wynikiem. Kontrola plików potwierdziła ich sumy SHA‑256 i podział zapisany w manifeście. Wszystkie rekordy zawierają tekst wielowierszowy. We wszystkich trzech kolumnach jest komplet wartości. W obu plikach łącznie identyfikatory i teksty są unikatowe, także po ujednoliceniu wielkości liter i białych znaków w tekście. [Opis danych](project/data/README.md) · [Manifest](project/data/manifest.json)

| Zbiór | `ham` | `spam` | Razem |
| --- | ---: | ---: | ---: |
| `train.csv` | 120 | 60 | 180 |
| `validation.csv` | 40 | 20 | 60 |

Pliki należy odczytać parserem CSV w UTF‑8 i zachować w oryginale. Na wejściu prototypu wystarczy `text`. Do uczenia, oceny i nowych wiadomości zastosujemy te same reguły podziału na słowa, zamiany liter na małe i ujednolicenia białych znaków. Adresy zaczynające się od `http://` lub `https://` zastąpimy wspólnym znacznikiem `url`. Takie adresy występują w 92 ze 120 treningowych wiadomości `ham` i w 50 z 60 wiadomości `spam`. Znacznik zachowa informację o linkach, a model pominie konkretne domeny i ścieżki.

Proponowana reprezentacja **TF‑IDF pojedynczych słów** zamienia wiadomość na wektor wag. Waga zależy od częstości słowa w wiadomości oraz od tego, w ilu wiadomościach treningowych się pojawia. Zachowuje informację o wystąpieniach znanych słów i pomija ich kolejność, znaczenie w kontekście oraz wyrazy spoza słownika. W `train.csv` samodzielne słowo `free` występuje w 33 z 60 wiadomości `spam` i w 18 ze 120 `ham`. Obecność tego słowa może być wskazówką, więc warto oceniać kilka cech łącznie. [Reprezentacja TF‑IDF](https://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)

Wybrana **regresja logistyczna z regularyzacją L2** na podstawie tekstów i etykiet nauczy się wag cech. Model łączy wartości cech zgodnie z tymi wagami i daje ocenę spamu od 0 do 1. Przyjmuje rzadkie wektory TF‑IDF. Regularyzacja ogranicza wielkość wag, co ma znaczenie przy 180 przykładach treningowych i licznych cechach. Wielomianowy naiwny Bayes to prosta alternatywa, którą można zastosować także do tych samych wektorów TF‑IDF. Zakłada warunkową niezależność cech w obrębie klasy, choć część słów występuje razem. Regresja logistyczna dopasowuje wagi cech łącznie, dlatego wybieramy ją jako model startowy. [Regresja logistyczna](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) · [Naiwny Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html#multinomial-naive-bayes)

## 3. Kroki i zależności

1. **Wczytanie i kontrola.** Zweryfikować schemat, etykiety, sumy kontrolne i rozłączność zbiorów. Wynikiem są dwie tabele z zachowanym podziałem. Przed uczeniem sprawdzić też ryzyko bliskich powtórzeń opisane w sekcji 5.
2. **Dopasowanie.** Z tekstów `train.csv` wyznaczyć słownik i wagi IDF. Z otrzymanych wektorów i etykiet treningowych wyznaczyć współczynniki modelu. Jeśli będziemy porównywać warianty, zrobimy to wewnątrz `train.csv`, np. w pięciu rundach. W każdej rundzie dopasujemy TF‑IDF i model na części uczącej, a przewidywania uzyskamy dla części odłożonej. Wybrany wariant dopasujemy na całym `train.csv`. Zachowamy reguły przygotowania tekstu, dopasowany TF‑IDF, model, mapowanie klas, próg decyzji oraz wersję środowiska. [Rozdzielenie dopasowania i oceny](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage)
3. **Sprawdzenie ścieżki i przewidywanie.** Na krótkim przykładzie sprawdzić zamianę liter i linku. Sprawdzić też, czy token obecny wyłącznie w danych odłożonych nie trafił do słownika. Wczytać zapisany zestaw i podać sam tekst. Oczekiwany wynik to jedna etykieta, `spam` albo `ham`. Następnie dla każdego tekstu z `validation.csv` zapisać `message_id`, ocenę spamu i przewidzianą etykietę.
4. **Ocena.** Połączyć wyniki z etykietami walidacyjnymi po `message_id`. Sprawdzić komplet 60 dopasowań jeden do jednego i zachować macierz pomyłek oraz miary.

## 4. Planowana ocena

Model ocenimy raz na `validation.csv`, po ustaleniu reguł przygotowania tekstu, reprezentacji i progu. Dopasowanie choćby słownika lub IDF z użyciem tego pliku pozwoliłoby wiadomościom walidacyjnym wpłynąć na reprezentację przed oceną.

- **Macierz pomyłek** pokaże poprawne przewidywania obu kategorii i osobno przeoczony spam (`FN`) oraz prawidłową pocztę oznaczoną jako spam (`FP`).
- **Czułość dla spamu** to odsetek wykrytych wśród wszystkich 20 wiadomości spamowych. **Odsetek fałszywych alarmów** to odsetek `FP` wśród 40 wiadomości `ham`.
- **Precyzja dla spamu** odpowie, jaki odsetek wiadomości oznaczonych jako spam faktycznie miał tę etykietę. Jej mianownikiem jest liczba przewidywań `spam`. **F1 dla spamu** podsumuje precyzję i czułość. Obok tej miary podamy liczby `FP` i `FN`. [Miary klasyfikacji](https://scikit-learn.org/stable/modules/model_evaluation.html#precision-recall-and-f-measures)

Punkt odniesienia „zawsze `ham`” daje 40 poprawnych decyzji na 60 i pomija wszystkie 20 spamów.

## 5. Niewiadome i możliwe korekty

- **Podobne wiadomości.** Porównanie fragmentów pięciu kolejnych słów wskazało dziewięć par podobnych wiadomości spamowych w `train.csv`. Jeśli będziemy porównywać warianty, powiązane wiadomości umieścimy w tej samej części wewnętrznego podziału, zachowując proporcje klas w miarę możliwości. Podobieństwo między oficjalnymi zbiorami pozostaje do sprawdzenia. Jeżeli je stwierdzimy, opiszemy wpływ na interpretację wyniku i zachowamy dostarczony podział. [Opis przygotowania korpusu](project/data/README.md)
- **Sygnały z tekstu.** Jeśli błędy na wewnętrznych podziałach będą dotyczyć krótkich fraz, porównamy wariant startowy z wariantem uwzględniającym także pary sąsiednich słów. Model może wówczas nauczyć się osobnej wagi dla pary, np. `nie jest`. Sprawdzimy również, czy na pomyłki mocno wpływają prefiksy odpowiedzi lub słowa z cytatów. W `train.csv` prefiks `Re:` występuje w 50 ze 120 wiadomości `ham` i w 4 z 60 wiadomości `spam`. Jeśli model silnie polega na takim sygnale, porównamy wariant pomijający dany element tekstu.
- **Próg decyzji.** Zaczniemy od domyślnego progu. Przed końcową oceną możemy porównać go z wyższym progiem na tych samych wewnętrznych podziałach `train.csv`. Pokażemy F1 oraz oba rodzaje błędów. Przy podobnym F1 wybiorę próg z mniejszą liczbą fałszywych alarmów, ponieważ błędne oznaczenie prawidłowej wiadomości uważam za poważniejsze niż przeoczenie spamu. Dla pozostałych zmian szukamy poprawy F1 na zebranych przewidywaniach dla części odłożonych i zgodnego kierunku w większości części. Pomysł zmiany progu po końcowej ocenie potraktujemy jako hipotezę do sprawdzenia na świeżych danych.
- **Przenoszenie wyniku.** To historyczna próbka o dydaktycznych proporcjach, a prawidłowa poczta pochodzi z części `easy_ham`. Ocena na współczesnej poczcie wymagałaby danych z tego środowiska i ponownego pomiaru obu rodzajów błędów. [Ograniczenia danych](project/data/README.md) · [Opis korpusu Apache](https://spamassassin.apache.org/old/publiccorpus/readme.html)

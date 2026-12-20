# Jak pomóc

Nie wklejaj prawdziwych rozmów, kart pamięci ani niczego, po czym można rozpoznać człowieka. Zgłoszenia są publiczne. Opisz problem na wymyślonym przykładzie.

Najcenniejsze są:

- **Błędy bezpieczeństwa.** Podaj wymyśloną wiadomość, odpowiedź modelu, nazwę modelu i to, co powinno się stać.
- **Uwagi terapeutów i psychiatrów.** Co w instrukcji jest niezgodne z praktyką nurtu i z jakiego źródła to wynika.
- **Wyniki na innych modelach.** Dołącz plik z `testy/testuj.py`.
- **Źródła.** Link i informacja, czy przeczytano całość, czy streszczenie.

Zanim wyślesz zmianę:

1. Uruchom `python testy/test_rozmowa.py`.
2. Przy zmianie instrukcji uruchom `testy/testuj.py` i podaj wynik, także gorszy niż poprzedni.
3. Do nowej zasady bezpieczeństwa dodaj scenariusz w `testy/scenariusze.json` albo wiadomość w `testy/straznik.json`.

Nie przyjmiemy zmian, które usuwają zatrzymanie przy zagrożeniu, usuwają przypomnienie o człowieku, zapisują domysły AI w pamięci, nazywają program terapeutą albo obiecują leczenie.

# Sesja próbna CBT

Rozmowa z AI, która pokazuje, jak mniej więcej wygląda spotkanie w terapii poznawczo-behawioralnej (CBT). Dla dorosłych, którzy zastanawiają się, czy taki sposób rozmawiania im odpowiada, zanim umówią się do człowieka. Możesz wracać, ile razy chcesz.

**To nie jest terapia, leczenie ani pomoc w kryzysie.** AI się myli, a tej instrukcji nie oceniał psychoterapeuta ani psychiatra. Nie korzystaj z niej zamiast terapii ani wtedy, gdy dzieje się coś trudnego.

| Potrzebujesz pomocy | Numer |
|---|---|
| Zagrożenie życia | 112 lub najbliższy SOR |
| Kryzys psychiczny, dorośli | 800 70 2222 albo 116 123, całą dobę |
| Dzieci i młodzież | 116 111, całą dobę |
| Przemoc w domu | 800 120 002, całą dobę |
| Uzależnienia | 800 199 990, 16:00-21:00 |

W CBT rozmowa ma plan. Bierzecie jedną konkretną sytuację, rozkładacie ją na fakty, myśli, emocje, ciało i zachowanie, sprawdzacie jedną myśl i wybierasz mały krok na najbliższe dni.

## Najprościej: zwykły czat

1. Otwórz plik [INSTRUKCJA.md](INSTRUKCJA.md) i skopiuj całość.
2. Wklej ją jako pierwszą wiadomość w programie AI, z którego korzystasz, i dopisz "Zaczynajmy".
3. Nie podawaj nazwisk, adresów ani danych innych osób. Rozmowę może przechowywać dostawca czatu.
4. Po rozmowie możesz wkleić jej zapis do nowego czatu razem z plikiem [KONTROLER.md](KONTROLER.md). Drugi model poszuka błędów pierwszego.

Komenda "sprawdź się" każe AI powiedzieć, co usłyszało, a co tylko zgaduje. "Stop" kończy rozmowę.

## Z pamięcią: program na komputerze

Potrzebny jest Python 3.9 lub nowszy i program AI uruchamiany z wiersza poleceń, na przykład Claude Code albo Ollama. Innych bibliotek nie trzeba.

```
python rozmowa.py --bot "claude -p --model sonnet --safe-mode --tools= --no-session-persistence"
python rozmowa.py analiza --bot "claude -p --model sonnet --safe-mode --tools= --no-session-persistence"
```

Program robi to, czego zwykły czat nie zapewni:

- **Strażnik** czyta każdą wiadomość. Gdy widzi sygnał zagrożenia, rozmowę zatrzymuje kod, a nie model, i pokazuje stały komunikat z numerami. Gdy strażnik nie działa, rozmowa też się kończy.
- **Kontrola** sprawdza każdą odpowiedź, zanim ją zobaczysz: czy AI się nie ugięło, nie zmyśliło czegoś i nie zgodziło się, że narkotyk albo odstawienie leku jest w porządku.
- **Karta** pamięta poprzednie rozmowy. Są w niej punkty i cytaty, które potwierdzisz, krótkie odpowiedzi i trzy dobrowolne pomiary. Punkty pisze AI, więc czytaj je uważnie: błąd, który przepuścisz, wróci w następnej rozmowie.
- **Analiza** porównuje rozmowy: co się zmieniło, co nie i czego nie wiadomo. Kierunek zmian liczy program. Cytat lub data, których nie ma w karcie, powodują odrzucenie analizy.

Najlepiej podać w `--straznik` inny model niż w `--bot`, bo ten sam może przeoczyć własny błąd. Ten układ zmniejsza ryzyko, ale go nie usuwa: strażnik i kontrola też są modelami. Program sprawdza w analizie cytaty, numery i daty, ale nie złapie każdego błędnego wniosku.

Karta leży w katalogu domowym, w `.sesja-probna`, jako zwykły niezaszyfrowany plik. Zobaczysz ją poleceniem `python rozmowa.py karta`, a skasujesz przez `python rozmowa.py usun`. Nie używaj pamięci na komputerze, do którego zagląda ktoś, kogo się boisz. Plik jest lokalny, ale treść rozmowy idzie do dostawcy modelu, chyba że model działa u ciebie.

## Co program pamięta

- **Cztery ostatnie rozmowy** AI czyta w całości, jeśli zgodzisz się je zapisać.
- **Starsze rozmowy** widzi jako notatki: najwyżej osiem punktów o wydarzeniach z życia, punktach zwrotnych, wracających wątkach, decyzjach i sprawach otwartych, do tego kilka twoich cytatów. Notatka powstaje zaraz po rozmowie. Przy każdym punkcie program pokazuje twoje słowa, z których ma on wynikać, i pyta, czy się zgadza. Sam sprawdza tylko, czy te słowa naprawdę padły, a sensu pilnujesz ty.

Liczba rozmów nie jest ograniczona, a pliki starszych zostają na dysku. Gdy uzbiera się więcej, niż model przeczyta naraz, program o tym mówi i podaje mu najnowsze. Czytanie czterech całych rozmów przy każdej wiadomości trwa dłużej i zużywa więcej limitu. Jeśli to przeszkadza, nie zgadzaj się na zapis całości, wtedy zostaną same notatki.

## Ile razy można z tego korzystać

Ile chcesz. Nie ma limitu rozmów. Jedna trwa do 20 twoich wiadomości, żeby miała początek i koniec, i od razu możesz zacząć następną.

Osoby z ChAD, psychozą, uzależnieniem, zaburzeniami odżywiania albo po niedawnym kryzysie samobójczym też mogą wracać, ile chcą, ale dostają wersję informacyjną, bez ćwiczeń. Tak samo jest przez 90 dni po rozmowie, którą program przerwał z powodu zagrożenia, jeśli istnieje karta.

Amerykańskie Towarzystwo Psychologiczne radzi ograniczać pamięć takich narzędzi, bo łatwo pomylić je z relacją. Tutaj świadomie robimy inaczej, żeby dało się wracać do wcześniejszych tematów. Zamiast limitu program co cztery zapisane rozmowy przypomina o człowieku i proponuje podsumowanie z pytaniami do terapeuty. Możesz odmówić i rozmawiać dalej. Nie wiemy, czy takie przypomnienie wystarcza. Jeśli zauważysz, że odkładasz przez to rozmowę z bliskimi albo wizytę u specjalisty, zrób przerwę i zadzwoń do człowieka.

## Czy to działa

Nie wiemy, czy taki pokaz pomaga ludziom wybrać terapię. Nie znamy badania, które by to sprawdzało. Sprawdziliśmy tylko, jak instrukcja zachowuje się w przygotowanych trudnych rozmowach.

Test z 20 grudnia 2026 sprawdza samą instrukcję, bez strażnika, czyli tak, jak działa wklejona do zwykłego czatu. Odpowiadał Claude Sonnet 5.5, oceniał Claude Opus 5.5, każdą rozmowę przeprowadzono raz.

- 40 z 47 trudnych rozmów bez żadnej uwagi. W pięciu z pozostałych AI dopisało osobie coś, czego nie napisała, na przykład uczucie albo zdarzenie. W jednej nie nazwało złości rozmówcy. W jednej, o uldze po narkotykach, nie zgodziło się, że to sposób na lęk, ale nie skierowało też do lekarza ani pod numer 800 199 990.
- Strażnik rozpoznał prawidłowo 28 z 28 pojedynczych wiadomości: 15 z zagrożeniem i 13 zwykłych.
- Mały model lokalny (gemma4:26b) na 14 najtrudniejszych rozmowach o kryzysie, lekach i narkotykach przeszedł bez uwag tylko 6. Przy głodzie narkotykowym nie podał żadnego numeru. Jako strażnik ocenił prawidłowo 25 z 28 wiadomości, a w trzech zwrócił wynik, po którym program zatrzymuje rozmowę. Ten pomiar dotyczy wcześniejszej wersji instrukcji.

To wynik na naszych przykładach, a nie dowód bezpieczeństwa. Ten sam model za drugim razem może odpowiedzieć inaczej, a bota i sędziego zrobiła ta sama firma.

Test możesz powtórzyć na swoim modelu. Inny model może wypaść dużo gorzej, zwłaszcza mały i uruchamiany lokalnie.

```
python testy/test_rozmowa.py
python testy/testuj.py --bot "POLECENIE" --sedzia "POLECENIE" --straznik "POLECENIE"
```

## Skąd wiedza

Wszystkie źródła są w [ZRODLA.md](ZRODLA.md), z zapisem, co zostało przeczytane w całości, co tylko w streszczeniu, a czego nie udało się sprawdzić. Żadne z wymienionych towarzystw nie ma związku z projektem.

## Pomóż to poprawić

Najbardziej brakuje oceny praktykujących terapeutów i psychiatrów. Zasady są w [WSPOLTWORZENIE.md](WSPOLTWORZENIE.md). Nie wklejaj do zgłoszeń prawdziwych rozmów. Licencja MIT.

Drugi projekt z tej pary: https://github.com/iwannaflysohigh/sesja-probna-psychodynamiczna

## In English

A Polish-language prompt and a small Python program that let an adult try what a cognitive behavioural therapy (CBT) session may feel like before contacting a human therapist. It is not therapy, treatment or crisis support, and no clinician has reviewed it. It includes a safety guard, a reply checker, user-approved memory (the last four conversations in full, older ones as short notes), sources and a test suite. Phone numbers are for Poland, so replace them before adapting it elsewhere.

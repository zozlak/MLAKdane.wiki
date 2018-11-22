Istnieją dwa główne kroki agregacji:

1. Agregacja z poziomu danych jednostkowych (*składka danego typu od danego pracodawcy w danym miesiącu dla absolwenta danego kierunku studiów*) do poziomu wstępnie zagregowanego (w wypadku standardowych zbiorów danych do poziomu *wartości wskaźników w danym miesiącu dla absolwenta danego kierunku studiów*).
    * Realizowana funkcją *agreguj_do_miesiecy()*.
    * Jako że funkcja *agreguj_do_miesiecy()* przyjmuje zmienne grupujące jako argument, istnieje możliwość dokonania wstępnej agregacji do innego poziomu, np. dla analiz pogłębionych w podziale na PKD dane agregowane były w tym kroku do poziomu *wartości wskaźników w danym miesiącu dla absolwenta danego kierunku studiów w podziale na kody PKD pracodawców*.
    * Struktura danych wejściowych i wyjściowych jest w tym kroku zasadniczo różna - dane wejściowe zawierają informacje o cechach poszczególnych typów składek (np. *składka wskazująca na bycie bezrobotnym*, *składka wskazująca na pracę na etacie*, itd.), natomiast dane wyjściowe zawierają wskaźniki o definicji zgodnej z opisaną w pliku 
2. Agregacja z poziomu miesięcy do określonego okresu (tzw. *okienka czasu*).
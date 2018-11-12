Uwagi:

* kolory nie mają znaczenia (służą jedynie jednoznacznemu rozróżnieniu przecięć od rozgałęzień)
* legenda:
    * romby - zbiory danych
    * prostokąty - funkcje pakietu *MLAKdane*
* dla przejrzystości pominięto funkcje pomocnicze, których wynik nie jest w procesie przetwarzania utrwalany w postaci pliku danych na dysku twardym (np. rodzinę funkcji `przygotuj_zduN().R` wywoływaną wewnętrznie przez `przygotuj_zus()` czy `oblicz_zmienne_pochodne()` wywoływaną przez `agreguj_do_miesiecy()` i `agreguj_do_okresu()`)

![przepływ danych](data_flow.svg)
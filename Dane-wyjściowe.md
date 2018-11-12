Dane wyjściowe obejmują dwa pliki:

* Zbiór na poziomie agregacji *absolwenta kierunku studiów* w tzw. *postaci szerokiej* (tzn. ten sam wskaźnik obliczony dla różnych *okienek czasu*, np. 1. i 2. roku po uzyskaniu dyplomu, znajdują się w oddzielnych kolumnach - patrz [konwencja nazewnictwa zmiennych](https://github.com/zozlak/MLAKdane/wiki/Rodzaje-wska%C5%BAnik%C3%B3w#4-cz%C5%82on---okienko-czasu)).
* Zbiór na poziomie agregacji *absolwent kierunku studiów w danym miesiącu kalendarzowym*, czyli w tzw. *postaci długiej* (różne okresy, tu miesiące, przechowywane jako osobne wiersze w zbiorze).  
    * Zbiór ten używany jest w ELA do generowania wykresów zmian wartości wskaźnika w czasie
    * Zbiór ten zawiera jedynie kilka wybranych wskaźników, które w raportach ELA wykorzystywane są na tym poziomie agregacji.  
      Ograniczenie liczby wskaźników odbywa się przez prosty wybór z miennych ze zbioru generowanego przez funkcję `agreguj_do_miesiecy()` - patrz [przeływ danych](https://github.com/zozlak/MLAKdane/wiki/Przepływ-danych)

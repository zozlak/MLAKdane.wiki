# MLAKdane wiki

Pakiet *MLAKdane* przygotowuje dane wykorzystywane do generowania raportów ELA - http://ela.nauka.gov.pl/.

* **Sekwencję wywołan funkcji pakieru MLAKdane prowadzącą do wygenerowania danych używanych w raportach ELA** zawiera plik [Generowanie_danych.R](https://github.com/zozlak/MLAKdane/blob/master/vignettes/Generowanie_danych.R)
* **Aktualna lista wyliczanych wskaźników** wraz ze wskazaniem funkcji, w której są wyliczane, znajduje się w arkuszu kalkulacyjnym w pliku **[vignettes/definicje_zmiennych.xlsx](https://github.com/zozlak/MLAKdane/blob/master/vignettes/definicje_zmiennych.xlsx?raw=true)**

## Schemat przetwarzania danych

W ogólnym zarysie przygotowanie danych składa się z następujących kroków:

* [Wyczyszczenia](https://github.com/zozlak/MLAKdane/wiki/Czyszczenie-danych) [czyszczenie danych](https://github.com/zozlak/MLAKdane/wiki/Dane-wejściowe).
* [Złączenia danych wejściowych](https://github.com/zozlak/MLAKdane/wiki/Złączenie-danych) w zdenormalizowany zbiór na poziomie jednostkowym (*tytuł ubezpieczenia ZUS od danego płatnika składek w danym miesiącu kalendarzowym dla absolwenta danego kierunku studiów*).
* [Agregowania zbioru danych jednostkowych](https://github.com/zozlak/MLAKdane/wiki/Kroki-agregacji) (np. do poziomu *absolwent danego kierunku studiów w danym miesiącu kalendarzowym* albo *absolwent danego kierunku studiów w pierwszym roku po uzyskaniu dyplomu*, itd.) połączonego z wyliczaniem wskaźników właściwych dla danego poziomu agregacji - patrz [rodzaje wyliczanych wskaźników](https://github.com/zozlak/MLAKdane/wiki/Rodzaje-wskaźników).
* Połączenia wyliczonych wskaźników w kilka zbiorów danych ze względu na poziom agregacji i ich eksportu do plików wynikowych - patrz [dane wyjściowe](https://github.com/zozlak/MLAKdane/wiki/Dane-wyjściowe).

**Dokładny przepływ danych opisany został na stronie [przepływ danych](https://github.com/zozlak/MLAKdane/wiki/Przepływ-danych).**

## Technologia

Pakiet *MLAKdane* napisany jest w [R](https://www.r-project.org/), jako backend obliczeniowy wykorzystywany jest jednak [Spark](https://spark.apache.org/).

Wykorzystanie *Sparka* zapewnia możliwość efektywnego zrównoleglania przeprowadzanych obliczeń, co znakomicie skraca czas ich przeprowadzania. Przy tym *R* zapewnia bardzo dobrą i łatwą integrację ze *Sparkiem* poprzez pakiety [dplyr](https://dplyr.tidyverse.org/) i [sparklyr](https://spark.rstudio.com/)

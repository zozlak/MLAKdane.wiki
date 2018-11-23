# Rodzaje wyliczanych wskaźników

Zmienne generowane przez pakiet *MLAKdane* podzielić można na kilka głównych grup:

* Zmienne kopiowane ze zbioru *ZDAU* (patrz [dane wejściowe](https://github.com/zozlak/MLAKdane/wiki/Dane-wejściowe)).
* **Wskaźniki okienkowe** - Wskaźniki wyliczane na poziomie agregacji *absolwent kierunku studiów* (takim samym, jak zbiór *ZDAU*) dla zadanych *okienek czasu* (np. *średnie zarobki w N-tym roku po uzyskaniu dyplomu*). Wartości zmiennych dla poszczególnych *okienek czasu* zapisywane są w kolumnach (w tzw. *postaci szerokiej*).
    * Proces ich wyliczania został dokładniej opisany na stronie [kroki agregacji](https://github.com/zozlak/MLAKdane/wiki/Kroki-agregacji)
* **Wskaźniki stałe** - wskaźniki na poziomie agregacji *absolwent kierunku studiów* (takim samym, jak zbiór *ZDAU*), których definicja dokładnie określa okres, do jakiego odnosi się wskaźnik (np. *ile miesięcy upłynęło do uzyskania pracy na etat*).
    * Sposób ich wyliczania został dokładniej opisany na stronie [stałe](https://github.com/zozlak/MLAKdane/wiki/Stałe)
* **Wskaźniki miesięczne** - wskaźniki wyliczane na poziomie agregacji *absolwent kierunku studiów w danym miesiącu kalendarzowym*. Wartości tych zmiennych odpowiadające poszczególnym miesiącom zapisywane są w wierszach (w tzw. *postaci długiej*).
    * Z technicznego punktu widzenia jest to szczególna postać *wskaźników okienkowych* - patrz [kroki agregacji](https://github.com/zozlak/MLAKdane/wiki/Kroki-agregacji)

Dokładny wykaz zmiennych wraz ze wskazaniem, która funkcja pakietu *MLAKdane* odpowiedzialna jest za ich wyliczenie znajduje się w [pliku definicji zmiennych](https://github.com/zozlak/MLAKdane/blob/master/vignettes/definicje_zmiennych.xlsx) przechowywanym w repozytorium git pakietu *MLAKdane*.

## Schemat nazewnictwa zmiennych

Aby ułatwić posługiwanie się wyliczanymi przez pakiet *MLAKdane* zbiorami danych przyjęta została następująca konwencja nazewnictwa generowanych zmiennych:

* Człony nazwy zmiennej rozdzielane znakiem podkreślenia (*_*)
* Nazwy *zmiennych okienkowych* składają się z od 2 do 4 członów, a stałych z 1 do 3 członów (patrz tabele ponizej).
* Człony przydzielane są od lewej do prawej (a więc może np. brakować 3 i 4 członu, ale niemożliwa jest sytuacja, gdy brakuje tylko członu 2).

Niestety w przyczyn historycznych istnieją zmienne wymykające się opisanej konwencji.

### 1. człon - rodzaj zmiennej

człon | opis
------|-------
NM	  | liczba miesięcy
PM	  | procent miesięcy
SZ	  | suma zarobków
EZ	  | średnie zarobki
TP	  | liczba miesięcy do uzyskania pierwszej pracy
UP	  | liczba utrat pracy
IF	  | należenie do pewnej podzbiorowości, np. IF_E – czy pracował na etacie, IF_ST czy był studentem
NP	  | liczba pracodawców
NPN	  | liczba nowych pracodawców
EP	  | średnia liczba pracodawców
PP	  | procent pracodawców
EPM	  | średnia liczba pracodawco-miesięcy
ENPN  | średnia liczba nowych pracodawców (w przeliczeniu na 12 miesięcy)
ENUP  | średnia liczba utrat pracy (w przeliczeniu na 12 miesięcy)

### 2. człon - sytuacja na rynku pracy

człon | opis
------|-------
E	    | etat
S	    | samoz
N	    | netat
P	    | etat/netat/samoz
Z	    | etat/netat
ES	  | etat/samoz
BD	  | brak danych ZUS
D	    | opieka nad dzieckiem
M	    | mundurowy
J	    | sędzia, itp.
B	    | bezrobocie wliczając brak danych ZUS
B2	  | bezrobocie pomijając braki danych ZUS
I	    | inny tytuł ubezpieczenia ZUS
II	  | wyłącznie składnik z tytułu „inne”
BP	  | bez etat/netat/samoz
BE	  | bez etatu
ST	  | student
X	    | dowolna
ZN	  | etat/netat w nauce
EN	  | etat w nauce
ZNPN  | etat/netat jednocześnie w nauce i poza nauką
ZPN	  | etat/netat poza nauką
PND	  | etat/netat/samoz i brak opieki nad dzieckiem
ZND	  | etat/netat i brak opieki nad dzieckiem
END	  | etat i brak opieki nad dzieckiem
NND	  | netat i brak opieki nad dzieckiem

### 3. człon - studiowanie/kariera naukowa

człon | opis
------|-------
S	    | dla miesięcy, w których studiował (wszystko jedno, czy na tym samym, czy innym kierunku studiów)
N	    | dla miesięcy, w których nie studiował na żadnym kierunku studiów
K	    | dla miesięcy, w których studiował na danym (identyfikowanym przez ID_ZDAU) kierunku studiów – implikuje bycie stałą!
R	    | dla miesięcy przed rozpoczęciem danego (identyfikowanego przez ID_ZDAU) kierunku studiów – implikuje bycie stałą!
ST	  | dla miesięcy, w których studiował – implikuje bycie stałą!
SLIC  | okres ukończonych jako pierwsze studiów licencjackich
SMGR  | okres ukończonych jako pierwsze studiów magisterskich
SDR	  | okres ukończonych jako pierwsze studiów doktoranckich
DR	  | okres od uzyskania pierwszego tytułu doktora do uzyskania pierwszego tytułu doktora habilitowanego
HAB	  | okres od uzyskania pierwszego tytułu doktora habilitowanego do uzyskania tytułu profesora
PROF  | okres od uzyskania tytułu profesora

### 4. człon - okienko czasu

 człon | opis
-------|-------
Mx	   | x-ty rok przed uzyskaniu dyplomu
Px	   | x-ty rok po uzyskaniem dyplomu
*brak* | okres od 1 miesiąca po uzyskaniu dyplomu do końca badanego okresu lub stała

Czyszczenie danych obejmuje:

* Standaryzację nazw zmiennych (w szczególności zawierających identyfikatory, na podstawie których następują złączanie danych z różnych zbiorów).
* Usunięcie niepotrzebnych zmiennych.
* Konwersję dat na liczbę miesięcy.

Dodatkowo w wypadku zbioru opisującego powiaty jest on konwertowany z postaci *szerokiej* (kombinacja kodu pocztowego i kodu TERYT powiatu w wierszach, wartości wskaźników GUS w poszczególnych miesiącach/latach w kolumnach) na *długą* (kombinacja kodu pocztowego i kodu TERYT powiatu oraz daty wyrażonej jako rok i miesiąc w wierszach, poszczególne wskaźniki GUS w kolumnach) i agregowany do poziomu agreagacji *trzy pierwsze cyfry kodu pocztowego w danym miesiącu* (*trzy pierwsze cyfry kodu pocztowego* to identyfikator lokalizacji przekazywany w zbiorach ZUS).

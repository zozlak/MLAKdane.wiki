*Wskaźniki stałymi* nazywane są te wskaźniki, których definicja jednoznacznie określa okres, który opisują, np. *liczba miesięcy od uzyskania dyplomu do podjęcia pierwszej pracy na etat*. *Wskaźniki stałe* zawsze wyliczane są na poziomie agreagacji *absolwent danego kierunku studiów*.

Różne *wskaźniki stałe* wyliczane są za pomocą różnych funkcji pakietu MLAKdane. Pogrupowanie dokonane zostało na podstawie zakresu potrzebnych danych do wyliczenia poszczególnych wskaźników danych wejściowych:

(patrz diagram [przepływu danych](https://github.com/zozlak/MLAKdane/wiki/Przep%C5%82yw-danych); więcej informacji o zbiorze *baza* dostępnych jest [tutaj](https://github.com/zozlak/MLAKdane/wiki/Z%C5%82%C4%85czenie-danych))

| funkcja                    | zbiory wejściowe  |
|----------------------------|-------------------|
| `oblicz_zmienne_czasowe()` | baza, utrataPracy |
| `oblicz_stale()`           | baza, zdau        |
| `oblicz_studyp()`          | zdau, kierunki    |
# Mini-SIEM

> **Status:** w budowie. Reguły i panel opisane niżej to plan, a nie gotowe funkcje.

## Co to jest

Mini-SIEM zbiera logi, czyli dzienniki zdarzeń systemu, wykrywa w nich podejrzane zachowania i pokazuje alerty. Przykład: 5 nieudanych logowań z jednego adresu w ciągu 60 sekund może oznaczać zgadywanie hasła. Pierwszym źródłem są logi SSH z Ubuntu, później dojdą logi z Windowsa.

Buduję go od zera, żeby zrozumieć, jak SIEM działa w środku, i nauczyć się pracy z logami, sieci, Pythona i pisania reguł detekcji.

## Co ma wykrywać

| Reguła | Kiedy alarmuje | MITRE ATT&CK | Możliwy fałszywy alarm |
|---|---|---|---|
| Brute force | 5 błędnych logowań z jednego IP w ciągu 60 sekund | T1110 | Skrypt lub program ze starym hasłem |
| Udane włamanie | Poprawne logowanie z IP, które w ostatnich 10 minutach uruchomiło regułę brute force | T1078 | Właściciel konta, który przypomniał sobie hasło |
| Nowy administrator | Nowe konto lub dodanie konta do grupy sudo | T1136.001, T1098.007 | Zwykła praca administratora |

## Jak działa

```mermaid
flowchart LR
    A[Log SSH] --> B[Parser] --> C[(Baza SQLite)]
    C -->|zdarzenia| D[Reguły]
    D -->|alerty| C
    C --> E[Panel Flask]
```

1. **Parser** zamienia linię logu na zdarzenie z polami, takimi jak czas, host, użytkownik i IP.
2. **Baza** przechowuje zdarzenia i alerty.
3. **Reguły** szukają w zdarzeniach podejrzanych wzorców i zapisują alerty.
4. **Panel** pokazuje alerty w przeglądarce.

## Technologie

Python, SQLite, Flask, YAML, pytest. Pierwsze źródło logów: OpenSSH na Ubuntu.

## Zasady testów

Ataki testowe uruchamiam wyłącznie na własnym sprzęcie i we własnej sieci. Próbki logów trafią do repozytorium dopiero po usunięciu prawdziwych adresów IP i nazw kont.

## Plany

- logi logowania z Windowsa
- porównanie z Wazuhem, darmowym SIEM-em: co wykrył on, a co mój system

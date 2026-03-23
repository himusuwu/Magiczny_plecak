# Magiczny plecak — projekt (Java)

## O projekcie
Ten projekt zostal przygotowany jako **zadanie ze studiow** z przedmiotu GUI w jezyku Java.

Aplikacja przedstawia prosty system symulujacy **magiczny plecak bohatera**:
- dodawanie i usuwanie przedmiotow,
- limit lacznej wagi,
- filtrowanie "bezwartosciowych" elementow,
- sortowanie i wyszukiwanie,
- obsluge przedmiotow, ktore mozna uzywac.

> To jest **przykladowe rozwiazanie** zadania — nie jest to jedyna mozliwa implementacja.

## Zakres funkcjonalnosci
- model ekwipunku (`MagicBackpack`):
  - przechowywanie elementow w dynamicznie powiekszanej tablicy,
  - kontrola maksymalnej nosnosci (`maxWeight`),
  - statystyki: liczba przedmiotow, wartosc, waga, podzial na cenne i junk;
- model przedmiotow (`Item` + klasy dziedziczace):
  - `Potion`, `Weapon`, `Treasure`, `Junk`,
  - wspolny kontrakt porownywania (`Comparable<Item>`) — sortowanie naturalne po wartosci malejaco,
  - formatowany podglad informacji (`toString()`);
- interfejs uzywalnosci (`Usable`):
  - metody `use()` i `isConsumed()`,
  - implementacja dla mikstur i broni (zuzycie po uzyciu);
- iterator plecaka (`BackpackIterator`):
  - dedykowany iterator z pomijaniem przedmiotow bezwartosciowych,
  - obsluga petli `for-each` po "magicznym" widoku zawartosci;
- operacje na zawartosci:
  - wyszukiwanie po nazwie (`findByName`),
  - pobieranie aktualnie uzywalnych obiektow (`findUsableItems`),
  - debugowy podglad pelnej zawartosci (`displayAllIncludingJunk`);
- sortowanie niestandardowe (`Comparator`):
  - alfabetycznie (`ItemNameComparator`),
  - po wadze (`ItemWeightComparator`, z tie-breakerem po wartosci).

## Struktura projektu
- `task04/`:
  - `Main.java` — scenariusz demonstracyjny,
  - `MagicBackpack.java` — glowna logika plecaka,
  - `BackpackIterator.java` — iterator filtrujacy,
  - `ItemNameComparator.java`, `ItemWeightComparator.java` — komparatory,
  - `interfaces/Usable.java` — kontrakt dla przedmiotow uzywalnych,
  - `items/` — klasy modelu przedmiotow.
- `build/` — katalog na skompilowane klasy.

## Uruchomienie
W katalogu projektu:

```bash
javac -d build task04/interfaces/*.java task04/items/*.java task04/*.java
java -cp build task04.Main
```

## Uwagi
- Projekt ma charakter edukacyjny i demonstracyjny.
- Kod skupia sie na cwiczeniu podstaw OOP, interfejsow, iteratora, komparatorow oraz pracy na tablicach dynamicznie powiekszanych.

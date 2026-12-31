# Divinator

> Tu są gotowe wydania Divinatora (exe + SHA-256), z których korzysta też wbudowana aktualizacja. / Ready-made Divinator releases, also used by the built-in updater.

**Price overlay for Path of Exile 2.** Press one key over an item: currency prices from poe.ninja, uniques and rares priced on the
GGG trade site with a mod-by-mod comparison against your item. Polish and English menus. One small `.exe`, no installer.
*[English section below.](#english)*

Overlay do Path of Exile 2: pokazuje cenę przedmiotu z currency exchange (dane z [poe.ninja](https://poe.ninja/poe2)),
a unikaty i przedmioty rzadkie wycenia na rynku GGG. Menu po polsku albo po angielsku (przełącznik PL / EN w ustawieniach).

| Dymek z ceną | Kurs GGG na żywo (2× przycisk) |
|---|---|
| ![Dymek](docs/dymek.png) | ![Kurs](docs/kurs.png) |

![Okno wyceny](docs/okno-wyceny.png)

## Jak używać

1. Pobierz `Divinator-x.y.z.zip` z [Releases](https://github.com/snake-in-prod/Divinator-releases/releases/latest), rozpakuj i uruchom `Divinator.exe`.
2. Poczekaj, aż w oknie pojawi się „Ceny z poe.ninja: ...”.
3. Domyślny przycisk to `~` (nad Tabem). Zmienisz go w polu „Przycisk”, także na boczny przycisk myszy.
4. W grze (Windowed Fullscreen, język angielski) najedź na przedmiot i wciśnij przycisk.

Ceny walut mają trend z 7 dni (▲ / ▼) i mały wykres w dymku. Ostatni cennik jest zapisany na dysku, więc po starcie ceny są od razu, także bez internetu.

### Unikaty i przedmioty rzadkie: rynek GGG

Przedmioty, których nie ma na poe.ninja, program wycenia na rynku GGG (pathofexile.com/trade2, tylko natychmiastowy zakup):

- **Unikat:** szybki dymek z medianą i najtańszą ofertą. **Wciśnij przycisk jeszcze raz**, póki widać dymek, a otworzy się okno szczegółowe.
- **Przedmiot rzadki** (oraz magiczne waystone'y i tablety): od razu okno wyceny. Mody i sumy są zaznaczone, z zakresem min / max
  = wartość z przedmiotu ±5% (zmienisz w ustawieniach). Mody i sumy liczą się razem do „ile musi pasować”. Właściwości (pancerz, DPS)
  GGG sprawdza zawsze, więc mają tylko „min”, a poziom przedmiotu i spaczenie są domyślnie odznaczone. Mody mają oznaczenie prefiks / sufiks i tier (T1, T2...), są też sumy
  jak na stronie wymiany (łączny opór, życie, atrybuty), DPS, pDPS, eDPS, obrona, poziom przedmiotu i spaczenie. „Szukaj” albo Enter, Esc wraca do gry.
- Wyniki to tabela porównania: Twój przedmiot w pierwszym wierszu, pod nim oferty. Zielone = tyle co u Ciebie albo więcej, czerwone = mniej.
- Do wyboru: natychmiastowy zakup / sprzedawca online / wszystkie oferty oraz „jedna oferta na sprzedawcę” (domyślnie włączone).
- Najedź na ofertę w tabeli: jej mody z tierami. Kliknij ofertę: gotowa wiadomość do sprzedawcy w schowku (w grze: Enter, Ctrl+V, Enter).
- „Poszerz zakres”: min / max o 10% szerzej i jeden mod mniej musi pasować. „Skopiuj cenę do sprzedaży”: np. `~b/o 20 exalted` do notatki przedmiotu.
- Magiczne klejnoty, charmy i flaski też idą na rynek. W ustawieniach wybierzesz, które rodzaje filtrów są domyślnie zaznaczone.
- **Wartość Twojego przedmiotu:** najtańsza oferta co najmniej tak dobra jak Twoja, minus 5%. Gdy Twój jest lepszy od wszystkich
  ofert: co najmniej mediana słabszych. Podejrzanie tanie oferty (poniżej połowy mediany) są oznaczone „?” i pomijane.
- „Porównaj z poprzednim”: dwa ostatnio wyceniane przedmioty obok siebie. Skróty: 1–9 zaznacza mody, + / − zakres, Enter, Esc.

![Porównanie](docs/porownanie.png)

### Waluty: kurs na żywo i obserwowane ceny

- Wciśnij przycisk drugi raz na walucie: aktualne oferty z wymiany walut GGG (kupisz za / sprzedasz za, gracze online).
- „Obserwowane ceny” w ustawieniach: np. „Divine Orb > 320 ex”. Gdy cena przekroczy próg, pojawi się powiadomienie przy zegarze
  (sprawdzane przy zwykłym odświeżaniu cen, bez dodatkowych zapytań).
- Historia sprawdzeń zostaje po restarcie; wpis z rynku GGG da się kliknąć, żeby otworzyć wyszukiwanie.

![Ustawienia](docs/ustawienia.png)
- „Otwórz na stronie” albo menu ikony > „Otwórz ostatnie wyszukiwanie” otwiera to samo wyszukiwanie w przeglądarce.

Prefiksy i sufiksy widać dzięki opisowi zaawansowanemu (Ctrl+Alt+C, włączony w ustawieniach). Program przestrzega limitów zapytań GGG:
gdy limit się wyczerpie, nie pyta wcale, tylko pokazuje, ile poczekać.

Lista run w ekspedycji i łup na ziemi: ten sam przycisk, ale kursor nie może stać na przedmiocie.
Program robi wtedy jeden zrzut ekranu, czyta go na Twoim komputerze i od razu usuwa z pamięci.
Zielona ramka = najwięcej warte z odczytanych, a nad listą jest suma. „?” = nie odczytano nazwy albo nie ma jej na poe.ninja.

- Nie działa? Kliknij w ustawieniach „Test odczytu”.
- Zamknięcie okna chowa program do ikony przy zegarze. Prawy przycisk na ikonie > Zakończ.
- Nie działa w grze? Jeśli gra jest uruchomiona jako administrator, uruchom tak samo `Divinator.exe`.
- Ustawienia z PoE2 Cena 1.5 przenoszą się same.

### Ocena mapek (waystone'y)

Najedź na waystone i wciśnij przycisk cen: od razu widzisz **SUPER / DOBRA / SŁABA** i punkty 0–100, bez internetu.
Liczą się Item Rarity, Monster Rarity, Pack Size i Monster Effectiveness (progi i wagi w Ustawienia → „Ocena mapek”;
domyślnie 25 / 18 / 15 / 30 %). Każdy mod waystone'a dokłada stałą wartość, np. jeden mod na rarity to 10–16 %.
Dymek pokazuje też szacunkowy mnożnik lootu, groźne mody na czerwono (np. -max res, Temporal Chains, Ignited Ground;
listę zmienisz) i licznik mapek z tej sesji. Drugie wciśnięcie na tej samej mapce = cena na rynku GGG.

### Podział łupu

Ustawienia → „Podział łupu” albo menu ikony. Wpisz waluty albo w grze najedź na stack w skrytce i wciśnij **F1**
(osobny „Przycisk podziału łupu”, zmienisz w ustawieniach; okno nie musi być otwarte). Dopisz osoby z wagą udziału i zwrotem kosztów. Program liczy wartość z poe.ninja i pokazuje, kto komu
co daje (całymi sztukami, od najcenniejszych). „Nowa wspólna sesja” daje kod: reszta party dołącza i każdy wpisuje to, co ma u siebie.
**Wszystko leży w jednym schowku (np. gildii)**: każdy skanuje swoje, łup trafia do wspólnego guild stasha, a program pokazuje,
co kto bierze ze schowka i ile wniósł. Lista i sesja zostają po restarcie i aktualizacji. Program niczego nie czyta ze skrytki.

### Serwer Divinatora i prywatność

Program łączy się z `divinator.herpai.cloud` tylko po to, żeby: sprawdzić ogłoszenia (przy starcie i co 6 godzin), pobrać kopię
listy modów GGG i obsłużyć wspólną sesję podziału łupu (nazwa, którą wpiszesz, i dodane przedmioty; sesja znika po 24 godzinach).
Zgłoszenie błędu wysyła się tylko po kliknięciu „Wyślij zgłoszenie błędu”, z podglądem tego, co pójdzie. Serwer nie zapisuje
adresów IP. Gdy serwer nie odpowiada, wszystko poza wspólną sesją działa jak wcześniej.

## Zasady

- Jedno wciśnięcie przycisku = najwyżej jedno Ctrl+C (albo Ctrl+Alt+C) i jeden odczyt schowka albo ekranu. Nic nie dzieje się samo, na timerze ani po ruchu myszy.
- Rynek GGG: najwyżej jedno wyszukiwanie i jedno pobranie ofert na wciśnięcie albo kliknięcie „Szukaj”.
- Program nie czyta pamięci ani plików gry.
- Zrzut ekranu czyta OCR wbudowany w Windows, tylko w pamięci. Nie trafia na dysk ani do internetu.

## Aktualizacje

Program sprawdza GitHub przy starcie i co 6 godzin (wyłącznik „Sprawdzaj aktualizacje” w ustawieniach), a przycisk „Sprawdź teraz” sprawdza od razu.
Nowa wersja instaluje się dopiero po kliknięciu „Aktualizuj do X”. Plik jest pobierany tylko po HTTPS z tego repozytorium
z publicznego repo z wydaniami (snake-in-prod/Divinator-releases) i sprawdzany sumą SHA-256 z pliku `Divinator.exe.sha256` z tego samego wydania. Ustawienia zostają.

---

<a name="english"></a>
## English

Price overlay for Path of Exile 2 (currency exchange prices from poe.ninja). Switch the menu language with PL / EN in settings.

1. Download `Divinator-x.y.z.zip` from [Releases](https://github.com/snake-in-prod/Divinator-releases/releases/latest), unzip, run `Divinator.exe`.
2. In game (Windowed Fullscreen, English client) hover an item and press `~` (configurable, side mouse buttons work too).
3. Cursor not on an item: the screen is read once (expedition rune list, ground loot) and prices appear next to names.

Uniques and rares are priced on the GGG trade site: uniques get a quick popup (press again for details), rares open a window
where you pick mods (prefix/suffix, tiers), totals, DPS, defences and min/max ranges (default ±5%). Results are a comparison table
against your item, with an estimated value of your item, suspiciously cheap listings flagged, and a click-to-copy message to the seller.
Press the key twice on currency for the live GGG exchange rate. Watched prices notify you from the tray. GGG rate limits are respected.

Map rating: hover a waystone and press the price key for an instant **SUPER / GOOD / WEAK** verdict with 0–100 points (no internet), from Item Rarity, Monster Rarity, Pack Size and Monster Effectiveness with your own thresholds and weights, an estimated loot multiplier, dangerous mods in red and a session counter. Press again for the trade price.
Loot split: enter currency (or hover stacks and press F1, a separate configurable hotkey), people, share weights and costs; it shows who gives what to whom, locally or in a shared session with a code.
The app talks to divinator.herpai.cloud only for announcements, a cached GGG mod list, shared loot-split sessions (deleted after 24 h) and error reports you send yourself. No IP addresses are stored.

One press = at most one Ctrl+C and one clipboard or screen read. No game memory or files are read.
The screenshot is read by the built-in Windows OCR in memory only and is never saved or sent anywhere.
Updates come only from the public snake-in-prod/Divinator-releases repository over HTTPS, are verified with SHA-256 and install only after you click "Update to X".

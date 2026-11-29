# Mahjong Nasz

Pasjans Mahjong w przeglądarce: czysty HTML, CSS i JavaScript, bez zależności i bez budowania.

**Zagraj:** https://zbludzakowe-zabawy.github.io/MahjongNasz/

## Aplikacja na telefon

Gra jest aplikacją PWA: działa bez internetu i można ją zainstalować na ekranie głównym.

- **Android (Chrome, Edge, Samsung Internet):** po otwarciu strony pojawi się baner **Zainstaluj**. Można też użyć menu przeglądarki → *Zainstaluj aplikację* / *Dodaj do ekranu głównego*.
- **iPhone / iPad (Safari):** baner podpowiada: **Udostępnij** → **Do ekranu początkowego**.
- **Komputer (Chrome, Edge):** ikona instalacji na pasku adresu.

**Udostępnianie:** w menu (☰) i w pomocy (?) jest przycisk **📤 Udostępnij grę**. Na telefonie otwiera on okno udostępniania (SMS, komunikatory, e-mail, a także „Kopiuj”, żeby wkleić link gdzie indziej) z gotowym linkiem, a na komputerze kopiuje link do schowka. Każda osoba ma na swoim urządzeniu własne ustawienia i własny zapis gry.

Bieżąca partia zapisuje się po każdym ruchu, więc wraca po zamknięciu aplikacji. Po opublikowaniu nowej wersji gra pokazuje komunikat **Dostępna nowa wersja**; po stuknięciu *Odśwież* partia jest zachowana.

## Uruchomienie

Otwórz `index.html` w przeglądarce. Możesz też podać katalog przez dowolny serwer statyczny, np. `python3 -m http.server`.

Każdy push do `main` publikuje grę na GitHub Pages (workflow `.github/workflows/pages.yml`). Jednorazowo trzeba włączyć Pages w ustawieniach repozytorium: **Settings → Pages → Source: GitHub Actions**.

## Zasady

Zbieraj pary takich samych kafelków. Kafelek jest wolny, gdy nic na nim nie leży i ma wolny lewy **lub** prawy bok.

### Schowek (3 miejsca)
Zaznacz wolny kafelek i kliknij puste miejsce w schowku (albo kliknij kafelek dwukrotnie). Kafelki ze schowka można łączyć w pary z kafelkami z planszy – wystarczy jedno kliknięcie w pasujący kafelek na stosie. Gdy do schowka trafią dwa takie same kafelki, od razu tworzą parę i znikają.

Od poziomu trudności 3 część miejsc jest na początku **zamrożona** (❄️). Na zamrożonym miejscu widać, ile par trzeba jeszcze zebrać, żeby się odmroziło. Miejsca odmrażają się od lewej i zostają odmrożone do końca gry (cofnięcie ich nie zamraża).

### Opcje gry
- **Urządzenie:** 📱 Telefon albo 🖥️ Komputer (wykrywane automatycznie przy pierwszym uruchomieniu). Na telefonie dostępne są układy najwyżej 7 kafelków szerokie i 9 wysokie (większe też można odsłonić przyciskiem **Więcej układów** i w nie zagrać). Na komputerze dostępne są wszystkie układy.
- **Porządek w menu:** od razu widać 7 najczęściej wybieranych układów (plus Losowy) i 5 ulubionych zestawów obrazków; pozostałe są pod przyciskami **Więcej układów** / **Więcej obrazków**. Zanim gracz zacznie wybierać, widoczne są domyślne propozycje – dla obrazków: Muzyka, Klasyczny, Kotki, Minecraft, Natura.
- **Układ stosu:**
  - na telefon (do 7×9): Kwiatek (34), Mała piramida (40), Diament (42), Wąż (42), Piramidki (46), Domek (48), Okienka (52), Klepsydra (56), Pączek (64), Serce (64), Zamek (66), Mały kwadrat (68), Dachy (70), Motyl (70), Choinka (80), Mur (80), Wieża (80), Puchar (84), Żółwik (96);
  - kafelki na wyższym piętrze mogą leżeć przesunięte o pół kafelka (jak w piramidce 4+1: jeden kafelek na górze przykrywa po kawałku cztery pod spodem), a niższe piętro może mieć dziury: Piramidki (pięć piramidek 4+1 na wspólnej schodkowej podstawie), Kwiatek (płatki-piramidki wokół wyższego środka), Pączek (pierścień z dziurą, wyżej pierścień przesunięty o pół), Dachy (trzy długie dachy z dziurą pod kalenicą – na starcie wolne są tylko końce najwyższych rzędów), Okienka (cztery kwadraty, każdy z okienkiem pod daszkiem), Mur (rzędy jak cegły, co drugi przesunięty o pół), Mały kwadrat (ze studnią w środku), Wieża, Żółwik (na skorupie pierścień z dziurą), Serce (z dziurą pod środkiem), Diament, Klepsydra, Motyl (z „oczkami” – dziurami w skrzydłach), Zamek (baszty wokół pustego dziedzińca), Puchar, Choinka, Domek (z kominem i drzwiami), Wąż. W tych układach każde piętro wyżej jest przesunięte o pół kafelka i przykrywa końce rzędów pod spodem, więc naraz dostępnych jest niewiele kafelków (na starcie 5–12);
  - większe (domyślnie na komputer): Most (40), Kwiat (76), Schody (80), Forteca (84), Krzyż (98), Piramida (130), Żółw (152) – też z piętrami przesuniętymi o pół kafelka;
  - albo Losowy (na telefonie losowany spośród układów na telefon).
- **Obrazki na kafelkach** (domyślnie Muzyka): Klasyczny (kropki, bambusy, znaki, wiatry, smoki, kwiaty i pory roku), Owoce i warzywa, Zwierzęta, Natura, Sport i zabawa, Pojazdy, Słodycze, Muzyka (nuty i instrumenty), Minecraft (pikselowe kostki i przedmioty), Kotki (6 umaszczeń z różnymi dodatkami), Góry i wspinaczka (szczyty, schronisko, znak szlaku, zwierzęta tatrzańskie i sprzęt wspinaczkowy), Ptakostki (15 kwadratowych ptaków, każdy w 3–4 kolorach, razem 54 obrazki; gra najpierw wybiera różne ptaki, a dopiero potem kolejne kolory: 9 z rysunków odręcznych i 6 dorysowanych w tym samym stylu – sowa, pingwin z muszką, ptak-telewizor, bocian na jednej nodze, elegant w cylindrze i pelikan łapiący rybę).
- **Kafelki rewersem do góry:** brak, kilka (6) albo kilkanaście (14). Zakryty kafelek odwracasz kliknięciem, gdy jest wolny. Jeśli nie trafi do pary (zaznaczysz inny kafelek albo odznaczysz ten), znów odwraca się rewersem do góry. Po 4 odwróceniach zostaje odkryty na stałe.
- **Gwiazdki:** na starcie 4 kafelki mają gwiazdkę. Zebranie pary z 1 gwiazdką daje gwiazdki 2 kafelkom na stosie, a pary z 2 gwiazdkami – 4 kafelkom. Wygrywasz po oczyszczeniu planszy **albo** gdy wszystkie kafelki na stosie mają gwiazdki. Kafelki w schowku się nie liczą. Gwiezdne zwycięstwo kończy animacja: świetlista ścieżka przez miejsca, gdzie zebrano gwiazdki, z gwiazdką innego koloru i kształtu dla każdego piętra stosu, oraz deszcz migoczących gwiazdek. Zwycięstwo przez oczyszczenie planszy kończy wystrzał konfetti.
- **Poziom trudności 1–5** działa niezależnie od pozostałych opcji:

  | Poziom | Pułapki | Podstępne pułapki | Zamrożone miejsca w schowku (odmrażają się po … parach) | Podświetlanie pasujących |
  |---|---|---|---|---|
  | 1 Łatwy | kilka (co czwarty obrazek) | – | – | tak |
  | 2 Średni | sporo (co drugi obrazek) | – | – | nie |
  | 3 Trudny | jak najwięcej | – | 1 (8) | nie |
  | 4 Bardzo trudny | jak najwięcej | kilka | 2 (5, 10) | nie |
  | 5 Ekspert | jak najwięcej | sporo | 3 (5, 9, 12) | nie |

  Na każdym poziomie każdy obrazek występuje na 4 kafelkach (2 pary). Trudność to przede wszystkim wybór, którą parę zebrać najpierw.
  - **Pułapka:** w pewnej chwili wolne są 3 kafelki tego samego obrazka, a czwarty leży pod jednym z nich. Kto sparuje źle, zostawi kafelek przykrywający swojego jedynego partnera i utknie (ratunkiem jest schowek, cofnięcie albo miksowanie).
  - **Podstępna pułapka:** wolne są tylko 2 kafelki tego samego obrazka, więc zebranie ich wygląda na oczywisty ruch, ale dwa pozostałe leżą jeden na drugim i nie da się ich już sparować. Trzeba poczekać i najpierw odsłonić coś innego.

  Rozdanie zawsze da się rozwiązać przy dobrym wyborze. Lupa pokazuje parę z rozwiązania, czyli bezpieczną.

  Każde rozdanie da się rozwiązać.
- **Tryb gry:** *Stały* (każdy poziom według ustawień) albo *Zmienny* – po każdej wygranej następna plansza ma inny układ i inne obrazki, zakrytych kafelków przybywa (2 na pierwszym poziomie, potem 4, 6… do 30), a co jakiś czas (najpóźniej co 4 poziomy) gra zmienia się z gwiazdkami na bez gwiazdek i odwrotnie.
- **Przyciemniaj niedostępne:** opcjonalne przyciemnianie zablokowanych kafelków (domyślnie wyłączone).
- **Kafelki specjalne ×3:** włączone (domyślnie) albo wyłączone; średnio jeden na 25 kafelków, na każdej planszy co najmniej jeden. Są schowane pod innymi kafelkami (na starcie żaden nie jest wolny) i rozłożone po całej planszy, daleko od siebie. Taki kafelek ma w rogu fioletowy znaczek „×3”. Gdy gracz zbierze parę z takim kafelkiem, gra sama zbiera 3 kolejne dostępne pary (jeśli jest ich mniej – tyle, ile się da; zbiera też wolne kafelki rewersem do góry – odwracają się na chwilę i znikają). Widać to na planszy: każda para świeci na fioletowo, zlatuje się i znika w wirze. Jeśli w serii trafi się kolejny kafelek ×3, seria wydłuża się o 3 pary. Pary wybierane są tak, żeby plansza dalej dała się rozwiązać – seria nie wpada w pułapki, także wtedy, gdy gracz wcześniej zebrał coś po swojemu. Cofnięcie cofa całą serię naraz.
- **Cel gry:** *Wszystkie kafelki* (oczyść planszę) albo *Każdy rodzaj* – wygrywasz („Brawo! Masz wszystkie symbole!”), gdy zbierzesz po jednej parze każdego rodzaju obrazka, nie trzeba zbierać wszystkich kafelków. Licznik **Rodzaje** pokazuje postęp; wygląd kafelków się nie zmienia. Od poziomu trudności 3 każdy obrazek ma 2 pary, więc wystarczy zebrać mniej więcej połowę kafelków.

### Pomoce (po 2 na każdy poziom)
- 🔍 **Lupa** – pokazuje parę, którą można zebrać.
- ↶ **Cofnij** – cofa ostatni ruch (zebraną parę albo odłożenie do schowka).
- 🔀 **Miksuj** – tasuje kafelki pozostałe na stosie tak, żeby dało się je dalej zbierać. Kafelki zjeżdżają wirując do środka, mieszają się i rozlatują z powrotem na miejsca.

Skróty klawiszowe: `H` lupa, `U` cofnij, `M` miksuj.

Po wygranej przycisk **Następny poziom** rozdaje nową planszę i daje nowy komplet pomocy.

## Struktura

- `index.html` – szkielet strony
- `style.css` – wygląd
- `js/layouts.js` – układy stosów
- `js/tilesets.js` – zestawy obrazków
- `js/game.js` – logika gry
- `js/pwa.js` – instalacja aplikacji i komunikat o nowej wersji
- `sw.js` – service worker (gra offline); `tools/build-sw.mjs` przy publikacji wpisuje do niego wersję i listę plików
- `manifest.webmanifest`, `icons/` – dane i ikony aplikacji (`icons/logo.svg` to źródło logo, z którego powstały ikony PNG)
- `tools/check-layouts.mjs` – sprawdza układy (`node tools/check-layouts.mjs`): błędy i to, ile kafelków jest wolnych naraz
- `CLAUDE.md` – notatki o budowie gry dla Claude

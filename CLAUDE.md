# Literkowa klawiatura – notatki dla Claude

Ten plik przekazuje kontekst projektu między czatami. Czytaj go na początku pracy i aktualizuj, gdy coś ważnego się zmieni.

## Co to jest

Strona do nauki pisania, czytania, liczenia i ortografii po polsku dla dzieci Tomka (właściciel repo, programista).
Dziecko gra **fizyczną klawiaturą** (zwykle kolorowa klawiatura Bluetooth podłączona do tabletu Samsung z Androidem, Chrome),
tablet ma być raczej „głośnikiem i ekranem” niż zabawką – stąd cała obsługa z klawiatury, prosty ekran.

- Adres: https://tmkczmrk.github.io/literkowa-klawiatura/ (GitHub Pages z gałęzi `main`, katalog główny; aktualizacja ~1–2 min po pushu)
- Cała aplikacja to jeden plik `index.html` (HTML + CSS + JS, bez bibliotek, bez budowania).
- Rozmowa z Tomkiem po polsku. Komunikaty w aplikacji po polsku, w rodzaju męskim („Napisałeś”) – na razie tak zostaje.
- Commity: `git -c user.name="tmkczmrk" -c user.email="tmkczmrk@users.noreply.github.com" commit ...`, push przez `git -c push.negotiate=true push`.

## Gry (menu z dużymi przyciskami, klawisze 1–5)

1. **Pisanie** (`free`) – dziecko pisze, litery mówione na głos; Spacja czyta ostatnie słowo, Enter całość, Delete czyści. Max 20 znaków, stała wielkość liter (3 linijki mieszczą się na ekranie, całość przesuwa się w górę).
2. **Napisz słowo** (`task`) – aplikacja mówi słowo (i sylabami), dziecko wpisuje w kratki. Poziomy 1–4 + własne słowa (sylaby przez myślnik). Po 2 błędach mówi „Szukaj litery X” – **bez podpowiedzi na ekranie** (Tomek tak chciał). Litera bez ogonka zaliczana (opcja).
3. **Czytanie** (`read`) – słowo w kolorach sylab, dziecko czyta na głos, rozpoznawanie mowy sprawdza. Porównanie „po brzmieniu” (`phon()`: c/ck→k, rz/ż, ó/u, ch/h, podwójne litery), bo rozpoznawanie potrafi zapisać „mak” jako „mac”.
4. **Dodawanie** (`math`) – a+b ≤ 10, odpowiedź cyframi; po 1. błędzie kropki do policzenia, po 3. podaje wynik.
5. **Ortografia** (`spell`) – aplikacja mówi słowo, dziecko pisze **bez kratek** (nie widać liczby liter), Enter sprawdza, ogonki muszą być dokładne.
   Po 1. błędzie: **żadnego czerwonego** – słowo znika, u góry szare „poprzednio: …”, „Spróbuj jeszcze raz”. Po 2. błędzie: poprawna pisownia na zielono + podpowiedź („W tym słowie jest er zet”).
   Powtórki typu Leitner (`S.spellBox`, pudełka 0–5, trudne słowa częściej, nowe wchodzą po 15 naraz w kolejności listy). W ustawieniach wybór trudności (ó, rz, ż, ch, h, ą/ę), statystyki i zerowanie.

Wspólne zasady:
- Po każdej dobrej odpowiedzi mówi **tylko „Brawo!”** + słowo (bez „Super”, „Świetnie”).
- 5 kropek postępu; po 5 dobrych → nagroda (owieczka). Postęp zeruje się przy wejściu do gry i wyjściu do menu.
- „🔄 Inne słowo” na dole + klawisz Delete w grach słownych/liczbowych.
- Esc lub „⟵ Gry” wraca do menu z każdej gry.
- **Blokada przytrzymanego klawisza** (poza Backspace) – własne śledzenie wciśniętych klawiszy, bo Chrome na Androidzie z klawiaturą BT nie ustawia `e.repeat`.

## Nagroda: owieczka (canvas)

Runner na 40 s, spacja = skok (lub stuknięcie). Nie da się przegrać. Kwiatki na ziemi, w powietrzu, nad przeszkodami.
- Uderzenie **z boku** w kamień/płotek: owieczka staje na 0,8 s (gwiazdki), kwiatki nad tą przeszkodą przepadają.
- Lądowanie **od góry** na przeszkodzie: staje na niej i biegnie dalej (przeszkoda jako platforma).
- **Długie płotki**: na początku rząd kwiatków na płotku, potem kawałek na rozbieg, przy końcu dwa wysokie kwiatki osiągalne tylko skokiem z płotka – da się zebrać wszystkie.
- W ustawieniach przycisk „🐑 Zagraj od razu w owieczkę” (do testów).

## Ważne ustalenia techniczne

- **Głos (TTS)**: `speechSynthesis`, wybór polskiego głosu, unikanie głosów „Multilingual” (zgadują język i czytały „ELENA” po angielsku); lista głosów w ustawieniach.
- **Rozpoznawanie mowy**: na GitHub Pages używane jest wbudowane w Chrome `webkitSpeechRecognition` z `lang='pl-PL'`. (W artefakcie Claude była dostępna tylko usługa dyktowania Claude, która słuchała po angielsku – dlatego przenieśliśmy się na GitHub Pages; tam Chrome też pamięta zgodę na mikrofon.) Stary artefakt w Claude nie jest już aktualizowany.
- Ustawienia i postępy w `localStorage` (klucz `literki`) – osobno na każdym urządzeniu.
- **Testowanie**: headless Chrome (`google-chrome --headless=new ... --screenshot` / `--dump-dom` z wstrzykniętym skryptem; `say` można podmienić na `()=>Promise.resolve()`), dla owieczki symulacja klatek przez ręczne wywołania `rwLoop(T)`. Sprawdzaj składnię: wyciągnij `<script>` i `node --check`.

## Lista słów do Ortografii (`SPELL_WORDS`, 1462 słowa)

- 159 słów ułożonych ręcznie (na początku, przemieszane kategoriami) + częste słowa z listy frekwencyjnej **FrequencyWords** (hermitdave, `content/2018/pl/pl_50k.txt`, licencja treści **CC BY-SA 4.0**).
- Każde słowo musi istnieć w słowniku **SJP** (hunspell `pl_PL` z repozytorium LibreOffice/dictionaries).
- Odrzucone: słowa brzmiące tak samo jak inne (morze/może, lód/lud, bóg/bug, jeż/jesz, róż/rusz…), wulgaryzmy, przemoc, słowa angielskie i potoczne (lista pochodzi z napisów filmowych).
- Tomek nie chce tekstów pisanych przez Claude „z głowy” – woli źródła zewnętrzne, sprawdzone.

## Do zrobienia (uzgodnione 18.12.2026)

Dwie **osobne** nowe gry:

### A. Dyktando (dla starszych klas szkoły podstawowej, IV–VIII)
- Teksty: **Zintegrowana Platforma Edukacyjna (zpe.gov.pl)** – materiały na wolnych licencjach (CC BY / CC BY-SA). Tomek wybrał to źródło. Potrzebny dostęp do domen `zpe.gov.pl` i `static.zpe.gov.pl` (Tomek dodaje je w ustawieniach claude.ai). Przy każdym tekście pokazać autora/źródło/licencję.
- Nie kopiować dyktand z serwisów, które są tylko „darmowe” (dyktanda.net, eduzabawy itp.) – brak wolnej licencji, a strona jest publiczna.
- Przebieg: aplikacja czyta zdanie po zdaniu (można powtórzyć), dziecko pisze cały tekst **z wielkimi literami i interpunkcją** (w tej grze nie zamieniać na małe litery i nie ignorować znaków), na końcu podsumowanie błędów osobno: ortograficzne, interpunkcyjne, (ew. literówki).
- Ściągawka na ekranie: jak napisać ą, ę, ó, ż, ź, ś (prawy Alt) i wielką literę (Shift) – bez zdradzania, która litera jest potrzebna.

### B. Nauka pisania na klawiaturze (osobna gra)
Pomysły omówione z Tomkiem (szczegóły do ustalenia): „Znajdź literę” z rysunkiem klawiatury i podświetlonym klawiszem; nauka 10 palcami z kolorami palców (od środkowego rzędu); gra z balonikami/literami do „przebijania”; przepisywanie tekstu z podpowiedzią klawisza i palca; ćwiczenie Shift i prawego Alt (polskie znaki).

## Jak Tomek lubi pracować
- Chce, żeby rzeczy były porządnie sprawdzone (szukanie źródeł, testy), a nie zgadywane.
- Nie lubi potakiwania – oczekuje własnej oceny, także „nie da się / to zły pomysł”.
- Przy większych pomysłach najpierw krótko omówić opcje, potem robić.

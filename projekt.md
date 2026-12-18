# Projekt: Skrzynka narzędziowa z zamkiem biometrycznym (linie papilarne)

## 1. Opis wyrobu

Skrzynka narzędziowa zabezpieczona elektronicznym zamkiem z czytnikiem linii papilarnych. Otwiera ją tylko uprawniony użytkownik, bez klucza i kodu. Korpus jest lekki i sztywny, wykonany z wtryskowego polimeru wzmocnionego włóknem węglowym. Wnętrze wyścielono alcantarą, która chroni narzędzia i wygląda dobrze.

**Przeznaczenie:** przechowywanie i transport wartościowych narzędzi (precyzyjnych, pomiarowych, elektronarzędzi) oraz ich ochrona przed osobami nieuprawnionymi.

### 1.1 Założenia (z burzy mózgów)

| Cecha | Rozwiązanie |
|---|---|
| Materiał korpusu | PA/PP wzmacniany włóknem węglowym (CFRP krótkowłóknisty, np. PA6-CF 20–30%), formowanie wtryskowe |
| Połączenie pokrywy z korpusem | jeden zawias (np. zawias fortepianowy na całej długości tylnej krawędzi) |
| Zamykanie | zamek elektromechaniczny (ryglujący) |
| Identyfikacja | czytnik linii papilarnych (sensor pojemnościowy) |
| Wnętrze | wykładzina z alcantary na wkładce z pianki |

### 1.2 Wymagania funkcjonalne

- **W1.** Skrzynka otwiera się po rozpoznaniu zarejestrowanego palca, w czasie krótszym niż 1,5 s.
- **W2.** Skrzynka może zapamiętać co najmniej 5 użytkowników (np. 1 administratora i 4 użytkowników).
- **W3.** Skrzynka ma awaryjną metodę otwarcia, na wypadek rozładowania baterii.
- **W4.** Skrzynka ma blokadę po 5 nieudanych próbach (czas blokady 60 s, rosnący przy kolejnych próbach).
- **W5.** Skrzynka sygnalizuje stan: gotowa, otwarto, błąd, niski poziom baterii.
- **W6.** Po zatrzaśnięciu pokrywy zamek ryglujący zamyka się samoczynnie.

### 1.3 Wymagania niefunkcjonalne

- Masa pustej skrzynki: do 2,5 kg.
- Wymiary zewnętrzne (wstępnie): 450 × 300 × 160 mm.
- Zasilanie: akumulator Li-Ion 18650 lub 2 × 18650, ładowany przez USB-C; czas pracy minimum 6 miesięcy w trybie czuwania.
- Szczelność: IP54 (pył, bryzgi) dzięki uszczelce na obwodzie pokrywy.
- Temperatura pracy: od −10 do +50 °C.
- Odporność na uderzenia: test upadku z 1 m.

---

## 2. Budowa skrzynki

### 2.1 Ilustracja (widok z boku i z góry)

```
 WIDOK Z BOKU (przekrój)

        pokrywa (CFRP)
   ┌──────────────────────────────────┐
   │ ░░░░░░░░ alcantara ░░░░░░░░░░░░ │
 ══╧══ zawias                          ╧═══ ryglowanie (zamek)
   ┌──────────────────────────────────┐
   │ ░░░░░░░░ alcantara ░░░░░░░░░░░░ │
   │  [pianka z wycięciami na narz.]  │
   │                                  │
   │   ┌──────────────┐               │
   │   │ elektronika  │ (komora)      │
   └───┴──────────────┴───────────────┘
        korpus (CFRP)


 WIDOK Z GÓRY (pokrywa zamknięta)

   ┌────────────────────────────────────────┐
   │                                        │
 Z │         ┌─────────────┐                │
 A │         │  ( ◉ )      │  <- czytnik    │
 W │         │  LED ● ● ●  │     linii pap. │
 I │         └─────────────┘                │
 A │                                        │
   │   [ uchwyt ]                [USB-C]    │
   └────────────────────────────────────────┘
```

### 2.2 Lista elementów

| Lp. | Element | Materiał / typ | Funkcja |
|---|---|---|---|
| 1 | Korpus (dolna część) | PA6-CF, wtrysk | nośna obudowa |
| 2 | Pokrywa | PA6-CF, wtrysk | zamknięcie skrzynki |
| 3 | Zawias | zawias fortepianowy, stal nierdzewna | połączenie pokrywy z korpusem (jeden zawias) |
| 4 | Zamek elektromechaniczny | rygiel z siłownikiem (solenoid lub motoreduktor) | blokada pokrywy |
| 5 | Czytnik linii papilarnych | sensor pojemnościowy (np. typu FPC1020 lub GT-521F) | identyfikacja użytkownika |
| 6 | Mikrokontroler | np. ESP32 / STM32 | sterowanie, baza wzorców, logika |
| 7 | Czujnik zamknięcia pokrywy | kontaktron + magnes lub mikrowyłącznik | wykrycie, że pokrywa jest zamknięta |
| 8 | Zasilanie | akumulator Li-Ion + ładowarka USB-C + BMS | zasilanie elektroniki |
| 9 | Wskaźniki | diody LED (zielona, czerwona, niebieska) + buzzer | informacja dla użytkownika |
| 10 | Zamek awaryjny | wkładka na klucz mechaniczny lub styki zasilania awaryjnego 9 V | otwarcie przy rozładowaniu baterii |
| 11 | Wykładzina | alcantara naklejona na pianki PE/PU | ochrona narzędzi, wygląd |
| 12 | Uszczelka | EPDM lub silikon | uszczelnienie obwodu pokrywy |
| 13 | Uchwyt | polimer lub aluminium | transport |
| 14 | Amortyzator pokrywy (opcjonalnie) | sprężyna gazowa lub ogranicznik | ogranicza kąt otwarcia |

---

## 3. Schemat ideowy (blokowy)

### 3.1 Schemat blokowy układu elektronicznego

```mermaid
flowchart LR
    BAT[Akumulator Li-Ion 3,7 V] --> BMS[BMS + ładowarka USB-C]
    USB[Gniazdo USB-C] --> BMS
    BMS --> REG[Stabilizator 3,3 V / 5 V]
    REG --> MCU[Mikrokontroler]
    REG --> FP[Czytnik linii papilarnych]
    FP <-->|UART / SPI| MCU
    MCU --> DRV[Driver siłownika - tranzystor MOSFET]
    DRV --> LOCK[Rygiel zamka]
    REED[Czujnik zamknięcia pokrywy] --> MCU
    LSW[Krańcówka położenia rygla] --> MCU
    MCU --> LED[Diody LED]
    MCU --> BUZ[Buzzer]
    MCU <--> MEM[(Pamięć nieulotna - wzorce palców, dziennik)]
    EMG[Zasilanie awaryjne 9 V] -.-> DRV
```

### 3.2 Opis działania bloków

- **Czytnik linii papilarnych:** skanuje palec i porównuje go z wzorcami zapisanymi w pamięci. Większość modułów robi to sama i zwraca wynik (ID użytkownika lub brak dopasowania).
- **Mikrokontroler:** nadzoruje całość. Odbiera wynik z czytnika, steruje zamkiem, liczy próby błędne, prowadzi blokadę czasową i zarządza uśpieniem.
- **Driver siłownika:** to tranzystor MOSFET z diodą zwrotną. Dzięki niemu mikrokontroler może włączyć prąd siłownika zamka.
- **Czujniki:** kontaktron mówi, czy pokrywa jest zamknięta. Krańcówka mówi, czy rygiel jest w pozycji zamkniętej lub otwartej.
- **Zasilanie awaryjne:** styki na zewnątrz obudowy, do których można przyłożyć baterię 9 V i zasilić siłownik zamka.
- **Pamięć:** wzorce palców i dziennik zdarzeń mają przetrwać odłączenie zasilania.

---

## 4. Sposób działania

### 4.1 Tryby pracy

1. **Uśpienie (zamknięta):** rygiel zamknięty, elektronika w stanie niskiego poboru prądu. Czujnik (lub dotyk na czytniku) budzi układ.
2. **Weryfikacja:** po przyłożeniu palca czytnik porównuje odcisk z bazą.
3. **Otwarcie:** po pozytywnej weryfikacji siłownik wycofuje rygiel na 5 s. Zapala się zielona dioda. W tym czasie użytkownik unosi pokrywę.
4. **Zamknięcie:** po zamknięciu pokrywy (kontaktron) rygiel wraca do pozycji zamkniętej samoczynnie, a układ wraca do uśpienia.
5. **Blokada:** po 5 błędnych próbach układ nie przyjmuje odcisków przez 60 s (czerwona dioda miga).
6. **Programowanie (tryb administratora):** dodawanie i usuwanie palców.

### 4.2 Typowy scenariusz użytkownika

1. Użytkownik przykłada palec do czytnika.
2. Dioda niebieska świeci się podczas odczytu.
3. Gdy odcisk pasuje, rozlega się krótki sygnał, zapala się dioda zielona i zamek się otwiera.
4. Użytkownik otwiera skrzynkę, wyjmuje lub odkłada narzędzia.
5. Użytkownik zamyka pokrywę, a zamek ryglujący zamyka się samoczynnie.

### 4.3 Rejestracja nowego użytkownika

1. Administrator przykłada swój palec (potwierdzenie uprawnień).
2. Administrator przytrzymuje przycisk wewnętrzny (pod pokrywą) przez 3 s, żeby wejść w tryb programowania.
3. Nowy użytkownik trzykrotnie przykłada palec (zwiększa to dokładność wzorca).
4. Układ zapisuje wzorzec i zatwierdza go sygnałem.
5. Układ wychodzi z trybu programowania po 30 s bezczynności albo po ponownym przyciśnięciu przycisku.

Przycisk programowania znajduje się wewnątrz skrzynki, więc osoba z zewnątrz nie może dodać własnego palca.

---

## 5. Algorytm działania

### 5.1 Schemat blokowy algorytmu otwierania

```mermaid
flowchart TD
    A([START: uśpienie, rygiel zamknięty]) --> B{Wykryto palec<br/>na czytniku?}
    B -- nie --> A
    B -- tak --> C{Czy trwa blokada<br/>czasowa?}
    C -- tak --> D[Sygnał błędu: czerwona dioda]
    D --> A
    C -- nie --> E[Odczyt odcisku i porównanie z bazą]
    E --> F{Odcisk<br/>rozpoznany?}
    F -- nie --> G[licznik_błędów + 1]
    G --> H[Sygnał błędu]
    H --> I{licznik_błędów<br/>≥ 5?}
    I -- nie --> A
    I -- tak --> J[Włącz blokadę na 60 s<br/>zapis w dzienniku]
    J --> A
    F -- tak --> K[licznik_błędów = 0]
    K --> L[Wycofaj rygiel<br/>zielona dioda + sygnał]
    L --> M{Pokrywa otwarta<br/>w ciągu 5 s?}
    M -- nie --> N[Zamknij rygiel ponownie]
    N --> A
    M -- tak --> O{Pokrywa zamknięta?}
    O -- nie --> O
    O -- tak --> P[Wysuń rygiel<br/>zapis zdarzenia]
    P --> A
```

### 5.2 Pseudokod

```text
licznik_bledow = 0
blokada_do = 0

PETLA GLOWNA:
    uspij_mikrokontroler_do_przerwania()        // przerwanie z czytnika

    JEZELI wykryto_palec():
        JEZELI teraz() < blokada_do:
            sygnal_bledu()
            kontynuuj

        id = czytnik.porownaj_z_baza()

        JEZELI id != BRAK:
            licznik_bledow = 0
            zamek.wycofaj()
            led_zielony(); sygnal_ok()
            dziennik.zapisz("otwarcie", id)

            czekaj do 5 s na: pokrywa_otwarta()
            JEZELI nie otwarta w 5 s:
                zamek.wysun()
            INACZEJ:
                czekaj_az pokrywa_zamknieta()
                zamek.wysun()
        INACZEJ:
            licznik_bledow += 1
            sygnal_bledu()
            JEZELI licznik_bledow >= 5:
                blokada_do = teraz() + 60 s
                licznik_bledow = 0
                dziennik.zapisz("blokada")
```

### 5.3 Przypadki szczególne

| Sytuacja | Reakcja układu |
|---|---|
| Niski stan baterii (< 15%) | Czerwona dioda miga co 10 s. Skrzynka nadal działa. |
| Bateria całkowicie rozładowana | Użytkownik używa zasilania awaryjnego (9 V na styki) albo klucza mechanicznego. |
| Mokry lub brudny palec | Czytnik odrzuca odcisk. Użytkownik ma zarejestrowane kilka palców. |
| Zamek się zaciął | Krańcówka nie potwierdza położenia rygla w 2 s, układ ponawia próbę i sygnalizuje błąd. |
| Próba siłowego otwarcia | Opcjonalnie: czujnik drgań uruchamia alarm (buzzer). |

---

## 6. Wykonanie i technologia

### 6.1 Materiał: polimer wzmocniony włóknem węglowym (wtrysk)

- **Zalety:** duża sztywność przy małej masie, dobra odporność na uderzenia, nie koroduje, ekran dla elektroniki jest zbędny, więc obudowa nie zakłóca czujnika, a powtarzalność produkcji w dużych seriach jest bardzo dobra.
- **Uwagi:**
  - Włókno węglowe przewodzi prąd, więc elektronikę trzeba odizolować od ścianek.
  - Włókna zaznaczają się na powierzchni, dlatego korpus można pomalować lub zastosować fakturę formy.
  - Wtrysk wymaga drogiej formy, więc opłaca się dla serii (np. kilkaset sztuk lub więcej). Prototyp można wydrukować w 3D z PA-CF.
- **Zasady konstrukcyjne:** stała grubość ścianki 2,5–3 mm, żebra usztywniające, zaokrąglone narożniki, pochylenia ścianek 1–2° (wyjmowanie z formy), wtryski ułożone tak, żeby kontrolować kierunek włókien.

### 6.2 Wykładzina z alcantary

- Alcantarę klejemy do cienkiej pianki lub do wkładki z tworzywa, a nie bezpośrednio do ścian skrzynki.
- Pianka z wyciętymi gniazdami pozwala dopasować układ narzędzi do klienta.
- Wymagany klej do tapicerki odporny na temperaturę oraz na starzenie.

### 6.3 Zawias i zamek

- Jeden zawias fortepianowy na całej długości tylnej krawędzi daje równomierne podparcie pokrywy. Jest to prosta konstrukcja, ale zawias musi być solidnie zamocowany (nity lub wkładki gwintowane w polimerze).
- Zamek jest jeden, więc musi być mocny. Rygiel powinien wchodzić w element stalowy zatopiony w korpusie lub przykręcony do niego.
- Czytnik umieszczamy w zagłębieniu na pokrywie, tak żeby chronić go przed uderzeniami.

### 6.4 Montaż (kolejność)

1. Wtrysk korpusu i pokrywy.
2. Montaż wkładek gwintowanych i stalowego zaczepu.
3. Montaż zawiasu.
4. Montaż uszczelki.
5. Montaż modułu elektroniki (zamek, czytnik, płytka, akumulator).
6. Test funkcjonalny elektroniki.
7. Montaż wykładziny z alcantary.
8. Kontrola jakości i pakowanie.

---

## 7. Ryzyka i sposoby ich ograniczenia

| Ryzyko | Skutek | Prawdopodobieństwo | Ograniczenie |
|---|---|---|---|
| Rozładowanie baterii | brak dostępu do narzędzi | średnie | zasilanie awaryjne 9 V lub klucz mechaniczny, ostrzeżenie o baterii |
| Fałszywe odrzucenia odcisku | frustracja użytkownika | średnie | rejestracja kilku palców, czytnik pojemnościowy |
| Siłowe otwarcie przez zawias lub zamek | utrata zabezpieczenia | niskie | metalowe elementy w newralgicznych miejscach, jeden mocny rygiel |
| Pęknięcie korpusu w niskiej temperaturze | uszkodzenie wyrobu | niskie | dobór materiału (PA6-CF, test w −10 °C) |
| Koszt formy wtryskowej | przekroczenie budżetu | wysokie | prototypy z druku 3D, forma dopiero po zatwierdzeniu projektu |
| Awaria elektroniki | brak otwarcia | niskie | zamek awaryjny niezależny od elektroniki |
| Wilgoć w elektronice | korozja | niskie | uszczelka, zalewanie płytki lakierem |

---

## 8. Zarządzanie projektem

### 8.1 Cel projektu

Zaprojektowanie skrzynki z zamkiem biometrycznym i wykonanie działającego prototypu funkcjonalnego w czasie trwania zajęć.

### 8.2 Struktura podziału prac (WBS)

```mermaid
flowchart TD
    P[Skrzynka biometryczna] --> A[1. Koncepcja i wymagania]
    P --> B[2. Konstrukcja mechaniczna]
    P --> C[3. Elektronika i oprogramowanie]
    P --> D[4. Prototyp i testy]
    P --> E[5. Dokumentacja i prezentacja]
    A --> A1[Analiza potrzeb]
    A --> A2[Specyfikacja wymagań]
    B --> B1[Model 3D CAD]
    B --> B2[Dobór materiałów]
    B --> B3[Projekt formy wtryskowej - koncepcja]
    C --> C1[Dobór podzespołów]
    C --> C2[Schemat i płytka]
    C --> C3[Program sterujący]
    D --> D1[Prototyp - druk 3D]
    D --> D2[Montaż i uruchomienie]
    D --> D3[Testy]
    E --> E1[Raport]
    E --> E2[Prezentacja]
```

### 8.3 Harmonogram (przykładowy, 8 tygodni)

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  tydz. %W
    title Harmonogram projektu
    section Koncepcja
    Wymagania i analiza        :a1, 2026-01-05, 7d
    section Konstrukcja
    Model CAD                  :b1, after a1, 14d
    Dobór materiałów           :b2, after a1, 7d
    section Elektronika
    Dobór podzespołów          :c1, after a1, 7d
    Schemat i oprogramowanie   :c2, after c1, 21d
    section Prototyp
    Wydruk i montaż            :d1, after b1, 10d
    Testy                      :d2, after d1, 7d
    section Dokumentacja
    Raport i prezentacja       :e1, after d1, 14d
```

### 8.4 Role w zespole (do uzupełnienia)

| Rola | Zakres | Osoba |
|---|---|---|
| Kierownik projektu | harmonogram, koordynacja, kontakt z prowadzącym | ... |
| Konstruktor | model CAD, dobór materiałów | ... |
| Elektronik / programista | układ, czytnik, oprogramowanie | ... |
| Testy i dokumentacja | testy, raport | ... |

### 8.5 Wstępny budżet prototypu (szacunek)

| Pozycja | Koszt orientacyjny (PLN) |
|---|---|
| Druk 3D korpusu i pokrywy (PA-CF lub PETG-CF) | 300–500 |
| Zawias fortepianowy, uszczelka, uchwyt | 50–100 |
| Moduł czytnika linii papilarnych | 80–200 |
| Mikrokontroler, zamek elektromechaniczny, MOSFET, LED, buzzer | 100–200 |
| Akumulator, BMS, USB-C | 50–100 |
| Alcantara i pianka | 100–200 |
| Elementy złączne i drobiazgi | 50 |
| **Razem** | **ok. 730–1350** |

---

## 9. Plan testów

| Test | Kryterium zaliczenia |
|---|---|
| Rozpoznawanie palców (50 prób na palec) | skuteczność ≥ 95% dla zarejestrowanych, 0 fałszywych akceptacji dla niezarejestrowanych |
| Czas otwarcia | ≤ 1,5 s |
| Blokada po 5 błędach | blokada włącza się i trwa 60 s |
| Praca na baterii | brak spadku funkcji do 15% naładowania |
| Otwarcie awaryjne | otwarcie przy rozładowanej baterii |
| Cykle otwarcia i zamknięcia | min. 5000 cykli bez awarii |
| Upadek z 1 m | brak pęknięć, zamek działa |
| Obciążenie pokrywy i zawiasu | pokrywa wytrzymuje 20 kg bez uszkodzeń |
| Szczelność | brak wody wewnątrz po teście zraszania (IP54) |

---

## 10. Możliwy rozwój produktu

- Moduł Bluetooth i aplikacja na telefon (zarządzanie użytkownikami, podgląd dziennika zdarzeń).
- Czujnik ruchu i alarm przy próbie włamania.
- Moduł GPS do lokalizacji skrzynki.
- Wymienne wkładki na narzędzia dopasowane do klienta.

---

## 11. Do ustalenia przez zespół

- Dokładne wymiary i przeznaczenie (jakie narzędzia mają się zmieścić).
- Typ zamka: solenoid czy motoreduktor (kompromis między ceną, poborem prądu i wytrzymałością).
- Czy skrzynka ma mieć zamek awaryjny na klucz, czy tylko zasilanie 9 V.
- Budżet i liczba sztuk w planowanej serii (od tego zależy, czy opłaca się wtrysk).

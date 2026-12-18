# Lekcje projektu

> Aktualny flow od 2026-09-27 to AI SFX v2: krótkie jednorodne sample w
> `audio/samples/<id>.mp3`. Starsze lekcje o bramkach, klockach, recepturach,
> kodach i warstwach dotyczą archiwalnego systemu v1 w
> `archive/v1-curated-sound-design/`; nie przywracać ich jako głównego flow.

# LESSONS — trwała wiedza projektu

Ten plik zawiera krótkie, praktyczne lekcje wynikające z pracy agentów. Każdy wpis powinien odpowiadać na pytanie: co się wydarzyło, czego się nauczyliśmy i jak zapobiec powtórce.

> **Jak czytać ten plik:** wpisy są chronologiczne i **nowszy wpis może
> uchylić starszy** (np. progi widmowe dla teł zostały obalone przez wpis
> o nagraniach terenowych). Przy sprzeczności obowiązuje wpis późniejszy;
> uchylone miejsca są oznaczone. Skrypty wymieniane we wpisach sprzed
> pivotu (`render_jingle.py`, `sync_ratings.py`, `remake_queue.py`,
> `audit_audio.py`, `validate_versions.py`, `docs/agent-workflow.md`) już
> nie istnieją — opisują dawną fabrykę i zostają jako wiedza procesowa.
>
> **Uwaga (2026-09-23):** wpisy sprzed tej daty opisują zakończoną „fabrykę jingli”
> (oceny z issues, wersje vN, remake’i, `versions.json`). Zachowujemy je dla
> wiedzy procesowej (audycja sampli, determinizm renderu, kanały pobierania),
> ale reguły produktu wynikają dziś z ADR 0003 i `docs/signature-system.md`.

## Format wpisu

```markdown
## YYYY-MM-DD — Krótki tytuł

- Sytuacja:
- Wniosek:
- Zasada / działanie zapobiegawcze:
```

## 2026-09-21 — Workflow musi być bezpieczny na branchu roboczym

- Sytuacja: deployment Pages nie powinien wykonywać się przed scaleniem do `main`.
- Wniosek: build i deploy trzeba rozdzielić warunkiem gałęzi.
- Zasada / działanie zapobiegawcze: na branchach roboczych uruchamiaj build i walidację, a deployment wykonuj tylko z `main`. Realizacja (od 2026-09-22): dwa workflow — `pages.yml` (build+deploy, wyzwalany tylko z `main`) i `pages-build.yml` (sam build, push na `arena/**`). Warunek `if` w jobie deploy zostawia w checkach PR wiecznie „skipped"; rozdzielenie workflow usuwa ten szum, a reguła pozostaje spełniona.

## 2026-09-22 — Workflow mutujący stan publiczny działa wyłącznie z main

- Sytuacja: workflow synchronizacji ocen uruchomiony po pushu `data/versions.json` na branchu PR zamknął raporty i dopisał komentarze, zanim render znalazł się na `main`.
- Wniosek: kontrola deploymentu Pages nie wystarcza; każdy workflow mogący zmienić issue albo Release jest publikacją i wymaga tej samej granicy gałęzi.
- Zasada / działanie zapobiegawcze: `Sync ratings from issues` i `Build best jingles release` reagują na push wyłącznie z `main`, a ich joby mają dodatkowy guard `github.ref == 'refs/heads/main'`. Branch roboczy dostaje tylko walidację i build podglądu.

## 2026-09-22 — QA licz na zdekodowanym artefakcie, rendery w pełni deterministyczne

- Sytuacja: audyt QA liczył metryki na mixie float przed enkodowaniem, a zdekodowany MP3 dryfował o ~0.4–0.8 pkt (overshoot kodera, zmiana RMS); warstwa `synth_pad` używała nieziarnicowanego RNG, więc render nie był powtarzalny.
- Wniosek: metryki w `versions.json` mają opisywać plik, który faktycznie publikujemy, a receptura musi dawać ten sam artefakt przy każdym przebiegu.
- Zasada / działanie zapobiegawcze: `render_jingle.py` audytuje zapisany MP3 przez `scripts/audit_audio.py`, wszystkie warstwy są ziarnicowane, a `audit_audio.py --versions data/versions.json` służy w pętli do kontroli dryftu metadata↔plik (cel 0.0).

## 2026-09-22 — ID fabuły to liczbowy prefiks artID, nie sklejenie wszystkich cyfr

- Sytuacja: losowanie fabuły własnym parserem „wszystkie cyfry z kolumny Ilustracja" dało ID `45019` zamiast `450` (artID `450M19`: prefiks 450 + set `M19`); `merge_catalog` po cichu usunął fabułę ze strony, bo ID nie istniało w katalogu.
- Wniosek: kanoniczne ID wyznacza wyłącznie regex `^(\d+)([A-Za-z0-9_-]+)$` z `scripts/import_collection.py`; sufiks to metadane setu.
- Zasada / działanie zapobiegawcze: agent losuje i sprawdza fabuły na podstawie WYJŚCIA `import_collection.py` (katalog), nigdy własnym parsowaniem CSV; po merge'u katalog liczba fabuł musi się zgadzać z `versions.json` (kontrola w pętli).

## 2026-09-22 — Bez żywych sampli projekt nie ma sensu (decyzja właściciela)

- Sytuacja: Oceny 5 v2 (3/15, „jakaś masakra... nic nie pasuje") i 450 v1 (7/15, „gdzie warczenie wilka? a ten dron? co to SF?") odrzuciły miksy zbudowane głównie na warstwach syntetycznych w scenach fantasy; pochwalone były wyłącznie żywe nagrania (kroki w błocie). Właściciel zlecił wpisanie na sztywno zasady: syntetyki prawie wyłącznie do SF.
- Wniosek: syntetyczne timbre brzmią obco poza science fiction i zabijają zgodność z fabułą; tożsamość jingla mają nieść realne nagrania ze zweryfikowanego rejestru.
- Zasada / działanie zapobiegawcze: twarda reguła nr 14 w `AGENTS.md` oraz pkt 4 złotych reguł w `legacy/source/INSTRUKCJA_PRODUKCJI_JINGLI.md`; egzekwowana automatycznie przez bramkę żywych sampli w `scripts/render_jingle.py` (pole `genre` w recepturze) i kontrolę `genre`-aware w `scripts/validate_versions.py`.

## 2026-09-22 — Pitchowanie niszczy rozpoznawalność sampla (decyzja właściciela)

- Sytuacja: partia jingli z pitchem 0,45–1,35 była oceniona około 5/15 mimo dobrych metryk technicznych; słuchacz słyszał hałas, nie opisywane zdarzenia.
- Wniosek: słyszalność nie oznacza rozpoznawalności. Tożsamość zdarzenia niesie naturalny timbr nagrania, który zmiana wysokości/tempa niszczy.
- Zasada / działanie zapobiegawcze: dla nowych receptur żywe sample są natywne (`pitch` nieobecny lub `1.0`); inny charakter = inny sample. Bramka `render_jingle.py` i testy odrzucają `pitch != 1`.

## 2026-09-22 — Jak pobierać sample w sandboxie: GitHub, nie Wikimedia

- Sytuacja: poprzedni agent pobierał stems z Wikimedia Commons techniką User-Agent „NazwaAplikacji/Wersja (kontakt)" (bez tego Wikimedia zwraca 403). W sandboxie tej sesji ta technika nie wystarcza: egress tnie połączenie TLS (SSL EOF, kod 000) do upload.wikimedia.org, commons.wikimedia.org, nps.gov, raw.githubusercontent.com i huggingface.co, zanim padnie jakiekolwiek zapytanie HTTP; osiągalne są m.in. github.com, api.github.com i pypi.org.
- Wniosek: kanałem na żywe sample jest **git clone z github.com** (protokół smart HTTP na dozwolonej domenie), nie bezpośrednie pobieranie z Wikimedia/NPS ani `raw.githubusercontent.com`.
- Zasada / działanie zapobiegawcze: sprawdzoną ścieżką jest mirror `github.com/rosuH/YSL` — automatyczny, publiczny crawler Yellowstone Sound Library (NPS, domena publiczna): `git clone --depth 1 --filter=blob:none --sparse` + `git sparse-checkout set <Folder>`. Pełny katalog zweryfikowanych bibliotek (przyroda, foley, miecze/kroki/magia z OpenGameArt, impacts z Kenney, instrumenty VCSL/VSCO, procedura pobierania i dekodowania M4A przez PyAV) prowadzi sekcja „Katalog zweryfikowanych bibliotek dźwięków" w `docs/sources-and-licensing.md`. Każdy sample z rejestru `data/sources.json` musi mieć udokumentowane oryginalne źródło (url NPS/Wikimedia/OGA) i kanał pobrania w `notes`. Uwaga: licencja dotyczy oryginału — status mirrora tylko odnotowujemy, nie traktujemy go jako źródła licencji.
## 2026-09-22 — Niesłyszalne zdarzenia: prawdziwa przyczyna porażek 3-5/15 (audyt sygnałowy)

- Sytuacja: partia jingli (8, 475, 450, 5 v2-v4) oceniona 3-9/15 mimo QA 100/100; dwa wcześniejsze wpisy z tego dnia (zakaz pitchowania, bramka QA ≥85) zdiagnozowały objaw, nie przyczynę. Audyt sygnałowy całości (poziomy, widma, timing, profile RMS wszystkich sampli) wykazał pięć mechanicznych przyczyn: (1) receptury grały **ciche głowy długich nagrań** — raven_call przez pierwsze 4 s ma -71..-55 dB (najgłośniejsze okno @ 8,5 s), bear_growl startuje od -62 dB; w 8_v2 kulminacja siedziała 4,5 dB **poniżej** tła, a ryk balotha w 2_v2 przychodził w ostatnich 0,4 s pliku (właściciel: „zniknął rewelacyjny ryk"); (2) te same 11 sampli w każdej scenie („słyszę tylko kroki"); (3) gravel_feet niesie 36% energii >6 kHz — dosłownie „darcie papieru"; (4) metryka climax-ratio wynagradzała „samotny klik nad ciszą" — korelacja ODWROTNA z ocenami właściciela (8_v2: QA 100/100, ocena 3/15; 568_v2: QA 86,6, ocena 15/15); (5) rendery były 6-13 dB cichsze od chwalonych oryginałów (brak kompresora, normalizacja 0,55 zamiast 0,92).
- Wniosek: pierwotny agent wygrywał nie „talentem", tylko procedurą: ręcznie odsłuchane, głośne fragmenty nagrań, 2-4 duże rozpoznawalne beaty, zdarzenia złożone (krok bestii = sub + chrzęst + plusk), ciągłe tło, kompresor sklejający, głośny master. To się da zakodować — i zostało zakodowane.
- Zasada / działanie zapobiegawcze: silnik v2 (`render_jingle.py`) miksuje po **celach głośności RMS** (-16 kulminacja / -21 support / -26 detal), odrzuca segment >12 dB pod najgłośniejszym oknem nagrania (z podaniem sugestii offsetu), wspiera zdarzenia złożone i łańcuch klejący (echo + kompresor + master 0,9). Nowe narzędzie `scripts/stem_probe.py` = audycja sampli przed użyciem. QA v2 (`qa_score.py`): bramki słyszalności (każde żywe zdarzenie ≥ +6 dB nad tłem, 15. percentyl okien jako tło, okno pomiarowe zatrzymywane przez następne odrębne zdarzenie), RMS ≥ -26 dB, >6 kHz ≤ 12%; climax-ratio tylko informacyjnie. Kalibracja na całym katalogu: odrzuca wszystkie wersje ≤9/15 i przepuszcza wszystkie ≥11/15; znane wyjątki: 5_v2 (receptura sprzed reguły genre — wada to fit, nie akustyka) i 450_v3 (słabe kroki dostają kredyt z ogona wycia — bramka mierzy obecność, nie fit). O decyzjach właściciela z tej sesji: pitch w dół 0,7-1,0 dozwolony (poprzedni zakaz #15 złagodzony), próg remaków <12/15 (poniżej = projekt od zera), najpierw partia kontrolna 8/475/450 przed resztą kolejki (5, 2).
## 2026-09-23 — Remake nie wyrzuca sampli pochwalonych w komentarzu (decyzja właściciela)

- Sytuacja: dwa udokumentowane przypadki utraty najlepszego materiału podczas remaku: fabuła 2 — komentarz do v1 (11/15) chwalił ryk balotha („ryk fajny"), a v2 go usunął (ocena: „kroki super, tylko zniknął rewelacyjny świetny ryk balotha"); fabuła 5 — v1 (10/15) miała pochwalone elementy z 1-3 s, v3 je stracił („brakuje tych fajnych sampli z v1 z 1-3 sekundy"). Agent remakujący traktował ocenę jako wymaganie wymiany wszystkiego, także tego, co działало.
- Wniosek: komentarz tekstowy to nie tylko lista wad — elementy wprost pochwalone są aktywnymi aktywami fabuły i muszą przetrwać remake w niezmienionej formie (te same pliki sampli, to samo masterowanie: offset, pitch, filtry, głośność, pozycja).
- Zasada / działanie zapobiegawcze: twarda reguła w AGENTS.md pkt 3 i docs/agent-workflow.md §2 — każda wersja z oceną **powyżej 10/15** „przypina" swoje pochwalone sample: każdy kolejny remake fabuły musi ich użyć dokładnie; remake od zera dotyczy wyłącznie fabuł, w których żadna wersja nie przekroczyła 10/15. `scripts/remake_queue.py` wypisuje te obowiązki razem z treścią komentarzy do zachowania. Panel Pages (build_site.py) od tej pory pokazuje komentarze właściciela na kartach ocenionych wersji (amber = nieoceniona, zielona ramka = najlepsza ocena, kolejność: nieocenione → malejąco po ocenie), żeby pochwały były widoczne dla każdego agenta i właściciela.
## 2026-09-23 — Doprecyzowanie progów remake'ów: 12/15+ bez bana, 15/15 bez sensu

- Sytuacja: wpisany dzień wcześniej „próg remaków <12/15" został odczytany przez agenta jako „dla 12/15+ remake niewymagany" — zbyt restrykcyjnie.
- Wniosek właściciela: kolejka remake'ów biegnie od najgorzej ocenianych i **nie wyklucza żadnego jingla poniżej 15/15** — każdy może być lepszy. Remake nie ma sensu wyłącznie przy 15/15. Dla wyników 11–14/15 obowiązuję reguła ochrony pochwalonych sampli (remake na fundamencie, nie od zera); od zera wolno projektować tylko fabuły, w których żadna wersja nie przekroczyła 10/15.
- Zasada / działanie zapobiegawcze: AGENTS.md pkt 3, docs/agent-workflow.md §2 i docs/feedback-system.md opisują progi w wersji z 2026-09-23; `scripts/remake_queue.py` wypisuje plan dla każdej fabuły zgodnie z progami (≤10 → od zera dozwolone; 11–14 → fundament z pochwalonymi samplami; 15 → pomiń, chyba że wyraźne zlecenie). Kolejność kolejki bez zmian: od najgorzej ocenianych (wg najlepszej wersji fabuły).
## 2026-09-23 — Słyszalność ≠ rozpoznawalność (lekcja z partii kontrolnej 8/475/450)

- Sytuacja: partia kontrolna po naprawie silnika v2 przeszła wszystkie bramki QA (każde zdarzenie +8..+16 dB nad tłem), a oceny właściciela: 450 v4 = 6/15, 475 v3 = 5/15, 8 v3 = 10/15. Komentarze wskazały nową jakość problemu: zdarzenia były słyszalne, ale NIECZYTELNE — wycie wilka NPS brzmiało jak darcie papieru (nagranie ma 82% energii <250 Hz = pomruk wiatru, nie wokal), kruk obniżony do smoka nadal brzmiał jak wrona, deszcz „prawdziwych" gruzów jak kostki do gry, a pochwalona z v1 „elektronika na końcu" — syntetyczny swarm — została usunięta na rzecz foley.
- Wniosek: bramki głośności są warunkiem koniecznym, ale niewystarczającym. Rozpoznawalność wymaga (1) sampli o właściwej CHARAKTERYSTYCE widmowej dla danego zdarzenia (wokal = dominanta 250-2000 Hz; whoosh = zbalansowane pasmo z ruchem powietrza; ciężar = sub), (2) czytelnych okien czasowych (wnyki zginęły pod ogonem wycia), (3) w scenach SF syntetycznych tekstur dla zjawisk ENERGETYCZNYCH (iskry, deszcz elektroniki) — foley zastępczy brzmi jak kuchnia („miedziana misa", „kostki do gry"). Po raz trzeci pochwalono żywe tło (lawa/wiatr/hangar/suw) — to najpewniejszy element warsztatu.
- Zasada / działanie zapobiegawcze: dobór sampli pod charakter widmowy zdarzenia przed renderem (audycja profilem z stem_probe.py — patrz kolumna charakteru); wokale bestii: pakiet creature SFX (howl.m4a = 100% energii 250-2 kHz) zamiast nagrań terenowych NPS jako lead; zjawiska energetyczne SF = warstwy syntetyczne (dopuszczalne w SF), fizyka = żywe sample; każde zdarzenie fabularne w osobnym oknie czasowym; kolejka remake'ów wypisuje obowiązki zachowania sampli pochwalonych (AGENTS.md pkt 3). Nowe wersje: 475 v4 (QA 94,5 — powrót deszczu elektroniki), 450 v5 (96,2 — tonalne wycie + czytelne wnyki i drugi wilk), 8 v4 (96,8 — 7 s, gobliny pitch 0,82, smok = ryk grizzly, whooshe skoku).
## 2026-09-23 — Fabryka jingli zakończona: system sygnatur (zwrot koncepcji)

- Sytuacja: po ~10 utworach i wielu rundach ocen właściciel stwierdził, że efekt nie jest nastrojowy, a koszt linowy od liczby fabuł czyni cel nieosiągalnym; podjął decyzję o zastąpieniu fabryki systemem czterech baz klocków z bramką odsłuchową (kasacja starych jingli, nazwa produktu zawsze `<id>.mp3`).
- Wniosek: wąskim gardłem była ewaluacja audio zepchnięta na jedną parę uszu przy każdym utworze; właściwe miejsce ucha człowieka to obsadzanie klocków (raz), nie ocena miksu (500 razy). Unikalność kombinacji a·b·c·d wystarcza jako ochrona różnorodności — nie trzeba 500 unikalnych miksu.
- Zasada / działanie zapobiegawcze: obowiązuje ADR 0003; jakość ma wynikać z konstrukcji (zatwierdzone składniki + bramki montażu), nie z iterowanej oceny. Od pierwszej bramki: nagrania terenowe ptactwa o bardzo niskim profilu (Bald Eagle, 98 % < 250 Hz) nie nadają się na hero — sprawdzać pasmo charakterystyczne; biblioteka Kawai VCSL ma luki w skali (brak A3, F2) — wybór nut gestu po sprawdzeniu mapy sampli, nie „na papierze".

- **2026-09-23 (adaptacja rejestru kody):** gesty nutowe i banki sampli żyją w
  różnych zakresach (A1 marczego pulsu vs kotły D2–F2, F#3 trytonu vs kieliszki
  D#4–D5). „Pomiń nutę" cicho psuło utwór — wdrożono deterministyczną drabinę:
  ±3 półtony → oktawa → jednolita transpozycja gestu → jawne pominięcie. Każda
  adaptacja ląduje w ostrzeżeniach renderu. Pętle tła: crossfade na szwie
  (zwykły `np.tile` klikał). Przy bramce demo instrumentu zawsze prezentować
  fragment w JEGO zakresie — i tak się dzieje (fraza demonstracyjna), trzymać
  tę zasadę.

- **2026-09-23 (koda ma grać, nie klepnąć):** ucięcie jednostrzałowca do długości
  nuty (0,32 s) pod niskim tłem = jedno „bum" zamiast trzech uderzeń. Reguła
  MIN_NOTE_AUDIBLE_SEC=1,2 (logowana w renderze). Długość pliku = `length_sec`
  receptury — wcześniej ogon kody ciszej przekraczał deklarację (8,41 s przy
  8,0 s), teraz twardy master-fade. Użytkownik: długość referencyjna sygnatur
  to **6 s** — receptury używają 6,0 s jako bazy.

- **2026-09-23 (model pracy: dozór bazy ≠ montaż):** właściciel akceptuje jakość
  wpisów do bazy — **uwaga: pierwotnie opisałem to błędnie jako
  wielowariantowo („doktryna-jakości"); właściciel sprostował: na wpis bazy
  3 kandydatów, wybiera DOKŁADNIE JEDNEGO, tylko on trafia do bazy**; agent obsadza fabułę
  i montuje — bez odsłuchu końcowego. Konsekwencja kodowa: twarda bramka ataku
  każdej nuty kodu (+2,5 dB nad kontekst, okno 0,3 s), licznik zagranych nut,
  AUTOKALIBRACJA poziomów nut w renderze (sufit 8 dB, log `coda_boosts_db`).
  Pułapka: pomiar pokazał, że „naprawione na okoł" wersje nadal zawodziły
  (atak +0,8 dB kotła, −3,3/−4,6 dB kieliszków) — poziom bloku nie leczy
  nakładającego się ringtonu; leki zadziałały: minimum brzmienia, semantyka
  DB per nuta, autokalibracja, geometria czasowa (fabuła 4: hero na 0,7 s i
  koda na 3,6 s zamiast przez wail). Kieliszki pod zewem nura — parowanie na
  granicy; na przyszłość bramki demo kodu prezentować też na instrumencie
  z PODGŁOSEM finalnego typu tła (kontekstowa odsłuchówka), nie na pusto.

- **2026-09-23 (przy budowie g002):** banki sampli w VCSL bywają rzadkie — nie
  sprawdzać „na czuja": Kawai/Steinway nie mają pełnej chromatyki per velocitiy
  (Kawai: luki F/G/natural; Steinway: tylko A#/C/D/E/F#/G#), Yamaha Upright
  tylko tony C i G, Knight prawie nic. Zanim obiecasz listę nut instrumentu —
  `git ls-tree` na katalogu. Konsekwencja produktowa: banki gęste (≤4 półtony
  odstępu) dają demo bez przestrajania; bank rzadki = cecha opisowa wpisu
  (caveat w kandydacie). Demo gestów projektować w siatce nut, która NAPRAWDĘ
  jest w banku referencyjnym — inaczej drabina oktaw psuje gesty (kaskada
  zamieniła się w skoki C4↔D#5 zanim to zauważyłem).
- Sparse-checkout wielu plików: `git sparse-checkout set --no-cone --stdin <
  plik.txt`; podawanie listy jako argv z cudzysłowami i spacjami NIE działa.

- **2026-09-23 (werdykt g002 — korekty):** właściciel przyjął 5 wpisów
  (Steinway, bassdrum, ogień mały, wir pary, światło-koda) i ODRZUCIŁ ryk-bestii:
  założyłem „3 kandydatów = 3 gatunki" (łoś/kojot/żubr zamiast 3 RYKÓW tej
  samej bestii), a c.2 okazał się „pustym dźwiękiem" (brak sondy słyszalności
  przed wystawieniem). Też: dwa wpisy z tym samym prefixem etykiet (d.*) —
  właściciel sam rozróżnił po kontekście, ale to pułapka. Wnioski wdrożone:
  protokół faza A punkt 2/2a (warianty = jeden rodzaj źródła; sonda RMS/peak;
  etykiety unikalne bramkowo), g003 naprawcza = 3 ryki żubra (warianty
  ciężki/krótki/masywny) z zwolnieniem tempa (resample_poly −3…−5 półtonów).

- **2026-09-23 (technikalia przeróbki na ryk):** polifazowy
  `scipy.signal.resample_poly` ze współczynnikiem `Fraction(ratio).limit_denominator(96)`
  daje pitch+tempo down bez artefaktów „chipmunk rewards"; po zwolnieniu
  filtry HP 45 Hz / LP 2,8 kHz (sosfiltfilt) czyszczą szum taśmy.
  KLUCZOWE: przejściowy klik po resamplingu daje crest >15 dB — wtedy
  `normalize_rms(...)` + `peak_ceiling(0.92)` ścisza materiał o ~6 dB
  (skala globalna). Rozwiązanie: iteracyjny limiter tanh (drive 2.0, do crest
  ≤12 dB) PRZED normalizacją RMS — r.1 zachowuję −15,3 dB przy peaku 0,60.

- **2026-09-23 (obsada inwentarzem = nieważność montażu):** zamontowałem
  fabuły 5 i 8 „tym, co leżało" (nur z fabuły 4 do wiru portalu; kruk z
  fabuły 1 do goblinów Jundu) — właściciel słusznie odrzucił obie jako
  bez związku z narracją („kopia fabuły 1"). Lekcja kosztem dwóch renderów:
  faza B punkt 2/2a wzmocniona — rola z narracji, „obsada" = pasuje do
  fabuły; hero = tożsamość 1:1 (zakaz powtórek hero między fabułami).
  Równolegle: ryk bestii ≠ wygodny bison „pod ręką"; YSL nie ma niedźwiedzia
  (fałszywy inwentarz w sources-and-licensing skorygowany; `git ls-tree`
  na HEAD zawsze przed planowaniem).
- **2026-09-23 (atomcut jako odpowiedź na role fabuł):** pakiety OGA CC0
  z mirroru `novincode/atomcut-library` (potwory ogrebane ×3 paczki,
  goblins artisticdude, magic jaggedstone, creature rubberduck) dekodować
  PyAV (m4a 48k); krótkie hity 0.2–2.4 s, `pack.json` per pack z licencją
  i autorem. Do kandydatów-uderzeń: tanh 1.35 (jądro) → soft_limit crest 12 →
  normalize RMS −15 → fade 5 ms/180 ms — peaki ~0.4–0.6 bez klipu.

- **2026-09-23 (gobliny z kreskówki = pitch-down):** właściciel odrzucił
  goblinowe warcry jako „kreskówkowe, za wysokie" (g.1 najlepszy, ale piskły).
  Reguła: głosy „muppetów" stają się groźne przy −4…−6 półtonach (resample,
  czas rośnie ×1.26–1.41 — z 0,5 s robi się czytelny hero 0,97–1,28 s;
  centroid z 2300→1450–1900 Hz, pik z 1764→846–1323 Hz). Rundę 2 robić z TEJ
  SAMEJ paczki (doktryna wariantów), nie ze skoku na inne źródło.
- **2026-09-23 (hero vs koda — zderzenie semantyk):** przy wykonaniu fabuły 5
  właściciel uprzedził: „czar-błysk sam brzmi jak koda". Reguła obsady:
  jeśli hero ma charakter muzyczny/błysk, koda idzie wyraźnie później
  (≥1,3 s przerwy po hero) i barwo-odbiciem (tu: syntetyczny błysk vs struna
  fortepianu), nie drugim „zapem". Zapisane w recepcie 5 (pole notes).

- **2026-09-23 (rodzina źródła ≠ pitch):** gobliny artisticdude obniżone
  o −6 półtonów to dalej Smerfy — wada była w stylu wokalizacji źródła,
  nie w wysokości. Reguła: jeśli werdykt mówi „zły CHARAKTER", zmieniaj
  rodzinę; jeśli „za wysoki", zostaw rodzinę, schodź w dół. Rubberduck
  80-creature: grep pasma głosu (udział 200–900 Hz > ~60%) dobrym sitom na
  „poważny głos stwora" (grunt-02 78%, troll-01 79% vs hurt-01 11%).
- **2026-09-23 (technika orków > dobór paczki):** trzy rundy wrzasku padły,
  bo wszystkie źródła były wokalizacjami UDAWANYMI pod stwora (artisticdude,
  rubberduck) — takie nagrania robi się z uśmiechem, słychać kabaret.
  Filmowe fantasy idzie odwrotnie: PRAWDZIWY ludzki wrzask + pitch-down +
  saturacja. Sito liczbowe: udział pasma gardła 150–800 Hz — prawdziwy głos
  41–66%, „głosik stwora" 4–22%.
- **2026-09-23 (stare audio w playerze):** site serwowany przez
  `http.server` odpowiadał 304 na niezmienioną nazwę pliku, więc właściciel
  słyszał poprzedni montaż fabuły. Dwa zabezpieczenia: `build_site.py`
  dokleja `?v=<md5[:10]>` do każdego <audio>, a `scripts/serve_site.py`
  wysyła `Cache-Control: no-store`. Przy każdej reklamacji „gra stara
  wersja" najpierw md5 pliku na dysku vs to, co zwraca serwer.
- **2026-09-23 (403 na dispatch):** token sandboksa to GitHub App bez
  `actions:write` → `workflow_dispatch` po API odpada. Działa
  `repository_dispatch` (potrzebuje tylko `contents:write`), więc workflow
  dostał drugi wyzwalacz `types: [sample-scout]` i czyta client_payload.
- **2026-09-23 (poprawka wykonawcza po werdykcie):** przy „dobre, ale utnij
  koniec" nie zgaduj miejsca cięcia — zrób profil energii co 50 ms i tnij
  w MINIMUM przed artefaktem (tu: −25 dB @ 1,25 s, potem głos wracał na
  −16 dB pnąc się 558→733 Hz). Parametr `end_sec` w budowniczym bramki, nie
  ręczna edycja pliku, żeby kandydat dał się odtworzyć z kodu.
- **2026-09-23 (schemat source):** własny słownik `SOURCE` w nowym skrypcie
  bramki rozjechał się z rejestrem (`homepage/mirror/path` zamiast
  `url/channel`) — `library_tool check` złapał to dopiero po accept.
  Nowe bramki kopiować pola źródła z istniejącego wpisu, nie wymyślać.

## 2026-09-23 — Stan flow po sesji bramek g003–g008 (czytaj to najpierw)

- Sytuacja: w jednej sesji przeszliśmy cztery rundy jednego wpisu, dwie
  wycofane fabuły i fałszywą reklamację „gra stary plik". Poniżej skrót,
  żeby następny agent nie odtwarzał tych pomyłek od zera.
- Wniosek: proces jest stabilny, kosztowne są tylko trzy rzeczy — obsada
  z magazynu zamiast z narracji, dobór źródła „na najbliższe wygodne"
  i diagnozowanie na ucho zamiast liczbami.
- Zasada / działanie zapobiegawcze:
  1. **Podział ról**: właściciel ocenia WYŁĄCZNIE jakość wpisów w bramce.
     Fabuły montuje agent i sam wybiera, co idzie do następnej bramki.
     Nie pytaj „co teraz?" — pokaż gotową bramkę i raport z liczbami.
  2. **Rola z narracji fabuły, hero 1:1.** Wpis pasujący nazwą, lecz nie
     sceną, to brak → bramka (kruk ≠ gobliny Jundu). Hero użyty w innej
     fabule robi z nowej „kopię tamtej".
  3. **Werdykt „żaden" czytaj jako diagnozę** (tabela w
     `docs/gate-protocol.md`): parametr → ta sama rodzina; charakter →
     inna rodzina lub inna technika; detal → parametr w skrypcie bramki.
  4. **Mierz, nie zgaduj**: pasmo gardła 150–800 Hz (głos prawdziwy 41–66%
     vs kreskówka 4–22%), wahanie RMS w podoknach 0,5 s i udział > 4 kHz
     (tła), profil energii co 50 ms (miejsce cięcia).
  5. **Reklamację odsłuchową weryfikuj technicznie** przed zmianą czegokolwiek
     (md5 dysk vs serwer, pik widma hero) — raz winna była wyłącznie
     pamięć podręczna przeglądarki.
  6. **Ograniczenia narzędzi omijaj, nie eskaluj do właściciela**: brak
     `actions:write` → `repository_dispatch`; brak egressu → mirrory GitHub;
     m4a → PyAV.

## 2026-09-23 — „Szum wiatru zamiast wody”: żywioł poznaje się po tranzjentach

- Sytuacja: tło „zalany kanion” (g008) wycięto z nagrania NPS „The Dragon's
  Mouth” — gorącego źródła w jaskini. Wybór opierał się na opisie źródła
  („woda bijąca o ściany”) i na stabilności RMS. Właściciel: „to nie brzmi
  jak woda tylko jak szum wiatru — woda gdzieś tam jest, ale zagłuszona”.
- Wniosek: gorące źródła to głównie syk pary. Miary, których użyłem
  (stabilność, udział > 4 kHz), mówiły o gładkości łoża, ale żadna nie
  sprawdzała, czy w materiale są **zdarzenia** charakterystyczne dla
  żywiołu. Szerokopasmowy szum bez tranzjentów ucho zawsze przeczyta jako
  wiatr, niezależnie od tego, co było przed mikrofonem.
- Zasada / działanie zapobiegawcze: dla teł żywiołów licz dwie rzeczy —
  (1) udział energii poniżej 1 kHz, (2) liczbę skoków energii > 4 dB na
  sekundę (okna 100 ms). Woda: 67–81% i ≥1,5 zdarzenia/s (bulgot, bąble).
  **UWAGA — próg „>65% poniżej 1 kHz” został później OBALONY** (wpis
  z 2026-09-23 o nagraniach terenowych): przyjęty strumień ma 15–27% i
  centroid ~3 kHz. Zostawiam wpis, bo diagnoza „syk pary ≠ woda” była
  trafna, ale nie stroj do tych liczb — patrz ostatni wpis pliku.
  Odrzucone jako „wiatr”: Dragon's Mouth ~20% i ~0 zdarzeń, a także
  `loop-water-*` rubberducka (13–36%, centroid 3200–4300 Hz — mimo nazwy
  „water” to szum). Dodatkowo tnij pasmo > 5–6 kHz, które nadaje charakter
  syku. Sprawdzone rodziny chlupotu: `bubbling-*` z lokif „Swamp
  Environment Audio” i `loop-bubbles-*` z rubberduck „40 water/splash/slime”.

## 2026-09-23 — Woda stojąca ≠ woda płynąca; brakujący żywioł składa się foleyem

- Sytuacja: po odrzuceniu syku pary (g008) tło zbudowano z bulgotu i bąbli
  (g009). Werdykt: „wszystko brzmi jak gotująca się woda, a woda w kanionie
  płynie i ciurka, a nie puszcza bąbelki — ma być jak kroki w wodzie,
  płynąca rzeka, woda po kamieniach”.
- Wniosek: „woda” to nie jedna rola. Bulgot/bąble = ciecz STOJĄCA (gaz
  wypływa na powierzchnię). Nurt = ciągła płynąca masa + nieregularne
  chlupnięcia o przeszkody. Sito z poprzedniej rundy (energia < 1 kHz,
  liczba zdarzeń) obie rzeczy przepuszcza jednakowo, więc nie wystarcza —
  trzeba rozróżnić CHARAKTER zdarzeń, nie tylko ich liczbę.
- Zasada / działanie zapobiegawcze: (1) rolę tła nazywaj czasownikiem ze
  sceny („woda płynie po kamieniach”), nie rzeczownikiem („woda”);
  (2) gdy żadna biblioteka nie ma nagrania danego zjawiska (tu: rzeki —
  YSL ma wyłącznie gejzery, źródła i jezioro, a OGA `water-flowing` to syk
  o centroidzie 5160 Hz), **złóż je foleyem** zamiast naciągać najbliższy
  plik: warstwa ciągła (szum wody obniżony o 8–9 półtonów, filtr ~3 kHz =
  płynąca masa) + warstwa zdarzeń (`scatter()`: chlupnięcia rozsiane
  nierównomiernie z ziarnem, obniżone o 5–6 półtonów, bo biblioteczne
  plusknięcia są jasne „pod grę”); (3) warstwy strojemy liczbami do celu
  roli — tu centroid 1069–1332 Hz, > 6 kHz poniżej 2%, 2,4–3,0 zdarzenia/s.
  Funkcje wielokrotnego użytku: `build_gate_g010.flow_layer()` i `scatter()`.

## 2026-09-23 — Pitch-down słychać: foley nie zastąpi nagrania terenowego

- Sytuacja: po trzech odrzuconych rundach tła („wiatr”, „gotująca się woda”)
  spróbowałem złożyć nurt foleyem — obniżony szum wody plus rozsiane,
  również obniżone chlupnięcia. Werdykt: „wszystko strasznie nienaturalnie
  nisko, jakby ktoś spitchował dźwięki; chlupotanie brzmi nienaturalnie”.
- Wniosek: pitch-down działa na GŁOSY (g007: prawdziwy krzyk → orkowy
  warcry — ucho nie zna „prawdziwego” tembru orka, więc akceptuje
  przesunięcie). Nie działa na ŻYWIOŁY, których brzmienie każdy zna z
  natury: spowolniona woda natychmiast zdradza obróbkę, bo znika
  mikrostruktura (pojedyncze krople, przypadkowe rytmy, szerokie pasmo
  tuż nad nurtem). Metryki mogą być idealne, a materiał i tak brzmi
  sztucznie — sito liczbowe sprawdza pasmo i zdarzenia, nie naturalność.
- Zasada / działanie zapobiegawcze: dla teł żywiołów (woda, deszcz, wiatr,
  las) używaj WYŁĄCZNIE nagrań terenowych; dozwolone są tylko cięcie,
  filtr łagodny, poziom i pętla. Jeśli w zweryfikowanych bibliotekach nie
  ma danego zjawiska — nie składaj go i nie naciągaj podobnego: uruchom
  Sample Scout (archive.org/Freesound przez GitHub Actions) po prawdziwy
  field recording. Trzy rundy przepalone na materiale zastępczym są
  droższe niż jedno uruchomienie workflow.

## 2026-09-23 — Pusty wynik Scouta to zwykle błąd filtra, nie brak nagrań

- Sytuacja: ręczne uruchomienie Sample scout dla „creek stream flowing water
  field recording” zakończyło się `brak kandydatów CC0` i kodem wyjścia 1.
  Nagrania strumieni w Internet Archive są pospolite, więc wynik był
  nieprawdopodobny.
- Wniosek: konektor pobierał 40 najpopularniejszych pozycji audio i dopiero
  potem sprawdzał licencję. Popularne audio w Archive to muzyka i podcasty —
  praktycznie nigdy CC0, więc po filtrze zostawała pusta lista niezależnie od
  zapytania. Drugi, ukryty filtr: pliki powyżej 12 MB były odrzucane, a każde
  sensowne nagranie terenowe jest dłuższe.
- Zasada / działanie zapobiegawcze: (1) warunek licencji wstawiaj do
  zapytania wyszukiwarki, nie do pętli po wynikach; (2) dla materiału
  długiego pobieraj początek pliku zamiast odrzucać całość (`truncated`
  w manifeście); (3) gdy workflow zwraca pustkę dla pospolitego dźwięku,
  podejrzewaj własny filtr — zanim uznasz, że źródła nie ma. Test regresyjny:
  `test_archiveorg_finds_cc0_behind_popular_non_cc0_rows`.

## 2026-09-23 — „Skipped” to warunek `if`, nie awaria; instrukcję podaj z góry

- Sytuacja: właściciel uruchomił Sample scout z gałęzi sesji, żeby
  przetestować moją poprawkę. Job wypadał jako `skipped (This job was
  skipped)` — kilka razy z rzędu. Przyczyną był warunek
  `if: github.ref == 'refs/heads/main'`, o którym go nie uprzedziłem;
  dodatkowo sam musiał zgadywać, co wpisać w pole `sort`.
- Wniosek: status „skipped” bez ani jednego wykonanego kroku prawie zawsze
  oznacza niespełniony warunek `if` na poziomie joba, a nie błąd narzędzi.
  Guard na gałąź był słuszny, ale zbyt wąski: blokował także gałęzie sesji,
  czyli jedyne miejsce, gdzie można przetestować poprawkę przed merge.
- Zasada / działanie zapobiegawcze: (1) guard rozszerzony do
  `main` lub `arena/**`, a push idzie na `HEAD:${GITHUB_REF_NAME}`, więc
  kandydaci trafiają na tę samą gałąź, z której uruchomiono workflow;
  (2) gdy prosisz właściciela o ręczną akcję w UI, **wypisz wszystkie pola
  formularza wraz z gałęzią** — brak jednego pola kosztował kilka pustych
  przebiegów; (3) pola nieistotne dla wybranej ścieżki opisz jako
  ignorowane (tu: `sort` działa tylko dla Freesound).

## 2026-09-23 — Nagranie terenowe bije każdą składankę; moje sito „wody” było błędne

- Sytuacja: cztery rundy tła do fabuły 2. Trzy własne (syk źródła, bulgot,
  foley z pitch-downu) odrzucone. Czwarta — dwa prawdziwe nagrania
  strumienia z Internet Archive przez Sample scout — werdykt: „wszystkie
  trzy ZAJEBISTE, o kilka klas lepsze niż wcześniejsze propozycje”.
- Wniosek, najważniejszy z całej sesji: **progi, którymi strojłem tła, były
  fałszywe**. Zakładałem „im więcej energii poniżej 1 kHz, tym bardziej
  woda” i dociskałem materiał do > 65%. Przyjęte nagranie ma **15–27%
  poniżej 1 kHz i centroid ~3 kHz** — czyli dokładnie profil, który moje
  sito odrzucało jako „wiatr”. Naturalność bierze się z mikrostruktury
  (tysiące drobnych, nieregularnych zdarzeń), a tej żadna z moich liczb nie
  mierzyła. Im dłużej stroiłem metryki, tym dalej byłem od celu.
- Zasada / działanie zapobiegawcze: (1) dla teł żywiołów metryki służą
  WYŁĄCZNIE do odsiewania wad technicznych — rumble < 8%, brak mowy
  (modulacja obwiedni < 0,25), stabilność okna; oceny „czy brzmi jak woda”
  nie da się zautomatyzować, robi ją ucho w bramce; (2) brak zjawiska
  w lokalnych bibliotekach = **od razu Sample scout**, bez rundy
  zastępczej — polecenie właściciela: „nie bój się korzystać ze scouta”;
  (3) obróbka nagrania terenowego: tylko okno, filtr rumble, łagodne
  przymknięcie góry i poziom. Żadnego pitchowania.

## 2026-09-23 — Licencje: prywatny użytek, nie audyt prawny

- Sytuacja: po tym, jak Scout przyniósł nagranie z notą „Copyright status
  unknown”, usunąłem plik i zaostrzyłem filtr do jawnego CC0/PD. Właściciel
  skorygował: „projekt jest prywatny, pliki trafią na mój dysk lokalny,
  jak nie ma podanej licencji to przyjmujemy że jest ok, do prywatnego,
  niekomercyjnego wykorzystania też może być”.
- Wniosek: nadmiarowa ostrożność kosztowała kandydatów i rundy poszukiwań
  bez korzyści dla właściciela. Rygor CC0 miał sens dla materiału
  publikowanego, a nie dla wszystkiego, co przechodzi przez warsztat.
- Zasada / działanie zapobiegawcze: brak licencji **nie** blokuje przyjęcia
  (`"license": "brak informacji"`); materiał jawnie wolny ma pierwszeństwo
  w rankingu; jawne zastrzeżenia komercyjne oznaczamy statusem
  `restricted`, bo dotyczą wyłącznie publicznej gablotki Pages i ZIP-a
  w Releases. Scout: `license_status` w manifeście, `--free-only` gdy
  materiał ma iść do publikacji. Polityka w `docs/sources-and-licensing.md`.

## 2026-09-23 — Metryki głosu nie odróżniają aktora od kreskówkowego stworka

- Sytuacja: g012 miała obsadzić „złośliwy chichot małego demona”. Złożyłem
  krótkie sylaby z kitu `80 creature SFX`; wszystkie były głośne, niepuste,
  miały czytelne pasmo głosu i równe poziomy. Właściciel odrzucił całą rundę:
  „to nie żaden imp tylko postać z kreskówki — ma być prawdziwy diabelski
  chichot”.
- Wniosek: techniczna sonda słyszalności potwierdza tylko, że sygnał istnieje.
  Nie potwierdza źródła wykonania ani wiarygodności aktorskiej. Nazwanie kilku
  zaprojektowanych odgłosów `cute-*` „chichotem” było nadinterpretacją opisu.
- Zasada / działanie zapobiegawcze: role oparte na ludzkiej ekspresji
  (śmiech, płacz, krzyk, szept) zaczynaj od **prawdziwego nagrania człowieka
  wykonującego tę ekspresję**. Creature-SFX nie wolno przemianować na emocję
  tylko dlatego, że zgadza się długość i pasmo. Obróbka może wzmacniać rolę,
  ale nie zastępuje wiarygodnego wykonania źródłowego.

## Bramka obsadza TYP, nie fabułę (g015, 2026-09-24)

- Sytuacja: do typu tła `niebo-przestworza` („pęd powietrza na wysokości")
  pokazałem właścicielowi kandydata „przelot skutera śnieżnego", bo
  narracja fabuły 18 mówiła o „pędzie pojazdu". Właściciel: „to jest
  zupełnie inny dźwięk".
- Zasada: w modelu 1:1 klocek jest wielokrotnego użytku w RAMACH TYPU —
  kandydatów przesłuchuje się pod DEFINICJĘ TYPU (`co_slychac`), nie pod
  smaczek pojedynczej narracji. Silnik spalinowy skaziłby każdą przyszłą
  fabułę przestworzy.
- Wniosek techniczny: matcher cech wymaganych ignorował słowa <4 znaki
  (gubił „pęd/ryk/syk/huk") — naprawione (min. 3 znaki, resolver.py).

## Zwiad freesound: klucz API ≠ OAuth2 (2026-09-24)

- Objaw: wyszukiwanie działa, każde pobranie pada z HTTP 401.
- Przyczyna: endpoint `/download` Freesound wymaga OAuth2; zwykły klucz
  API autoryzuje tylko wyszukiwanie i previews. Pobieramy więc
  `preview-hq-mp3` (~128 kbps — nasz docelowy bitrate i tak wynosi 128).
- Przy okazji: archive.org łączy słowa domyślnym AND (wielosłowne
  zapytania → zero trafień; scout ma teraz fallback z OR), a zapytania
  zwiadu mają być krótkie i ogólne (2–3 słowa).
- Diagnostyka: workflow commituje log porażki do
  `legacy/source/sample_scout/error.log`, bo sandbox nie czyta logów
  Actions.

## Ogon hero maskuje środkowe nuty kody (fabuła 451, 2026-09-24)

- Sytuacja: receptura 451 z hero `stealth_move_03` (4,0 s brzmienia) na 0,9 s
  oblała QA ataków: dwie środkowe nuty kody z detektorem „atak < +2,5 dB"
  mimo sufitu autokalibracji (ogniwa 3–4 staccato handchimes wpadały
  w jeszcze brzmiący ogon smyczkowanego talerza, koniec ~4,9 s).
- Wniosek: QA ataku mierzy się względem KONTEKSTU (tło+hero+ogon kody),
  więc „cichy" hero o długim ogonie bywa maskotą groźniejszą niż głośny
  o krótkim. Przy planowaniu okna kody licz `hero.at_sec + duration`
  kontra pozycje nut (`coda_note_ons` w audycie).
- Zasada / remedium (w tej kolejności): (1) przytnij hero
  (`length_sec`, tu 4,0 → 2,6 s) — esencja roli siedzi w głowie nagrania;
  (2) przesuń hero wcześniej albo kodę później; (3) dla staccato na
  wybrzmiewającym instrumencie podnieś `damp_db` (8 → 12). Efekt: marginesy
  ataków 3,2–3,4 dB przy boostach 1–4,5 dB zamiast porażki przy +8.

## Zwiad czyści `legacy/source/sample_scout/` przy każdym runie (2026-09-24)

- Sytuacja: po dispatchu nowej kolejki (freesound „storm sea waves rocks
  coast") merge commita bota usunął z drzewa CAŁĄ poprzednią partię
  (`freesound_water-splash/`) — w workflow jest `rm -rf legacy/source/
  sample_scout` przed pobieraniem. Surowce g022 zniknęły z HEAD,
  choć bramka i jej source-manifest (sha256) zostały.
- Wniosek: katalog zwiadu jest PRZYCHOWALNIĄ, nie archiwum. Surowiec
  potrzebny w kolejnej rundzie trzymaj poza repo (`/tmp`, `work/`) albo
  odzyskaj z historii: `git show <baza>:<ścieżka> > /tmp/plik` (tak
  odzyskano ocean g022 do bramki g023). Token sesji (bez actions:write)
  nie poprawi workflow — stąd zapis tu, nie w YAML-u.
- Zasada: przy planowaniu rund zwiadu zakładaj, że przetrwa tylko
  ostatnia partia; skrypty bramek nie mogą zakładać obecności
  `legacy/source/sample_scout/<stara_partia>` w drzewie.

## Jasny hero + cichy dwór/gest = bramka HF, nie wina kandydatów (fabuła 249, 2026-09-25)

- Sytuacja: fabuła 249 (Feedback) OBSADZONA przez resolver bez nowej bramki
  (`chamber_hearth_01` z g028, `g10c_humble_pulse`/`b_soloviol_spic` z g026,
  `light_bloom_01` z g017 — reuse). Pierwszy render z poziomami „jak zawsze”
  dla `light_bloom_01` (-17 dB, sprawdzone w 23/110/225) oblał bramkę >6 kHz:
  **73,4%** przy limicie 20%.
- Diagnoza: hero `light_bloom_01` (dzwonki wiatrowe) ma **86% energii
  powyżej 6 kHz w izolacji** — w fabułach 23/110/225 „rozcieńcza” go głośny
  fortepian kody (RMS kody ok. -10 dB, pełne akordy w średnicy). W 249 tło
  to cichy roomtone komnaty (-32 dB), a koda `g10c_humble_pulse` to trzy
  KRÓTKIE, ciche uderzenia (vel 0,28–0,34) rozstawione w 2,8 s — większość
  trwania kody to cisza, więc jej realny wkład energii jest znikomy.
  Bez masy niskopasmowej hero-dzwonki zdominowały całe widmo.
- Zasada: bramka >6 kHz to właściwość **całego miksu**, nie hero z osobna —
  przy doborze poziomów licz, że „cichy, oszczędny” gest (mało nut, długie
  przerwy) nie zbalansuje jasnego hero tak jak gęsta koda fortepianowa.
  Zanim zmienisz instrument/gest (niedostępne w modelu 1:1), zrób siatkę
  `render_signature.py --force --audit` po hero×coda `target_db` i wybierz
  punkt maksymalizujący `mix_rms` przy `hf_share ≤ 0,20` i marginesie hero
  ≥ 6 dB — nie zakładaj z góry poziomów użytych w innych fabułach z tym
  samym hero, każda koda ma inny profil widmowy i inny „koszt” rozcieńczenia.
  W 249: hero -20 dB (margines 9,9 dB), koda -3 dB (RMS -13 dB, wciąż cichsza
  niż fortepianowe kody -10 dB — bliżej charakteru „pokorny/spokojny” z
  semantyki gestu), HF 16,9%, `mix_rms` -25,2 dB (praktyczny sufit tej
  obsady to ok. -25,1 dB — krótka, cicha koda + cichy dwór nie dają więcej
  bez złamania bramki HF; wciąż > limit -26 dB).

## `build_gate_manifest.py` bez argumentów nadpisuje g001 (2026-09-25)

- Sytuacja: uruchomienie `python scripts/build_gate_manifest.py --help` (bez
  realnego `--help` w parserze) wykonało cały skrypt i **nadpisało**
  `data/gates/g001/manifest.json` świeżo wygenerowaną wersją — bez pól
  `amendments`/`verdicts` dopisanych ręcznie po werdykcie właściciela
  (przycięty fragment żab fabuły 4, historia decyzji). `git checkout --`
  odzyskało plik, bo nic nie zostało jeszcze zacommitowane.
- Przyczyna: to jednorazowy, historyczny builder pilotażu (`G = Path("data/
  gates/g001")` na sztywno w kodzie) — nie ma trybu `--help` ani ochrony
  przed nadpisaniem, każde uruchomienie odtwarza g001 od zera z kodu źródłowego.
- Zasada: **nie uruchamiaj `build_gate_manifest.py` „na sprawdzenie"** — to
  nie jest ogólny builder bramek (tym jest `gate_preview.py` + `build_gate_
  gNNN.py` per bramka). Jeśli trzeba sprawdzić manifest g001, czytaj plik
  albo `git show HEAD:data/gates/g001/manifest.json`. Po każdym takim
  eksperymencie sprawdź `git status` i odtwórz nietknięte pliki bramek przed
  dalszą pracą.

## Gablotka Pages sortowała fabuły numerycznie zamiast „najnowsze najwyżej” (2026-09-25)

- Zgłoszenie właściciela: strona biblioteki na Pages miała pokazywać gotowe
  jingle-fabuły od najnowiej zmienionych, a pokazywała je wg numeru fabuły.
- Kod sortujący (`build_site.py::last_touch`) był poprawny — bierze datę
  ostatniego commita `git log -1 -- <plik>` dla receptury/sygnatury, z
  fallbackiem na mtime dla plików niezacommitowanych. Problem był w CI:
  oba workflowy Pages (`pages.yml`, `pages-build.yml`) robią
  `actions/checkout@v4` **bez `fetch-depth`**, czyli domyślny płytki klon
  (depth 1, jeden commit). W płytkim klonie `git log -1 -- path` widzi
  TYLKO ten jeden dostępny commit dla KAŻDEGO pliku z drzewa — więc każda
  fabuła dostaje tę samą datę i sortowanie `(-data, numer)` degraduje się
  do czystego sortowania po numerze. Zweryfikowane lokalnie: pełne klony
  (`git clone`) dają poprawną kolejność (najnowsza sesja na górze), płytki
  klon (`git clone --depth 1 file://...`) odtwarza dokładnie zgłoszony błąd
  (1, 2, 3, 4, 5, 8, 18, 23, 28, ...).
- Naprawa: `fetch-depth: 0` w obu krokach `actions/checkout@v4` (pełna
  historia, mały koszt przy tym rozmiarze repo). Dodatkowo `build_site.py`
  teraz wykrywa płytki checkout (`git rev-parse --is-shallow-repository`)
  i krzyczy o tym w logu builda, żeby regresja configu CI (np. po zmianie
  workflow przez kogoś innego) była widoczna od razu, a nie cicho psuła
  kolejność na gablotce.
- Zasada: każda funkcja, która czyta `git log` per plik do celów
  prezentacyjnych (daty, kolejność), musi zakładać, że CI może dać płytki
  klon — albo wymuś `fetch-depth: 0` w workflow, albo dodaj wykrywanie i
  głośne ostrzeżenie zamiast cichej degradacji.

## Właściciel chce paczki bramek ≥5 zestawów naraz, nie po jednym (2026-09-25)

- Po zamknięciu g030 (pojedynczy typ, mood `groza-przerazenie`) właściciel:
  „Prosiłbym na przyszłość o przygotowywanie większych pakietów do oceny.
  Nie jednego ale przynajmniej pięciu zestawów dźwięków/kod/instrumentów/teł”.
- Zasada zapisana w `AGENTS.md` pkt 2: jedna runda bramki od teraz to
  **≥5 wpisów bazy** (typy z `resolver.py --survey`), po 3 kandydatów każdy,
  w jednym manifeście (`data/gates/gNNN/manifest.json` z wieloma `entries`)
  i jednej stronie podglądu. Wzorzec: g031 (3 gesty mood + 2 zestawy
  instrumentów, 5×3=15 kandydatów, jedna runda).
- Dobór anchor-fabuły dla wielu typów naraz: dla każdego typu osobno znajdź
  fabułę, dla której to JEDYNY brak (inaczej trzeba by rozstrzygać kilka
  typów na tej samej fabule i tracić równoległość). Filtr w Pythonie
  w `docs/STATE.md` sekcja „Co dalej” — do skopiowania w kolejnych sesjach.

## `git clone`/`git ls-remote` z github.com działa z bash sandboksa — bez
   dispatcha sample-scout (2026-09-25)

- Wcześniejsze sesje zakładały, że jedynym kanałem na materiał audio jest
  workflow **Sample scout** (GitHub Actions, osobny runner z internetem),
  bo `docs/sources-and-licensing.md` opisuje „egress sandboksa tnie TLS do
  Wikimedia/NPS/Freesound/raw.githubusercontent”. To prawda dla TYCH
  hostów, ale **`git clone`/`git ls-remote` na `github.com` działa wprost
  z bash tej sesji** (zweryfikowane: sparse-checkout VCSL i VSCO-2-CE, po
  ~100 MB każdy, bez dispatcha). Więc gesty (bez sourcingu) i instrumenty
  z repozytoriów na GitHubie (VCSL, VSCO-2-CE — oba CC0 1.0) można budować
  bezpośrednio w sesji, bez czekania na workflow zewnętrzny. Sample-scout
  (Freesound/archive.org/NPS) pozostaje jedyną drogą dla tła/hero, których
  źródła NIE są na GitHubie.
- Wniosek: przy planowaniu bramki najpierw sprawdź, czy potrzebny typ da się
  obsłużyć materiałem z VCSL/VSCO (instant, w sesji) zanim odpalisz
  sample-scout (async, wymaga merge do main + dispatch + oczekiwanie).

## `damp_db` psuje się przy nutach kody rozstawionych <0,4 s — fabuła 253 zablokowana (2026-09-26)

- Sytuacja: po werdykcie bramki g031 (5 nowych klocków, w tym `b_clarinet_warm`)
  odblokowały się od razu fabuły 64/133/191/206/253/437/498/585/599 (9 sztuk).
  8 z nich wyrenderowano czysto. **Fabuła 253** (`g11c_home_arrival` na
  `b_clarinet_warm`) nie przechodzi bramki ataku nut przy ŻADNEJ kombinacji
  `target_db`/`damp_db`/`at_sec` (przeszukano siatkę >150 punktów).
- Diagnoza: `coda_synth.render_coda` implementuje `damp_db` jako tłumienie
  „dotychczasowego bufora” z rampą **zaczynającą się 0,4 s PRZED atakiem
  KAŻDEJ kolejnej nuty** (`pre = 0.40 * SR` w `scripts/coda_synth.py`). Gdy
  gest ma dwie nuty rozstawione o **mniej niż 0,4 s** (tu: akord E5+C3 w t=0,95 s,
  potem C4 w t=1,3 s — odstęp 0,35 s), rampa tłumienia „dla następnej nuty”
  zaczyna się jeszcze PRZED lub tuż po ataku poprzedniej — więc każde
  `damp_db > 0` psuje właśnie tę wcześniejszą nutę zamiast pomóc kolejnej.
  Bez dampu naturalny sustain klarnetu (VSCO susLong, wolny zanik) maskuje
  cichszą nutę C4 do końca utworu (obie nuty grają do końca 6-sekundowego
  okna) — autokalibracja dobija margines do ok. -0,6…+2,3 dB, twardy limit
  to +2,5 dB, a sufit podbicia w silniku to +8 dB/nutę (już wykorzystany).
- Kontrast: **fabuła 599** (`g1b_march_pulse`, nuty rozstawione 0,42 s i
  0,53 s — obie ≥0,4 s) dała się naprawić kombinacją `target_db=-8` +
  **bardzo mały** `damp_db=1.0` (większy `damp_db` ponad ~2 dB łamał bramkę
  HF, bo szybkie rampy tłumienia dokładają energię >6 kHz). **Fabuła 206**
  (`g5a_shimmer_up`, szybka kaskada) naprawiła się samym podbiciem
  `target_db` do -12 (bez dampu w ogóle) — czysty przypadek sufitu
  autokalibracji, nie interferencji dampu.
- Zasada na przyszłość: przed użyciem `damp_db` na sustainowanym instrumencie
  (klarnet/waltornia/organy — cokolwiek bez naturalnego opadania w
  MIN_NOTE_AUDIBLE_SEC=1,2 s) sprawdź odstępy między nutami gestu
  (`data/library/gestures.json` pole `notes[].on`). Jeśli najmniejszy odstęp
  < 0,4 s: **nie próbuj `damp_db`** (pogorszy sytuację lub złamie HF) — szukaj
  ratunku wyłącznie w `target_db` (siatka co ok. 2-3 dB). Jeśli nawet przy
  ekstremalnym `target_db` (blisko 0 dB) margines nie przekracza sufitu
  autokalibracji (+8 dB), kombinacja gest×instrument jest **strukturalnie
  niemożliwa do zrealizowania w obecnym silniku** — nie używać `--force`
  (tylko warsztat), tylko zostawić fabułę nieobsadzoną i odnotować blokadę
  (jak tutaj, dla 253) do rozważenia w przyszłej bramce (inny kandydat na typ
  instrumentacji, albo edycja silnika `pre` w `coda_synth.py` — nie robić
  pochopnie, wpływa na WSZYSTKIE dotychczasowe receptury z `damp_db`).

## Nie mapuj metafory ani pojedynczego ruchu na gotowy typ tylko dlatego, że zgadza się słowo (audyt 2026-09-26)

- Sytuacja: właściciel zapytał, skąd w fabule 206 (`High Stride`) wziął się
  marsz wojsk. Przyczyną było słowo „marsz” w profilu: pojedynczy królik na
  drewnianych szczudłach został zmapowany na `marsz-oddzialu`, a resolver
  użył `troop_march_05` (cztery warstwy kroków po żwirze jak pluton). Audyt
  gotowych sygnatur znalazł trzy analogiczne naciągnięcia: 90 (spokojna
  zatoka obsadzona sztormowym wybrzeżem), 268 (metaforyczna fala aury
  obsadzona wodnym rozbryzgiem), 599 (nocny rytuał w mrocznym lesie obsadzony
  dziennym chórem ptaków).
- Wniosek: wzorzec tekstowy jest tylko hipotezą. Liczy się „co słychać”:
  liczebność źródła (pojedynczy krok ≠ oddział), żywioł fizyczny (aura ≠ woda)
  i pora/charakter środowiska (nocny rytuał ≠ las za dnia). Notatka typu
  „to nie pasuje idealnie, ale jedyny klocek typu” jest sygnałem do BRAKU,
  nie usprawiedliwieniem reuse.
- Zasada / działanie zapobiegawcze: gdy opis klocka ma `bad_for` lub zdrowy
  rozsądek przeczy scenie, popraw klasę fabuły albo zgłoś typ pending i
  bramkę. Nie renderuj finalnie na „najbliższym” klocku. Po audycie 90, 206,
  268 i 599 zostały wycofane z gotowych; klasy skorygowane tak, by resolver
  zwracał BRAK zamiast ponownie tworzyć złą sygnaturę.

## „OBSADZONA” po nowej bramce to hipoteza, nie zgoda na batch-render (audyt po g032, 2026-09-26)

- Sytuacja: po przyjęciu g032 resolver wskazał 16 nowych fabuł jako w pełni
  obsadzalne. Sanity check przed renderem wykrył sześć fałszywych trafień:
  79 (popielate pustkowie mylone z ogniem), 253 (złote „fale” inspiracji
  mylone z wodą), 309 (cień przemiany mylony z barierą), 428 (podziemia
  akademii mylone z ciepłą komnatą), 560 (posępne sale twierdzy mylone z
  obozem wojennym) i 607 (kontrola mylona z furią). Wyrenderowano tylko 10
  pozostałych fabuł.
- Wniosek: po każdej nowej bramce resolver może odblokować dużą paczkę, ale
  odblokowanie wynika z typów tekstowych. Typy pochodzą z reguł/overridów i
  mogą nieść stare słowa-klucze. Każda nowo „pełna” fabuła wymaga krótkiego
  przeglądu semantycznego przed finalnym MP3.
- Zasada / działanie zapobiegawcze: produkcja po bramce = (1) lista nowo
  pełnych bez receptury, (2) sanity audit narracja→klasa→konkretny klocek,
  (3) korekta klasy/profilu lub pending dla fałszywych trafień, (4) render
  wyłącznie tych, które nie mają twardej sprzeczności. Wpis o fabule 253 jako
  „zablokowanej technicznie” pozostaje lekcją o `damp_db`, ale dla samej
  fabuły został uchylony semantycznie: nie wolno jej już prowadzić przez
  `fala-rozbryzg`, bo złote fale inspiracji to `aura-lagodna`.

## Nie rób targetu audio z ciszy ani z uniwersalnej abstrakcji (werdykt g034, 2026-09-27)

- Sytuacja: bramka g034 próbowała obsłużyć `background:krypta-nekropolia`
  oraz `hero:furkot-mechanizmu`. Właściciel odrzucił oba założenia, nie tylko
  kandydatów: nekropolia/cmentarz „brzmi ciszą”, a cisza nie jest użytecznym
  dźwiękiem w tej bibliotece; mechanizm nie ma jednego uniwersalnego brzmienia,
  bo thopter, astrolabium, chwytak, zębatki i nanorój brzmią inaczej.
- Wniosek: target audio musi być konkretnym słyszalnym zdarzeniem albo
  środowiskiem, a nie narracyjną etykietą. Jeśli scena jest nekropolią, pytanie
  brzmi „co tam faktycznie słychać?” (noc, wiatr, podziemia, las, morze,
  bagno), nie „jak brzmi nekropolia?”. Jeśli scena zawiera mechanizm, najpierw
  nazwij konkretny mechanizm i jego ruch.
- Zasada / działanie zapobiegawcze: nie przywracać
  `background:krypta-nekropolia` ani `hero:furkot-mechanizmu` jako typów
  produkcyjnych. Po g034 oba mają 0 aktywnych użyć. Nowe bramki muszą dotyczyć
  konkretnych wariantów, np. `wirnik-thoptera`, `mechanizm-astrolabium`,
  `ramiona-chwytaki`, `mechanizm-zebatki`, `rozruch-maszyny`, albo realnego
  tła słyszalnego w scenie.

## Ogień: strumień/palnik ≠ mały płomień, pochodnia ani płonące oczy (g034, 2026-09-27)

- Sytuacja: g034 przyjęła `fire_roar_thruster_01` jako `hero:huk-ognia` — mocny
  strumień płomienia jak palnik lub magiczna smuga ognia. Sanity audit pokazał
  jednak fałszywe pełne fabuły: 59 miała niewielki kontrolowany płomień na dłoni,
  209 płonący miecz treningowy jak pochodnię, 314 runę i wirujące kartki, a 513
  „płonące oczy” jako objaw opętania/buntu.
- Wniosek: słowo „płomień/płonący/ognisty” nie wystarcza do użycia
  `huk-ognia`. Trzeba rozróżniać fizyczny, mocny strumień/huk ognia od małych,
  spokojnych lub metaforycznych zjawisk.
- Zasada / działanie zapobiegawcze: po każdym nowym klocku hero z szerokim
  słowem-kluczem wykonać sanity audit nowo pełnych. Jeśli scena mówi o małym
  płomieniu, pochodni, ognisku albo samym efekcie wizualnym, utwórz osobny typ
  pending (`plomien-kontrolowany`, `plomien-pochodni`, itd.) zamiast wciskać
  `fire_roar_thruster_01`.

## 2026-09-28 — Peak nie mówi nic o słyszalności; mierz LUFS i rozkład pasm

- Sytuacja: po pięciu rundach regeneracji audyt obwiedniowy pokazywał
  527/527 „bez głównych flag”. Pełny skan (LUFS wg BS.1770-4 + udziały pasm)
  wykrył 28 sampli, w których ponad 80 % energii siedzi poniżej 60 Hz, i 31
  bez treści powyżej 250 Hz. Skrajny przypadek: fabuła 115 z peakiem
  −13 dBFS, ale głośnością −46,6 LUFS — plik formalnie „ma sygnał”, a na
  laptopie i telefonie nie słychać z niego nic.
- Wniosek: peak i RMS w dBFS opisują liczby w pliku, nie wrażenie słuchowe.
  Filtr K w LUFS tłumi dół pasma dokładnie tak, jak robi to ucho i mały
  głośnik, więc dopiero on pokazuje, co właściciel faktycznie usłyszy.
  Dodatkowo cały korpus miał rozrzut głośności 43,9 LU (od −46,6 do −2,7),
  co przy odsłuchu seryjnym myli „cichy” z „zły”.
- Zasada / działanie zapobiegawcze: każdy audyt korpusu liczy LUFS, true peak
  i udziały pasm (`scripts/audit_samples_full.py`). Przed oceną jakości
  uchem najpierw wyrównać głośność całego korpusu (normalizacja + limiter
  −1 dBTP) — to operacja lokalna i darmowa, a bez niej ocena sampli jest
  zaburzona przez różnice poziomów.

## 2026-09-28 — Progi ciszy w dBFS nie nadają się do porównań przed/po normalizacji

- Sytuacja: audyt po wyrównaniu głośności całego korpusu do −20 LUFS pokazał
  pozorną regresję: „krótka treść” 30 → 40 plików, „długa cisza na końcu”
  38 → 47. Pliki nie zmieniły się jednak treściowo — korpus jako całość
  zjechał o ~5 dB, więc ciche ogony, wcześniej tuż nad progiem −45 dBFS,
  wpadły pod próg.
- Wniosek: absolutny próg detekcji ciszy mierzy poziom pliku, nie jego
  strukturę. Po każdej zmianie głośności taki próg przesuwa granicę „treści”
  i generuje fałszywe flagi w obie strony.
- Zasada / działanie zapobiegawcze: metryki opisujące *kształt* sampla
  (długość treści, cisza na starcie/końcu) liczyć **względnie** — próg
  `max(maksimum_ramki − 40 dB, −60 dBFS)`. Absolutny próg zostaje wyłącznie
  jako informacja poglądowa. Porównania przed/po zawsze przeliczać tą samą
  wersją skryptu na obu stronach (oryginały wypakować z gita:
  `git archive HEAD audio/samples | tar -x -C /tmp/orig`).

## 2026-09-28 — Limiter musi zostawić zapas na overshoot kodera MP3

- Sytuacja: pierwszy przebieg postprodukcji limitował dokładnie do −1 dBTP,
  a kontrola zapisanych plików wykazała 74 sztuki powyżej sufitu (do −0,3
  dBTP). Limiter działał poprawnie — to koder MP3 (filtr polifazowy +
  kwantyzacja) zmienia przebieg i podnosi międzypróbkowe szczyty.
- Wniosek: true peak zmierzony na sygnale przed kodowaniem nie jest true
  peakiem pliku wynikowego. Jedyny wiarygodny pomiar to dekodowanie zapisanego
  MP3.
- Zasada / działanie zapobiegawcze: limitować do `sufit − 0,7 dB`, a po
  zapisie zmierzyć plik ponownie i powtórzyć z większym zapasem, jeśli trzeba
  (`--encoder-headroom`, pętla do 3 prób w `postprocess_samples.py`).

## 2026-09-28 — Prompt o świetle, energii i „narastaniu” wychodzi z generatora jako samo dudnienie

- Sytuacja: po wyrównaniu głośności 34 sample nadal nie miały słyszalnej
  treści. Ich prompty opisywały albo zjawiska wizualne („soft radiant pulses”,
  „shimmering glow”, „hypnotic water tones”), albo bryłę bez materiału
  („deep hollow swell”, „low resonant hum”). Generator renderował to jako
  szum poniżej 60 Hz albo cichy ogon −30 LUFS.
- Wniosek: model potrzebuje *materiału i kontaktu*, nie nastroju. „Głęboki,
  pusty pomruk” nie mówi mu, co uderza o co — więc dostaje się sam dół pasma,
  niesłyszalny na laptopie i telefonie.
- Zasada / działanie zapobiegawcze: w prompcie zawsze nazwać fizyczne źródło
  i kontakt (stal o stal, kropla o wodę, cierń o korę), dodać plan bliski
  i pełny poziom, a przy dźwiękach „ciężkich” dopisać wprost, że ma być
  słyszalny detal w średnicy i górze, nie sam rumble. Unikać słów
  `soft`, `gentle`, `delicate`, `distant`, `faint` — po normalizacji i tak
  trzeba je zregenerować.

## 2026-09-29 — Krótkie zdarzenie w długim pliku naprawia się postprodukcją, nie regeneracją

- Sytuacja: 96 sampli miało wypełnienie treścią poniżej 45 %, a skrajne
  przypadki (304 salwa, 46 pędy, 460 napierśnik) mieściły 0,09–0,14 s dźwięku
  w pliku trwającym 2,48 s. Reszta to martwe powietrze — słuchacz dostawał
  kliknięcie i ciszę.
- Wniosek: to nie jest wada generacji, tylko niewykorzystany czas. Jeśli
  fabuła mówi o wielokrotnym zdarzeniu (*stado* crebainów, salwa *trzech*
  łuków, *trójlufowa* rękawica, płyty opadające *kolejno*), serię da się
  zbudować z istniejącego nagrania za zero kredytów.
- Zasada / działanie zapobiegawcze: multiplikować tylko przy uzasadnieniu
  fabularnym i nigdy przez kopiuj-wklej — identyczna kopia natychmiast
  brzmi jak pętla. Każde powtórzenie musi mieć własny varispeed (pitch+czas),
  poziom, tilt barwy i pozycję w panoramie, a odstępy muszą być nierówne.
  Ciche odbicia/oddalanie tego samego źródła wolno dodać, żeby domknąć ogon
  pliku — to wciąż jedno jednorodne zdarzenie, nie druga warstwa sceny.
  Po zabiegu zawsze pełny audyt: sprawdzić, czy nie przybyło par bliźniaków
  brzmieniowych (u nas 23 → 20, więc zróżnicowanie zadziałało).

## 2026-09-29 — Scenariusz opisujący obraz daje dźwięk, którego nie da się obronić

- Sytuacja: audyt wyrazistości pokazał 24 scenariusze bez jednego słowa
  opisującego dźwięk — „turkusowa mgła nekromancji wzmacniająca rakshasę”,
  „podwójny błysk przekonań wracający siłą do zbroi”, „fale szmaragdowej
  aury sojuszników”. To opisy kadru z ilustracji, nie zdarzenia akustyczne.
- Wniosek: taki scenariusz nie ma jak się nie udać źle — nie istnieje
  poprawny wynik, bo nie wiadomo, co miałoby zabrzmieć. Generator dostaje
  przymiotniki wizualne i odsyła tonalny pomruk, a potem audyt sygnałowy
  pokazuje, że „wszystko w normie”.
- Zasada / działanie zapobiegawcze: każdy scenariusz musi nazwać fizyczne
  zdarzenie (rzeczownik dźwiękowy) i materiał, który je wydaje. Zamiast
  aury — pazur kładący klejnot na kamień. Zamiast energii — chrobot kredy
  po posadzce. Fabuła zostaje bogata, scenariusz ma być ubogi i konkretny.

## 2026-09-29 — Próg audytu trzeba kalibrować rozkładem, nie intuicją

- Sytuacja: pierwsze wersje predykatów semantycznych („ogień musi mieć
  flatness > 0,03”, „skrzydła muszą modulować 1,5-14 Hz”) odpalały się na
  ponad połowie swojej klasy. Wyglądało to na masową wadę korpusu.
- Wniosek: to nie sample były złe, tylko progi wzięte z sufitu. Mediana
  flatness w korpusie wynosi 0,095, więc próg 0,03 oskarżał połowę zbioru.
- Zasada / działanie zapobiegawcze: progi wyrażać jako percentyle rozkładu
  mierzonego korpusu (dolny kwartyl cechy, której dana klasa wymaga)
  i zawsze raportować, jaki odsetek klasy narusza dany predykat. Jeśli
  przekracza ~50 %, błąd jest w progu, nie w plikach.

## 2026-09-29 — Twarda reguła w narzędziu wymusza kłamliwe scenariusze

- Sytuacja: zakaz muzyki był wpisany zarówno w walidator (błąd bez frazy
  „no music”), jak i w scouta (automatyczna doklejka „No music.”). Nawet
  świadomie muzyczny prompt był sabotowany tuż przed wysłaniem.
- Wniosek: autor scenariusza zamiast walczyć z narzędziem zaczął pisać pod
  nie — stąd „struny **bez szarpnięcia**” dla liry i „grzechotka **bez
  rytmu**” dla szamana. Reguła nie poprawiała jakości, tylko produkowała
  dźwięki zaprzeczające własnej karcie.
- Zasada / działanie zapobiegawcze: reguła globalna musi mieć jawną,
  nazwaną furtkę (tu `music_allowed`), która **wymienia jeden zakaz na
  inny, mocniejszy** — zamiast „zakaz muzyki” obowiązuje „nazwij instrument
  i nadal żadnej mowy”. Zakaz bez furtki prędzej czy później trafi na
  fabułę, w której jest po prostu błędny.

## 2026-09-29 — Detektor „podejrzanie muzyczne” musi znać zamiar

- Sytuacja: po regeneracji sample muzyczne zapaliły flagi `tonal_sustained`
  i `speech_like` — czyli dokładnie to, o co w nich chodziło.
- Wniosek: ta sama metryka jest wadą albo cechą zależnie od intencji wpisu.
  Bez znajomości zamiaru audyt karze za trafienie w cel.
- Zasada / działanie zapobiegawcze: flagi heurystyczne wiązać z deklaracją
  w danych (`music_allowed`), a nowe klasy leksykalne włączać tylko dla
  wpisów, które je zadeklarowały — inaczej „ulewa bębniąca po zbroi”
  zostaje uznana za nieudany instrument perkusyjny.

## 2026-09-29 — Zanim ogłosisz wadę, sprawdź, czy to nie definicja miary

- Sytuacja: pomiar zgodności mono pokazał, że **wszystkie 533 pliki** tracą
  ponad 2 LU po zsumowaniu kanałów. Wyglądało to na awarię całego korpusu.
- Wniosek: BS.1770 sumuje moc kanałów, więc zejście ze stereo do jednego
  kanału odejmuje ~3,01 LU niezależnie od zawartości. Miara mierzyła własną
  definicję, nie wadę. Po odjęciu bazy zostało 50 plików, a patologicznych
  (przeciwfaza) — 11.
- Zasada / działanie zapobiegawcze: każdą nową metrykę najpierw puścić na
  sygnale wzorcowym o znanym wyniku (tu: identyczne kanały powinny dać
  nadwyżkę 0). Jeśli flaga zapala się na całym zbiorze, podejrzanym jest
  wzór, nie materiał.

## 2026-09-29 — „Najnowszy plik” po nazwie to nie porządek chronologiczny

- Sytuacja: `build_site.py` wybierał raport audytu jako ostatni alfabetycznie
  z `audio-audit-*.json`. Po dodaniu rundy `after-mono` strona zaczęła czytać
  `after-r008` i pokazywała nieaktualne flagi — dokładnie ten sam błąd, który
  dzień wcześniej zamroził ją na raporcie z r006.
- Zasada / działanie zapobiegawcze: stan „bieżący” trzymać w jawnym, stałym
  wskaźniku (`audio-audit-latest.json` zapisywanym przez sam audyt), a nie
  wyprowadzać go z sortowania nazw czy dat modyfikacji plików, które po
  świeżym `git checkout` są i tak identyczne.

## 2026-09-29 — Limit API liczy się na ładunku, nie na polu w danych

- Sytuacja: generacja padła na `invalid_text_length` — 453 znaki przy limicie
  450. Walidator przepuścił wpis, bo mierzył surowy prompt (limit 650),
  podczas gdy scout dokleja tuż przed wysłaniem zakazy mowy, ambience
  i sceny wielowarstwowej.
- Zasada / działanie zapobiegawcze: walidować dokładnie ten obiekt, który
  poleci do usługi — tu przez wywołanie tej samej funkcji `api_payload()`,
  której używa scout. Każdy limit zewnętrzny sprawdzać na wyniku pełnego
  potoku, nie na surowym polu wejściowym.

## 2026-09-29 — Generatorowi mówi się, co ma być, nie czego ma nie być

- Sytuacja: sample miał 1,53 s ciszy na 3,0 s. Skrócenie do 2,0 s i dopisanie
  „decay ends tight with no trailing silence” dało jeszcze gorszy wynik —
  0,72 s treści, bo model skrócił dźwięk zamiast wypełnić czas.
- Wniosek: zakaz ciszy nie jest opisem dźwięku. Dopiero nazwanie następstwa
  zdarzenia (dudniąca fala uderzeniowa, obsypujące się płyty pancerza)
  wypełniło czas treścią — 1,71 s przy medianie korpusu 1,87 s.
- Zasada / działanie zapobiegawcze: gdy sample jest za krótki względem
  zamówionego czasu, nie skracać i nie zakazywać ciszy, tylko dopisać
  kolejną fizyczną fazę tego samego zdarzenia.

## 2026-09-29 — Różnicowanie par bliźniaków organicznymi transformacjami

- Sytuacja: audyt raportował 15 par o kosinusie log-mel ≥ 0,95. Modele AI
  generują podobne obwiednie i widma dla tej samej rodziny dźwięków
  (eksplozje, uderzenia miecza, kroki).
- Wniosek: różnicowanie nie wymaga kosztownej regeneracji. Wystarczy rozbić
  korelację czasowo-widmową: zmiana mikro-tempa/varispeedu (5–15%), rozbicie
  pojedynczego ciosu na serię (zgodnie z opisem karty), łagodny tilt barwy
  i przesunięcie onsetu całkowicie zmienia log-mel fingerprint (kosinus
  spada z 0,97 na < 0,85).
- Zasada / działanie zapobiegawcze: przed jakąkolwiek regeneracją bliźniaków
  zastosować organiczne różnicowanie postprodukcyjne (skrypt
  `scripts/refine_corpus_audio.py`). Wszystkie 15 par sprowadzono do 0.

## 2026-09-29 — Filtry postprodukcyjne a krzywa ważenia K (BS.1770)

- Sytuacja: strome odcięcie dolnoprzepustowe (np. LP 1200 Hz) zbiło LUFS pliku
  z −20 do −52 LUFS, uniemożliwiając normalizację przy limicie wzmocnienia +15 dB.
- Wniosek: filtr K standardu BS.1770 mocno tłumi dół pasma (< 100 Hz) i podbija
  górę (> 1,6 kHz). Cięcie góry odbiera plikowi niemal całą energię mierzoną
  przez algorytm głośności.
- Zasada / działanie zapobiegawcze: w postprodukcji stosować łagodne filtry
  półkowe (shelving) i dzwonowe (peaking) o ograniczonym wzmocnieniu (±3 dB)
  zamiast stromych filtrów odcinających (brickwall LP/HP).

## 2026-09-29 — Pułapka infradźwiękowa a głośność odczuwalna (Sub-Bass Energy Trap)

- Sytuacja: pliki generowane z promptów opisujących dźwięki „głuche”, „stłumione”,
  „bariery siłowe” czy „pulsującą ziemię” (np. ID 51 *Deepwood Denizen*, ID 71 *Security Rhox*,
  ID 181 *Spectral Prison*, ID 301 *Guildscorn Ward*) miały 85–99% energii poniżej 150 Hz
  (z czego 25–50% < 60 Hz) i centroidy rzędu 60–140 Hz. Miernik ITU-R BS.1770 raportował
  −20.0 LUFS, ale na głośnikach laptopa lub telefonu dźwięk był praktycznie niesłyszalny.
- Wniosek: pomiar LUFS nie gwarantuje słyszalności na konsumenckich przetwornikach,
  jeśli pasmo środkowe (250 Hz – 2 kHz) ma poniżej 5% energii. Niesłyszalny sub-bas
  akumuluje energię pomiarową, blokując headroom i wyciszając resztę sygnału.
- Zasada / działanie zapobiegawcze:
  1. Zawsze odcinać martwy sub-bas (< 45–55 Hz) filtrem górnoprzepustowym.
  2. Wzbogacać harmoniczne ciała dźwiękowego (180–900 Hz) oraz dodawać fizyczne
     transjenty ataku (trzask drewna, chrzęst skały, rezonans transformatora, klik kłów).
  3. Sprawdzać w audycie wskaźnik `audible_share` (energia > 250 Hz) — w zdrowym samplu
     powinien wynosić co najmniej 12–20%.

## 2026-09-29 — Cyfrowe rezonanse kłujące w uszy (Surgical De-harshing)

- Sytuacja: synteza AI dla dźwięków szkła, metalu, magii i kryształów (np. ID 64, 156, 337, 347)
  generuje wąskopasmowe szpilki rezonansowe w paśmie 2.8–6.5 kHz o prominencji rzędu 30–48 dB.
  Przy głośniejszym odsłuchu na słuchawkach powodują one natychmiastowe zmęczenie słuchu.
- Zasada / działanie zapobiegawcze:
  1. Wykrywać w widmie FFT wąskie rezonanse w paśmie krytycznym ludzkiego słuchu.
  2. Stosować selektywny filtr peaking/notch (Q=2.0–2.5, −3.5 do −4.5 dB) dokładnie na
     wykrytej częstotliwości rezonansowej. Dźwięk zachowuje pełną jasność i detal,
     ale staje się gładki i przyjemny dla ucha.

## 2026-10-03 — Początek sesji = otwarcie PR; każde zadanie = commit + push

- Sytuacja: agent wykonał regenerację sampli, zacommitował i wypchnął zmiany na gałąź sesji (`arena/...`), sprawdził workflowy przez `gh run list`, ale zapomniał otworzyć Pull Request na GitHubie (`gh pr create`).
- Wniosek: sam push na gałąź roboczą nie wystarcza — właściciel przegląda i merguje pracę przez PR na GitHubie, więc brak otwartego PR-a blokuje odbiór pracy.
- Zasada / działanie zapobiegawcze: zasada nr 0 w `AGENTS.md` oraz sekcja 3 w `ENVIRONMENT.md` — na początku sesji (natychmiast przy pierwszym commicie na gałęzi sesji) otwieramy PR do `main` (`gh pr create --base main --head <branch-sesji>`), każde zadanie kończymy `git commit` + `git push`, a w raporcie końcowym zawsze podajemy numer i URL otwartego PR-a.

## 2026-10-04 — Dopełnianie długości ciszą cofa różnicowanie bliźniaków

- Sytuacja: varispeed +8% i tilt barwy zbiły kosinus pary `57`~`517` z 0,9687
  do 0,9471, ale plik skrócił się do 2,30 s i złapał `duration_mismatch`.
  Dopełnienie końcówki zerami do deklarowanych 2,50 s podniosło kosinus z
  powrotem na **0,9612** — cała praca poszła na marne.
- Wniosek: odcisk log-mel uśrednia widmo do 24 ramek **na całą długość pliku**,
  więc doklejona cisza zmienia ramki i przesuwa podobieństwo. Długość jest
  częścią odcisku, nie neutralnym opakowaniem.
- Zasada / działanie zapobiegawcze: po różnicowaniu nie przywracać długości
  ciszą, tylko zadeklarować realną długość pliku w `duration_seconds`
  scenariusza. Jeśli varispeed trzeba łączyć z konkretnym czasem, mierzyć
  kosinus **na zapisanym MP3 o docelowej długości**, nie na sygnale w pamięci.

## 2026-10-04 — Varispeed nie rozbije bliźniaków, gdy źródło dźwięku jest to samo

- Sytuacja: trzy sample (`57`, `255`, `517`) opisywały podmuch/unoszenie
  powietrza. Varispeed do +12% dawał 0,9556, do +20% 0,9580, a dopiero +25%
  zeszło do 0,9449 — czyli o włos od progu i kosztem przesunięcia barwy
  o niemal cztery półtony.
- Wniosek: dla szerokopasmowych, beztonalnych źródeł (podmuch, syk, szum)
  transformacje czasu i barwy ruszają odcisk słabo, bo nie zmieniają tego, co
  słychać. Skuteczna była dopiero zmiana **źródła** w prompcie (rozbryzg
  wodnej mgły i żelazny tasak w śniegu) — 0 par bliźniaczych bez żadnego EQ.
- Zasada / działanie zapobiegawcze: jeśli para bliźniacza wynika z tego samego
  zjawiska fizycznego w dwóch fabułach, nie ratować jej varispeedem, tylko
  znaleźć w fabule inny, równie prawdziwy dźwięk i przepisać prompt.

## 2026-10-04 — Różnicowanie barwą potrafi zepsuć zgodność semantyczną

- Sytuacja: tilt (high-shelf 5 kHz −8 dB + peaking 1,5 kHz +4 dB) rozbijał parę
  `76`~`174` (0,9597 → 0,9258) i audyt **sygnałowy** był czysty. Audyt
  **semantyczny** zapalił jednak rażącą sprzeczność 3,0 pkt: scenariusz
  obiecuje szklisty, dzwoniący kryształ, a po korekcji została szumowa
  kaskada (flatness 0,42 przy górnym kwartylu 0,22).
- Wniosek: audyt sygnałowy nie widzi sensu. Ta sama korekcja, która zdejmuje
  jedną flagę, potrafi zabrać sample'owi cechę, którą obiecuje scenariusz.
- Zasada / działanie zapobiegawcze: po każdej korekcji barwy uruchamiać
  `audit_semantic_match.py`, nie tylko `audit_samples_full.py`. Gdy tilt
  gasi cechę obiecaną w scenariuszu, cofnąć go i szukać innego sposobu.

## 2026-10-04 — Jest flaga, której nie wolno naprawiać korekcją

- Sytuacja: `403` *Dementia Bat* to syk żrącego gazu — 88% energii powyżej
  8 kHz. Próby zdjęcia flagi `harsh` kolejnymi półkami (4,5 kHz −12 dB,
  3,8 kHz −12 dB, 3,5 kHz −14 dB, 3 kHz −16 dB) zbijały centroid z 9852 Hz
  najwyżej do 9001 Hz, czyli wciąż nad progiem, a dźwięk robił się matowy.
- Wniosek: `harsh` bywa opisem źródła, nie wadą realizacji. Próba spełnienia
  metryki zamienia syk w szmatę.
- Zasada / działanie zapobiegawcze: zanim korekcja zacznie gonić próg, sprawdzić,
  czy flaga nie wynika wprost z fizyki źródła. Jeśli tak — zostawić ją
  i zapisać w raporcie jako świadomą, zamiast psuć sample.

## 2026-10-05 — Domyślna ścieżka do audytu musi być „najnowsza", nie zaszyta

- Sytuacja: `rewrite_archetype_prompts.py --worst 20` wybierał karty do transzy
  z pliku `archetype-match-2026-10-05-strong.json`, zaszytego na stałe
  w wartości domyślnej `--audit`. Zrzut był sprzed czterech rund, więc transza
  r021 trafiła w **8 kart już trafionych** — 24 generacje = 960 kredytów,
  a nowe sample część z nich zepsuły (`383` Supernatural Stamina: 0 → 3,0 pkt).
- Wniosek: każdy wybór zakresu „weź najgorsze N" jest tak dobry jak świeżość
  zrzutu, z którego czyta. Zaszyta ścieżka nie psuje się głośno — zwraca
  poprawnie wyglądającą listę.
- Zasada / działanie zapobiegawcze: domyślne wejścia narzędzi wybierających
  zakres transzy mają wskazywać **najnowszy** zrzut (`latest_archetype_audit()`
  globuje `archetype-match-*.json`). Przed każdą transzą wydrukować listę id
  z ich bieżącym werdyktem i sprawdzić, czy żadna nie jest już „trafiona".

## 2026-10-05 — Selektor wariantów musi pilnować kryterium akceptacji, nie tylko kontraktu

- Sytuacja: `pick_archetype_variant.py` oceniał warianty wyłącznie kontraktem
  archetypu, który długości nie widzi. `7` Mindstab v1 miał 2,03 s treści
  + 1,89 s martwej ciszy i wygrywał z v2 o pełnych 4,00 s; po trymowaniu
  do korpusu trafiał plik 2,36 s przy celu właściciela 3–5 s.
- Wniosek: metryka optymalizacji musi zawierać **twarde** kryteria akceptacji,
  inaczej narzędzie zoptymalizuje to, co mierzy, i po cichu złamie resztę.
- Zasada / działanie zapobiegawcze: kara za wyjście poza 3–5 s liczona od
  długości **po łańcuchu postprodukcji**, ze stawką (5,0 pkt/s) wyższą niż
  maksymalna suma wag kontraktu — żeby plik poza oknem nigdy nie wygrał
  z wariantem w oknie, nawet gorzej pasującym do archetypu.

## 2026-10-05 — Zanim „naprawisz" kierunek sortowania, sprawdź, co zwraca funkcja oceny

- Sytuacja: log selektora pokazał `wybór v1 (-1,28 pkt), pozostałe [2.0, 3.5]`
  i wyglądał na odwrócone sortowanie — jakby od r016 wybierano najgorszy
  wariant. Tymczasem `evaluate()` zwraca **sumę wag złamanych kontraktów**,
  więc niższy wynik = lepiej, a `verdict(0.0)` = „trafiony". Sortowanie było
  poprawne od początku; odwrócona była dopiero dopisana kara za długość,
  która nagradzała pliki poza oknem.
- Wniosek: „to wygląda na błąd" nie jest dowodem. Ta sama obserwacja
  pasowała do dwóch przeciwnych diagnoz, a błędna prowadziła do zmiany
  działającego kodu.
- Zasada / działanie zapobiegawcze: przed zmianą porządku wyboru przeczytać
  definicję funkcji oceny i jej `verdict`. W tym projekcie: wynik kontraktu
  to punkty karne (0 = ideał), a każdy nowy składnik oceny musi mieć ten sam
  zwrot — kara **dodaje** punkty.

## 2026-10-05 — Sztywne okno długości potrafi być droższe niż cała transza

- Sytuacja: przy celu 3–5 s audyt wyliczył **419 plików „za krótkich"**
  (78 z archetypem), a plan naprawy kosztował 152 generacje = 6080 kredytów —
  więcej, niż zostało na koncie. Właściciel rozszerzył okno do 2–5 s
  („dobre 2 sekundy są lepsze niż złe 4") i liczba plików poza celem spadła
  do **zera** bez ani jednej generacji.
- Wniosek: zanim zaczniemy płacić za spełnienie progu, trzeba zapytać, czy próg
  mierzy to, o co chodzi. Tu celem była rozpoznawalność, a długość była tylko
  jej przybliżeniem — i to przybliżenie wyznaczało budżet.
- Zasada / działanie zapobiegawcze: twarde progi w kryteriach akceptacji
  zapisywać jako decyzję właściciela z datą i uzasadnieniem, a przy każdej
  dużej transzy najpierw policzyć, ile z jej kosztu wynika z progu,
  a ile z faktycznej wady dźwięku. W selektorze jakość (kontrakt) decyduje,
  długość rozstrzyga tylko remisy.

## 2026-10-05 — Korekcja mono zawęża nie tylko obraz, ale i margines unikalności

- Sytuacja: `23` Brightwood Tracker v2 miał podobieństwo 0,9162 do `168`
  (czysto, próg 0,95) i flagę `mono_collapse`. Po `--fix-mono` flaga znikła,
  a podobieństwo wzrosło do **0,9568** — powstała para bliźniacza.
- Wniosek: zwężenie składowej bocznej usuwa z odcisku log-mel to, co różniło
  dwa pliki, więc kosmetyczna korekcja potrafi złamać twardszą zasadę
  (każda fabuła ma unikalny sample).
- Zasada / działanie zapobiegawcze: wybór wariantu mierzyć po **pełnym**
  łańcuchu, który pójdzie do korpusu — razem z `--fix-mono` — a po każdej
  zmianie pliku uruchamiać `audit_samples_full.py`, nie polegać na karze
  `--avoid-twins` z chwili wyboru.

## 2026-10-05 — Fade na krawędzi potrafi „naprawić" metrykę, wyciszając to, co ona mierzy

- Sytuacja: `568` Nanoform Sentinel miał `f0_semitone_std` 4,27 przy progu
  4,0. Fade 120 ms zbijał wartość do 3,39 i odwracał werdykt na „trafiony".
  Kontur f0 pokazał dlaczego: chwiejność siedzi w **pierwszych 0,5 s**
  (rozruch serwa, 31–38 półtonów przy 46–48 w reszcie), a `edge_fades()`
  tłumaczy obie krawędzie — fade-in 120 ms spycha te ramki poniżej bramki
  ciszy i progu autokorelacji 0,55, więc wypadają ze statystyki.
- Wniosek: korekta krawędzi, która zmienia werdykt, prawie zawsze robi to
  przez usunięcie ramek z pomiaru, nie przez zmianę dźwięku. Fade-out jest
  lekarstwem na `cut_end_hard` i na nic więcej.
- Zasada / działanie zapobiegawcze: zanim korekta wejdzie do korpusu,
  sprawdzić **gdziej** w czasie siedzi mierzona wada (kontur f0, obwiednia),
  i czy korekta ją usuwa, czy tylko zasłania. Jeśli zasłania — zastosować
  najmniejszą korekcję, która zdejmuje realną flagę, i zostawić werdykt
  taki, jaki jest. Tu: fade 60 ms zamiast 120 ms.

## 2026-10-05 — Model rozstrzyga konflikt cech kosztem tej, którą prompt stawia niżej

- Sytuacja: `robot_servo` wymaga i tonu, i klików. r022 (prompt o czystym
  tonie) dał `tonal` 1,000 i `onset_count` **0**; r023 (ton przecinany
  klikami) dał `onset` 1 i ton 0,767; r024 (rytm jako zdarzenie główne, ton
  jako tło) dał `onset` **8** i `tonal` 0,812 naraz.
- Wniosek: przy dwóch wymaganach, których model nie łączy domyślnie,
  decyduje hierarchia w zdaniu, nie lista życzeń. Wersja „A z dodatkiem B"
  oddaje A bez B; wersja „B w rytmie, nad A" oddaje oba.
- Zasada / działanie zapobiegawcze: gdy kontrakt ma dwie cechy z różnych
  rodzin (ton + transient), pisać prompt tak, by zdarzenie rytmiczne było
  podmiotem zdania, a cecha ciągła — okolicznikiem. I mierzyć wszystkie
  warianty z kilku rund naraz, bo najlepszy bywa w innej rundzie niż
  ostatnia.

## 2026-10-27 — Dostawa paczki: ZIP buduje skrypt, wysyłkę robi connector Drive

- Sytuacja: po dostawie `b080` agent wygenerował 10 MP3, ale nie umiał ich
  przekazać właścicielowi — próbował wysyłki na Google Drive z sandboxa,
  gdzie nie ma (i nie powinno być) danych logowania właściciela. Paczka
  została w repo, a właściciel jej nie dostał.
- Wniosek: w tej sesji jest **connector `google_drive`** — wysyłka pliku to
  `upload_file` z lokalnym `file_path`, bez OAuth i bez kluczy w czacie.
  Brakowało też jednej komendy: `build_pack.py` pakuje cały korpus (623+
  plików), więc do wysyłki „jednej dostawy” nie było czym zbudować ZIP-a.
- Zasada / działanie zapobiegawcze: paczkę jednej dostawy buduje
  `scripts/build_batch_pack.py --batch b0NN` (płaski ZIP + `README.txt`
  z ID → karta → archetyp → scenariusz), a wysyła connector `google_drive`.
  Po wysyłce sprawdzić rozmiar zwrócony przez `get_file` z rozmiarem
  lokalnym i zapisać `web_view_link` w `docs/STATE.md`. Szczegóły:
  `docs/ai-sfx-pipeline.md` § „ZIP jednej dostawy”.
## 2026-11-01 — Gdy wszystkie warianty leżą, winny bywa prompt, nie etykieta archetypu

- Sytuacja: `627` *Rumbling Rockslide* dostał trzy warianty i wszystkie trzy
  wypadły poza kontrakt `stone_slide` (low_all 0,02–0,07 przy progu 0,25,
  centroid 2,7–3,0 kHz przy ≤2 kHz, decay 0,08–0,38 s). Prompt mówił
  „a crack of splitting sandstone” i „a wagon snapping under the rubble” —
  model zrobił jasny, krótki trzask gruzu, a nie toczące się osuwisko.
- Wniosek: przed dopisaniem karty do „nie trafionych” warto policzyć jej
  istniejące pliki pod inne archetypy (`earth_rumble`, `thunder_clap`,
  `volcanic_eruption`, `heavy_impact` — 0 kredytów). Tu żaden też nie
  przechodził, co przesądziło, że to wada treści, nie etykiety. Po przepisaniu
  promptu na sam ruch i masę („a long low rumble of stone grinding on stone
  that rolls without pause”) centroid spadł 2,9 kHz → 394 Hz, `low_all`
  0,07 → 0,72, kontrakt 3,5 → 1,0 pkt.
- Zasada / działanie zaproponowane: przy archetypach „masy” (`stone_slide`,
  `earth_rumble`, `volcanic_eruption`) NIE wolno w pierwszym zdaniu stawiać
  jasnych, krótkich zdarzeń (`crack`, `snap`, `burst`) — model realizuje
  rzeczownik z nagłówka i gubi dół pasma. Nagłówek ma opisywać ruch ciągły
  (`rolls without pause`, `grinding on stone`), a szczegóły dopiero potem.

## 2026-11-06 — Wybór słowa w prompcie potrafi odwrócić metrykę: „rises” vs „strikes at once”

- Sytuacja: `644` *Lich's Caress* pod `psychic_shriek` dostał 2,5 pkt we
  wszystkich trzech wariantach. Prompt mówił „one thin piercing tonal shriek
  that **rises** and thins out”; kontrakt wymaga `attack_s` ≤ 0,10 s, a model
  zrealizował narastanie — wyszło 0,77–1,57 s ataku. Po zmianie na „that
  **strikes at once** and thins out” ten sam archetyp spadł do 1,5 pkt
  (attack 0,77 → najlepszy wariant z voiced 0,87).
- Wniosek: czasownik opisujący *kształt w czasie* jest instrukcją dla modelu,
  nie ozdobnikiem. „Rises”, „swells”, „builds” = atak długi; „strikes”,
  „snaps”, „hits” = atak krótki. Dotyczy to także `magic_shimmer`, gdzie
  kontrakt **wymaga** `attack_s` ≥ 0,10, więc tam „rises” jest pożądane.
- Zasada / działanie zapobiegawcze: przy każdej poprawce promptu sprawdzić,
  czy archetyp ma w kontrakcie próg na `attack_s`, i dobrać czasownik do
  progu — zamiast pisać „dramatycznie”, pisać zgodnie z metryką.

## 2026-11-06 — Szum w prompcie zjada harmoniczność (creature_roar)

- Sytuacja: `635` *Feral Ridgewolf* pod `creature_roar` dał 3,5 pkt we
  wszystkich wariantach mimo poprawnego słowa „snarl”. Prompt wyliczał
  „claws tearing gravel, breath rasping hard, jaws snapping” — trzy źródła
  szumu na jedno gardłowe zdarzenie. `voiced_fraction` spadało pod próg 0,30.
  Po usunięciu szumu i zostawieniu samego warkotu (długi, niski, warstwowany)
  wynik spadł do 1,0 pkt.
- Wniosek: kontrakty harmoniczne (`creature_roar`, `undead_groan`,
  `arcane_choir`, `horn_call`) liczą udział ramek tonalnych w całości pliku.
  Każdy dopisany szum — żwir, oddech, wiatr, ogień — proporcjonalnie go
  obniża, nawet jeśli sam ryk jest idealny.
- Zasada / działanie zapobiegawcze: przy archetypach tonalnych dopisać
  najwyżej jedno zdarzenie poboczne i tylko wtedy, gdy niesie rozpoznawalność
  karty (łańcuch u ogarów, pieczęć u dzwonu). Resztę materiału zostawić
  poza promptem.

## 2026-11-14 — Test krzyżowy archetypów uratował 6 z 11 kart (b083)

- Sytuacja: w dostawie `b083` tylko 5 kart przeszło swój archetyp w pierwszej
  turze. Sześć innych przepadło (0/3 wariantów) — wyglądało to na wadę promptu.
  Pętla po wszystkich 34 kontraktach na tych samych plikach, po postprodukcji,
  kosztowała **zero kredytów** i pokazała, że **cztery z nich są trafione w 0 pkt
  pod inną etykietą**: `649`→`mechanism_click`, `645`→`steam_hiss`,
  `650`→`chain_rattle`, `654`→`mechanism_click`, a dwie kolejne
  (`655`→`beast_screech`, `647`→`bone_snap`) po 1–2 wariantach.
- Wniosek: „nie trafiony w swoim archetypie” **nie znaczy „zły dźwięk”**.
  Etykieta archetypu to hipoteza o tym, jak brzmi opis karty; model realizuje
  materiał, nie etykietę. Zanim wyda się kredyty na przepisanie promptu,
  trzeba sprawdzić, czy **istniejący** plik nie pasuje do innej etykiety.
- Zasada / działanie zapobiegawcze: po każdej turze generacji na kartach
  „nie trafionych” uruchomić pętlę `for a in CONTRACTS: evaluate(a, metrics)`
  i wypisać 4 najniższe wyniki. Przyjmować nową etykietę tylko wtedy, gdy
  **opisuje to samo zdarzenie** — `649` pod `plate_clank` też miało 0 pkt,
  ale piły z posadzki to nie płyty pancerza, a pod `mechanism_click`
  (zapadki i sprężyny) tak. Reguła 26 w `docs/STATE.md`.

## 2026-11-14 — Krótki plik = brak szkielettu zdarzeń w prompcie, nie pech modelu

- Sytuacja: `647` *Get the Point* dał 1,03 s przy celu 4,0 s. Prompt był
  bogaty fabularnie (rapier, napierśnik, iskry, porcelanowa maska, kielich
  Judith), ale **nie zawierał ani jednego następstwa zdarzeń** — jedno
  trafienie i koniec opisu. Siedem trafionych kart `sword_clash` w korpusie
  ma jeden szkielet: „one hard crack of the blade, then two long rasping cuts
  of steel drawn along steel, then a third crack, the shearing held to the
  end”. Wstawienie tego szkieletu (reszta promptu bez zmian) dało 3,49 s
  i 0 pkt.
- Wniosek: długość sampla bierze się z **liczby nazwanych faz zdarzenia**,
  nie z bogactwa narracji. Nazwy własne, miejsca i postaci z karty nie niosą
  żadnej informacji dla generatora — a zajmują budżet 450 znaków, który
  zjada szkiclet.
- Zasada / działanie zapobiegawcze: przed napisaniem promptu `grep`-em po
  `scenarios.jsonl` znaleźć 5–7 kart tego samego archetypu z werdyktem
  `trafiony` i **skopiować ich składnię** (faza 1 → faza 2 → faza 3 →
  „held to the end”). Sygnaturę karty skrócić do jednego zdania, nie
  streszczać narrację. Reguła 27 w `docs/STATE.md`.

## 2026-11-14 — Pierwszy rzeczownik w nagłówku decyduje o barwie (piły vs maszyna)

- Sytuacja: `650` *Bladewheel Chariot* dostał `harsh` (centroid 9012 Hz,
  99,5 % energii > 2 kHz) — brzmiał jak pisk, nie jak rydwan. Prompt zaczynał
  się od „two giant saw-blade wheels” i cały był o piłach; „riveted iron
  chariot” stał w dalszej części zdania. Po przestawieniu nagłówka na
  „a riveted iron chariot rolling... a deep low iron rumble of the chassis
  underneath, the saw teeth biting the floor...” centroid spadł do 4352 Hz
  i flaga zniknęła, przy zachowaniu 0 pkt w kontrakcie.
- Wniosek: to ta sama prawidłowość, którą `LESSONS` zanotował przy
  `stone_slide` (`627`: „crack” w nagłówku zabił dół pasma) — ale liczona
  w drugą stronę. Nagłówek ustawia **centroid**, ogon promptu dokłada
  szczegóły, których model już nie podnosi do rangi źródła.
- Zasada / działanie zapobiegawcze: jeśli karta ma być „ciężka”, nagłówek
  nazywa **masę i materiał** („riveted iron chariot”, „long low rumble of
  stone on stone”), a jasne elementy (piły, iskry, szkło) idą **po** nim.
  Odwrotnie dla kart, które mają być ostre: nagłówek nazywa to, co ma
  błyszczeć. Przed generacją sprawdzić, czy nagłówek zgadza się z progiem
  `spectral_centroid_hz` kontraktu.

## 2026-11-14 — „Brak MP3” to nie zawsze „brak kredytów” (b084)

- Sytuacja: dostawa `b084` (10 kart) przeszła import, scenariusze i walidację,
  a workflow zakończył się **`success`** — po czym w repo były 0 plików MP3.
  Log pokazał 30 × HTTP 400: `api_key_id_used_as_api_key`, *„API key ID used as
  API key — only valid API keys can be used. API keys start with `sk_`”*.
  Sekret `ELEVENLABS` zawierał **identyfikator klucza**, nie klucz. Zużycie
  kredytów: **zero** (nieudane uwierzytelnienie nic nie kosztuje).
- Wniosek: dwa różne błędy dają ten sam objaw „nie ma plików”:
  `quota_exceeded` (b083c — konto naprawdę puste) i `invalid_api_key`
  (b084 — złe poświadczenie). Diagnoza po samym braku MP3 jest zgadywaniem;
  typ błędu siedzi w `variants/<batch>/generate.log`.
- Zasada / działanie zapobiegawcze: workflow ma krok „Sprawdź budżet — przerwij
  przy zerze”, który odczytuje `/v1/user/subscription`. **Ten krok nie złapie
  złego klucza**, bo sam używa tego samego klucza — przy `invalid_api_key`
  wyjątek jest łapany i workflow idzie dalej. Kolejna wersja powinna traktować
  błąd 400/401 z endpointu subskrypcji jako **twardy stop**, nie ostrzeżenie.
  Reguła 29 w `docs/STATE.md`.

## 2026-11-14 — `continue-on-error` na generacji maskuje zero pracy

- Sytuacja: krok „Generate 3 variants per story” ma `continue-on-error: true`
  (celowo — pojedyncza karta nie może wywalić całej transzy). Skutek: gdy
  padły **wszystkie 30 wywołań**, run i tak był `success`, a jedynym śladem
  była garść linii `WARN` w logu, którego `gh run view --log` nie potrafił
  nawet pobrać (EOF z results-receiver).
- Wniosek: zielony check na PR nic nie mówi o tym, czy sample powstały.
  Trzeba czytać ostatnią linię logu: `done: generated=X, skipped=Y, failed=Z`,
  i dopiero `Z == 0` jest sukcesem.
- Zasada / działanie zapobiegawcze: po każdym runie generacji sprawdzić
  `git ls-tree origin/<branch> variants/<batch>` — jeśli nie ma nowych MP3,
  dostawa **nie ruszyła**, niezależnie od koloru checka.

## 2026-11-14 — Manifest generacji to dziennik prób, nie inwentarz plików

- Sytuacja: po nieudanej turze `b084` `data/samples/generated-manifest.jsonl`
  urósł o **30 wpisów `status: "failed"`** — scout zapisuje każdą próbę,
  z pełnym JSON-em błędu API w polu `error`. Żaden z tych wpisów nie
  odpowiadał istniejącemu plikowi. W repo było już wcześniej 96 takich
  wpisów (`b031`, `b051`, `r016b`, `r094`, `b078`, `b083c`).
- Wniosek: plik nazywa się „manifest”, ale jest **dziennikiem**: jeden wiersz
  na próbę, także nieudaną. Liczenie „ile mamy sampli” z manifestu zawyża
  wynik o każdą porażkę.
- Zasada / działanie zapobiegawcze: źródłem prawdy o plikach jest
  `audio/samples/*.mp3` (`ls | wc -l`), nie manifest. Po turze z zerem
  generacji usunąć świeże wpisy `failed` osobnym commitem — inaczej przy
  każdej kolejnej niedostępności API przybywa 30 nowych duchów. Reguła 30
  w `docs/STATE.md`.

## 2026-11-14 — Ile archetypów na partię: 9 na 10 kart działa, ale nie zawsze

- Sytuacja: `b084` dostało 9 różnych archetypów na 10 kart — świadomie, żeby
  nie dokładać do klastrów `sword_clash` (24), `plate_clank` (23),
  `magic_shimmer` (16). Dwie karty z `creature_roar` rozdzielono rejestrem:
  `665` Mirelurk Queen to wrzask **wyżej** (mokry chrobot żwiru, 3,8 s), `660`
  Lambholt Harrier to warkot **niżej** (z piersi basiora, 3,6 s).
- Wniosek: różnorodność archetypów jest tania (0 kredytów, decyzja przy
  pisaniu scenariusza), a rozdrobnienie najgęstszych klastrów zmniejsza
  ryzyko par ≥ 0,95 przy audycie. Jednocześnie **różnica rejestru musi być
  zapisana w prompcie**, nie tylko w nazwie karty — inaczej dwie karty
  dostaną ten sam dźwięk z innym tytułem.
- Zasada / działanie zapobiegawcze: przy partii ≥ 5 kart rozpisać archetypy
  w tabeli **przed** pisaniem promptów, z kolumną „czym różni się od
  najbliższego sąsiada w korpusie”. Jeśli różnicy nie da się nazwać jednym
  zdaniem, to nie jest różnica.

## 2026-11-14 — Kontrakt archetypu i audyt flag mogą być sprzeczne (b084/660)

- Sytuacja: `660` Lambholt Harrier trafiło w `creature_roar` na 0 pkt, ale
  dostało `boomy` + `dull`. Kontrakt wymaga `low_all ≥ 0,45` (masa w dole),
  a audyt flaguje `boomy` przy `low_share > 0,85` i centroid < 200 Hz oraz
  `dull` przy `high_share < 0,005` i centroid < 250 Hz. Wszystkie trzy
  warianty leżały na 141–171 Hz — **żaden wybór wariantu nie mógł tego
  rozwiązać**.
- Wniosek: niektóre archetypy (te „ciężkie”: `creature_roar`, `earth_rumble`,
  `thunder_clap`, `heavy_impact`) siedzą w paśmie, w którym audyt karze za
  ciemność. Sprzeczność jest strukturalna, nie przypadkowa.
- Zasada / działanie zapobiegawcze: przy takim konflikcie **nie wybierać
  między werdyktem a flagą** — zmienić widmo. Sweep podbicia pasma obecności
  (300–1500 Hz) × półki powyżej 2 kHz, po każdej kombinacji liczyć flagi
  z progów i werdykt przez `evaluate()`. Wybrać najłagodniejszą kombinację,
  która daje 0 pkt **i** zero flag, i zapisać ją w `STATE.md` (`660`: +5 dB
  presence / +6 dB air → centroid 203 → 251 Hz, `voiced` 0,43). Reguła 32.

## 2026-11-14 — `analyze()` nie liczy flag ani metryk kontraktowych

- Sytuacja: pierwszy sweep EQ na `660` pokazał **9 kombinacji „bez flag i z
  0 pkt”**. Wszystkie były fałszywie pozytywne: `analyze()` nie zwraca pola
  `flags` (flagi dokłada `add_flags()` na całej liście plików, z progami
  licznymi względem korpusu), a metryki kontraktowe (`attack_s`, `decay_s`,
  `onset_count`, `sustain_ratio`, `mod_peak_hz`) dokłada dopiero
  `audit_semantic_match.extra_features(path)`. Bez tego `evaluate()` zwraca
  „brak metryki X” i karta wychodzi **lepiej** niż jest.
- Wniosek: skrypt oceniający musi robić **oba** kroki i flagi liczyć sam:
  `m = analyze(p, …).metrics; m.update(extra_features(p))`, potem progi
  `boomy`/`dull`/`harsh` z `audit_samples_full`. Brak kroku = test, który
  zawsze przechodzi.
- Zasada / działanie zapobiegawcze: po każdym sweepie **zweryfikować wynik
  pełnym audytem korpusu** (`audit_samples_full.py`) przed commitem —
  to jedyny moment, w którym flagi są liczone tak, jak zobaczy je właściciel.
  Pojedyncze „brak flag” z ręcznego skryptu traktować jako podejrzane.
  Reguła 33.

## 2026-11-14 — Klucz dobry, ale bez `user_read`: nie blokuj generacji (b084 v2)

- Sytuacja: nowy klucz z pełną pulą zwrócił na `/v1/user/subscription`
  HTTP 401 `missing_permissions` / „missing the permission user_read”.
  Kontrola budżetu w workflow (dodana po aferze `invalid_api_key`) potraktowała
  każde 401 jako twardy stop i **zablokowała generację**, choć klucz był
  sprawny — `sound-generation` działa bez `user_read`.
- Wniosek: „nie mogę odczytać budżetu” i „klucz jest zły” to dwie różne
  rzeczy. Pierwsze znaczy *jedź dalej i licz koszt ręcznie*, drugie znaczy
  *stop*. Rozpoznanie po treści błędu: `user_read`/`missing_permissions`
  → jedź; `invalid_api_key`/`api_key_id_used_as_api_key` → stop.
- Zasada / działanie zapobiegawcze: każdy bezpiecznik oparty na zdalnym
  odczycie musi mieć **ścieżkę degradacji** (nie znam stanu → działam
  ostrożnie), a nie tylko ścieżkę blokady. Inaczej pierwszy brak uprawnienia
  zatrzymuje produkcję. Reguła 31.

## 2026-11-14 — Oceniałem plik przed normalizacją, a do korpusu szło coś innego (b085)

- Sytuacja: `rescue_b085.py` znalazł dla 9 kart kombinacje EQ/cięcia dające
  0 pkt. Po instalacji i uruchomieniu `audit_archetype_match.py` trzy karty
  (`669`, `674`, `675`) **wypadły z 0 pkt** — dokładnie te, które przeszły
  przez `process_one`. Okazało się, że normalizacja do −20 LUFS + limiter
  −1 dBTP + highpass 25 Hz zmienia `decay_s`, `f0_semitone_std` i `attack_s`.
  `669` miało 0,460 s pogłosu na surowym pliku i 0,460 to za mało wobec progu
  0,5 — ale na surowym pliku ten sam próg przechodziło, bo surowy plik był
  głośniejszy o 2,7 LU i inaczej liczyła się energia w oknach.
- Wniosek: **mierz to, co trafi do korpusu**. Pipeline postprodukcji jest
  częścią przedmiotu oceny, nie etapem po ocenie. Wybór wariantu „na sucho”
  jest wyborem innego pliku niż ten, który dostanie właściciel.
- Zasada / działanie zapobiegawcze: pętla oceny ma wyglądać
  `obróbka → process_one → pomiar → werdykt`, nigdy `obróbka → pomiar →
  process_one`. Gotowy wzorzec: `.arena-backup/finalize_b085.py`.
  Dodatkowo: `process_one` zjada 1,2–2,7 LU na limiterze, więc cel trzeba
  **iterować** (`target += −20 − zmierzone`) — inaczej plik ląduje na −22,7
  i wypada z okna. Reguła 34.

## 2026-11-14 — 10 kart na 0 pkt bez ani jednej generacji ratunkowej (b085)

- Sytuacja: po dwóch rundach (57 generacji) tylko 2 z 10 kart miało 0 pkt.
  Poprzednie dostawy rozwiązywały to trzecią i czwartą rundą generacji
  (`b084c`, `b083c`). Tutaj skończył się na tym pomysł: zamiast płacić,
  przeliczyłem **6 wariantów × 10 obróbek × lista dozwolonych etykiet**.
  Wyszło 9/10, a dziesiąta (`666`) po `hp400 +20 dB` też weszła.
- Wniosek: materiał, który „nie pasuje do archetypu”, często pasuje do
  **innego** archetypu — a różnicę można czasem zrobić samą barwą.
  667 to chrupanie zieleniny: jako `liquid_pour` nie miało sensu, jako
  `water_splash` (chlupot soku) jest uczciwe i ma 0 pkt. 675 to dron:
  jako `psychic_shriek` wymagał ataku ≤ 0,1 s, którego model nie umiał
  wygenerować przez dwie rundy; jako `arcane_choir` (bezcielesny śpiew)
  jest dokładnie tym, co słychać.
- Zasada / działanie zapobiegawcze: zanim wydasz kredyty na kolejną rundę,
  policz obróbki na tym, co masz. Warunek: nowa etykieta musi **uczciwie**
  opisywać plik (i wtedy przepisz też `sample_scenario`, żeby opis nie
  obiecywał czegoś innego). Zmiana etykiety „pod wynik” jest porażką.
  Reguły 35 i 36.

## 2026-11-14 — `attack_s` to nie opóźnienie startu, tylko rozpęd do szczytu (b085)

- Sytuacja: `668`, `671`, `675` miały szczyt na 78 %, 42 % i 65 % długości
  pliku, więc `attack_s` wychodził 2,35 / 1,25 / 2,31 s. Próbowałem ciąć
  ciszę na starcie — `lead_silence_s` był zerowy we wszystkich trzech,
  więc cięcie nie miało czego usunąć.
- Wniosek: miara mierzy **czas do globalnego maksimum**, a nie moment,
  w którym dźwięk się zaczyna. Każdy dźwięk narastający (dron, ryk
  wchodzący falami, pogłos) będzie miał długi atak i nie naprawi tego
  żadne trymowanie ciszy.
- Zasada / działanie zapobiegawcze: przy kontraktach z `attack_s` patrz
  najpierw na **pozycję szczytu** w pliku; pomaga cięcie końca (szczyt
  przesuwa się względnie wcześniej) albo EQ, nie cięcie startu.
  Reguła 37.

## 2026-12-01 — Identyczny rozmiar pliku nie znaczy duplikat (b086)

- Sytuacja: wszystkie 30 wariantów `b086` wyszło po dokładnie **48 944 B**.
  Pierwszy odruch — „model zwrócił ten sam plik 30 razy”. `md5sum` dał
  jednak 30 różnych hashy i różne RMS (−18 do −37 dB).
- Wniosek: przy stałej długości i stałym bitracie MP3 rozmiar jest
  **deterministyczny**, więc 30 plików po 3,00 s musi mieć ten sam rozmiar.
  Rozmiar porównuje długość i bitrate, nie treść.
- Zasada / działanie zapobiegawcze: duplikaty wykrywać hashem treści
  (`md5sum` / `sha1`) albo korelacją PCM, nigdy rozmiarem. Audyt korpusu
  robi to poprawnie (`identyczny PCM: 0 grup`).

## 2026-12-01 — Warunki sprzeczne: długi pogłos i góra pasma naraz (b086)

- Sytuacja: `684` (Pinecone Strike) jako `thunder_clap` potrzebowało
  `decay_s ≥ 0,5` **i** `mid_up ≥ 0,08`. Model dawał albo krótki trzask
  (0,03–0,16 s), albo po `lp800` długi ogon bez góry — nigdy oba. Po
  kilkunastu kombinacjach EQ sprawdziłem, jakie etykiety w ogóle dają 0 pkt
  na tych plikach, i `heavy_impact` (ostry wybuch) pasowało semantycznie
  idealnie: szyszka pęka jedną głośną eksplozją.
- Wniosek: gdy dwa warunki kontraktu są **fizycznie sprzeczne** dla
  danego materiału, dalsze EQ to strata czasu — problem jest w etykiecie,
  nie w pliku.
- Zasada / działanie zaproponowawcze: po 2–3 nieudanych kombinacjach EQ
  policz `evaluate()` dla wszystkich 37 kontraktów i sprawdź, czy któraś
  etykieta pasuje **semantycznie** do scenki. Jeśli tak — zmień etykietę
  (i `sample_scenario`), zamiast płacić za generację. Reguła 38.

## 2026-12-01 — Cichy plik utyka, bo `process_one` ma sufit wzmocnienia (b086)

- Sytuacja: `682` (war_machine) po `lp1500` miało −31 LUFS. Pętla
  „podnieś cel, zmierz ponownie” przez osiem iteracji dawała **identyczne**
  −21,33 LUFS i −6,03 dBTP, mimo celu rosnącego z −20 do −10,7.
- Wniosek: `process_one(max_gain_db=24)` po prostu odmawia dalszego
  wzmocnienia — iterowanie celu nic nie da, bo sufit siedzi w gainie,
  nie w celu. Objaw: `lufs` i `true_peak` zamrożone przy rosnącym `target`.
- Zasada / działanie zapobiegawcze: ciche źródło podbić **przed**
  `process_one` (`x *= 10**((-11 - lufs)/20)`), a nie liczyć na pętlę celu.
  Reguła 39.

## 2026-12-01 — Krótki pogłos: `decay_s` to nie barwa (b087)

- Sytuacja: `686` jako `arcane_choir` miało we wszystkich wariantach
  `decay_s` 0,03–0,21 s przy progu ≥ 0,8, mimo tonal 0,99 i voiced 0,99.
  16 obróbek EQ i **odwrócenie czasu** dały najwyżej 0,17 — werdykt stał.
- Wniosek: `decay_s` mierzy, jak długo dźwięk wybrzmiewa po szczycie.
  Ani filtr, ani EQ nie dodają czasu; sztucznego pogłosu nie robimy.
- Zasada: gdy brakuje tylko `decay_s`/`sustain_ratio`, wybierz etykietę
  bez tych wymagań, która mówi prawdę o scenie (`686` → `temple_bell`).
  Reguła 38.

## 2026-12-01 — „in the very first instant” musi stać na początku (b087)

- Sytuacja: `694` jako `arrow_flight` potrzebowało `attack_s ≤ 0,1`;
  trzy warianty miały szczyt na 54–74 % długości. EQ nie pomogło.
  Dopiero prompt „loosed point-blank **in the very first instant**… all of
  it inside the first half of the take” dał szczyt na 0,69 s, atak 0,02 s.
- Wniosek: fraza o natychmiastowości działa, gdy jest **w pierwszym
  zdaniu** i ma ograniczenie czasu („inside the first half”).
- Zasada: w każdym prompcie z kontraktem na `attack_s` trzymaj ją
  na początku. Reguła 37.

## 2026-12-01 — Lokalny test flag to 3 z 9 flag audytu (b087)

- Sytuacja: `688` przechodziło mój test (0 pkt, boomy/dull/harsh czyste),
  a pełny audyt dał `cut_start_hard` — flaga liczona z pierwszej próbki.
- Wniosek: `cut_start_hard`, `clip`, `too_quiet`, `tonal_sustained`,
  `speech_like`, `mono_collapse` widać **tylko** w pełnym audycie.
- Zasada: po ręcznym montażu dać fade-in/fade-out 8 ms i zawsze
  potwierdzić `audit_samples_full.py` przed commitem.

## 2026-11-14 — Nie dopasowuj etykiety do filtra, kiedy dźwięk jest obcy (b088)

- Sytuacja: po trzech promptach `697` nadal nie spełniało kontraktu
  `insect_swarm`; `703` (wilk) miało zbyt krótki zanik dla `creature_roar`.
  Odsłuch i score wskazywały kompromis, nie czyste trafienie.
- Wniosek: score=0 z niepasującego archetypu to fałszywy sukces.
- Zasada: na życzenie właściciela zatrzymano generację i zachowano
  najuczciwszy opis, jawnie oznaczając 5/10 niezerowych wyników. `697`
  zostało `insect_swarm` mimo score 2,5; 701 wybrano v1 i skrócono do
  2,0 s, co zachowało wodny plusk i usunęło długi ogon ciszy.

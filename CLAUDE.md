# Business of Fitness (Dragi Pantović)

Ovo je radni prostor za izgradnju Dragijevog biznisa kao online fitnes trenera na balkanskom tržištu. Sve se vrti oko materijala iz B.O.F. (Business of Fitness) mentorship programa kod Svena Agića i kako ih primeniti na Dragijev brend.

## O projektu

- **Ko:** Dragi Pantović, online fitnes trener iz Novog Sada. Lična transformacija (loše navike, višak kilograma, pa preokret: 90 → 74 → 77 kg) je osnova brenda. Paralelno radi kao junior programer.
- **Brend:** 👑 Routine King | Dragi Pantović Fitness. Username `coach_dragi` na Instagramu i TikToku (ranije DPX Fitness, @dpxfitnes, jedno S). Vizuelni identitet je u `moj-brend/Routine King Design.md` i to je izvor istine za dizajn.
- **Tržište:** ex-Yu / Balkan, srpski jezik. Ciljna grupa: muškarci i žene 25 do 35 godina sa više propalih pokušaja (planovi, treneri), kojima treba rutina, a ne zaokret za 180 stepeni. Žene trenutno imaju najveću interakciju.
- **Filozofija:** male promene kroz duži period, 1% bolje, maraton a ne trka. Manji broj visoko motivisanih klijenata, selekcija kroz sales callove.
- **Mentor:** Sven Agić (@businessoffitnesss), B.O.F. Mentorship Program, sada na Skoolu: https://www.skool.com/fitness-business-university/about. Prodaju u programu vodi Lovro Varga, gosti su Aestus (računovodstvo) i BRKZ Media (snimanje).
- **Poruka brenda:** "Gradimo zdrave rutine korak po korak, jednom za svagda." Catchphrase: "Tvoj put, tvoj tempo." Karakter: poverenje, disciplina, smirena sigurnost; premium, ali pristupačno.

## Cilj i trenutni prioriteti

**Glavni cilj:** izgraditi održiv online coaching biznis pod brendom Routine King na srpskom tržištu, uz manji broj visoko motivisanih klijenata, paralelno sa poslom programera.

> OTVORENO: Dragi još nije upisao konkretne brojeve (broj aktivnih klijenata, mesečni prihod, rok, ciljni paket i cena). Kad zatreba odluka koja od toga zavisi, pitaj ga, ne pretpostavljaj.

**Trenutni prioriteti** (iz OWN Analize profila, OWN Marketing Calla i Routine King Design):

1. **Završiti rebranding profila** sa DPX Fitness na Routine King: ime, bio sa jasnom ciljnom grupom (ljudi sa više propalih pokušaja), profilna fotografija lica.
2. **Highlightovi** po redu: Ja, Klijenti, Moj trening, Moja ishrana, Moja rutina, 1% bolji. Napraviti ih odmah, i kad su prazni. Ikonice po `moj-brend/Routine King Design.md`, sekcija 6.
3. **Tri pinovane objave:** social proof / case study, My Story (kako je Dragi postao Routine King, isključivo njegov progres), My Offer (ponuda).
4. **Redovan sadržaj** po Svenovom sistemu (mesečni plan, skripte, dan za snimanje), sadržaj ciljan na publiku, ne generički fitnes. Uz to 2 do 3 dobra edukativna videa ili karusela mesečno ("myth busting", dokazi).
5. **Prodaja i onboarding:** DM i sales call proces iz `calls/sales-calls/`, upitnik pre uplate (`POČETNI SET UP`), planovi treninga preko Plan Treninga Bota (`claude/handoff.md`).

## Struktura foldera

```
BUSINESS OF FITNESS/
├── CLAUDE.md                  ovaj fajl
├── teorija/                   predavanja iz kursa, po modulima
│   ├── 1-biznis-i-pravo/      lični brend, cene (low/mid/high ticket), delegiranje, obrt/firma, troškovi, podsticaji (pravo važi za HR)
│   ├── 2-marketing-i-sadrzaj/ content strategija, short form struktura, story, organizacija contenta, proces kupovine, popusti, BRKZ PDF
│   ├── 3-onboarding-i-vodjenje-klijenata/  početni setup, praćenje napretka, video korekcije, chat/DM, sezonski pristup
│   ├── 4-trening/             baseline plan, programiranje 1 i 2, splitovi, slabe tačke, kućni trening, leđa, trudnoća, ciklus
│   ├── 5-ishrana/             plan ishrane, pomoćni alati, recovery/reverse/korekcije
│   └── 6-LEAD GEN AND SALES/  modul 6: generisanje leadova i prodaja (SCA - UVOD, MINDSET U PRODAJI, DIRECT MARKETING LEAD GENERATION, TIPOVI OSOBA U PRODAJI, SALES FUNNEL-i, STORY FUNNELS, LEAD TRACKING...)
├── calls/                     transkripti praktičnih poziva
│   ├── client-calls/          slaganje programa uživo, slučajevi (Hashimoto i IR, trudnoća)
│   ├── marketing-calls/       niše, analize profila
│   ├── sales-calls/           DM razgovori, leadovi, prigovori, pitch
│   └── qa/                    Q&A sesije i Problem Call
├── webinari/                Svenovi webinari (INTRO WEBINAR: Online coaching 101)
├── izazovi/                   Client Challenge, Marketing Challenge
├── moj-brend/                 Dragijevi lični materijali: Routine King Design, OWN Analiza Profila, OWN Marketing Call
└── claude/                    interni dokumenti za Claude: MASTER REFERENCA, handoff, bot promptovi, UPGRADE-NOTES
```

Materijali su u izvornom obliku na hrvatskom (Sven je iz Zagreba). Pravni i poreski dokumenti važe za Hrvatsku, za Srbiju samo kao orijentir.

## Ključne reference

- **`claude/MASTER REFERENCA - BOF MATERIJALI.md`**: usmerivač po temi i ključnoj reči. Služi SAMO da nađeš pravi dokument. Nikad ne odgovaraj iz same reference: otvori izvorni dokument ceo i odgovaraj iz njega.
  - Napomena: referenca je pisana pre ovog foldera i koristi stare nazive bez podfoldera. Nazivi fajlova su isti, osim:
    - datumi sa kosom crtom su zamenjeni crticom (npr. `Sales Call 12/7/2026` je sada `calls/sales-calls/Sales Call 12-7-2026.md`, `26/7/2026 Q&A` je `calls/qa/Q&A 26-7-2026.md`, `10/29/2026 Problem Call` je `calls/qa/Problem Call 10-29-2026.md`)
    - uklonjeni su znakovi koje Windows ne dozvoljava: `KAKO REGISTRIRATI DJELATNOST.md`, `LOW, MID ILI HIGH TICKET PONUDA.md`, `RECOVERY, REVERSE, KOREKCIJE.md`
  - Umesto project_read/project_search koristi lokalnu pretragu (Grep/Glob) kroz ceo folder.
  - Referenca je sa stanjem od 2. 10. 2026. i NE pokriva noviji materijal. Ove fajlove nađi direktno dok se ne dodaju u oba indeksa:
    - `calls/client-calls/2026-10-13 Client Call.txt`
    - `calls/marketing-calls/2026-11-18 Analiza Profila Call.txt`
    - `calls/marketing-calls/2026-11-30 Analiza Profila Call Tihomir.md`
    - `calls/qa/Problem Call 10-29-2026.md`
    - `calls/qa/QandA VEOMA VAZNO I CLIENT CALL TIHOMIR.md`
    - `moj-brend/OWN Analiza Profila.md`, `moj-brend/OWN MARKETING CALL.md`, `moj-brend/Routine King Design.md`
    - `claude/handoff.md`, `claude/plan-treninga-bot-prompt.md`
  - Transkripti su sirovi Whisper zapisi (greške u prepoznavanju, kratki redovi). Čitaj ih kao govor, ne citiraj doslovno klijentima.
- **`claude/handoff.md`**: pravila za Plan Treninga Bot (JSON izvoz planova treninga za Dragijev trening dizajner). Pročitaj ga ceo pre svakog rada na planu treninga, posebno sekciju 10 (naučene ispravke formatiranja). Handoff je pisan bez dijakritika i koristi staro ime DPX Fitness, ali JSON za dizajner MORA imati dijakritike (č, ć, š, ž, đ). `claude/plan-treninga-bot-prompt.md` je kratki sistemski prompt tog bota.
- **`claude/BOT-PROMPT.md`**: aktuelna JSON šema plana treninga. `BOTPROMPT_WORKOUT.md` je starija verzija, zamenjena.
- **`moj-brend/Routine King Design.md`**: boje (navy, zlatna, krem), fontovi (Playfair Display), kruna kao glavni motiv.

## Pravila stila (obavezno)

- Odgovaraj Dragiju uvek na **srpskom, ekavica**. Svi fajlovi i dokumenti za klijente takođe na srpskom ekavici: "nedelja" ne "tjedan", "vežba" ne "vježba", "ishrana" ne "prehrana", "ponedeljak" ne "ponedjeljak", "levo" ne "lijevo", "celo" ne "cijelo". Svenovi materijali su na hrvatskom, ali Dragijevi klijenti su srpsko tržište.
- **Nikad em dash (dugu crtu).** Koristi zarez, dve tačke, običnu crticu "-" ili preformuliši rečenicu.
- Fitnes termini mogu na engleskom (RPE, deload, full body, hip thrust...). Inače jednostavan, svakodnevni jezik, bez formalnih anatomskih i naučnih termina.
- Tekstovi za klijente (PDF, Excel, JSON): klijent u drugom licu jednine ("uradi", "javi mi"), Dragi u prvom licu ("ja odlučujem o deloadu"). Nikad bezlična forma tipa "javiti treneru".
- Uvek latinica, nikad ćirilica.
- Formati u materijalima za klijente: decimalni zarez i tačka za hiljade (84,6 kg; 5.200 koraka), jedinice sa razmakom (30 min), srpski navodnici „ovako“.
- Heštegovi uvek jednom rečju, bez razmaka.
- Dragi voli pun kontekst pre izvršenja: ako nešto ključno fali (transkript, podatak o klijentu), prvo pitaj.

## Principi programiranja treninga (Dragijevi)

- Volumen je namerno nizak, default 2 serije x 8-12 ponavljanja; više samo kad svesno prioritizuje mišićnu grupu.
- Složeni pokreti prvo, zatim naizmenično gornji i donji deo tela u full body strukturi.
- Dupla progresija (RPE 7 pa 8), nijedna serija preko RPE 8.
- Konzervativna procena opterećenja na startu. Deload odlučuje trener, ne klijent.
- RPE klijentu: "Možeš li još jedno ponavljanje sa dobrom tehnikom?"
- Fiksan broj treninga nedeljno (nikad "2 ili 3"), novi program na 10 do 16 nedelja, dosada nije razlog za menjanje vežbi.
- Dragi ne prima klijente za trening kod kuće, osim izuzetaka koje sam odobri (npr. Strahinja u handoff-u).
- Ako se Svenova teorija u handoff-u razlikuje od ovih principa (npr. RPE 9 u duploj progresiji), važe Dragijevi principi.

## Git

Folder je git repozitorijum, povezan sa GitHubom: https://github.com/dragiPan/business-of-fitness (grana `main`). Posle veće izmene (novi materijali, dopuna MASTER REFERENCE, novi brend dokument) napravi commit sa kratkim opisom na srpskom.

**Novi pozivi i transkripti:** kad Dragi doda novi poziv, uvek ga obradi do kraja (sređen `.md`, oba indeksa u MASTER REFERENCI), napravi commit i odmah ga pošalji na GitHub (`git push`), bez posebnog pitanja. Dragi je to tražio kao stalno pravilo, da claude.ai projekat uvek ima najnovije materijale.

## Rad sa novim materijalima

Kad Dragi doda nove transkripte ili predavanja, stavi ih u odgovarajući podfolder, pregledaj samo nove fajlove i dopuni oba indeksa u MASTER REFERENCI.

Whisper na tišini sam izmišlja redove ("Hvala što pratite kanal.", nizovi "Hvala.", "Ok." i slično). Kad Dragi traži da se transkript sredi: prebaci ga u `.md` u formatu ostalih transkripata ("Whisper transcript:" pa prazan red između rečenica), izbaci te redove, duži deo tišine označi sa `[...]`, obriši `.txt` (ostaje u git istoriji) i ažuriraj naziv u MASTER REFERENCI. Sam govor ne prepravljaj.

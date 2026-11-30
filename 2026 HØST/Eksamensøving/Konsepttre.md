# Statistikk fra bunnen av: konsepttre (ISTX100Y)

Alle begreper fra formelarket og emnestoffet, som noder. Hver node sier hva du må kunne først, hva den betyr, og hva den åpner for.

## Slik leser du treet

- Hver node har et nummer (f.eks. 4.3). **Trenger:** nodene som må sitte først (over). **Åpner for:** nodene som bygger på den (under).
- Strengt tatt er dette en graf, ikke et rent tre: noen noder har flere foreldre (t-testen trenger både normalfordelingen og estimering). Derfor lister jeg alle foreldrene.
- Gå i nummerrekkefølge. Hver node bruker bare noder med lavere nummer, så du kan aldri støte på noe du ikke har sett.
- Eksemplene er laget slik at tallene kan regnes for hånd.

## Kartet

```
0 Startpunkt: Σ, areal under kurve
└─ 1 DATA: populasjon/utvalg → datatyper → figurer → snitt/median → spredning (n−1) → korrelasjon → minste kvadrater
└─ 2 SANNSYNLIGHET: utfall → addisjon → kombinatorikk → betinget → uavhengighet → total sannsynlighet → Bayes
   └─ 3 STOKASTISKE VARIABLER: diskret/kontinuerlig → E(X) → Var(X) → regneregler → simultanfordeling → Cov → summer
      └─ 4 FORDELINGER: uniform → binomisk → geometrisk | Poisson → eksponential → levetid/Weibull | normal → CLT → tilnærminger
         └─ 5 INFERENS: estimator → standardfeil → konfidensintervall → hypotesetest → p-verdi → feiltyper/styrke
            └─ 6 REGRESJON: modell → estimering → SE/KI/test → R² → residualer
```

---

## 0. Startpunkt

### 0.1 Summetegnet Σ

**Trenger:** ingenting. **Åpner for:** alt.

Σ er en forkortelse for «legg sammen». `Σᵢ₌₁ⁿ xᵢ` betyr x₁ + x₂ + … + xₙ: gå gjennom observasjon 1 til n og summer. Eksempel: x = 2, 4, 4, 5, 10 gir Σx = 25. Nesten alle formler i faget er varianter av samme mønster: gjør noe med hver observasjon, summer, og del på noe.

### 0.2 Areal under en kurve (integral)

**Trenger:** ingenting. **Åpner for:** 3.2, alle kontinuerlige fordelinger.

∫ er Σ for kontinuerlige ting: summen av uendelig mange uendelig smale søyler, altså et areal. Du trenger nesten aldri å regne integraler selv (formelarket og Python gjør det), men du må se sannsynlighet som areal under en kurve. Totalt areal under en tetthet er alltid 1.

---

## 1. Data: beskriv det du har sett

### 1.1 Populasjon og utvalg (hele faget i én idé)

**Trenger:** 0.1. **Åpner for:** 1.2 og hele del 5.

**Populasjonen** er alt vi vil si noe om (alle sjokoladeplater maskinen noen gang lager). **Utvalget** er de n vi faktisk måler (5 plater). Vi kan aldri måle hele populasjonen, så vi bruker utvalget til å gjette om den.

- **Parametere** (µ, σ, p, λ): de sanne, ukjente tallene for populasjonen.
- **Statistikker** (x̄, s, p̂): tall regnet ut fra utvalget.

Hele faget er to reiser: (a) del 2–4 antar at vi *kjenner* populasjonen og spør «hvordan oppfører utvalg seg?», (b) del 5–6 snur det: vi har utvalget og spør «hva kan vi si om populasjonen?». Reise (a) er nødvendig for å få til (b).

### 1.2 Datatyper

**Trenger:** 1.1. **Åpner for:** 1.3, valg av fordeling i del 4.

- **Kategoriske:** grupper uten tallverdi (drivstoff: bensin/diesel/el). Oppsummeres med antall og andel.
- **Diskrete:** tall du kan telle (0, 1, 2, … vaksinedoser, antall feil).
- **Kontinuerlige:** tall på en glatt skala (snødybde, vekt, tid).

Hvorfor det betyr noe: typen bestemmer hvilken modell som passer. Andeler/ja-nei fører til binomisk (4.3), telling i tid/rom til Poisson (4.7), målinger til normalfordeling (4.11).

### 1.3 Figurer

**Trenger:** 1.2. **Åpner for:** 1.6, 3.2.

- **Stolpediagram:** kategorisk eller diskret, høyde = antall eller andel.
- **Histogram:** kontinuerlig. Del tallinjen i intervaller og tell hvor mange som havner i hvert. Arealet av en søyle representerer andelen.
- **Boksplott:** viser median, kvartiler og uteliggere i én figur.
- **Spredningsplott:** to variabler mot hverandre, ett punkt per observasjon.

Viktig tankeskritt: hvis du har enormt mange data og stadig smalere søyler i et histogram, glatter det seg til en kurve. Den kurven er det vi senere kaller **tetthetsfunksjonen** f(x) (3.2). Histogram er «tetthet for data», f(x) er «tetthet for modellen».

### 1.4 Sentralmål: gjennomsnitt og median

**Trenger:** 0.1, 1.1. **Åpner for:** 1.5, 3.3, 5.1.

**Gjennomsnitt** `x̄ = (1/n)·Σxᵢ` er tyngdepunktet: legg dataene som vekter på en planke, så er x̄ stedet du må ha støttepunktet for at den skal balansere. **Median** er verdien i midten når du sorterer dataene.

Forskjellen viser seg ved uteliggere. Data: 2, 4, 4, 5, 10 gir x̄ = 5 og median = 4. Bytter vi 10 med 100 blir x̄ = 23 mens medianen fortsatt er 4. Gjennomsnittet lar seg dra av ekstreme verdier (planken tipper når én vekt flyttes langt ut), medianen er **robust**.

### 1.5 Spredningsmål

**Trenger:** 1.4. **Åpner for:** 1.6, 3.4, 5.1, 6.3.

- **Variasjonsbredde:** største minus minste (ustabil, bruker bare to verdier).
- **Kvartilbredde:** øvre kvartil minus nedre kvartil, bredden på de midterste 50 % (robust).
- **Empirisk varians:** `s² = (1/(n−1))·Σ(xᵢ−x̄)²`
- **Empirisk standardavvik:** `s = √s²`

**Hvorfor kvadrere?** Avvikene xᵢ−x̄ summerer alltid til 0 (de som er over og under tar ut hverandre), så uten kvadrering får du ingenting. Kvadrering gjør alle positive og straffer store avvik hardere. **Hvorfor ta kvadratrot?** Så standardavviket får samme enhet som dataene (cm, ikke cm²).

**Hvorfor n−1 og ikke n?** Dette er verdt å forstå skikkelig, fordi det kommer igjen i 5.1, 5.5 og 6.3. Gjennomsnittet x̄ er det tallet som *minimerer* summen Σ(xᵢ−a)² over alle valg av a. Så avstandene målt fra x̄ er nødvendigvis litt mindre enn avstandene fra det sanne, ukjente µ. Med n i nevneren ville vi altså systematisk undervurdert spredningen. Det kan vises at `E(Σ(Xᵢ−X̄)²) = (n−1)σ²`, så å dele på n−1 gir riktig verdi i snitt. En annen måte å se det på: de n avvikene må summere til 0, så bare n−1 av dem er «frie». Vi har brukt opp én **frihetsgrad** på å estimere x̄.

Eksempel: 2, 4, 4, 5, 10 har x̄ = 5. Avvik: −3, −1, −1, 0, 5 (sum 0 ✓). Kvadrater: 9, 1, 1, 0, 25 = 36. s² = 36/4 = 9 og s = 3.

### 1.6 Empirisk kovarians og korrelasjon

**Trenger:** 1.3, 1.5. **Åpner for:** 1.7, 3.7, 6.1.

Nå har vi to målinger per enhet (xᵢ, yᵢ). Spørsmål: følger de hverandre? Regn ut avvikene fra snittet for begge. Er et punkt over snittet i både x og y (eller under i begge), blir produktet (xᵢ−x̄)(yᵢ−ȳ) positivt. Er det over i den ene og under i den andre, blir det negativt. Summen forteller hva som dominerer:

`Côv(X,Y) = (1/(n−1))·Σ(xᵢ−x̄)(yᵢ−ȳ)`  og  `r = Côv/(sₓ·s_y)`

Kovariansen har rare enheter og kan være hvilket som helst tall. Deler vi på sₓ·s\_y får vi **korrelasjonen** r som alltid ligger mellom −1 og 1: +1 perfekt stigende rett linje, 0 ingen *lineær* sammenheng, −1 perfekt fallende.

Eksempel: x = 4, 2, 3, 5, 2 og y = 3, 2, 2, 4, 1. x̄ = 3,2 og ȳ = 2,4. Avvikene i x: 0,8, −1,2, −0,2, 1,8, −1,2. Avvikene i y: 0,6, −0,4, −0,4, 1,6, −1,4. Produkter: 0,48, 0,48, 0,08, 2,88, 1,68, sum 5,6. Kvadratsummene er Σ(x−x̄)² = 6,8 og Σ(y−ȳ)² = 5,2. Da er r = 5,6/√(6,8·5,2) = 0,94. Sterk positiv sammenheng.

**Fallgruver:** r måler bare *rette* linjer (en perfekt U-form kan gi r ≈ 0). Og høy r betyr ikke at x *forårsaker* y.

### 1.7 Minste kvadraters linje

**Trenger:** 1.4, 1.6. **Åpner for:** hele del 6.

Vi vil tegne den rette linjen `y = a + bx` som passer best. «Best» defineres som: minst mulig sum av *kvadrerte vertikale avstander* fra punktene til linjen. Matematikken gir:

`b = Σ(xᵢ−x̄)(yᵢ−ȳ) / Σ(xᵢ−x̄)²`  og  `a = ȳ − b·x̄`

Les b slik: telleren er «hvor mye x og y varierer sammen», nevneren er «hvor mye x varierer alene», så b = hvor mange enheter y endrer seg per enhet x. Og `a = ȳ − b·x̄` betyr at linjen alltid går gjennom tyngdepunktet (x̄, ȳ). Du kan også skrive `b = r·s_y/sₓ`: korrelasjon pluss forholdet mellom spredningene.

Eksempel (samme data som over): b = 5,6/6,8 = 0,82 og a = 2,4 − 0,82·3,2 = −0,24. Linjen er `y = −0,24 + 0,82x`. Prediksjon for x = 3: ca. 2,2.

Merk: her er det kun geometri, ingen sannsynlighet. I del 6 legger vi en sannsynlighetsmodell oppå, og da kan vi si hvor sikre vi er på b.

---

## 2. Sannsynlighet: språket for usikkerhet

### 2.1 Utfallsrom, hendelser og sannsynlighet

**Trenger:** 1.1. **Åpner for:** alt i del 2–4.

**Utfallsrommet** er mengden av alle mulige utfall (terning: {1,…,6}). En **hendelse** er en delmengde (A = «partall» = {2,4,6}). **Sannsynligheten** P(A) er et tall mellom 0 og 1 som du kan tenke på som «andelen av gangene A inntreffer på sikt». Det knytter seg direkte til andeler fra 1.2.

Tre grunnregler: P(A) ≥ 0, P(hele rommet) = 1, og **komplementregelen** `P(ikke A) = 1 − P(A)`. Den siste er en av de mest brukte snarveiene: «minst én» regnes ofte lettest som 1 − «ingen».

### 2.2 Addisjonsregelen

**Trenger:** 2.1. **Åpner for:** 2.4.

`P(A∪B) = P(A) + P(B) − P(A∩B)` («A eller B»). Tegn et Venn-diagram: hvis du bare legger sammen P(A) og P(B), er området der begge skjer talt to ganger, så du trekker det fra én gang.

Eksempel: terning, A = partall, B = minst 4. P(A) = 1/2, P(B) = 1/2, begge samtidig er {4, 6} med P = 1/3. Da er P(A∪B) = 1/2 + 1/2 − 1/3 = 2/3. Sjekk: {2,4,5,6} er 4 av 6 ✓. Er hendelsene **disjunkte** (kan ikke skje samtidig) er P(A∩B) = 0 og regelen blir ren addisjon.

### 2.3 Uniform sannsynlighet og kombinatorikk

**Trenger:** 2.1. **Åpner for:** 4.3 (binomisk).

Hvis alle utfall er like sannsynlige: `P(A) = (antall gunstige)/(antall mulige)`. Da blir oppgaven å *telle*. Grunnlaget er multiplikasjonsprinsippet: hvis du har n₁ valg i første steg og n₂ i neste, er det n₁·n₂ kombinasjoner. Trekker du r kuler fra en urne med n kuler:

- **Ordnet, med tilbakelegging:** `nʳ` (n valg hver gang). PIN-kode på 4 sifre: 10⁴.
- **Ordnet, uten tilbakelegging:** `nPr = n!/(n−r)!` (n valg, så n−1, så n−2, …). 5 personer i en kø: 5! = 120.
- **Uordnet, uten tilbakelegging:** `nCr = n!/(r!·(n−r)!)`. Samme som forrige, men rekkefølgen teller ikke, så vi deler på de r! måtene samme utvalg kan ordnes på. Velge 2 av 5 til en komité: 5·4/2 = 10.

Husk dette: nCr kommer tilbake som selve «hvilke av forsøkene lyktes?»-leddet i binomisk fordeling.

### 2.4 Betinget sannsynlighet

**Trenger:** 2.1, 2.2. **Åpner for:** 2.5, 2.6, 2.7.

`P(A|B) = P(A∩B)/P(B)`: sannsynligheten for A *gitt at vi vet at B har skjedd*. Intuisjon: vi krymper hele verden ned til bare B, og spør hvor stor andel av den lille verdenen som også er A.

Eksempel: terning, A = partall, B = minst 4 ({4,5,6}). P(A|B) = P({4,6})/P({4,5,6}) = (2/6)/(3/6) = 2/3. Ny informasjon endrer sannsynligheten (uten info var den 1/2).

Omskrevet får du **multiplikasjonsregelen**: `P(A∩B) = P(A|B)·P(B)`.

### 2.5 Uavhengige hendelser

**Trenger:** 2.4. **Åpner for:** 3.7, 4.2, alle «n uavhengige forsøk».

A og B er uavhengige hvis å vite B ikke forandrer noe om A: `P(A|B) = P(A)`, ekvivalent med `P(A∩B) = P(A)·P(B)`. To myntkast er uavhengige.

Eksempel fra forelesningene: A = «varm sommerdag i Trondheim» (P ≈ 0,17), B = «varm sommerdag i Oslo» (P ≈ 0,36). Hvis de var uavhengige burde P(A∩B) ≈ 0,17·0,36 ≈ 0,06. Men dataene gir ≈ 0,12. Dobbelt så høyt, så de er *avhengige* (varmt vær rammer ofte begge byene samtidig).

**Fallgruve:** disjunkte og uavhengige er ikke det samme. Er A og B disjunkte (og begge har P > 0), er de maksimalt *avhengige*: skjer A, vet du med sikkerhet at B ikke skjer.

### 2.6 Total sannsynlighet

**Trenger:** 2.4. **Åpner for:** 2.7, 3.1.

Del utfallsrommet i ikke-overlappende biter A₁, …, Aₙ som dekker alt (en **partisjon**). Da er `P(B) = Σ P(B|Aᵢ)·P(Aᵢ)`: finn B innenfor hver bit, og veie med hvor stor biten er.

Eksempel: fabrikk A lager 60 % av produktene med 2 % defekte, fabrikk B lager 40 % med 5 % defekte. P(defekt) = 0,02·0,6 + 0,05·0,4 = 0,012 + 0,020 = 0,032.

### 2.7 Bayes' regel

**Trenger:** 2.4, 2.6. **Åpner for:** forståelse av hypotesetesting (5.7), diagnostikk.

`P(A|B) = P(B|A)·P(A)/P(B)`. Den snur betingingen. Du kjenner ofte «hvor ofte gir årsaken denne effekten» (P(B|A)), men vil vite «gitt effekten, hva er sannsynligheten for årsaken» (P(A|B)). Nevneren P(B) finner du med total sannsynlighet.

Forts. fabrikk-eksempel: du finner en defekt vare. Sannsynlighet for at den kom fra A? `P(A|def) = 0,012/0,032 = 0,375`. Selv om A lager flest varer, er det mer sannsynlig at feilen kom fra B.

Klassikeren: 1 % er syke, testen slår ut hos 90 % av de syke og 5 % av de friske. P(positiv) = 0,9·0,01 + 0,05·0,99 = 0,0585. P(syk|positiv) = 0,009/0,0585 ≈ 15 %. Overraskende lavt fordi det finnes så mange flere friske at falske positive dominerer. Denne tankegangen dukker opp igjen i 5.8: «hvor sannsynlig er dataene hvis H₀ er sann» er *ikke* det samme som «hvor sannsynlig er H₀ gitt dataene».

---

## 3. Stokastiske variabler: tall som er tilfeldige

### 3.1 Stokastisk variabel og diskret fordeling

**Trenger:** 1.2, 2.1, 2.6. **Åpner for:** 3.2, 3.3, 3.6, 4.1–4.4.

En **stokastisk variabel** X er et tall som bestemmes av tilfeldighet. Det er en regel som gir hvert mulig utfall et tall (terning: antall øyne; 10 gjetninger på en test: antall riktige). Skriv stor X om tallet *før* forsøket (ukjent) og liten x om verdien du *har observert* (et vanlig tall). Mye forvirring i faget forsvinner hvis du holder disse to adskilt: X er et tilfeldig tall, x er et konkret tall.

En **diskret** variabel har telbare verdier, og fordelingen er gitt ved **punktsannsynlighetene** P(X = x). De er alle ≥ 0 og summerer til 1. Tenk på dem som stolpediagrammet fra 1.3, men for den perfekte, uendelig store datamengden.

Den **kumulative fordelingen** er `F(x) = P(X ≤ x) = Σ_{t≤x} P(X = t)`: «hvor mye sannsynlighet har vi samlet opp til og med x». Den stiger fra 0 til 1. To bruksformler du kommer til å trenge hele veien: `P(X > x) = 1 − F(x)` og `P(a < X ≤ b) = F(b) − F(a)`.

Eksempel: terning. F(3) = P(X ≤ 3) = 1/2. Pass på ulikhetstegnet for diskrete variabler: `P(X < 3) = F(2)`, ikke F(3).

### 3.2 Kontinuerlig stokastisk variabel og tetthet

**Trenger:** 0.2, 1.3, 3.1. **Åpner for:** 3.3, 4.1, 4.8, 4.11.

En kontinuerlig variabel kan ta alle verdier i et intervall. Da får vi et problem: det finnes uendelig mange mulige verdier, så hver enkeltverdi får sannsynlighet 0. Løsningen er **tetthetsfunksjonen** f(x), kurven du får når histogrammet fra 1.3 blir uendelig fint. Sannsynlighet er da *areal*: `P(a < X ≤ b) = ∫ₐᵇ f(x) dx`, og `F(x) = ∫_{−∞}^{x} f(t) dt`.

To viktige konsekvenser. (1) Høyden på f er *ikke* en sannsynlighet (den kan være større enn 1), det er arealet som teller. (2) For kontinuerlige variabler spiller det ingen rolle om du skriver < eller ≤, fordi enkeltpunkt har areal 0.

Eksempel: vente-tid uniform mellom 0 og 10 minutter har f(x) = 0,1. P(2 < X ≤ 5) = bredde 3 × høyde 0,1 = 0,3.

### 3.3 Forventningsverdi

**Trenger:** 1.4, 3.1, 3.2. **Åpner for:** 3.4, 3.5, 5.1.

`µ = E(X) = Σ x·P(X = x)` (diskret) eller `∫ x·f(x) dx` (kontinuerlig). Det er et **veid gjennomsnitt**: hver verdi ganget med hvor sannsynlig den er. Det er modell-versjonen av x̄: x̄ er tyngdepunktet til dataene dine, µ er tyngdepunktet til hele fordelingen.

Eksempel: terning. µ = (1+2+3+4+5+6)/6 = 3,5. Ingen terning kan vise 3,5, så µ er ikke «det vanligste utfallet», men gjennomsnittet du ville fått over uendelig mange kast. Det er også grunnen til at x̄ er en fornuftig gjetning på µ: jo flere kast, jo nærmere 3,5 kommer snittet. Denne broen mellom data og modell er hele poenget med del 5.

### 3.4 Varians og standardavvik

**Trenger:** 1.5, 3.3. **Åpner for:** 3.5, 3.7, 3.8, 5.2.

`Var(X) = σ² = E((X − µ)²)` er forventet kvadrert avstand til µ: modell-versjonen av s² fra 1.5. Standardavviket er `σ = √Var(X)`. Det finnes en ofte raskere omskrivning: `Var(X) = E(X²) − µ²` (får du ved å gange ut kvadratet og bruke at E er lineær).

Eksempel: terning. E(X²) = (1+4+9+16+25+36)/6 = 91/6 ≈ 15,17. Var = 15,17 − 3,5² = 15,17 − 12,25 = 2,92. σ ≈ 1,71.

Merk: her deler vi *ikke* på n−1. Dette er modellens sanne varians, ikke et estimat. N−1 handler utelukkende om å anslå σ² fra data (se 1.5 og 5.1).

### 3.5 Regneregler for lineær transformasjon

**Trenger:** 3.3, 3.4. **Åpner for:** 3.8, 4.12, 5.2.

`E(aX + b) = a·E(X) + b` og `Var(aX + b) = a²·Var(X)`.

Intuisjon: å *flytte* alt med b endrer ikke spredningen, så b faller bort fra variansen. Å *skalere* med a forstørrer alle avstander med a, og siden variansen er *kvadrerte* avstander, blir den forstørret med a². Standardavviket endres med |a|.

Eksempel: temperatur i °C (snitt 10, SD 4) omregnet til °F: F = 1,8·C + 32. E(F) = 1,8·10 + 32 = 50. SD(F) = 1,8·4 = 7,2 (de 32 gradene spiller ingen rolle for spredningen). Husk dette: standardisering `Z = (X − µ)/σ` i 4.12 er akkurat en slik transformasjon som gir E = 0 og Var = 1.

### 3.6 Simultanfordeling og marginalfordeling

**Trenger:** 2.4, 2.5, 3.1. **Åpner for:** 3.7, 3.8, 6.1.

To variabler samtidig, X og Y. Den **simultane** fordelingen er punktsannsynlighetene `P(X = x og Y = y)`, gjerne i en tabell. Eksempel fra forelesningene (rader x, kolonner y):

|  | y = 1 | y = 2 | P(X = x) |
| --- | --- | --- | --- |
| x = 1 | 0,1 | 0,1 | 0,2 |
| x = 2 | 0,5 | 0 | 0,5 |
| x = 3 | 0,2 | 0,1 | 0,3 |
| P(Y = y) | 0,8 | 0,2 | 1 |

Rad- og kolonnesummene kalles **marginalfordelingene** (de står i margen): du summerer bort den andre variabelen (dette er total sannsynlighet fra 2.6). X og Y er **uavhengige** hvis `P(X = x, Y = y) = P(X = x)·P(Y = y)` for *alle* celler. Her: P(X=2, Y=2) = 0, men 0,5·0,2 = 0,1, så de er avhengige. Å finne *én* celle som bryter regelen er nok til å avvise uavhengighet.

### 3.7 Kovarians og korrelasjon (teoretisk)

**Trenger:** 1.6, 3.3, 3.6. **Åpner for:** 3.8, 6.1.

`Cov(X,Y) = E((X − µₓ)(Y − µ_y)) = E(XY) − µₓ·µ_y`. Det er den teoretiske versjonen av regnestykket fra 1.6 («varierer de sammen?»). `ρ = Cov(X,Y)/(σₓ·σ_y)` er korrelasjonen, alltid mellom −1 og 1.

Eksempel med tabellen over: E(XY) = 1·1·0,1 + 1·2·0,1 + 2·1·0,5 + 2·2·0 + 3·1·0,2 + 3·2·0,1 = 0,1 + 0,2 + 1 + 0 + 0,6 + 0,6 = 2,5. E(X) = 0,2 + 1 + 0,9 = 2,1 og E(Y) = 0,8 + 0,4 = 1,2. Cov = 2,5 − 2,1·1,2 = 2,5 − 2,52 = −0,02. Svakt negativ.

**Viktig enveisregel:** uavhengige ⇒ Cov = 0, men Cov = 0 ⇏ uavhengige. Motbevis: la X være −1, 0 eller 1 med lik sannsynlighet og Y = X². Y er helt bestemt av X (sterkt avhengige), men Cov = 0, fordi sammenhengen er en U-form og ikke en rett linje.

### 3.8 Lineærkombinasjoner: summer og snitt

**Trenger:** 3.5, 3.7. **Åpner for:** 4.3, 4.14, 4.15, 5.2.

`E(aX + bY) = a·E(X) + b·E(Y)` (alltid), og `Var(aX + bY) = a²Var(X) + b²Var(Y) + 2ab·Cov(X,Y)`.

Hvis X og Y er uavhengige faller Cov-leddet bort. Merk at `Var(X − Y) = Var(X) + Var(Y)`: usikkerhet *legges til* uansett fortegn, fordi (−1)² = 1.

Nøkkelresultat som brukes overalt senere: la X₁, …, Xₙ være uavhengige, alle med forventning µ og varians σ². Da er

- Summen: `E(ΣXᵢ) = nµ`, `Var(ΣXᵢ) = nσ²`, så `SD = √n·σ`.
- Snittet X̄ = ΣXᵢ/n: `E(X̄) = µ` og `Var(X̄) = nσ²/n² = σ²/n`, så `SD(X̄) = σ/√n`.

Hvorfor √n og ikke n? Fordi det er *variansene* som legges sammen, og standardavviket er roten av variansen. Eksempel: fire terningkast. Sum: E = 14, SD = √(4·2,92) = 3,42. Snitt: E = 3,5, SD = 1,71/2 = 0,85. Snittet av fire kast er altså halvparten så usikkert som ett kast. Fire ganger så mye data halverer usikkerheten.

---

## 4. Sannsynlighetsfordelinger: ferdige historier

Hver fordeling er en *historie* om hvordan tilfeldigheten oppstår. Lær historien først. Da blir formelen en konsekvens, ikke noe du husker.

### 4.1 Uniform (diskret og kontinuerlig)

**Trenger:** 3.1–3.4. **Åpner for:** mest som referanse og eksempel.

Historien: ingenting favoriserer noen utfall. **Diskret uniform:** k utfall, hver med P = 1/k (terning, k = 6). **Kontinuerlig uniform(a, b):** `f(x) = 1/(b − a)` for a ≤ x ≤ b, en flat tetthet. `E(X) = (a + b)/2` (midtpunktet, helt naturlig), `Var(X) = (b − a)²/12`. Eksempel: buss kommer jevnt mellom 0 og 10 min: E = 5, Var = 100/12 = 8,3, SD = 2,9.

### 4.2 Binomisk forsøksrekke

**Trenger:** 2.5, 3.1. **Åpner for:** 4.3, 4.4, 4.6, 5.1 (p̂).

En **binomisk forsøksrekke** er et oppsett med fire krav: (1) fast antall forsøk n, (2) hvert forsøk har to utfall («suksess»/«fiasko»), (3) samme suksessannsynlighet p i alle forsøk, (4) forsøkene er uavhengige. «Suksess» betyr bare «det vi teller», ikke at noe er bra. Den enkelte 0/1-variabelen (1 = suksess) kalles en **Bernoulli-variabel**: `E = p`, `Var = p(1 − p)`.

Sjekk alltid kravene. Eksempel som *ikke* oppfyller: trekke 5 kuler *uten tilbakelegging* fra en urne med 10 kuler. Da endrer p seg for hver trekning og forsøkene blir avhengige.

### 4.3 Binomisk fordeling

**Trenger:** 2.3, 3.8, 4.2. **Åpner for:** 4.6, 4.16, 5.6, 5.10.

`X ~ Binom(n, p)` teller antall suksesser i n forsøk. Formelen `P(X = x) = C(n,x)·pˣ·(1−p)ⁿ⁻ˣ` er tre ideer limt sammen:

1. Én *bestemt* rekkefølge med x suksesser og n−x fiaskoer har sannsynlighet `pˣ(1−p)ⁿ⁻ˣ` (uavhengighet: multipliser).
2. Det finnes `C(n,x)` forskjellige rekkefølger med x suksesser (kombinatorikk, 2.3).
3. Rekkefølgene er disjunkte, så vi legger dem sammen.

Forventning og varians følger av 3.8: X er en sum av n uavhengige Bernoulli-variabler, så `E(X) = np` og `Var(X) = np(1−p)`.

Eksempel: 10 flervalgsspørsmål med 4 alternativer, ren gjetting: X \~ Binom(10; 0,25). `P(X = 3) = C(10,3)·0,25³·0,75⁷ = 120·0,0156·0,1335 ≈ 0,250`. `P(X ≥ 3) = 1 − P(X ≤ 2) = 1 − F(2) ≈ 1 − 0,526 = 0,474`. I Python: `stats.binom.pmf(3,10,0.25)` og `1 - stats.binom.cdf(2,10,0.25)`.

### 4.4 Geometrisk fordeling

**Trenger:** 3.1, 4.2. **Åpner for:** 4.9 (likhet med eksponential).

Samme forsøksrekke, men nå teller vi *hvilket forsøk* som gir første suksess. `P(X = x) = (1−p)ˣ⁻¹·p`: først x−1 fiaskoer, så suksess. `F(x) = 1 − (1−p)ˣ`: «minst én suksess innen x forsøk» er det samme som 1 − «ingen suksess i x forsøk». `E(X) = 1/p` og `Var(X) = (1−p)/p²`.

Skille mot binomisk: binomisk har *fast n* og teller suksesser, geometrisk har *tilfeldig antall forsøk* og stopper ved første suksess. Eksempel: terningkast til første sekser. P(første sekser på kast 3) = (5/6)²·(1/6) ≈ 0,116. E = 6 kast.

### 4.5 Poissonprosess

**Trenger:** 2.5, 3.3. **Åpner for:** 4.6, 4.7, 4.8.

Det vi nå trenger å modellere er hendelser som dukker opp tilfeldig i tid eller rom (kunder i en butikk, innlegg i et forum, feil per meter kabel). En **Poissonprosess** har tre egenskaper: hendelsene skjer uavhengig av hverandre, to hendelser skjer ikke på nøyaktig samme sted/tidspunkt, og **raten** λ (forventet antall per enhet) er den samme overalt. I et intervall av lengde t er forventet antall derfor `λ·t`. Eksempel: 3 kunder per time gir i snitt 6 kunder på 2 timer.

### 4.6 Fra binomisk til Poisson (broen)

**Trenger:** 4.3, 4.5. **Åpner for:** 4.7.

Hvorfor ser Poisson-formelen ut som den gjør? Del intervallet i n små biter og la «suksess» bety «minst én hendelse i biten». Da får vi en binomisk forsøksrekke med `np = λt` (forventet antall må stemme). Fra forelesningene: forum med 5 innlegg per time. Med n = 6 biter (10 min) er p = 5/6, med n = 60 (1 min) er p = 5/60, med n = 120 er p = 5/120. Jo finere vi deler, jo mer sjelden er en suksess per bit og jo mindre sjanse for to hendelser i samme bit, og modellen nærmer seg Poissonprosessen. Grensen er Poisson-fordelingen.

### 4.7 Poissonfordelingen

**Trenger:** 4.5, 4.6. **Åpner for:** 4.8, 4.16, 5.6.

`X ~ Poisson(λt)` teller hendelsene i et intervall av lengde t: `P(X = x) = (λt)ˣ/x! · e^(−λt)`, for x = 0, 1, 2, … Et særtrekk: `E(X) = Var(X) = λt`. Hvis dataene dine har en varians som er langt større enn snittet, passer ikke Poisson.

Eksempel: 3 kunder per time, vi ser på t = 2 timer, så X \~ Poisson(6). P(X = 6) = 6⁶/720·e⁻⁶ ≈ 0,161. P(ingen kunder) = e⁻⁶ ≈ 0,0025.

Tilnærmingsregel (fra 4.6): Poisson(np) er en god tilnærming til Binom(n, p) når n er stor (> 10) og p liten (< 0,1). Pass alltid på at rate og tidsenhet stemmer: λ = 3 per *time* og t = 2 *timer* (ikke 120 minutter).

### 4.8 Eksponentialfordelingen

**Trenger:** 3.2, 4.5, 4.7. **Åpner for:** 4.9, 4.10.

Samme Poissonprosess, men nå spør vi om **ventetiden T til neste hendelse**. Poisson teller hendelser, eksponential måler tiden mellom dem. Utledning, som er verdt å se: T er større enn t nøyaktig når det *ikke* skjer noen hendelse i \[0, t\]. Antall hendelser der er Poisson(λt), og P(0 hendelser) = e^(−λt). Altså `P(T > t) = e^(−λt)` og `F(t) = 1 − e^(−λt)`, med `f(t) = λe^(−λt)`, `E(T) = 1/λ` og `Var(T) = 1/λ²`.

Sunn fornuft-sjekk: rate 3 per time gir gjennomsnittlig ventetid 1/3 time = 20 min. Eksempel: P(ventetid over 30 min) = e^(−3·0,5) = e^(−1,5) ≈ 0,223.

**Hukommelsesløs:** har du ventet lenge allerede, er sannsynligheten for å vente like lenge til den samme som da du begynte. Hendelsene har ingen «plikt» til å komme snart, fordi prosessen er uavhengig av fortiden. Samme egenskap har den geometriske fordelingen (4.4) i diskret tid.

### 4.9 Levetid: pålitelighet og sviktrate

**Trenger:** 3.2, 4.8. **Åpner for:** 4.10.

La T være levetiden til noe (en pære, en maskin). Da er `F(t) = P(T ≤ t)` sannsynligheten for at det har sviktet innen t, og **påliteligheten** er det motsatte: `R(t) = 1 − F(t) = P(T > t)`, sannsynligheten for at det *fortsatt virker* ved t.

**Sviktraten** `h(t) = f(t)/R(t)` er subtilt og viktig. Tenk: «gitt at den har overlevd til t, hvor stor er risikoen for at den svikter *akkurat nå*?» Nevneren R(t) er det som gjør at vi bare ser på de som er igjen. For eksponentialfordelingen er `h(t) = λe^(−λt)/e^(−λt) = λ`: konstant. Ingen slitasje, ingen forbedring, bare jevn tilfeldig risiko (dette er hukommelsesløsheten sett fra et nytt hold).

**Fallgruve:** f(t) og h(t) er ikke det samme. f(t) er tettheten for *alle* nye komponenter; h(t) er risikoen blant de som *overlever*.

### 4.10 Weibull og systempålitelighet

**Trenger:** 2.5, 4.8, 4.9. **Åpner for:** ferdig node (levetidsdelen).

**Weibull(α, λ)** er eksponentialfordelingen med en ekstra knapp, formparameteren α, som lar sviktraten endre seg over tid: `F(t) = 1 − e^(−(λt)^α)`, `f(t) = αλ(λt)^(α−1)·e^(−(λt)^α)`, og sviktraten `h(t) = αλ(λt)^(α−1)`. Forventning: `E(T) = (1/λ)·Γ(1 + 1/α)`, der Γ er gammafunksjonen (Python: `scipy.special.gamma`).

- **α = 1:** eksponential, konstant sviktrate.
- **α > 1:** sviktraten *stiger*: slitasje, ting blir eldre og svikter oftere.
- **α < 1:** sviktraten *synker*: «barnesykdommer», de svake faller fra tidlig og de som overlever er robuste.

Eksempel: α = 2, λ = 0,1 per år. R(5) = e^(−0,5²) = e^(−0,25) ≈ 0,78. E(T) = 10·Γ(1,5) = 10·0,886 ≈ 8,9 år.

**Systempålitelighet** med uavhengige komponenter:

- **Seriekobling** (alle må virke): `R = R₁·R₂·…·Rₙ`. Multipliser, fordi alle må overleve.
- **Parallellkobling** (det holder at én virker): `R = 1 − F₁·F₂·…·Fₙ`. Systemet svikter bare når *alle* har sviktet, så vi multipliserer svikt-sannsynlighetene og tar komplementet.

Eksempel: to komponenter med R = 0,9. Serie: 0,9·0,9 = 0,81 (verre enn hver enkelt). Parallell: 1 − 0,1·0,1 = 0,99 (bedre enn hver enkelt).

### 4.11 Normalfordelingen

**Trenger:** 3.2, 3.4. **Åpner for:** 4.12, 4.14.

Klokkekurven. `X ~ N(µ, σ)` har tetthet `f(x) = (1/(σ√(2π)))·e^(−(x−µ)²/(2σ²))`. Du trenger ikke huske formelen, men du må kunne lese kurven: µ er midten (toppen og symmetriaksen), σ bestemmer bredden. Den dukker opp hver gang mange små, uavhengige bidrag summeres (høyde, målefeil, produksjonsavvik). Det er ikke tilfeldig: det er sentralgrenseteoremet (4.15).

Tommelregel: ca. 68 % av verdiene ligger innen µ ± σ, 95 % innen µ ± 2σ (mer presist 1,96σ) og 99,7 % innen µ ± 3σ.

**OBS:** formelarket og Python skriver `N(µ, σ)` med *standardavvik* σ. Ikke bland med varians. Normalfordelingen har ingen enkel formel for F(x), så vi regner ut sannsynligheter via standardisering (4.12).

### 4.12 Standard normalfordeling og standardisering

**Trenger:** 3.5, 4.11. **Åpner for:** 4.13, 4.14, hele del 5.

**Standard normal** er `Z ~ N(0, 1)`. Tettheten kalles φ(z) og den kumulative `Φ(z) = P(Z ≤ z)` (finnes i tabell og i Python). Nøkkeltrekket: enhver normalfordeling kan gjøres om til denne ved

`Z = (X − µ)/σ ~ N(0, 1)`

Hvorfor? Fra 3.5 vet vi at (X − µ)/σ har forventning 0 og varians 1, og normalfordelinger forblir normale under slike lineære transformasjoner. Z betyr bare «hvor mange standardavvik fra snittet er jeg». Derfor holder det med én tabell for alle normalfordelinger: `P(X ≤ x) = Φ((x − µ)/σ)`. Symmetri gir `Φ(−z) = 1 − Φ(z)`.

Eksempel: X \~ N(170, 10). `P(X ≤ 190) = Φ(2) ≈ 0,977`. `P(160 < X ≤ 180) = Φ(1) − Φ(−1) ≈ 0,841 − 0,159 = 0,683`. Python: `stats.norm.cdf(190, 170, 10)`.

### 4.13 Kritiske verdier z\_α

**Trenger:** 4.12. **Åpner for:** 5.3, 5.6, 5.7.

`z_α` er verdien slik at arealet *til høyre* for den er α: `P(Z > z_α) = α`. Det er Φ «baklengs». De tre du bør kunne utenat: `z₀,₀₅ = 1,645`, `z₀,₀₂₅ = 1,96`, `z₀,₀₀₅ = 2,576`. Hvorfor 1,96? Fordi det er den verdien som lar 2,5 % ligge igjen i hver hale, så 95 % ligger imellom: `P(−1,96 < Z < 1,96) = 0,95`. Python: `stats.norm.ppf(1 - α)`.

Disse tallene er byggeklossene i alle konfidensintervall (5.3) og tester (5.7).

### 4.14 Lineærkombinasjoner av normale og fordelingen til X̄

**Trenger:** 3.8, 4.11, 4.12. **Åpner for:** 4.15, 5.2.

Hvis X og Y er uavhengige og normale, er **alle** lineærkombinasjoner (X + Y, X − Y, 2X + 3Y, …) også normale, med E og Var fra 3.8. Spesialtilfellet vi bruker mest: X₁, …, Xₙ uavhengige N(µ, σ). Da er

- `X̄ ~ N(µ, σ/√n)`
- `ΣXᵢ ~ N(nµ, √n·σ)`

Tenk slik: snittet har *samme senter* som enkeltmålingene, men *smalere kurve*. Jo mer data, jo smalere, og det tar fire ganger så mange målinger å halvere bredden.

Eksempel: Xᵢ \~ N(100, 15), n = 9. X̄ \~ N(100, 15/3 = 5). `P(X̄ > 110) = 1 − Φ(2) ≈ 0,023`, mens for én enkelt måling er `P(X > 110) = 1 − Φ(0,67) ≈ 0,25`. Skillet mellom σ (spredning av enkeltmålinger) og σ/√n (spredning av snittet) er *det viktigste enkeltpunktet* for å forstå del 5.

### 4.15 Sentralgrenseteoremet (CLT)

**Trenger:** 3.8, 4.14. **Åpner for:** 4.16, 5.3, 5.6, 5.7, 5.10.

Hva om målingene ikke er normale? CLT sier: la X₁, …, Xₙ være uavhengige og fra *samme* fordeling (hvilken som helst) med forventning µ og varians σ². Når n er stor (tommelregel n > 30) er

`X̄ ≈ N(µ, σ/√n)` og `ΣXᵢ ≈ N(nµ, √n·σ)`.

Poenget: det er ikke dataene som blir normale, det er *snitt og summer*. Eksempel: Xᵢ \~ eksponential(1) er sterkt skjev (µ = 1, σ = 1). Snittet av n = 36 målinger er likevel omtrent N(1, 1/6 ≈ 0,17), og `P(X̄ > 1,3) ≈ 1 − Φ(0,3/0,167 = 1,8) ≈ 0,036`.

Hvorfor det er så viktig: det gjør at konfidensintervaller og tester for gjennomsnitt (del 5) fungerer omtrent riktig selv når vi ikke kjenner fordelingen. Det er limet i resten av faget.

### 4.16 Normaltilnærminger til binomisk og Poisson

**Trenger:** 4.3, 4.7, 4.15. **Åpner for:** 5.6, 5.10.

Binomisk og Poisson er upraktiske å regne for store tall. Men en binomisk X er en *sum* av n Bernoulli-variabler, så CLT gjelder. Dermed:

- `Binom(n, p) ≈ N(np, √(np(1−p)))` hvis `np(1−p) ≥ 5`.
- `Poisson(λt) ≈ N(λt, √(λt))` hvis `λt > 10`.

Eksempel: X \~ Binom(100; 0,5), `np(1−p) = 25 ≥ 5`. Tilnærmingen er N(50, 5). `P(X ≥ 60) ≈ 1 − Φ((60−50)/5) = 1 − Φ(2) ≈ 0,023`. Eksakt svar er ca. 0,028; forskjellen skyldes at vi tilnærmer et trappetrinn med en glatt kurve. Formelarket nevner ingen kontinuitetskorreksjon, så sjekk i oppgavene dine om dere skal bruke den.

---

## 5. Inferens: fra data tilbake til virkeligheten

Nå snur vi retningen (se 1.1). Vi kjenner ikke µ, σ, p, λ. Vi har et utvalg og vil si noe om dem, og si hvor sikre vi er.

### 5.1 Punktestimering

**Trenger:** 1.1, 1.5, 3.3, 3.4. **Åpner for:** 5.2.

En **estimator** er en regel for å gjette en parameter ut fra data. Skrevet med stor bokstav (X̄) er den en *stokastisk variabel*, fordi dataene ikke er målt ennå og hvert nytt utvalg gir et nytt tall. Et **estimat** er tallet du får når du setter inn de faktiske målingene (x̄ = 98,8). Dette skillet er det samme som stor/liten bokstav i 3.1.

Estimatorene på formelarket:

- `µ̂ = X̄` (snittet)
- `σ̂² = S² = (1/(n−1))·Σ(Xᵢ − X̄)²`, og `S = √S²`
- `p̂ = X/n` (andel suksesser i binomisk): 37 av 100 gir p̂ = 0,37
- `λ̂ = X/t` (hendelser per tidsenhet i Poisson): 12 hendelser på 4 timer gir λ̂ = 3

En god estimator er **forventningsrett**: `E(estimator) = parameteren`, altså at den i snitt treffer riktig. Det gjelder alle fire: E(X̄) = µ, E(p̂) = np/n = p, E(λ̂) = λt/t = λ, og E(S²) = σ² (det er akkurat dette n−1 i 1.5 sørger for). Du kunne brukt medianen til å estimere µ i en normalfordeling også, men X̄ har lavere varians og er derfor å foretrekke.

Eksempel (sjokoladeplater): målingene 99,7, 98,7, 98,1, 99,1, 98,4 g gir x̄ = 98,8. Avvik: 0,9, −0,1, −0,7, 0,3, −0,4. Kvadratsum 1,56, så s² = 1,56/4 = 0,39 og s ≈ 0,62 g.

### 5.2 Estimatorens fordeling og standardfeil

**Trenger:** 3.8, 4.3, 4.7, 4.14, 5.1. **Åpner for:** 5.3–5.10.

Siden en estimator er en stokastisk variabel, har den en fordeling, og vi kan spørre hvor mye den svinger. Standardavviket til en estimator kalles **standardfeilen** (SE). Den er «den typiske feilen i gjetningen». Vi har allerede utledet de viktigste:

- X̄: `SD = σ/√n` (3.8, 4.14)
- p̂ = X/n: `Var(p̂) = np(1−p)/n² = p(1−p)/n`, så `SE = √(p(1−p)/n)`
- λ̂ = X/t: `Var(λ̂) = λt/t² = λ/t`, så `SE = √(λ/t)`

Alle har samme form: spredningen krymper med mer data. Problemet er at disse formlene inneholder de ukjente parameterne. Løsningen: sett inn estimatene. Altså `SE(p̂) ≈ √(p̂(1−p̂)/n)`. Eksempel: p̂ = 0,4 og n = 50 gir SE ≈ √(0,24/50) ≈ 0,069.

Fra nå av følger alt ett mønster: `(estimat − sann verdi) / standardfeil` oppfører seg som en standard normal (eller t). Alle konfidensintervaller og tester er varianter av dette.

### 5.3 Konfidensintervall for µ når σ er kjent

**Trenger:** 4.13, 4.14, 5.2. **Åpner for:** 5.4, 5.5, 5.6.

En enkelt gjetning X̄ er nesten sikkert litt feil. Et konfidensintervall sier hvor stor feilmargin vi må regne med. Mønsteret er: `estimat ± kritisk verdi × standardfeil`.

Utledning. Fra 4.14: `X̄ ~ N(µ, σ/√n)`, så `Z = (X̄ − µ)/(σ/√n) ~ N(0,1)`. Fra 4.13: `P(−z_{α/2} < Z < z_{α/2}) = 1 − α`. Løs ulikheten for µ, og du får

`X̄ ± z_{α/2}·σ/√n`

Eksempel: σ = 15, n = 9, x̄ = 104, 95 % konfidens. SE = 15/3 = 5. Intervall: 104 ± 1,96·5 = 104 ± 9,8, altså \[94,2; 113,8\].

### 5.4 Tolkning og bredde

**Trenger:** 5.3. **Åpner for:** 5.5.

**Tolkningen er en eksamensfavoritt.** µ er et fast tall, ikke tilfeldig. Det som er tilfeldig er intervallet (det avhenger av utvalget). «95 % konfidens» betyr: *hvis vi gjentok hele forsøket mange ganger, ville metoden fange den sanne µ i 95 % av gangene*. Det betyr ikke «95 % sjanse for at µ ligger i akkurat dette intervallet» (når intervallet er regnet ut, ligger µ enten inni eller ikke).

**Hva avgjør bredden** `2·z·σ/√n`? Større n gir smalere (men bare med √n). Større σ gir bredere. Høyere konfidensgrad (99 % mot 95 %) gir bredere, fordi du må ha med deg mer av halene (z = 2,576 mot 1,96). Snur du formelen får du nødvendig utvalgsstørrelse for en ønsket feilmargin E: `n = (z·σ/E)²`. Eksempel: σ = 15, feilmargin ±2, 95 %: n = (1,96·15/2)² ≈ 216,1, så n = 217.

### 5.5 t-fordelingen og konfidensintervall når σ er ukjent

**Trenger:** 1.5, 4.14, 5.1, 5.3, 5.4. **Åpner for:** 5.7.

I praksis kjenner vi ikke σ og må bruke S. Men S er selv en tilfeldig variabel, så `(X̄ − µ)/(S/√n)` har *mer usikkerhet* enn en standard normal. Den følger en **t-fordeling med n−1 frihetsgrader**: samme klokkeform, men tyngre haler (flere ekstreme verdier). Frihetsgradene n−1 er de samme som i 1.5. For stor n blir t nesten lik N(0,1).

Konfidensintervallet er det samme mønsteret: `X̄ ± t_{α/2, n−1}·S/√n`. Den kritiske verdien finner du i tabell eller med `stats.t.ppf(1 − α/2, n − 1)`, og den er alltid litt større enn z, så intervallet blir bredere (en «pris» for å ikke kjenne σ). Krav: dataene bør være tilnærmet normale, eller n stor nok til at CLT (4.15) redder oss.

Eksempel: x̄ = 50, s = 10, n = 25, 95 %. t₀,₀₂₅;₂₄ ≈ 2,064. SE = 10/5 = 2. Intervall: 50 ± 2,064·2 = 50 ± 4,1, altså \[45,9; 54,1\].

### 5.6 Konfidensintervall for p og λ

**Trenger:** 4.16, 5.2, 5.3. **Åpner for:** 5.10.

Samme mønster, men standardfeilen kommer fra 5.2 og normaliteten fra 4.16 (CLT):

- **p:** `p̂ ± z_{α/2}·√(p̂(1−p̂)/n)`, krever `n·p̂(1−p̂) ≥ 5`.
- **λ:** `λ̂ ± z_{α/2}·√(λ̂/t)`, krever `λ̂·t > 10`.

Kravene sørger for at normaltilnærmingen holder. Eksempel p (fra forelesningene): n = 50 forsøk, 20 suksesser. p̂ = 0,4 og kravet er 50·0,4·0,6 = 12 ≥ 5 ✓. SE ≈ 0,069. 95 %: 0,4 ± 1,96·0,069 = \[0,26; 0,54\]. Eksempel λ: 12 hendelser på 4 timer. λ̂ = 3 og kravet 3·4 = 12 > 10 ✓. SE = √(3/4) = 0,87, så 3 ± 1,96·0,87 = \[1,3; 4,7\] hendelser per time.

### 5.7 Hypotesetesting: logikken

**Trenger:** 4.13, 4.14, 5.2, 5.5. **Åpner for:** 5.8, 5.9, 5.10.

Tenk rettssal. **H₀** (nullhypotesen) er «uskyldig»: ingenting spesielt skjer (µ = µ₀). **H₁** er det vi vil påvise. Vi antar H₀ til det motsatte er godt vist, og spør: *hvis H₀ stemmer, hvor rart er det som vi har observert?* Er det rart nok (usannsynlig under H₀), forkaster vi H₀. Signifikansnivået α (typisk 0,05) er hvor «rart» vi krever.

Eksempel fra forelesningene: sjokoladeplater skal veie 200 g, σ = 3 g kjent. Nils veier n = 5 og mistenker at de veier *for mye*. H₀: µ = 200, H₁: µ > 200. Hvis H₀ stemmer er `X̄ ~ N(200, 3/√5)`. Vi forkaster hvis x̄ er høyere enn en grense k, valgt slik at `P(X̄ > k | H₀) = 0,05`. Det gir `k = 200 + 1,645·3/√5 ≈ 202,2`.

Det er bekvemt å standardisere. **Testobservatoren** er

`Z = (X̄ − µ₀)/(σ/√n) ~ N(0,1)` hvis H₀ er sann (σ kjent), og `T = (X̄ − µ₀)/(S/√n) ~ t_{n−1}` hvis σ er ukjent (5.5).

Forkastningsregler på nivå α:

| H₁ | Forkast H₀ hvis |
| --- | --- |
| µ ≠ µ₀ (tosidig) | \|z\| > z\_{α/2} (eller \|t\| > t\_{α/2, n−1}) |
| µ > µ₀ (høyresidig) | z > z\_α (eller t > t\_{α, n−1}) |
| µ < µ₀ (venstresidig) | z < −z\_α (eller t < −t\_{α, n−1}) |

Retningen på H₁ bestemmer hvilken hale som teller: «for mye» betyr bare høye verdier. Velg H₁ *før* du ser dataene. Tosidig bruker α/2 i hver hale.

Eksempel (t-test): påstand µ = 100. n = 36, x̄ = 104, s = 12. t = 4/(12/6) = 2. Tosidig, α = 5 %: t₀,₀₂₅;₃₅ ≈ 2,03. Siden 2 < 2,03 forkaster vi *ikke* H₀ (knepent).

**Fallgruve:** «ikke forkaste H₀» betyr ikke «H₀ er bevist», bare at vi ikke har nok bevis, akkurat som en frikjent i retten ikke nødvendigvis er uskyldig. Test og konfidensintervall henger sammen: en tosidig test på nivå α forkaster H₀ nøyaktig når µ₀ ligger utenfor (1−α)-intervallet fra 5.5.

### 5.8 P-verdi

**Trenger:** 2.7, 5.7. **Åpner for:** 6.4.

I stedet for å sammenligne med en grense kan vi spørre: *hvor ekstremt er resultatet vårt?* **P-verdien** er sannsynligheten for å observere det vi observerte, eller noe mer ekstremt i retning H₁, **forutsatt at H₀ er sann.** Liten p-verdi (< α) betyr at dataene er usannsynlige under H₀, så vi forkaster.

Eksempel: z = 2, tosidig test. `p = 2·(1 − Φ(2)) ≈ 0,0455`, som er under 0,05, så vi forkaster ved α = 5 % men ikke ved α = 1 %. Python: `2*(1 - stats.norm.cdf(abs(z)))`, og for t: `2*(1 - stats.t.cdf(abs(t), df))`. t-eksempelet over (t = 2, 35 frihetsgrader) gir p ≈ 0,053, konsistent med at vi ikke forkastet.

**Den store misforståelsen:** p-verdien er *ikke* sannsynligheten for at H₀ er sann. Det er P(data | H₀), ikke P(H₀ | data). Dette er den samme snuingen som i Bayes (2.7): å snu betinging kan gi helt andre tall.

### 5.9 Feiltyper og teststyrke

**Trenger:** 4.14, 5.7. **Åpner for:** valg av utvalgsstørrelse.

En test kan ta feil på to måter:

- **Type I-feil:** forkaste H₀ selv om H₀ er sann. Sannsynlighet = α (vi velger den selv).
- **Type II-feil:** *ikke* forkaste H₀ selv om H₁ er sann. Sannsynlighet = β.
- **Teststyrke** = 1 − β: sjansen for å oppdage en reell effekt. Den regnes ut for en *bestemt* sann verdi av parameteren.

Eksempel (sjokolade): k = 202,2 og SE = 3/√5 ≈ 1,34. Hvis sann µ = 202: styrke = P(X̄ > 202,2 | µ = 202) = 1 − Φ(0,2/1,34) = 1 − Φ(0,15) ≈ 0,44. Hvis sann µ = 203: 1 − Φ(−0,6) ≈ 0,72. Jo lenger fra H₀ virkeligheten er, jo lettere å oppdage.

Hva øker styrken? Større n (mindre SE), større sann effekt, mindre σ, eller høyere α. Siste punkt viser avveiningen: senker du α til 0,01 blir grensen k = 200 + 2,326·1,34 ≈ 203,1, som gir færre falske alarmer men også lavere styrke (høyere β). De to feilene trekker i hver sin retning, og den eneste måten å forbedre begge på er mer data.

### 5.10 Test for sannsynligheten p

**Trenger:** 4.16, 5.6, 5.7. **Åpner for:** ferdig node.

Samme logikk for en andel. H₀: p = p₀. Testobservator: `Z = (p̂ − p₀)/√(p₀(1−p₀)/n) ≈ N(0,1)` under H₀ (normaltilnærming, 4.16). Legg merke til at under rottegnet står **p₀**, ikke p̂: i en test *antar vi at H₀ er sann*, så spredningen skal regnes under H₀. I konfidensintervallet (5.6) har vi ingen H₀ å støtte oss på, så der brukes p̂. Forkastningsreglene er de samme som i 5.7.

Eksempel: en mynt kastes 100 ganger og gir 60 mynt. H₀: p = 0,5, H₁: p ≠ 0,5. p̂ = 0,6. SE under H₀ = √(0,25/100) = 0,05. z = 0,1/0,05 = 2. |z| = 2 > 1,96, så vi forkaster ved 5 % (p ≈ 0,046).

---

## 6. Enkel lineær regresjon: linjen fra 1.7, men med sannsynlighetsmodell

### 6.1 Regresjonsmodellen

**Trenger:** 1.7, 3.7, 4.11. **Åpner for:** 6.2–6.7.

I 1.7 tegnet vi bare en linje. Nå antar vi at det finnes en *sann* sammenheng med støy rundt:

`Yᵢ = β₀ + β₁·xᵢ + eᵢ`, med `eᵢ ~ N(0, σ)` og uavhengige feilledd.

Ellers sagt: `Yᵢ | xᵢ ~ N(β₀ + β₁xᵢ, σ)`. For en gitt x ligger Y normalfordelt rundt linjen, med samme spredning σ uansett x. x-ene er faste, kjente tall (**kovariat**, forklaringsvariabel). Y-ene er stokastiske (**respons**). Parameterne er β₀ (skjæring), β₁ (stigning) og σ (støy).

Fire antagelser står bak: lineær sammenheng, normalfordelte feilledd, lik spredning overalt, og uavhengige observasjoner. Eksempel fra forelesningene: 55 løpeturer, x = distanse (km) og y = tid (min), korrelasjon r = 0,97. Den estimerte linjen er `tid = 1,60 + 5,65·distanse`, så for 5 km er forventet tid ca. 1,60 + 28,25 ≈ 29,9 min.

### 6.2 Estimering av β₀ og β₁

**Trenger:** 1.7, 5.1, 6.1. **Åpner for:** 6.3, 6.4.

Formlene er de samme minste kvadrater som i 1.7: `β̂₁ = Σ(xᵢ−x̄)(Yᵢ−Ȳ)/Σ(xᵢ−x̄)²` og `β̂₀ = Ȳ − β̂₁x̄`. Forskjellen er tolkningen: siden Yᵢ er stokastiske er β̂₁ og β̂₀ det også (nye data gir ny linje). De er forventningsrette og normalfordelte, og det er nettopp det som gjør at vi kan lage konfidensintervall og tester for dem.

Estimert linje: `Ŷᵢ = β̂₀ + β̂₁xᵢ`. **Residualen** `êᵢ = yᵢ − ŷᵢ` er avstanden fra punkt til linje. Vi bruker eksempelet fra 1.6/1.7 videre: x = 4, 2, 3, 5, 2 og y = 3, 2, 2, 4, 1 gir β̂₁ = 0,824 og β̂₀ = −0,235. Residualene er −0,06, 0,59, −0,24, 0,12, −0,41.

### 6.3 Støyen σ: S² og standardfeilen til β̂₁

**Trenger:** 1.5, 6.2. **Åpner for:** 6.4, 6.5.

σ² er spredningen til feilleddene, og vi estimerer den fra residualene: `S² = (1/(n−2))·Σ(Yᵢ − Ŷᵢ)² = SSE/(n−2)`. Nevneren er n−2 av samme grunn som n−1 i 1.5: vi har brukt dataene til å estimere to parametere (β₀ og β₁), og mistet to frihetsgrader.

Standardfeilen til stigningstallet: `SE(β̂₁) = S/√Σ(xᵢ−x̄)²`. Les den slik: mer støy (stor S) gir usikrere stigning, og mer spredning i x (stor nevner) gir sikrere stigning, fordi det er lettere å se en trend når x varierer mye.

Eksempel: SSE = Σresidual² = 0,588. S² = 0,588/3 = 0,196 og S = 0,44. Σ(xᵢ−x̄)² = 6,8, så SE(β̂₁) = 0,44/2,61 ≈ 0,17.

### 6.4 Konfidensintervall og test for β₁

**Trenger:** 5.5, 5.7, 5.8, 6.3. **Åpner for:** 6.7.

Samme oppskrift som alltid: `β̂₁ ± t_{α/2, n−2}·SE(β̂₁)`. Og testen H₀: β₁ = 0 mot H₁: β₁ ≠ 0 har `T = β̂₁/SE(β̂₁) ~ t_{n−2}` under H₀. β₁ = 0 betyr «x har ingen lineær effekt på y», så å forkaste er å påvise at sammenhengen er reell. Forkast hvis |t| > t\_{α/2, n−2}, eller hvis p-verdien er < α. 0 utenfor konfidensintervallet gir samme konklusjon (5.7).

Eksempel: t = 0,824/0,17 ≈ 4,85 med n−2 = 3 frihetsgrader. t₀,₀₂₅;₃ = 3,18, så vi forkaster (p ≈ 0,017). 95 % KI: 0,824 ± 3,18·0,17 ≈ \[0,28; 1,36\]. Intervallet er bredt fordi n = 5 er svært lite, og t-verdien med 3 frihetsgrader er stor. I løpeeksempelet (55 turer, 53 frihetsgrader) er t₀,₀₂₅ ≈ 1,96 og sammenhengen er overveldende signifikant.

### 6.5 Determinasjonskoeffisienten R²

**Trenger:** 1.6, 6.3. **Åpner for:** 6.7.

`R² = (SST − SSE)/SST` der `SST = Σ(Yᵢ − Ȳ)²` er total variasjon i y *uten* å bruke x, og `SSE = Σ(Yᵢ − Ŷᵢ)²` er variasjonen som *gjenstår* rundt linjen. R² er andelen av variasjonen i y som forklares av x (0 = ingenting, 1 = alt). I enkel regresjon er `R² = r²`.

Eksempel: SST = 5,2 og SSE = 0,588. R² = (5,2 − 0,588)/5,2 ≈ 0,887. Sjekk: r² = 0,94² ≈ 0,887 ✓. 89 % av variasjonen i y forklares av x.

Pass på forskjellen: R² måler *hvor godt linjen passer*, testen i 6.4 måler *om sammenhengen er reell*. Med mye data kan en liten R² være signifikant, og med lite data kan en stor R² være tilfeldig.

### 6.6 Residualer og modellsjekk

**Trenger:** 6.1, 6.2. **Åpner for:** 6.7.

Testene og intervallene i 6.4 gjelder bare hvis antagelsene i 6.1 holder, så vi sjekker dem på residualene. Plott residualene mot x (eller mot ŷ):

- **Lineært:** residualene skal se ut som tilfeldig støy rundt 0, uten krumning.
- **Lik spredning:** båndet rundt 0 skal ha jevn bredde (ikke en traktform).
- **Normale:** histogram eller QQ-plott av residualene skal ligne en normalfordeling.
- **Uavhengige:** ingen mønster over tid eller rekkefølge (i løpeeksempelet: ser turer i oktober annerledes ut enn i juni?).

Hvis antagelsene brytes blir p-verdier og konfidensintervaller upålitelige, selv om linjen i seg selv kan se grei ut.

### 6.7 Å lese regresjonsutskriften i Python

**Trenger:** 6.2–6.6, 5.8. **Åpner for:** ferdig node.

`modell = smf.ols('y ~ x', data).fit()` og `modell.summary()` gir hele del 6 i én tabell: `coef` er β̂₀ og β̂₁, `std err` er SE, `t` er testobservatoren fra 6.4, `P>|t|` er p-verdien for H₀: β = 0, `[0.025 0.975]` er 95 % konfidensintervallet, og `R-squared` er R². S² finner du som residualkvadratsummen delt på residual-frihetsgradene. Hver celle du leser ut har en node over seg i dette treet.

---

## Til slutt: ett mønster og tre spørsmål

**Ett mønster:** nesten alt i del 5 og 6 er varianter av `(estimat − verdi) / standardfeil`, sammenlignet med en standard normal (z) eller t-fordeling. KI snur formelen til «estimat ± kritisk verdi × SE», testen setter «verdi = H₀-verdien».

**Tre spørsmål til hver eksamensoppgave:**

1. Hvilken *historie* er dette (binomisk, Poisson, eksponential, normal, …)? Les av nøkkelordene: fast antall forsøk og telling → binomisk, første suksess → geometrisk, hendelser i tid/rom → Poisson, ventetid → eksponential, levetid med slitasje → Weibull, mål/snitt → normal.
2. Er parameteren *kjent eller estimert* (z eller t; p₀ eller p̂ under rottegnet)?
3. Spørres det etter en *sannsynlighet* (del 3–4), et *intervall* (5.3–5.6), en *test/p-verdi* (5.7–5.10) eller en *regresjonsstørrelse* (del 6)?

Dette dokumentet bygger på formelarket og de oppgitte forelesningsnotatene. Hvis noe i pensum er lagt vekt på som ikke står her, si fra, så legger jeg det inn som en ny node på riktig sted.

# Løsningsforslag – ISTX100Y statistikk

**Vurdering:** Andre fremgangsmåter og algebraisk ekvivalente uttrykk godtas når de bygger på riktige antagelser og gir samme konklusjon. Små avrundingsforskjeller godtas. Ved konfidensintervaller godtas nærliggende grenser fra tabellavrunding. Svar med riktig metode, oppsett og tolkning teller selv om siste desimal avviker.

## 0.1 – Summetegnet Σ

### Oppgave 1 – løsningsforslag

Σx=2−1+3+4=8. Σx²=4+1+9+16=30. Kvadrer hvert ledd før summering.

### Oppgave 2 – løsningsforslag

Uttrykket er 3+5+7=15. Indeksene bestemmer hvilke ledd som tas med.

### Oppgave 3 – løsningsforslag

Summen er 0. Avvikene fra gjennomsnittet balanserer alltid: positive og negative avvik opphever hverandre.

## 0.2 – Areal under en kurve (integral)

### Oppgave 1 – løsningsforslag

Totalt areal er 1, så P(X>2)=1−0,35=0,65.

### Oppgave 2 – løsningsforslag

Sannsynligheten er arealet under kurven: 0,2+0,3=0,5.

### Oppgave 3 – løsningsforslag

Ja. Tetthet er høyde, ikke sannsynlighet. Det er arealet over et intervall som må være mellom 0 og 1.

## 1.1 – Populasjon og utvalg (hele faget i én idé)

### Oppgave 1 – løsningsforslag

Populasjonen er alle 8000 studentene (målgruppen); utvalget er de 120 som faktisk svarte.

### Oppgave 2 – løsningsforslag

µ, σ og p beskriver populasjonen og er parametere. x̄, s og p̂ beregnes fra utvalget og er statistikker.

### Oppgave 3 – løsningsforslag

Nei. 72 er utvalgets gjennomsnitt og et estimat for µ. Tilfeldig utvalgsvariasjon gjør at x̄ vanligvis ikke er nøyaktig µ.

## 1.2 – Datatyper

### Oppgave 1 – løsningsforslag

Blodtype er kategorisk; antall feil er diskret; ventetid er kontinuerlig.

### Oppgave 2 – løsningsforslag

Ja/nei er kategorisk (eventuelt kodet 0/1); antall barn er diskret.

### Oppgave 3 – løsningsforslag

Den bestemmer hva slags verdier variabelen kan ta og dermed hvilke modeller som er rimelige: andeler/binomisk, telling/Poisson, målinger/normal eller andre kontinuerlige modeller.

## 1.3 – Figurer

### Oppgave 1 – løsningsforslag

(a) Stolpediagram, (b) histogram eller boksplott, (c) spredningsplott. Valget følger datatypen og om én eller to variabler vises.

### Oppgave 2 – løsningsforslag

Høyden må være frekvens-/sannsynlighetstetthet: areal=bredde×høyde=andel. Rå antall som høyde virker ikke ved ulik intervallbredde.

### Oppgave 3 – løsningsforslag

Median, kvartiler, spredning i midterste 50 %, og mulige uteliggere. Det gir informasjon om fordelingens form og variasjon.

## 1.4 – Sentralmål: gjennomsnitt og median

### Oppgave 1 – løsningsforslag

x̄=(3+4+4+5+14)/5=30/5=6. Medianen er midterste sorterte verdi=4.

### Oppgave 2 – løsningsforslag

Nytt gjennomsnitt=(3+4+4+5+100)/5=23,2. Medianen er fortsatt 4. Gjennomsnittet påvirkes sterkt av uteliggeren; medianen er robust.

### Oppgave 3 – løsningsforslag

Ved skjeve fordelinger eller ekstreme observasjoner, fordi medianen bestemmes av plasseringen i sorterte data og ikke av størrelsen på ytterverdiene.

## 1.5 – Spredningsmål

### Oppgave 1 – løsningsforslag

Variasjonsbredde=6−2=4. x̄=4. Kvadrerte avvik: 4,0,4; sum=8. s²=8/(3−1)=4 og s=2.

### Oppgave 2 – løsningsforslag

Fordi x̄ estimeres fra samme data og én frihetsgrad brukes; avvikene summerer til null. Deling på n−1 gjør S² forventningsrett for σ².

### Oppgave 3 – løsningsforslag

Standardavviket dobles, variansen firedobles: s_new=2s og s²_new=4s², siden varians måler kvadrerte avstander.

## 1.6 – Empirisk kovarians og korrelasjon

### Oppgave 1 – løsningsforslag

x̄=2, ȳ=4. Kryssprodukter: (−1)(−2)+0+1·2=4. Kovarians=4/(3−1)=2. Begge standardavvik er √1=1 og √4=2, så r=2/(1·2)=1.

### Oppgave 2 – løsningsforslag

Sterk negativ lineær samvariasjon: større x henger typisk sammen med mindre y. Det beviser ikke at x forårsaker y.

### Oppgave 3 – løsningsforslag

Ja. En U-formet sammenheng kan ha korrelasjon nær 0 fordi r måler lineær sammenheng, ikke all mulig avhengighet.

## 1.7 – Minste kvadraters linje

### Oppgave 1 – løsningsforslag

b=Sxy/Sxx=12/6=2. a=ȳ−b x̄=7−6=1. Linjen er ŷ=1+2x.

### Oppgave 2 – løsningsforslag

ŷ=1+2·5=11. Dette er modellens predikerte respons, ikke nødvendigvis faktisk observert y.

### Oppgave 3 – løsningsforslag

Skjæringsleddet er valgt som a=ȳ−b x̄, slik at a+b x̄=ȳ. Det er en egenskap ved OLS-linjen med konstantledd.

## 2.1 – Utfallsrom, hendelser og sannsynlighet

### Oppgave 1 – løsningsforslag

Ω={1,2,3,4,5,6}; A={5,6}. P(A)=2/6=1/3 dersom terningen er rettferdig.

### Oppgave 2 – løsningsforslag

P(Aᶜ)=1−P(A)=1−0,27=0,73.

### Oppgave 3 – løsningsforslag

Alle sannsynligheter er ikke-negative, P(Ω)=1, og for disjunkte hendelser er sannsynligheten for unionen summen. Dermed ligger enhver hendelsessannsynlighet mellom 0 og 1.

## 2.2 – Addisjonsregelen

### Oppgave 1 – løsningsforslag

P(A∪B)=P(A)+P(B)−P(A∩B)=0,4+0,5−0,2=0,7.

### Oppgave 2 – løsningsforslag

Disjunkte hendelser har snitt 0. Unionen får sannsynlighet 0,3+0,25=0,55.

### Oppgave 3 – løsningsforslag

Når P(A) og P(B) legges sammen, telles utfall som ligger i begge hendelser to ganger. Snittet trekkes derfor fra én gang.

## 2.3 – Uniform sannsynlighet og kombinatorikk

### Oppgave 1 – løsningsforslag

Hvert av de tre plassene har 10 valg. Multiplikasjonsprinsippet gir 10³=1000.

### Oppgave 2 – løsningsforslag

Rekkefølgen betyr ikke noe: C(8,3)=8!/(3!5!)=(8·7·6)/(3·2·1)=56.

### Oppgave 3 – løsningsforslag

Rekkefølgen teller og ingen kan gjentas: 7P4=7·6·5·4=840.

## 2.4 – Betinget sannsynlighet

### Oppgave 1 – løsningsforslag

P(A|B)=P(A∩B)/P(B)=0,12/0,30=0,40.

### Oppgave 2 – løsningsforslag

Multiplikasjonsregelen gir P(A∩B)=0,25·0,6=0,15.

### Oppgave 3 – løsningsforslag

Vi begrenser utfallsrommet til tilfellene der B har skjedd, og måler hvor stor andel av disse som også oppfyller A.

## 2.5 – Uavhengige hendelser

### Oppgave 1 – løsningsforslag

P(A)P(B)=0,3·0,4=0,12=P(A∩B), derfor er de uavhengige.

### Oppgave 2 – løsningsforslag

Nei. Da er P(A∩B)=0, mens P(A)P(B)>0. De er avhengige.

### Oppgave 3 – løsningsforslag

Ja. Utfallet av ett kast endrer ikke sannsynligheten i det andre. P(begge krone)=1/4=(1/2)(1/2).

## 2.6 – Total sannsynlighet

### Oppgave 1 – løsningsforslag

P(F)=0,7·0,01+0,3·0,04=0,007+0,012=0,019, altså 1,9 %.

### Oppgave 2 – løsningsforslag

P(C)=0,2·0,4+0,5·0,6=0,08+0,30=0,38.

### Oppgave 3 – løsningsforslag

De må være parvis disjunkte og samlet dekke hele utfallsrommet. Da kan hendelsen B deles opp i B∩Aᵢ.

## 2.7 – Bayes' regel

### Oppgave 1 – løsningsforslag

P(A∩D)=0,7·0,01=0,007. P(D)=0,019 fra total sannsynlighet. Bayes: P(A|D)=0,007/0,019≈0,368.

### Oppgave 2 – løsningsforslag

P(pos)=0,9·0,02+0,1·0,98=0,018+0,098=0,116. Bayes gir 0,018/0,116≈0,155 (15,5 %).

### Oppgave 3 – løsningsforslag

De har ulike betingingsgrunnlag og ulike nevnere. Bayes kobler dem via P(B|A)P(A)/P(B); de kan ikke byttes om.

## 3.1 – Stokastisk variabel og diskret fordeling

### Oppgave 1 – løsningsforslag

Alle sannsynlighetene er ikke-negative og summen er 0,2+0,5+0,3=1. F(1)=P(X≤1)=0,2+0,5=0,7.

### Oppgave 2 – løsningsforslag

P(X>1)=P(X=2)=0,3. P(0<X≤2)=P(1)+P(2)=0,5+0,3=0,8.

### Oppgave 3 – løsningsforslag

X er den stokastiske variabelen før utfallet er kjent; x er en konkret observert verdi, for eksempel X=2.

## 3.2 – Kontinuerlig stokastisk variabel og tetthet

### Oppgave 1 – løsningsforslag

Arealet er bredde×høyde=(4−1)·0,2=0,6.

### Oppgave 2 – løsningsforslag

0. Et enkeltpunkt har bredde null og dermed areal null, selv om f(2) kan være positiv.

### Oppgave 3 – løsningsforslag

F(x) er arealet under tettheten fra −∞ til x, altså integralet av f(t) over dette intervallet.

## 3.3 – Forventningsverdi

### Oppgave 1 – løsningsforslag

E(X)=0·0,2+1·0,5+2·0,3=1,1.

### Oppgave 2 – løsningsforslag

E(X)=100·0,1+0·0,9=10 kr.

### Oppgave 3 – løsningsforslag

Nei. Den er et langsiktig gjennomsnitt. For eksempel har en terning forventning 3,5 selv om 3,5 aldri vises.

## 3.4 – Varians og standardavvik

### Oppgave 1 – løsningsforslag

E(X)=1. E(X²)=0+0,5+1=1,5. Var=1,5−1²=0,5. SD=√0,5≈0,707.

### Oppgave 2 – løsningsforslag

Var(X)=E(X²)−[E(X)]²=25−16=9.

### Oppgave 3 – løsningsforslag

Var(X) er modellens faktiske varians, ikke et estimat fra et utvalg. n−1 brukes ved estimering av populasjonsvarians fra data.

## 3.5 – Regneregler for lineær transformasjon

### Oppgave 1 – løsningsforslag

E(Y)=2·5−3=7. Var(Y)=2²·9=36. SD(Y)=6. Konstantleddet flytter, men endrer ikke spredningen.

### Oppgave 2 – løsningsforslag

E(Z)=(µ−µ)/σ=0. Var(Z)=Var(X)/σ²=σ²/σ²=1.

### Oppgave 3 – løsningsforslag

SD(Y)=|−3|SD(X)=3SD(X). Fortegnet snur retningen, men spredning er ikke negativ.

## 3.6 – Simultanfordeling og marginalfordeling

### Oppgave 1 – løsningsforslag

P(X=1)=0,2+0,3=0,5; P(X=2)=0,1+0,4=0,5. P(Y=1)=0,3; P(Y=2)=0,7.

### Oppgave 2 – løsningsforslag

Nei. P(X=1,Y=1)=0,2, mens P(X=1)P(Y=1)=0,5·0,3=0,15. Én celle som bryter produktregelen er nok.

### Oppgave 3 – løsningsforslag

P(X=1,Y=2)/P(X=1)=0,3/0,5=0,6.

## 3.7 – Kovarians og korrelasjon (teoretisk)

### Oppgave 1 – løsningsforslag

Cov=E(XY)−E(X)E(Y)=7−2·3=1.

### Oppgave 2 – løsningsforslag

ρ=Cov/(σXσY)=−2/(2·4)=−0,25.

### Oppgave 3 – løsningsforslag

Nei. Null kovarians utelukker bare lineær samvariasjon. Ikke-lineær avhengighet kan fortsatt finnes.

## 3.8 – Lineærkombinasjoner: summer og snitt

### Oppgave 1 – løsningsforslag

Uavhengighet gir Cov=0. Var=4Var(X)+Var(Y)=4·4+9=25.

### Oppgave 2 – løsningsforslag

E(X̄)=10. SE=σ/√n=8/4=2.

### Oppgave 3 – løsningsforslag

Var(aX+bY)=a²Var(X)+b²Var(Y). Koeffisienten til Y er −1, men (−1)²=1.

## 4.1 – Uniform (diskret og kontinuerlig)

### Oppgave 1 – løsningsforslag

E=(2+10)/2=6. Var=(10−2)²/12=64/12=16/3≈5,33. SD≈2,31.

### Oppgave 2 – løsningsforslag

P(T>9)=(12−9)/(12−0)=3/12=0,25.

### Oppgave 3 – løsningsforslag

Alle k utfall har samme sannsynlighet 1/k.

## 4.2 – Binomisk forsøksrekke

### Oppgave 1 – løsningsforslag

Ja: n=20 fast, suksess=sekser, to utfall per kast, p=1/6 konstant og kastene uavhengige.

### Oppgave 2 – løsningsforslag

Nei. Sannsynligheten for rød endres etter hvert trekk og trekkene er avhengige. Hypergeometrisk modell kan passe.

### Oppgave 3 – løsningsforslag

E(X)=p=0,3. Var(X)=p(1−p)=0,3·0,7=0,21.

## 4.3 – Binomisk fordeling

### Oppgave 1 – løsningsforslag

P(X=1)=C(5,1)·0,2·0,8⁴=5·0,2·0,4096=0,4096.

### Oppgave 2 – løsningsforslag

E=np=4. Var=np(1−p)=10·0,4·0,6=2,4. SD=√2,4≈1,55.

### Oppgave 3 – løsningsforslag

Bruk komplementet: P(X≥1)=1−P(X=0)=1−(1−p)ⁿ.

## 4.4 – Geometrisk fordeling

### Oppgave 1 – løsningsforslag

P(X=3)=(1−p)²p=0,75²·0,25=0,140625.

### Oppgave 2 – løsningsforslag

E(X)=1/p=5 forsøk.

### Oppgave 3 – løsningsforslag

Geometrisk teller forsøket der første suksess skjer; binomisk teller antall suksesser i et fast antall forsøk.

## 4.5 – Poissonprosess

### Oppgave 1 – løsningsforslag

t=0,5 time. E(N)=λt=4·0,5=2 hendelser.

### Oppgave 2 – løsningsforslag

Konstant rate over tid/rom, uavhengige inkrementer og ingen samtidige hendelser i samme punkt/intervall i grensemodellen.

### Oppgave 3 – løsningsforslag

Forventningen λt dobles fordi den er proporsjonal med raten.

## 4.6 – Fra binomisk til Poisson (broen)

### Oppgave 1 – løsningsforslag

λ=np=200·0,02=4. Da kan X tilnærmes med Poisson(4), siden n er stor og p liten.

### Oppgave 2 – løsningsforslag

n øker, p per bit minker, og np forblir λt. Binomisk fordeling går mot Poisson i grensen.

### Oppgave 3 – løsningsforslag

Hver av mange forsøk har liten suksessannsynlighet, men samlet forventet antall np kan være moderat; flere suksesser i samme lille bit blir neglisjerbare.

## 4.7 – Poissonfordelingen

### Oppgave 1 – løsningsforslag

P(0)=e⁻³≈0,0498. P(1)=3e⁻³≈0,1494.

### Oppgave 2 – løsningsforslag

Parameter λt=4. P(X=4)=4⁴e⁻⁴/4!=256e⁻⁴/24≈0,1954.

### Oppgave 3 – løsningsforslag

Begge er λt. Hvis empirisk varians er mye større enn snittet, kan enkel Poissonmodell være dårlig egnet.

## 4.8 – Eksponentialfordelingen

### Oppgave 1 – løsningsforslag

P(T>t)=e^(−λt)=e^(−1,5)≈0,2231.

### Oppgave 2 – løsningsforslag

E(T)=1/λ=1/6 time=10 minutter.

### Oppgave 3 – løsningsforslag

Gitt at hendelsen ikke har skjedd ennå, er fordelingen til videre ventetid den samme som ved start: P(T>s+t|T>s)=P(T>t).

## 4.9 – Levetid: pålitelighet og sviktrate

### Oppgave 1 – løsningsforslag

R(100)=1−F(100)=0,85. Den virker altså videre med sannsynlighet 85 %.

### Oppgave 2 – løsningsforslag

h(t)=f(t)/R(t)=0,2 konstant.

### Oppgave 3 – løsningsforslag

f(t) beskriver tetthet for svikttid blant alle nye enheter. h(t) er øyeblikkelig betinget sviktrate blant enheter som har overlevd til t.

## 4.10 – Weibull og systempålitelighet

### Oppgave 1 – løsningsforslag

R(t)=e^(−(λt)^α)=e^(−(0,5)²)=e^(−0,25)≈0,7788.

### Oppgave 2 – løsningsforslag

α<1 gir synkende sviktrate: tidlige svikt er mer sannsynlige, og overlevende enheter er relativt robuste.

### Oppgave 3 – løsningsforslag

Serie: begge må virke, 0,9²=0,81. Parallell: systemet svikter bare hvis begge svikter: 1−0,1²=0,99.

## 4.11 – Normalfordelingen

### Oppgave 1 – løsningsforslag

Intervallet er µ±σ. Omtrent 68 % ligger innen ett standardavvik fra gjennomsnittet.

### Oppgave 2 – løsningsforslag

Kurven blir bredere og lavere, men sentrum er fortsatt µ og totalarealet er 1.

### Oppgave 3 – løsningsforslag

Tommelregel µ±2σ: 20±6, altså [14,26]. Mer presist brukes µ±1,96σ=[14,12;25,88].

## 4.12 – Standard normalfordeling og standardisering

### Oppgave 1 – løsningsforslag

z=(82−70)/8=1,5. Observasjonen ligger 1,5 standardavvik over gjennomsnittet.

### Oppgave 2 – løsningsforslag

1−Φ(1)=1−0,8413=0,1587.

### Oppgave 3 – løsningsforslag

Standardiser grensene: z₁=−1, z₂=1. Sannsynligheten er Φ(1)−Φ(−1)≈0,8413−0,1587=0,6826.

## 4.13 – Kritiske verdier z\_α

### Oppgave 1 – løsningsforslag

z₀,₀₂₅≈1,96. Arealet til høyre er 0,025; tilsvarende 95 % ligger mellom −1,96 og 1,96.

### Oppgave 2 – løsningsforslag

α=0,10, α/2=0,05. z₀,₀₅≈1,645.

### Oppgave 3 – løsningsforslag

zα er kvantilen med α sannsynlighet i høyre hale. Den brukes for ensidige tester; tosidig test bruker zα/2.

## 4.14 – Lineærkombinasjoner av normale og fordelingen til X̄

### Oppgave 1 – løsningsforslag

X̄~N(50,10/√25)=N(50,2). Notasjonen oppgir standardavvik, ikke varians.

### Oppgave 2 – løsningsforslag

z=(54−50)/2=2. P=1−Φ(2)≈0,0228.

### Oppgave 3 – løsningsforslag

Middelverdi=2·4−3=5. Varians=4·2²+1²=17. SD=√17. Summen er normal siden X,Y er uavhengige normalfordelte.

## 4.15 – Sentralgrenseteoremet (CLT)

### Oppgave 1 – løsningsforslag

Ved CLT er X̄≈N(12,6/10)=N(12,0,6), forutsatt uavhengig utvalg med endelig varians.

### Oppgave 2 – løsningsforslag

Utvalgs-gjennomsnittet eller summen, ikke nødvendigvis de individuelle observasjonene.

### Oppgave 3 – løsningsforslag

SE=6/6=1. z=(11−12)/1=−1. P≈Φ(−1)=0,1587.

## 4.16 – Normaltilnærminger til binomisk og Poisson

### Oppgave 1 – løsningsforslag

µ=np=50, σ=√(np(1−p))=5. z=(60−50)/5=2. P≈1−Φ(2)=0,0228.

### Oppgave 2 – løsningsforslag

np(1−p)=100·0,02·0,98=1,96<5, så kriteriet er ikke oppfylt. Poisson-tilnærming kan være mer aktuell.

### Oppgave 3 – løsningsforslag

Normaltilnærmingen er N(25,5), siden Poisson har middelverdi og varians 25.

## 5.1 – Punktestimering

### Oppgave 1 – løsningsforslag

x̄=(4+5+7+8)/4=6. Avvik −2,−1,1,2; kvadratsum=10. s²=10/(4−1)=10/3≈3,33.

### Oppgave 2 – løsningsforslag

p̂=40/100=0,40. Dette er et estimat for populasjonsandelen p.

### Oppgave 3 – løsningsforslag

λ̂=X/t=12/3=4 hendelser per time.

## 5.2 – Estimatorens fordeling og standardfeil

### Oppgave 1 – løsningsforslag

SE=σ/√n=12/6=2.

### Oppgave 2 – løsningsforslag

SE≈√(p̂(1−p̂)/n)=√(0,21/100)≈0,0458.

### Oppgave 3 – løsningsforslag

SE halveres fordi standardfeilen er proporsjonal med 1/√n.

## 5.3 – Konfidensintervall for µ når σ er kjent

### Oppgave 1 – løsningsforslag

SE=10/5=2. KI=50±1,96·2=50±3,92=[46,08;53,92].

### Oppgave 2 – løsningsforslag

SE=8/8=1. z=1,645. KI=120±1,645=[118,355;121,645].

### Oppgave 3 – løsningsforslag

σ må være kjent, og X̄ må være normalfordelt eller tilnærmet normal (normal populasjon eller stort utvalg via CLT).

## 5.4 – Tolkning og bredde

### Oppgave 1 – løsningsforslag

Metoden som laget intervallet vil i gjentatte like utvalg dekke den faste sanne µ i 95 % av tilfellene. µ er ikke tilfeldig etter at intervallet er beregnet.

### Oppgave 2 – løsningsforslag

SE halveres, og dermed halveres feilmarginen og totalbredden.

### Oppgave 3 – løsningsforslag

Høyere dekning krever større kritisk verdi, slik at intervallet må favne mer av fordelingen.

## 5.5 – t-fordelingen og konfidensintervall når σ er ukjent

### Oppgave 1 – løsningsforslag

SE=4/4=1. KI=20±2,131·1=[17,869;22,131]. Bruk t fordi σ er ukjent; df=15.

### Oppgave 2 – løsningsforslag

Når frihetsgradene er store. Da blir de tyngre halene mindre viktige og t-kritiske verdier nærmer seg z-verdier.

### Oppgave 3 – løsningsforslag

S estimerer σ og tilfører usikkerhet. t-fordelingen har tyngre haler, altså større kritisk verdi for samme konfidensgrad.

## 5.6 – Konfidensintervall for p og λ

### Oppgave 1 – løsningsforslag

p̂=0,35. SE=√(0,35·0,65/100)=0,0477. KI=0,35±1,96·0,0477=[0,2565;0,4435]. Sjekk n p̂(1−p̂)=22,75≥5.

### Oppgave 2 – løsningsforslag

λ̂=18/6=3. SE=√(λ̂/t)=√(3/6)=0,7071. KI=3±1,96·0,7071=[1,614;4,386].

### Oppgave 3 – løsningsforslag

KI estimerer ukjent p fra data og setter p̂ inn i SE. Testen regner variasjonen under antagelsen H₀:p=p₀, derfor brukes p₀.

## 5.7 – Hypotesetesting: logikken

### Oppgave 1 – løsningsforslag

SE=12/6=2. z=(104−100)/2=2. Høyresidig kritisk z₀,₀₅=1,645. 2>1,645, forkast H₀ ved 5 %.

### Oppgave 2 – løsningsforslag

H₀:µ=50 og H₁:µ≠50. Alternativet er tosidig fordi både høyere og lavere verdier er relevante.

### Oppgave 3 – løsningsforslag

Dataene gir ikke tilstrekkelig evidens mot H₀ på valgt nivå. Det beviser ikke at H₀ er sann.

## 5.8 – P-verdi

### Oppgave 1 – løsningsforslag

p=2[1−Φ(2,1)]≈2(1−0,9821)=0,0358. Ved α=0,05 forkastes H₀.

### Oppgave 2 – løsningsforslag

Ved 5 % forkastes ikke H₀ (0,08>0,05). Ved 10 % forkastes H₀ (0,08<0,10).

### Oppgave 3 – løsningsforslag

Nei. Det er sannsynligheten, gitt at H₀ er sann, for et resultat minst like ekstremt som det observerte i retning alternativet.

## 5.9 – Feiltyper og teststyrke

### Oppgave 1 – løsningsforslag

Styrke=1−β=1−0,20=0,80 (80 %).

### Oppgave 2 – løsningsforslag

Type I: forkaste sann H₀, sannsynlighet α. Type II: ikke forkaste falsk H₀, sannsynlighet β.

### Oppgave 3 – løsningsforslag

SE blir mindre, testobservatoren skiller lettere en reell effekt fra H₀, og styrken øker (β faller).

## 5.10 – Test for sannsynligheten p

### Oppgave 1 – løsningsforslag

p̂=0,58. SE under H₀=√(0,5·0,5/100)=0,05. z=(0,58−0,5)/0,05=1,6. |z|<1,96, så forkast ikke H₀.

### Oppgave 2 – løsningsforslag

Fordi testfordelingen beregnes under H₀. Under H₀ er variansen til p̂ p₀(1−p₀)/n.

### Oppgave 3 – løsningsforslag

p=2[1−Φ(1,6)]≈2(1−0,9452)=0,1096. Dette er større enn 0,05, i samsvar med beslutningen.

## 6.1 – Regresjonsmodellen

### Oppgave 1 – løsningsforslag

Yᵢ=β₀+β₁xᵢ+eᵢ. β₀ er forventet tid ved x=0; β₁ er forventet endring i tid per ekstra km; eᵢ er tilfeldig avvik.

### Oppgave 2 – løsningsforslag

Lineær forventningssammenheng, uavhengige feilledd, konstant varians (homoskedastisitet) og normalfordelte feilledd for eksakt t-inferens.

### Oppgave 3 – løsningsforslag

x er kovariat/forklaringsvariabel (behandles som kjent/fiksert); Y er responsen som modelleres som tilfeldig.

## 6.2 – Estimering av β₀ og β₁

### Oppgave 1 – løsningsforslag

β̂₁=18/6=3. β̂₀=10−3·4=−2. Estimert linje ŷ=−2+3x.

### Oppgave 2 – løsningsforslag

ŷ=−2+21=19.

### Oppgave 3 – løsningsforslag

ê=y−ŷ=17−19=−2. Modellen overpredikerte observasjonen med 2 enheter.

## 6.3 – Støyen σ: S² og standardfeilen til β̂₁

### Oppgave 1 – løsningsforslag

Frihetsgrader=n−2=6 fordi β₀ og β₁ estimeres. S²=24/6=4, S=2.

### Oppgave 2 – løsningsforslag

SE=S/√Sxx=3/6=0,5.

### Oppgave 3 – løsningsforslag

To frihetsgrader brukes til å estimere skjæringsledd og stigningstall. Residualenes kvadratsum deles derfor på n−2.

## 6.4 – Konfidensintervall og test for β₁

### Oppgave 1 – løsningsforslag

t=1,2/0,4=3. |3|>2,101, forkast H₀. Det er evidens for lineær effekt.

### Oppgave 2 – løsningsforslag

1,2±2,101·0,4=1,2±0,8404=[0,3596;2,0404]. 0 ligger ikke i intervallet, samme konklusjon som testen.

### Oppgave 3 – løsningsforslag

For hver ekstra studieøkt øker modellens forventede poengsum med 1,2 poeng i gjennomsnitt, innenfor modellens gyldighetsområde.

## 6.5 – Determinasjonskoeffisienten R²

### Oppgave 1 – løsningsforslag

R²=(SST−SSE)/SST=(80−20)/80=0,75. Modellen forklarer 75 % av variasjonen i Y i utvalget.

### Oppgave 2 – løsningsforslag

R²=r²=(−0,8)²=0,64. R² er ikke negativt selv om sammenhengen er negativ.

### Oppgave 3 – løsningsforslag

Nei. Det betyr at 90 % av utvalgets variasjon i Y forklares av den lineære modellen. Det beviser verken kausalitet eller 90 % treffsikkerhet.

## 6.6 – Residualer og modellsjekk

### Oppgave 1 – løsningsforslag

Linearitetsantagelsen. Systematisk krumning betyr at en rett linje ikke fanger forventningssammenhengen; vurder transformasjon eller ikke-lineær modell.

### Oppgave 2 – løsningsforslag

Ulik varians (heteroskedastisitet). Konstant-spredningsantagelsen er brutt, og standardfeil/KI/test kan bli upålitelige.

### Oppgave 3 – løsningsforslag

QQ-plott vurderer normalitet (punkter omtrent langs linjen). Rekkefølgeplott ser etter mønster/autokorrelasjon og dermed brudd på uavhengighet.

## 6.7 – Å lese regresjonsutskriften i Python

### Oppgave 1 – løsningsforslag

Estimert stigning er 2,4: én enhets økning i x er forbundet med 2,4 enheters økning i forventet y. SE=0,6, t=4 og p=0,001 gir signifikant positiv lineær effekt på vanlige nivåer; KI utelukker 0.

### Oppgave 2 – løsningsforslag

72 % av variasjonen i responsvariabelen i utvalget forklares av den estimerte lineære modellen.

### Oppgave 3 – løsningsforslag

coef er estimert parameter; std err er standardfeilen; P>|t| er tosidig p-verdi for H₀:koeffisient=0; intervallet er 95 % KI. Kontroller også residualplott før modellkonklusjoner.

# Om minnefrihet

## Definisjon
En fordeling er **minnefri** hvis fortellingen "glemmer" hvor lenge man allerede har ventet:

$$
P(X > s + t \mid X > s) = P(X > t)
$$

Uansett hvor lenge du har ventet ($s$), er sannsynligheten for å vente
lenger ($t$) den samme som når du starter helt fersk.

## Generell formel (brukes for ALLE fordelinger)
Siden $\{X > s+t\} \subseteq \{X > s\}$:

$$
P(X > s + t \mid X > s) = \frac{P(X > s+t)}{P(X > s)} = \frac{S(s+t)}{S(s)}
$$

der $S(x) = P(X > x)$ er overlevelsesfunksjonen.
- **Med** minnefrihet: forenkles til $S(t)$
- **Uten** minnefrihet: avhenger av $s$ - må regnes ut med formelen over

## Fordelingene

### Eksponentialfordeling
$$
P(X > s+t \mid X > s) = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(X > t)
$$
$s$ forsvinner helt. Dette er den eneste kontinuerlige minnefrie fordelingen.

### Poissonprosess
Poissonfordelingen teller hendelser, men tiden mellom hendelsene i en
Poissonprosess er eksponentialfordelt. Ventetiden til neste hendelse er
derfor alltid $\text{Exp}(\lambda)$, uansett hvor lenge man har ventet.

### Weibullfordeling
$$
P(X > s+t \mid X > s) = \frac{e^{-(s+t)^k/\theta^k}}{e^{-s^k/\theta^k}}
= e^{-\left((s+t)^k - s^k\right)/\theta^k}
$$
Avhenger av $s$ (med mindre $k=1$, som gir eksponentialfordeling).
- $k > 1$: slitasje - jo lenger levetid, jo større fare for feil snart
- $k < 1$: innkjøringsfeil - jo lenger levetid, jo mindre fare

## Kobling til uavhengige hendelser
Minnefrihet kan formuleres som uavhengighet av hendelsene
$\{X > s+t\}$ og $\{X > s\}$:

$$
P(X > s+t \mid X > s) = P(X > s+t)
$$

Generelt for uavhengige hendelser $A$ og $B$:

$$
P(A \cap B) = P(A) \cdot P(B)
\quad\Rightarrow\quad
P(A|B) = \frac{P(A \cap B)}{P(B)} = P(A)
$$

Betingingen gir ingen ny informasjon - sannsynligheten endres ikke.
**Uten** uavhengighet finnes ingen forenkling: man må kjenne $P(A \cap B)$.
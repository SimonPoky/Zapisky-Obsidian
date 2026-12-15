---
predmet: MA1
prednaska: 18
datum: 2026-11-26
zdroj: "handout 10A, slajdy 5–24"
tags: [prednaska, MA1]
---

# MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma

*Přednáška 18 · čtvrtek 26. 11. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 10A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout10a.pdf)

Témata: `‖f‖₂ ≤ √(b − a) · ‖f‖∞` · `nejlepší aproximace` · `chybová funkce` · `ortogonální projekce` · `Legendrovy polynomy` · `trendy dronu` · `trigonometrický polynom` · `Fourierovy koeficienty` · `ztrátová komprese` · `Čebyševova věta o ekvioscilaci` · `Remezův algoritmus` · `roztřesený pohyb` · `Sobolevova norma`

Minule jsme na $C([a; b])$ měli dvě normy, [[sup-norma|sup-normu]] a [[L²-norma|$L^2$-normu]], a viděli, že popisují jiná okolí funkce. Dnes nejdřív porovnáme, jak spolu souvisejí. Pak normy použijeme k praktické úloze: nahradit složitou funkci (naměřenou dráhu, zvukový signál) co nejpodobnější funkcí z jednoduchého konečněrozměrného prostoru. V $L^2$-normě to vyřeší ortogonální projekce, v sup-normě Čebyševova věta. Nakonec uvidíme, že ani jedna norma nepozná roztřesený pohyb, a přidáme normu, která počítá i s derivacemi.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| [[odhad L²-normy sup-normou]] | $\lVert f \rVert_2 \leq \sqrt{b - a}\,\lVert f \rVert_\infty$; opačně žádná konstanta nefunguje | $t$ na $[0; 4]$: $4{,}62 \leq 8$ |
| [[nejlepší aproximace funkce\|nejlepší aproximace]], [[chybová funkce]] | $f^* \in W$ s nejmenším $\lVert f - f^* \rVert$; chyba $f - f^*$ | konstanta pro $t^2$ na $[0; 1]$: $\frac{1}{3}$ v $L^2$, $\frac{1}{2}$ v sup |
| [[věta o nejlepší aproximaci v L²-normě\|nejlepší aproximace v L²-normě]] | $f^* = \operatorname{proj}_W f = \sum_i \langle f \mid q_i \rangle q_i$ pro ortonormální bázi $(q_i)$ | $t^3 \approx \frac{3}{5}t$ na $[-1; 1]$ |
| [[Legendrovy polynomy]] | ortogonalizace $1, t, t^2$ na $[-1; 1]$ | $1$, $t$, $\frac{1}{2}(3t^2 - 1)$ |
| [[trigonometrický polynom]], [[Fourierovy koeficienty]] | $a_0 + \sum (a_k\cos kt + b_k\sin kt)$, $a_k = \frac{\langle f \mid \cos kt \rangle}{\langle \cos kt \mid \cos kt \rangle}$ | $t \approx 2\sin t - \sin 2t + \frac{2}{3}\sin 3t$ |
| [[Čebyševova věta o ekvioscilaci]] | $f^*$ nejlepší v sup-normě stupně $\leq n$ ⟺ chyba dosáhne $\pm$max střídavě v $n + 2$ bodech | $\lvert t \rvert \approx t^2 + \frac{1}{8}$ |
| [[Sobolevova norma]] | $\lVert f \rVert_{W^{2,k}}^2 = \sum_{i=0}^{k}\int_a^b (f^{(i)})^2$ | odhalí roztřesení, které $L^2$ nevidí |

## §1 Vztah sup-normy a L²-normy (slajdy 5–6)

> [!veta] Tvrzení · handout 10A, slajd 5 (odhad $L^2$-normy sup-normou)
> ==Pro každé $f \in C([a; b])$== platí
> $$
> \mathbf{\lVert f \rVert_2 \leq \sqrt{b - a} \cdot \lVert f \rVert_\infty}.
> $$
>
> > [!note]- Důkaz
> > $f^2(t) \leq \max_{[a; b]} f^2 = \left(\max_{[a; b]} \lvert f \rvert\right)^2 = \lVert f \rVert_\infty^2$ pro každé $t$, takže podle odhadu integrálu
> > $$
> > \lVert f \rVert_2^2 = \int_a^b f^2 \leq (b - a) \cdot \lVert f \rVert_\infty^2.
> > $$
> > Stačí odmocnit.

^veta-odhad-l2

> [!lidsky] Lidsky
> Plocha pod $f^2$ je nejvýš obdélník o šířce $b - a$ a výšce $\max f^2$. Když je tedy $f - g$ v sup-normě malé (graf $g$ leží v úzkém pásu kolem $f$), je malé i v $L^2$-normě: **blízko v $\lVert \cdot \rVert_\infty$ ⇒ blízko v $\lVert \cdot \rVert_2$**.

> [!example] Příklad
> $f(t) = t$ na $[0; 4]$: $\lVert f \rVert_2 = \sqrt{\int_0^4 t^2\,\mathrm{d}t} = \sqrt{\frac{64}{3}} = \frac{8}{\sqrt{3}} \approx 4{,}62$, $\lVert f \rVert_\infty = 4$ a $\sqrt{b - a}\,\lVert f \rVert_\infty = 2 \cdot 4 = 8$. Opravdu $4{,}62 \leq 8$. Pro $\lVert f - g \rVert_\infty < 0{,}01$ na $[0; 4]$ je tedy $\lVert f - g \rVert_2 < 0{,}02$.

> [!obrazek] Odhad obdélníkem a úzké špičky
> ![[ma118-normy.png]]
> *Vlevo modře plocha pod $f^2$ (to je $\lVert f \rVert_2^2$), oranžově čárkovaně obdélník $(b - a) \cdot \lVert f \rVert_\infty^2$, který ji vždy pokryje. Vpravo špičky $f_1$ (modrá), $f_2$ (zelená), $f_3$ (červená): sup-norma roste $1, 2, 3$, $L^2$-norma zůstává $\sqrt{1/3} \approx 0{,}577$.*

> [!pozor] Opačně to nejde
> Neexistuje konstanta $c$ s $\lVert f \rVert_\infty \leq c \cdot \lVert f \rVert_2$ pro všechna $f \in C([0; 1])$. Špičky $f_n(t) = n - n^3t$ na $[0; \frac{1}{n^2}]$, jinde $0$ (slajd 6, viz [[MA1 17 – Skalární součin, L²-norma a okolí funkcí|minule]]) mají $\lVert f_n \rVert_\infty = n$, ale $\lVert f_n \rVert_2 = \sqrt{\frac{1}{3}}$ pro každé $n$. Pro $n > c\sqrt{1/3}$ by nerovnost selhala. Blízko v $L^2$ tedy **neznamená** blízko v sup-normě.

## §2 Problém nejlepší aproximace (slajdy 7 a 13)

V praxi máme složitou funkci $f$ (naměřenou dráhu, zvuk) a chceme ji nahradit funkcí z nějakého jednoduchého [[lineární podprostor|podprostoru]] $W \subseteq C([a; b])$ konečné [[dimenze]], typicky z polynomů. „Co nejlépe“ znamená co nejmenší chybu v nějaké [[norma|normě]], a výsledek na volbě normy závisí.

> [!definice] Definice · handout 10A, slajdy 7 a 13 (nejlepší aproximace, chybová funkce)
> Ať $\lVert - \rVert$ je norma na $C([a; b])$, $f \in C([a; b])$ a $W$ je lineární podprostor $C([a; b])$ konečné dimenze. Funkce $f^* \in W$ je **nejlepší aproximace** funkce $f$ v podprostoru $W$ (vzhledem k normě $\lVert - \rVert$), jestliže
> $$
> \lVert f - f^* \rVert \leq \lVert f - w \rVert \quad \text{pro všechna } w \in W.
> $$
> Funkci $f - f^*$ říkáme **chybová funkce**.

^def-nejlepsi-aproximace

> [!lidsky] Lidsky
> Z „katalogu“ jednoduchých funkcí $W$ vybíráš tu, která je od $f$ nejblíž. Chybová funkce je to, co ti po nahrazení zbude, a norma určuje, jak se chyba měří: sup-norma se dívá na nejhorší bod, $L^2$-norma na celkovou plochu chyby.

> [!example] Příklad
> $f(t) = t^2$ na $[0; 1]$, $W$ = konstantní funkce.
> - **$L^2$-norma:** nejlepší konstanta je [[průměr funkce|průměr]] $\int_0^1 t^2\,\mathrm{d}t = \frac{1}{3}$ (chyba $\lVert t^2 - \frac{1}{3} \rVert_2 = \frac{2\sqrt{5}}{15} \approx 0{,}30$).
> - **Sup-norma:** nejlepší konstanta je $\frac{\max f + \min f}{2} = \frac{1}{2}$ (chyba $\frac{1}{2}$ v bodech $0$ a $1$). Konstanta $\frac{1}{3}$ má v sup-normě chybu $\frac{2}{3}$.
>
> Stejná funkce, stejný $W$, dvě různé „nejlepší“ odpovědi.

## §3 Aproximace v L²-normě (slajdy 7–12)

> [!navic] Připomenutí z lineární algebry
> V prostoru se [[skalární součin|skalárním součinem]] jsou vektory $q_1, \dots, q_m$ **ortonormální**, když $\langle q_i \mid q_j \rangle = 0$ pro $i \neq j$ a $\lVert q_i \rVert = 1$. Z libovolné báze se ortonormální vyrobí Gramovým–Schmidtovým procesem: od každého vektoru odečti jeho průměty do předchozích a výsledek vyděl jeho normou. **Ortogonální projekce** $\operatorname{proj}_W f$ je „stín“ vektoru $f$ v podprostoru $W$; zbytek $f - \operatorname{proj}_W f$ (ortogonální rejekce) je kolmý na celé $W$.

> [!veta] Věta · handout 10A, slajd 7 (nejlepší aproximace v $L^2$-normě)
> ==Ať $W$ je podprostor $C([a; b])$ konečné dimenze s ortonormální bází $(q_1, \dots, q_m)$ vzhledem k $L^2$-skalárnímu součinu.== Pak nejlepší aproximace $f$ ve $W$ v $L^2$-normě je **ortogonální projekce**
> $$
> \mathbf{f^* = \operatorname{proj}_W f = \langle f \mid q_1 \rangle q_1 + \dots + \langle f \mid q_m \rangle q_m}
> $$
> a chybová funkce $f - f^*$ je **kolmá na každou funkci z $W$** (ortogonální rejekce).
>
> > [!note]- Myšlenka důkazu
> > Pro libovolné $w \in W$ je $f^* - w \in W$, takže je kolmé na $f - f^*$. Podle Pythagorovy věty (rozepsání $\langle u + v \mid u + v \rangle$ pro kolmé $u, v$)
> > $$
> > \lVert f - w \rVert_2^2 = \lVert (f - f^*) + (f^* - w) \rVert_2^2 = \lVert f - f^* \rVert_2^2 + \lVert f^* - w \rVert_2^2 \geq \lVert f - f^* \rVert_2^2.
> > $$

^veta-l2-aproximace

> [!lidsky] Lidsky
> Jako stín tyče na podlaze: nejkratší spojnice konce tyče s podlahou je svislá, kolmá na podlahu. V $L^2$ funguje kolmost díky skalárnímu součinu $\int_a^b fg$, takže nejlepší aproximace je „stín“ funkce $f$ ve $W$. S ortonormální bází se stín spočítá jen skalárními součiny, bez řešení soustavy rovnic.

> [!example] Příklad
> $f(t) = t^3$ na $[-1; 1]$, $W$ = polynomy stupně $\leq 1$ s ortonormální bází $q_0 = \frac{1}{\sqrt{2}}$, $q_1 = \sqrt{\frac{3}{2}}\,t$. Pak $\langle t^3 \mid q_0 \rangle = \frac{1}{\sqrt{2}}\int_{-1}^1 t^3 = 0$ a $\langle t^3 \mid q_1 \rangle = \sqrt{\frac{3}{2}}\int_{-1}^1 t^4 = \sqrt{\frac{3}{2}} \cdot \frac{2}{5}$, takže $f^* = \sqrt{\frac{3}{2}} \cdot \frac{2}{5} \cdot \sqrt{\frac{3}{2}}\,t = \frac{3}{5}t$. Kontrola kolmosti: $\langle t^3 - \frac{3}{5}t \mid t \rangle = \frac{2}{5} - \frac{3}{5} \cdot \frac{2}{3} = 0$.

### Legendrovy polynomy a pohyb dronu (slajdy 8–10)

> [!definice] Definice · handout 10A, slajd 9 (Legendrovy polynomy)
> **Legendrovy polynomy** $\ell_0, \ell_1, \ell_2, \dots$ vzniknou Gramovou–Schmidtovou ortogonalizací polynomů $1, t, t^2, \dots$ v $C([-1; 1])$ s $L^2$-skalárním součinem $\int_{-1}^1 fg$ (normované tak, že $\ell_k(1) = 1$). První tři jsou
> $$
> \ell_0(t) = 1, \qquad \ell_1(t) = t, \qquad \ell_2(t) = \tfrac{1}{2}(3t^2 - 1),
> $$
> s normami $\lVert \ell_0 \rVert_2 = \sqrt{2}$, $\lVert \ell_1 \rVert_2 = \sqrt{\frac{2}{3}}$, $\lVert \ell_2 \rVert_2 = \sqrt{\frac{2}{5}}$. Vydělením normou vznikne ortonormální báze prostoru polynomů stupně $\leq 2$ na $[-1; 1]$:
> $$
> q_0(t) = \tfrac{1}{\sqrt{2}}, \qquad q_1(t) = \sqrt{\tfrac{3}{2}}\,t, \qquad q_2(t) = \sqrt{\tfrac{5}{2}} \cdot \tfrac{1}{2}(3t^2 - 1).
> $$

^def-legendre

> [!lidsky] Lidsky
> Báze $1, t, t^2$ je „šikmá“: $1$ a $t^2$ spolu na $[-1; 1]$ nejsou kolmé ($\int_{-1}^1 t^2 = \frac{2}{3} \neq 0$). Legendrovy polynomy jsou stejný prostor, jen s navzájem kolmými osami, a v takové bázi jde projekce spočítat po složkách.

> [!example] Příklad
> Kolmost $\ell_0$ a $\ell_2$: $\int_{-1}^1 \frac{1}{2}(3t^2 - 1)\,\mathrm{d}t = \frac{1}{2}(2 - 2) = 0$. Norma: $\lVert \ell_2 \rVert_2^2 = \int_{-1}^1 \frac{1}{4}(3t^2 - 1)^2\,\mathrm{d}t = \frac{1}{4}\left(\frac{18}{5} - 4 + 2\right) = \frac{2}{5}$. Gram–Schmidt pro $t^2$: $t^2 - \frac{\langle t^2 \mid 1 \rangle}{\langle 1 \mid 1 \rangle} \cdot 1 - \frac{\langle t^2 \mid t \rangle}{\langle t \mid t \rangle}\,t = t^2 - \frac{2/3}{2} - 0 = t^2 - \frac{1}{3} = \frac{2}{3}\ell_2(t)$.

**Dron (slajdy 8–10).** K výpočtu se hodí ortonormální báze z [[Legendrovy polynomy|Legendrových polynomů]]. Naměřená dráha dronu je $f \in C([-1; 1])$, zatížená šumem senzorů. Chceme tři trendy: statickou polohu $T_0$, rychlost $T_1$ a zrychlení $T_2$, tedy $f^*(t) = T_0 + T_1 t + T_2 t^2$. Kvůli vyhlazení šumu se volí $L^2$-norma. Postup:

1. spočítat $\langle f \mid q_0 \rangle$, $\langle f \mid q_1 \rangle$, $\langle f \mid q_2 \rangle$ (tři integrály) a z nich $f^* = \sum \langle f \mid q_i \rangle q_i$;
2. trendy jsou [[souřadnice]] $f^*$ v bázi $B = (1, t, t^2)$, a ty dá [[matice přechodu]] z $Q$ do $B$:
$$
\begin{pmatrix} T_0 \\ T_1 \\ T_2 \end{pmatrix} = \operatorname{coord}_B(f^*) = T_{Q \mapsto B} \cdot \begin{pmatrix} \langle f \mid q_0 \rangle \\ \langle f \mid q_1 \rangle \\ \langle f \mid q_2 \rangle \end{pmatrix}.
$$

> [!obrazek] Legendrovy polynomy a vyhlazená dráha dronu
> ![[ma118-legendre.png]]
> *Vlevo $\ell_0$ (modrá), $\ell_1$ (oranžová), $\ell_2$ (zelená) na $[-1; 1]$. Vpravo modře zašuměná naměřená dráha $f$, oranžově její projekce $f^* = T_0 + T_1t + T_2t^2$ na polynomy stupně $\leq 2$.*

### Fourierovy koeficienty a komprese zvuku (slajdy 11–12)

> [!definice] Definice · handout 10A, slajdy 11–12 (trigonometrický polynom, Fourierovy koeficienty)
> **Trigonometrický polynom** stupně nejvýše $n$ na $[-\pi; \pi]$ je funkce tvaru
> $$
> a_0 + \sum_{k=1}^{n}\bigl(a_k\cos(kt) + b_k\sin(kt)\bigr).
> $$
> Funkce $1, \cos t, \dots, \cos nt, \sin t, \dots, \sin nt$ tvoří **ortogonální** bázi prostoru $W$ takových polynomů vzhledem k $\int_{-\pi}^{\pi} fg$. Ortogonální projekce $f \in C([-\pi; \pi])$ na $W$ má **Fourierovy koeficienty**
> $$
> a_0 = \frac{\langle f \mid 1 \rangle}{\langle 1 \mid 1 \rangle}, \qquad a_k = \frac{\langle f \mid \cos kt \rangle}{\langle \cos kt \mid \cos kt \rangle}, \qquad b_k = \frac{\langle f \mid \sin kt \rangle}{\langle \sin kt \mid \sin kt \rangle}.
> $$

^def-fourier

> [!lidsky] Lidsky
> Zvuk rozložíš na „čisté tóny“ $\cos kt$, $\sin kt$. Fourierův koeficient říká, jak hlasitě v signálu zní $k$-tá harmonická. Báze je jen ortogonální, ne ortonormální (norma $\cos kt$ je $\sqrt{\pi}$), proto se dělí $\langle \cos kt \mid \cos kt \rangle$. Když necháš jen prvních pár tónů a zbytek zahodíš, dostaneš nejjednodušší **ztrátovou kompresi**: uložíš $2n + 1$ čísel místo celé funkce.

> [!example] Příklad
> $f(t) = t$ na $[-\pi; \pi]$, stupeň $\leq 3$. $f$ je lichá, takže $a_0 = a_k = 0$. Pro sinusy: $\langle t \mid \sin kt \rangle = \frac{2\pi(-1)^{k+1}}{k}$ (per partes) a $\langle \sin kt \mid \sin kt \rangle = \pi$, tedy $b_k = \frac{2(-1)^{k+1}}{k}$:
> $$
> f^*(t) = 2\sin t - \sin 2t + \tfrac{2}{3}\sin 3t.
> $$
> Ortogonalita na ukázku: $\int_{-\pi}^{\pi}\cos t \sin 2t\,\mathrm{d}t = 0$ (lichá funkce).

> [!obrazek] Trigonometrická aproximace
> ![[ma118-fourier.png]]
> *Modře $f(t) = t$, zeleně čárkovaně aproximace stupně 1 ($2\sin t$), oranžově stupně 3. Čím víc harmonických, tím blíž (v $L^2$-normě). U krajů $\pm\pi$ zůstává chyba velká, protože každý sinus je tam nula.*

## §4 Aproximace v sup-normě (slajdy 13–17)

V sup-normě úloha [[nejlepší aproximace funkce|nejlepší aproximace]] vypadá stejně, ale ortogonální projekce nepomůže: [[věta o sup-normě a skalárním součinu|sup-norma nevzniká ze skalárního součinu]], takže kolmost a „stín“ nemají smysl. Místo toho platí:

> [!veta] Věta · handout 10A, slajd 14 (Čebyševova věta o ekvioscilaci)
> ==Ať $f \in C([a; b])$ a $W_n$ je podprostor polynomiálních funkcí stupně nejvýše $n$.== Následující podmínky jsou ekvivalentní:
> 1. **$f^* \in W_n$ minimalizuje $\lVert f - f^* \rVert_\infty$** (je nejlepší aproximace v sup-normě).
> 2. **V $[a; b]$ existuje aspoň $n + 2$ bodů $t_0 < t_1 < \dots < t_{n+1}$**, pro které
> $$
> f(t_k) - f^*(t_k) = (-1)^k \cdot \sigma \cdot \lVert f - f^* \rVert_\infty, \qquad k = 0, \dots, n + 1,
> $$
> kde $\sigma \in \{-1, 1\}$ je pevné.
>
> Důkaz se zde neuvádí (není těžký, ale je technický).

^veta-cebysev

> [!lidsky] Lidsky
> Nejlepší aproximace v nejhorším bodě je ta, jejíž chyba „kmitá“ mezi $+E$ a $-E$ co nejvíckrát: aspoň $(n + 2)$-krát se střídavým znaménkem dosáhne maximální chyby. Kdyby chyba byla někde nahoře jen jednou, šlo by polynom kousek posunout a chybu zmenšit.

> [!example] Příklad
> $f(t) = \lvert t \rvert$ na $[-1; 1]$, $n = 2$, $f^*(t) = t^2 + \frac{1}{8}$. Chyba $\lvert t \rvert - t^2 - \frac{1}{8}$ má v bodech $-1, -\frac{1}{2}, 0, \frac{1}{2}, 1$ hodnoty $-\frac{1}{8}, +\frac{1}{8}, -\frac{1}{8}, +\frac{1}{8}, -\frac{1}{8}$ a jinde je v absolutní hodnotě menší. To je 5 bodů, potřeba je $n + 2 = 4$, takže **$t^2 + \frac{1}{8}$ je nejlepší kvadratická aproximace v sup-normě** s chybou $\frac{1}{8}$. Nejlepší v $L^2$-normě je jiný polynom, $\frac{15}{16}t^2 + \frac{3}{16}$, a v sup-normě má chybu $\frac{3}{16}$.

> [!obrazek] Ekvioscilace chyby
> ![[ma118-cebysev.png]]
> *Nahoře modře $\lvert t \rvert$, oranžově nejlepší aproximace v sup-normě $t^2 + \frac{1}{8}$, zeleně čárkovaně nejlepší v $L^2$-normě $\frac{15}{16}t^2 + \frac{3}{16}$. Dole jejich chybové funkce: oranžová se v 5 červených bodech střídavě dotkne $\pm\frac{1}{8}$, zelená má maximum $\frac{3}{16}$ v nule.*

> [!pozor] Kontrola sinusové aproximace ze slajdu 15
> Slajd 15 uvádí pro $\sin t$ na $[-\pi; \pi]$ aproximaci $0{,}8542\,t - 0{,}0934\,t^3$. Číselně: chyba má uvnitř extrémy $\pm 0{,}083$, ale v krajních bodech $\pm\pi$ je $\pm 0{,}212$, takže na celém $[-\pi; \pi]$ ekvioscilace nenastává. Polynom je blízko projekci v $L^2$-normě ($0{,}857\,t - 0{,}0934\,t^3$). Nejlepší lichý kubický polynom v sup-normě na $[-\pi; \pi]$ vychází přibližně $0{,}8245\,t - 0{,}0869\,t^3$ s chybou $0{,}105$. Ekvioscilaci si proto vždy ověř výpočtem chyby.

> [!navic] Jak $f^*$ v sup-normě najít (slajd 17)
> Čebyševova věta jen pozná správnou odpověď, nedává vzorec. Prakticky se $f^*$ hledá numericky, nejčastěji **Remezovým algoritmem** (E. Y. Remez, 1934), který stojí na [[Čebyševova věta o ekvioscilaci|Čebyševově větě]]: zvolí se $n + 2$ bodů, z rovnic „chyba v nich je střídavě $\pm E$“ se spočítá polynom a $E$, pak se body přesunou do extrémů skutečné chyby a vše se opakuje, dokud chyba neekvioscituje.

^remez

## §5 Sobolevova norma (slajdy 18–24)

Na $[0; 1]$ srovnej plynulý pohyb $f(t) = t^2$ s roztřeseným $g(t) = t^2 + 0{,}1 \cdot \sin(100t)$. Obě funkce jsou v [[prostor Cᵏ|$C^2([0; 1])$]]. Výpočty (numericky):

| | $\lVert \cdot \rVert_2^2$ | $\lVert (\cdot)' \rVert_2^2$ | $\lVert (\cdot)'' \rVert_2^2$ |
| --- | --- | --- | --- |
| $f$ | $0{,}2$ | $\frac{4}{3} \approx 1{,}33$ | $4$ |
| $g$ | $\approx 0{,}2033$ | $\approx 50{,}91$ | $\approx 502\,182$ |

$L^2$-normy poloh jsou skoro stejné ($0{,}447$ a $0{,}451$) a $\lVert f - g \rVert_\infty = 0{,}1$: $L^2$-norma měří jen polohu a ta se liší málo. Rozdíl je až v **rychlosti** a **zrychlení**: derivace $g$ kmitají s amplitudou $10$ a $1000$.

> [!definice] Definice · handout 10A, slajd 22 (Sobolevova norma)
> Pro $f \in C^k([a; b])$ je **Sobolevova norma**
> $$
> \lVert f \rVert_{W^{2,k}([a; b])} = \sqrt{\sum_{i=0}^{k}\int_a^b \bigl(f^{(i)}(t)\bigr)^2\,\mathrm{d}t}.
> $$
> Vzniká ze skalárního součinu $\langle f \mid g \rangle = \sum_{i=0}^{k}\int_a^b f^{(i)}(t) \cdot g^{(i)}(t)\,\mathrm{d}t$ na [[prostor Cᵏ|$C^k([a; b])$]]. Pro $k = 0$ je to $L^2$-norma.

^def-sobolev

> [!lidsky] Lidsky
> $L^2$-norma sečte plochu chyby polohy. Sobolevova norma k tomu přičte plochu chyby rychlosti ($f'$), zrychlení ($f''$) atd. Funkce jsou si v ní blízko, jen když se podobají polohou **i** tím, jak se mění.

> [!example] Příklad
> Kvadráty Sobolevových norem: $\lVert f \rVert_{W^{2,1}}^2 = 0{,}2 + 1{,}33 \approx 1{,}53$ proti $\lVert g \rVert_{W^{2,1}}^2 \approx 0{,}2 + 50{,}91 \approx 51{,}11$; $\lVert f \rVert_{W^{2,2}}^2 \approx 5{,}53$ proti $\lVert g \rVert_{W^{2,2}}^2 \approx 502\,232$. Norma $W^{2,0}$ ($= L^2$) neodhalila nic, $W^{2,1}$ rozkmit rychlosti a $W^{2,2}$ extrémní rozkmit zrychlení.

> [!obrazek] Plynulý a roztřesený pohyb
> ![[ma118-sobolev.png]]
> *Modře plynulé $f(t) = t^2$, oranžově roztřesené $g(t) = t^2 + 0{,}1\sin(100t)$. Vlevo polohy (skoro stejné), uprostřed rychlosti (oranžová kmitá $\pm 10$), vpravo zrychlení (oranžová kmitá $\pm 1000$).*

> [!navic] Prostor $W^{2,k}$
> Prostor se Sobolevovou normou se značí $W^{2,k}([a; b])$. Přesně je to jisté zúplnění $C^k([a; b])$ (přidají se „limity“, které v $C^k$ chybí), podrobnosti patří do funkcionální analýzy. Celá přednáška je nahlédnutí do aplikací: podrobněji Dahlquist a Björck, *Numerical methods in scientific computing* a Kreyszig, *Introductory functional analysis with applications*.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že $\lVert f \rVert_2 \leq \sqrt{b - a} \cdot \lVert f \rVert_\infty$ pro $f \in C([a; b])$.
> $f^2(t) \leq \lVert f \rVert_\infty^2$ pro každé $t$, takže $\lVert f \rVert_2^2 = \int_a^b f^2 \leq$ **$(b - a)\,\lVert f \rVert_\infty^2$** (plocha pod grafem je nejvýš obdélník). Odmocnit.

> [!karta|02]- Plyne z blízkosti funkcí v sup-normě blízkost v $L^2$-normě? A naopak?
> **Ano:** $\lVert f - g \rVert_2 \leq \sqrt{b - a}\,\lVert f - g \rVert_\infty$. **Naopak ne:** špičky $f_n$ mají $\lVert f_n \rVert_\infty = n$, ale $\lVert f_n \rVert_2 = \sqrt{1/3}$, takže žádná konstanta $c$ s $\lVert f \rVert_\infty \leq c\,\lVert f \rVert_2$ neexistuje.

> [!karta|03]- Jak se v $L^2$-normě najde nejlepší aproximace $f$ v podprostoru $W$ a proč se hodí ortonormální báze?
> $f^*$ je **ortogonální projekce** $\operatorname{proj}_W f$. S ortonormální bází $(q_i)$ je $f^* = \sum_i \langle f \mid q_i \rangle q_i$: stačí **skalární součiny (integrály)**, žádná soustava rovnic.

> [!karta|04]- Proč je ortogonální projekce nejlepší aproximace v $L^2$-normě (myšlenka důkazu)?
> Chyba $f - f^*$ je **kolmá na $W$**. Pro $w \in W$ je $f^* - w \in W$, a podle **Pythagorovy věty** $\lVert f - w \rVert_2^2 = \lVert f - f^* \rVert_2^2 + \lVert f^* - w \rVert_2^2 \geq \lVert f - f^* \rVert_2^2$.

> [!karta|05]- Proč se nejlepší aproximace v sup-normě nedá spočítat ortogonální projekcí?
> Sup-norma **nevzniká ze skalárního součinu** (selže rovnoběžníková rovnost), takže v ní nemá smysl kolmost ani projekce. Nejlepší aproximaci pozná **Čebyševova věta** a hledá se numericky (Remezův algoritmus).

> [!karta|06]- Proč nejlepší aproximace v sup-normě nemůže mít chybu, která dosáhne $+E$ a nikde $-E$ (myšlenka Čebyševovy věty)?
> Pak by šlo $f^*$ **posunout o malou konstantu** směrem k $f$: všechny kladné chyby se zmenší a záporné nedosáhnou $-E$, takže $\lVert f - f^* \rVert_\infty$ klesne, **spor**. Polynom stupně $n$ takhle „opraví“ až $n + 1$ střídání, proto jich nejlepší má aspoň **$n + 2$**.

> [!karta|07]- Čím se liší nejlepší aproximace v $L^2$-normě a v sup-normě? Kdy kterou použít?
> $L^2$ minimalizuje **celkovou plochu** chyby (vyhladí šum, např. trendy dronu), sup-norma **nejhorší bod** (zaručená maximální chyba, safety critical). Výsledky se liší: konstanta pro $t^2$ na $[0; 1]$ je $\frac{1}{3}$ v $L^2$, ale **$\frac{1}{2}$** v sup-normě.

> [!karta|08]- Jak se z projekce na Legendrovy polynomy dostanou trendy dronu $T_0$, $T_1$, $T_2$?
> Spočítej $\langle f \mid q_i \rangle$ pro ortonormální bázi $Q = (q_0, q_1, q_2)$, to jsou souřadnice $f^*$ v bázi $Q$. Trendy jsou souřadnice v bázi $B = (1, t, t^2)$: **$(T_0, T_1, T_2)^{\mathsf{T}} = T_{Q \mapsto B} \cdot (\langle f \mid q_0 \rangle, \langle f \mid q_1 \rangle, \langle f \mid q_2 \rangle)^{\mathsf{T}}$** (matice přechodu).

> [!karta|09]- Co u zvukového signálu znamenají Fourierovy koeficienty a proč je náhrada $f \mapsto f^*$ ztrátová komprese?
> $a_k$, $b_k$ jsou **amplitudy $k$-té harmonické frekvence**. $f^*$ si pamatuje jen $2n + 1$ čísel (tóny do $n$), vyšší harmonické **zahodí**: méně dat, ale ztráta informace.

> [!karta|10]- Proč $L^2$-norma nepozná, že $g(t) = t^2 + 0{,}1\sin(100t)$ je roztřesený pohyb, a jak to řeší Sobolevova norma?
> $L^2$ měří jen **polohu**: $\lVert f \rVert_2^2 = 0{,}2$ a $\lVert g \rVert_2^2 \approx 0{,}2033$. Sobolevova norma přičte i $\int (f')^2$, $\int (f'')^2$: pro $g$ vyjdou **$\approx 50{,}9$ a $\approx 502\,182$** proti $1{,}33$ a $4$ u $f = t^2$.

> [!karta|11]- Ze kterého skalárního součinu vzniká Sobolevova norma $\lVert \cdot \rVert_{W^{2,k}}$ a proč je to norma na $C^k([a; b])$?
> Z **$\langle f \mid g \rangle = \sum_{i=0}^{k}\int_a^b f^{(i)}g^{(i)}$**. Je to součet $L^2$-skalárních součinů derivací, takže symetrie a linearita platí po sčítancích; pozitivní definitnost dá už člen $i = 0$ ($\int f^2 = 0 \Rightarrow f = 0$). Každý skalární součin indukuje normu.

> [!karta|12]- Proč se v projekci na trigonometrické polynomy dělí $\langle \cos kt \mid \cos kt \rangle$?
> Báze $1, \cos kt, \sin kt$ je jen **ortogonální**, ne ortonormální: $\langle \cos kt \mid \cos kt \rangle = \pi$, $\langle 1 \mid 1 \rangle = 2\pi$. Projekce na kolmý vektor $u$ je **$\frac{\langle f \mid u \rangle}{\langle u \mid u \rangle}\,u$**; pro jednotkové $u$ by dělení odpadlo.

> [!karta|21]- Kolik bodů střídavé odchylky (ekvioscilace) má nejlepší sup-aproximace polynomem stupně nejvýše $n$? Ukaž to na nejlepší konstantě ($n = 0$) pro $f(t) = t^2$ na $[0; 1]$ a vysvětli, proč by méně bodů nestačilo.
> Podle Čebyševovy věty **aspoň $n + 2$ bodů**. Pro $n = 0$: nejlepší konstanta je **$f^* = \frac{1}{2}$** (střed mezi $\min f = 0$ a $\max f = 1$), $\lVert f - f^* \rVert_\infty = \frac{1}{2}$ a odchylka $f - f^*$ je $-\frac{1}{2}$ v $t = 0$ a $+\frac{1}{2}$ v $t = 1$: **2 body se střídavým znaménkem**.
> Kdyby maximální odchylka nastala jen s jedním znaménkem (např. jen nahoře), šlo by konstantu o kousek posunout tím směrem a **chybu zmenšit**, takže by aproximace nebyla nejlepší.

> [!karta|22]- Dokažte nebo vyvraťte: existuje $c > 0$ takové, že $\lVert f \rVert_\infty \leq c\lVert f \rVert_2$ pro všechna $f \in C([0; 1])$.
> **Tvrzení neplatí** (vyvrátíme úzkými špičkami). Pro $n \in \mathbb{N}$ ať $g_n(t) = 1 - nt$ na $[0; \frac{1}{n}]$ a $g_n(t) = 0$ na $(\frac{1}{n}; 1]$; $g_n$ je spojitá. Pak $\lVert g_n \rVert_\infty = g_n(0) = 1$ a $\lVert g_n \rVert_2^2 = \int_0^{1/n}(1 - nt)^2\,\mathrm{d}t = \frac{1}{3n}$, tedy $\lVert g_n \rVert_2 = \frac{1}{\sqrt{3n}}$. Kdyby takové $c$ existovalo, platilo by $1 \leq \frac{c}{\sqrt{3n}}$, tj. $n \leq \frac{c^2}{3}$, pro **všechna** $n$, což neplatí. Platí jen opačný odhad $\lVert f \rVert_2 \leq \sqrt{b - a}\,\lVert f \rVert_\infty$.

### Příklady na procvičení

> [!priklad|13]- Ověř odhad $\lVert f \rVert_2 \leq \sqrt{b - a}\,\lVert f \rVert_\infty$ pro $f(t) = t$ na $[0; 4]$.
> $\lVert f \rVert_2 = \sqrt{\int_0^4 t^2\,\mathrm{d}t} = \sqrt{\frac{64}{3}} \approx 4{,}62$, $\sqrt{4} \cdot \lVert f \rVert_\infty = 2 \cdot 4 = 8$. **$4{,}62 \leq 8$, platí.**

> [!priklad|14]- Najdi nejlepší konstantní aproximaci $f(t) = t^2$ na $[0; 1]$ v $L^2$-normě a v sup-normě.
> $L^2$: průměr $\int_0^1 t^2 = $ **$\frac{1}{3}$** (chyba $\frac{2\sqrt{5}}{15} \approx 0{,}30$). Sup-norma: **$\frac{1}{2}$**, chyba $\pm\frac{1}{2}$ v bodech $0$ a $1$ se střídavým znaménkem, to je $n + 2 = 2$ bodů pro $n = 0$ (Čebyšev).

> [!priklad|15]- Najdi nejlepší aproximaci $f(t) = t^3$ na $[-1; 1]$ polynomem stupně $\leq 1$ v $L^2$-normě.
> Báze $q_0 = \frac{1}{\sqrt{2}}$, $q_1 = \sqrt{\frac{3}{2}}\,t$: $\langle t^3 \mid q_0 \rangle = 0$, $\langle t^3 \mid q_1 \rangle = \sqrt{\frac{3}{2}} \cdot \frac{2}{5}$. **$f^* = \frac{3}{5}t$.** Kontrola: $\int_{-1}^1 (t^3 - \frac{3}{5}t)\,t\,\mathrm{d}t = \frac{2}{5} - \frac{2}{5} = 0$.

> [!priklad|16]- Ověř, že $\ell_0 = 1$ a $\ell_2 = \frac{1}{2}(3t^2 - 1)$ jsou kolmé na $[-1; 1]$, a spočítej $\lVert \ell_2 \rVert_2$.
> $\int_{-1}^1 \frac{1}{2}(3t^2 - 1)\,\mathrm{d}t = \frac{1}{2}(2 - 2) = 0$: **kolmé**. $\lVert \ell_2 \rVert_2^2 = \frac{1}{4}\int_{-1}^1 (9t^4 - 6t^2 + 1) = \frac{1}{4}\left(\frac{18}{5} - 4 + 2\right) = \frac{2}{5}$, **$\lVert \ell_2 \rVert_2 = \sqrt{\frac{2}{5}}$**.

> [!priklad|17]- Najdi nejlepší aproximaci $f(t) = t$ na $[-\pi; \pi]$ trigonometrickým polynomem stupně $\leq 3$ v $L^2$-normě.
> $f$ lichá: $a_0 = a_k = 0$. $\langle t \mid \sin kt \rangle = \frac{2\pi(-1)^{k+1}}{k}$, $\langle \sin kt \mid \sin kt \rangle = \pi$, tedy $b_k = \frac{2(-1)^{k+1}}{k}$. **$f^* = 2\sin t - \sin 2t + \frac{2}{3}\sin 3t$.**

> [!priklad|18]- Ověř Čebyševovou větou, že $t^2 + \frac{1}{8}$ je nejlepší aproximace $\lvert t \rvert$ na $[-1; 1]$ polynomem stupně $\leq 2$ v sup-normě.
> Chyba $e(t) = \lvert t \rvert - t^2 - \frac{1}{8}$: $e(-1) = -\frac{1}{8}$, $e(-\frac{1}{2}) = \frac{1}{8}$, $e(0) = -\frac{1}{8}$, $e(\frac{1}{2}) = \frac{1}{8}$, $e(1) = -\frac{1}{8}$, jinde $\lvert e \rvert < \frac{1}{8}$. **5 bodů se střídavým znaménkem $\geq n + 2 = 4$, je nejlepší**, chyba $\frac{1}{8}$.

> [!priklad|19]- Najdi nejlepší aproximaci $\lvert t \rvert$ na $[-1; 1]$ polynomem stupně $\leq 2$ v $L^2$-normě a srovnej její sup-chybu s $t^2 + \frac{1}{8}$.
> $\langle \lvert t \rvert \mid q_0 \rangle = \frac{1}{\sqrt{2}}$, $\langle \lvert t \rvert \mid q_1 \rangle = 0$ (lichá), $\langle \lvert t \rvert \mid q_2 \rangle = \frac{\sqrt{10}}{8}$, takže **$f^* = \frac{15}{16}t^2 + \frac{3}{16}$**. Sup-chyba $\frac{3}{16}$ (v nule) je **větší** než $\frac{1}{8}$; v $L^2$ je naopak lepší ($0{,}102$ proti $0{,}121$).

> [!priklad|20]- Spočítej $\lVert t^2 \rVert_{W^{2,1}}^2$ a $\lVert t^2 \rVert_{W^{2,2}}^2$ na $[0; 1]$.
> $\int_0^1 t^4 = \frac{1}{5}$, $\int_0^1 (2t)^2 = \frac{4}{3}$, $\int_0^1 2^2 = 4$. **$\lVert t^2 \rVert_{W^{2,1}}^2 = \frac{23}{15} \approx 1{,}53$, $\lVert t^2 \rVert_{W^{2,2}}^2 = \frac{83}{15} \approx 5{,}53$.**

---
← [[MA1 17 – Skalární součin, L²-norma a okolí funkcí|25. 11. 2026 Skalární součin, L²-norma a okolí funkcí]] · [[MA1 19 – Nekonečné řady, nutná podmínka a srovnávací test|2. 12. 2026 Nekonečné řady, nutná podmínka a srovnávací test]] →

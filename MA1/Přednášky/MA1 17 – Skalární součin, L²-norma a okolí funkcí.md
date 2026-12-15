---
predmet: MA1
prednaska: 17
datum: 2026-11-25
zdroj: "handout 9B (slajdy 16–21), handout 10A (slajdy 3–4)"
tags: [prednaska, MA1]
---

# MA1 17 – Skalární součin, L²-norma a okolí funkcí

*Přednáška 17 · středa 25. 11. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 9B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout09b.pdf) · [handout 10A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout10a.pdf)

Témata: `norma a skalární součin` `‖x‖ = √⟨x|x⟩` `rovnoběžníková rovnost` `sup-norma nevzniká ze skalárního součinu` `safety critical` `⟨f|g⟩ = ∫ₐᵇ fg` `∫ f² = 0 ⇒ f = 0` `L²-norma ‖f‖₂` `otevřené ε-okolí funkce` `pás v ‖·‖∞, plocha v ‖·‖₂`

Minule jsme na prostoru spojitých funkcí $C([a; b])$ zavedli normu a první konkrétní, sup-normu, která měří chybu v nejhorším bodě. Dnes se ptáme, odkud norma může přijít: z lineární algebry víme, že skalární součin dá normu, ale obráceně to nejde. Sup-norma ze skalárního součinu nevzniká, takže v ní nejsou úhly ani kolmost. Integrál $\int_a^b fg$ skalární součin je a dá $L^2$-normu, která měří „celkovou energii“ chyby. Nakonec obě normy použijeme k popisu okolí funkce.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| skalární součin | symetrický, lineární, $\langle \vec{x} \mid \vec{x} \rangle > 0$ pro $\vec{x} \neq \vec{0}$ | $\langle (1; 2) \mid (3; 4) \rangle = 11$ |
| norma ze skalárního součinu | $\lVert \vec{x} \rVert = \sqrt{\langle \vec{x} \mid \vec{x} \rangle}$; obráceně to nejde | $\lVert (3; 4) \rVert = 5$ |
| rovnoběžníková rovnost | $\lVert x - y \rVert^2 + \lVert x + y \rVert^2 = 2(\lVert x \rVert^2 + \lVert y \rVert^2)$ platí pro normu ze skal. součinu | součet čtverců úhlopříček = součet čtverců stran |
| sup-norma není ze skal. součinu | rovnoběžníková rovnost pro $\lVert \cdot \rVert_\infty$ selže | $f = 1$, $g = t$ na $[0; 1]$: $5 \neq 4$ |
| $L^2$-skalární součin | $\langle f \mid g \rangle = \int_a^b f(t)\,g(t)\,\mathrm{d}t$ | $\langle t \mid t^2 \rangle = \frac{1}{4}$ na $[0; 1]$ |
| věta o nulovém integrálu | $f \geq 0$ spojitá, $\int_a^b f = 0$ $\Rightarrow$ $f = 0$ | bez spojitosti neplatí |
| $L^2$-norma | $\lVert f \rVert_2 = \sqrt{\int_a^b f^2}$ | $\lVert t \rVert_2 = \frac{1}{\sqrt{3}}$ na $[0; 1]$ |
| otevřené ε-okolí funkce | $U_\varepsilon(f) = \{g \mid \lVert f - g \rVert < \varepsilon\}$ | v $\lVert \cdot \rVert_\infty$ pás $\pm\varepsilon$ kolem grafu |

## §1 Připomenutí: prostory funkcí a norma

$C^k([a; b])$ je [[lineární prostor]] nad $\mathbb{R}$ všech funkcí na $[a; b]$ se spojitými derivacemi až do řádu $k$ ([[prostor Cᵏ]], minule), a pro $k \geq m$ je $C^k([a; b])$ podprostor $C^m([a; b])$ ([[věta o vnoření prostorů Cᵏ]]). Prostor $C^0([a; b]) = C([a; b])$ jsou všechny spojité funkce.

[[norma|Norma]] na lineárním prostoru $L$ nad $\mathbb{R}$ je zobrazení $\lVert - \rVert : L \to \mathbb{R}$, které pro všechna $\vec{x}, \vec{y} \in L$ a $r \in \mathbb{R}$ splňuje

1. $\lVert \vec{x} \rVert \geq 0$ a $\lVert \vec{x} \rVert = 0 \iff \vec{x} = \vec{0}$,
2. $\lVert r\vec{x} \rVert = \lvert r \rvert \cdot \lVert \vec{x} \rVert$,
3. $\lVert \vec{x} + \vec{y} \rVert \leq \lVert \vec{x} \rVert + \lVert \vec{y} \rVert$ (trojúhelníková nerovnost: v rovnoběžníku je úhlopříčka $\vec{x} + \vec{y}$ nejvýš tak dlouhá jako cesta po stranách).

Na $C([a; b])$ už máme [[sup-norma|sup-normu]] $\lVert f \rVert_\infty = \max_{t \in [a; b]} \lvert f(t) \rvert$ (slajd 18).

## §2 Skalární součin a norma z něj (slajd 17)

> [!definice] Definice · připomenutí z lineární algebry (handout 9B, slajd 17 připomíná jen řetězec skalární součin ⇒ norma ⇒ vzdálenost, samotnou definici neuvádí)
> Buď $L$ lineární prostor nad $\mathbb{R}$. **Skalární součin** na $L$ je zobrazení $\langle - \mid - \rangle : L \times L \to \mathbb{R}$, které pro všechna $\vec{x}, \vec{y} \in L$ splňuje
> 1. $\langle \vec{x} \mid \vec{y} \rangle = \langle \vec{y} \mid \vec{x} \rangle$ (symetrie),
> 2. zobrazení $\langle \vec{x} \mid - \rangle : L \to \mathbb{R}$ je lineární, tj. $\left\langle \vec{x} \;\middle|\; \sum_{i=1}^k r_i\vec{y}_i \right\rangle = \sum_{i=1}^k r_i\langle \vec{x} \mid \vec{y}_i \rangle$,
> 3. $\langle \vec{x} \mid \vec{x} \rangle \geq 0$ a $\langle \vec{x} \mid \vec{x} \rangle = 0 \iff \vec{x} = \vec{0}$ (pozitivní definitnost).

^def-skalarni-soucin

> [!lidsky] Lidsky
> Skalární součin bere dva vektory a vrátí číslo, které říká, „jak moc míří stejným směrem“. Z něj se dá spočítat délka ($\langle \vec{x} \mid \vec{x} \rangle$ je délka na druhou), úhel i kolmost ($\langle \vec{x} \mid \vec{y} \rangle = 0$). Díky symetrii je lineární v obou argumentech.

> [!example] Příklad
> Na $\mathbb{R}^2$ je $\langle (x_1; x_2) \mid (y_1; y_2) \rangle = x_1y_1 + x_2y_2$ skalární součin, třeba $\langle (1; 2) \mid (3; 4) \rangle = 3 + 8 = 11$ a $\langle (1; 0) \mid (0; 1) \rangle = 0$ (kolmé). Nepříklad: $\langle \vec{x} \mid \vec{y} \rangle = x_1y_1$ selže na (3), protože $\langle (0; 1) \mid (0; 1) \rangle = 0$, ačkoli $(0; 1) \neq \vec{0}$.

> [!veta] Věta · připomenutí z lineární algebry, slajd 17
> ==Je-li $\langle - \mid - \rangle$ skalární součin na $L$==, pak **$\lVert \vec{x} \rVert = \sqrt{\langle \vec{x} \mid \vec{x} \rangle}$ je norma na $L$** (norma *indukovaná* skalárním součinem). **Obrácená implikace neplatí:** existují normy, které z žádného skalárního součinu nevznikají.
> > [!note]- Důkaz
> > (1) plyne z pozitivní definitnosti, (2) z $\langle r\vec{x} \mid r\vec{x} \rangle = r^2\langle \vec{x} \mid \vec{x} \rangle$ a $\sqrt{r^2} = \lvert r \rvert$. Pro (3) se použije Cauchyova–Schwarzova nerovnost $\lvert \langle \vec{x} \mid \vec{y} \rangle \rvert \leq \lVert \vec{x} \rVert\,\lVert \vec{y} \rVert$ (z lineární algebry):
> > $$
> > \lVert \vec{x} + \vec{y} \rVert^2 = \lVert \vec{x} \rVert^2 + 2\langle \vec{x} \mid \vec{y} \rangle + \lVert \vec{y} \rVert^2 \leq \lVert \vec{x} \rVert^2 + 2\lVert \vec{x} \rVert\,\lVert \vec{y} \rVert + \lVert \vec{y} \rVert^2 = (\lVert \vec{x} \rVert + \lVert \vec{y} \rVert)^2.
> > $$
> > Že obrácení neplatí, ukazuje sup-norma v §3.

^veta-norma-ze-skalarniho-soucinu

> [!lidsky] Lidsky
> Ze skalárního součinu dostaneš délku zadarmo: „délka je odmocnina ze součinu vektoru se sebou“. Obráceně ale ne každá rozumná délka má za sebou skalární součin; řetězec je **skalární součin ⇒ norma ⇒ vzdálenost** a žádnou šipku nejde otočit.

> [!example] Příklad
> Standardní skalární součin na $\mathbb{R}^2$ dá eukleidovskou délku $\lVert (3; 4) \rVert = \sqrt{9 + 16} = 5$. Norma $\lVert (x; y) \rVert = \lvert x \rvert + \lvert y \rvert$ je norma, ale z žádného skalárního součinu nevzniká (viz rovnoběžníková rovnost níže).

> [!veta] Rovnoběžníková rovnost
> ==Je-li norma $\lVert - \rVert$ na $L$ indukovaná skalárním součinem==, pak pro všechna $\vec{x}, \vec{y} \in L$
> $$
> \lVert \vec{x} - \vec{y} \rVert^2 + \lVert \vec{x} + \vec{y} \rVert^2 = 2\left(\lVert \vec{x} \rVert^2 + \lVert \vec{y} \rVert^2\right).
> $$
> > [!note]- Důkaz
> > Roznásobením podle symetrie a linearity: $\lVert \vec{x} \pm \vec{y} \rVert^2 = \langle \vec{x} \pm \vec{y} \mid \vec{x} \pm \vec{y} \rangle = \lVert \vec{x} \rVert^2 \pm 2\langle \vec{x} \mid \vec{y} \rangle + \lVert \vec{y} \rVert^2$. Sečtením se členy $\pm 2\langle \vec{x} \mid \vec{y} \rangle$ odečtou.

^veta-rovnobeznikova-rovnost

> [!lidsky] Lidsky
> V rovnoběžníku je součet čtverců obou úhlopříček roven součtu čtverců všech čtyř stran. Platí to vždy, když délka pochází ze skalárního součinu, takže je to **test**: kde rovnost selže, tam skalární součin za normou není.

> [!example] Příklad
> V $\mathbb{R}^2$ s eukleidovskou normou, $\vec{x} = (1; 0)$, $\vec{y} = (0; 1)$: $\lVert \vec{x} - \vec{y} \rVert^2 + \lVert \vec{x} + \vec{y} \rVert^2 = 2 + 2 = 4 = 2(1 + 1)$. ✓ S normou $\lvert x \rvert + \lvert y \rvert$: vlevo $2^2 + 2^2 = 8$, vpravo $2(1 + 1) = 4$. ✗ Tato norma tedy ze skalárního součinu nevzniká.

## §3 Sup-norma ze skalárního součinu nevzniká (slajd 19)

> [!veta] Věta · handout 9B, slajd 19
> **Norma $\lVert - \rVert_\infty$ na $C([a; b])$ nevzniká z žádného skalárního součinu.**
> > [!note]- Důkaz
> > Stačí najít $f, g$, pro které selže rovnoběžníková rovnost. Vezměme $f(t) = 1$, $g(t) = \frac{t - a}{b - a}$. Pak
> > $$
> > f(t) - g(t) = 1 - \frac{t - a}{b - a} = \frac{b - a - t + a}{b - a} = \frac{b - t}{b - a}, \qquad f(t) + g(t) = \frac{t - a}{b - a} + 1.
> > $$
> > $g$ roste z $0$ do $1$, $f - g$ klesá z $1$ do $0$, $f + g$ roste z $1$ do $2$, takže
> > $$
> > \lVert f \rVert_\infty = \lVert g \rVert_\infty = 1, \qquad \lVert f - g \rVert_\infty = 1, \qquad \lVert f + g \rVert_\infty = 2.
> > $$
> > Levá strana: $\lVert f - g \rVert_\infty^2 + \lVert f + g \rVert_\infty^2 = 1^2 + 2^2 = 5$. Pravá strana: $2(\lVert f \rVert_\infty^2 + \lVert g \rVert_\infty^2) = 2(1 + 1) = 4$. Protože $5 \neq 4$, rovnoběžníková rovnost neplatí a sup-norma nemůže být indukovaná skalárním součinem.

^veta-sup-norma-neni-ze-sp

> [!lidsky] Lidsky
> [[sup-norma|Sup-norma]] je dobrá „délka“, ale nemá za sebou [[skalární součin]]. Poznáš to na obyčejném [[rovnoběžníková rovnost|rovnoběžníku]] ze dvou funkcí: čtverce úhlopříček dají $5$, čtverce stran $4$.

> [!example] Příklad
> Pro $[a; b] = [0; 1]$ je $f = 1$, $g = t$, $f - g = 1 - t$ (maximum $1$ v $t = 0$), $f + g = 1 + t$ (maximum $2$ v $t = 1$). Na obrázku vpravo.

> [!obrazek] Rovnoběžníková rovnost a sup-norma
> ![[ma117-rovnobeznik.png]]
> *Vlevo v $\mathbb{R}^2$ modrý $\vec{x}$, oranžový $\vec{y}$, zelená úhlopříčka $\vec{x} + \vec{y}$ a červená $\vec{x} - \vec{y}$: s eukleidovskou délkou rovnost platí. Vpravo na $[0; 1]$ modrá $f = 1$, oranžová $g = t$, červeně čárkovaně $f - g$ (maximum $1$) a zeleně čárkovaně $f + g$ (maximum $2$): v sup-normě vyjde $5 \neq 4$.*

> [!navic] Co z toho plyne (slajd 19)
> V $C([a; b])$ se sup-normou nemá smysl mluvit o **kolmosti**, a tedy ani o **ortogonálních projekcích**, Gramově–Schmidtově ortogonalizaci a dalších nástrojích, které potřebují skalární součin. Sup-norma přesto zůstává správnou mírou pro úlohy, kde se nesmí nikde moc chybovat.

**Safety critical situace.** Dron má letět podle plánu $p$ a skutečná dráha je $s$, obě jako funkce času na $[a; b]$. Aby nenarazil, nesmí se **v žádném okamžiku** od plánu odchýlit o víc než bezpečnou rezervu $\varepsilon$, tj. požadujeme, aby $\lVert s - p \rVert_\infty$ bylo malé (menší než $\varepsilon$). Průměrná odchylka nestačí: jeden velký výkyv znamená zeď.

> [!obrazek] Safety critical: dráha v pásu kolem plánu
> ![[ma117-dron.png]]
> *Modře plán $p$, oranžově skutečná dráha $s$, zeleně pás $\pm\varepsilon$ kolem plánu. Červená úsečka je největší odchylka, $\lVert s - p \rVert_\infty$; dokud je menší než $\varepsilon$, dráha z pásu nevyjede.*

## §4 $L^2$-skalární součin a $L^2$-norma (slajdy 20–21)

> [!definice] Definice · handout 9B, slajd 20
> Na $C([a; b])$ definujeme pro $f, g \in C([a; b])$
> $$
> \langle f \mid g \rangle = \int_a^b f(t) \cdot g(t)\,\mathrm{d}t.
> $$

^def-l2-skalarni-soucin

> [!lidsky] Lidsky
> Funkce je „vektor s nekonečně mnoha složkami“, jednou pro každé $t$. Skalární součin na $\mathbb{R}^n$ je $\sum x_iy_i$, tedy součet součinů složek; u funkcí se součet nahradí [[určitý integrál|integrálem]] součinu hodnot.

> [!example] Příklad
> Na $[0; 1]$: $\langle t \mid t^2 \rangle = \int_0^1 t^3\,\mathrm{d}t = \frac{1}{4}$, $\langle 1 \mid t \rangle = \int_0^1 t\,\mathrm{d}t = \frac{1}{2}$. Na $[-1; 1]$ je $\langle 1 \mid t \rangle = \int_{-1}^1 t\,\mathrm{d}t = 0$: funkce $1$ a $t$ jsou tam **kolmé**.

> [!veta] Věta · handout 9B, slajdy 20–21
> 1. **$\langle f \mid g \rangle = \int_a^b fg$ je skalární součin na $C([a; b])$.**
> 2. **$\lVert f \rVert_2 = \sqrt{\langle f \mid f \rangle} = \sqrt{\int_a^b f^2}$ je norma na $C([a; b])$**, takzvaná **$L^2$-norma**. Lze jí vybavit i všechny $C^k([a; b])$ a $C^\infty([a; b])$, protože jsou to podprostory $C([a; b])$.
> > [!note]- Důkaz (1): tři vlastnosti skalárního součinu
> > **Symetrie:** $\langle f \mid g \rangle = \int_a^b fg = \int_a^b gf = \langle g \mid f \rangle$, protože $f(t)g(t) = g(t)f(t)$ bod po bodu.
> >
> > **Linearita v druhém argumentu:** podle [[linearita určitého integrálu|linearity integrálu]]
> > $$
> > \left\langle f \;\middle|\; \sum_{i=1}^k r_ig_i \right\rangle = \int_a^b f \cdot \left(\sum_{i=1}^k r_ig_i\right) = \int_a^b \sum_{i=1}^k r_i\,f g_i = \sum_{i=1}^k r_i\int_a^b f g_i = \sum_{i=1}^k r_i\langle f \mid g_i \rangle.
> > $$
> >
> > **Pozitivní definitnost:** $f^2 \geq 0$, takže $\langle f \mid f \rangle = \int_a^b f^2 \geq 0$ ([[nezápornost integrálu]]); pro $f = 0$ je $\int_a^b 0 = 0$. Zbývá „$\int_a^b f^2 = 0 \Rightarrow f = 0$“, a to je [[věta o nulovém integrálu]] níže, použitá na spojitou nezápornou funkci $f^2$: z $f^2 = 0$ na $[a; b]$ plyne $f = 0$.
> >
> > **(2)** plyne z (1) a věty z §2 ([[norma indukovaná skalárním součinem]]), tedy díky lineární algebře.

^veta-l2

> [!lidsky] Lidsky
> $L^2$-norma je „odmocnina z plochy pod druhou mocninou funkce“. Vzdálenost $\lVert f - g \rVert_2 = \sqrt{\int_a^b (f - g)^2}$ sčítá chybu přes celý interval, takže úzká špička přispěje málo. To je požadavek „celkové energie“ signálu, opak safety critical sup-normy. A protože pochází ze [[skalární součin|skalárního součinu]], má smysl kolmost a projekce, na kterých stojí nejlepší aproximace (příště).

> [!example] Příklad
> Na $[0; 1]$: $\lVert t \rVert_2 = \sqrt{\int_0^1 t^2} = \frac{1}{\sqrt{3}} \approx 0{,}577$, kdežto $\lVert t \rVert_\infty = 1$. Na $[0; 2\pi]$: $\lVert \sin \rVert_2 = \sqrt{\int_0^{2\pi} \sin^2 t\,\mathrm{d}t} = \sqrt{\pi} \approx 1{,}772$, $\lVert \sin \rVert_\infty = 1$. Pro $f = 1$, $g = t$ na $[0; 1]$ rovnoběžníková rovnost v $L^2$ platí: $\frac{1}{3} + \frac{7}{3} = \frac{8}{3} = 2\left(1 + \frac{1}{3}\right)$.

> [!veta] Věta o nulovém integrálu (krok důkazu, slajd 20)
> ==Buď $h$ spojitá a nezáporná na $[a; b]$, $a < b$.== Je-li **$\int_a^b h = 0$, pak $h(t) = 0$ pro všechna $t \in [a; b]$.**
> > [!note]- Důkaz (sporem)
> > Ať $\int_a^b h = 0$, ale $h(p) > 0$ pro nějaké $p \in [a; b]$. Protože je $h$ [[spojitost v bodě|spojitá]] v $p$, je $\lim_{x \to p} h(x) = h(p) > 0$, a podle [[věta o znaménku limity|věty o znaménku limity]] existuje $\delta > 0$ takové, že $h > 0$ na $(p - \delta; p + \delta) \cap [a; b]$. Na uzavřeném intervalu $I = [p - \frac{\delta}{2}; p + \frac{\delta}{2}] \cap [a; b]$ (má kladnou délku $\ell$) nabývá $h$ podle [[věta o extrémech|věty o extrémech]] minima $K > 0$. Pak z [[aditivita integrálu|aditivity]], [[omezenost integrálu|omezenosti]] a nezápornosti
> > $$
> > 0 < K \cdot \ell \leq \int_I h \leq \int_a^b h = 0,
> > $$
> > spor.

^veta-nulovy-integral

> [!lidsky] Lidsky
> Spojitá funkce, která je někde kladná, je kladná i na malém okolí toho bodu, a tam pod ní leží obdélník s kladnou plochou. Integrál pak nemůže být nula. Nulový integrál nezáporné spojité funkce tedy znamená, že funkce je všude nulová.

> [!example] Příklad
> $h(t) = t(1 - t) \geq 0$ na $[0; 1]$ je někde kladná a $\int_0^1 h = \frac{1}{6} > 0$, souhlasí. Nepříklad bez spojitosti: $h(\frac{1}{2}) = 1$, jinde $0$; integrál (jedna hodnota plochu nemění) je $0$, ale $h \neq 0$. Proto je spojitost nutná a proto se pracuje v $C([a; b])$.

> [!obrazek] Proč z ∫ f² = 0 plyne f = 0
> ![[ma117-pozitivita.png]]
> *Modře $f^2$, červený bod $f^2(p) > 0$. Zeleně okolí $(p - \delta; p + \delta)$, kde je $f^2 > 0$ (spojitost). Na menším uzavřeném $[p - \frac{\delta}{2}; p + \frac{\delta}{2}]$ je $f^2 \geq K > 0$ a oranžový obdélník plochy $K \cdot \delta$ leží pod grafem, takže $\int_a^b f^2 \geq K\delta > 0$.*

> [!pozor] Častá chyba: zapomenout na spojitost
> V důkazu pozitivní definitnosti nestačí „$f^2 \geq 0$ a integrál je $0$“. Bez spojitosti by funkce mohla být nenulová v jednom bodě a integrál by o tom nevěděl. Klíčové je: $f^2(p) > 0$ a spojitost dají celý interval, kde je $f^2 \geq K > 0$.

## §5 Okolí funkce v normě (handout 10A, slajdy 3–4)

Limita $\lim_{n \to +\infty} a_n = L$ v $\mathbb{R}$ potřebovala [[okolí]] $(L - \varepsilon; L + \varepsilon) = \{x \in \mathbb{R} \mid \lvert x - L \rvert < \varepsilon\}$. S normou místo [[absolutní hodnota|absolutní hodnoty]] totéž funguje pro funkce.

> [!definice] Definice · handout 10A, slajd 3
> Ať $f$ je pevná funkce v $C([a; b])$ s normou $\lVert - \rVert$ a $\varepsilon > 0$. Množině
> $$
> U_\varepsilon(f) = \{g \in C([a; b]) \mid \lVert f - g \rVert < \varepsilon\}
> $$
> říkáme **otevřené ε-okolí** funkce $f$. Kolekci všech otevřených okolí funkce $f$ značíme $\mathcal{N}(f)$. Má očekávané vlastnosti: každé $U \in \mathcal{N}(f)$ je neprázdné, každá dvě jsou do sebe vnořená a průnik všech je $\{f\}$.

^def-okoli-v-norme

> [!lidsky] Lidsky
> ε-okolí funkce $f$ jsou všechny funkce, které jsou od $f$ blíž než $\varepsilon$, „koule“ o poloměru $\varepsilon$ se středem $f$. Jak koule vypadá, záleží na [[norma|normě]]: v [[sup-norma|sup-normě]] je to **pás** $\pm\varepsilon$ kolem grafu $f$, v [[L²-norma|$L^2$-normě]] funkce, jejichž **plocha** $\int_a^b (f - g)^2$ je menší než $\varepsilon^2$, a to se namalovat nedá.

> [!example] Příklad
> Na $[0; 1]$, $f = 0$, $\varepsilon = 0{,}6$, $g(t) = t$: v sup-normě $\lVert g \rVert_\infty = 1 \geq 0{,}6$, takže $g \notin U_{0{,}6}(f)$; v $L^2$-normě $\lVert g \rVert_2 = \frac{1}{\sqrt{3}} \approx 0{,}577 < 0{,}6$, takže $g \in U_{0{,}6}(f)$. Stejné $f$, stejné $\varepsilon$, různá okolí.

> [!obrazek] Okolí v ℝ, v sup-normě a v L²-normě
> ![[ma117-okoli.png]]
> *Vlevo v $\mathbb{R}$ zelený interval $(L - \varepsilon; L + \varepsilon)$. Uprostřed modrá $f$ a zelený pás $\pm\varepsilon$: oranžová $g$ v něm celá leží, tedy $g \in U_\varepsilon(f)$ v sup-normě. Vpravo modrá $f$ a oranžová $g$ s úzkou vysokou špičkou: v sup-normě je daleko, ale červená plocha mezi nimi je malá, takže v $L^2$-normě je blízko.*

> [!navic] Blízko v $L^2$, daleko v sup-normě (handout 10A, slajd 6)
> Funkce $f_n(t) = n - n^3t$ na $[0; \frac{1}{n^2}]$ a $f_n(t) = 0$ na $(\frac{1}{n^2}; 1]$ mají $\lVert f_n \rVert_\infty = n$, ale $\lVert f_n \rVert_2 = \sqrt{\frac{1}{3}}$ pro každé $n$. Úzká vysoká špička je v sup-normě libovolně velká a v $L^2$-normě pořád stejně malá. Opačně to nejde: $\lVert f \rVert_2 \leq \sqrt{b - a}\,\lVert f \rVert_\infty$ (handout 10A, slajd 5, příště).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že norma indukovaná skalárním součinem splňuje rovnoběžníkovou rovnost.
> $\lVert \vec{x} \pm \vec{y} \rVert^2 = \langle \vec{x} \pm \vec{y} \mid \vec{x} \pm \vec{y} \rangle = \lVert \vec{x} \rVert^2 \pm 2\langle \vec{x} \mid \vec{y} \rangle + \lVert \vec{y} \rVert^2$ (**symetrie a linearita**). Sečtením se členy $\pm 2\langle \vec{x} \mid \vec{y} \rangle$ odečtou: **$\lVert \vec{x} - \vec{y} \rVert^2 + \lVert \vec{x} + \vec{y} \rVert^2 = 2(\lVert \vec{x} \rVert^2 + \lVert \vec{y} \rVert^2)$**.

> [!karta|02]- Dokaž, že sup-norma na $C([a; b])$ nevzniká z žádného skalárního součinu.
> Stačí, že selže **rovnoběžníková rovnost**. Pro $f = 1$, $g(t) = \frac{t - a}{b - a}$: $\lVert f \rVert_\infty = \lVert g \rVert_\infty = 1$, $f - g = \frac{b - t}{b - a}$ má max $1$, $f + g$ má max $2$. Vlevo $1^2 + 2^2 = $ **$5$**, vpravo $2(1 + 1) = $ **$4$**.

> [!karta|03]- Platí, že každá norma vzniká ze skalárního součinu? Jak se to pozná?
> **Ne.** Šipka „skalární součin ⇒ norma“ nejde obrátit. Test je **rovnoběžníková rovnost**: platí pro každou normu ze skalárního součinu, takže kde selže, skalární součin za normou není. Příklady: **sup-norma** na $C([a; b])$, $\lvert x \rvert + \lvert y \rvert$ na $\mathbb{R}^2$.

> [!karta|04]- Dokaž, že $\langle f \mid g \rangle = \int_a^b fg$ je symetrický a lineární ve druhém argumentu.
> **Symetrie:** $\int_a^b fg = \int_a^b gf$, protože $f(t)g(t) = g(t)f(t)$. **Linearita:** $\langle f \mid \sum r_ig_i \rangle = \int_a^b \sum r_i fg_i = \sum r_i \int_a^b fg_i = \sum r_i\langle f \mid g_i \rangle$ podle **linearity integrálu**.

> [!karta|05]- Dokaž, že pro $f \in C([a; b])$ z $\int_a^b f^2 = 0$ plyne $f = 0$.
> Sporem: $f(p) \neq 0$, tedy $f^2(p) > 0$. $f^2$ je **spojitá**, takže $f^2 > 0$ na okolí $(p - \delta; p + \delta)$ a na uzavřeném $[p - \frac{\delta}{2}; p + \frac{\delta}{2}]$ (oříznutém na $[a; b]$) má podle věty o extrémech minimum **$K > 0$**. Pak $0 < K \cdot \ell \leq \int f^2$ přes ten kousek $\leq \int_a^b f^2 = 0$, **spor**.

> [!karta|06]- Proč je ve větě „$h \geq 0$, $\int_a^b h = 0 \Rightarrow h = 0$“ nutný předpoklad spojitosti?
> Bez něj neplatí: $h(\frac{1}{2}) = 1$ a jinde $0$ má integrál **$0$** (jedna hodnota plochu nemění), ale $h \neq 0$. Spojitost zaručí, že kladná hodnota v bodě dá **kladnou hodnotu na celém intervalu**, a tím kladnou plochu.

> [!karta|07]- Proč je $\lVert f \rVert_2 = \sqrt{\int_a^b f^2}$ norma na $C([a; b])$?
> $\langle f \mid g \rangle = \int_a^b fg$ je **skalární součin** (symetrie, linearita, pozitivní definitnost přes větu o nulovém integrálu), a **každý skalární součin indukuje normu** $\sqrt{\langle f \mid f \rangle}$ (z lineární algebry; trojúhelníková nerovnost plyne z Cauchyovy–Schwarzovy nerovnosti).

> [!karta|08]- Co v $C([a; b])$ se sup-normou chybí, protože nevzniká ze skalárního součinu?
> Nemá smysl **kolmost**, a tedy ani **ortogonální projekce** a ortogonalizace. Tyto nástroje (a nejlepší aproximace projekcí) jsou k dispozici v $L^2$-normě, která ze skalárního součinu $\int_a^b fg$ vzniká.

> [!karta|09]- Kdy je vhodná sup-norma a kdy $L^2$-norma? Uveď příklad na každou.
> **Sup-norma** pro **safety critical** úlohy: dráha dronu $s$ se od plánu $p$ nesmí nikde odchýlit, chceme malé $\lVert s - p \rVert_\infty$. **$L^2$-norma** pro **celkovou energii** chyby: krátké prasknutí v nahrávce má zanedbatelný příspěvek k $\int (f - g)^2$.

> [!karta|10]- Jak vypadá otevřené ε-okolí funkce $f$ v sup-normě a proč se ε-okolí v $L^2$-normě nedá snadno nakreslit?
> V sup-normě je $U_\varepsilon(f)$ množina funkcí, jejichž graf leží celý v **pásu $\pm\varepsilon$** kolem grafu $f$. V $L^2$-normě je podmínka $\int_a^b (f - g)^2 < \varepsilon^2$ jen o **ploše**, graf $g$ může z libovolného pásu vyskočit úzkou špičkou.

> [!karta|11]- Proč může být $g$ blízko $f$ v $L^2$-normě, ale daleko v sup-normě?
> $L^2$ měří **plochu** $\int (f - g)^2$, sup-norma **nejhorší bod**. Úzká vysoká špička má velké $\lVert f - g \rVert_\infty$, ale malou plochu. Příklad: $f_n(t) = n - n^3t$ na $[0; \frac{1}{n^2}]$, jinde $0$, má $\lVert f_n \rVert_\infty = n$, ale $\lVert f_n \rVert_2 = \sqrt{\frac{1}{3}}$.

> [!karta|19]- Definice skalárního součinu žádá linearitu jen ve druhém argumentu a jen implikaci $\langle \vec{x} \mid \vec{x} \rangle = 0 \Rightarrow \vec{x} = \vec{0}$. Proč platí i linearita v prvním argumentu a $\langle \vec{0} \mid \vec{0} \rangle = 0$?
> **Linearita v prvním** plyne ze **symetrie**: $\left\langle \sum r_i\vec{y}_i \;\middle|\; \vec{x} \right\rangle = \left\langle \vec{x} \;\middle|\; \sum r_i\vec{y}_i \right\rangle = \sum r_i\langle \vec{x} \mid \vec{y}_i \rangle = \sum r_i\langle \vec{y}_i \mid \vec{x} \rangle$.
> **$\langle \vec{0} \mid \vec{0} \rangle = 0$** plyne z **linearity**: $\langle \vec{0} \mid \vec{0} \rangle = \langle \vec{0} \mid 0 \cdot \vec{0} \rangle = 0 \cdot \langle \vec{0} \mid \vec{0} \rangle = 0$. Proto se do definice píše jen to, co z ostatního neplyne.

> [!karta|20]- Dokažte nebo vyvraťte: $\langle f \mid g \rangle = \int_a^b f'g'$ je skalární součin na $C^1([a; b])$.
> **Tvrzení neplatí.** Symetrie a linearita sice platí (z linearity derivace a integrálu), ale selže **pozitivní definitnost**: pro konstantu $c \neq 0$, třeba $c(t) = 1$, je $c' = 0$, takže $\langle c \mid c \rangle = \int_a^b 0^2 = 0$, ačkoli $c$ **není nulová funkce**.

### Příklady na procvičení

> [!priklad|12]- Spočítej $\langle t \mid t^2 \rangle$ a $\lVert t \rVert_2$ na $[0; 1]$.
> $\langle t \mid t^2 \rangle = \int_0^1 t^3\,\mathrm{d}t = $ **$\frac{1}{4}$**. $\lVert t \rVert_2 = \sqrt{\int_0^1 t^2\,\mathrm{d}t} = \sqrt{\frac{1}{3}} = $ **$\frac{1}{\sqrt{3}} \approx 0{,}577$** (sup-norma je $1$).

> [!priklad|13]- Jsou funkce $1$ a $t$ kolmé v $L^2$ na $[-1; 1]$? A na $[0; 1]$?
> Na $[-1; 1]$: $\langle 1 \mid t \rangle = \int_{-1}^1 t\,\mathrm{d}t = 0$, **ano, kolmé** (lichá funkce na symetrickém intervalu). Na $[0; 1]$: $\int_0^1 t\,\mathrm{d}t = \frac{1}{2} \neq 0$, **nejsou**.

> [!priklad|14]- Spočítej $\lVert \sin \rVert_2$ a $\lVert \sin \rVert_\infty$ na $[0; 2\pi]$.
> $\int_0^{2\pi} \sin^2 t\,\mathrm{d}t = \int_0^{2\pi} \frac{1 - \cos 2t}{2}\,\mathrm{d}t = \pi$, takže **$\lVert \sin \rVert_2 = \sqrt{\pi} \approx 1{,}772$**. **$\lVert \sin \rVert_\infty = 1$** (v $t = \frac{\pi}{2}$).

> [!priklad|15]- Ověř rovnoběžníkovou rovnost v $L^2$ na $[0; 1]$ pro $f = 1$, $g = t$.
> $\lVert f \rVert_2^2 = 1$, $\lVert g \rVert_2^2 = \frac{1}{3}$, $\lVert f - g \rVert_2^2 = \int_0^1 (1 - t)^2 = \frac{1}{3}$, $\lVert f + g \rVert_2^2 = \int_0^1 (1 + t)^2 = \frac{7}{3}$. Vlevo $\frac{1}{3} + \frac{7}{3} = \frac{8}{3}$, vpravo $2(1 + \frac{1}{3}) = \frac{8}{3}$: **platí**, jak má (v sup-normě by vyšlo $5 \neq 4$).

> [!priklad|16]- Je $\langle f \mid g \rangle = f(a) \cdot g(a)$ skalární součin na $C([a; b])$, $a < b$?
> **Ne.** Symetrie i linearita platí, ale selže pozitivní definitnost: $f(t) = t - a$ je nenulová funkce s $\langle f \mid f \rangle = (a - a)^2 = 0$.

> [!priklad|17]- Leží $g(t) = t$ v ε-okolí $U_{0{,}6}(0)$ na $[0; 1]$ v sup-normě? A v $L^2$-normě?
> Sup-norma: $\lVert t - 0 \rVert_\infty = 1 \geq 0{,}6$, **neleží**. $L^2$: $\lVert t \rVert_2 = \frac{1}{\sqrt{3}} \approx 0{,}577 < 0{,}6$, **leží**.

> [!priklad|18]- Spočítej $\lVert f \rVert_\infty$ a $\lVert f \rVert_2$ pro $f(t) = 2 - 8t$ na $[0; \frac{1}{4}]$, $f(t) = 0$ na $(\frac{1}{4}; 1]$.
> $f$ klesá z $2$ do $0$, **$\lVert f \rVert_\infty = 2$**. $\lVert f \rVert_2^2 = \int_0^{1/4} (2 - 8t)^2\,\mathrm{d}t = \left[-\frac{(2 - 8t)^3}{24}\right]_0^{1/4} = \frac{8}{24} = \frac{1}{3}$, **$\lVert f \rVert_2 = \frac{1}{\sqrt{3}}$**.

---
← [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí|19. 11. 2026 Konvoluční filtry a prostory spojitých funkcí]] · [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma|26. 11. 2026 Vztah norem, nejlepší aproximace a Sobolevova norma]] →

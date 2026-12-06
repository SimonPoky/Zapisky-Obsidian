---
predmet: LAG
prednaska: 18
datum: 2026-11-27
zdroj: "notes.pdf, kap. 12, pozn. 12.1–12.12"
tags: [prednaska, LAG]
---

# LAG 18 – Skalární součin a norma

*Přednáška 18 · pátek 27. 11. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, kap. 12 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `délka, vzdálenost a úhel v ℝ²` `střední kvadratická odchylka` `skalární součin` `norma` `bilinearita` `standardní, vážený a integrální skalární součin` `Cauchyho–Schwarzova nerovnost` `úhel dvou vektorů` `trojúhelníková nerovnost` `rovnoběžníková rovnost` `metrika` `normy ‖·‖₁ a ‖·‖∞` `konvergence podle normy`

Dosud lineární prostor neuměl měřit: vektory jsme sčítali a násobili, ale nevěděli jsme, jak jsou dlouhé ani jaký úhel svírají. Dnešní přednáška to doplňuje. Z délky a úhlu v rovině se odvodí vzorec $x_1y_1 + x_2y_2$, a protože ho chceme používat i pro chyby měření, váhy a funkce, zavede se skalární součin axiomaticky. Z něj vznikne norma (délka), z normy vzdálenost a z Cauchyho–Schwarzovy nerovnosti úhel.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| skalární součin ♥ | $\langle\cdot\vert\cdot\rangle : L \times L \to \mathbb{R}$ symetrický, lineární ve 2. argumentu, $\langle\vec{x}\vert\vec{x}\rangle > 0$ pro $\vec{x} \neq \vec{0}$ | $\langle(1; 2)\vert(3; -1)\rangle = 1$ |
| norma | $\Vert\vec{x}\Vert = \sqrt{\langle\vec{x}\vert\vec{x}\rangle}$ | $\Vert(3; 4)\Vert = 5$ |
| bilinearita | ze symetrie plyne linearita i v 1. argumentu | $\langle 2\vec{x} + \vec{y}\vert\vec{z}\rangle = 2\langle\vec{x}\vert\vec{z}\rangle + \langle\vec{y}\vert\vec{z}\rangle$ |
| standardní / vážený / integrální | $\sum x_iy_i$, $\sum w_ix_iy_i$ s $w_i > 0$, $\int_a^b fg$ | $\langle x\vert x^2\rangle = \int_0^1 x^3 = \frac{1}{4}$ |
| střední kvadratická odchylka | $\Vert\vec{x} - \vec{y}\Vert^2 = \sum (x_i - y_i)^2$, pro funkce $\int (f - g)^2$ | $(2; 3; 5)$ vs. $(2; 4; 3)$: $5$ |
| Cauchyho–Schwarzova nerovnost | $\vert\langle\vec{x}\vert\vec{y}\rangle\vert \le \Vert\vec{x}\Vert\,\Vert\vec{y}\Vert$, rovnost $\Leftrightarrow$ LZ | $11 \le \sqrt{5} \cdot 5 \approx 11{,}18$ |
| úhel vektorů ♥ | $\arccos\frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert}$ | $(1; 0; 1)$ a $(0; 1; 1)$: $60°$ |
| vlastnosti normy | $\Vert\vec{x}\Vert > 0$, $\Vert\alpha\vec{x}\Vert = \vert\alpha\vert\,\Vert\vec{x}\Vert$, trojúhelníková nerovnost, rovnoběžníková rovnost | $\Vert(3; 0) + (0; 4)\Vert = 5 \le 7$ |
| vzdálenost (metrika) | $d(\vec{x}, \vec{y}) = \Vert\vec{y} - \vec{x}\Vert$ | $d((1; 2), (4; 6)) = 5$ |
| normy $\Vert\cdot\Vert_1$, $\Vert\cdot\Vert_\infty$ | součet, resp. maximum absolutních hodnot; ze skalárního součinu nepocházejí | $(3; -4; 12)$: $19$ a $12$ |
| konvergence podle normy | $\vec{x}_n \to \vec{y} \Leftrightarrow \Vert\vec{y} - \vec{x}_n\Vert \to 0$ | $(\frac{1}{n}; 1 + \frac{1}{n}) \to (0; 1)$ |

## §1 Délka, vzdálenost a úhel v rovině

Ve škole se v $\mathbb{R}^2$ počítá takto (pozn. 12.1):

- **délka** z Pythagorovy věty: $\vert\vec{x}\vert = \sqrt{x_1^2 + x_2^2}$,
- **vzdálenost** dvou bodů jako délka vektoru, který je spojuje: $d(\vec{x}, \vec{y}) = \vert\vec{y} - \vec{x}\vert = \sqrt{(y_1 - x_1)^2 + (y_2 - x_2)^2}$,
- **úhel** $\alpha$ vektoru $\vec{x}$ s kladnou poloosou $x$: $\cos\alpha = \frac{x_1}{\vert\vec{x}\vert}$, $\sin\alpha = \frac{x_2}{\vert\vec{x}\vert}$.

> [!obrazek] Úhel a vzdálenost v rovině
> ![[lag18-uhel.png]]
> *Vlevo modrý vektor $\vec{x}$ svírá s osou úhel $\alpha$ (složky $x_1$, $x_2$ jsou odvěsny), oranžový $\vec{y}$ svírá s $\vec{x}$ úhel $\gamma$ (zeleně). Vpravo červený vektor $\vec{y} - \vec{x}$, jehož délka je vzdálenost bodů.*

Úhel $\gamma$ mezi $\vec{x}$ a $\vec{y}$ najdeme trikem: [[matice otočení|otočíme]] $\vec{y}$ o $-\alpha$, takže $\vec{x}$ by po otočení ležel na ose $x$, a pak změříme úhel otočeného vektoru $\vec{z}$ s osou:

$$
\vec{z} = \begin{pmatrix} \cos\alpha & \sin\alpha \\ -\sin\alpha & \cos\alpha \end{pmatrix}\vec{y} = \frac{1}{\vert\vec{x}\vert}\begin{pmatrix} x_1 & x_2 \\ -x_2 & x_1 \end{pmatrix}\begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \frac{1}{\vert\vec{x}\vert}\begin{pmatrix} x_1y_1 + x_2y_2 \\ x_1y_2 - x_2y_1 \end{pmatrix}.
$$

Otočení délku nemění, $\vert\vec{z}\vert = \vert\vec{y}\vert$, takže

$$
\cos\gamma = \frac{z_1}{\vert\vec{z}\vert} = \frac{x_1y_1 + x_2y_2}{\vert\vec{x}\vert\,\vert\vec{y}\vert}, \qquad \sin\gamma = \frac{z_2}{\vert\vec{z}\vert} = \frac{x_1y_2 - x_2y_1}{\vert\vec{x}\vert\,\vert\vec{y}\vert}.
$$

> [!lidsky] Lidsky
> V čitateli kosinu vyskočil středoškolský skalární součin $\vec{x} \cdot \vec{y} = x_1y_1 + x_2y_2$. A protože $\vec{x} \cdot \vec{x} = x_1^2 + x_2^2$, je i délka $\vert\vec{x}\vert = \sqrt{\vec{x} \cdot \vec{x}}$. Jediný vzorec tedy umí délku, vzdálenost i úhel. Dnešní plán: udělat z něj obecný pojem.

> [!navic] Fyzika
> Stejný součin znáš z mechaniky: práce $W = \vec{F} \cdot \vec{s} = \vert\vec{F}\vert\,\vert\vec{s}\vert\cos\gamma$. Počítá se jen složka síly ve směru posunutí.

## §2 Proč ne jeden vzorec

Vzdálenost se hodí i pro „nefyzikální“ vektory. Máme naměřené hodnoty $\vec{x}$ a chceme je jedním číslem porovnat s očekávanými $\vec{y}$ (pozn. 12.2).

> [!definice] Definice · motivace pozn. 12.2
> Pro $\vec{x}, \vec{y} \in \mathbb{R}^n$ je **střední kvadratická odchylka**
> $$
> \Vert\vec{x} - \vec{y}\Vert^2 = \sum_{i=1}^{n} (x_i - y_i)^2,
> $$
> pro funkce $f, g : [a, b] \to \mathbb{R}$ je $\Vert f - g\Vert^2 = \int_a^b (f - g)^2$.

^def-stredni-kvadraticka-odchylka

> [!lidsky] Lidsky
> Chyby v jednotlivých bodech umocníš na druhou (aby se kladné a záporné nevyrušily) a sečteš. U funkcí je bodů nekonečně mnoho, tak místo součtu integruješ.

> [!example] Příklad
> Naměřeno $\vec{x} = (2; 3; 5)$, očekáváno $\vec{y} = (2; 4; 3)$: rozdíl $(0; -1; 2)$, odchylka $0 + 1 + 4 = 5$.
> Pro $f(x) = x$ a $g(x) = x^2$ na $[0, 1]$: $\int_0^1 (x - x^2)^2\,\mathrm{d}x = \frac{1}{3} - \frac{1}{2} + \frac{1}{5} = \frac{1}{30}$.

Jeden pevný vzorec ale nestačí (pozn. 12.3):

- **Váhy.** Některá měření jsou přesnější nebo důležitější, chceme $\sum_i w_i(x_i - y_i)^2$ s [[vážený skalární součin|vahami]] $w_i > 0$.
- **Změna souřadnic.** Dvě částice na přímce v polohách $x_1, x_2$; zajímá nás těžiště $y_1 = \frac{x_1 + x_2}{2}$ a vzdálenost $y_2 = x_2 - x_1$, obojí stejně. Pak $y_1^2 + y_2^2 = \frac{5}{4}x_1^2 + \frac{5}{4}x_2^2 - \frac{3}{2}x_1x_2$, což vůbec nevypadá jako $x_1^2 + x_2^2$.
- **Polynomy.** Pro $r(x) = q(x) - p(x) = \alpha + \beta x$ na $[0, 1]$ by se nabízelo $d(p, q) = \sqrt{\alpha^2 + \beta^2}$ podle souřadnic $(\alpha; \beta)$. Integrál ale dá $\int_0^1 (\alpha + \beta x)^2\,\mathrm{d}x = \alpha^2 + \alpha\beta + \frac{1}{3}\beta^2$.

> [!obrazek] Dvě různé „délky“ téhož polynomu
> ![[lag18-odchylka.png]]
> *Modře $r(x) = 2x - 1$, oranžově $s(x) = 2x$. Podle koeficientů $(-1; 2)$ a $(0; 2)$ je $r$ dál od nuly ($\sqrt{5} > 2$), podle integrálu naopak $s$ ($\sqrt{4/3} > \sqrt{1/3}$): $r$ je kolem nuly a na polovině intervalu záporné, $s$ je celé nad osou.*

> [!lidsky] Lidsky
> Který vzorec je „správný“, záleží na tom, co měříš. Proto se skalární součin nedefinuje vzorcem, ale vlastnostmi, které musí každá rozumná míra délky a úhlu mít.

## §3 Skalární součin a norma

> [!definice] Definice · pozn. 12.4 ♥
> Nechť $L$ je [[lineární prostor]] nad $\mathbb{R}$. Zobrazení $\langle\cdot\vert\cdot\rangle : L \times L \to \mathbb{R}$ nazýváme **skalární součin**, jestliže
> 1. je ==symetrické==: $\langle\vec{y}\vert\vec{x}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ pro každé $\vec{x}, \vec{y} \in L$,
> 2. je ==lineární ve 2. argumentu==: $\langle\vec{x}\vert\alpha\vec{y} + \vec{z}\rangle = \alpha\langle\vec{x}\vert\vec{y}\rangle + \langle\vec{x}\vert\vec{z}\rangle$ pro každé $\vec{x}, \vec{y}, \vec{z} \in L$ a $\alpha \in \mathbb{R}$,
> 3. je ==pozitivně definitní==: $\langle\vec{x}\vert\vec{x}\rangle > 0$ pro každé $\vec{x} \in L$, $\vec{x} \neq \vec{0}$.
>
> Dvojici $(L, \langle\cdot\vert\cdot\rangle)$ říkáme **lineární prostor se skalárním součinem**.

^def-skalarni-soucin

> [!lidsky] Lidsky
> Skalární součin je stroj, který ze dvou vektorů udělá jedno číslo. Pořadí nehraje roli, s násobky a součty se dá počítat jako s obyčejným násobením a vektor „vynásobený sám se sebou“ dá kladné číslo, druhou mocninu své délky. Na jedné množině $L$ může být skalárních součinů mnoho; prostor se skalárním součinem je až dvojice „množina + vybraný součin“.

> [!example] Příklad
> Standardní součin v $\mathbb{R}^2$: $\langle(1; 2)\vert(3; -1)\rangle = 1 \cdot 3 + 2 \cdot (-1) = 1$.
> Nejsou to skalární součiny: $x_1y_2$ (není symetrický, $\langle(1; 0)\vert(0; 1)\rangle = 1$, ale $\langle(0; 1)\vert(1; 0)\rangle = 0$), $x_1y_1 - x_2y_2$ ($\langle(0; 1)\vert(0; 1)\rangle = -1 < 0$), $x_1y_1$ ($\langle(0; 1)\vert(0; 1)\rangle = 0$, ač $(0; 1) \neq \vec{0}$).

> [!definice] Definice · pozn. 12.4
> Buď $(L, \langle\cdot\vert\cdot\rangle)$ lineární prostor se skalárním součinem. Pro libovolné $\vec{x} \in L$ definujeme jeho **normu** (indukovanou skalárním součinem)
> $$
> \Vert\vec{x}\Vert = \sqrt{\langle\vec{x}\vert\vec{x}\rangle} \ge 0.
> $$

^def-norma

> [!lidsky] Lidsky
> Norma je délka vektoru. Odmocnina má smysl, protože $\langle\vec{x}\vert\vec{x}\rangle \ge 0$ (pro $\vec{x} \neq \vec{0}$ dokonce $> 0$). Kdo změní skalární součin, změní i to, co znamená „dlouhý“.

> [!example] Příklad
> Se standardním součinem $\Vert(3; 4)\Vert = \sqrt{9 + 16} = 5$. S váženým $\langle\vec{x}\vert\vec{y}\rangle = 2x_1y_1 + x_2y_2$ je tentýž vektor dlouhý $\sqrt{2 \cdot 9 + 16} = \sqrt{34} \approx 5{,}83$.

> [!veta] Pozorování · pozn. 12.5
> ==$\langle\cdot\vert\cdot\rangle$ je skalární součin na $L$== $\Rightarrow$ **je lineární i v 1. argumentu**: $\langle\alpha\vec{x} + \vec{y}\vert\vec{z}\rangle = \alpha\langle\vec{x}\vert\vec{z}\rangle + \langle\vec{y}\vert\vec{z}\rangle$. Skalární součin je tedy **bilineární**.
> > [!note]- Důkaz
> > Dvakrát použij symetrii, mezi tím linearitu ve 2. argumentu:
> > $$
> > \langle\alpha\vec{x} + \vec{y}\vert\vec{z}\rangle = \langle\vec{z}\vert\alpha\vec{x} + \vec{y}\rangle = \alpha\langle\vec{z}\vert\vec{x}\rangle + \langle\vec{z}\vert\vec{y}\rangle = \alpha\langle\vec{x}\vert\vec{z}\rangle + \langle\vec{y}\vert\vec{z}\rangle.
> > $$

^veta-bilinearita

> [!lidsky] Lidsky
> V definici stačí chtít linearitu jen v jednom argumentu, druhou zadarmo přinese symetrie. Při počítání pak roznásobuješ závorky na obou stranách jako u $(a + b)(c + d)$, třeba $\Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2$.

> [!pozor] Linearita, ne „homogenita v obou zároveň“
> $\langle\alpha\vec{x}\vert\alpha\vec{y}\rangle = \alpha^2\langle\vec{x}\vert\vec{y}\rangle$, ne $\alpha\langle\vec{x}\vert\vec{y}\rangle$: číslo se vytýká z každého argumentu zvlášť. Proto $\Vert\alpha\vec{x}\Vert = \sqrt{\alpha^2}\,\Vert\vec{x}\Vert = \vert\alpha\vert\,\Vert\vec{x}\Vert$.

> [!navic] Proč nad $\mathbb{R}$ a co nad $\mathbb{C}$
> Axiom 3 potřebuje porovnávat s nulou, a to jde jen v uspořádaném tělese. Nad $\mathbb{C}$ by symetrická bilineární forma dala $\langle\mathrm{i}\vec{x}\vert\mathrm{i}\vec{x}\rangle = \mathrm{i}^2\langle\vec{x}\vert\vec{x}\rangle = -\langle\vec{x}\vert\vec{x}\rangle < 0$. Komplexní skalární součin proto místo symetrie požaduje $\langle\vec{y}\vert\vec{x}\rangle = \overline{\langle\vec{x}\vert\vec{y}\rangle}$ (hermitovskost) a v 1. argumentu je pak antilineární (pozn. 12.5). Prostoru se skalárním součinem se v nekonečné dimenzi s axiomem úplnosti navíc říká Hilbertův prostor.

> [!navic] Totéž v analýze
> Skalární součin, normu a rovnoběžníkovou rovnost zavedl o dva dny dřív i Velebil, viz [[MA1 17 – Skalární součin, L²-norma a okolí funkcí|MA1 17]]. Jeho axiom pozitivity zní „$\langle\vec{x}\vert\vec{x}\rangle \ge 0$ a $= 0$ jen pro $\vec{x} = \vec{0}$“; je to totéž jako zdejší „$> 0$ pro $\vec{x} \neq \vec{0}$“, protože $\langle\vec{0}\vert\vec{0}\rangle = 0$ plyne z linearity. Obecná [[norma]] je v MA1 zavedená axiomy, zde se norma bere rovnou ze skalárního součinu ([[norma indukovaná skalárním součinem]]).

## §4 Příklady skalárních součinů

> [!definice] Definice · příklady pozn. 12.6
> - **Standardní skalární součin** na $\mathbb{R}^n$: $\langle\vec{x}\vert\vec{y}\rangle = x_1y_1 + x_2y_2 + \dots + x_ny_n$. Prostor $\mathbb{R}^n$ s ním se nazývá **eukleidovský prostor**.
> - **Vážený skalární součin** na $\mathbb{R}^n$ s vahami $w_1, \dots, w_n > 0$: $\langle\vec{x}\vert\vec{y}\rangle = w_1x_1y_1 + w_2x_2y_2 + \dots + w_nx_ny_n$.
> - **Integrální skalární součin** na prostoru $C([a, b])$ spojitých funkcí $[a, b] \to \mathbb{R}$: $\langle f\vert g\rangle = \int_a^b fg = \int_a^b f(x)g(x)\,\mathrm{d}x$, s normou $\Vert f\Vert^2 = \int_a^b f^2$.

^def-priklady-skalarnich-soucinu

> [!lidsky] Lidsky
> Standardní součin je ten ze střední školy. Vážený dá některým souřadnicím větší slovo: chyba ve složce s vahou $4$ se počítá čtyřikrát. Integrální (v analýze [[L²-skalární součin]]) bere funkci jako vektor s nekonečně mnoha složkami $f(x)$ a součet nahradí integrálem.

> [!example] Příklad
> Standardní: $\langle(1; 2; 3)\vert(4; -5; 6)\rangle = 4 - 10 + 18 = 12$.
> Vážený s $w = (2, 1)$: $\langle(1; 1)\vert(1; -2)\rangle = 2 \cdot 1 \cdot 1 + 1 \cdot 1 \cdot (-2) = 0$, ve standardním součinu ale $1 - 2 = -1$. Kolmost tedy závisí na zvoleném součinu.
> Integrální na $C([0, 1])$: $\langle x\vert x^2\rangle = \int_0^1 x^3\,\mathrm{d}x = \frac{1}{4}$, $\Vert x\Vert = \sqrt{\int_0^1 x^2\,\mathrm{d}x} = \frac{1}{\sqrt{3}}$.

Proč jsou to [[skalární součin|skalární součiny]]: symetrie i linearita ve 2. argumentu plynou z vlastností násobení čísel a z linearity integrálu. Pozitivní definitnost: $\sum w_ix_i^2 > 0$, je-li některé $x_i \neq 0$ (všechna $w_i > 0$); $\int_a^b f^2 > 0$ pro spojitou $f \neq 0$, protože nenulová spojitá $f^2 \ge 0$ je kladná na celém malém intervalu.

> [!pozor] Váhy musí být kladné
> S $w_i = 0$ by vektor $\vec{e}_i \neq \vec{0}$ měl $\langle\vec{e}_i\vert\vec{e}_i\rangle = 0$, se $w_i < 0$ dokonce záporné. U integrálního součinu je zase potřeba spojitost: funkce nenulová v jediném bodě má $\int f^2 = 0$.

## §5 Cauchyho–Schwarzova nerovnost a úhel

> [!veta] Věta (Cauchyho–Schwarzova nerovnost) · věta 12.7
> Nechť ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem==. Pak pro libovolné $\vec{x}, \vec{y} \in L$ platí
> $$
> \vert\langle\vec{x}\vert\vec{y}\rangle\vert \le \Vert\vec{x}\Vert\,\Vert\vec{y}\Vert,
> $$
> přičemž **rovnost nastává právě tehdy, když je posloupnost $(\vec{x}, \vec{y})$ [[lineární nezávislost|lineárně závislá]]**.
> > [!note]- Důkaz
> > **LZ:** jeden vektor je násobkem druhého, třeba $\vec{y} = \alpha\vec{x}$ (případ $\vec{x} = \alpha\vec{y}$ je symetrický). Pak
> > $$
> > \vert\langle\vec{x}\vert\vec{y}\rangle\vert = \vert\langle\vec{x}\vert\alpha\vec{x}\rangle\vert = \vert\alpha\vert\,\Vert\vec{x}\Vert^2 = \Vert\vec{x}\Vert \cdot \vert\alpha\vert\,\Vert\vec{x}\Vert = \Vert\vec{x}\Vert\,\Vert\alpha\vec{x}\Vert = \Vert\vec{x}\Vert\,\Vert\vec{y}\Vert,
> > $$
> > nastává rovnost.
> >
> > **LN:** pak $\vec{x} \neq \vec{0}$ a $\vec{y} - \alpha\vec{x} \neq \vec{0}$ pro každé $\alpha \in \mathbb{R}$, takže podle axiomu 3 a bilinearity
> > $$
> > 0 < \Vert\vec{y} - \alpha\vec{x}\Vert^2 = \langle\vec{y} - \alpha\vec{x}\vert\vec{y} - \alpha\vec{x}\rangle = \Vert\vec{y}\Vert^2 - 2\alpha\langle\vec{x}\vert\vec{y}\rangle + \alpha^2\Vert\vec{x}\Vert^2.
> > $$
> > Volba $\alpha = \frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert^2}$ dá $0 < \Vert\vec{y}\Vert^2 - \frac{\langle\vec{x}\vert\vec{y}\rangle^2}{\Vert\vec{x}\Vert^2}$, po vynásobení $\Vert\vec{x}\Vert^2 > 0$ je $\langle\vec{x}\vert\vec{y}\rangle^2 < \Vert\vec{x}\Vert^2\Vert\vec{y}\Vert^2$, tedy ostrá nerovnost. Odmocnina dá tvrzení.

^veta-cauchy-schwarz

> [!lidsky] Lidsky
> Skalární součin dvou vektorů nemůže přerůst součin jejich délek. Dosáhne ho, jen když leží na jedné přímce. V rovině je to prostě $\vert\cos\gamma\vert \le 1$; věta říká, že to platí v každém prostoru se skalárním součinem, i pro funkce.

> [!example] Příklad
> $\vec{x} = (1; 2)$, $\vec{y} = (3; 4)$: $\langle\vec{x}\vert\vec{y}\rangle = 11 \le \sqrt{5} \cdot 5 \approx 11{,}18$, ostře, vektory jsou LN. Pro LZ dvojici $(1; 2)$, $(2; 4)$: $10 = \sqrt{5} \cdot \sqrt{20} = 10$.
> V $\mathbb{R}^n$ se standardním součinem: $x_1y_1 + \dots + x_ny_n \le \sqrt{x_1^2 + \dots + x_n^2}\,\sqrt{y_1^2 + \dots + y_n^2}$. Pro funkce: $\int_a^b fg \le \sqrt{\int_a^b f^2}\,\sqrt{\int_a^b g^2}$ (pozn. 12.8).

> [!obrazek] Odkud se bere $\alpha$ v důkazu
> ![[lag18-cauchy-schwarz.png]]
> *Zeleně průmět $\alpha\vec{x}$ vektoru $\vec{y}$ na přímku vektoru $\vec{x}$, červeně zbytek $\vec{y} - \alpha\vec{x}$, kolmý na $\vec{x}$. Volba $\alpha = \langle\vec{x}\vert\vec{y}\rangle/\Vert\vec{x}\Vert^2$ dělá $\Vert\vec{y} - \alpha\vec{x}\Vert$ nejmenší možnou, a ani ta nejmenší délka není záporná. Délka průmětu je $\Vert\vec{y}\Vert\cos\gamma = \langle\vec{x}\vert\vec{y}\rangle/\Vert\vec{x}\Vert$.*

> [!definice] Definice · pozn. 12.9 ♥
> Nechť $L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem. Pro **nenulové** $\vec{x}, \vec{y} \in L$ definujeme **úhel**, který svírají, jako
> $$
> \arccos\frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert}.
> $$

^def-uhel

> [!lidsky] Lidsky
> Vzorec $\cos\gamma = \frac{\vec{x} \cdot \vec{y}}{\vert\vec{x}\vert\,\vert\vec{y}\vert}$ z §1 se prohlásí za definici úhlu všude. Smysl to má díky [[Cauchyho–Schwarzova nerovnost|Cauchyho–Schwarzově nerovnosti]]: zlomek leží v $[-1, 1]$, takže arccos existuje. Vyjde úhel z $[0, \pi]$.

> [!example] Příklad
> $(1; 0; 1)$ a $(0; 1; 1)$: $\cos\gamma = \frac{1}{\sqrt{2}\,\sqrt{2}} = \frac{1}{2}$, úhel $\frac{\pi}{3} = 60°$.
> Funkce $1$ a $x$ v $C([0, 1])$ s integrálním součinem: $\langle 1\vert x\rangle = \frac{1}{2}$, $\Vert 1\Vert = 1$, $\Vert x\Vert = \frac{1}{\sqrt{3}}$, $\cos\gamma = \frac{\sqrt{3}}{2}$, úhel $\frac{\pi}{6} = 30°$.

## §6 Vlastnosti normy

> [!veta] Věta (vlastnosti normy) · věta 12.10
> Nechť ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem==. Pak
> 1. **pozitivní definitnost:** $\Vert\vec{x}\Vert > 0$ pro každé $\vec{x} \in L$, $\vec{x} \neq \vec{0}$,
> 2. **absolutní homogenita:** $\Vert\alpha\vec{x}\Vert = \vert\alpha\vert\,\Vert\vec{x}\Vert$ pro každé $\vec{x} \in L$, $\alpha \in \mathbb{R}$,
> 3. **trojúhelníková nerovnost** (subaditivita): $\Vert\vec{x} + \vec{y}\Vert \le \Vert\vec{x}\Vert + \Vert\vec{y}\Vert$ pro každé $\vec{x}, \vec{y} \in L$,
> 4. **rovnoběžníková rovnost:** $\Vert\vec{x} + \vec{y}\Vert^2 + \Vert\vec{x} - \vec{y}\Vert^2 = 2\Vert\vec{x}\Vert^2 + 2\Vert\vec{y}\Vert^2$ pro každé $\vec{x}, \vec{y} \in L$.
> > [!note]- Důkaz
> > (1) je axiom 3 skalárního součinu. (2) $\Vert\alpha\vec{x}\Vert^2 = \langle\alpha\vec{x}\vert\alpha\vec{x}\rangle = \alpha^2\Vert\vec{x}\Vert^2$ z bilinearity, odmocnina dá $\vert\alpha\vert\,\Vert\vec{x}\Vert$.
> > (3) Pomocí [[Cauchyho–Schwarzova nerovnost|Cauchyho–Schwarzovy nerovnosti]]:
> > $$
> > \Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2 + 2\langle\vec{x}\vert\vec{y}\rangle \le \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2 + 2\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert = (\Vert\vec{x}\Vert + \Vert\vec{y}\Vert)^2.
> > $$
> > Obě strany jsou nezáporné, odmocnina zachová nerovnost.
> > (4) Roznásob $\Vert\vec{x} \pm \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 \pm 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2$ a sečti: členy $\pm 2\langle\vec{x}\vert\vec{y}\rangle$ se odečtou.

^veta-vlastnosti-normy

> [!lidsky] Lidsky
> Norma se chová jako délka, kterou znáš: nenulový vektor má kladnou délku, dvojnásobný vektor je dvakrát delší (a opačný stejně dlouhý), objížďka přes $\vec{x}$ a pak $\vec{y}$ není kratší než přímá cesta $\vec{x} + \vec{y}$, a v rovnoběžníku je součet čtverců úhlopříček roven součtu čtverců všech čtyř stran.

> [!example] Příklad
> $\Vert -3 \cdot (1; 2)\Vert = \Vert(-3; -6)\Vert = \sqrt{45} = 3\sqrt{5} = \vert -3\vert \cdot \sqrt{5}$.
> Trojúhelník: $\vec{x} = (3; 0)$, $\vec{y} = (0; 4)$, $\Vert\vec{x} + \vec{y}\Vert = 5 \le 3 + 4 = 7$.
> Rovnoběžník: $\vec{x} = (1; 0)$, $\vec{y} = (0; 1)$: $\Vert(1; 1)\Vert^2 + \Vert(1; -1)\Vert^2 = 2 + 2 = 4 = 2 \cdot 1 + 2 \cdot 1$.

> [!obrazek] Trojúhelníková nerovnost a rovnoběžníková rovnost
> ![[lag18-normy.png]]
> *Vlevo cesta modrým $\vec{x}$ a oranžovým $\vec{y}$ je delší než zelená zkratka $\vec{x} + \vec{y}$. Vpravo rovnoběžník se stranami $\vec{x}$, $\vec{y}$ a úhlopříčkami $\vec{x} + \vec{y}$ (zeleně) a $\vec{x} - \vec{y}$ (červeně).*

> [!pozor] Odmocnina ze součtu není součet odmocnin
> $\Vert\vec{x} + \vec{y}\Vert$ se obecně **nerovná** $\Vert\vec{x}\Vert + \Vert\vec{y}\Vert$, platí jen nerovnost. Rovnost nastane, právě když jeden vektor je nezáporným násobkem druhého (stejný směr).

## §7 Skalární součin → norma → metrika → konvergence

Každý pojem umí vyrobit ten další, opačně to obecně nejde (pozn. 12.11\*):

| skalární součin | $\subseteq$ norma | $\subseteq$ metrika | $\subseteq$ topologie |
| --- | --- | --- | --- |
| $\langle\vec{x}\vert\vec{y}\rangle$ | $\Vert\vec{x}\Vert = \sqrt{\langle\vec{x}\vert\vec{x}\rangle}$ | $d(\vec{x}, \vec{y}) = \Vert\vec{y} - \vec{x}\Vert$ | $\vec{x}_n \to \vec{y} \Leftrightarrow \Vert\vec{y} - \vec{x}_n\Vert \to 0$ |
| délka i úhel | jen délka | jen vzdálenost | jen „blízko / daleko“ |

> [!definice] Definice · pozn. 12.11\*
> Buď $L$ lineární prostor s [[norma|normou]] $\Vert\cdot\Vert$. **Vzdálenost** (metrika) vektorů $\vec{x}, \vec{y} \in L$ je
> $$
> d(\vec{x}, \vec{y}) = \Vert\vec{y} - \vec{x}\Vert.
> $$

^def-vzdalenost

> [!lidsky] Lidsky
> Vzdálenost dvou bodů je délka šipky, která vede z jednoho do druhého (srovnej [[absolutní hodnota|absolutní hodnotu]] $\vert y - x\vert$ na přímce a [[vzdálenost dvou funkcí]] z analýzy). Tak se to dělá v rovině odjakživa, teď to funguje v každém prostoru s normou, třeba i mezi dvěma funkcemi.

> [!example] Příklad
> $d((1; 2), (4; 6)) = \Vert(3; 4)\Vert = 5$. Mezi funkcemi $x$ a $x^2$ v $C([0, 1])$: $d = \sqrt{1/30} \approx 0{,}18$.

> [!definice] Definice · příklad pozn. 12.12\*
> Pro $\vec{x} \in \mathbb{R}^n$ definujeme
> $$
> \Vert\vec{x}\Vert_1 = \vert x_1\vert + \dots + \vert x_n\vert, \qquad \Vert\vec{x}\Vert_\infty = \max_{i = 1, \dots, n}\vert x_i\vert.
> $$
> Obě splňují vlastnosti 1–3 z [[věta o vlastnostech normy|věty o vlastnostech normy]], ale ne [[rovnoběžníková rovnost|rovnoběžníkovou rovnost]], takže **nepocházejí ze žádného skalárního součinu**.

^def-normy-1-inf

> [!lidsky] Lidsky
> Tři způsoby, jak jedním číslem shrnout chybu: $\Vert\cdot\Vert$ (eukleidovská) trestá velké chyby víc, protože je umocňuje; $\Vert\cdot\Vert_1$ chyby prostě sečte; $\Vert\cdot\Vert_\infty$ hlídá jen tu největší. Délku umí všechny tři, úhel jen ta první.

> [!example] Příklad
> $\vec{x} = (3; -4; 12)$: $\Vert\vec{x}\Vert_1 = 19$, $\Vert\vec{x}\Vert = 13$, $\Vert\vec{x}\Vert_\infty = 12$.
> Rovnoběžníková rovnost pro $\Vert\cdot\Vert_1$ selže: $\vec{x} = (1; 0)$, $\vec{y} = (0; 1)$ dá vlevo $2^2 + 2^2 = 8$, vpravo $2 + 2 = 4$.

> [!obrazek] Jednotkové „kružnice“
> ![[lag18-jednotkove-koule.png]]
> *Body se vzdáleností $1$ od počátku: modře pro $\Vert\cdot\Vert_1$ (kosočtverec), zeleně pro eukleidovskou normu (kružnice), oranžově pro $\Vert\cdot\Vert_\infty$ (čtverec).*

> [!definice] Definice · pozn. 12.11\*
> V lineárním prostoru s normou **posloupnost $(\vec{x}_n)$ konverguje k $\vec{y}$**, jestliže
> $$
> \lim_{n \to \infty}\Vert\vec{y} - \vec{x}_n\Vert = 0.
> $$

^def-konvergence-podle-normy

> [!lidsky] Lidsky
> Vektory $\vec{x}_n$ se blíží k $\vec{y}$, když jejich vzdálenost od $\vec{y}$ jde k nule. V konečné dimenzi je jedno, kterou normu vezmeš, a vyjde to samé jako konvergence po složkách; u funkcí se normy liší a na volbě záleží.

> [!example] Příklad
> $\vec{x}_n = \left(\frac{1}{n}; 1 + \frac{1}{n}\right) \to (0; 1)$, protože $\Vert(0; 1) - \vec{x}_n\Vert = \frac{\sqrt{2}}{n} \to 0$.

> [!veta] Tvrzení (polarizační identita) · pozn. 12.11\*
> ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem== $\Rightarrow$ pro každé $\vec{x}, \vec{y} \in L$ je **$\langle\vec{x}\vert\vec{y}\rangle = \frac{1}{4}\left(\Vert\vec{x} + \vec{y}\Vert^2 - \Vert\vec{x} - \vec{y}\Vert^2\right)$**. Naopak každá funkce $\Vert\cdot\Vert : L \to \mathbb{R}$ se všemi čtyřmi vlastnostmi z věty o vlastnostech normy (včetně rovnoběžníkové rovnosti) je normou skalárního součinu daného tímto vzorcem.
> > [!note]- Důkaz první části
> > $\Vert\vec{x} \pm \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 \pm 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2$, rozdíl je $4\langle\vec{x}\vert\vec{y}\rangle$. Druhá část se zde nedokazuje.

^veta-polarizacni-identita

> [!lidsky] Lidsky
> Skalární součin jde spočítat jen z délek: změř úhlopříčky rovnoběžníku nad $\vec{x}$ a $\vec{y}$. Obvyklé axiomy normy rovnoběžníkovou rovnost nevyžadují, a proto existují normy bez skalárního součinu ($\Vert\cdot\Vert_1$, $\Vert\cdot\Vert_\infty$): norma je obecně slabší pojem.

> [!example] Příklad
> $\vec{x} = (1; 2)$, $\vec{y} = (3; -1)$: $\Vert(4; 1)\Vert^2 = 17$, $\Vert(-2; 3)\Vert^2 = 13$, $\frac{1}{4}(17 - 13) = 1 = \langle\vec{x}\vert\vec{y}\rangle$.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč se skalární součin nedefinuje jedním vzorcem $x_1y_1 + \dots + x_ny_n$?
> Různé úlohy potřebují různou „délku“: **váhy** u měření, **funkce** (součet se mění v integrál), **změna souřadnic**. Proto se definuje **vlastnostmi** (symetrie, linearita, pozitivní definitnost).

> [!karta|02]- Proč axiom pozitivní definitnosti požaduje $\langle\vec{x}\vert\vec{x}\rangle > 0$ jen pro $\vec{x} \neq \vec{0}$?
> Z linearity ve 2. argumentu je vždy **$\langle\vec{x}\vert\vec{0}\rangle = \langle\vec{x}\vert 0 \cdot \vec{0}\rangle = 0$**, takže $\langle\vec{0}\vert\vec{0}\rangle = 0$ a pro nulový vektor $> 0$ platit nemůže.

> [!karta|03]- Proč je skalární součin lineární i v 1. argumentu, když to definice nežádá?
> **Symetrie** převede 1. argument na 2.: $\langle\alpha\vec{x} + \vec{y}\vert\vec{z}\rangle = \langle\vec{z}\vert\alpha\vec{x} + \vec{y}\rangle = \alpha\langle\vec{z}\vert\vec{x}\rangle + \langle\vec{z}\vert\vec{y}\rangle$ a znovu symetrie.

> [!karta|04]- Proč definice skalárního součinu nefunguje nad $\mathbb{C}$?
> Symetrická bilineární forma by dala **$\langle\mathrm{i}\vec{x}\vert\mathrm{i}\vec{x}\rangle = -\langle\vec{x}\vert\vec{x}\rangle$**, takže kladnost nejde splnit. Nad $\mathbb{C}$ se místo symetrie chce $\langle\vec{y}\vert\vec{x}\rangle = \overline{\langle\vec{x}\vert\vec{y}\rangle}$.

> [!karta|05]- Jak se v $\mathbb{R}^2$ odvodí $\cos\gamma = \frac{x_1y_1 + x_2y_2}{\vert\vec{x}\vert\,\vert\vec{y}\vert}$?
> **Otočíš** $\vec{y}$ o $-\alpha$ (úhel $\vec{x}$ s osou), takže $\vec{x}$ míří po ose $x$. První složka otočeného vektoru je $\frac{x_1y_1 + x_2y_2}{\vert\vec{x}\vert}$ a délka zůstane $\vert\vec{y}\vert$.

> [!karta|06]- Proč má definice úhlu $\arccos\frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert}$ smysl v každém prostoru se skalárním součinem?
> **Cauchyho–Schwarzova nerovnost** dává $\vert\langle\vec{x}\vert\vec{y}\rangle\vert \le \Vert\vec{x}\Vert\,\Vert\vec{y}\Vert$, zlomek tedy leží v **$[-1, 1]$**, kde je arccos definovaný. Vektory musí být nenulové, jinak dělíš nulou.

> [!karta|07]- Kdy nastává v Cauchyho–Schwarzově nerovnosti rovnost?
> Právě když je $(\vec{x}, \vec{y})$ **lineárně závislá**, tedy jeden je násobkem druhého (včetně případu, kdy je některý nulový). Geometricky leží na **jedné přímce**, úhel $0$ nebo $\pi$.

> [!karta|08]- Dokaž Cauchyho–Schwarzovu nerovnost pro LN dvojici $(\vec{x}, \vec{y})$.
> $0 < \Vert\vec{y} - \alpha\vec{x}\Vert^2 = \Vert\vec{y}\Vert^2 - 2\alpha\langle\vec{x}\vert\vec{y}\rangle + \alpha^2\Vert\vec{x}\Vert^2$. Dosaď **$\alpha = \frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert^2}$**: $0 < \Vert\vec{y}\Vert^2 - \frac{\langle\vec{x}\vert\vec{y}\rangle^2}{\Vert\vec{x}\Vert^2}$, vynásob $\Vert\vec{x}\Vert^2$ a odmocni.

> [!karta|09]- Dokaž trojúhelníkovou nerovnost $\Vert\vec{x} + \vec{y}\Vert \le \Vert\vec{x}\Vert + \Vert\vec{y}\Vert$.
> $\Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2 \le \Vert\vec{x}\Vert^2 + 2\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert + \Vert\vec{y}\Vert^2 = (\Vert\vec{x}\Vert + \Vert\vec{y}\Vert)^2$ podle **Cauchyho–Schwarze**, pak odmocni.

> [!karta|10]- Proč norma $\Vert\cdot\Vert_1$ na $\mathbb{R}^2$ nepochází z žádného skalárního součinu?
> Norma ze skalárního součinu splňuje **rovnoběžníkovou rovnost**. Pro $\Vert\cdot\Vert_1$ a $\vec{x} = (1; 0)$, $\vec{y} = (0; 1)$ vyjde vlevo $4 + 4 = 8$, vpravo $2 + 2 = 4$, **neplatí**.

> [!karta|11]- Jak z normy (splňující rovnoběžníkovou rovnost) dostaneš zpět skalární součin?
> **Polarizační identitou** $\langle\vec{x}\vert\vec{y}\rangle = \frac{1}{4}\left(\Vert\vec{x} + \vec{y}\Vert^2 - \Vert\vec{x} - \vec{y}\Vert^2\right)$: rozdíl roznásobených čtverců je $4\langle\vec{x}\vert\vec{y}\rangle$.

> [!karta|12]- Co umí skalární součin, norma a metrika a proč to nejde obrátit?
> Součin dá **délku i úhel**, norma **jen délku**, metrika **jen vzdálenost**. Z normy $\Vert\cdot\Vert_1$ úhel neuděláš (nepochází ze skalárního součinu) a metrika nemusí žít ani v lineárním prostoru.

> [!karta|13]- Čím se liší $\Vert\cdot\Vert$, $\Vert\cdot\Vert_1$ a $\Vert\cdot\Vert_\infty$ jako míra chyby?
> Eukleidovská **umocňuje**, takže velké chyby váží víc; $\Vert\cdot\Vert_1$ chyby **sečte**; $\Vert\cdot\Vert_\infty$ hlídá jen **největší** chybu.

### Příklady na procvičení

> [!priklad|14]- Je $\langle\vec{x}\vert\vec{y}\rangle = x_1y_1 - x_2y_2$ skalární součin na $\mathbb{R}^2$?
> Symetrický a lineární je, ale **$\langle(0; 1)\vert(0; 1)\rangle = -1 < 0$**, porušuje pozitivní definitnost. **Není.**

> [!priklad|15]- Jaký úhel svírají $(1; 0; 1)$ a $(0; 1; 1)$ se standardním skalárním součinem?
> $\langle\cdot\vert\cdot\rangle = 1$, obě normy $\sqrt{2}$, $\cos\gamma = \frac{1}{2}$, **$\gamma = \frac{\pi}{3} = 60°$**.

> [!priklad|16]- Je $\langle\vec{x}\vert\vec{y}\rangle = 2x_1y_1 + x_1y_2 + x_2y_1 + x_2y_2$ skalární součin na $\mathbb{R}^2$?
> Symetrický (smíšené členy jsou souměrné) a lineární ve 2. argumentu je. $\langle\vec{x}\vert\vec{x}\rangle = 2x_1^2 + 2x_1x_2 + x_2^2 = x_1^2 + (x_1 + x_2)^2 > 0$ pro $\vec{x} \neq \vec{0}$ (nula jen při $x_1 = 0$ a $x_1 + x_2 = 0$). **Je.**

> [!priklad|17]- Spočti $\Vert x\Vert$ a úhel funkcí $1$ a $x$ v $C([0, 1])$ s integrálním skalárním součinem.
> $\Vert x\Vert^2 = \int_0^1 x^2 = \frac{1}{3}$, **$\Vert x\Vert = \frac{1}{\sqrt{3}}$**; $\langle 1\vert x\rangle = \frac{1}{2}$, $\Vert 1\Vert = 1$, $\cos\gamma = \frac{1/2}{1/\sqrt{3}} = \frac{\sqrt{3}}{2}$, **$\gamma = \frac{\pi}{6} = 30°$**.

> [!priklad|18]- Ověř Cauchyho–Schwarzovu nerovnost pro $(1; 2; 2)$ a $(3; 0; 4)$ se standardním součinem.
> $\langle\cdot\vert\cdot\rangle = 3 + 0 + 8 = 11$, normy $3$ a $5$: **$11 \le 15$**, ostře, protože vektory nejsou násobky.

> [!priklad|19]- Spočti $\Vert\vec{x}\Vert_1$, $\Vert\vec{x}\Vert$ a $\Vert\vec{x}\Vert_\infty$ pro $\vec{x} = (3; -4; 12)$.
> **$19$**, $\sqrt{9 + 16 + 144} = $ **$13$**, **$12$**. Vždy $\Vert\cdot\Vert_\infty \le \Vert\cdot\Vert \le \Vert\cdot\Vert_1$.

> [!priklad|20]- Jaká je vzdálenost funkcí $x$ a $x^2$ v $C([0, 1])$ s integrálním skalárním součinem?
> $\int_0^1 (x - x^2)^2\,\mathrm{d}x = \frac{1}{3} - \frac{1}{2} + \frac{1}{5} = \frac{1}{30}$, **$d = \frac{1}{\sqrt{30}} \approx 0{,}18$**.

> [!priklad|21]- Pro která $c \in \mathbb{R}$ je $\langle\vec{x}\vert\vec{y}\rangle = x_1y_1 + cx_2y_2$ skalární součin na $\mathbb{R}^2$?
> Symetrie a linearita platí pro každé $c$. $\langle(0; 1)\vert(0; 1)\rangle = c$ musí být kladné a pro $c > 0$ je $x_1^2 + cx_2^2 > 0$ při $\vec{x} \neq \vec{0}$: **právě pro $c > 0$**.

---
← [[LAG 17 – Kritérium diagonalizovatelnosti, aplikace a Jordanův tvar|25. 11. 2026 Kritérium diagonalizovatelnosti, aplikace a Jordanův tvar]] · [[LAG 19 – Ortogonální báze, ortogonální projekce a Gramův–Schmidtův proces|2. 12. 2026 Ortogonální báze, ortogonální projekce a Gramův–Schmidtův proces]] →

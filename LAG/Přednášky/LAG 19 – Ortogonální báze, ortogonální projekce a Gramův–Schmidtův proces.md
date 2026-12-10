---
predmet: LAG
prednaska: 19
datum: 2026-12-02
zdroj: "notes.pdf, kap. 12.2–12.3, pozn. 12.13–12.37"
tags: [prednaska, LAG]
---

# LAG 19 – Ortogonální báze, ortogonální projekce a Gramův–Schmidtův proces

*Přednáška 19 · středa 2. 12. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, kap. 12.2–12.3 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `standardní skalární součin jako xᵀy` `lineární forma` `kolmé vektory` `ortogonální a ortonormální posloupnost` `Pythagorova věta` `ortogonální báze` `skalární součin v ortonormální bázi` `souřadnice v ortogonální bázi` `diskrétní Fourierův rozklad` `ortogonální doplněk` `ortogonální projekce` `nejlepší aproximace` `Gramův–Schmidtův proces`

Minule jsme skalárním součinem změřili délku a úhel. Dnes z něj vytěžíme kolmost. Ukáže se, že báze z navzájem kolmých vektorů je ideální souřadný systém: souřadnice se počítají jediným skalárním součinem bez řešení soustavy a každý skalární součin v ní vypadá jako ten standardní. Kolmý průmět do podprostoru je nejbližší bod podprostoru, a Gramův–Schmidtův proces ukazuje, jak z libovolné báze kolmou bázi vyrobit.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| lineární forma | lineární zobrazení $L \to \mathbb{R}$; na $\mathbb{R}^n$ je to vždy $\vec{y} \mapsto \langle\vec{x}\vert\vec{y}\rangle$ | $2y_1 - y_2 + 3y_3 = \langle(2; -1; 3)\vert\vec{y}\rangle$ |
| kolmé vektory ♥ | $\langle\vec{x}\vert\vec{y}\rangle = 0$ | $(1; 2; 2) \perp (2; 1; -2)$ |
| ortogonální / ortonormální posloupnost ♥ | $\langle\vec{x}_i\vert\vec{x}_j\rangle = 0$ pro $i \ne j$; navíc $\Vert\vec{x}_i\Vert = 1$ | $\langle\vec{x}_i\vert\vec{x}_j\rangle = \delta_{ij}$ |
| Pythagorova věta | $\vec{x} \perp \vec{y} \Rightarrow \Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2$ | $9 + 9 = 18$ |
| ortogonální posloupnost je LN | nenulové kolmé vektory jsou lineárně nezávislé | $n$ takových v dimenzi $n$ = báze |
| skalární součin v ONB | $\langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{X}})^{\mathsf{T}}[\vec{y}]^{\mathcal{X}}$ | v ONB je každý součin „standardní“ |
| souřadnice v OGB | $\alpha_i = \frac{\langle\vec{x}_i\vert\vec{v}\rangle}{\Vert\vec{x}_i\Vert^2}$, v ONB $\alpha_i = \langle\vec{x}_i\vert\vec{v}\rangle$ | $(9; 0; 9) = 3\vec{x}_1 + 3\vec{x}_3$ |
| ortogonální doplněk ♥ | $M^\perp$ = vektory kolmé na všechny prvky $M$ | $\{(1; 1; 1)\}^\perp$: rovina $x + y + z = 0$ |
| ortogonální projekce ♥ | $\vec{v} \in V$ s $\vec{x} - \vec{v} \in V^\perp$ | $(1; 2)$ na $\mathrm{span}\{(3; 1)\}$: $(\frac{3}{2}; \frac{1}{2})$ |
| projekce = nejlepší aproximace | $\Vert\vec{x} - \vec{u}\Vert > \Vert\vec{x} - \vec{v}\Vert$ pro $\vec{u} \in V$, $\vec{u} \ne \vec{v}$ | projekce je jediná |
| vzorec pro projekci | $\vec{v} = \sum_i \frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$ pro OGB $(\vec{x}_1, \dots, \vec{x}_k)$ podprostoru $V$ | jen s **ortogonální** bází |
| Gramův–Schmidtův proces | $\vec{y}_k = \vec{x}_k - \sum_{i<k}\frac{\langle\vec{y}_i\vert\vec{x}_k\rangle}{\Vert\vec{y}_i\Vert^2}\vec{y}_i$ | každý prostor konečné dimenze má ONB |
| linearita projekce | $\vec{x} \mapsto \vec{v}$ je lineární zobrazení, pokud $\dim V < \infty$ | |

## §1 Standardní skalární součin a lineární formy

[[standardní skalární součin|Standardní skalární součin]] na $\mathbb{R}^n$ jde zapsat jako součin matic (pozn. 12.13):

$$
\langle\vec{x}\vert\vec{y}\rangle = x_1y_1 + \dots + x_ny_n = \begin{pmatrix} x_1 & \cdots & x_n \end{pmatrix}\begin{pmatrix} y_1 \\ \vdots \\ y_n \end{pmatrix} = \vec{x}^{\mathsf{T}}\vec{y}.
$$

[[transponovaná matice|Transpozice]] udělá ze sloupce $\vec{x}$ matici $\vec{x}^{\mathsf{T}} \in \mathbb{R}^{1 \times n}$ s jedním řádkem, a taková matice je [[matice zobrazení v kanonické bázi|maticí]] lineárního zobrazení $\mathbb{R}^n \to \mathbb{R}$.

> [!definice] Definice · pozn. 12.13
> Nechť $L$ je lineární prostor nad $\mathbb{R}$. [[lineární zobrazení|Lineární zobrazení]] $\varphi : L \to \mathbb{R}$ (do tělesa) se nazývá **lineární forma** (též lineární funkcionál). Množina všech lineárních forem je $\mathrm{Lin}(L, \mathbb{R})$.

^def-linearni-forma

> [!lidsky] Lidsky
> Lineární forma ze vstupního vektoru udělá jediné číslo, a to lineárně: součet vektorů dá součet čísel, dvojnásobek dvojnásobek. Typický příklad: „vezmi 2× první složku, odečti druhou a přidej 3× třetí“.

> [!example] Příklad
> $\varphi(\vec{y}) = 2y_1 - y_2 + 3y_3$ je lineární forma na $\mathbb{R}^3$, její matice je řádek $[\varphi]^{\mathcal{E}} = (2\ \ {-1}\ \ 3)$ a $\varphi((1; 1; 1)) = 4$.
> Forma $\vec{y} \mapsto y_i$ vrací $i$-tou souřadnici, její řádek je $(0 \cdots 0\ 1\ 0 \cdots 0)$ s jedničkou na místě $i$, tedy $y_i = \langle\vec{e}_i\vert\vec{y}\rangle$.
> Není to lineární forma: $\vec{y} \mapsto y_1 + 1$ (nula se nezobrazí na nulu) ani $\vec{y} \mapsto y_1y_2$.

> [!veta] Tvrzení (vektory ↔ lineární formy) · pozn. 12.13, cvičení 12.14
> Pro každé $\vec{x} \in \mathbb{R}^n$ je $\varphi_{\vec{x}}(\vec{y}) = \langle\vec{x}\vert\vec{y}\rangle$ lineární forma. **Naopak každá lineární forma $\varphi : \mathbb{R}^n \to \mathbb{R}$ má tvar $\varphi(\vec{y}) = \langle\vec{x}_\varphi\vert\vec{y}\rangle$, kde $\vec{x}_\varphi = ([\varphi]^{\mathcal{E}})^{\mathsf{T}}$.** Transpozice je tedy vzájemně jednoznačné přiřazení $\mathbb{R}^n \leftrightarrow \mathrm{Lin}(\mathbb{R}^n, \mathbb{R})$.
> Obecněji: ==$L$ je lineární prostor nad $\mathbb{R}$ konečné dimenze se skalárním součinem== $\Rightarrow$ **ke každé lineární formě $\varphi$ existuje $\vec{x} \in L$ s $\varphi(\vec{y}) = \langle\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{y}$**. Verzi pro nekonečnou dimenzi se říká Rieszova věta.

^veta-riesz

> [!lidsky] Lidsky
> Na $\mathbb{R}^n$ je „lineární funkce do čísel“ a „vektor“ totéž: koeficienty formy poskládáš do vektoru a forma je pak skalární součin s ním. Řádek $(2\ \ {-1}\ \ 3)$ postavený na výšku je vektor $(2; -1; 3)$.

Odtud geometrický pohled na lineární rovnice: rovnice $a_1x_1 + \dots + a_nx_n = 0$ je $\langle\vec{a}\vert\vec{x}\rangle = 0$, takže **řešení jsou přesně vektory kolmé na vektor koeficientů** $\vec{a}$.

> [!obrazek] Rovnice jako kolmost
> ![[lag19-formy.png]]
> *Modře přímka $2x - y = 0$ a modrá šipka $(2; -1)$, na kterou je kolmá; oranžově přímka $x + y = 3$ a její kolmý vektor $(1; 1)$. Zelený vektor $(1; 2)$ leží na modré přímce, tedy $\langle(2; -1)\vert(1; 2)\rangle = 0$. Červeně průsečík soustavy $x + y = 3$, $2x - y = 0$.*

> [!example] Příklad
> $\{(x; y) \mid 2x - y = 0\} = \{(x; y) \mid \langle(2; -1)\vert(x; y)\rangle = 0\} = \mathrm{span}\{(1; 2)\}$: přímka kolmá na $(2; -1)$.

> [!navic] Úhel pro připomenutí
> Z minula: $\Vert\vec{x}\Vert = \sqrt{\langle\vec{x}\vert\vec{x}\rangle}$ a pro nenulové vektory $\cos\gamma = \frac{\langle\vec{x}\vert\vec{y}\rangle}{\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert}$ ([[úhel vektorů]]). Kolmost je případ $\cos\gamma = 0$; definice kolmosti ale nulový vektor nevylučuje. Nad $\mathbb{C}$ by se místo transpozice používalo hermitovské sdružení $\mathsf{A}^*$ (transpozice + komplexně sdružené prvky), pozn. 12.15.

## §2 Ortogonalita

> [!definice] Definice · pozn. 12.16 ♥
> Nechť $L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem. Vektory $\vec{x}, \vec{y} \in L$ jsou **vzájemně ortogonální** neboli **kolmé**, jestliže $\langle\vec{x}\vert\vec{y}\rangle = 0$. Píšeme $\vec{x} \perp \vec{y}$.

^def-ortogonalni-vektory

> [!lidsky] Lidsky
> Kolmé = skalární součin je nula. V rovině je to pravý úhel, v obecném prostoru je to definice. Kolmost závisí na zvoleném skalárním součinu a nulový vektor je kolmý na všechno.

> [!example] Příklad
> Standardní součin: $\langle(1; 2; 2)\vert(2; 1; -2)\rangle = 2 + 2 - 4 = 0$, kolmé. $(1; 1)$ a $(1; -2)$ kolmé nejsou ($1 - 2 = -1$), ale s [[vážený skalární součin|váženým součinem]] $2x_1y_1 + x_2y_2$ ano ($2 - 2 = 0$).
> Funkce $1$ a $x$ na $[-1, 1]$ s integrálním součinem: $\int_{-1}^1 x\,\mathrm{d}x = 0$, kolmé; na $[0, 1]$ ne ($\frac{1}{2}$).

> [!definice] Definice · pozn. 12.17 ♥
> Nechť $L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem. Posloupnost $(\vec{x}_1, \dots, \vec{x}_n)$ vektorů z $L$ se nazývá
> - **ortogonální**, jestliže $\langle\vec{x}_i\vert\vec{x}_j\rangle = 0$ pro každé $i \ne j$,
> - **ortonormální**, jestliže je ortogonální a navíc $\Vert\vec{x}_i\Vert = 1$ pro každé $i$.
>
> Ortonormalitu lze zapsat jedinou rovností $\langle\vec{x}_i\vert\vec{x}_j\rangle = \delta_{ij}$ ([[Kroneckerovo delta]], pozn. 12.19).

^def-ortogonalni-posloupnost

> [!lidsky] Lidsky
> Ortogonální posloupnost: každé dva různé vektory jsou na sebe kolmé, jako osy $x$, $y$, $z$. Ortonormální: navíc má každý délku 1, jako $\vec{e}_1, \vec{e}_2, \vec{e}_3$. Z ortogonální posloupnosti nenulových vektorů uděláš ortonormální vydělením každého vektoru jeho normou.

> [!example] Příklad
> $((1; 1; 0), (1; -1; 0), (0; 0; 2))$ je ortogonální, ale ne ortonormální (normy $\sqrt{2}$, $\sqrt{2}$, $2$). Po vydělení normou: $\left(\frac{1}{\sqrt{2}}(1; 1; 0), \frac{1}{\sqrt{2}}(1; -1; 0), (0; 0; 1)\right)$ je ortonormální.
> $((1; 0), (0; 0))$ je ortogonální (nulový vektor je kolmý na všechno), ortonormální ne.

> [!pozor] Ortogonální posloupnost smí obsahovat nulový vektor
> Definice kolmosti na rozdíl od [[úhel vektorů|úhlu]] nevyžaduje nenulové vektory (pozn. 12.20). Ortogonální posloupnost tedy může obsahovat $\vec{0}$ a pak je lineárně závislá. U ortonormální posloupnosti to vyloučí podmínka $\Vert\vec{x}_i\Vert = 1$.

> [!veta] Věta (Pythagorova) · věta 12.21
> Nechť ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem a $(\vec{x}, \vec{y})$ ortogonální posloupnost v $L$==. Pak **$\Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2$**.
> > [!note]- Důkaz
> > Roznásob ([[bilinearita skalárního součinu|bilinearita]]) a použij $\langle\vec{x}\vert\vec{y}\rangle = 0$:
> > $$
> > \Vert\vec{x} + \vec{y}\Vert^2 = \langle\vec{x} + \vec{y}\vert\vec{x} + \vec{y}\rangle = \Vert\vec{x}\Vert^2 + 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2.
> > $$

^veta-pythagoras

> [!lidsky] Lidsky
> Školní $a^2 + b^2 = c^2$, jen v libovolném prostoru se skalárním součinem. Tady se Pythagorova věta vlastně nedokazuje: kolmost je definovaná přesně tak, aby platila.

> [!example] Příklad
> $\vec{x} = (1; 2; 2)$, $\vec{y} = (2; 1; -2)$ jsou kolmé, $\Vert\vec{x}\Vert^2 = \Vert\vec{y}\Vert^2 = 9$ a $\Vert\vec{x} + \vec{y}\Vert^2 = \Vert(3; 3; 0)\Vert^2 = 18 = 9 + 9$.

> [!obrazek] Pythagorova věta
> ![[lag19-pythagoras.png]]
> *Modrý $\vec{x}$ a oranžový $\vec{y}$ jsou kolmé, zelený součet $\vec{x} + \vec{y}$ je přepona: $4^2 + 3^2 = 5^2$.*

> [!navic] Kosinová věta (cvičení 12.22)
> Pro nenulové $\vec{x}, \vec{y}$ svírající úhel $\alpha$ platí $\Vert\vec{x} - \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2 - 2\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert\cos\alpha$, protože $\langle\vec{x}\vert\vec{y}\rangle = \Vert\vec{x}\Vert\,\Vert\vec{y}\Vert\cos\alpha$. V poznámkách (cv. 12.22) stojí $\Vert\vec{x} + \vec{y}\Vert^2$ s $-2\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert\cos\alpha$; to platí jen pro vnitřní úhel trojúhelníku ($\pi$ − úhel mezi $\vec{x}$ a $\vec{y}$). Pro úhel $\alpha$ mezi $\vec{x}$ a $\vec{y}$ je $\Vert\vec{x} + \vec{y}\Vert^2 = \Vert\vec{x}\Vert^2 + \Vert\vec{y}\Vert^2 + 2\Vert\vec{x}\Vert\,\Vert\vec{y}\Vert\cos\alpha$. Pro $\alpha = \frac{\pi}{2}$ vyjde Pythagorova věta.

## §3 Ortogonální báze

> [!veta] Věta · věta 12.23
> ==Každá ortogonální posloupnost obsahující pouze nenulové vektory== je **[[lineární nezávislost|lineárně nezávislá]]**.
> > [!note]- Důkaz
> > Nechť $(\vec{x}_1, \dots, \vec{x}_k)$ je [[ortogonální posloupnost|ortogonální]], $\vec{x}_i \ne \vec{0}$, a $\alpha_1\vec{x}_1 + \dots + \alpha_k\vec{x}_k = \vec{0}$. Skalárně vynásob vektorem $\vec{x}_j$:
> > $$
> > 0 = \Big\langle\vec{x}_j\,\Big\vert\,\sum_{i=1}^{k}\alpha_i\vec{x}_i\Big\rangle = \sum_{i=1}^{k}\alpha_i\langle\vec{x}_j\vert\vec{x}_i\rangle = \alpha_j\Vert\vec{x}_j\Vert^2.
> > $$
> > Všechny členy s $i \ne j$ jsou nulové díky kolmosti. Protože $\Vert\vec{x}_j\Vert^2 > 0$, je $\alpha_j = 0$, a to pro každé $j$.

^veta-ortogonalni-ln

> [!lidsky] Lidsky
> Kolmé vektory „ukazují do úplně jiných směrů“, takže žádný z nich nejde poskládat z ostatních. Skalární součin s $\vec{x}_j$ funguje jako filtr: z kombinace vytáhne jen člen s $\vec{x}_j$.

> [!veta] Důsledky · pozn. 12.24
> Nechť ==$L$ je lineární prostor se skalárním součinem, $\dim L = n \in \mathbb{N}$==. Pak
> - **každá $n$-prvková ortogonální posloupnost nenulových vektorů je báze $L$**, nazýváme ji **ortogonální báze** (OGB),
> - každá ortogonální posloupnost nenulových vektorů má nejvýš $n$ prvků,
> - každá ortonormální posloupnost je LN a **každá $n$-prvková ortonormální posloupnost je báze**, nazýváme ji **ortonormální báze** (ONB).

^veta-ortogonalni-baze

> [!lidsky] Lidsky
> U kolmých nenulových vektorů nemusíš ověřovat lineární nezávislost, ta platí automaticky. Stačí je spočítat: je jich tolik, kolik je dimenze, a máš [[báze|bázi]] (podle [[věta o bázi z n vektorů|věty o bázi z n vektorů]]).

> [!example] Příklad
> $((1; 2; 2), (2; 1; -2), (2; -2; 1))$: skalární součiny dvojic jsou $0$, $0$, $0$, vektory jsou nenulové a $\dim\mathbb{R}^3 = 3$, takže je to **ortogonální báze** $\mathbb{R}^3$. Každý má normu $3$; po vydělení třemi vznikne ortonormální báze. [[kanonická báze|Kanonická báze]] $(\vec{e}_1, \dots, \vec{e}_n)$ je ortonormální.

V první polovině semestru jsme viděli, že každý konečněrozměrný prostor je „v podstatě $\mathbb{R}^n$“, stačí zavést [[souřadnice]]. Následující tvrzení říká totéž o skalárních součinech: v ortonormální bázi je každý skalární součin ten standardní.

> [!veta] Tvrzení · tvrzení 12.25
> Nechť ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem a $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ jeho ortonormální báze==. Pak pro každé $\vec{x}, \vec{y} \in L$ platí
> $$
> \langle\vec{x}\vert\vec{y}\rangle = \left([\vec{x}]^{\mathcal{X}}\right)^{\mathsf{T}}[\vec{y}]^{\mathcal{X}}.
> $$
> > [!note]- Důkaz
> > Označ $[\vec{x}]^{\mathcal{X}} = (\alpha_1; \dots; \alpha_n)$, $[\vec{y}]^{\mathcal{X}} = (\beta_1; \dots; \beta_n)$, tedy $\vec{x} = \sum_i\alpha_i\vec{x}_i$, $\vec{y} = \sum_j\beta_j\vec{x}_j$. Bilinearita a $\langle\vec{x}_i\vert\vec{x}_j\rangle = \delta_{ij}$ dají
> > $$
> > \langle\vec{x}\vert\vec{y}\rangle = \sum_{i,j=1}^{n}\alpha_i\beta_j\langle\vec{x}_i\vert\vec{x}_j\rangle = \sum_{i=1}^{n}\alpha_i\beta_i\Vert\vec{x}_i\Vert^2 = \alpha_1\beta_1 + \dots + \alpha_n\beta_n.
> > $$

^veta-skalarni-soucin-v-onb

> [!lidsky] Lidsky
> Ať je skalární součin jakkoli divoký (vážený, integrální), v ortonormální bázi se počítá jako na střední škole: vynásob odpovídající souřadnice a sečti. Ortonormální báze je „pravoúhlý souřadný systém s jednotkovými osami“ pro daný součin.

> [!example] Příklad
> $\mathcal{X} = \left(\frac{1}{\sqrt{2}}(1; 1), \frac{1}{\sqrt{2}}(1; -1)\right)$ je ONB $\mathbb{R}^2$. Pro $\vec{x} = (3; 1)$ a $\vec{y} = (1; 2)$ je $[\vec{x}]^{\mathcal{X}} = (2\sqrt{2}; \sqrt{2})$, $[\vec{y}]^{\mathcal{X}} = (\frac{3}{\sqrt{2}}; -\frac{1}{\sqrt{2}})$ a $2\sqrt{2} \cdot \frac{3}{\sqrt{2}} + \sqrt{2} \cdot (-\frac{1}{\sqrt{2}}) = 6 - 1 = 5 = 3 \cdot 1 + 1 \cdot 2$.

> [!pozor] Jen v ortonormální bázi
> V obecné bázi součin souřadnic skalární součin nedá. Báze $((1; 0), (1; 1))$ v $\mathbb{R}^2$: $[(1; 1)] = (0; 1)$ a $\Vert(1; 1)\Vert^2 = 2$, ale $(0; 1)^{\mathsf{T}}(0; 1) = 1$.

## §4 Souřadnice v ortogonální bázi

> [!veta] Věta · věta 12.26
> Nechť ==$L$ je lineární prostor nad $\mathbb{R}$ se skalárním součinem a $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ ortogonální báze $L$==. Pak pro každé $\vec{v} \in L$ je jeho $i$-tá souřadnice v bázi $\mathcal{X}$
> $$
> \alpha_i = \frac{\langle\vec{x}_i\vert\vec{v}\rangle}{\Vert\vec{x}_i\Vert^2}.
> $$
> > [!note]- Důkaz
> > $\vec{v} = \sum_{k=1}^{n}\alpha_k\vec{x}_k$, skalárně vynásob $\vec{x}_i$: $\langle\vec{x}_i\vert\vec{v}\rangle = \sum_k\alpha_k\langle\vec{x}_i\vert\vec{x}_k\rangle = \alpha_i\Vert\vec{x}_i\Vert^2$, protože ostatní členy jsou nulové. Vyděl $\Vert\vec{x}_i\Vert^2 > 0$.

^veta-souradnice-v-ogb

> [!veta] Důsledek · důsledek 12.27
> Je-li ==$\mathcal{X}$ ortonormální báze==, pak **$\alpha_i = \langle\vec{x}_i\vert\vec{v}\rangle$**, tedy
> $$
> \vec{v} = \sum_{i=1}^{n}\langle\vec{x}_i\vert\vec{v}\rangle\,\vec{x}_i.
> $$

^veta-souradnice-v-onb

> [!lidsky] Lidsky
> V obecné bázi hledáš souřadnice řešením soustavy rovnic. V ortogonální bázi spočítáš každou souřadnici zvlášť jedním skalárním součinem a jedním dělením, ostatní bázové vektory vůbec nepotřebuješ. Číslo $\frac{\langle\vec{x}_i\vert\vec{v}\rangle}{\Vert\vec{x}_i\Vert^2}$ říká, „kolik $\vec{v}$ míří ve směru $\vec{x}_i$“.

> [!example] Příklad
> V OGB $((1; 2; 2), (2; 1; -2), (2; -2; 1))$ (všechny normy $3$, tedy $\Vert\vec{x}_i\Vert^2 = 9$) má $\vec{v} = (9; 0; 9)$ souřadnice
> $$
> \alpha_1 = \frac{9 + 0 + 18}{9} = 3, \quad \alpha_2 = \frac{18 + 0 - 18}{9} = 0, \quad \alpha_3 = \frac{18 + 0 + 9}{9} = 3.
> $$
> Kontrola: $3(1; 2; 2) + 3(2; -2; 1) = (9; 0; 9)$.

### Příklad: funkce zadaná čtyřmi body

Hledáme funkci tvaru $a + b\cos x + c\sin x + d\cos 2x$, která prochází body $[0; 2]$, $[\frac{\pi}{2}; 1]$, $[\pi; -1]$, $[\frac{3\pi}{2}; 3]$. Každou ze čtyř funkcí si zapamatujeme jen hodnotami v těchto bodech, tím dostaneme vektory v $\mathbb{R}^4$:

$$
\vec{x}_1 = \begin{pmatrix} 1 \\ 1 \\ 1 \\ 1 \end{pmatrix} \ (1), \quad \vec{x}_2 = \begin{pmatrix} 1 \\ 0 \\ -1 \\ 0 \end{pmatrix} \ (\cos x), \quad \vec{x}_3 = \begin{pmatrix} 0 \\ 1 \\ 0 \\ -1 \end{pmatrix} \ (\sin x), \quad \vec{x}_4 = \begin{pmatrix} 1 \\ -1 \\ 1 \\ -1 \end{pmatrix} \ (\cos 2x).
$$

Všech šest dvojic má standardní skalární součin $0$, takže $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_4)$ je ortogonální báze $\mathbb{R}^4$ s $\Vert\vec{x}_1\Vert^2 = \Vert\vec{x}_4\Vert^2 = 4$ a $\Vert\vec{x}_2\Vert^2 = \Vert\vec{x}_3\Vert^2 = 2$. Pro $\vec{v} = (2; 1; -1; 3)$:

$$
\alpha_1 = \frac{5}{4}, \quad \alpha_2 = \frac{2 + 1}{2} = \frac{3}{2}, \quad \alpha_3 = \frac{1 - 3}{2} = -1, \quad \alpha_4 = \frac{2 - 1 - 1 - 3}{4} = -\frac{3}{4}.
$$

Hledaná funkce je tedy $f(x) = \frac{5}{4} + \frac{3}{2}\cos x - \sin x - \frac{3}{4}\cos 2x$. Kontrola: $f(0) = \frac{5}{4} + \frac{3}{2} - \frac{3}{4} = 2$, $f(\pi) = \frac{5}{4} - \frac{3}{2} - \frac{3}{4} = -1$.

> [!obrazek] Diskrétní Fourierův rozklad
> ![[lag19-fourier.png]]
> *Vlevo bázové funkce $1$ (modře), $\cos x$ (oranžově), $\sin x$ (zeleně) a $\cos 2x$ (červeně) a jejich hodnoty v bodech $0$, $\frac{\pi}{2}$, $\pi$, $\frac{3\pi}{2}$, které tvoří vektory $\vec{x}_1, \dots, \vec{x}_4$. Vpravo výsledná funkce (modře) prochází zadanými červenými body.*

> [!navic] Fourierovy koeficienty · pozn. 12.28\*, 12.29\*
> Čísla $\langle\vec{x}_i\vert\vec{v}\rangle$ z důsledku 12.27 se někdy nazývají [[Fourierovy koeficienty]] a součet $\sum_i\langle\vec{x}_i\vert\vec{v}\rangle\vec{x}_i$ Fourierova řada. Na $C([0, 2\pi])$ s $\langle f\vert g\rangle = \int_0^{2\pi} fg$ je nekonečná posloupnost $(1, \sin x, \cos x, \sin 2x, \cos 2x, \dots)$ ortogonální (normy $\sqrt{\pi}$, jen konstanta má $\sqrt{2\pi}$). Odtud vzorce $a_k = \frac{1}{\pi}\int_0^{2\pi} f(x)\cos(kx)\,\mathrm{d}x$, $b_k = \frac{1}{\pi}\int_0^{2\pi} f(x)\sin(kx)\,\mathrm{d}x$, které zná i [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma|MA1 18]]. Pozor: báze v tomto předmětu je vždy konečná, nekonečná řada je jen neformální pohled. Příklad výše je jeho poctivá konečná verze (diskrétní Fourierova transformace).

## §5 Ortogonální doplněk a ortogonální projekce

> [!definice] Definice · pozn. 12.30 ♥
> Nechť $L$ je lineární prostor se skalárním součinem. Pro libovolnou množinu vektorů $M \subseteq L$ definujeme její **ortogonální doplněk**
> $$
> M^\perp = \{\vec{y} \in L \mid \langle\vec{y}\vert\vec{x}\rangle = 0 \text{ pro každé } \vec{x} \in M\}.
> $$

^def-ortogonalni-doplnek

> [!lidsky] Lidsky
> $M^\perp$ jsou všechny vektory kolmé na každý prvek $M$. V prostoru je doplněk přímky rovina, která je na ni kolmá, a doplněk roviny kolmá přímka. $M$ přitom nemusí být podprostor, ale $M^\perp$ podprostor vždy je.

> [!example] Příklad
> $M = \{(1; 1; 1)\}$ v $\mathbb{R}^3$: $M^\perp = \{(x; y; z) \mid x + y + z = 0\}$, rovina $\mathrm{span}\{(1; -1; 0), (1; 0; -1)\}$ dimenze $2$.
> $M = \{(2; -1)\}$ v $\mathbb{R}^2$: $M^\perp = \mathrm{span}\{(1; 2)\}$, řešení rovnice $2x - y = 0$ z §1.
> Krajní případy: $\{\vec{0}\}^\perp = L$ a $L^\perp = \{\vec{0}\}$ (jediný vektor kolmý sám na sebe je $\vec{0}$).

> [!obrazek] Ortogonální doplněk
> ![[lag19-doplnek.png]]
> *Modře vektor $(1; 1; 1)$ a jeho přímka, oranžově rovina $x + y + z = 0$, ortogonální doplněk $\{(1; 1; 1)\}^\perp$.*

> [!veta] Cvičení · cvičení 12.31
> ==Pro libovolnou množinu $M \subseteq L$== je **$M^\perp$ [[lineární podprostor]] $L$**.
> > [!note]- Důkaz
> > $\vec{0} \in M^\perp$, protože $\langle\vec{0}\vert\vec{x}\rangle = 0$. Jsou-li $\vec{y}, \vec{z} \in M^\perp$ a $\alpha \in \mathbb{R}$, pak pro každé $\vec{x} \in M$ je díky linearitě $\langle\alpha\vec{y} + \vec{z}\vert\vec{x}\rangle = \alpha\langle\vec{y}\vert\vec{x}\rangle + \langle\vec{z}\vert\vec{x}\rangle = 0$, tedy $\alpha\vec{y} + \vec{z} \in M^\perp$.

^veta-doplnek-podprostor

> [!lidsky] Lidsky
> Součet a násobek vektorů kolmých na $\vec{x}$ jsou zase kolmé na $\vec{x}$. Proto je $M^\perp$ vždy podprostor, i když $M$ je jen hromádka vektorů.

> [!definice] Definice · pozn. 12.32 ♥
> Nechť $L$ je lineární prostor se skalárním součinem, $V \le L$ a $\vec{x} \in L$. Vektor $\vec{v} \in V$ nazýváme **ortogonální projekce** (neboli **kolmý průmět**) vektoru $\vec{x}$ do podprostoru $V$, jestliže $\vec{x} - \vec{v} \in V^\perp$.

^def-ortogonalni-projekce

> [!lidsky] Lidsky
> Stín vektoru $\vec{x}$ na podprostor $V$ při světle kolmo shora. Poznáš ho podle toho, že leží ve $V$ a že „spojnice“ $\vec{x} - \vec{v}$ je kolmá na celé $V$.

> [!example] Příklad
> Projekce $\vec{x} = (1; 2)$ na přímku $V = \mathrm{span}\{(3; 1)\}$ je $\vec{v} = \frac{1}{2}(3; 1) = (\frac{3}{2}; \frac{1}{2})$: leží ve $V$ a $\vec{x} - \vec{v} = (-\frac{1}{2}; \frac{3}{2})$ splňuje $\langle(3; 1)\vert(-\frac{1}{2}; \frac{3}{2})\rangle = 0$.
> Projekce $(1; 2; 3)$ do roviny $xy$ (tedy $\mathrm{span}\{\vec{e}_1, \vec{e}_2\}$) je $(1; 2; 0)$, rozdíl $(0; 0; 3)$ je kolmý na rovinu.

> [!veta] Věta · věta 12.33
> Nechť ==$L$ je lineární prostor se skalárním součinem, $V \le L$, $\vec{x} \in L$ a $\vec{v} \in V$ je ortogonální projekce $\vec{x}$ do $V$==. Pak pro libovolné $\vec{u} \in V$, $\vec{u} \ne \vec{v}$, platí
> $$
> \Vert\vec{x} - \vec{u}\Vert > \Vert\vec{x} - \vec{v}\Vert.
> $$
> Důsledek: **ortogonální projekce je určena jednoznačně** a je to **nejbližší bod $V$** k $\vec{x}$ (srovnej [[věta o nejlepší aproximaci v L²-normě|nejlepší aproximaci v L²-normě]] v MA1).
> > [!note]- Důkaz
> > $\vec{x} - \vec{v} \in V^\perp$ a $\vec{v} - \vec{u} \in V$, takže jsou kolmé. Podle [[Pythagorova věta|Pythagorovy věty]]
> > $$
> > \Vert\vec{x} - \vec{u}\Vert^2 = \Vert(\vec{x} - \vec{v}) + (\vec{v} - \vec{u})\Vert^2 = \Vert\vec{x} - \vec{v}\Vert^2 + \Vert\vec{v} - \vec{u}\Vert^2 > \Vert\vec{x} - \vec{v}\Vert^2,
> > $$
> > protože $\vec{v} - \vec{u} \ne \vec{0}$. Kdyby existovaly dvě projekce $\vec{v}, \vec{v}'$, byla by každá ostře blíž než druhá, spor.

^veta-nejlepsi-aproximace

> [!lidsky] Lidsky
> Z bodu nad stolem je nejblíž ke stolu jeho kolmý průmět; každý jiný bod stolu je přeponou pravoúhlého trojúhelníku, a tedy dál. Proto je projekce **nejlepší aproximace** vektoru $\vec{x}$ vektorem z $V$: minimalizuje střední kvadratickou odchylku (pozn. 12.35\*).

> [!obrazek] Projekce do roviny
> ![[lag19-projekce.png]]
> *Modře $\vec{x} = (1; 2; 3)$, šedomodře rovina $V = \mathrm{span}\{(1; 1; 0), (1; -1; 2)\}$, zeleně projekce $\vec{v}$, červeně kolmá spojnice $\vec{x} - \vec{v}$. Oranžový $\vec{u} \in V$ je jiný bod roviny; přerušovaná vzdálenost $\Vert\vec{x} - \vec{u}\Vert$ je přepona, tedy delší než červená odvěsna.*

> [!veta] Věta · věta 12.34
> Nechť ==$L$ je lineární prostor se skalárním součinem a $V \le L$ má [[ortogonální báze|ortogonální bázi]] $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_k)$==. Pak ortogonální projekce vektoru $\vec{x} \in L$ do $V$ je
> $$
> \vec{v} = \frac{\langle\vec{x}_1\vert\vec{x}\rangle}{\Vert\vec{x}_1\Vert^2}\vec{x}_1 + \dots + \frac{\langle\vec{x}_k\vert\vec{x}\rangle}{\Vert\vec{x}_k\Vert^2}\vec{x}_k.
> $$
> > [!note]- Důkaz
> > $\vec{v} \in V$ je jasné. Stačí ověřit $\langle\vec{x}_i\vert\vec{x} - \vec{v}\rangle = 0$ pro každé $i$; z linearity pak plyne kolmost na celé $V = \mathrm{span}\{\vec{x}_1, \dots, \vec{x}_k\}$:
> > $$
> > \langle\vec{x}_i\vert\vec{x} - \vec{v}\rangle = \langle\vec{x}_i\vert\vec{x}\rangle - \sum_{j=1}^{k}\frac{\langle\vec{x}_j\vert\vec{x}\rangle}{\Vert\vec{x}_j\Vert^2}\langle\vec{x}_i\vert\vec{x}_j\rangle = \langle\vec{x}_i\vert\vec{x}\rangle - \langle\vec{x}_i\vert\vec{x}\rangle = 0.
> > $$

^veta-vypocet-projekce

> [!lidsky] Lidsky
> Projekce do podprostoru je součet projekcí na jednotlivé kolmé osy. Každý člen $\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$ je stín $\vec{x}$ na přímku $\mathrm{span}\{\vec{x}_i\}$. Je-li $V = L$, vyjde $\vec{v} = \vec{x}$ a vzorec je přesně [[věta o souřadnicích v ortogonální bázi|rozklad do ortogonální báze]].

> [!example] Příklad
> $V = \mathrm{span}\{(1; 1; 0), (1; -1; 2)\}$ (báze je ortogonální: $1 - 1 + 0 = 0$), $\vec{x} = (1; 2; 3)$:
> $$
> \vec{v} = \frac{3}{2}(1; 1; 0) + \frac{5}{6}(1; -1; 2) = \left(\frac{7}{3}; \frac{2}{3}; \frac{5}{3}\right), \qquad \vec{x} - \vec{v} = \left(-\frac{4}{3}; \frac{4}{3}; \frac{4}{3}\right).
> $$
> Kontrola: $\vec{x} - \vec{v}$ je kolmý na oba bázové vektory, vzdálenost $\vec{x}$ od roviny je $\Vert\vec{x} - \vec{v}\Vert = \frac{4}{\sqrt{3}} \approx 2{,}31$. Pro $\vec{u} = (1; 1; 0) \in V$ je $\Vert\vec{x} - \vec{u}\Vert = \sqrt{10} \approx 3{,}16$, víc.

> [!pozor] Vzorec potřebuje ortogonální bázi
> S neortogonální bází vzorec projekci nedá. $V = \mathbb{R}^2$ s bází $((1; 0), (1; 1))$ a $\vec{x} = (0; 1)$: vzorec dá $0 \cdot (1; 0) + \frac{1}{2}(1; 1) = (\frac{1}{2}; \frac{1}{2})$, ale projekce $\vec{x}$ do celého $\mathbb{R}^2$ je $\vec{x}$ sám. Nejdřív bázi zortogonalizuj ([[Gramův–Schmidtův ortogonalizační proces|Gram–Schmidt]], §6).

## §6 Gramův–Schmidtův ortogonalizační proces

Zbývá otázka, zda [[ortogonální báze]] vždy existuje. Odpověď dává konstrukce: od každého dalšího vektoru odečteme jeho projekci do obalu už hotových vektorů, a zbude kolmá část.

> [!veta] Věta (Gram–Schmidt) · věta 12.36
> Nechť ==$L$ je lineární prostor se skalárním součinem, $\dim L = n \in \mathbb{N}$==. Pak **v $L$ existuje ortogonální (i ortonormální) báze**. Z libovolné báze $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ ji sestrojí **Gramův–Schmidtův ortogonalizační proces**:
> $$
> \begin{aligned}
> \vec{y}_1 &= \vec{x}_1, \\
> \vec{y}_2 &= \vec{x}_2 - \frac{\langle\vec{y}_1\vert\vec{x}_2\rangle}{\Vert\vec{y}_1\Vert^2}\vec{y}_1, \\
> &\ \ \vdots \\
> \vec{y}_k &= \vec{x}_k - \sum_{i=1}^{k-1}\frac{\langle\vec{y}_i\vert\vec{x}_k\rangle}{\Vert\vec{y}_i\Vert^2}\vec{y}_i \qquad (k = 1, \dots, n).
> \end{aligned}
> $$
> $\mathcal{Y} = (\vec{y}_1, \dots, \vec{y}_n)$ je ortogonální báze $L$ a $\mathrm{span}\{\vec{y}_1, \dots, \vec{y}_k\} = \mathrm{span}\{\vec{x}_1, \dots, \vec{x}_k\}$ pro každé $k$. Vydělením normami vznikne ONB.
> > [!note]- Důkaz
> > V $k$-tém kroku od $\vec{x}_k$ odečítáme jeho [[ortogonální projekce|ortogonální projekci]] do $\mathrm{span}\{\vec{y}_1, \dots, \vec{y}_{k-1}\}$ (věta 12.34, $\vec{y}_1, \dots, \vec{y}_{k-1}$ jsou už kolmé). Zbytek $\vec{y}_k$ je proto kolmý na všechny $\vec{y}_1, \dots, \vec{y}_{k-1}$, a z konstrukce $\vec{y}_k \in \mathrm{span}\{\vec{x}_1, \dots, \vec{x}_k\}$.
> > Podle [[ortogonální báze|důsledků 12.24]] stačí ukázat, že všechny $\vec{y}_k$ jsou nenulové. Kdyby $\vec{y}_k = \vec{0}$, byl by $\vec{x}_k$ kombinací $\vec{y}_1, \dots, \vec{y}_{k-1}$, tedy i $\vec{x}_1, \dots, \vec{x}_{k-1}$, což je spor s lineární nezávislostí báze $\mathcal{X}$.

^veta-gram-schmidt

> [!lidsky] Lidsky
> Vektory narovnáváš jeden po druhém. První necháš, jak je. Od druhého uřízneš kus, který míří ve směru prvního, a zbude kolmý kus. Od třetího uřízneš kusy ve směrech obou předchozích, a tak dál. Výsledek je kolmý a „pokrývá“ stejné podprostory jako původní báze.

> [!obrazek] Jeden krok Gramova–Schmidtova procesu
> ![[lag19-gram-schmidt.png]]
> *Modře $\vec{y}_1 = \vec{x}_1 = (3; 1)$, oranžově $\vec{x}_2 = (1; 2)$, zeleně jeho průmět $\frac{1}{2}\vec{y}_1$ na přímku $\vec{y}_1$. Červeně zbytek $\vec{y}_2 = \vec{x}_2 - \frac{1}{2}\vec{y}_1 = (-\frac{1}{2}; \frac{3}{2})$, kolmý na $\vec{y}_1$ (nakreslený i posunutý do počátku).*

> [!example] Příklad
> Zortogonalizuj bázi $\vec{x}_1 = (1; 1; 0)$, $\vec{x}_2 = (1; 0; 1)$, $\vec{x}_3 = (0; 1; 1)$ v $\mathbb{R}^3$:
> - $\vec{y}_1 = (1; 1; 0)$, $\Vert\vec{y}_1\Vert^2 = 2$,
> - $\vec{y}_2 = (1; 0; 1) - \frac{1}{2}(1; 1; 0) = \left(\frac{1}{2}; -\frac{1}{2}; 1\right)$, $\Vert\vec{y}_2\Vert^2 = \frac{3}{2}$,
> - $\vec{y}_3 = (0; 1; 1) - \frac{1}{2}(1; 1; 0) - \frac{1/2}{3/2}\left(\frac{1}{2}; -\frac{1}{2}; 1\right) = \left(-\frac{2}{3}; \frac{2}{3}; \frac{2}{3}\right)$.
>
> Kontrola: $\langle\vec{y}_1\vert\vec{y}_2\rangle = \langle\vec{y}_1\vert\vec{y}_3\rangle = \langle\vec{y}_2\vert\vec{y}_3\rangle = 0$.

> [!navic] Zlomky si můžeš ušetřit
> Násobek kolmého vektoru je zase kolmý, takže mezivýsledek smíš vynásobit nenulovým číslem: místo $(\frac{1}{2}; -\frac{1}{2}; 1)$ počítej s $(1; -1; 2)$. Dalším krokům to nevadí, protože ve vzorci je $\vec{y}_i$ v čitateli i jmenovateli. Gramova–Schmidtova ortogonalizace polynomů $1, x, x^2, \dots$ s integrálním součinem na $[-1, 1]$ dá [[Legendrovy polynomy]] (úloha 12.39\*).

> [!veta] Důsledek · důsledek 12.37
> Nechť ==$L$ je lineární prostor se skalárním součinem, $V \le L$, $\dim V < \infty$==. Pak **ortogonální projekce libovolného $\vec{x} \in L$ do $V$ existuje** a přiřazení $\vec{x} \mapsto \vec{v}$ je **lineární zobrazení** $L \to V$.
> > [!note]- Důkaz
> > Podle Grama–Schmidta má $V$ ortogonální bázi a projekce je dána vzorcem z věty 12.34. Každý koeficient $\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}$ je lineární v $\vec{x}$, tedy i celý součet.

^veta-linearita-projekce

> [!lidsky] Lidsky
> Do každého konečněrozměrného podprostoru jde promítat a promítání je lineární: stín součtu je součet stínů, stín dvojnásobku je dvojnásobek stínu. Promítání tedy má matici.

> [!pozor] Bez konečné dimenze projekce nemusí existovat
> Exponenciála v $C([0, 1])$ s integrálním součinem nemá ortogonální projekci do podprostoru všech polynomů: každou aproximaci zlepší polynom vyššího stupně, takže nejbližší polynom neexistuje (pozn. 12.38).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč je standardní skalární součin $\langle\vec{x}\vert\vec{y}\rangle$ totéž co $\vec{x}^{\mathsf{T}}\vec{y}$ a co z toho plyne pro lineární formy?
> $\vec{x}^{\mathsf{T}}$ je **řádek** $(x_1 \cdots x_n)$ a řádek krát sloupec $\vec{y}$ je $x_1y_1 + \dots + x_ny_n$. Řádek je matice lineární formy $\mathbb{R}^n \to \mathbb{R}$, takže **každá forma je skalární součin s vektorem svých koeficientů**.

> [!karta|02]- Proč je množina řešení rovnice $a_1x_1 + \dots + a_nx_n = 0$ ortogonální doplněk vektoru $\vec{a}$?
> Levá strana je **$\langle\vec{a}\vert\vec{x}\rangle$** (standardní součin). Rovnice tedy říká $\vec{x} \perp \vec{a}$ a řešení jsou přesně $\{\vec{a}\}^\perp$.

> [!karta|03]- Proč může ortogonální posloupnost obsahovat nulový vektor, ale ortonormální ne?
> Definice kolmosti **nevylučuje** $\vec{0}$ ($\langle\vec{0}\vert\vec{y}\rangle = 0$ pro každé $\vec{y}$). Ortonormální posloupnost chce **$\Vert\vec{x}_i\Vert = 1$**, a to nulový vektor nesplní.

> [!karta|04]- Dokaž Pythagorovu větu v prostoru se skalárním součinem.
> $\Vert\vec{x} + \vec{y}\Vert^2 = \langle\vec{x} + \vec{y}\vert\vec{x} + \vec{y}\rangle = \Vert\vec{x}\Vert^2 + 2\langle\vec{x}\vert\vec{y}\rangle + \Vert\vec{y}\Vert^2$ (**bilinearita**) a **$\langle\vec{x}\vert\vec{y}\rangle = 0$**.

> [!karta|05]- Dokaž, že ortogonální posloupnost nenulových vektorů je lineárně nezávislá.
> Z $\sum_i\alpha_i\vec{x}_i = \vec{0}$ vynásob skalárně $\vec{x}_j$: **$0 = \sum_i\alpha_i\langle\vec{x}_j\vert\vec{x}_i\rangle = \alpha_j\Vert\vec{x}_j\Vert^2$**. Protože $\vec{x}_j \ne \vec{0}$, je $\Vert\vec{x}_j\Vert^2 > 0$ a $\alpha_j = 0$.

> [!karta|06]- Proč je $n$ kolmých nenulových vektorů v prostoru dimenze $n$ automaticky báze?
> Jsou **lineárně nezávislé** (věta 12.23) a $n$ LN vektorů v prostoru dimenze $n$ je **báze** (věta o bázi z $n$ vektorů). Generování ověřovat nemusíš.

> [!karta|07]- Dokaž, že v ortonormální bázi $\mathcal{X}$ platí $\langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{X}})^{\mathsf{T}}[\vec{y}]^{\mathcal{X}}$.
> $\vec{x} = \sum\alpha_i\vec{x}_i$, $\vec{y} = \sum\beta_j\vec{x}_j$, bilinearita: $\langle\vec{x}\vert\vec{y}\rangle = \sum_{i,j}\alpha_i\beta_j\langle\vec{x}_i\vert\vec{x}_j\rangle$ a **$\langle\vec{x}_i\vert\vec{x}_j\rangle = \delta_{ij}$**, zbude $\alpha_1\beta_1 + \dots + \alpha_n\beta_n$.

> [!karta|08]- Odvoď vzorec $\alpha_i = \frac{\langle\vec{x}_i\vert\vec{v}\rangle}{\Vert\vec{x}_i\Vert^2}$ pro souřadnice v ortogonální bázi.
> $\vec{v} = \sum_k\alpha_k\vec{x}_k$, skalárně vynásob **$\vec{x}_i$**: všechny členy s $k \ne i$ zmizí (kolmost), zbude $\langle\vec{x}_i\vert\vec{v}\rangle = \alpha_i\Vert\vec{x}_i\Vert^2$. Vyděl.

> [!karta|09]- Dokaž, že ortogonální doplněk $M^\perp$ libovolné množiny $M$ je lineární podprostor.
> **$\vec{0} \in M^\perp$**. Pro $\vec{y}, \vec{z} \in M^\perp$ a $\vec{x} \in M$: $\langle\alpha\vec{y} + \vec{z}\vert\vec{x}\rangle = \alpha\langle\vec{y}\vert\vec{x}\rangle + \langle\vec{z}\vert\vec{x}\rangle = 0$ (**linearita**), tedy $\alpha\vec{y} + \vec{z} \in M^\perp$.

> [!karta|10]- Dokaž, že ortogonální projekce $\vec{v}$ je nejbližší bod podprostoru $V$ k $\vec{x}$.
> Pro $\vec{u} \in V$, $\vec{u} \ne \vec{v}$: $\vec{x} - \vec{v} \in V^\perp$ a $\vec{v} - \vec{u} \in V$ jsou kolmé, **Pythagoras**: $\Vert\vec{x} - \vec{u}\Vert^2 = \Vert\vec{x} - \vec{v}\Vert^2 + \Vert\vec{v} - \vec{u}\Vert^2 > \Vert\vec{x} - \vec{v}\Vert^2$.

> [!karta|11]- Proč je ortogonální projekce určena jednoznačně?
> Kdyby $\vec{v}$ a $\vec{v}'$ byly dvě různé projekce, podle věty 12.33 by **$\Vert\vec{x} - \vec{v}'\Vert > \Vert\vec{x} - \vec{v}\Vert$ a zároveň $\Vert\vec{x} - \vec{v}\Vert > \Vert\vec{x} - \vec{v}'\Vert$**, spor.

> [!karta|12]- Proč ve vzorci $\vec{v} = \sum_i\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$ stačí ověřit kolmost $\vec{x} - \vec{v}$ jen na bázové vektory?
> Každý vektor $V$ je **kombinace $\vec{x}_1, \dots, \vec{x}_k$** a skalární součin je **lineární**: je-li $\langle\vec{x}_i\vert\vec{x} - \vec{v}\rangle = 0$ pro všechna $i$, je $\langle\sum\beta_i\vec{x}_i\vert\vec{x} - \vec{v}\rangle = 0$.

> [!karta|13]- Proč vzorec pro projekci $\sum_i\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$ nefunguje s neortogonální bází?
> V důkazu se ze součtu $\sum_j\frac{\langle\vec{x}_j\vert\vec{x}\rangle}{\Vert\vec{x}_j\Vert^2}\langle\vec{x}_i\vert\vec{x}_j\rangle$ ztratí členy $j \ne i$ jen díky **$\langle\vec{x}_i\vert\vec{x}_j\rangle = 0$**. Protipříklad: báze $((1; 0), (1; 1))$, $\vec{x} = (0; 1)$ dá $(\frac{1}{2}; \frac{1}{2}) \ne \vec{x}$.

> [!karta|14]- Jak probíhá $k$-tý krok Gramova–Schmidtova procesu a proč $\vec{y}_k \ne \vec{0}$?
> **$\vec{y}_k = \vec{x}_k - $ projekce $\vec{x}_k$ do $\mathrm{span}\{\vec{y}_1, \dots, \vec{y}_{k-1}\}$**, zbytek je kolmý na předchozí. Kdyby $\vec{y}_k = \vec{0}$, byl by $\vec{x}_k \in \mathrm{span}\{\vec{x}_1, \dots, \vec{x}_{k-1}\}$, spor s **LN báze**.

> [!karta|15]- Proč ortogonální projekce do konečněrozměrného podprostoru vždy existuje a je lineární?
> **Gram–Schmidt** dá podprostoru $V$ ortogonální bázi a projekce je pak $\sum_i\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$; každý koeficient je **lineární v $\vec{x}$**. Bez $\dim V < \infty$ existovat nemusí (exponenciála a všechny polynomy).

### Příklady na procvičení

> [!priklad|16]- Najdi souřadnice $\vec{v} = (9; 0; 9)$ v ortogonální bázi $((1; 2; 2), (2; 1; -2), (2; -2; 1))$.
> $\Vert\vec{x}_i\Vert^2 = 9$. $\alpha_1 = \frac{27}{9} = 3$, $\alpha_2 = \frac{0}{9} = 0$, $\alpha_3 = \frac{27}{9} = 3$. **$[\vec{v}] = (3; 0; 3)$**, kontrola $3(1; 2; 2) + 3(2; -2; 1) = (9; 0; 9)$.

> [!priklad|17]- Najdi ortogonální doplněk $V = \mathrm{span}\{(1; 0; 1), (0; 1; 1)\}$ v $\mathbb{R}^3$.
> $\vec{y} \perp V$ ⟺ kolmý na oba generátory: $y_1 + y_3 = 0$, $y_2 + y_3 = 0$. **$V^\perp = \mathrm{span}\{(1; 1; -1)\}$**.

> [!priklad|18]- Spočti ortogonální projekci $\vec{x} = (2; 0; 1)$ na přímku $\mathrm{span}\{(1; 1; 1)\}$ a vzdálenost $\vec{x}$ od ní.
> $\frac{\langle(1; 1; 1)\vert\vec{x}\rangle}{3} = \frac{3}{3} = 1$, **$\vec{v} = (1; 1; 1)$**. $\vec{x} - \vec{v} = (1; -1; 0)$ je kolmý na $(1; 1; 1)$, vzdálenost **$\sqrt{2}$**.

> [!priklad|19]- Zortogonalizuj Gramovým–Schmidtovým procesem posloupnost $((1; 1), (0; 1))$ v $\mathbb{R}^2$ a udělej z ní ONB.
> $\vec{y}_1 = (1; 1)$, $\vec{y}_2 = (0; 1) - \frac{1}{2}(1; 1) = (-\frac{1}{2}; \frac{1}{2})$. ONB: **$\left(\frac{1}{\sqrt{2}}(1; 1), \frac{1}{\sqrt{2}}(-1; 1)\right)$**.

> [!priklad|20]- Zortogonalizuj $(1, x)$ v $C([0, 1])$ s integrálním skalárním součinem.
> $\vec{y}_1 = 1$, $\langle 1\vert x\rangle = \int_0^1 x = \frac{1}{2}$, $\Vert 1\Vert^2 = 1$. **$\vec{y}_2 = x - \frac{1}{2}$**; kontrola $\int_0^1 (x - \frac{1}{2})\,\mathrm{d}x = 0$.

> [!priklad|21]- Je $((1; 2; 3), (3; 0; -1), (1; -5; 3))$ ortogonální báze $\mathbb{R}^3$?
> Dvojice: $3 + 0 - 3 = 0$, $1 - 10 + 9 = 0$, $3 + 0 - 3 = 0$; vektory jsou nenulové a jsou tři. **Je** (normy $\sqrt{14}$, $\sqrt{10}$, $\sqrt{35}$, ortonormální není).

> [!priklad|22]- Najdi funkci $a + b\cos x + c\sin x + d\cos 2x$ s hodnotami $4, 0, 0, 0$ v bodech $0, \frac{\pi}{2}, \pi, \frac{3\pi}{2}$.
> V OGB $\vec{x}_1 = (1; 1; 1; 1)$, $\vec{x}_2 = (1; 0; -1; 0)$, $\vec{x}_3 = (0; 1; 0; -1)$, $\vec{x}_4 = (1; -1; 1; -1)$: $a = \frac{4}{4} = 1$, $b = \frac{4}{2} = 2$, $c = 0$, $d = \frac{4}{4} = 1$. **$f(x) = 1 + 2\cos x + \cos 2x$**.

---
← [[LAG 18 – Skalární součin a norma|27. 11. 2026 Skalární součin a norma]] · [[LAG 20 – Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců|4. 12. 2026 Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců]] →

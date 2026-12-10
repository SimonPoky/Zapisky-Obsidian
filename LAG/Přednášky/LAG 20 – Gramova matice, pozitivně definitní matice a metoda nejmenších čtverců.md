---
predmet: LAG
prednaska: 20
datum: 2026-12-04
zdroj: "notes.pdf, kap. 12.4–12.5, pozn. 12.40–12.59"
tags: [prednaska, LAG]
---

# LAG 20 – Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců

*Přednáška 20 · čtvrtek 4. 12. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, kap. 12.4–12.5 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `skalární součin jako xᵀGy` `symetrická matice` `pozitivně definitní matice` `A = TᵀT` `spektrální kritérium` `Sylvesterovo kritérium` `Gramova matice` `projekce přes Gramovu matici` `LN ⟺ Gramova matice regulární` `P = A(AᵀA)⁻¹Aᵀ` `metoda nejmenších čtverců` `normální rovnice AᵀAx = Aᵀb`

Minule jsme promítali do podprostoru, ale jen když jsme měli jeho ortogonální bázi. Dnes se ukáže, že každý skalární součin na $\mathbb{R}^n$ je tvaru $\vec{x}^{\mathsf{T}}G\vec{y}$ se symetrickou pozitivně definitní maticí $G$, a naučíme se takové matice poznat. Matice skalárních součinů (Gramova matice) pak dovolí promítat i do podprostoru zadaného libovolnými generátory. Hlavní aplikace je metoda nejmenších čtverců: soustava s víc rovnicemi než neznámými, která přesné řešení nemá, dostane „nejlepší přibližné“ řešení z rovnice $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| symetrická matice ♥ | $A = A^{\mathsf{T}}$, tj. $a_{ij} = a_{ji}$ | $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ |
| pozitivně definitní matice ♥ | symetrická a $\vec{x}^{\mathsf{T}}A\vec{x} > 0$ pro $\vec{x} \ne \vec{0}$ | $2x_1^2 + 2x_1x_2 + 2x_2^2 > 0$ |
| věta o maticovém tvaru skalárního součinu | skalární součiny na $\mathbb{R}^n$ = přesně $\vec{x}^{\mathsf{T}}A\vec{y}$ s PD maticí $A$ | standardní: $A = E$ |
| věta o rozkladu PD matice | $A$ je PD $\Leftrightarrow$ $A = T^{\mathsf{T}}T$ pro regulární $T$ | $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}^{\mathsf{T}}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ |
| spektrální kritérium | symetrická $A$ je PD $\Leftrightarrow$ všechna vlastní čísla $> 0$ | $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: $1$, $3$ |
| Sylvesterovo kritérium | symetrická $A$ je PD $\Leftrightarrow$ všechny hlavní subdeterminanty $> 0$ | $2 > 0$, $\det = 3 > 0$ |
| Gramova matice | $G_{ij} = \langle\vec{x}_i\vert\vec{x}_j\rangle$; v $\mathbb{R}^n$ se std. součinem $G = A^{\mathsf{T}}A$ | $((1; 0; 1), (1; 1; 0))$: $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ |
| projekce přes Gramovu matici | $\vec{v} = \sum\alpha_j\vec{v}_j$ je projekce $\Leftrightarrow$ $G\vec{\alpha} = (\langle\vec{v}_i\vert\vec{x}\rangle)_i$ | funguje i s neortogonálními generátory |
| Gramova matice a LN | posloupnost je LN $\Leftrightarrow$ její Gramova matice je regulární | $\det G = 0$ $\Rightarrow$ LZ |
| matice ortogonální projekce | $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$, sloupce $A$ = báze $V$ | na přímku $\vec{a}$: $\frac{\vec{a}\vec{a}^{\mathsf{T}}}{\vec{a}^{\mathsf{T}}\vec{a}}$ |
| přibližné řešení metodou nejmenších čtverců | $\vec{x}$ minimalizuje $\Vert A\vec{x} - \vec{b}\Vert$ | soustava 3 rovnic o 2 neznámých |
| normální rovnice | $\vec{x}$ je přibližné řešení $\Leftrightarrow$ $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$ | $\vec{x} = (1; \frac{8}{3})$ |

## §1 Jak může vypadat skalární součin na $\mathbb{R}^n$

Na $\mathbb{R}^n$ zatím známe [[standardní skalární součin]] $\vec{x}^{\mathsf{T}}\vec{y}$ a [[vážený skalární součin|vážený]] součin. [[skalární součin|Skalární součin]] je ale definovaný axiomy, takže se nabízí otázka, jak vypadají všechny. Postup je stejný jako u lineárních zobrazení: stačí znát hodnoty na vektorech [[kanonická báze|kanonické báze]]. Označme $g_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle$. Pro $\vec{x} = x_1\vec{e}_1 + \dots + x_n\vec{e}_n$ a $\vec{y} = y_1\vec{e}_1 + \dots + y_n\vec{e}_n$ dá [[bilinearita skalárního součinu|bilinearita]]

$$
\langle\vec{x}\vert\vec{y}\rangle = \sum_{i,j=1}^{n}x_iy_j\langle\vec{e}_i\vert\vec{e}_j\rangle = \sum_{i,j=1}^{n}x_iy_jg_{ij} = \vec{x}^{\mathsf{T}}G\vec{y}, \qquad G = (g_{ij})_{i,j=1}^{n}.
$$

Skalární součin je tedy jednoznačně určen $n^2$ čísly $g_{ij}$, stejně jako je lineární zobrazení určeno obrazy bázových vektorů.

> [!example] Příklad · př. 12.40
> $\langle\vec{x}\vert\vec{y}\rangle = 4x_1y_1 - 2x_1y_2 - 2x_2y_1 + 2x_2y_2$ je $\vec{x}^{\mathsf{T}}G\vec{y}$ s $G = \begin{pmatrix} 4 & -2 \\ -2 & 2 \end{pmatrix}$: koeficient u $x_iy_j$ patří na místo $(i, j)$. Bilinearita a symetrie jsou vidět hned. Kladnost $\langle\vec{x}\vert\vec{x}\rangle$ ukáže doplnění na čtverec (Lagrangeova metoda):
> $$
> \langle\vec{x}\vert\vec{x}\rangle = 4x_1^2 - 4x_1x_2 + 2x_2^2 = (2x_1 - x_2)^2 + x_2^2,
> $$
> a pro $\vec{x} \ne \vec{0}$ je aspoň jedno z čísel $2x_1 - x_2$, $x_2$ nenulové, takže výraz je kladný.

A naopak: určuje každá matice $G$ skalární součin předpisem $(\vec{x}, \vec{y}) \mapsto \vec{x}^{\mathsf{T}}G\vec{y}$? Bilinearita platí vždy (násobení matic je lineární v obou činitelích), další dva axiomy ale automaticky nejsou. K jejich popisu slouží dvě definice.

> [!definice] Definice · def. 12.41 ♥
> Matice $A \in \mathbb{R}^{n \times n}$ se nazývá **symetrická**, jestliže $A = A^{\mathsf{T}}$, tedy $a_{ij} = a_{ji}$ pro každé $i, j = 1, \dots, n$.

^def-symetricka-matice

> [!lidsky] Lidsky
> Symetrická matice je souměrná podle hlavní diagonály: [[transponovaná matice|transpozice]] ji nezmění. Přesně takové matice dávají součiny, u kterých nezáleží na pořadí argumentů.

> [!example] Příklad
> $\begin{pmatrix} 1 & 2 & 3 \\ 2 & 5 & 0 \\ 3 & 0 & 4 \end{pmatrix}$ je symetrická, každá [[diagonální matice]] také. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$ symetrická není: $a_{12} = 1 \ne -1 = a_{21}$.

> [!definice] Definice · def. 12.42 ♥
> Symetrická matice $A \in \mathbb{R}^{n \times n}$ se nazývá **pozitivně definitní**, jestliže pro každé $\vec{x} \in \mathbb{R}^n$, $\vec{x} \ne \vec{0}$ platí $\vec{x}^{\mathsf{T}}A\vec{x} > 0$.

^def-pozitivne-definitni-matice

> [!lidsky] Lidsky
> Číslo $\vec{x}^{\mathsf{T}}A\vec{x}$ je „délka na druhou“ vektoru $\vec{x}$ měřená součinem $\vec{x}^{\mathsf{T}}A\vec{y}$. Pozitivně definitní matice je taková, u které vyjde každý nenulový vektor s kladnou délkou. Graf funkce $\vec{x} \mapsto \vec{x}^{\mathsf{T}}A\vec{x}$ je „miska“ s jediným minimem v počátku.

> [!example] Příklad
> $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: $\vec{x}^{\mathsf{T}}A\vec{x} = 2x_1^2 + 2x_1x_2 + 2x_2^2 = x_1^2 + x_2^2 + (x_1 + x_2)^2 > 0$ pro $\vec{x} \ne \vec{0}$, je **pozitivně definitní**.
> $B = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ má kladnou diagonálu, ale pro $\vec{x} = (1; -1)$ je $\vec{x}^{\mathsf{T}}B\vec{x} = 1 - 4 + 1 = -2 < 0$, pozitivně definitní **není**.

> [!obrazek] Pozitivně definitní a indefinitní kvadratická forma
> ![[lag20-kvadraticke-formy.png]]
> *Vlevo modré vrstevnice $\vec{x}^{\mathsf{T}}A\vec{x} = 1, 2, 4, 6$ pro pozitivně definitní $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ jsou elipsy kolem počátku. Vpravo $B = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$: modře kladné hodnoty, červeně záporné, šedě přímky s hodnotou $0$ (sedlo). Oranžový bod $(1; -1)$ dává vlevo $2$, vpravo $-2$.*

> [!veta] Věta · věta 12.43
> ==Pro každou pozitivně definitní matici $A \in \mathbb{R}^{n \times n}$== definuje předpis **$\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}A\vec{y}$ skalární součin na $\mathbb{R}^n$**. Naopak **pro libovolný skalární součin na $\mathbb{R}^n$ existuje pozitivně definitní matice $A$** (totiž $a_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle$) taková, že $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}A\vec{y}$.
> > [!note]- Důkaz
> > **Linearita** ve druhém argumentu: $\vec{x}^{\mathsf{T}}A(\alpha\vec{y} + \vec{z}) = \alpha\vec{x}^{\mathsf{T}}A\vec{y} + \vec{x}^{\mathsf{T}}A\vec{z}$; v prvním stejně.
> > **Symetrie** $\Leftrightarrow$ $A = A^{\mathsf{T}}$. Je-li $A$ symetrická, pak protože matice $1 \times 1$ je rovna své transpozici,
> > $$
> > \langle\vec{y}\vert\vec{x}\rangle = \vec{y}^{\mathsf{T}}A\vec{x} = (\vec{y}^{\mathsf{T}}A\vec{x})^{\mathsf{T}} = \vec{x}^{\mathsf{T}}A^{\mathsf{T}}\vec{y} = \vec{x}^{\mathsf{T}}A\vec{y} = \langle\vec{x}\vert\vec{y}\rangle.
> > $$
> > Naopak ze symetrie součinu plyne $a_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle = \langle\vec{e}_j\vert\vec{e}_i\rangle = a_{ji}$.
> > **Pozitivní definitnost** součinu ($\langle\vec{x}\vert\vec{x}\rangle > 0$ pro $\vec{x} \ne \vec{0}$) je doslova pozitivní definitnost matice.
> > Že má každý skalární součin tvar $\vec{x}^{\mathsf{T}}A\vec{y}$ s $a_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle$, ukázal výpočet na začátku sekce.

^veta-maticovy-tvar-skalarniho-soucinu

> [!lidsky] Lidsky
> Skalární součiny na $\mathbb{R}^n$ a pozitivně definitní matice jsou jedno a totéž. Chceš-li vymyslet nový skalární součin, vezmi pozitivně definitní matici; dostaneš-li nějaký součin, jeho matici vyplníš součiny bázových vektorů $\langle\vec{e}_i\vert\vec{e}_j\rangle$.

> [!example] Příklad
> Standardní součin má matici $E$, vážený součin $w_1x_1y_1 + \dots + w_nx_ny_n$ matici $\operatorname{diag}(w_1, \dots, w_n)$. Součin $2x_1y_1 + x_1y_2 + x_2y_1 + x_2y_2$ má matici $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, která je pozitivně definitní: $2x_1^2 + 2x_1x_2 + x_2^2 = x_1^2 + (x_1 + x_2)^2$.

## §2 Charakterizace pozitivně definitních matic

Z minula víme, že v [[ortonormální báze|ortonormální bázi]] je každý skalární součin „standardní“ ([[věta o skalárním součinu v ortonormální bázi|tvrzení 12.25]]) a že ortonormální báze vždy existuje ([[Gramův–Schmidtův ortogonalizační proces|Gram–Schmidt]]). Každý nestandardní součin je tedy jen standardní součin počítaný v jiných souřadnicích.

> [!example] Příklad · př. 12.44
> Pro součin s maticí $G = \begin{pmatrix} 4 & -2 \\ -2 & 2 \end{pmatrix}$ z §1 najdeme ONB Gramovým–Schmidtovým procesem: $\vec{x}_1 = \vec{e}_1$, $\Vert\vec{x}_1\Vert^2 = 4$, $\vec{x}_2 = \vec{e}_2 - \frac{\langle\vec{x}_1\vert\vec{e}_2\rangle}{\Vert\vec{x}_1\Vert^2}\vec{x}_1 = (0; 1) - \frac{-2}{4}(1; 0) = (\frac{1}{2}; 1)$, $\Vert\vec{x}_2\Vert^2 = 1$. Po normování $\mathcal{Y} = ((\frac{1}{2}; 0), (\frac{1}{2}; 1))$ a $[\vec{x}]^{\mathcal{Y}} = (2x_1 - x_2; x_2)$. Opravdu
> $$
> ([\vec{x}]^{\mathcal{Y}})^{\mathsf{T}}[\vec{y}]^{\mathcal{Y}} = (2x_1 - x_2)(2y_1 - y_2) + x_2y_2 = 4x_1y_1 - 2x_1y_2 - 2x_2y_1 + 2x_2y_2.
> $$
> Maticově: $T = [\mathrm{id}]^{\mathcal{E} \to \mathcal{Y}} = \begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix}$, $[\vec{x}]^{\mathcal{Y}} = T\vec{x}$ a $G = T^{\mathsf{T}}T = \begin{pmatrix} 2 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 4 & -2 \\ -2 & 2 \end{pmatrix}$.

> [!veta] Věta · věta 12.45
> ==Matice $A \in \mathbb{R}^{n \times n}$== je **pozitivně definitní, právě když existuje [[regulární matice|regulární]] matice $T \in \mathbb{R}^{n \times n}$ taková, že $A = T^{\mathsf{T}}T$.**
> > [!note]- Důkaz
> > $(\Leftarrow)$ $A^{\mathsf{T}} = (T^{\mathsf{T}}T)^{\mathsf{T}} = T^{\mathsf{T}}T = A$, tedy $A$ je symetrická. Pro $\vec{x} \ne \vec{0}$ je díky regularitě $T\vec{x} \ne \vec{0}$, a tedy
> > $$
> > \vec{x}^{\mathsf{T}}A\vec{x} = \vec{x}^{\mathsf{T}}T^{\mathsf{T}}T\vec{x} = (T\vec{x})^{\mathsf{T}}(T\vec{x}) = \Vert T\vec{x}\Vert^2 > 0.
> > $$
> > $(\Rightarrow)$ Podle věty 12.43 je $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}A\vec{y}$ skalární součin; podle Grama–Schmidta (věta 12.36) má ortonormální bázi $\mathcal{X}$. Pro regulární $T = [\mathrm{id}]^{\mathcal{E} \to \mathcal{X}}$ ([[matice přechodu]]) a tvrzení 12.25:
> > $$
> > \vec{x}^{\mathsf{T}}A\vec{y} = \langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{X}})^{\mathsf{T}}[\vec{y}]^{\mathcal{X}} = (T\vec{x})^{\mathsf{T}}(T\vec{y}) = \vec{x}^{\mathsf{T}}T^{\mathsf{T}}T\vec{y}
> > $$
> > pro všechna $\vec{x}, \vec{y}$, tedy $A = T^{\mathsf{T}}T$ (dosaď $\vec{e}_i$, $\vec{e}_j$).

^veta-rozklad-pd

> [!lidsky] Lidsky
> Pozitivně definitní matice jsou přesně „čtverce“ $T^{\mathsf{T}}T$ regulárních matic, obdoba toho, že kladná čísla jsou čtverce nenulových čísel. Součin $\vec{x}^{\mathsf{T}}A\vec{y}$ je pak standardní součin vektorů $T\vec{x}$ a $T\vec{y}$.

> [!example] Příklad
> $T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ dá $T^{\mathsf{T}}T = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ a $\vec{x}^{\mathsf{T}}T^{\mathsf{T}}T\vec{x} = (x_1 + x_2)^2 + x_2^2 > 0$. Se singulární $T = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ vyjde $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$, která pozitivně definitní není: $(1; -1)$ dá $0$.

Další dvě charakterizace uvádějí poznámky bez důkazu; jsou to praktické testy, které se dají spočítat.

> [!veta] Věta (spektrální kritérium) · věta 12.46
> ==Symetrická matice $A \in \mathbb{R}^{n \times n}$== je **pozitivně definitní, právě když má všechna [[vlastní číslo|vlastní čísla]] kladná.**
> > [!note]- Důkaz snadného směru $(\Rightarrow)$
> > Je-li $A\vec{x} = \lambda\vec{x}$, $\vec{x} \ne \vec{0}$, pak $0 < \vec{x}^{\mathsf{T}}A\vec{x} = \lambda\vec{x}^{\mathsf{T}}\vec{x} = \lambda\Vert\vec{x}\Vert^2$, a protože $\Vert\vec{x}\Vert^2 > 0$, je $\lambda > 0$. Opačný směr potřebuje ortonormální bázi z vlastních vektorů symetrické matice (kap. 13, cvičení 13.12).

^veta-spektralni-kriterium

> [!lidsky] Lidsky
> Symetrická matice natahuje nebo zkracuje své vlastní směry. Pozitivně definitní je, když žádný z nich nepřevrací ani nevynuluje. Srovnej s [[pozitivně semidefinitní matice|pozitivně semidefinitní maticí]], kde stačí vlastní čísla $\ge 0$.

> [!example] Příklad
> $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ má vlastní čísla $1$ a $3$, je pozitivně definitní. $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ má $3$ a $-1$, není. Matice $G = \begin{pmatrix} 4 & -2 \\ -2 & 2 \end{pmatrix}$ z §1 má $3 \pm \sqrt{5}$, obě kladná (cvičení 12.49).

> [!definice] Hlavní subdeterminant · věta 12.47
> Pro $A \in \mathbb{R}^{n \times n}$ a $k = 1, \dots, n$ je **hlavní subdeterminant** řádu $k$ číslo $\Delta_k = \det(a_{ij})_{i,j=1}^{k}$, [[determinant]] podmatice, která vznikne z $A$ ponecháním prvních $k$ řádků a prvních $k$ sloupců.

^def-hlavni-subdeterminant

> [!lidsky] Lidsky
> Determinanty čtverců v levém horním rohu: $1 \times 1$, $2 \times 2$, …, až celá matice. Matice $n \times n$ jich má $n$ a poslední je $\det A$.

> [!example] Příklad
> Pro $\begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{pmatrix}$ je $\Delta_1 = 2$, $\Delta_2 = \det\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix} = 3$ a $\Delta_3 = 4$. Nepříklad: determinant „prostřední“ podmatice z řádků a sloupců $2, 3$ hlavní subdeterminant není.

> [!veta] Věta (Sylvesterovo kritérium) · věta 12.47
> ==Symetrická matice $A \in \mathbb{R}^{n \times n}$== je **pozitivně definitní, právě když má všechny hlavní subdeterminanty kladné**: $\Delta_1 > 0, \Delta_2 > 0, \dots, \Delta_n > 0$.

^veta-sylvester

> [!lidsky] Lidsky
> Nejrychlejší ruční test: spočítej determinanty rostoucích čtverců z levého horního rohu a podívej se, jestli jsou všechny kladné. Stačí jeden nekladný a matice pozitivně definitní není.

> [!obrazek] Hlavní subdeterminanty
> ![[lag20-sylvester.png]]
> *Modrý čtverec $1 \times 1$ dá $\Delta_1$, oranžový $2 \times 2$ dá $\Delta_2$, zelený (celá matice) dá $\Delta_3 = \det A$. Všechny tři jsou kladné, matice je pozitivně definitní.*

> [!example] Příklad
> $\begin{pmatrix} 1 & a \\ a & 4 \end{pmatrix}$: $\Delta_1 = 1 > 0$, $\Delta_2 = 4 - a^2$, takže matice je pozitivně definitní právě pro $\vert a\vert < 2$. Kontrola spektrálním kritériem pro matici $\begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{pmatrix}$: vlastní čísla $2$, $2 \pm \sqrt{2}$, všechna kladná.

> [!pozor] Kladná diagonála ani kladný determinant nestačí
> $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ má kladnou diagonálu, ale $\Delta_2 = -3$. $-E_2$ má $\det = 1 > 0$, ale $\Delta_1 = -1$. Sylvester chce **všechny** hlavní subdeterminanty. Kritéria navíc platí jen pro **symetrické** matice: nesymetrickou matici nejdřív nepouštěj do testu, pozitivně definitní z definice být nemůže.

> [!navic] Pozitivně definitní matice je regulární · cvičení 12.48
> Čtyři důkazy: **z definice** (kdyby $A\vec{x} = \vec{0}$ pro $\vec{x} \ne \vec{0}$, bylo by $\vec{x}^{\mathsf{T}}A\vec{x} = 0$); **z rozkladu** $\det A = \det(T^{\mathsf{T}}T) = (\det T)^2 > 0$; **spektrálně** ($0$ není vlastní číslo, viz [[věta o nulovém vlastním čísle]]); **Sylvesterem** ($\det A = \Delta_n > 0$).

## §3 Gramova matice

Matice skalárních součinů se hodí nejen pro vektory kanonické báze, ale pro libovolnou posloupnost vektorů. Proto má vlastní jméno.

> [!definice] Definice · def. 12.50
> Buď $L$ lineární prostor se skalárním součinem nad $\mathbb{R}$ a $(\vec{x}_1, \dots, \vec{x}_k)$ posloupnost vektorů v $L$. **Gramova matice** této posloupnosti je $G \in \mathbb{R}^{k \times k}$, $G_{ij} = \langle\vec{x}_i\vert\vec{x}_j\rangle$.

^def-gramova-matice

> [!lidsky] Lidsky
> Tabulka skalárních součinů „každý s každým“: na diagonále čtverce délek, mimo ni součiny dvojic. Díky symetrii skalárního součinu je vždy [[symetrická matice|symetrická]]. Matice skalárního součinu z §1 je Gramova matice kanonické báze.

> [!example] Příklad
> $\vec{v}_1 = (1; 0; 1)$, $\vec{v}_2 = (1; 1; 0)$ se standardním součinem: $\langle\vec{v}_1\vert\vec{v}_1\rangle = 2$, $\langle\vec{v}_1\vert\vec{v}_2\rangle = 1$, $\langle\vec{v}_2\vert\vec{v}_2\rangle = 2$, tedy $G = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. [[ortogonální posloupnost|Ortogonální posloupnost]] $(1; 1; 0)$, $(1; -1; 0)$ má Gramovu matici $\operatorname{diag}(2, 2)$, ortonormální posloupnost jednotkovou matici.

> [!veta] Poznámka · pozn. 12.51
> Uvažujme ==$\mathbb{R}^n$ se standardním skalárním součinem a matici $A = (\vec{x}_1 \cdots \vec{x}_k)$ se sloupci $\vec{x}_1, \dots, \vec{x}_k \in \mathbb{R}^n$==. Pak Gramova matice posloupnosti $(\vec{x}_1, \dots, \vec{x}_k)$ je **$G = A^{\mathsf{T}}A$**. Pro nestandardní součin $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}B\vec{y}$ je **$G = A^{\mathsf{T}}BA$**.
> > [!note]- Důkaz
> > Prvek $(i, j)$ součinu $A^{\mathsf{T}}A$ je $i$-tý řádek $A^{\mathsf{T}}$ (tj. $\vec{x}_i^{\mathsf{T}}$) krát $j$-tý sloupec $A$ (tj. $\vec{x}_j$), tedy $\vec{x}_i^{\mathsf{T}}\vec{x}_j = \langle\vec{x}_i\vert\vec{x}_j\rangle$. Stejně $(A^{\mathsf{T}}BA)_{ij} = \vec{x}_i^{\mathsf{T}}B\vec{x}_j$.

^veta-gram-ata

> [!lidsky] Lidsky
> Gramovu matici v $\mathbb{R}^n$ nemusíš počítat po prvcích: dej vektory do sloupců a vynásob $A^{\mathsf{T}}A$. Výsledek je čtvercový $k \times k$, i když $A$ je obdélníková $n \times k$.

> [!obrazek] Gramova matice jako tabulka skalárních součinů
> ![[lag20-gramova-matice.png]]
> *Modře diagonála (čtverce norem $\Vert\vec{v}_i\Vert^2$), oranžově součiny různých vektorů, které jsou podle diagonály souměrné. Determinant $3 \ne 0$ znamená, že $\vec{v}_1, \vec{v}_2$ jsou lineárně nezávislé (§4).*

> [!example] Příklad · př. 12.52
> Obrácený pohled na př. 12.44: v $\mathbb{R}^2$ se standardním součinem vezmi neortogonální bázi $\mathcal{Z} = ((2; 0), (-1; 1))$ a $T = [\mathrm{id}]^{\mathcal{Z} \to \mathcal{E}} = \begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix}$. Dosazením $\vec{x} = T[\vec{x}]^{\mathcal{Z}}$ do $\vec{x}^{\mathsf{T}}\vec{y}$ vyjde $\langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{Z}})^{\mathsf{T}}G[\vec{y}]^{\mathcal{Z}}$, kde $G = T^{\mathsf{T}}T = \begin{pmatrix} 4 & -2 \\ -2 & 2 \end{pmatrix}$ je Gramova matice báze $\mathcal{Z}$. Skalární součin v souřadnicích libovolné báze se tedy počítá přes Gramovu matici té báze.

## §4 Ortogonální projekce pomocí Gramovy matice

[[vzorec pro ortogonální projekci|Vzorec pro projekci]] z minula (věta 12.34) vyžaduje [[ortogonální báze|ortogonální bázi]]. Co když je podprostor zadaný libovolnými generátory, $V = \operatorname{span}\{\vec{v}_1, \dots, \vec{v}_k\}$? Hledáme $\vec{v} = \alpha_1\vec{v}_1 + \dots + \alpha_k\vec{v}_k$ s $\vec{x} - \vec{v} \in V^\perp$ ([[ortogonální projekce]]). Kolmost na celé $V$ stačí ověřit na generátorech, takže pro každé $i = 1, \dots, k$:

$$
0 = \Big\langle\vec{v}_i\,\Big\vert\,\vec{x} - \sum_{j=1}^{k}\alpha_j\vec{v}_j\Big\rangle = \langle\vec{v}_i\vert\vec{x}\rangle - \sum_{j=1}^{k}\alpha_j\langle\vec{v}_i\vert\vec{v}_j\rangle, \qquad\text{tj.}\qquad \sum_{j=1}^{k}\langle\vec{v}_i\vert\vec{v}_j\rangle\alpha_j = \langle\vec{v}_i\vert\vec{x}\rangle.
$$

To je soustava $k$ rovnic pro $\alpha_1, \dots, \alpha_k$ a její matice je Gramova matice generátorů.

> [!veta] Věta · věta 12.53
> Buď ==$L$ lineární prostor nad $\mathbb{R}$ se skalárním součinem, $\vec{v}_1, \dots, \vec{v}_k \in L$, $V = \operatorname{span}\{\vec{v}_1, \dots, \vec{v}_k\}$ a $\vec{x} \in L$==. Pak $\vec{v} = \alpha_1\vec{v}_1 + \dots + \alpha_k\vec{v}_k$ je **ortogonální projekce $\vec{x}$ do $V$, právě když**
> $$
> \begin{pmatrix} \langle\vec{v}_1\vert\vec{v}_1\rangle & \cdots & \langle\vec{v}_1\vert\vec{v}_k\rangle \\ \vdots & \ddots & \vdots \\ \langle\vec{v}_k\vert\vec{v}_1\rangle & \cdots & \langle\vec{v}_k\vert\vec{v}_k\rangle \end{pmatrix}\begin{pmatrix} \alpha_1 \\ \vdots \\ \alpha_k \end{pmatrix} = \begin{pmatrix} \langle\vec{v}_1\vert\vec{x}\rangle \\ \vdots \\ \langle\vec{v}_k\vert\vec{x}\rangle \end{pmatrix}.
> $$
> > [!note]- Důkaz
> > $\vec{v} \in V$ vždy. Podmínka $\vec{x} - \vec{v} \in V^\perp$ je ekvivalentní s $\langle\vec{v}_i\vert\vec{x} - \vec{v}\rangle = 0$ pro všechna $i$ (každý vektor $V$ je kombinací generátorů a skalární součin je lineární), a to je po roznásobení přesně $i$-tý řádek soustavy, viz výpočet nad větou.

^veta-projekce-gram

> [!lidsky] Lidsky
> Projekci do obalu libovolných generátorů spočítáš z jedné soustavy: matice je „kdo s kým jak moc“ mezi generátory, pravá strana „kolik má $\vec{x}$ společného s každým generátorem“. Pro ortogonální generátory je matice diagonální a vyjde starý vzorec $\alpha_i = \frac{\langle\vec{v}_i\vert\vec{x}\rangle}{\Vert\vec{v}_i\Vert^2}$.

> [!example] Příklad
> $\vec{x} = (1; 2; 3)$, $V = \operatorname{span}\{(1; 0; 1), (1; 1; 0)\}$ (generátory nejsou kolmé). $G = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, pravá strana $(\langle\vec{v}_1\vert\vec{x}\rangle; \langle\vec{v}_2\vert\vec{x}\rangle) = (4; 3)$. Ze $2\alpha_1 + \alpha_2 = 4$, $\alpha_1 + 2\alpha_2 = 3$ vyjde $\alpha = (\frac{5}{3}; \frac{2}{3})$ a
> $$
> \vec{v} = \frac{5}{3}(1; 0; 1) + \frac{2}{3}(1; 1; 0) = \left(\frac{7}{3}; \frac{2}{3}; \frac{5}{3}\right), \qquad \vec{x} - \vec{v} = \left(-\frac{4}{3}; \frac{4}{3}; \frac{4}{3}\right).
> $$
> Kontrola: $\vec{x} - \vec{v}$ je kolmý na $(1; 0; 1)$ i $(1; 1; 0)$. Je to stejná rovina jako v LAG 19 (tam s ortogonální bází $(1; 1; 0)$, $(1; -1; 2)$) a projekce vyšla stejně.

> [!obrazek] Projekce do roviny zadané neortogonálními generátory
> ![[lag20-projekce-gram.png]]
> *Modře generátory $\vec{v}_1 = (1; 0; 1)$, $\vec{v}_2 = (1; 1; 0)$ a rovina $V$, oranžově $\vec{x} = (1; 2; 3)$, zeleně projekce $\vec{v} = \frac{5}{3}\vec{v}_1 + \frac{2}{3}\vec{v}_2$, červeně přerušovaně rozdíl $\vec{x} - \vec{v}$ kolmý na $V$.*

Projekce do $V$ vždy existuje a je jediná (věta 12.33, důsledek 12.37). Soustava z věty 12.53 popisuje všechna vyjádření té jediné projekce jako kombinace generátorů. Odtud plyne překvapivý test lineární nezávislosti.

> [!veta] Důsledek · důsledek 12.54
> ==Posloupnost vektorů $(\vec{v}_1, \dots, \vec{v}_k)$ v prostoru se skalárním součinem nad $\mathbb{R}$== je **[[lineární nezávislost|lineárně nezávislá]], právě když je její Gramova matice regulární.**
> > [!note]- Důkaz
> > Vezmi libovolné $\vec{x}$ a jeho projekci $\vec{v}$ do $V = \operatorname{span}\{\vec{v}_1, \dots, \vec{v}_k\}$; ta existuje a je určena jednoznačně. Řešení soustavy $G\vec{\alpha} = (\langle\vec{v}_i\vert\vec{x}\rangle)_i$ jsou přesně koeficienty vyjádření $\vec{v}$ jako kombinace generátorů. Vyjádření je jednoznačné, právě když jsou generátory LN ([[věta o jednoznačnosti vyjádření]]). Čtvercová soustava má jediné řešení, právě když je její matice regulární.

^veta-gram-ln

> [!lidsky] Lidsky
> [[determinant|Determinant]] matice ze sloupců otestuje LN jen pro $n$ vektorů v $\mathbb{R}^n$ (matice musí být čtvercová). Gramova matice je $k \times k$ pro libovolný počet vektorů v libovolném prostoru se skalárním součinem, i pro funkce. Stačí ověřit $\det G \ne 0$.

> [!example] Příklad
> $(1; 0; 1)$, $(1; 1; 0)$: $\det\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} = 3 \ne 0$, jsou LN. $(1; 1; 0)$, $(0; 1; 1)$, $(1; 2; 1)$: $G = \begin{pmatrix} 2 & 1 & 3 \\ 1 & 2 & 3 \\ 3 & 3 & 6 \end{pmatrix}$, $\det G = 0$, jsou LZ (třetí je součtem prvních dvou).

> [!navic] Gramova matice je pozitivně (semi)definitní · pozn. 12.55
> Úvahy z §1 fungují v libovolném prostoru $L$ s bází $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ místo kanonické: skalární součin na $L$ je určen pozitivně definitní Gramovou maticí báze, $\langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{X}})^{\mathsf{T}}G[\vec{y}]^{\mathcal{X}}$. Gramova matice generátorů, které nejsou LN, je singulární, a tedy ne pozitivně definitní; je ale symetrická a [[pozitivně semidefinitní matice|pozitivně semidefinitní]]: $\vec{\alpha}^{\mathsf{T}}G\vec{\alpha} = \Vert\sum_i\alpha_i\vec{v}_i\Vert^2 \ge 0$.

Je-li $(\vec{v}_1, \dots, \vec{v}_k)$ báze $V \le \mathbb{R}^n$ a součin standardní, je $G = A^{\mathsf{T}}A$ pro $A = (\vec{v}_1 \cdots \vec{v}_k)$ regulární, pravá strana soustavy je $A^{\mathsf{T}}\vec{x}$, řešení $\vec{\alpha} = (A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}\vec{x}$ a projekce $\vec{v} = A\vec{\alpha}$. Dohromady:

> [!veta] Věta · věta 12.56
> Uvažujme ==$\mathbb{R}^n$ se standardním skalárním součinem, $V \le \mathbb{R}^n$ a bázi $(\vec{v}_1, \dots, \vec{v}_k)$ podprostoru $V$==. Pak ortogonální projekce $\mathbb{R}^n \to \mathbb{R}^n$ na $V$ je lineární zobrazení s maticí
> $$
> P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}, \qquad A = (\vec{v}_1 \cdots \vec{v}_k).
> $$

^veta-matice-projekce

> [!lidsky] Lidsky
> Promítání je [[věta o linearitě ortogonální projekce|lineární]], takže má matici, a tu sestavíš rovnou z báze podprostoru. Čtení zprava: $A^{\mathsf{T}}\vec{x}$ jsou skalární součiny s bázovými vektory, $(A^{\mathsf{T}}A)^{-1}$ z nich udělá koeficienty $\vec{\alpha}$, $A$ z koeficientů vektor $\vec{v}$.

> [!example] Příklad
> Přímka $V = \operatorname{span}\{(1; 2)\}$ v $\mathbb{R}^2$: $A = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$, $A^{\mathsf{T}}A = 5$, $P = \frac{1}{5}\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ a $P(5; 0) = (1; 2)$; kontrola $(5; 0) - (1; 2) = (4; -2) \perp (1; 2)$. Platí $P^2 = P$ (promítnout dvakrát je totéž co jednou) a $P^{\mathsf{T}} = P$. Pro přímku obecně $P = \frac{\vec{a}\vec{a}^{\mathsf{T}}}{\vec{a}^{\mathsf{T}}\vec{a}}$.

> [!pozor] $(A^{\mathsf{T}}A)^{-1}$ se nedá roztrhnout
> $A$ je obdélníková $n \times k$ s $k < n$ a inverzi nemá, takže $(A^{\mathsf{T}}A)^{-1} \ne A^{-1}(A^{\mathsf{T}})^{-1}$ a $P \ne E$. Kdyby $A$ byla čtvercová regulární, bylo by $V = \mathbb{R}^n$ a opravdu $P = E$.

> [!navic] Zobecnění · cvičení 12.57
> Pro součin $\vec{x}^{\mathsf{T}}B\vec{y}$ je Gramova matice $A^{\mathsf{T}}BA$ a pravá strana $A^{\mathsf{T}}B\vec{x}$, takže $P = A(A^{\mathsf{T}}BA)^{-1}A^{\mathsf{T}}B$.

## §5 Metoda nejmenších čtverců

Chceme změřit $n$ veličin $x_1, \dots, x_n$, které nejde měřit přímo; měříme jiné veličiny, které na nich závisí lineárně. Na jednoznačné řešení stačí $n$ rovnic, ale kvůli přesnosti měříme víckrát: vznikne soustava $A\vec{x} = \vec{b}$ s $m > n$ rovnicemi. Měření jsou zatížená chybou, takže soustava skoro jistě nemá žádné přesné řešení. Cíl proto zeslabíme: hledáme $\vec{x}$, pro které jsou levé strany co nejblíž pravým, tj. $\Vert A\vec{x} - \vec{b}\Vert$ je minimální ([[střední kvadratická odchylka]] je nejmenší).

> [!definice] Definice · def. 12.58
> Buďte $A \in \mathbb{R}^{m \times n}$, $\vec{b} \in \mathbb{R}^m$. Vektor $\vec{x} \in \mathbb{R}^n$ je **přibližné řešení soustavy $A\vec{x} = \vec{b}$ metodou nejmenších čtverců**, jestliže minimalizuje hodnotu $\Vert A\vec{x} - \vec{b}\Vert$, kde $\Vert\cdot\Vert$ je [[norma indukovaná skalárním součinem|norma]] ze standardního skalárního součinu v $\mathbb{R}^m$.

^def-mnc

> [!lidsky] Lidsky
> Když soustava nemá řešení, vezmi takové $\vec{x}$, pro které je vektor chyb $A\vec{x} - \vec{b}$ nejkratší. $\Vert A\vec{x} - \vec{b}\Vert^2$ je součet čtverců chyb jednotlivých rovnic, odtud „nejmenší čtverce“. Má-li soustava přesné řešení, je to ono (chyba $0$).

> [!example] Příklad
> Soustava $x - 2y = -4$, $3x - y = 0$, $2x + y = 5$ nemá řešení: z prvních dvou rovnic $(x; y) = (\frac{4}{5}; \frac{12}{5})$, ale pak $2x + y = 4 \ne 5$, chyba $\Vert A\vec{x} - \vec{b}\Vert = 1$. Přibližné řešení $(1; \frac{8}{3})$ (spočítané níže) má chybu $\Vert(-\frac{1}{3}; \frac{1}{3}; -\frac{1}{3})\Vert = \frac{1}{\sqrt{3}} \approx 0{,}58$, menší.

Vektory $A\vec{x}$ tvoří [[obraz lineárního zobrazení|obraz]] $\operatorname{im}A = \operatorname{span}\{\vec{a}_1, \dots, \vec{a}_n\}$ (sloupce $A$). Hledáme tedy bod $\operatorname{im}A$ nejbližší k $\vec{b}$, a to je podle [[věta o projekci jako nejlepší aproximaci|věty 12.33]] ortogonální projekce $\vec{b}$ do $\operatorname{im}A$. Spočítat ji umíme větou 12.53.

> [!veta] Věta (normální rovnice) · věta 12.59
> Buďte ==$A \in \mathbb{R}^{m \times n}$, $\vec{b} \in \mathbb{R}^m$==. Pak $\vec{x} \in \mathbb{R}^n$ je **přibližné řešení soustavy $A\vec{x} = \vec{b}$ metodou nejmenších čtverců, právě když je přesným řešením soustavy**
> $$
> A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}.
> $$
> > [!note]- Důkaz
> > Označ $\vec{a}_1, \dots, \vec{a}_n$ sloupce $A$. $\vec{x}$ minimalizuje $\Vert A\vec{x} - \vec{b}\Vert$, právě když $\vec{y} = A\vec{x}$ je ortogonální projekce $\vec{b}$ do $\operatorname{im}A = \operatorname{span}\{\vec{a}_1, \dots, \vec{a}_n\}$ (nejlepší aproximace, věta 12.33). Podle věty 12.53 je $\vec{y} = x_1\vec{a}_1 + \dots + x_n\vec{a}_n = A\vec{x}$ tou projekcí, právě když $\vec{x}$ řeší soustavu s Gramovou maticí $(\langle\vec{a}_i\vert\vec{a}_j\rangle) = A^{\mathsf{T}}A$ a pravou stranou $(\langle\vec{a}_i\vert\vec{b}\rangle)_i = A^{\mathsf{T}}\vec{b}$.

^veta-normalni-rovnice

> [!lidsky] Lidsky
> Recept: soustavu, která nejde vyřešit, vynásob zleva $A^{\mathsf{T}}$ a vyřeš přesně. Nová soustava má vždy řešení (projekce existuje) a jediné, právě když jsou sloupce $A$ LN ([[věta o Gramově matici a lineární nezávislosti|důsledek 12.54]]). Chyba $\vec{b} - A\vec{x}$ je pak kolmá na všechny sloupce $A$: $A^{\mathsf{T}}(\vec{b} - A\vec{x}) = \vec{0}$, odtud jméno „normální“ (kolmé).

> [!example] Příklad
> Pro soustavu výše: $A = \begin{pmatrix} 1 & -2 \\ 3 & -1 \\ 2 & 1 \end{pmatrix}$, $\vec{b} = (-4; 0; 5)$,
> $$
> A^{\mathsf{T}}A = \begin{pmatrix} 14 & -3 \\ -3 & 6 \end{pmatrix}, \qquad A^{\mathsf{T}}\vec{b} = \begin{pmatrix} 6 \\ 13 \end{pmatrix}.
> $$
> Z $14x - 3y = 6$, $-3x + 6y = 13$: $2 \cdot$ první $+$ druhá dá $25x = 25$, $x = 1$, $y = \frac{8}{3}$. Pak $A\vec{x} = (-\frac{13}{3}; \frac{1}{3}; \frac{14}{3})$ a chyba $\vec{b} - A\vec{x} = (\frac{1}{3}; -\frac{1}{3}; \frac{1}{3})$ je kolmá na oba sloupce $A$.

### Lineární regrese

Typické použití: body $(t_1; y_1), \dots, (t_m; y_m)$ proložit přímkou $y = kt + q$. Každý bod dá rovnici $kt_i + q = y_i$ pro neznámé $k, q$, tedy soustavu s maticí o řádcích $(t_i\ \ 1)$. Přibližné řešení minimalizuje součet čtverců svislých odchylek bodů od přímky.

> [!example] Příklad
> Body $(1; 1)$, $(2; 3)$, $(3; 2)$, $(4; 5)$: $A = \begin{pmatrix} 1 & 1 \\ 2 & 1 \\ 3 & 1 \\ 4 & 1 \end{pmatrix}$, $\vec{b} = (1; 3; 2; 5)$, $A^{\mathsf{T}}A = \begin{pmatrix} 30 & 10 \\ 10 & 4 \end{pmatrix}$, $A^{\mathsf{T}}\vec{b} = (33; 11)$. Z $30k + 10q = 33$, $10k + 4q = 11$ vyjde $k = 1{,}1$, $q = 0$: **$y = 1{,}1t$**. Odchylky $\vec{b} - A\vec{x} = (-0{,}1; 0{,}8; -1{,}3; 0{,}6)$, součet čtverců $2{,}7$; každá jiná přímka má součet větší (např. $y = 0{,}8t + 0{,}75$ má $3{,}15$).

> [!obrazek] Regresní přímka
> ![[lag20-regrese.png]]
> *Oranžově naměřené body, modře přímka $y = 1{,}1t$ z normálních rovnic, červeně svislé odchylky, jejichž součet čtverců ($2{,}7$) je nejmenší možný. Zeleně přerušovaně jiná přímka s větším součtem čtverců $3{,}15$.*

> [!navic] Proč svislé odchylky
> Metoda minimalizuje $\Vert A\vec{x} - \vec{b}\Vert$, tedy chyby v $y$ (pravé strany), ne kolmé vzdálenosti bodů od přímky. Odpovídá to situaci, kdy $t$ známe přesně a chyba je jen v měření $y$. Stejně se prokládá parabolou $y = at^2 + bt + c$: řádky matice jsou $(t_i^2\ \ t_i\ \ 1)$, soustava zůstává lineární v neznámých $a, b, c$.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Které axiomy skalárního součinu splní předpis $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}G\vec{y}$ automaticky a co je nutné od $G$ chtít?
> **Linearita** platí vždy (maticové násobení). **Symetrie** $\Leftrightarrow$ $G = G^{\mathsf{T}}$ (protože $g_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle$). **Pozitivní definitnost** $\Leftrightarrow$ $\vec{x}^{\mathsf{T}}G\vec{x} > 0$ pro $\vec{x} \ne \vec{0}$. Dohromady: $G$ **symetrická pozitivně definitní**.

> [!karta|02]- Jak k danému skalárnímu součinu na $\mathbb{R}^n$ najdeš matici $G$ s $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}G\vec{y}$ a proč to funguje?
> **$g_{ij} = \langle\vec{e}_i\vert\vec{e}_j\rangle$.** Rozepiš $\vec{x} = \sum x_i\vec{e}_i$, $\vec{y} = \sum y_j\vec{e}_j$ a použij **bilinearitu**: $\langle\vec{x}\vert\vec{y}\rangle = \sum_{i,j}x_iy_j\langle\vec{e}_i\vert\vec{e}_j\rangle = \vec{x}^{\mathsf{T}}G\vec{y}$. Stejně jako matice lineárního zobrazení je určena obrazy $\vec{e}_i$.

> [!karta|03]- Dokaž, že pro regulární $T$ je $A = T^{\mathsf{T}}T$ pozitivně definitní.
> **Symetrie:** $(T^{\mathsf{T}}T)^{\mathsf{T}} = T^{\mathsf{T}}T$. **Kladnost:** $\vec{x}^{\mathsf{T}}T^{\mathsf{T}}T\vec{x} = (T\vec{x})^{\mathsf{T}}(T\vec{x}) = \Vert T\vec{x}\Vert^2$ a pro $\vec{x} \ne \vec{0}$ je $T\vec{x} \ne \vec{0}$ (**$T$ regulární**), tedy $> 0$.

> [!karta|04]- Jak se dokáže, že každá pozitivně definitní matice $A$ je tvaru $T^{\mathsf{T}}T$ s regulární $T$?
> $\vec{x}^{\mathsf{T}}A\vec{y}$ je skalární součin, Gram–Schmidt mu dá **ortonormální bázi $\mathcal{X}$**. S $T = [\mathrm{id}]^{\mathcal{E} \to \mathcal{X}}$ (regulární) je v ONB $\langle\vec{x}\vert\vec{y}\rangle = ([\vec{x}]^{\mathcal{X}})^{\mathsf{T}}[\vec{y}]^{\mathcal{X}} = (T\vec{x})^{\mathsf{T}}(T\vec{y}) = \vec{x}^{\mathsf{T}}T^{\mathsf{T}}T\vec{y}$, tedy **$A = T^{\mathsf{T}}T$**.

> [!karta|05]- Dokaž, že pozitivně definitní matice má všechna vlastní čísla kladná.
> $A\vec{x} = \lambda\vec{x}$, $\vec{x} \ne \vec{0}$: **$0 < \vec{x}^{\mathsf{T}}A\vec{x} = \lambda\,\vec{x}^{\mathsf{T}}\vec{x}$** a $\vec{x}^{\mathsf{T}}\vec{x} = \Vert\vec{x}\Vert^2 > 0$, takže $\lambda > 0$.

> [!karta|06]- Dokaž dvěma způsoby, že pozitivně definitní matice je regulární.
> **Z definice:** kdyby $A\vec{x} = \vec{0}$ pro $\vec{x} \ne \vec{0}$, bylo by $\vec{x}^{\mathsf{T}}A\vec{x} = 0$, spor. **Z rozkladu:** $\det A = \det(T^{\mathsf{T}}T) = (\det T)^2 > 0$. (Dál: vlastní číslo $0$ nemá; Sylvester dá $\Delta_n = \det A > 0$.)

> [!karta|07]- Proč k pozitivní definitnosti symetrické matice nestačí kladná diagonála ani kladný determinant? Uveď protipříklady.
> Diagonála: $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$, ale **$(1; -1)$ dá $1 - 4 + 1 = -2$**. Determinant: $-E_2$ má $\det = 1$, ale **$\vec{e}_1^{\mathsf{T}}(-E_2)\vec{e}_1 = -1$**. Sylvester chce **všechny** hlavní subdeterminanty, ne jen poslední.

> [!karta|08]- Proč definice pozitivně definitní matice vyžaduje symetrii, i když $\vec{x}^{\mathsf{T}}A\vec{x} > 0$ může platit i bez ní?
> PD matice mají přesně odpovídat **skalárním součinům** a ty jsou symetrické. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$ má $\vec{x}^{\mathsf{T}}A\vec{x} = x_1^2 + x_2^2 > 0$, ale **$\langle\vec{e}_1\vert\vec{e}_2\rangle = 1 \ne -1 = \langle\vec{e}_2\vert\vec{e}_1\rangle$**. Navíc kritéria (spektrální, Sylvester) bez symetrie neplatí.

> [!karta|09]- Odvoď, proč koeficienty $\alpha_j$ ortogonální projekce do $\operatorname{span}\{\vec{v}_1, \dots, \vec{v}_k\}$ řeší soustavu s Gramovou maticí.
> Projekce $\vec{v} = \sum_j\alpha_j\vec{v}_j$ chce $\vec{x} - \vec{v} \perp V$, stačí **kolmost na generátory**: $0 = \langle\vec{v}_i\vert\vec{x} - \sum_j\alpha_j\vec{v}_j\rangle$, tj. **$\sum_j\langle\vec{v}_i\vert\vec{v}_j\rangle\alpha_j = \langle\vec{v}_i\vert\vec{x}\rangle$** pro $i = 1, \dots, k$. Matice soustavy je Gramova.

> [!karta|10]- Proč je posloupnost lineárně nezávislá, právě když je její Gramova matice regulární?
> Projekce $\vec{v}$ do $V$ **existuje a je jediná**; soustava $G\vec{\alpha} = (\langle\vec{v}_i\vert\vec{x}\rangle)$ popisuje všechna její vyjádření jako kombinace generátorů. Vyjádření je jednoznačné $\Leftrightarrow$ **generátory LN**; čtvercová soustava má jediné řešení $\Leftrightarrow$ **$G$ regulární**.

> [!karta|11]- K čemu je Gramova matice při testu lineární nezávislosti lepší než determinant matice ze sloupců?
> Determinant existuje jen pro **čtvercovou** matici, tj. $n$ vektorů v $\mathbb{R}^n$. Gramova matice je **$k \times k$ pro libovolný počet $k$** vektorů v libovolném prostoru se skalárním součinem (i funkcí), takže stačí $\det G \ne 0$.

> [!karta|12]- Proč je Gramova matice sloupců $\vec{x}_1, \dots, \vec{x}_k$ matice $A$ (standardní součin) rovna $A^{\mathsf{T}}A$?
> Prvek $(i, j)$ součinu $A^{\mathsf{T}}A$ je **$i$-tý řádek $A^{\mathsf{T}}$ krát $j$-tý sloupec $A$** $= \vec{x}_i^{\mathsf{T}}\vec{x}_j = \langle\vec{x}_i\vert\vec{x}_j\rangle$. (Pro $\vec{x}^{\mathsf{T}}B\vec{y}$ je to $A^{\mathsf{T}}BA$.)

> [!karta|13]- Proč nejde $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$ zjednodušit na $AA^{-1}(A^{\mathsf{T}})^{-1}A^{\mathsf{T}} = E$?
> $A$ je **obdélníková** $n \times k$ s $k < n$ a inverzi nemá; regulární je jen čtvercová $A^{\mathsf{T}}A$. Pro čtvercovou regulární $A$ by opravdu $P = E$, to je ale projekce na **celé $\mathbb{R}^n$**.

> [!karta|14]- Co se stane se vzorcem $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$, je-li báze $\vec{x}_1, \dots, \vec{x}_k$ ortogonální?
> $A^{\mathsf{T}}A = \operatorname{diag}(\Vert\vec{x}_1\Vert^2, \dots, \Vert\vec{x}_k\Vert^2)$, inverze je **$\operatorname{diag}(1/\Vert\vec{x}_i\Vert^2)$** a $P\vec{x} = \sum_i\frac{\langle\vec{x}_i\vert\vec{x}\rangle}{\Vert\vec{x}_i\Vert^2}\vec{x}_i$: **vzorec pro projekci s ortogonální bází**.

> [!karta|15]- Dokaž, že přibližná řešení $A\vec{x} = \vec{b}$ metodou nejmenších čtverců jsou právě řešení $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$.
> $\Vert A\vec{x} - \vec{b}\Vert$ je minimální $\Leftrightarrow$ **$A\vec{x}$ je ortogonální projekce $\vec{b}$ do $\operatorname{im} A$** (nejlepší aproximace). $A\vec{x} = \sum x_j\vec{a}_j$ a podle věty o projekci přes Gramovu matici to nastane $\Leftrightarrow$ $\vec{x}$ řeší soustavu s maticí **$(\langle\vec{a}_i\vert\vec{a}_j\rangle) = A^{\mathsf{T}}A$** a pravou stranou **$A^{\mathsf{T}}\vec{b}$**.

> [!karta|16]- Kdy má soustava $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$ právě jedno řešení a proč má vždy aspoň jedno?
> **Aspoň jedno:** projekce $\vec{b}$ do $\operatorname{im} A$ existuje a leží v $\operatorname{im} A$, tedy je tvaru $A\vec{x}$. **Právě jedno** $\Leftrightarrow$ $A^{\mathsf{T}}A$ regulární $\Leftrightarrow$ **sloupce $A$ jsou LN** (Gramova matice a LN).

### Příklady na procvičení

> [!priklad|17]- Je $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ pozitivně definitní? (Matice skalárního součinu $2x_1y_1 + x_1y_2 + x_2y_1 + x_2y_2$.)
> Symetrická. Sylvester: $\Delta_1 = 2 > 0$, $\Delta_2 = 2 - 1 = 1 > 0$. **Je PD.** Ověření: $\vec{x}^{\mathsf{T}}A\vec{x} = 2x_1^2 + 2x_1x_2 + x_2^2 = x_1^2 + (x_1 + x_2)^2 > 0$.

> [!priklad|18]- Pro která $a \in \mathbb{R}$ je $\begin{pmatrix} 1 & a \\ a & 4 \end{pmatrix}$ pozitivně definitní?
> Symetrická pro každé $a$. Sylvester: $\Delta_1 = 1 > 0$, $\Delta_2 = 4 - a^2 > 0$. **Právě pro $\vert a\vert < 2$.**

> [!priklad|19]- Rozhodni Sylvesterovým kritériem, zda je $\begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{pmatrix}$ pozitivně definitní.
> Symetrická. $\Delta_1 = 2$, $\Delta_2 = 4 - 1 = 3$, $\Delta_3 = 2 \cdot 3 - (-1) \cdot (-2) + 0 = 4$. Všechny kladné, **je PD** (vlastní čísla $2$, $2 \pm \sqrt{2}$, všechna kladná).

> [!priklad|20]- Je $\langle\vec{x}\vert\vec{y}\rangle = x_1y_1 + 2x_1y_2 + 2x_2y_1 + x_2y_2$ skalární součin na $\mathbb{R}^2$?
> Matice $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ je symetrická, ale $\Delta_2 = 1 - 4 = -3 < 0$. **Není**: $\langle(1; -1)\vert(1; -1)\rangle = 1 - 2 - 2 + 1 = -2 < 0$.

> [!priklad|21]- Spočti ortogonální projekci $\vec{x} = (3; 0; 0)$ do $V = \operatorname{span}\{(1; 0; 1), (1; 1; 0)\}$ pomocí Gramovy matice.
> $G = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, pravá strana $(\langle\vec{v}_1\vert\vec{x}\rangle; \langle\vec{v}_2\vert\vec{x}\rangle) = (3; 3)$. Ze $2\alpha_1 + \alpha_2 = 3$, $\alpha_1 + 2\alpha_2 = 3$: $\alpha_1 = \alpha_2 = 1$. **$\vec{v} = (2; 1; 1)$**; kontrola $\vec{x} - \vec{v} = (1; -1; -1)$ je kolmý na $(1; 0; 1)$ i $(1; 1; 0)$.

> [!priklad|22]- Najdi matici ortogonální projekce $\mathbb{R}^2 \to \mathbb{R}^2$ na přímku $\operatorname{span}\{(1; 2)\}$ a promítni $(5; 0)$.
> $A = (1; 2)^{\mathsf{T}}$ jako sloupec, $A^{\mathsf{T}}A = 5$: **$P = \frac{1}{5}\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$**. $P(5; 0) = $ **$(1; 2)$**; kontrola $(5; 0) - (1; 2) = (4; -2) \perp (1; 2)$.

> [!priklad|23]- Proložte body $(0; 1)$, $(1; 1)$, $(2; 3)$ přímkou $y = kt + q$ metodou nejmenších čtverců.
> Rovnice $kt_i + q = y_i$: $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \\ 2 & 1 \end{pmatrix}$, $\vec{b} = (1; 1; 3)$. $A^{\mathsf{T}}A = \begin{pmatrix} 5 & 3 \\ 3 & 3 \end{pmatrix}$, $A^{\mathsf{T}}\vec{b} = (7; 5)$. Odečtením $2k = 2$, $k = 1$, $q = \frac{2}{3}$. **$y = t + \frac{2}{3}$**, odchylky $\vec{b} - A\vec{x} = (\frac{1}{3}; -\frac{2}{3}; \frac{1}{3})$.

> [!priklad|24]- Rozhodni pomocí Gramovy matice, zda jsou $(1; 1; 0)$, $(0; 1; 1)$, $(1; 2; 1)$ lineárně nezávislé.
> $G = \begin{pmatrix} 2 & 1 & 3 \\ 1 & 2 & 3 \\ 3 & 3 & 6 \end{pmatrix}$, $\det G = 2(12 - 9) - 1(6 - 9) + 3(3 - 6) = 6 + 3 - 9 = 0$. **Jsou LZ** (třetí je součtem prvních dvou).

---
← [[LAG 19 – Ortogonální báze, ortogonální projekce a Gramův–Schmidtův proces|2. 12. 2026 Ortogonální báze, ortogonální projekce a Gramův–Schmidtův proces]] · [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice|9. 12. 2026 QR rozklad, lineární regrese, ortogonální a symetrické matice]] →

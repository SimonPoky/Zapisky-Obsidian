---
predmet: LAG
prednaska: 21
datum: 2026-12-09
zdroj: "notes.pdf, kap. 12.4–12.5 a 13.1, pozn. 12.56–13.16"
tags: [prednaska, LAG]
---

# LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice

*Přednáška 21 · středa 9. 12. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, kap. 12.5 a 13.1 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `projekce přes P = AG⁻¹Aᵀ` `projekce přes ONB` `P² = P = Pᵀ` `QR rozklad` `nejmenší čtverce přes Rx = Qᵀb` `interpolační polynom` `lineární regrese` `linearizace logaritmem` `ortogonální matice` `AᵀA = E` `det A = ±1` `ortogonální grupa` `symetrická matice` `kolmost vlastních vektorů` `ortogonální diagonalizace A = UDUᵀ`

Minule jsme odvodili normální rovnice $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$ a matici projekce $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$. Dnes je spočítáme na jednom příkladu dvěma cestami: přes Gramovu matici a přes ortonormální bázi z Gramova–Schmidtova procesu. Druhá cesta dává QR rozklad, se kterým se nejmenší čtverce řeší pohodlněji. Pak přijdou aplikace (interpolace, regrese, měření kapacity kondenzátoru) a nakonec začátek kapitoly 13: ortogonální matice a věta, že každá symetrická matice má ortonormální bázi z vlastních vektorů.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| charakterizace matice OG projekce | $P$ je matice ortogonální projekce $\Leftrightarrow$ $P^2 = P = P^{\mathsf{T}}$ | $P = \frac{1}{3}\begin{pmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$ |
| matice s ortonormálními sloupci | $Q^{\mathsf{T}}Q = E$; $QQ^{\mathsf{T}}$ je projekce na $\operatorname{im}Q$ | $Q = (\vec{z}_1\ \vec{z}_2)$ z G–S |
| QR rozklad | $A = QR$, $Q$ ortonormální sloupce, $R$ horní trojúhelníková | $R = \begin{pmatrix} \sqrt{14} & -\frac{3}{\sqrt{14}} \\ 0 & \frac{5\sqrt{42}}{14} \end{pmatrix}$ |
| nejmenší čtverce přes QR | přibližné řešení $A\vec{x} = \vec{b}$ $\Leftrightarrow$ $R\vec{x} = Q^{\mathsf{T}}\vec{b}$ | zpětná substituce, $\vec{x} = (1; \frac{8}{3})$ |
| interpolační polynom | $p$ stupně $\le n$ s $p(x_i) = y_i$ v $n + 1$ bodech | $p(x) = 2 - 5x + 3x^2$ |
| lineární regrese | model $f = \sum\alpha_if_i$ lineární v $\alpha_i$, víc bodů než parametrů | $\ln U = \ln U_0 - \frac{t}{RC}$ |
| ortogonální matice | $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ | otočení, zrcadlení |
| věta o ortogonálních maticích | ortogonální $\Leftrightarrow$ sloupce ONB $\Leftrightarrow$ $A^{\mathsf{T}}A = E$ $\Leftrightarrow$ $A^{-1} = A^{\mathsf{T}}$ | $A^{-1}$ zadarmo |
| determinant ortogonální matice | $\det A = \pm 1$ | otočení $+1$, zrcadlení $-1$ |
| ortogonální grupa | součin a inverze ortogonálních matic jsou ortogonální, součet ne | $E + E = 2E$ |
| kolmost vlastních vektorů | $A$ symetrická, $\lambda \ne \mu$ $\Rightarrow$ vlastní vektory kolmé | $(1; 1) \perp (1; -1)$ |
| spektrální věta | symetrická $A$ má ONB z vlastních vektorů, reálná vlastní čísla | $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ |
| ortogonální diagonalizace | $A = UDU^{\mathsf{T}}$, $U$ ortogonální | $D = \operatorname{diag}(3, 1)$ |

## §1 Jedna projekce, dvě cesty

Celou první část provází jeden příklad: v $\mathbb{R}^3$ se [[standardní skalární součin|standardním skalárním součinem]] máme
$$
V = \operatorname{span}\{\vec{x}_1, \vec{x}_2\}, \qquad \vec{x}_1 = (1; 3; 2),\ \vec{x}_2 = (-2; -1; 1), \qquad \vec{b} = (-4; 0; 5)
$$
a hledáme [[ortogonální projekce|ortogonální projekci]] $\vec{v}$ vektoru $\vec{b}$ do $V$.

### a) Přes Gramovu matici

$\mathcal{X} = (\vec{x}_1, \vec{x}_2)$ je báze $V$ (vektory nejsou rovnoběžné). Matice se sloupci $\vec{x}_1, \vec{x}_2$ je zároveň [[matice přechodu]] ze souřadnic v $\mathcal{X}$ do kanonických:
$$
A = \begin{pmatrix} 1 & -2 \\ 3 & -1 \\ 2 & 1 \end{pmatrix} = [\mathrm{id}]^{\mathcal{X} \to \mathcal{E}}, \qquad \vec{v} = A[\vec{v}]^{\mathcal{X}}.
$$
Její [[Gramova matice]] je $G = A^{\mathsf{T}}A = \begin{pmatrix} 14 & -3 \\ -3 & 6 \end{pmatrix}$, $\det G = 75$, $G^{-1} = \frac{1}{75}\begin{pmatrix} 6 & 3 \\ 3 & 14 \end{pmatrix}$.

> [!example] Skalární součin v souřadnicích
> Pro $\vec{v} = \vec{x}_1 + \vec{x}_2 = (-1; 2; 3)$ a $\vec{w} = \vec{x}_1 - \vec{x}_2 = (3; 4; 1)$ je $[\vec{v}]^{\mathcal{X}} = (1; 1)$, $[\vec{w}]^{\mathcal{X}} = (1; -1)$. Přímo: $\langle\vec{v}\vert\vec{w}\rangle = -3 + 8 + 3 = 8$. Přes souřadnice:
> $$
> \langle\vec{v}\vert\vec{w}\rangle = \vec{v}^{\mathsf{T}}\vec{w} = ([\vec{v}]^{\mathcal{X}})^{\mathsf{T}}A^{\mathsf{T}}A[\vec{w}]^{\mathcal{X}} = (1\ \ 1)\begin{pmatrix} 14 & -3 \\ -3 & 6 \end{pmatrix}\begin{pmatrix} 1 \\ -1 \end{pmatrix} = (1\ \ 1)\begin{pmatrix} 17 \\ -9 \end{pmatrix} = 8.
> $$
> V neortonormální bázi se skalární součin počítá přes Gramovu matici báze, ne jako $([\vec{v}]^{\mathcal{X}})^{\mathsf{T}}[\vec{w}]^{\mathcal{X}} = 0$.

Podle [[matice ortogonální projekce|věty 12.56]] je $P = AG^{-1}A^{\mathsf{T}}$:
$$
P = \frac{1}{75}\begin{pmatrix} 1 & -2 \\ 3 & -1 \\ 2 & 1 \end{pmatrix}\begin{pmatrix} 6 & 3 \\ 3 & 14 \end{pmatrix}\begin{pmatrix} 1 & 3 & 2 \\ -2 & -1 & 1 \end{pmatrix} = \frac{1}{3}\begin{pmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}, \qquad \vec{v} = P\vec{b} = \frac{1}{3}\begin{pmatrix} -13 \\ 1 \\ 14 \end{pmatrix}.
$$
Kontrola: $\vec{b} - \vec{v} = \frac{1}{3}(1; -1; 1)$ je kolmý na $\vec{x}_1$ ($1 - 3 + 2 = 0$) i na $\vec{x}_2$ ($-2 + 1 + 1 = 0$).

> [!pozor] Kontrola stopou
> U matice ortogonální projekce na podprostor dimenze $k$ je stopa rovna $k$ (vlastní čísla jsou $k$ jedniček a zbytek nul). Tady $\operatorname{tr}P = \frac{2 + 2 + 2}{3} = 2 = \dim V$. Vyjde-li stopa jinak, je ve výpočtu chyba, typicky špatný zlomek před maticí.

Matice $P$ má dvě vlastnosti, které ji prozrazují: $P^{\mathsf{T}} = P$ a $P^2 = P$. Platí to i naopak.

> [!veta] Věta · věta 12.58
> ==Matice $P \in \mathbb{R}^{n \times n}$ (standardní skalární součin)== je **maticí ortogonální projekce na nějaký podprostor $V \le \mathbb{R}^n$, právě když $P^2 = P = P^{\mathsf{T}}$**. Ten podprostor je pak $V = \operatorname{im}P$.
> > [!note]- Důkaz
> > $(\Rightarrow)$ Pro $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$: $P^{\mathsf{T}} = A((A^{\mathsf{T}}A)^{-1})^{\mathsf{T}}A^{\mathsf{T}} = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}} = P$, protože $A^{\mathsf{T}}A$ je symetrická, a $P^2 = A(A^{\mathsf{T}}A)^{-1}(A^{\mathsf{T}}A)(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}} = P$. (Pro $V = \{\vec{0}\}$ je $P = 0$ a platí to také.)
> > $(\Leftarrow)$ Vezmi $\vec{x}$. Vektor $P\vec{x}$ leží v $\operatorname{im}P$. Pro libovolný prvek $P\vec{y} \in \operatorname{im}P$:
> > $$
> > \langle P\vec{y}\vert\vec{x} - P\vec{x}\rangle = \vec{y}^{\mathsf{T}}P^{\mathsf{T}}(\vec{x} - P\vec{x}) = \vec{y}^{\mathsf{T}}(P - P^2)\vec{x} = 0.
> > $$
> > Tedy $\vec{x} - P\vec{x} \perp \operatorname{im}P$ a $P\vec{x}$ je ortogonální projekce $\vec{x}$ do $\operatorname{im}P$.

^veta-charakterizace-projekce

> [!lidsky] Lidsky
> $P^2 = P$ říká „promítnout podruhé už nic nezmění“, $P^{\mathsf{T}} = P$ říká „promítá se kolmo, ne šikmo“. Samotné $P^2 = P$ mají i šikmé projekce.

> [!example] Příklad
> $\frac{1}{5}\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ (projekce na přímku $(1; 2)$) splňuje obojí. $\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ splňuje $P^2 = P$, ale není symetrická: promítá na osu $x$ šikmo podél směru $(1; -1)$, např. $(0; 1) \mapsto (1; 0)$ a rozdíl $(-1; 1)$ není kolmý na osu $x$.

### b) Přes ortonormální bázi

Je-li $(\vec{z}_1, \dots, \vec{z}_k)$ [[ortonormální báze]] $V$, je projekce prostě $P\vec{b} = \sum_i\langle\vec{z}_i\vert\vec{b}\rangle\vec{z}_i$ ([[vzorec pro ortogonální projekci|věta 12.34]]). Ortonormální bázi dodá [[Gramův–Schmidtův ortogonalizační proces|Gramův–Schmidtův proces]]:
$$
\vec{y}_1 = \vec{x}_1 = (1; 3; 2), \qquad \vec{y}_2 = \vec{x}_2 - \frac{\langle\vec{y}_1\vert\vec{x}_2\rangle}{\Vert\vec{y}_1\Vert^2}\vec{y}_1 = \begin{pmatrix} -2 \\ -1 \\ 1 \end{pmatrix} - \frac{-3}{14}\begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix} = \frac{1}{14}\begin{pmatrix} -25 \\ -5 \\ 20 \end{pmatrix},
$$
$$
\vec{z}_1 = \frac{\vec{y}_1}{\Vert\vec{y}_1\Vert} = \frac{1}{\sqrt{14}}\begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix}, \qquad \vec{z}_2 = \frac{\vec{y}_2}{\Vert\vec{y}_2\Vert} = \frac{1}{\sqrt{42}}\begin{pmatrix} -5 \\ -1 \\ 4 \end{pmatrix}.
$$
Pak $\langle\vec{z}_1\vert\vec{b}\rangle = \frac{6}{\sqrt{14}}$, $\langle\vec{z}_2\vert\vec{b}\rangle = \frac{40}{\sqrt{42}}$ a
$$
P\vec{b} = \frac{6}{14}\begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix} + \frac{40}{42}\begin{pmatrix} -5 \\ -1 \\ 4 \end{pmatrix} = \frac{1}{21}\begin{pmatrix} 9 - 100 \\ 27 - 20 \\ 18 + 80 \end{pmatrix} = \frac{1}{3}\begin{pmatrix} -13 \\ 1 \\ 14 \end{pmatrix},
$$
stejně jako cestou a).

> [!obrazek] Projekce do roviny přes ortonormální bázi
> ![[lag21-projekce-onb.png]]
> *Modře původní báze $\vec{x}_1, \vec{x}_2$ roviny $V$ (světle modrá), zeleně ortonormální báze $\vec{z}_1, \vec{z}_2$ (vynásobená $2$, aby byla vidět) a projekce $P\vec{b}$, oranžově $\vec{b}$. Vektor $\vec{b}$ leží téměř v rovině: rozdíl $\vec{b} - P\vec{b} = \frac{1}{3}(1; -1; 1)$ má délku jen $\frac{1}{\sqrt{3}} \approx 0{,}58$, proto oranžová a zelená šipka skoro splývají.*

## §2 QR rozklad

Gramův–Schmidtův proces z §1 se dá zapsat maticově. Každé $\vec{x}_j$ je kombinací $\vec{z}_1, \dots, \vec{z}_j$ (G–S bere vektory postupně), takže v ortonormální bázi má souřadnice $\langle\vec{z}_i\vert\vec{x}_j\rangle$ ([[věta o souřadnicích v ortogonální bázi]]) a ty jsou nulové pro $i > j$:
$$
\vec{x}_j = \sum_{i=1}^{j}\langle\vec{z}_i\vert\vec{x}_j\rangle\,\vec{z}_i \qquad\Longrightarrow\qquad A = (\vec{x}_1 \cdots \vec{x}_n) = \underbrace{(\vec{z}_1 \cdots \vec{z}_n)}_{Q}\underbrace{\begin{pmatrix} \langle\vec{z}_1\vert\vec{x}_1\rangle & \langle\vec{z}_1\vert\vec{x}_2\rangle & \cdots \\ 0 & \langle\vec{z}_2\vert\vec{x}_2\rangle & \cdots \\ \vdots & & \ddots \end{pmatrix}}_{R}.
$$

> [!definice] Matice s ortonormálními sloupci
> Matice $Q \in \mathbb{R}^{m \times n}$ **má ortonormální sloupce**, jestliže její sloupce $\vec{z}_1, \dots, \vec{z}_n$ tvoří ortonormální posloupnost v $\mathbb{R}^m$ se standardním skalárním součinem. Ekvivalentně $Q^{\mathsf{T}}Q = E_n$.

^def-ortonormalni-sloupce

> [!lidsky] Lidsky
> $Q^{\mathsf{T}}Q$ je [[Gramova matice]] sloupců $Q$; ortonormalita znamená, že je to jednotková matice. Pro obdélníkovou $Q$ ($m > n$) ale $QQ^{\mathsf{T}} \ne E_m$: $QQ^{\mathsf{T}}$ je matice ortogonální projekce na $\operatorname{im}Q$ (dosaď $A = Q$ do $A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$).

> [!example] Příklad
> $Q = (\vec{z}_1\ \vec{z}_2) = \frac{1}{\sqrt{42}}\begin{pmatrix} \sqrt{3} & -5 \\ 3\sqrt{3} & -1 \\ 2\sqrt{3} & 4 \end{pmatrix}$ z §1: $Q^{\mathsf{T}}Q = E_2$ a $QQ^{\mathsf{T}} = \frac{1}{3}\begin{pmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix} = P$, ne $E_3$. Nepříklad: $\begin{pmatrix} 1 & 1 \\ 0 & 1 \\ 0 & 0 \end{pmatrix}$ má $Q^{\mathsf{T}}Q = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} \ne E$.

> [!definice] QR rozklad
> Buď $A \in \mathbb{R}^{m \times n}$ matice s lineárně nezávislými sloupci. **QR rozklad** matice $A$ je zápis $A = QR$, kde $Q \in \mathbb{R}^{m \times n}$ má ortonormální sloupce a $R \in \mathbb{R}^{n \times n}$ je [[horní trojúhelníková matice]] s kladnou diagonálou. Sloupce $Q$ jsou výsledkem Gramova–Schmidtova procesu na sloupcích $A$ a $R = Q^{\mathsf{T}}A$, tj. $r_{ij} = \langle\vec{z}_i\vert\vec{x}_j\rangle$.

^def-qr-rozklad

> [!lidsky] Lidsky
> $Q$ je „ortonormalizovaná verze“ sloupců $A$, $R$ je recept, jak z ní původní sloupce složit zpátky. Trojúhelníková je proto, že $j$-tý sloupec potřebuje jen prvních $j$ ortonormálních vektorů. Na diagonále jsou délky $\Vert\vec{y}_j\Vert$ z G–S, tedy kladná čísla.

> [!example] Příklad
> Pro $A$ z §1: $r_{11} = \langle\vec{z}_1\vert\vec{x}_1\rangle = \sqrt{14}$, $r_{12} = \langle\vec{z}_1\vert\vec{x}_2\rangle = \frac{-2 - 3 + 2}{\sqrt{14}} = -\frac{3}{\sqrt{14}}$, $r_{22} = \langle\vec{z}_2\vert\vec{x}_2\rangle = \frac{10 + 1 + 4}{\sqrt{42}} = \frac{15}{\sqrt{42}} = \frac{5\sqrt{42}}{14}$:
> $$
> \begin{pmatrix} 1 & -2 \\ 3 & -1 \\ 2 & 1 \end{pmatrix} = \frac{1}{\sqrt{42}}\begin{pmatrix} \sqrt{3} & -5 \\ 3\sqrt{3} & -1 \\ 2\sqrt{3} & 4 \end{pmatrix}\begin{pmatrix} \sqrt{14} & -\frac{3}{\sqrt{14}} \\ 0 & \frac{5\sqrt{42}}{14} \end{pmatrix}.
> $$
> Kontrola prvku $(1, 2)$: $\frac{\sqrt{3}}{\sqrt{42}} \cdot \left(-\frac{3}{\sqrt{14}}\right) + \frac{-5}{\sqrt{42}} \cdot \frac{5\sqrt{42}}{14} = -\frac{3}{14} - \frac{25}{14} = -2$. ✓

S QR rozkladem se zjednoduší [[normální rovnice]]. Dosazením $A = QR$:
$$
A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b} \quad\Longleftrightarrow\quad R^{\mathsf{T}}\underbrace{Q^{\mathsf{T}}Q}_{E}R\vec{x} = R^{\mathsf{T}}Q^{\mathsf{T}}\vec{b} \quad\Longleftrightarrow\quad R\vec{x} = Q^{\mathsf{T}}\vec{b},
$$
kde v posledním kroku násobíme zleva $(R^{\mathsf{T}})^{-1}$; $R$ je regulární, protože má nenulovou diagonálu.

> [!veta] Věta (nejmenší čtverce přes QR)
> Buď ==$A \in \mathbb{R}^{m \times n}$ s lineárně nezávislými sloupci, $A = QR$ její QR rozklad a $\vec{b} \in \mathbb{R}^m$==. Pak **přibližné řešení soustavy $A\vec{x} = \vec{b}$ metodou nejmenších čtverců je jediné řešení trojúhelníkové soustavy $R\vec{x} = Q^{\mathsf{T}}\vec{b}$.**

^veta-mnc-qr

> [!lidsky] Lidsky
> Místo $A^{\mathsf{T}}A$ (plná matice, výpočet $G^{-1}$) stačí spočítat $Q^{\mathsf{T}}\vec{b}$ (skalární součiny s ortonormálními vektory) a vyřešit trojúhelníkovou soustavu [[zpětná substituce|zpětnou substitucí]]. Tak se nejmenší čtverce počítají i v numerických knihovnách: je to stabilnější, protože $A^{\mathsf{T}}A$ zesiluje zaokrouhlovací chyby.

> [!example] Příklad
> Soustava $A\vec{x} = \vec{b}$ z §1, tj. $x - 2y = -4$, $3x - y = 0$, $2x + y = 5$ (nemá řešení, $\vec{b} \notin \operatorname{im}A$). $Q^{\mathsf{T}}\vec{b} = \left(\frac{6}{\sqrt{14}}; \frac{40}{\sqrt{42}}\right)$. Zdola: $\frac{15}{\sqrt{42}}y = \frac{40}{\sqrt{42}}$, tedy $y = \frac{8}{3}$; pak $\sqrt{14}x - \frac{3}{\sqrt{14}} \cdot \frac{8}{3} = \frac{6}{\sqrt{14}}$, po vynásobení $\sqrt{14}$: $14x - 8 = 6$, $x = 1$. **$\vec{x} = (1; \frac{8}{3})$**, stejně jako z normálních rovnic v LAG 20, a $A\vec{x} = \frac{1}{3}(-13; 1; 14) = P\vec{b}$.

> [!navic] Co v poznámkách není
> QR rozklad v notes.pdf nefiguruje; je to jen přepis Gramova–Schmidtova procesu (věta 12.36) do matic. Opírá se o něj většina numerických metod lineární algebry (např. QR algoritmus pro vlastní čísla).

## §3 Interpolace a lineární regrese

Metoda nejmenších čtverců je hlavní nástroj, jak proložit naměřená data funkcí.

### Interpolace

> [!definice] Interpolační polynom
> Buďte $x_0, \dots, x_n \in \mathbb{R}$ navzájem různá čísla a $y_0, \dots, y_n \in \mathbb{R}$. **Interpolační polynom** je [[polynom]] $p$ stupně nejvýše $n$, pro který $p(x_i) = y_i$ pro $i = 0, \dots, n$. Jeho koeficienty $p(x) = \alpha_0 + \alpha_1x + \dots + \alpha_nx^n$ řeší soustavu
> $$
> \begin{pmatrix} 1 & x_0 & \cdots & x_0^n \\ 1 & x_1 & \cdots & x_1^n \\ \vdots & & & \vdots \\ 1 & x_n & \cdots & x_n^n \end{pmatrix}\begin{pmatrix} \alpha_0 \\ \vdots \\ \alpha_n \end{pmatrix} = \begin{pmatrix} y_0 \\ \vdots \\ y_n \end{pmatrix}.
> $$

^def-interpolacni-polynom

> [!lidsky] Lidsky
> Kolik bodů, tolik neznámých: $n + 1$ bodů určí polynom stupně $\le n$ přesně, křivka projde všemi body. Neznámé jsou koeficienty, ne $x$, proto je soustava lineární, i když polynom lineární není. Matici se říká Vandermondova a pro různá $x_i$ je regulární, takže interpolační polynom existuje a je jediný.

> [!example] Příklad
> Body $(0; 2)$, $(1; 0)$, $(2; 4)$, hledáme $p(x) = \alpha + \beta x + \gamma x^2$:
> $$
> \left(\begin{array}{ccc|c} 1 & 0 & 0 & 2 \\ 1 & 1 & 1 & 0 \\ 1 & 2 & 4 & 4 \end{array}\right): \quad \alpha = 2,\ \ \beta + \gamma = -2,\ \ 2\beta + 4\gamma = 2 \ \Rightarrow\ \gamma = 3,\ \beta = -5.
> $$
> **$p(x) = 2 - 5x + 3x^2$**; kontrola $p(1) = 0$, $p(2) = 2 - 10 + 12 = 4$.

### Regrese

Měření má chyby, takže měříme víc bodů a prokládáme jednodušší funkcí, která body neprochází přesně.

> [!definice] Lineární regrese
> Buďte dány body $(x_1; y_1), \dots, (x_m; y_m)$ a funkce $f_1, \dots, f_k$ (typicky $k < m$). **Lineární regrese** hledá model $f(x) = \alpha_1f_1(x) + \dots + \alpha_kf_k(x)$, jehož koeficienty jsou přibližným řešením soustavy $f(x_i) = y_i$, $i = 1, \dots, m$, metodou nejmenších čtverců:
> $$
> \begin{pmatrix} f_1(x_1) & \cdots & f_k(x_1) \\ \vdots & & \vdots \\ f_1(x_m) & \cdots & f_k(x_m) \end{pmatrix}\begin{pmatrix} \alpha_1 \\ \vdots \\ \alpha_k \end{pmatrix} \approx \begin{pmatrix} y_1 \\ \vdots \\ y_m \end{pmatrix}, \qquad\text{tj. minimalizuje}\ \sum_{i=1}^{m}(f(x_i) - y_i)^2.
> $$

^def-linearni-regrese

> [!lidsky] Lidsky
> „Lineární“ znamená lineární v neznámých koeficientech $\alpha_i$, ne v $x$. Přímka ($f_1 = 1$, $f_2 = x$), parabola ($1, x, x^2$) i $a + b\sin x$ jsou lineární regrese. Řeší se normálními rovnicemi nebo přes QR.

> [!example] Příklad
> Přímka $y = q + kx$ přes body $(0; 1)$, $(1; 2)$, $(2; 2)$: matice o řádcích $(1\ \ x_i)$, $A^{\mathsf{T}}A = \begin{pmatrix} 3 & 3 \\ 3 & 5 \end{pmatrix}$, $A^{\mathsf{T}}\vec{y} = (5; 6)$, odtud $k = \frac{1}{2}$, $q = \frac{7}{6}$. Body na přímce neleží (interpolační přímka přes tři body neexistuje), ale součet čtverců odchylek $\frac{1}{6}$ je nejmenší možný. Nepříklad: $y = c\,e^{kx}$ lineární v $k$ není, viz níže.

> [!obrazek] Interpolace a regrese parabolou
> ![[lag21-interpolace-regrese.png]]
> *Vlevo modrá parabola $p(x) = 2 - 5x + 3x^2$ prochází přesně třemi oranžovými body (čtvercová soustava). Vpravo sedm oranžových naměřených bodů a modrá parabola z normálních rovnic; červené svislé úsečky jsou odchylky, jejichž součet čtverců je minimální.*

### Aplikace: kapacita kondenzátoru

Kondenzátor s kapacitou $C$ se vybíjí přes odpor $R = 100\ \mathrm{k\Omega}$. Napětí klesá podle $U(t) = U_0e^{-t/(RC)}$ a v časech $10$–$14\ \mathrm{s}$ bylo naměřeno:

| $t$ [s] | $10$ | $11$ | $12$ | $13$ | $14$ |
| --- | --- | --- | --- | --- | --- |
| $U$ [V] | $8{,}8$ | $8{,}0$ | $7{,}2$ | $6{,}5$ | $5{,}9$ |
| $\ln U$ | $2{,}17$ | $2{,}08$ | $1{,}97$ | $1{,}87$ | $1{,}77$ |

Otázky: jaké bylo napětí $U(0)$ a jaká je kapacita $C$? Model není lineární v neznámých $U_0$, $C$, ale po [[přirozený logaritmus|zlogaritmování]] je:
$$
\ln U(t) = \ln U_0 - \frac{1}{RC}\,t.
$$
To je přímka v proměnné $t$ s neznámými $\ln U_0$ a $-\frac{1}{RC}$. Ještě jeden trik: místo $t$ použijeme $s = t - 12$ (posun do středu měření), tj. model $\ln U = a + b\,s$, kde $a = \ln U(12)$ a $b = -\frac{1}{RC}$:
$$
A = \begin{pmatrix} 1 & -2 \\ 1 & -1 \\ 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{pmatrix}, \qquad A^{\mathsf{T}}A = \begin{pmatrix} 5 & 0 \\ 0 & 10 \end{pmatrix}, \qquad A^{\mathsf{T}}\vec{y} = \begin{pmatrix} 9{,}86 \\ -1{,}01 \end{pmatrix}.
$$
Normální rovnice jsou diagonální: $a = 1{,}972$, $b = -0{,}101$. Odtud
$$
C = \frac{1}{0{,}101 \cdot 10^5\ \Omega} \approx 9{,}9 \cdot 10^{-5}\ \mathrm{F} \approx 100\ \mathrm{\mu F}, \qquad \ln U(0) = a - 12b = 1{,}972 + 1{,}212 = 3{,}184,\ \ U(0) \approx 24\ \mathrm{V}.
$$

> [!obrazek] Vybíjení kondenzátoru
> ![[lag21-rc.png]]
> *Vlevo oranžově naměřená napětí, modře exponenciála $U(t) = 24{,}1\,e^{-0{,}101t}$ z regrese, zeleně odhad $U(0) \approx 24\ \mathrm{V}$ (extrapolace daleko mimo měřený úsek). Vpravo tatáž data po zlogaritmování: body leží téměř na modré přímce $\ln U = 1{,}972 - 0{,}101(t - 12)$.*

> [!pozor] Posunutí středu dělá sloupce kolmé
> Sloupce $(1; 1; 1; 1; 1)$ a $(-2; -1; 0; 1; 2)$ jsou kolmé, proto je $A^{\mathsf{T}}A$ diagonální a nic se neinvertuje. S původními časy $10, \dots, 14$ by vyšlo $A^{\mathsf{T}}A = \begin{pmatrix} 5 & 60 \\ 60 & 730 \end{pmatrix}$ a stejný výsledek po delším počítání.

> [!navic] Co se po zlogaritmování minimalizuje
> Regrese na $\ln U$ minimalizuje součet čtverců chyb v $\ln U$, tedy zhruba relativních chyb, ne $\sum(U(t_i) - U_i)^2$. Výsledek se proto mírně liší od nejlepší exponenciály v původních veličinách. Pro data s malým šumem je rozdíl zanedbatelný a výpočet je lineární, takže se to tak dělá běžně.

## §4 Ortogonální matice

> [!navic] Kapitola 13 je v poznámkách označena hvězdičkou
> Kapitola 13 (ortogonální diagonalizace) má v notes.pdf \*, takže k písemné zkoušce není potřeba. Pojmy jsou ale užitečné (robotika: rotace jsou ortogonální matice) a navazují na vše z kapitoly 12.

Lineární zobrazení zachovávají strukturu lineárního prostoru, zobrazení s determinantem $1$ navíc objemy a orientaci. Teď chceme zobrazení, která zachovávají i skalární součin, tedy délky a úhly. Pro zbytek přednášky pracujeme v $\mathbb{R}^n$ se standardním skalárním součinem; to není omezení, protože v [[ortonormální báze|ortonormální bázi]] je každý skalární součin standardní ([[věta o skalárním součinu v ortonormální bázi]]).

> [!definice] Definice · def. 13.1
> Matice $A \in \mathbb{R}^{n \times n}$ se nazývá **ortogonální**, jestliže $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ pro každé $\vec{x}, \vec{y} \in \mathbb{R}^n$. Obecně: [[regulární operátor]] $A: L \to L$ na prostoru se skalárním součinem nad $\mathbb{R}$ je **ortogonální**, jestliže $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{x}, \vec{y} \in L$.

^def-ortogonalni-matice

> [!lidsky] Lidsky
> Ortogonální matice nic nenatahuje ani nekřiví: zachová délky, úhly i kolmost. V rovině jsou to přesně otočení a zrcadlení kolem přímek počátkem. Název je trochu matoucí: sloupce nejsou jen ortogonální, ale ortonormální.

> [!example] Příklad
> [[matice otočení|Otočení]] $R_\alpha = \begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}$, zrcadlení $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, permutační matice jako $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $\frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$. Nepříklady: zkosení $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ($\Vert A\vec{e}_2\Vert = \sqrt{2} \ne 1$), $2E$ (zdvojnásobí délky), $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ (sloupce kolmé, ale délky $\sqrt{2}$).

> [!obrazek] Ortogonální a neortogonální zobrazení
> ![[lag21-ortogonalni.png]]
> *Šedá je jednotková kružnice, zelená její obraz, modrá a oranžová šipka obrazy $\vec{e}_1$ a $\vec{e}_2$ (sloupce matice). Otočení i zrcadlení kružnici zachovají a sloupce zůstanou kolmé a jednotkové; zkosení z kružnice udělá elipsu.*

> [!veta] Věta · věta 13.3
> Buď ==$A \in \mathbb{R}^{n \times n}$==. Následující výroky jsou **ekvivalentní**:
> 1. **$A$ je ortogonální**, tj. $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{x}, \vec{y}$;
> 2. **existují ortonormální báze $\mathcal{X}$, $\mathcal{Y}$ prostoru $\mathbb{R}^n$ takové, že $A = [\mathrm{id}]^{\mathcal{X} \to \mathcal{Y}}$**;
> 3. **$AA^{\mathsf{T}} = E$**;
> 4. **$A^{\mathsf{T}}A = E$**;
> 5. **$A^{-1} = A^{\mathsf{T}}$**.
> > [!note]- Důkaz
> > **(3) ⇔ (4) ⇔ (5):** $A^{\mathsf{T}}A = E$ říká, že $A^{\mathsf{T}}$ je levá inverze, a u čtvercové matice je pak i pravou inverzí ([[inverzní matice]]); obráceně (5) dá (3) i (4) dosazením.
> > **(1) ⇒ (2):** Buď $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ sloupce $A$, tj. $\vec{x}_i = A\vec{e}_i$. Pak $A = [\mathrm{id}]^{\mathcal{X} \to \mathcal{E}}$ a $\mathcal{X}$ je ortonormální: $\langle\vec{x}_i\vert\vec{x}_j\rangle = \langle A\vec{e}_i\vert A\vec{e}_j\rangle = \langle\vec{e}_i\vert\vec{e}_j\rangle = \delta_{ij}$. Stačí vzít $\mathcal{Y} = \mathcal{E}$.
> > **(2) ⇒ (5):** $A = [\mathrm{id}]^{\mathcal{X} \to \mathcal{Y}}$ a $A^{-1} = [\mathrm{id}]^{\mathcal{Y} \to \mathcal{X}}$. Souřadnice v ortonormální bázi jsou skalární součiny ([[věta o souřadnicích v ortogonální bázi|věta 12.26]]), proto
> > $$
> > [A]_{ij} = [\vec{x}_j]^{\mathcal{Y}}_i = \langle\vec{y}_i\vert\vec{x}_j\rangle = \langle\vec{x}_j\vert\vec{y}_i\rangle = [\vec{y}_i]^{\mathcal{X}}_j = [A^{-1}]_{ji},
> > $$
> > tedy $A^{-1} = A^{\mathsf{T}}$.
> > **(4) ⇒ (1):** $\langle A\vec{x}\vert A\vec{y}\rangle = (A\vec{x})^{\mathsf{T}}A\vec{y} = \vec{x}^{\mathsf{T}}A^{\mathsf{T}}A\vec{y} = \vec{x}^{\mathsf{T}}\vec{y} = \langle\vec{x}\vert\vec{y}\rangle$.

^veta-ortogonalni-matice

> [!lidsky] Lidsky
> Prakticky: matice je ortogonální, právě když má **ortonormální sloupce** (a pak i řádky). Test: spočítej $A^{\mathsf{T}}A$ a podívej se, jestli vyjde $E$. Bonus: inverzi máš zadarmo, je to transpozice. Matice přechodu mezi dvěma ortonormálními bázemi je vždy ortogonální.

> [!example] Příklad
> $A = \frac{1}{3}\begin{pmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{pmatrix}$: sloupce mají délku $\frac{1}{3}\sqrt{1 + 4 + 4} = 1$ a $\langle\vec{a}_1\vert\vec{a}_2\rangle = \frac{1}{9}(2 + 2 - 4) = 0$, podobně ostatní dvojice. Je ortogonální a $A^{-1} = A^{\mathsf{T}} = A$ (je navíc symetrická).

> [!navic] Izometrie a shodná zobrazení · pozn. 13.2
> Lineární zobrazení $A: V \to W$ s $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ se nazývá **izometrie**. Je vždy prosté, ale nemusí být na (vnoření $\mathbb{R}^2$ do $\mathbb{R}^3$). Pro $V = W$ konečné dimenze je prostota totéž co regularita, takže předpoklad regularity v def. 13.1 je pro matice zbytečný. Shodná zobrazení ze střední školy jsou izometrie afinních prostorů, které nemusí zachovat počátek (posunutí). Nad $\mathbb{C}$ se místo ortogonálních říká **unitární** matice a $A^{\mathsf{T}}$ se nahradí hermitovsky sdruženou $A^{*}$.

> [!veta] Tvrzení · pozn. 13.5
> ==Je-li $A \in \mathbb{R}^{n \times n}$ ortogonální==, pak **$\det A \in \{1, -1\}$**.
> > [!note]- Důkaz
> > Z $A^{\mathsf{T}}A = E$, [[věta o determinantu součinu|multiplikativity determinantu]] a [[determinant transponované matice|$\det A^{\mathsf{T}} = \det A$]]: $1 = \det E = \det A^{\mathsf{T}}\det A = (\det A)^2$.

^veta-det-ortogonalni

> [!lidsky] Lidsky
> Ortogonální zobrazení nemění objem ([[geometrický význam determinantu|$\vert\det\vert$ = změna objemu]]). Znaménko rozliší dvě poloviny: $\det = 1$ jsou **speciální ortogonální** (rotace, zachovají orientaci), $\det = -1$ orientaci převracejí (zrcadlení).

> [!example] Příklad
> $\det R_\alpha = \cos^2\alpha + \sin^2\alpha = 1$, $\det\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = -1$. Obrácení neplatí: $\begin{pmatrix} 2 & 0 \\ 0 & \frac{1}{2} \end{pmatrix}$ má $\det = 1$, ale ortogonální není ($\Vert A\vec{e}_1\Vert = 2$).

> [!veta] Tvrzení · cvičení 13.6
> ==Jsou-li $A, B \in \mathbb{R}^{n \times n}$ ortogonální==, pak **$AB$ i $A^{-1}$ jsou ortogonální**. Ortogonální matice tedy tvoří [[podgrupa|podgrupu]] grupy regulárních matic $\mathrm{GL}(n, \mathbb{R})$ vzhledem k násobení, **ortogonální grupu** $O(n)$ (značí se také $O_n$). **Lineární podprostor $\mathbb{R}^{n \times n}$ netvoří**: součet ortogonálních matic ortogonální být nemusí.
> > [!note]- Důkaz
> > $(AB)^{\mathsf{T}}(AB) = B^{\mathsf{T}}A^{\mathsf{T}}AB = B^{\mathsf{T}}EB = E$ ([[transpozice součinu matic]]). $(A^{-1})^{\mathsf{T}}A^{-1} = (A^{\mathsf{T}})^{\mathsf{T}}A^{\mathsf{T}} = AA^{\mathsf{T}} = E$. Protipříklad pro součet: $E + E = 2E$ a $(2E)^{\mathsf{T}}(2E) = 4E \ne E$; navíc nulová matice ortogonální není.

^veta-ortogonalni-grupa

> [!lidsky] Lidsky
> Složit dvě zobrazení, která nic nedeformují, dá zase zobrazení, které nic nedeformuje, a vrátit ho zpátky taky. Sečíst je ale smysl nedává: součet dvou otočení obecně délky mění.

> [!example] Příklad
> $R_\alpha R_\beta = R_{\alpha + \beta}$ (složení otočení je otočení), $R_\alpha^{-1} = R_{-\alpha} = R_\alpha^{\mathsf{T}}$. Ale $R_{90°} + R_{90°}^{\mathsf{T}} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} + \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = 0$, nulová matice.

## §5 Symetrické matice a ortogonální diagonalizace

Z kapitoly 11: báze z vlastních vektorů jsou prima. Z kapitoly 12: ortonormální báze jsou prima. Které matice mají obojí naráz, ortonormální bázi z vlastních vektorů? Odpověď: přesně [[symetrická matice|symetrické]] ($A = A^{\mathsf{T}}$).

> [!veta] Tvrzení · cvičení 13.7
> ==Matice $A \in \mathbb{R}^{n \times n}$== je **symetrická, právě když $\langle\vec{x}\vert A\vec{y}\rangle = \langle A\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{x}, \vec{y} \in \mathbb{R}^n$.**
> > [!note]- Důkaz
> > $\langle A\vec{x}\vert\vec{y}\rangle = (A\vec{x})^{\mathsf{T}}\vec{y} = \vec{x}^{\mathsf{T}}A^{\mathsf{T}}\vec{y}$ a $\langle\vec{x}\vert A\vec{y}\rangle = \vec{x}^{\mathsf{T}}A\vec{y}$. Pro $A = A^{\mathsf{T}}$ se rovnají. Naopak dosazením $\vec{x} = \vec{e}_i$, $\vec{y} = \vec{e}_j$ vyjde $a_{ij} = \vec{e}_i^{\mathsf{T}}A\vec{e}_j = \vec{e}_i^{\mathsf{T}}A^{\mathsf{T}}\vec{e}_j = a_{ji}$.

^veta-symetricka-skalarni

> [!lidsky] Lidsky
> Symetrickou matici můžeš ve skalárním součinu „přehodit“ z jednoho vektoru na druhý. Operátorům s touto vlastností se říká **samosdružené** (pozn. 13.9); v ortonormální bázi mají symetrickou matici.

> [!example] Příklad
> $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, $\vec{x} = (1; 0)$, $\vec{y} = (0; 1)$: $\langle\vec{x}\vert A\vec{y}\rangle = \langle(1; 0)\vert(1; 2)\rangle = 1$ a $\langle A\vec{x}\vert\vec{y}\rangle = \langle(2; 1)\vert(0; 1)\rangle = 1$. Pro nesymetrickou $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ vyjde $1$ a $0$.

> [!veta] Tvrzení (kolmost vlastních vektorů)
> ==Buď $A \in \mathbb{R}^{n \times n}$ symetrická, $A\vec{x} = \lambda\vec{x}$, $A\vec{y} = \mu\vec{y}$ a $\lambda \ne \mu$.== Pak **$\vec{x} \perp \vec{y}$**.
> > [!note]- Důkaz
> > Podle předchozího tvrzení
> > $$
> > \lambda\langle\vec{x}\vert\vec{y}\rangle = \langle\lambda\vec{x}\vert\vec{y}\rangle = \langle A\vec{x}\vert\vec{y}\rangle = \langle\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\mu\vec{y}\rangle = \mu\langle\vec{x}\vert\vec{y}\rangle,
> > $$
> > tedy $(\lambda - \mu)\langle\vec{x}\vert\vec{y}\rangle = 0$, a protože $\lambda - \mu \ne 0$, je $\langle\vec{x}\vert\vec{y}\rangle = 0$.

^veta-kolmost-vlastnich-vektoru

> [!lidsky] Lidsky
> U obecné matice jsou [[vlastní vektor|vlastní vektory]] k různým vlastním číslům jen [[věta o lineární nezávislosti vlastních vektorů|lineárně nezávislé]]. U symetrické jsou rovnou kolmé, takže je stačí znormovat a ortonormální báze je hotová (G–S je potřeba jen uvnitř vlastního podprostoru dimenze $\ge 2$).

> [!example] Příklad
> $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: $\lambda = 3$ s $(1; 1)$, $\mu = 1$ s $(1; -1)$, kolmé. Nesymetrická $\begin{pmatrix} 3 & 0 \\ 1 & 2 \end{pmatrix}$ má vlastní vektory $(1; 1)$ ($\lambda = 3$) a $(0; 1)$ ($\lambda = 2$), které kolmé nejsou.

> [!veta] Věta (spektrální věta) · věta 13.11
> ==Pro každou symetrickou matici $A \in \mathbb{R}^{n \times n}$== **existuje ortonormální báze $\mathbb{R}^n$ tvořená vlastními vektory $A$**. Matice $A$ je tedy **[[diagonalizovatelná matice|diagonalizovatelná]] a všechna její vlastní čísla jsou reálná**. Naopak (cvičení 13.14): má-li reálná matice ortonormální bázi z vlastních vektorů s reálnými vlastními čísly, je symetrická.
> > [!note]- Náznak důkazu (indukcí podle $n$)
> > Pro $n = 1$ triviální. Nad $\mathbb{C}$ má $A$ vlastní číslo $\lambda$ s vlastním vektorem $\vec{x} \in \mathbb{C}^n$. **$\lambda$ je reálné:** s hermitovským sdružením $\vec{x}^{*} = \bar{\vec{x}}^{\mathsf{T}}$ a $A^{*} = A$ (reálná symetrická) je $\lambda\vec{x}^{*}\vec{x} = \vec{x}^{*}A\vec{x} = (A\vec{x})^{*}\vec{x} = \bar{\lambda}\vec{x}^{*}\vec{x}$ a $\vec{x}^{*}\vec{x} > 0$, takže $\lambda = \bar{\lambda}$. **Vlastní vektor jde volit reálný:** sdružením $A\bar{\vec{x}} = \lambda\bar{\vec{x}}$, takže reálný vektor $\vec{x} + \bar{\vec{x}}$ (nebo $\mathrm{i}(\vec{x} - \bar{\vec{x}})$, je-li první nulový) je vlastní. **Invariance:** $V = \{\vec{x}\}^\perp$ se zobrazí do sebe, neboť pro $\vec{y} \in V$ je $\langle\vec{x}\vert A\vec{y}\rangle = \langle A\vec{x}\vert\vec{y}\rangle = \lambda\langle\vec{x}\vert\vec{y}\rangle = 0$. Podle indukčního předpokladu má $A$ zúžená na $V$ (dimenze $n - 1$) ortonormální bázi z vlastních vektorů; přidáním $\frac{\vec{x}}{\Vert\vec{x}\Vert}$ vznikne ortonormální báze $\mathbb{R}^n$.
> > Opačný směr: $A = UDU^{\mathsf{T}}$ a $A^{\mathsf{T}} = (U^{\mathsf{T}})^{\mathsf{T}}D^{\mathsf{T}}U^{\mathsf{T}} = UDU^{\mathsf{T}} = A$.

^veta-spektralni

> [!lidsky] Lidsky
> Symetrická matice v nějakých kolmých směrech jen natahuje nebo zkracuje (případně převrací), nic neotáčí ani nezkosí. Problémy obecných matic, tedy komplexní vlastní čísla a nediagonalizovatelnost (Jordanovy buňky), u symetrických nenastanou.

> [!example] Příklad
> $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ (symetrická): vlastní čísla $\pm 1$ s kolmými vektory $(1; 1)$, $(1; -1)$. Srovnej s nesymetrickou $R_{90°} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$: [[charakteristický polynom]] $\lambda^2 + 1$ nemá reálné kořeny. A $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ diagonalizovatelná není vůbec.

> [!definice] Ortogonální diagonalizace · pozn. 13.13
> Matice $A \in \mathbb{R}^{n \times n}$ je **ortogonálně diagonalizovatelná**, jestliže existují ortogonální matice $U$ a diagonální matice $D$ takové, že $A = UDU^{\mathsf{T}}$, ekvivalentně $D = U^{\mathsf{T}}AU$. Sloupce $U = [\mathrm{id}]^{\mathcal{X} \to \mathcal{E}}$ jsou ortonormální báze $\mathcal{X}$ z vlastních vektorů a $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ má na diagonále příslušná vlastní čísla. Podle spektrální věty je ortogonálně diagonalizovatelná každá symetrická matice.

^def-ortogonalni-diagonalizace

> [!lidsky] Lidsky
> Obyčejná diagonalizace $A = TDT^{-1}$, jen místo obecné matice vlastních vektorů $T$ je ortogonální $U$, takže místo inverze stačí transpozice. Postup: vlastní čísla, vlastní vektory, znormovat (u násobného vlastního čísla G–S uvnitř vlastního podprostoru), dát do sloupců.

> [!example] Příklad
> $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: $\det(A - \lambda E) = (2 - \lambda)^2 - 1$, $\lambda_1 = 3$, $\lambda_2 = 1$, vlastní vektory $(1; 1)$, $(1; -1)$. Po znormování
> $$
> U = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad A = U\begin{pmatrix} 3 & 0 \\ 0 & 1 \end{pmatrix}U^{\mathsf{T}}.
> $$
> Kontrola: $UDU^{\mathsf{T}} = \frac{1}{2}\begin{pmatrix} 3 & 1 \\ 3 & -1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} = \frac{1}{2}\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix} = A$.

> [!obrazek] Věta o hlavních osách
> ![[lag21-hlavni-osy.png]]
> *Symetrická $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ zobrazí šedou jednotkovou kružnici na zelenou elipsu. Její hlavní poloosy leží ve směrech kolmých vlastních vektorů: modře $\vec{u}_1 = \frac{1}{\sqrt{2}}(1; 1)$ natažený na trojnásobek ($\lambda = 3$), oranžově $\vec{u}_2 = \frac{1}{\sqrt{2}}(1; -1)$ beze změny ($\lambda = 1$).*

> [!navic] Kde se symetrické matice objevují · pozn. 13.10, 13.16
> Symetrické matice popisují kvadratické formy $\vec{x}^{\mathsf{T}}A\vec{x}$ a kvadriky (elipsy, hyperboly, elipsoidy), Hessovu matici druhých derivací (minimum funkce více proměnných: gradient nula a Hessova matice [[pozitivně definitní matice|pozitivně definitní]]), adjacenční matice grafů a kvantovou fyziku. S ortogonální diagonalizací teď jde dokázat i těžší směr [[spektrální kritérium|spektrálního kritéria]] (cvičení 13.12): v ortonormální bázi z vlastních vektorů je $\vec{x}^{\mathsf{T}}A\vec{x} = \sum\lambda_i\alpha_i^2$, což je kladné pro všechna $\vec{\alpha} \ne \vec{0}$, právě když jsou všechna $\lambda_i > 0$.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že $P = A(A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$ splňuje $P^{\mathsf{T}} = P$ a $P^2 = P$.
> **$P^{\mathsf{T}}$:** $A((A^{\mathsf{T}}A)^{-1})^{\mathsf{T}}A^{\mathsf{T}} = P$, protože $A^{\mathsf{T}}A$ je **symetrická**, a tedy i její inverze. **$P^2$:** $A(A^{\mathsf{T}}A)^{-1}\underbrace{A^{\mathsf{T}}A(A^{\mathsf{T}}A)^{-1}}_{E}A^{\mathsf{T}} = P$.

> [!karta|02]- Dokaž, že matice s $P^2 = P = P^{\mathsf{T}}$ je maticí ortogonální projekce na $\operatorname{im}P$.
> $P\vec{x} \in \operatorname{im}P$ a pro každé $P\vec{y} \in \operatorname{im}P$: $\langle P\vec{y}\vert\vec{x} - P\vec{x}\rangle = \vec{y}^{\mathsf{T}}P^{\mathsf{T}}(E - P)\vec{x} = \vec{y}^{\mathsf{T}}(P - P^2)\vec{x} = 0$. Tedy **$\vec{x} - P\vec{x} \perp \operatorname{im}P$**, což je definice ortogonální projekce.

> [!karta|03]- Proč je v QR rozkladu matice $R$ horní trojúhelníková a co je na její diagonále?
> Gram–Schmidt bere sloupce postupně, takže **$\vec{x}_j \in \operatorname{span}\{\vec{z}_1, \dots, \vec{z}_j\}$** a $r_{ij} = \langle\vec{z}_i\vert\vec{x}_j\rangle = 0$ pro $i > j$. Na diagonále $r_{jj} = \langle\vec{z}_j\vert\vec{x}_j\rangle = \Vert\vec{y}_j\Vert > 0$ (**délky vektorů z G–S před normováním**).

> [!karta|04]- Proč pro $Q \in \mathbb{R}^{m \times n}$ s ortonormálními sloupci platí $Q^{\mathsf{T}}Q = E$, ale pro $m > n$ ne $QQ^{\mathsf{T}} = E$? Co je $QQ^{\mathsf{T}}$?
> $Q^{\mathsf{T}}Q$ je **Gramova matice sloupců** $= (\langle\vec{z}_i\vert\vec{z}_j\rangle) = E_n$. $QQ^{\mathsf{T}} = Q(Q^{\mathsf{T}}Q)^{-1}Q^{\mathsf{T}}$ je **matice ortogonální projekce na $\operatorname{im}Q$**, dimenze $n < m$, takže to není $E_m$ (má hodnost $n$).

> [!karta|05]- Odvoď z normálních rovnic, že při $A = QR$ je přibližné řešení $A\vec{x} = \vec{b}$ dáno $R\vec{x} = Q^{\mathsf{T}}\vec{b}$. Proč smíš krátit $R^{\mathsf{T}}$?
> $A^{\mathsf{T}}A\vec{x} = A^{\mathsf{T}}\vec{b}$ $\Rightarrow$ $R^{\mathsf{T}}Q^{\mathsf{T}}QR\vec{x} = R^{\mathsf{T}}Q^{\mathsf{T}}\vec{b}$ a **$Q^{\mathsf{T}}Q = E$**: $R^{\mathsf{T}}R\vec{x} = R^{\mathsf{T}}Q^{\mathsf{T}}\vec{b}$. $R$ je trojúhelníková s **kladnou diagonálou**, tedy regulární, a vynásobením $(R^{\mathsf{T}})^{-1}$ zleva vyjde $R\vec{x} = Q^{\mathsf{T}}\vec{b}$.

> [!karta|06]- Čím se liší interpolace a regrese (počet bodů a parametrů, existence přesného řešení)?
> **Interpolace:** $n + 1$ bodů, $n + 1$ koeficientů, čtvercová regulární soustava, křivka **projde všemi body přesně**. **Regrese:** víc bodů než parametrů, soustava obvykle nemá řešení, hledá se **přibližné řešení nejmenšími čtverci** (minimální součet čtverců odchylek).

> [!karta|07]- Proč je proložení parabolou $y = \alpha + \beta x + \gamma x^2$ úloha pro lineární algebru, když $x^2$ není lineární?
> Neznámé jsou **koeficienty $\alpha, \beta, \gamma$** a na nich závisí $y$ lineárně; $x_i$ jsou dosazená čísla. Každý bod dá **lineární rovnici** s řádkem $(1\ \ x_i\ \ x_i^2)$.

> [!karta|08]- Jak převedeš model $U(t) = U_0e^{-t/(RC)}$ na lineární regresi a co se pak vlastně minimalizuje?
> **Zlogaritmuj:** $\ln U = \ln U_0 - \frac{1}{RC}t$ je přímka s neznámými $\ln U_0$ a $-\frac{1}{RC}$. Minimalizuje se **součet čtverců chyb v $\ln U$** (zhruba relativních), ne v $U$, takže výsledek se mírně liší od nejlepší exponenciály.

> [!karta|09]- Proč se při regresi přímkou vyplatí posunout $t$ do středu měření ($s = t - \bar{t}$)?
> Sloupec jedniček a sloupec $s_i$ jsou pak **kolmé** ($\sum s_i = 0$), takže $A^{\mathsf{T}}A$ je **diagonální** a normální rovnice se vyřeší dělením: $a = \frac{\sum y_i}{m}$, $b = \frac{\sum s_iy_i}{\sum s_i^2}$.

> [!karta|10]- Dokaž, že z $A^{\mathsf{T}}A = E$ plyne, že $A$ zachovává skalární součin.
> $\langle A\vec{x}\vert A\vec{y}\rangle = (A\vec{x})^{\mathsf{T}}A\vec{y} = \vec{x}^{\mathsf{T}}\mathbf{A^{\mathsf{T}}A}\vec{y} = \vec{x}^{\mathsf{T}}\vec{y} = \langle\vec{x}\vert\vec{y}\rangle$.

> [!karta|11]- Dokaž, že sloupce ortogonální matice tvoří ortonormální bázi $\mathbb{R}^n$.
> Sloupce jsou $\vec{x}_i = A\vec{e}_i$, takže **$\langle\vec{x}_i\vert\vec{x}_j\rangle = \langle A\vec{e}_i\vert A\vec{e}_j\rangle = \langle\vec{e}_i\vert\vec{e}_j\rangle = \delta_{ij}$**. $n$ ortonormálních vektorů v $\mathbb{R}^n$ je báze.

> [!karta|12]- Dokaž, že ortogonální matice má $\det A = \pm 1$. Platí obrácení?
> $1 = \det E = \det(A^{\mathsf{T}}A) = \det A^{\mathsf{T}}\det A = (\det A)^2$. **Obrácení neplatí:** $\operatorname{diag}(2, \frac{1}{2})$ má $\det = 1$, ale natahuje $\vec{e}_1$ na délku $2$.

> [!karta|13]- Dokaž, že součin i inverze ortogonálních matic jsou ortogonální. Proč netvoří lineární podprostor?
> $(AB)^{\mathsf{T}}AB = B^{\mathsf{T}}A^{\mathsf{T}}AB = B^{\mathsf{T}}B = E$; $(A^{-1})^{\mathsf{T}}A^{-1} = AA^{\mathsf{T}} = E$ (protože $A^{-1} = A^{\mathsf{T}}$). **Podprostor ne:** nulová matice není ortogonální a $E + E = 2E$ dá $(2E)^{\mathsf{T}}2E = 4E$.

> [!karta|14]- Dokaž, že vlastní vektory symetrické matice k různým vlastním číslům jsou kolmé.
> $\lambda\langle\vec{x}\vert\vec{y}\rangle = \langle A\vec{x}\vert\vec{y}\rangle = \langle\vec{x}\vert A\vec{y}\rangle = \mu\langle\vec{x}\vert\vec{y}\rangle$ (**přehození $A$ díky symetrii**), tedy $(\lambda - \mu)\langle\vec{x}\vert\vec{y}\rangle = 0$ a z $\lambda \ne \mu$ plyne $\langle\vec{x}\vert\vec{y}\rangle = 0$.

> [!karta|15]- Dokaž, že $A$ je symetrická, právě když $\langle\vec{x}\vert A\vec{y}\rangle = \langle A\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{x}, \vec{y}$.
> $\langle A\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}A^{\mathsf{T}}\vec{y}$, $\langle\vec{x}\vert A\vec{y}\rangle = \vec{x}^{\mathsf{T}}A\vec{y}$: pro $A = A^{\mathsf{T}}$ stejné. Naopak **dosaď $\vec{e}_i, \vec{e}_j$**: $a_{ij} = \vec{e}_i^{\mathsf{T}}A\vec{e}_j = \vec{e}_i^{\mathsf{T}}A^{\mathsf{T}}\vec{e}_j = a_{ji}$.

> [!karta|16]- Proč je každá matice tvaru $A = UDU^{\mathsf{T}}$ s ortogonální $U$ a diagonální $D$ symetrická?
> $A^{\mathsf{T}} = (U^{\mathsf{T}})^{\mathsf{T}}D^{\mathsf{T}}U^{\mathsf{T}} = UDU^{\mathsf{T}} = A$, protože **$D^{\mathsf{T}} = D$**. Ortonormální bázi z vlastních vektorů s reálnými vlastními čísly tedy mají **přesně** symetrické matice.

### Příklady na procvičení

> [!priklad|17]- Spočti matici ortogonální projekce na $V = \operatorname{span}\{(1; 1; 0), (0; 1; 1)\}$ a promítni $\vec{e}_1$. Co si všimneš ve srovnání s §1?
> $A^{\mathsf{T}}A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, inverze $\frac{1}{3}\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, **$P = \frac{1}{3}\begin{pmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$**, $P\vec{e}_1 = \frac{1}{3}(2; 1; -1)$. Je to **stejná matice jako v §1**: $(1; 3; 2) = (1; 1; 0) + 2(0; 1; 1)$, je to tatáž rovina, jen jiná báze. $P$ na volbě báze nezávisí.

> [!priklad|18]- Najdi QR rozklad matice $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \\ 0 & 1 \end{pmatrix}$.
> $\vec{y}_1 = (1; 1; 0)$, $\vec{z}_1 = \frac{1}{\sqrt{2}}(1; 1; 0)$. $\vec{y}_2 = (1; 0; 1) - \frac{1}{2}(1; 1; 0) = \frac{1}{2}(1; -1; 2)$, $\vec{z}_2 = \frac{1}{\sqrt{6}}(1; -1; 2)$. $r_{11} = \sqrt{2}$, $r_{12} = \langle\vec{z}_1\vert\vec{x}_2\rangle = \frac{1}{\sqrt{2}}$, $r_{22} = \langle\vec{z}_2\vert\vec{x}_2\rangle = \frac{3}{\sqrt{6}} = \frac{\sqrt{6}}{2}$. **$Q = \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{6}} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{6}} \\ 0 & \frac{2}{\sqrt{6}} \end{pmatrix}$, $R = \begin{pmatrix} \sqrt{2} & \frac{\sqrt{2}}{2} \\ 0 & \frac{\sqrt{6}}{2} \end{pmatrix}$.**

> [!priklad|19]- Vyřeš metodou nejmenších čtverců $A\vec{x} = (1; 2; 3)$ pro $A$ z předchozí kartičky pomocí $R\vec{x} = Q^{\mathsf{T}}\vec{b}$.
> $Q^{\mathsf{T}}\vec{b} = \left(\frac{3}{\sqrt{2}}; \frac{1 - 2 + 6}{\sqrt{6}}\right) = \left(\frac{3}{\sqrt{2}}; \frac{5}{\sqrt{6}}\right)$. Zdola: $\frac{\sqrt{6}}{2}x_2 = \frac{5}{\sqrt{6}}$, $x_2 = \frac{5}{3}$; $\sqrt{2}x_1 + \frac{1}{\sqrt{2}} \cdot \frac{5}{3} = \frac{3}{\sqrt{2}}$, $2x_1 = 3 - \frac{5}{3}$, $x_1 = \frac{2}{3}$. **$\vec{x} = (\frac{2}{3}; \frac{5}{3})$**; chyba $\vec{b} - A\vec{x} = \frac{4}{3}(-1; 1; 1)$ je kolmá na oba sloupce.

> [!priklad|20]- Najdi polynom stupně nejvýše $2$ procházející body $(0; 1)$, $(1; 2)$, $(2; 7)$.
> $p(x) = \alpha + \beta x + \gamma x^2$: $\alpha = 1$, $\alpha + \beta + \gamma = 2$, $\alpha + 2\beta + 4\gamma = 7$. Tedy $\beta + \gamma = 1$, $2\beta + 4\gamma = 6$, odtud $\gamma = 2$, $\beta = -1$. **$p(x) = 1 - x + 2x^2$**; kontrola $p(2) = 1 - 2 + 8 = 7$.

> [!priklad|21]- Proložte body $(0; 1)$, $(1; e)$, $(2; e^3)$ funkcí $y = c\,e^{kt}$ (regrese po zlogaritmování).
> $\ln y = \ln c + kt$, data $\ln y = 0, 1, 3$. Posun $s = t - 1 = -1, 0, 1$: $a = \frac{0 + 1 + 3}{3} = \frac{4}{3}$, $k = \frac{-0 + 0 + 3}{2} = \frac{3}{2}$. $\ln c = a - k \cdot 1 = -\frac{1}{6}$. **$y = e^{-1/6}e^{1{,}5t} \approx 0{,}85\,e^{1{,}5t}$.**

> [!priklad|22]- Je $A = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ ortogonální? Je to otočení, nebo zrcadlení?
> $A^{\mathsf{T}}A = \frac{1}{2}\begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} = E$, **je ortogonální**. $\det A = \frac{1}{2}(-1 - 1) = -1$, **zrcadlení** (osa ve směru vlastního vektoru k $\lambda = 1$, tj. $(1 + \sqrt{2}; 1)$, přímka pod úhlem $22{,}5°$).

> [!priklad|23]- Ortogonálně diagonalizuj $A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix}$.
> $\lambda^2 - 7\lambda + 6 = 0$: $\lambda_1 = 6$, $\lambda_2 = 1$. Vlastní vektory $(2; 1)$ a $(1; -2)$, kolmé. **$U = \frac{1}{\sqrt{5}}\begin{pmatrix} 2 & 1 \\ 1 & -2 \end{pmatrix}$, $D = \operatorname{diag}(6, 1)$, $A = UDU^{\mathsf{T}}$.** Obě vlastní čísla kladná, $A$ je i pozitivně definitní.

---
← [[LAG 20 – Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců|4. 12. 2026 Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců]] · [[LAG 22 – Spektrální rozklad a singulární rozklad|11. 12. 2026 Spektrální rozklad a singulární rozklad]] →

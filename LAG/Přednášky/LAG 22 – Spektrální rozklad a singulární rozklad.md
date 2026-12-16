---
predmet: LAG
prednaska: 22
datum: 2026-12-11
zdroj: "notes.pdf, kap. 13.1–13.2, pozn. 13.13–13.23"
tags: [prednaska, LAG]
---

# LAG 22 – Spektrální rozklad a singulární rozklad

*Přednáška 22 · pátek 11. 12. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, kap. 13 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `ortogonální a symetrické matice (shrnutí)` `A = UDUᵀ geometricky` `D = UᵀAU` `xᵀy a xyᵀ` `vnější součin` `matice hodnosti 1` `AB = Σ aₖbₖᵀ` `projekce na přímku uuᵀ` `spektrální rozklad A = Σ λᵢuᵢuᵢᵀ` `Aᵏ = Σ λᵢᵏPᵢ` `obdélníková diagonální matice` `singulární rozklad A = UΣVᵀ` `σᵢ = √λᵢ(AᵀA)` `Avᵢ = σᵢuᵢ` `dyadický rozvoj` `SVD zkosení`

V [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice|LAG 21]] jsme dokázali [[spektrální věta pro symetrické matice|spektrální větu]]: symetrická matice má ortonormální bázi z vlastních vektorů, tedy $A = UDU^{\mathsf{T}}$. Dnes ten rozklad přečteme dvakrát: geometricky (otoč, natáhni, otoč zpět) a algebraicky jako součet matic hodnosti 1 (spektrální rozklad). K tomu potřebujeme druhý způsob násobení vektorů, sloupec krát řádek. Nakonec rozklad zobecníme na libovolnou, i obdélníkovou matici: singulární rozklad $A = U\Sigma V^{\mathsf{T}}$ má místo jedné ortonormální báze dvě.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| $A = UDU^{\mathsf{T}}$ geometricky | $U^{\mathsf{T}}$ otočí vlastní vektory na osy, $D$ natáhne, $U$ otočí zpět | kružnice $\mapsto$ elipsa |
| vnější součin | $\vec{x}\vec{y}^{\mathsf{T}} = (x_iy_j)_{ij}$, sloupec krát řádek | $\begin{pmatrix} 1 \\ 2 \end{pmatrix}(3\ 4) = \begin{pmatrix} 3 & 4 \\ 6 & 8 \end{pmatrix}$ |
| matice hodnosti 1 | $\vec{x}, \vec{y} \ne \vec{o}$ $\Rightarrow$ $\operatorname{rank}\vec{x}\vec{y}^{\mathsf{T}} = 1$ a každá taková je $\vec{x}\vec{y}^{\mathsf{T}}$ | $\vec{e}_i\vec{e}_j^{\mathsf{T}}$ |
| součin jako součet vnějších součinů | $AB = \sum_k\vec{a}_k\vec{b}_k^{\mathsf{T}}$ (sloupce $A$, řádky $B$) | $2 \times 2$ = dvě vrstvy |
| matice projekce na přímku | $\Vert\vec{u}\Vert = 1$: $\vec{u}\vec{u}^{\mathsf{T}}\vec{x} = \langle\vec{u}\vert\vec{x}\rangle\vec{u}$ | $\frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ |
| spektrální rozklad | $A = \sum\lambda_i\vec{u}_i\vec{u}_i^{\mathsf{T}} = \sum\lambda_iP_i$ | $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} = 1P_1 + 3P_2$ |
| obdélníková diagonální matice | $a_{ij} = 0$ pro $i \ne j$, $\operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r)$ | $\begin{pmatrix} \sqrt{3} & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$ |
| singulární rozklad | $A = U\Sigma V^{\mathsf{T}}$, $U$, $V$ ortogonální, $A\vec{v}_i = \sigma_i\vec{u}_i$ | zkosení: $\sigma = 1{,}618;\ 0{,}618$ |
| singulární hodnoty | $\sigma_i = \sqrt{\lambda_i}$, $\lambda_i > 0$ vlastní čísla $A^{\mathsf{T}}A$ | $\sqrt{3}$, $1$ |
| dyadický rozvoj | $A = \sum_{i=1}^{r}\sigma_i\vec{u}_i\vec{v}_i^{\mathsf{T}}$ | součet $r$ matic hodnosti 1 |

## §1 Shrnutí: ortogonální a symetrické matice

> [!navic] Kapitola 13 je v poznámkách označena hvězdičkou
> K písemné zkoušce není potřeba. Singulární rozklad je ale jeden z nejpoužívanějších výsledků lineární algebry v praxi (komprese dat, metoda hlavních komponent, numerika, robotika).

> [!navic] Z minula · věta 13.3, věta 13.11
> Matice $A \in \mathbb{R}^{n \times n}$ je [[ortogonální matice|ortogonální]], splňuje-li kteroukoli z ekvivalentních podmínek ([[věta o charakterizaci ortogonálních matic]]):
> 1. $\langle A\vec{x}\vert A\vec{y}\rangle = \langle\vec{x}\vert\vec{y}\rangle$ pro všechna $\vec{x}, \vec{y} \in \mathbb{R}^n$;
> 2. $A = [\mathrm{id}]^{\mathcal{X} \to \mathcal{Y}}$ pro nějaké [[ortonormální báze]] $\mathcal{X}$, $\mathcal{Y}$;
> 3. $A^{\mathsf{T}}A = E$, tj. sloupce $A$ tvoří ortonormální bázi $\mathbb{R}^n$;
> 4. $AA^{\mathsf{T}} = E$, tj. řádky $A$ tvoří ortonormální bázi $\mathbb{R}^n$;
> 5. $A$ je regulární a $A^{-1} = A^{\mathsf{T}}$.
>
> [[symetrická matice|Symetrická]] matice ($A = A^{\mathsf{T}}$, tj. $a_{ij} = a_{ji}$) má podle spektrální věty ortonormální bázi $\mathcal{U} = (\vec{u}_1, \dots, \vec{u}_n)$ z [[vlastní vektor|vlastních vektorů]], takže $A = UDU^{\mathsf{T}}$ ([[ortogonální diagonalizace]]) s $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ a $U = (\vec{u}_1 \cdots \vec{u}_n) = [\mathrm{id}]^{\mathcal{U} \to \mathcal{E}}$.

Celou přednáškou provází příklad z pozn. 13.17:
$$
A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}, \qquad \det(A - \lambda E) = \lambda^2 - 4\lambda + 3 = (\lambda - 1)(\lambda - 3).
$$
Pro $\lambda = 1$ je $A - E = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \sim (1\ \ 1)$, vlastní podprostor $\operatorname{span}\{(1; -1)\}$; pro $\lambda = 3$ je $A - 3E \sim (1\ \ {-1})$, vlastní podprostor $\operatorname{span}\{(1; 1)\}$. Po znormování
$$
\vec{u}_1 = \tfrac{1}{\sqrt{2}}(1; -1), \quad \vec{u}_2 = \tfrac{1}{\sqrt{2}}(1; 1), \qquad \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & 3 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}.
$$

## §2 Geometrie rozkladu $A = UDU^{\mathsf{T}}$

Rozklad čteme zprava doleva, jako tři zobrazení za sebou:
1. $\vec{x} \mapsto U^{\mathsf{T}}\vec{x}$: protože $U^{\mathsf{T}} = U^{-1} = [\mathrm{id}]^{\mathcal{E} \to \mathcal{U}}$, jsou to [[souřadnice]] $\vec{x}$ v bázi $\mathcal{U}$. Geometricky otočení (nebo zrcadlení), které přenese $\vec{u}_i$ na $\vec{e}_i$.
2. $\vec{y} \mapsto D\vec{y}$: natažení podél os, $i$-tá souřadnice krát $\lambda_i$.
3. $\vec{z} \mapsto U\vec{z}$: otočení zpět, $\vec{e}_i$ se vrátí na $\vec{u}_i$.

> [!obrazek] Otoč, natáhni, otoč zpět
> ![[lag22-utdu.png]]
> *Matice $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. Vlevo nahoře vstup: zelená jednotková kružnice, světle modrá síť podél vlastních vektorů $\vec{u}_1$ (oranžová, $\lambda = 1$) a $\vec{u}_2$ (modrá, $\lambda = 3$), červený bod sledovaný vektor. Dolů $U^{\mathsf{T}}$: síť se otočí do os. Doprava $D$: svislá osa se natáhne třikrát, kružnice se změní v elipsu. Nahoru $U$: elipsa se otočí zpět. Výsledek vpravo nahoře je přímo $A\vec{x}$: čtvercová síť se roztáhne na obdélníkovou, nic se nezkosí.*

Z obrázku je vidět [[spektrální věta pro symetrické matice|věta o hlavních osách]] (pozn. 13.15): symetrická $A$ zobrazí jednotkovou kružnici (kouli) na elipsu (elipsoid) s hlavními poloosami ve směrech $\vec{u}_i$ a délkách $\vert\lambda_i\vert$.

Algebraicky jde rozklad obrátit: z $A = UDU^{\mathsf{T}}$ a $U^{\mathsf{T}}U = E$ plyne $D = U^{\mathsf{T}}AU$, a prvek po prvku je to vidět přímo:
$$
U^{\mathsf{T}}AU = \begin{pmatrix} \vec{u}_1^{\mathsf{T}} \\ \vdots \\ \vec{u}_n^{\mathsf{T}} \end{pmatrix}A\,(\vec{u}_1 \cdots \vec{u}_n) = \begin{pmatrix} \vec{u}_1^{\mathsf{T}} \\ \vdots \\ \vec{u}_n^{\mathsf{T}} \end{pmatrix}(\lambda_1\vec{u}_1 \cdots \lambda_n\vec{u}_n) = \bigl(\lambda_j\vec{u}_i^{\mathsf{T}}\vec{u}_j\bigr)_{ij} = (\lambda_j\delta_{ij})_{ij} = \begin{pmatrix} \lambda_1 & & \\ & \ddots & \\ & & \lambda_n \end{pmatrix}.
$$

> [!pozor] U nesymetrické matice to nejde
> Diagonalizovatelná nesymetrická matice má $A = TDT^{-1}$, ale vlastní vektory nejsou kolmé a $T$ není otočení. Síť z vlastních vektorů je kosoúhlá a obraz kružnice je sice elipsa, ale její hlavní osy nejsou ve směrech vlastních vektorů.

## §3 Řádek krát sloupec a sloupec krát řádek

Se [[standardní skalární součin|standardním skalárním součinem]] je $\langle\vec{x}\vert\vec{y}\rangle = \vec{x}^{\mathsf{T}}\vec{y}$: řádek krát sloupec, výsledek je číslo. Speciálně $\vec{e}_i^{\mathsf{T}}\vec{x} = x_i$ je $i$-tá souřadnice, tedy délka průmětu $\vec{x}$ do směru $\vec{e}_i$. Na stejném principu stojí [[součin matic]]: prvek $(AB)_{ij}$ je $i$-tý řádek $A$ krát $j$-tý sloupec $B$. Například $U^{\mathsf{T}}U = (\vec{u}_i^{\mathsf{T}}\vec{u}_j)_{ij}$, a to je $E$ právě tehdy, když jsou sloupce $U$ ortonormální.

> [!definice] Definice (vnější součin) · pozn. 13.16
> Pro sloupcové vektory $\vec{x} \in \mathbb{R}^m$, $\vec{y} \in \mathbb{R}^n$ se matice $\vec{x}\vec{y}^{\mathsf{T}} \in \mathbb{R}^{m \times n}$ s prvky $[\vec{x}\vec{y}^{\mathsf{T}}]_{ij} = x_iy_j$ nazývá **vnější (dyadický) součin** vektorů $\vec{x}$ a $\vec{y}$:
> $$
> \vec{x}\vec{y}^{\mathsf{T}} = \begin{pmatrix} x_1 \\ \vdots \\ x_m \end{pmatrix}(y_1 \cdots y_n) = \begin{pmatrix} x_1y_1 & \cdots & x_1y_n \\ \vdots & & \vdots \\ x_my_1 & \cdots & x_my_n \end{pmatrix}.
> $$

^def-vnejsi-soucin

> [!lidsky] Lidsky
> Skalární součin $\vec{x}^{\mathsf{T}}\vec{y}$ je řádek krát sloupec a dá jedno číslo; vnější součin $\vec{x}\vec{y}^{\mathsf{T}}$ je sloupec krát řádek a dá celou „násobilkovou tabulku“: $i$-tý řádek je $x_i$-násobek řádku $\vec{y}^{\mathsf{T}}$. Jako zobrazení $\vec{z} \mapsto \vec{x}(\vec{y}^{\mathsf{T}}\vec{z}) = \langle\vec{y}\vert\vec{z}\rangle\vec{x}$ pošle všechno na přímku $\operatorname{span}\{\vec{x}\}$.

> [!example] Příklad
> $\vec{x} = (1; 2; 3)$, $\vec{y} = (4; 5)$: $\vec{x}\vec{y}^{\mathsf{T}} = \begin{pmatrix} 4 & 5 \\ 8 & 10 \\ 12 & 15 \end{pmatrix}$, každý řádek je násobek $(4\ 5)$. Součin $\vec{e}_i\vec{e}_j^{\mathsf{T}}$ je matice se samými nulami a jedničkou na pozici $(i, j)$, třeba v $\mathbb{R}^{2 \times 2}$ je $\vec{e}_1\vec{e}_2^{\mathsf{T}} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$; všechny $\vec{e}_i\vec{e}_j^{\mathsf{T}}$ dohromady tvoří [[kanonická báze|kanonickou bázi]] $\mathbb{R}^{n \times n}$. Nepříklad: $\vec{y}^{\mathsf{T}}\vec{x}$ pro $\vec{x}, \vec{y} \in \mathbb{R}^3$ je číslo, ne matice.

> [!veta] Tvrzení (matice hodnosti 1) · pozn. 13.16
> ==Jsou-li $\vec{x} \in \mathbb{R}^m$ a $\vec{y} \in \mathbb{R}^n$ nenulové==, má matice $\vec{x}\vec{y}^{\mathsf{T}}$ **[[hodnost]] 1**. Naopak **každou matici hodnosti 1 lze zapsat jako $\vec{x}\vec{y}^{\mathsf{T}}$**.
> > [!note]- Důkaz
> > Řádek $i$ matice $\vec{x}\vec{y}^{\mathsf{T}}$ je $x_i\vec{y}^{\mathsf{T}}$, všechny řádky jsou tedy násobky $\vec{y}^{\mathsf{T}}$, a protože $\vec{x} \ne \vec{o}$, aspoň jeden je nenulový: hodnost je 1. Naopak má-li matice hodnost 1, jsou všechny její řádky násobky jednoho nenulového řádku $\vec{y}^{\mathsf{T}}$, řádek $i$ je $x_i\vec{y}^{\mathsf{T}}$; koeficienty $x_i$ sestavíme do $\vec{x}$. Geometricky: $\vec{x}$ generuje [[obraz lineárního zobrazení|obraz]] a $\vec{y}$ je normála k [[jádro|jádru]].

^veta-hodnost-jedna

> [!lidsky] Lidsky
> Matice hodnosti 1 je ta nejjednodušší nenulová: všechno pošle do jednoho směru a vystačí si s $m + n$ čísly místo $mn$. Rozklady v této přednášce rozkládají matice právě na součty takových „vrstev“.

> [!veta] Tvrzení (součin matic jako součet vnějších součinů) · pozn. 13.16
> ==Buď $A = (\vec{a}_1 \cdots \vec{a}_k) \in \mathbb{R}^{m \times k}$ se sloupci $\vec{a}_l$ a $B \in \mathbb{R}^{k \times n}$ s řádky $\vec{b}_1^{\mathsf{T}}, \dots, \vec{b}_k^{\mathsf{T}}$.== Pak
> $$
> AB = (\vec{a}_1 \cdots \vec{a}_k)\begin{pmatrix} \vec{b}_1^{\mathsf{T}} \\ \vdots \\ \vec{b}_k^{\mathsf{T}} \end{pmatrix} = \vec{a}_1\vec{b}_1^{\mathsf{T}} + \dots + \vec{a}_k\vec{b}_k^{\mathsf{T}}.
> $$
> > [!note]- Důkaz
> > Prvek $(i, j)$ pravé strany je $\sum_{l=1}^{k}[\vec{a}_l]_i[\vec{b}_l]_j = \sum_{l=1}^{k}a_{il}b_{lj} = (AB)_{ij}$.

^veta-soucin-vnejsi

> [!lidsky] Lidsky
> Součin matic jde počítat i „po vrstvách“: $l$-tý sloupec $A$ spáruješ s $l$-tým řádkem $B$, dostaneš matici hodnosti nejvýš 1 a všechny vrstvy sečteš. Odtud mimochodem $\operatorname{rank}(AB) \le k$.

> [!example] Příklad
> $$
> \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}\begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} = \begin{pmatrix} 1 \\ 3 \end{pmatrix}(5\ 6) + \begin{pmatrix} 2 \\ 4 \end{pmatrix}(7\ 8) = \begin{pmatrix} 5 & 6 \\ 15 & 18 \end{pmatrix} + \begin{pmatrix} 14 & 16 \\ 28 & 32 \end{pmatrix} = \begin{pmatrix} 19 & 22 \\ 43 & 50 \end{pmatrix}.
> $$

> [!veta] Tvrzení (matice projekce na přímku) · pozn. 13.16
> ==Buď $\vec{u} \in \mathbb{R}^n$, $\Vert\vec{u}\Vert = 1$.== Pak **$P = \vec{u}\vec{u}^{\mathsf{T}}$ je matice [[ortogonální projekce]] na $\operatorname{span}\{\vec{u}\}$**, tedy $P\vec{x} = \langle\vec{u}\vert\vec{x}\rangle\vec{u}$. Speciálně $\vec{e}_i\vec{e}_i^{\mathsf{T}}\vec{x} = x_i\vec{e}_i$ je projekce na $i$-tou osu.
> > [!note]- Důkaz
> > $P\vec{x} = \vec{u}(\vec{u}^{\mathsf{T}}\vec{x}) = (\vec{u}^{\mathsf{T}}\vec{x})\vec{u} = \langle\vec{u}\vert\vec{x}\rangle\vec{u}$, což je [[vzorec pro ortogonální projekci]] na podprostor s ortonormální bází $(\vec{u})$. Kontrola: $P^2 = \vec{u}(\vec{u}^{\mathsf{T}}\vec{u})\vec{u}^{\mathsf{T}} = \vec{u}\vec{u}^{\mathsf{T}} = P$ a $P^{\mathsf{T}} = (\vec{u}^{\mathsf{T}})^{\mathsf{T}}\vec{u}^{\mathsf{T}} = P$.

^veta-projekce-primka

> [!lidsky] Lidsky
> $\vec{u}\vec{u}^{\mathsf{T}}$ udělá z vektoru jeho kolmý stín na přímku ve směru $\vec{u}$: $\vec{u}^{\mathsf{T}}\vec{x}$ změří, kolik $\vec{x}$ míří ve směru $\vec{u}$, a vynásobením $\vec{u}$ z toho udělá vektor. Pro nejednotkový $\vec{u}$ je třeba dělit: $\frac{\vec{u}\vec{u}^{\mathsf{T}}}{\vec{u}^{\mathsf{T}}\vec{u}}$.

> [!example] Příklad
> $\vec{u} = \frac{1}{\sqrt{2}}(1; 1)$: $P = \vec{u}\vec{u}^{\mathsf{T}} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ a pro $\vec{x} = (3; 1)$ je $P\vec{x} = (2; 2) = \langle\vec{u}\vert\vec{x}\rangle\vec{u} = \frac{4}{\sqrt{2}}\cdot\frac{1}{\sqrt{2}}(1; 1)$. $\vec{e}_1\vec{e}_1^{\mathsf{T}} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ promítá na osu $x$: $(3; 1) \mapsto (3; 0)$.

## §4 Spektrální rozklad

Napíšeme $A = UDU^{\mathsf{T}}$ pomocí součinu po vrstvách: $DU^{\mathsf{T}}$ má řádky $\lambda_i\vec{u}_i^{\mathsf{T}}$, takže
$$
A = (\vec{u}_1 \cdots \vec{u}_n)\begin{pmatrix} \lambda_1 & & \\ & \ddots & \\ & & \lambda_n \end{pmatrix}\begin{pmatrix} \vec{u}_1^{\mathsf{T}} \\ \vdots \\ \vec{u}_n^{\mathsf{T}} \end{pmatrix} = (\vec{u}_1 \cdots \vec{u}_n)\begin{pmatrix} \lambda_1\vec{u}_1^{\mathsf{T}} \\ \vdots \\ \lambda_n\vec{u}_n^{\mathsf{T}} \end{pmatrix} = \lambda_1\vec{u}_1\vec{u}_1^{\mathsf{T}} + \dots + \lambda_n\vec{u}_n\vec{u}_n^{\mathsf{T}}.
$$

> [!veta] Věta (spektrální rozklad) · pozn. 13.16
> ==Buď $A \in \mathbb{R}^{n \times n}$ symetrická a $\mathcal{U} = (\vec{u}_1, \dots, \vec{u}_n)$ ortonormální báze $\mathbb{R}^n$ z vlastních vektorů, $A\vec{u}_i = \lambda_i\vec{u}_i$.== Pak
> $$
> A = \lambda_1\vec{u}_1\vec{u}_1^{\mathsf{T}} + \dots + \lambda_n\vec{u}_n\vec{u}_n^{\mathsf{T}} = \sum_{i=1}^{n}\lambda_iP_i,
> $$
> kde **$P_i = \vec{u}_i\vec{u}_i^{\mathsf{T}}$ je matice ortogonální projekce na $\operatorname{span}\{\vec{u}_i\}$**. Tomuto vyjádření se říká **spektrální rozklad** matice $A$. Projekce splňují $P_i^2 = P_i$, $P_iP_j = 0$ pro $i \ne j$ a $P_1 + \dots + P_n = E$.
> > [!note]- Důkaz vlastností projekcí
> > $P_iP_j = \vec{u}_i(\vec{u}_i^{\mathsf{T}}\vec{u}_j)\vec{u}_j^{\mathsf{T}} = \delta_{ij}\vec{u}_i\vec{u}_j^{\mathsf{T}}$, tedy $P_i^2 = P_i$ a $P_iP_j = 0$ pro $i \ne j$. A $\sum_i\vec{u}_i\vec{u}_i^{\mathsf{T}} = UU^{\mathsf{T}} = E$ (součin po vrstvách a ortogonalita $U$).

^veta-spektralni-rozklad

> [!lidsky] Lidsky
> Symetrická matice je vážený součet projekcí na navzájem kolmé osy. Výpočet $A\vec{x}$: rozlož $\vec{x}$ na složky podél $\vec{u}_i$ (to jsou $P_i\vec{x}$), každou vynásob jejím $\lambda_i$ a sečti. V bázi $\mathcal{U}$ se z toho stane $D = \lambda_1\operatorname{diag}(1, 0, \dots) + \dots + \lambda_n\operatorname{diag}(\dots, 0, 1)$.

> [!example] Příklad · pozn. 13.17
> Pro $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, $\vec{u}_1 = \frac{1}{\sqrt{2}}(1; -1)$, $\vec{u}_2 = \frac{1}{\sqrt{2}}(1; 1)$:
> $$
> A = 1\cdot\vec{u}_1\vec{u}_1^{\mathsf{T}} + 3\cdot\vec{u}_2\vec{u}_2^{\mathsf{T}} = \frac{1}{2}\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} + \frac{3}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad D = 1\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} + 3\begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}.
> $$
> Pro $\vec{x} = (3; 1)$: $P_1\vec{x} = (1; -1)$, $P_2\vec{x} = (2; 2)$, takže $A\vec{x} = 1\cdot(1; -1) + 3\cdot(2; 2) = (7; 5)$, stejně jako přímým násobením.

> [!obrazek] Spektrální rozklad na vektoru
> ![[lag22-spektralni-rozklad.png]]
> *Vlevo se šedý vektor $\vec{x} = (3; 1)$ rozloží na oranžovou složku $P_1\vec{x}$ podél $\vec{u}_1$ a modrou $P_2\vec{x}$ podél $\vec{u}_2$ (tečkované přímky jsou osy $\operatorname{span}\{\vec{u}_i\}$, čárkované doplňují rovnoběžník). Vpravo se oranžová složka vynásobí $\lambda_1 = 1$, modrá $\lambda_2 = 3$, a jejich součet je zelený vektor $A\vec{x} = (7; 5)$.*

> [!navic] Mocniny a funkce matice
> Z $P_iP_j = \delta_{ij}P_i$ plyne $A^2 = \sum_i\lambda_i^2P_i$ a obecně $A^k = \sum_i\lambda_i^kP_i$. Pro náš příklad $A^2 = P_1 + 9P_2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$. Stejně se definuje $f(A) = \sum_if(\lambda_i)P_i$, například [[odmocnina z matice]] $\sqrt{A} = \sum_i\sqrt{\lambda_i}P_i$ pro $\lambda_i \ge 0$.

## §5 Singulární rozklad

Spektrální rozklad funguje jen pro symetrické matice. [[matice otočení|Otočení]] o $90°$ nemá reálná vlastní čísla a zkosení $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ není ani [[diagonalizovatelná matice|diagonalizovatelné]]. Co kdybychom připustili dvě různé báze, vstupní $\mathcal{X}$ a výstupní $\mathcal{Y}$, a chtěli diagonální $[A]^{\mathcal{X} \to \mathcal{Y}}$, tedy $A\vec{x}_i = \alpha_i\vec{y}_i$? To je triviální: vezmi libovolnou bázi $\mathcal{X}$ a $\vec{y}_i = \frac{1}{\alpha_i}A\vec{x}_i$ (pro regulární $A$). Netriviální a užitečné to začne být, až když chceme **obě báze ortonormální** (úvod kap. 13.2).

> [!definice] Definice (obdélníková diagonální matice) · def. 13.19
> Matice $A \in \mathbb{R}^{m \times n}$ je **diagonální**, jestliže $a_{ij} = 0$ pro $i \ne j$. Pro čísla $\sigma_1, \dots, \sigma_r$, $r \le \min(m, n)$, značíme $\operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r) \in \mathbb{R}^{m \times n}$ diagonální matici s prvky $\sigma_i$ na pozicích $(i, i)$ a nulami jinde.

^def-obdelnikova-diagonalni

> [!lidsky] Lidsky
> [[diagonální matice|Diagonála]] obdélníkové matice začíná vlevo nahoře a končí, když narazí na kratší stranu. Jako zobrazení $\mathbb{R}^n \to \mathbb{R}^m$ vynásobí $i$-tou souřadnici číslem $\sigma_i$ a nechá ji na $i$-tém místě; přebytečné souřadnice zahodí, chybějící doplní nulami.

> [!example] Příklad
> $\operatorname{diag}_{2 \times 3}(\sqrt{3}, 1) = \begin{pmatrix} \sqrt{3} & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$ zobrazí $(x_1; x_2; x_3) \mapsto (\sqrt{3}x_1; x_2)$, souřadnici $x_3$ zahodí. $\operatorname{diag}_{3 \times 2}(2, 5) = \begin{pmatrix} 2 & 0 \\ 0 & 5 \\ 0 & 0 \end{pmatrix}$ zobrazí $(x_1; x_2) \mapsto (2x_1; 5x_2; 0)$. Nepříklad: $\begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 0 \end{pmatrix}$ ($a_{13} \ne 0$).

> [!veta] Věta (singulární rozklad) · věta 13.20
> ==Pro každou matici $A \in \mathbb{R}^{m \times n}$ hodnosti $r$== **existují čísla $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ a [[ortogonální matice]] $U \in \mathbb{R}^{m \times m}$, $V \in \mathbb{R}^{n \times n}$ takové, že**
> $$
> A = U\Sigma V^{\mathsf{T}}, \qquad \Sigma = \operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r).
> $$
> Jinými slovy existují ortonormální báze $\mathcal{U} = (\vec{u}_1, \dots, \vec{u}_m)$ prostoru $\mathbb{R}^m$ a $\mathcal{V} = (\vec{v}_1, \dots, \vec{v}_n)$ prostoru $\mathbb{R}^n$ (sloupce $U$ a $V$) takové, že **$A\vec{v}_i = \sigma_i\vec{u}_i$ pro $i = 1, \dots, r$ a $A\vec{v}_i = \vec{o}$ pro $i > r$**.
> > [!note]- Důkaz
> > Matice $A^{\mathsf{T}}A \in \mathbb{R}^{n \times n}$ je symetrická ($(A^{\mathsf{T}}A)^{\mathsf{T}} = A^{\mathsf{T}}A$, tzv. [[Gramova matice]] sloupců $A$), podle spektrální věty má ortonormální bázi $(\vec{v}_1, \dots, \vec{v}_n)$ z vlastních vektorů, $A^{\mathsf{T}}A\vec{v}_i = \lambda_i\vec{v}_i$.
> > **$\lambda_i \ge 0$:** $\lambda_i = \lambda_i\vec{v}_i^{\mathsf{T}}\vec{v}_i = \vec{v}_i^{\mathsf{T}}A^{\mathsf{T}}A\vec{v}_i = \Vert A\vec{v}_i\Vert^2 \ge 0$. Seřaďme $\lambda_1 \ge \dots \ge \lambda_n$ a nechť právě $\lambda_1, \dots, \lambda_r$ jsou kladná. Pro $i > r$ je $\Vert A\vec{v}_i\Vert^2 = \lambda_i = 0$, tedy $A\vec{v}_i = \vec{o}$.
> > **Ortonormalita:** pro $i, j \le r$ položme $\sigma_i = \sqrt{\lambda_i}$, $\vec{u}_i = \frac{1}{\sigma_i}A\vec{v}_i$. Pak
> > $$
> > \langle\vec{u}_i\vert\vec{u}_j\rangle = \frac{1}{\sigma_i\sigma_j}\vec{v}_i^{\mathsf{T}}A^{\mathsf{T}}A\vec{v}_j = \frac{\lambda_j}{\sigma_i\sigma_j}\vec{v}_i^{\mathsf{T}}\vec{v}_j = \delta_{ij}.
> > $$
> > **Hodnost:** $\operatorname{im}A = \operatorname{span}\{A\vec{v}_1, \dots, A\vec{v}_n\} = \operatorname{span}\{\vec{u}_1, \dots, \vec{u}_r\}$ a $\vec{u}_1, \dots, \vec{u}_r$ jsou ortonormální, tedy lineárně nezávislé, takže $\operatorname{rank}A = r$.
> > Nakonec $(\vec{u}_1, \dots, \vec{u}_r)$ doplníme na ortonormální bázi $\mathbb{R}^m$ (Gram–Schmidt). Pak $AV = (\sigma_1\vec{u}_1 \cdots \sigma_r\vec{u}_r\ \vec{o} \cdots \vec{o}) = U\Sigma$, a protože $V^{-1} = V^{\mathsf{T}}$, je $A = U\Sigma V^{\mathsf{T}}$.

^veta-singularni-rozklad

> [!definice] Definice · věta 13.20
> V situaci věty o singulárním rozkladu se čísla $\sigma_1 \ge \dots \ge \sigma_r > 0$ nazývají **singulární hodnoty** matice $A$, sloupce $\vec{v}_i$ matice $V$ **pravé singulární vektory** a sloupce $\vec{u}_i$ matice $U$ **levé singulární vektory**. Zápis
> $$
> A = \sum_{i=1}^{r}\sigma_i\vec{u}_i\vec{v}_i^{\mathsf{T}}
> $$
> (součet $r$ matic hodnosti 1) se nazývá **dyadický rozvoj** matice $A$.

^def-singularni-hodnoty

Dyadický rozvoj je jen jiný zápis $A = U\Sigma V^{\mathsf{T}}$: matice $U\Sigma$ má sloupce $\sigma_1\vec{u}_1, \dots, \sigma_r\vec{u}_r, \vec{o}, \dots$ a $V^{\mathsf{T}}$ řádky $\vec{v}_i^{\mathsf{T}}$, takže součin po vrstvách dá $\sum_{i \le r}\sigma_i\vec{u}_i\vec{v}_i^{\mathsf{T}}$.

> [!lidsky] Lidsky
> Každá matice, i obdélníková a nesymetrická, je složení tří jednoduchých kroků: $V^{\mathsf{T}}$ otočí vstupní prostor tak, aby se pravé singulární vektory dostaly na osy, $\Sigma$ natáhne $i$-tou osu $\sigma_i$-krát (a případně změní dimenzi) a $U$ otočí výsledek do výstupního prostoru. Jednotková koule se proto vždy zobrazí na (možná zploštělý) elipsoid s poloosami $\sigma_i\vec{u}_i$. Proti spektrálnímu rozkladu jsou báze dvě (vstupní $\mathcal{V}$, výstupní $\mathcal{U}$) a $\sigma_i$ jsou vždy nezáporné.

> [!example] Příklad
> $A = \begin{pmatrix} 3 & 0 \\ 0 & -2 \end{pmatrix}$: $A^{\mathsf{T}}A = \operatorname{diag}(9, 4)$, singulární hodnoty $\sigma_1 = 3$, $\sigma_2 = 2$. Pravé singulární vektory $\vec{v}_1 = \vec{e}_1$, $\vec{v}_2 = \vec{e}_2$, levé $\vec{u}_1 = \frac{1}{3}A\vec{e}_1 = \vec{e}_1$, $\vec{u}_2 = \frac{1}{2}A\vec{e}_2 = -\vec{e}_2$. Dyadický rozvoj $A = 3\,\vec{e}_1\vec{e}_1^{\mathsf{T}} + 2\,(-\vec{e}_2)\vec{e}_2^{\mathsf{T}}$: záporné znaménko se schová do levého vektoru, singulární hodnoty zůstanou kladné. Vlastní číslo $-2$ singulární hodnotou být nemůže, ta je vždy kladná.

> [!navic] Odkud se singulární hodnoty berou
> Kdyby $A = U\Sigma V^{\mathsf{T}}$, pak $A^{\mathsf{T}}A = V\Sigma^{\mathsf{T}}U^{\mathsf{T}}U\Sigma V^{\mathsf{T}} = V(\Sigma^{\mathsf{T}}\Sigma)V^{\mathsf{T}}$ a $\Sigma^{\mathsf{T}}\Sigma = \operatorname{diag}(\sigma_1^2, \dots, \sigma_r^2, 0, \dots, 0)$. To je ortogonální diagonalizace $A^{\mathsf{T}}A$: čísla $\sigma_i^2$ musí být její vlastní čísla a $\vec{v}_i$ její vlastní vektory. Singulární hodnoty jsou tedy určené jednoznačně, $\sigma_i = \sqrt{\lambda_i(A^{\mathsf{T}}A)}$. Stejně $AA^{\mathsf{T}} = U(\Sigma\Sigma^{\mathsf{T}})U^{\mathsf{T}}$, takže $\vec{u}_i$ jsou vlastní vektory $AA^{\mathsf{T}}$.

> [!lidsky] Postup výpočtu
> 1. Spočti $A^{\mathsf{T}}A$, její vlastní čísla $\lambda_1 \ge \dots \ge \lambda_n \ge 0$ a $\sigma_i = \sqrt{\lambda_i}$ pro kladná $\lambda_i$.
> 2. Najdi ortonormální bázi z vlastních vektorů $\vec{v}_i$ matice $A^{\mathsf{T}}A$ (ve stejném pořadí).
> 3. Pro $i \le r$ polož $\vec{u}_i = \frac{1}{\sigma_i}A\vec{v}_i$ a doplň na ortonormální bázi $\mathbb{R}^m$.
> 4. $U = (\vec{u}_1 \cdots \vec{u}_m)$, $\Sigma = \operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r)$, $V = (\vec{v}_1 \cdots \vec{v}_n)$; zkouška $U\Sigma V^{\mathsf{T}} = A$.

> [!example] Příklad (zkosení)
> $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$: $A^{\mathsf{T}}A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$, $\lambda^2 - 3\lambda + 1 = 0$, $\lambda_{1,2} = \frac{3 \pm \sqrt{5}}{2}$. Protože $\varphi^2 = \varphi + 1 = \frac{3 + \sqrt{5}}{2}$ pro zlatý řez $\varphi = \frac{1 + \sqrt{5}}{2}$, je
> $$
> \sigma_1 = \varphi \approx 1{,}618, \qquad \sigma_2 = \frac{1}{\varphi} \approx 0{,}618.
> $$
> Vlastní vektory: $\vec{v}_1 = \frac{1}{\sqrt{1 + \varphi^2}}(1; \varphi) \approx (0{,}526; 0{,}851)$, $\vec{v}_2 \approx (-0{,}851; 0{,}526)$. Levé singulární vektory $\vec{u}_1 = \frac{1}{\sigma_1}A\vec{v}_1 = \frac{1}{\sqrt{1 + \varphi^2}}(\varphi; 1) \approx (0{,}851; 0{,}526)$ a $\vec{u}_2 = \frac{1}{\sigma_2}A\vec{v}_2 \approx (-0{,}526; 0{,}851)$. Kontrola: $\sigma_1\sigma_2 = 1 = \vert\det A\vert$, zkosení zachovává obsah.

> [!obrazek] Singulární rozklad zkosení
> ![[lag22-svd-zkoseni.png]]
> *Vlevo nahoře vstup: zelená jednotková kružnice, světlá čtvercová síť, pravé singulární vektory $\vec{v}_1$ (modrý) a $\vec{v}_2$ (oranžový). Dolů $V^{\mathsf{T}}$: otočení, $\vec{v}_i$ přejdou na $\vec{e}_i$. Doprava $\Sigma$: osa $x$ se natáhne na $\varphi \approx 1{,}618$, osa $y$ smrští na $0{,}618$. Nahoru $U$: otočení do směrů $\vec{u}_i$. Vpravo nahoře je výsledek přímo $A\vec{x}$: síť se zkosí, kružnice přejde v elipsu s poloosami $\sigma_1\vec{u}_1$ a $\sigma_2\vec{u}_2$.*

> [!example] Příklad · úloha 13.21
> $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} \in \mathbb{R}^{2 \times 3}$, hodnost $2$. $A^{\mathsf{T}}A = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 1 \end{pmatrix}$ má [[charakteristický polynom]] $-\lambda(\lambda - 1)(\lambda - 3)$, tedy $\sigma_1 = \sqrt{3}$, $\sigma_2 = 1$. Jednotkové vlastní vektory:
> $$
> \vec{v}_1 = \tfrac{1}{\sqrt{6}}(1; 2; 1)\ (\lambda = 3), \quad \vec{v}_2 = \tfrac{1}{\sqrt{2}}(-1; 0; 1)\ (\lambda = 1), \quad \vec{v}_3 = \tfrac{1}{\sqrt{3}}(1; -1; 1)\ (\lambda = 0).
> $$
> Dále $\vec{u}_1 = \frac{1}{\sqrt{3}}A\vec{v}_1 = \frac{1}{\sqrt{2}}(1; 1)$, $\vec{u}_2 = A\vec{v}_2 = \frac{1}{\sqrt{2}}(-1; 1)$ a $A\vec{v}_3 = \vec{o}$. Tedy
> $$
> U = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}, \quad \Sigma = \begin{pmatrix} \sqrt{3} & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \quad V = \frac{1}{\sqrt{6}}\begin{pmatrix} 1 & -\sqrt{3} & \sqrt{2} \\ 2 & 0 & -\sqrt{2} \\ 1 & \sqrt{3} & \sqrt{2} \end{pmatrix}.
> $$
> Dyadický rozvoj:
> $$
> A = \frac{1}{2}\begin{pmatrix} 1 \\ 1 \end{pmatrix}(1\ 2\ 1) + \frac{1}{2}\begin{pmatrix} -1 \\ 1 \end{pmatrix}(-1\ 0\ 1) = \begin{pmatrix} 0{,}5 & 1 & 0{,}5 \\ 0{,}5 & 1 & 0{,}5 \end{pmatrix} + \begin{pmatrix} 0{,}5 & 0 & -0{,}5 \\ -0{,}5 & 0 & 0{,}5 \end{pmatrix}.
> $$

> [!obrazek] Singulární rozklad zobrazení z $\mathbb{R}^3$ do $\mathbb{R}^2$
> ![[lag22-svd-3d.png]]
> *Vlevo jednotková sféra v $\mathbb{R}^3$ s pravými singulárními vektory $\vec{v}_1$ (modrý), $\vec{v}_2$ (oranžový) a $\vec{v}_3$ (červený, směr [[jádro|jádra]]). Vpravo její obraz: zelená vyplněná elipsa s poloosami $A\vec{v}_1 = \sqrt{3}\,\vec{u}_1$ a $A\vec{v}_2 = \vec{u}_2$; vektor $\vec{v}_3$ se zobrazí do počátku.*

> [!navic] Kam to vede · pozn. 13.22–13.23
> **Normy matic.** Frobeniova norma $\Vert A\Vert_F = \sqrt{\sum a_{ij}^2}$ splňuje $\Vert A\Vert_F^2 = \sigma_1^2 + \dots + \sigma_r^2$ a spektrální norma $\Vert A\Vert_2 = \max_{\Vert\vec{x}\Vert = 1}\Vert A\vec{x}\Vert$ (největší natažení) je $\sigma_1$. Pro úlohu 13.21: $\Vert A\Vert_F^2 = 4 = 3 + 1$, $\Vert A\Vert_2 = \sqrt{3}$. **Aproximace nižší hodností.** Ponecháním jen $k$ největších členů dyadického rozvoje vznikne $\hat{A} = \sum_{i \le k}\sigma_i\vec{u}_i\vec{v}_i^{\mathsf{T}}$, nejlepší aproximace hodnosti $k$ v obou normách, s chybou $\Vert A - \hat{A}\Vert_2 = \sigma_{k+1}$. Uložit hodnost-$r$ matici takto stojí $(m + n + 1)r$ čísel místo $mn$; na tom stojí komprese obrázků a metoda hlavních komponent (PCA).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Co geometricky dělají jednotlivé činitele v $A = UDU^{\mathsf{T}}$ pro symetrickou $A$?
> Čteno zprava: **$U^{\mathsf{T}}$** spočítá souřadnice v bázi z vlastních vektorů (otočí $\vec{u}_i$ na $\vec{e}_i$), **$D$** natáhne $i$-tou osu $\lambda_i$-krát, **$U$** otočí zpět. Obraz jednotkové kružnice je elipsa s poloosami $\vert\lambda_i\vert$ ve směrech $\vec{u}_i$.

> [!karta|02]- Odvoď $D = U^{\mathsf{T}}AU$, jsou-li sloupce $U$ ortonormální vlastní vektory $A$.
> $AU = (\lambda_1\vec{u}_1 \cdots \lambda_n\vec{u}_n)$, takže **$[U^{\mathsf{T}}AU]_{ij} = \vec{u}_i^{\mathsf{T}}\lambda_j\vec{u}_j = \lambda_j\delta_{ij}$**: diagonální matice s $\lambda_j$ na diagonále. Použili jsme jen $\vec{u}_i^{\mathsf{T}}\vec{u}_j = \delta_{ij}$.

> [!karta|03]- Čím se liší $\vec{x}^{\mathsf{T}}\vec{y}$ a $\vec{x}\vec{y}^{\mathsf{T}}$?
> $\vec{x}^{\mathsf{T}}\vec{y}$ je řádek krát sloupec: **číslo** $\langle\vec{x}\vert\vec{y}\rangle$, jen pro stejně dlouhé vektory. $\vec{x}\vec{y}^{\mathsf{T}}$ je sloupec krát řádek: **matice $m \times n$** s prvky $x_iy_j$, pro nenulové vektory **hodnosti 1**.

> [!karta|04]- Dokaž, že pro nenulové $\vec{x}$, $\vec{y}$ má $\vec{x}\vec{y}^{\mathsf{T}}$ hodnost 1 a že každá matice hodnosti 1 je tohoto tvaru.
> Řádek $i$ je **$x_i\vec{y}^{\mathsf{T}}$**: všechny řádky jsou násobky $\vec{y}^{\mathsf{T}}$ a aspoň jeden je nenulový. Naopak u hodnosti 1 jsou všechny řádky násobky jednoho nenulového řádku $\vec{y}^{\mathsf{T}}$, řádek $i$ je $x_i\vec{y}^{\mathsf{T}}$, a **koeficienty $x_i$ tvoří $\vec{x}$**.

> [!karta|05]- Proč je $\vec{u}\vec{u}^{\mathsf{T}}$ pro $\Vert\vec{u}\Vert = 1$ matice ortogonální projekce na $\operatorname{span}\{\vec{u}\}$? Ověř $P^2 = P = P^{\mathsf{T}}$.
> **$\vec{u}\vec{u}^{\mathsf{T}}\vec{x} = (\vec{u}^{\mathsf{T}}\vec{x})\vec{u} = \langle\vec{u}\vert\vec{x}\rangle\vec{u}$**, vzorec pro projekci na přímku s ortonormální bází $(\vec{u})$. $P^2 = \vec{u}(\vec{u}^{\mathsf{T}}\vec{u})\vec{u}^{\mathsf{T}} = P$ díky $\vec{u}^{\mathsf{T}}\vec{u} = 1$ a $P^{\mathsf{T}} = (\vec{u}^{\mathsf{T}})^{\mathsf{T}}\vec{u}^{\mathsf{T}} = P$.

> [!karta|06]- Odvoď spektrální rozklad $A = \sum\lambda_i\vec{u}_i\vec{u}_i^{\mathsf{T}}$ z $A = UDU^{\mathsf{T}}$.
> $DU^{\mathsf{T}}$ má řádky **$\lambda_i\vec{u}_i^{\mathsf{T}}$**. Součin $U \cdot DU^{\mathsf{T}}$ spočítáme po vrstvách (sloupec $U$ krát řádek $DU^{\mathsf{T}}$): **$A = \sum_i\vec{u}_i(\lambda_i\vec{u}_i^{\mathsf{T}}) = \sum_i\lambda_i\vec{u}_i\vec{u}_i^{\mathsf{T}}$**.

> [!karta|07]- Proč pro projekce $P_i = \vec{u}_i\vec{u}_i^{\mathsf{T}}$ ze spektrálního rozkladu platí $P_iP_j = 0$ pro $i \ne j$ a $P_1 + \dots + P_n = E$?
> **$P_iP_j = \vec{u}_i(\vec{u}_i^{\mathsf{T}}\vec{u}_j)\vec{u}_j^{\mathsf{T}} = \delta_{ij}\vec{u}_i\vec{u}_j^{\mathsf{T}}$**, kolmé směry se navzájem vynulují. **$\sum_i\vec{u}_i\vec{u}_i^{\mathsf{T}} = UU^{\mathsf{T}} = E$** (součin po vrstvách, $U$ ortogonální): rozložit vektor na složky a sečíst je zpátky nic nezmění.

> [!karta|08]- Jak ze spektrálního rozkladu spočítáš $A^k$ a proč to funguje?
> **$A^k = \sum_i\lambda_i^kP_i$.** Při roznásobení $(\sum\lambda_iP_i)^k$ vypadnou všechny smíšené součiny, protože $P_iP_j = 0$ pro $i \ne j$, a $P_i^k = P_i$. Stejně $f(A) = \sum f(\lambda_i)P_i$, třeba $\sqrt{A}$.

> [!karta|09]- Proč není zajímavé hledat dvě libovolné báze, v nichž je matice zobrazení diagonální? Co navíc požaduje singulární rozklad?
> Pro regulární $A$ stačí **libovolná báze $\mathcal{X}$ a $\vec{y}_i = \frac{1}{\alpha_i}A\vec{x}_i$**, pak $A\vec{x}_i = \alpha_i\vec{y}_i$; vyjde dokonce $E$. Singulární rozklad požaduje, aby **obě báze byly ortonormální**, a to už je netriviální a geometricky smysluplné.

> [!karta|10]- Dokaž, že vlastní čísla matice $A^{\mathsf{T}}A$ jsou nezáporná.
> Pro jednotkový vlastní vektor $\vec{v}$ s $A^{\mathsf{T}}A\vec{v} = \lambda\vec{v}$: **$\lambda = \lambda\vec{v}^{\mathsf{T}}\vec{v} = \vec{v}^{\mathsf{T}}A^{\mathsf{T}}A\vec{v} = (A\vec{v})^{\mathsf{T}}(A\vec{v}) = \Vert A\vec{v}\Vert^2 \ge 0$**. Navíc $\lambda = 0$ právě když $A\vec{v} = \vec{o}$.

> [!karta|11]- Dokaž, že vektory $\vec{u}_i = \frac{1}{\sigma_i}A\vec{v}_i$ z důkazu singulárního rozkladu jsou ortonormální.
> $\langle\vec{u}_i\vert\vec{u}_j\rangle = \frac{1}{\sigma_i\sigma_j}\vec{v}_i^{\mathsf{T}}A^{\mathsf{T}}A\vec{v}_j = \frac{\lambda_j}{\sigma_i\sigma_j}\vec{v}_i^{\mathsf{T}}\vec{v}_j$. Pro $i \ne j$ je **$\vec{v}_i^{\mathsf{T}}\vec{v}_j = 0$**, pro $i = j$ je to **$\frac{\lambda_i}{\sigma_i^2} = 1$** díky $\sigma_i = \sqrt{\lambda_i}$.

> [!karta|12]- Proč je počet nenulových singulárních hodnot roven hodnosti $A$?
> Pro $\lambda_i = 0$ je $\Vert A\vec{v}_i\Vert^2 = \lambda_i = 0$, tedy $A\vec{v}_i = \vec{o}$. Proto **$\operatorname{im}A = \operatorname{span}\{A\vec{v}_1, \dots, A\vec{v}_r\} = \operatorname{span}\{\vec{u}_1, \dots, \vec{u}_r\}$** a $\vec{u}_1, \dots, \vec{u}_r$ jsou ortonormální, tedy LN: **$\operatorname{rank}A = r$**.

> [!karta|13]- Proč jsou singulární hodnoty matice určené jednoznačně?
> Z $A = U\Sigma V^{\mathsf{T}}$ plyne **$A^{\mathsf{T}}A = V(\Sigma^{\mathsf{T}}\Sigma)V^{\mathsf{T}}$**, ortogonální diagonalizace $A^{\mathsf{T}}A$ s $\Sigma^{\mathsf{T}}\Sigma = \operatorname{diag}(\sigma_1^2, \dots, \sigma_r^2, 0, \dots)$. Čísla $\sigma_i^2$ jsou tedy vlastní čísla $A^{\mathsf{T}}A$: **$\sigma_i = \sqrt{\lambda_i(A^{\mathsf{T}}A)}$**, nezávisle na volbě $U$, $V$.

> [!karta|14]- Jak se liší spektrální a singulární rozklad symetrické matice?
> Singulární hodnoty jsou **$\sigma_i = \vert\lambda_i\vert$** a $\vec{v}_i = \vec{u}_i$ jsou vlastní vektory; u záporného $\lambda_i$ se znaménko přesune do levého vektoru, $\vec{u}_i' = -\vec{u}_i$. Pro pozitivně semidefinitní matici **oba rozklady splývají**. Spektrální rozklad má jednu bázi, singulární dvě.

> [!karta|15]- Na co zobrazí regulární matice $A = U\Sigma V^{\mathsf{T}} \in \mathbb{R}^{2 \times 2}$ jednotkovou kružnici a proč?
> $V^{\mathsf{T}}$ kružnici jen otočí, **$\Sigma$ z ní udělá elipsu s poloosami $\sigma_1$, $\sigma_2$ podél os** a $U$ elipsu otočí. Výsledek je **elipsa s poloosami $\sigma_1\vec{u}_1$ a $\sigma_2\vec{u}_2$**; největší natažení je $\sigma_1$, nejmenší $\sigma_2$.

> [!karta|16]- Popiš postup výpočtu singulárního rozkladu matice $A \in \mathbb{R}^{m \times n}$.
> 1. **Vlastní čísla $A^{\mathsf{T}}A$** seřazená sestupně, $\sigma_i = \sqrt{\lambda_i}$ pro $\lambda_i > 0$.
> 2. **Ortonormální vlastní vektory $\vec{v}_i$** matice $A^{\mathsf{T}}A$, sloupce $V$.
> 3. **$\vec{u}_i = \frac{1}{\sigma_i}A\vec{v}_i$** pro $i \le r$, doplnit na ONB $\mathbb{R}^m$, sloupce $U$.
> 4. $\Sigma = \operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r)$, zkouška $U\Sigma V^{\mathsf{T}} = A$.

### Příklady na procvičení

> [!priklad|17]- Spočti vnější součin $\vec{x}\vec{y}^{\mathsf{T}}$ pro $\vec{x} = (1; -2)$, $\vec{y} = (3; 0; 1)$ a urči jeho hodnost.
> $$
> \vec{x}\vec{y}^{\mathsf{T}} = \begin{pmatrix} 1 \\ -2 \end{pmatrix}(3\ 0\ 1) = \begin{pmatrix} 3 & 0 & 1 \\ -6 & 0 & -2 \end{pmatrix},
> $$
> druhý řádek je $(-2)$-násobek prvního: **hodnost 1**.

> [!priklad|18]- Spočti součin $\begin{pmatrix} 2 & 0 \\ 1 & 3 \end{pmatrix}\begin{pmatrix} 1 & 4 \\ 2 & 1 \end{pmatrix}$ jako součet vnějších součinů.
> $$
> \begin{pmatrix} 2 \\ 1 \end{pmatrix}(1\ 4) + \begin{pmatrix} 0 \\ 3 \end{pmatrix}(2\ 1) = \begin{pmatrix} 2 & 8 \\ 1 & 4 \end{pmatrix} + \begin{pmatrix} 0 & 0 \\ 6 & 3 \end{pmatrix} = \begin{pmatrix} 2 & 8 \\ 7 & 7 \end{pmatrix}.
> $$
> **Výsledek $\begin{pmatrix} 2 & 8 \\ 7 & 7 \end{pmatrix}$** souhlasí s násobením řádek krát sloupec.

> [!priklad|19]- Najdi spektrální rozklad matice $A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix}$.
> $\lambda^2 - 7\lambda + 6 = 0$: $\lambda_1 = 6$ s $\vec{u}_1 = \frac{1}{\sqrt{5}}(2; 1)$, $\lambda_2 = 1$ s $\vec{u}_2 = \frac{1}{\sqrt{5}}(1; -2)$.
> $$
> A = 6\cdot\frac{1}{5}\begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix} + 1\cdot\frac{1}{5}\begin{pmatrix} 1 & -2 \\ -2 & 4 \end{pmatrix}.
> $$
> **Kontrola:** $\frac{1}{5}\begin{pmatrix} 25 & 10 \\ 10 & 10 \end{pmatrix} = A$.

> [!priklad|20]- Spočti $A^{10}$ pro $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ pomocí spektrálního rozkladu.
> $A^{10} = 1^{10}P_1 + 3^{10}P_2 = \frac{1}{2}\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} + \frac{59049}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} =$ **$\begin{pmatrix} 29525 & 29524 \\ 29524 & 29525 \end{pmatrix}$**.

> [!priklad|21]- Najdi singulární rozklad matice $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$.
> $A^{\mathsf{T}}A = \begin{pmatrix} 25 & 20 \\ 20 & 25 \end{pmatrix}$, $\lambda = 45, 5$, tedy **$\sigma_1 = 3\sqrt{5}$, $\sigma_2 = \sqrt{5}$**. $\vec{v}_1 = \frac{1}{\sqrt{2}}(1; 1)$, $\vec{v}_2 = \frac{1}{\sqrt{2}}(1; -1)$. $\vec{u}_1 = \frac{1}{3\sqrt{5}}A\vec{v}_1 = \frac{1}{\sqrt{10}}(1; 3)$, $\vec{u}_2 = \frac{1}{\sqrt{5}}A\vec{v}_2 = \frac{1}{\sqrt{10}}(3; -1)$.
> **$U = \frac{1}{\sqrt{10}}\begin{pmatrix} 1 & 3 \\ 3 & -1 \end{pmatrix}$, $\Sigma = \operatorname{diag}(3\sqrt{5}, \sqrt{5})$, $V = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$.** Kontrola: $\sigma_1\sigma_2 = 15 = \vert\det A\vert$.

> [!priklad|22]- Najdi singulární rozklad řádkové matice $A = (3\ 4) \in \mathbb{R}^{1 \times 2}$.
> $A^{\mathsf{T}}A = \begin{pmatrix} 9 & 12 \\ 12 & 16 \end{pmatrix}$, $\lambda = 25, 0$, **$\sigma_1 = 5$** (hodnost 1). $\vec{v}_1 = \frac{1}{5}(3; 4)$, $\vec{v}_2 = \frac{1}{5}(-4; 3)$ (jádro), $u_1 = \frac{1}{5}A\vec{v}_1 = 1$.
> **$A = (1)\,(5\ \ 0)\,\frac{1}{5}\begin{pmatrix} 3 & 4 \\ -4 & 3 \end{pmatrix}$**, tj. $A = 5\cdot 1\cdot\vec{v}_1^{\mathsf{T}}$.

> [!priklad|23]- Jaké jsou singulární hodnoty symetrické matice $A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ a jak vypadá její singulární rozklad?
> Vlastní čísla $3$ a $-1$ s $\vec{w}_1 = \frac{1}{\sqrt{2}}(1; 1)$, $\vec{w}_2 = \frac{1}{\sqrt{2}}(1; -1)$. **$\sigma_1 = 3$, $\sigma_2 = \vert -1\vert = 1$**, $\vec{v}_i = \vec{w}_i$, $\vec{u}_1 = \vec{w}_1$, $\vec{u}_2 = A\vec{w}_2 = -\vec{w}_2$: záporné znaménko se přesune do levého vektoru.

---
← [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice|9. 12. 2026 QR rozklad, lineární regrese, ortogonální a symetrické matice]] · [[LAG 23 – Pseudoinverze a afinní podprostory|16. 12. 2026 Pseudoinverze a afinní podprostory]] →

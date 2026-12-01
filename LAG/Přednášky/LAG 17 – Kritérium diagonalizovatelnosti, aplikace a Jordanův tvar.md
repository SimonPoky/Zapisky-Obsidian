---
predmet: LAG
prednaska: 17
datum: 2026-11-25
zdroj: "věta 11.26 až tvrzení 11.45"
tags: [prednaska, LAG]
---

# LAG 17 – Kritérium diagonalizovatelnosti, aplikace a Jordanův tvar

*Přednáška 17 · středa 25. 11. 2026* · [[LAG – Lineární algebra|LAG]] · [Poznámky k přednáškám (PDF) ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `vlastní vektory k různým vlastním číslům jsou LN` · `n různých vlastních čísel ⇒ diagonalizovatelná` · `N = (0 1; 0 0) není diagonalizovatelná` · `geometrická ≤ algebraická násobnost` · `kritérium diagonalizovatelnosti` · `odmocnina z matice` · `symetrická a pozitivně semidefinitní matice` · `nilpotentní matice` · `komutující matice` · `soustavy y' = Ay` · `kmity a vlastní frekvence` · `Jordanova buňka` · `Jordanův kanonický tvar`

Minule jsme ukázali, že operátor je diagonalizovatelný, právě když má bázi z vlastních vektorů. Dnes odpovídáme, kdy taková báze existuje: vlastní vektory k různým vlastním číslům jsou vždy LN, takže $n$ různých vlastních čísel stačí, a obecně rozhoduje, zda se geometrické násobnosti rovnají algebraickým. Pak přišly aplikace, ve kterých se s diagonální maticí počítá snadno (odmocnina z matice, soustavy diferenciálních rovnic), a nakonec Jordanův tvar pro matice, které diagonalizovat nejdou. U Jordanova tvaru stačí vědět, že existuje.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| věta o LN vlastních vektorů (11.26) | vlastní vektory k vzájemně různým $\lambda_i$ tvoří LN posloupnost | $(0; 1)$ k $2$ a $(1; 1)$ k $3$ |
| důsledek 11.29 | $n$ různých vlastních čísel $\Rightarrow$ diagonalizovatelný | $\begin{pmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{pmatrix}$ |
| příklad 11.31 | $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$: algebraická násobnost $2$, geometrická $1$ | není diagonalizovatelná |
| věta 11.30\* | geometrická násobnost $\le$ algebraická | $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$: $1 < 2$ |
| kritérium diagonalizovatelnosti (11.32) | $n$ vlastních čísel s násobnostmi a geom. $=$ alg. u každého | nad $\mathbb{C}$ stačí geom. $=$ alg. |
| symetrická matice | $A = A^{\mathsf{T}}$ | $\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$ |
| pozitivně semidefinitní matice | symetrická, všechna vlastní čísla $\ge 0$ | $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: $1$ a $3$ |
| odmocnina z matice | $A = TDT^{-1}$ $\Rightarrow$ $B = T\sqrt{D}\,T^{-1}$, $B^2 = A$ | $\sqrt{\begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ |
| nilpotentní matice | $N^k = O$ pro nějaké $k$; diagonalizovatelná jen $O$ | $N^2 = O$ |
| komutující matice | $AB = BA$; diagonalizovatelné stejnou $T$ komutují | dvě diagonální matice |
| soustava $\vec{y}\,' = A\vec{y}$ | v bázi z vlastních vektorů se rozpadne na $y_i' = \lambda_i y_i$ | $y_i = c_i\mathrm{e}^{\lambda_i x}$ |
| Jordanova buňka $J_{\lambda, k}$ | $\lambda$ na diagonále, $1$ těsně nad ní | $\begin{pmatrix} 3 & 1 \\ 0 & 3 \end{pmatrix}$ |
| Jordanův kanonický tvar | každá $A \in \mathbb{C}^{n \times n}$ je podobná blokově diagonální matici z buněk | existence stačí |

## §1 Připomenutí

Buď $A \in \operatorname{Lin}(L)$. Číslo $\lambda$ je [[vlastní číslo]] s [[vlastní vektor|vlastním vektorem]] $\vec{x} \neq \vec{0}$, právě když $A\vec{x} = \lambda\vec{x}$, tedy $\vec{x} \in \ker(A - \lambda\,\mathrm{id})$. Číslo $\lambda$ je vlastní, právě když $\ker(A - \lambda\,\mathrm{id}) \neq \{\vec{0}\}$, neboli $p_A(\lambda) = \det(A - \lambda\,\mathrm{id}) = 0$ ([[charakteristický polynom]]). Pro bázi $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ prostoru $L$ platí

$$
[A]^{\mathcal{X}} = \operatorname{diag}(\lambda_1, \dots, \lambda_n) \iff A\vec{x}_i = \lambda_i\vec{x}_i \text{ pro všechna } i,
$$

což je [[věta o diagonalizovatelnosti]]. Otočení o $90°$ v $\mathbb{R}^2$ s $p_A(\lambda) = \lambda^2 + 1$ nemá reálné vlastní číslo, a tak nad $\mathbb{R}$ diagonalizovatelné není, nad $\mathbb{C}$ ano (LAG 16, §8). Otevřená otázka zní: kdy vlastní vektory dají bázi?

## §2 Vlastní vektory k různým vlastním číslům jsou LN

> [!veta] Věta 11.26
> ==Buď $L$ lineární prostor nad $\mathbb{F}$, $\dim L < \infty$, $A \in \operatorname{Lin}(L)$. Nechť $\vec{x}_1, \dots, \vec{x}_k \in L$ jsou vlastní vektory $A$ příslušné vzájemně různým vlastním číslům $\lambda_1, \dots, \lambda_k$.== Potom **posloupnost $(\vec{x}_1, \dots, \vec{x}_k)$ je lineárně nezávislá.**
>
> > [!note]- Důkaz (sporem)
> > Nechť je posloupnost LZ. Pak je některý vektor kombinací předchozích; vezměme první takový $\vec{x}_i$. Tedy $\vec{x}_i \in \operatorname{span}\{\vec{x}_1, \dots, \vec{x}_{i-1}\}$ a $(\vec{x}_1, \dots, \vec{x}_{i-1})$ je LN:
> >
> > $$
> > \vec{x}_i = \sum_{j=1}^{i-1}\alpha_j\vec{x}_j.
> > $$
> >
> > Na rovnost použijeme $A$ a jinak ji vynásobíme $\lambda_i$:
> >
> > $$
> > \lambda_i\sum_{j=1}^{i-1}\alpha_j\vec{x}_j = \lambda_i\vec{x}_i = A\vec{x}_i = A\Big(\sum_{j=1}^{i-1}\alpha_j\vec{x}_j\Big) = \sum_{j=1}^{i-1}\alpha_jA\vec{x}_j = \sum_{j=1}^{i-1}\alpha_j\lambda_j\vec{x}_j.
> > $$
> >
> > Odečtením $\vec{0} = \sum_{j=1}^{i-1}\alpha_j(\lambda_j - \lambda_i)\vec{x}_j$. Posloupnost $(\vec{x}_1, \dots, \vec{x}_{i-1})$ je [[lineární nezávislost|LN]], takže $\alpha_j(\lambda_j - \lambda_i) = 0$, a protože $\lambda_j \neq \lambda_i$, je $\alpha_j = 0$ pro všechna $j$. Pak $\vec{x}_i = \vec{0}$, což je spor s tím, že vlastní vektor je nenulový.

^veta-ln-vlastnich-vektoru

> [!lidsky] Lidsky
> Každé vlastní číslo „natahuje“ svůj směr jinak. Kdyby šel jeden vlastní vektor poskládat z ostatních, musel by se natahovat zároveň jejich čísly i svým, a to při různých číslech nejde. Proto směry k různým vlastním číslům nikdy neleží „v rovině ostatních“.

> [!example] Příklad
> $A = \begin{pmatrix} 3 & 0 \\ 1 & 2 \end{pmatrix}$ má vlastní vektor $(0; 1)$ k $2$ a $(1; 1)$ k $3$. Podle věty je $((0; 1), (1; 1))$ LN, což sedí: $\det\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix} = -1 \neq 0$. Nepříklad: $(1; 1)$ a $(2; 2)$ jsou vlastní vektory k témuž číslu $3$ a LN nejsou, předpoklad „různá vlastní čísla“ je tedy nutný.

> [!pozor] „LN vektory“ je nepořádná formulace (pozn. 11.28)
> Lineární nezávislost je vlastnost **posloupnosti** jako celku, ne jednotlivých vektorů. Zkratku „vlastní vektory k různým vlastním číslům jsou LN“ používej jen tehdy, když umíš říct, že jde o posloupnost $(\vec{x}_1, \dots, \vec{x}_k)$.

> [!veta] Důsledek 11.29
> ==Buď $\dim L = n$ a nechť $A \in \operatorname{Lin}(L)$ má $n$ vzájemně různých vlastních čísel.== Potom **$A$ je [[diagonalizovatelný operátor|diagonalizovatelný]].** Stejně: **matice $A \in \mathbb{F}^{n \times n}$ s $n$ vzájemně různými vlastními čísly je diagonalizovatelná.**
>
> > [!note]- Důkaz
> > Ke každému z $n$ různých vlastních čísel vezmeme jeden vlastní vektor. Podle věty 11.26 je posloupnost těchto $n$ vektorů LN, a protože $\dim L = n$, je to [[věta o bázi z n vektorů|báze]]. Báze z vlastních vektorů znamená diagonalizovatelnost.

^dusledek-ruzna-vlastni-cisla

> [!lidsky] Lidsky
> Když charakteristický polynom vyjde se samými jednoduchými kořeny, je vyhráno: stačí ke každému kořeni najít jeden vlastní vektor a báze je hotová, nic dalšího se kontrolovat nemusí.

> [!example] Příklad
> $\begin{pmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{pmatrix}$ je [[horní trojúhelníková matice|horní trojúhelníková]], vlastní čísla jsou na diagonále: $1$, $4$, $6$, tři různá. Je tedy diagonalizovatelná, aniž bychom počítali vlastní vektory. Nepříklad: $E_2$ má jediné vlastní číslo $1$, a přesto je diagonalizovatelná (už je diagonální). Důsledek tedy obrátit nejde.

> [!example] Příklad 11.31 · $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \in \mathbb{C}^{2 \times 2}$
> $$
> p_N(\lambda) = \det(N - \lambda E) = \begin{vmatrix} -\lambda & 1 \\ 0 & -\lambda \end{vmatrix} = \lambda^2.
> $$
>
> Jediné vlastní číslo je $\lambda = 0$ s [[algebraická násobnost|algebraickou násobností]] $2$. Vlastní podprostor je $\ker N = \operatorname{span}\{(1; 0)\}$, tedy [[geometrická násobnost]] je jen $1$. Z jediné přímky vlastních vektorů bázi $\mathbb{C}^2$ nesestavíš, **$N$ není diagonalizovatelná** ani nad $\mathbb{C}$.

## §3 Kritérium diagonalizovatelnosti

Překážky diagonalizace jsou tedy dvě: charakteristický polynom nemusí mít dost kořenů (otočení nad $\mathbb{R}$) a k vícenásobnému kořeni nemusí být dost vlastních vektorů ($N$). Víc vlastních vektorů, než je násobnost kořene, ale nikdy není:

> [!veta] Věta 11.30\*
> ==Buď $L$ lineární prostor nad $\mathbb{F}$, $\dim L < \infty$, $A \in \operatorname{Lin}(L)$.== Potom **geometrická násobnost každého vlastního čísla je menší nebo rovna jeho algebraické násobnosti.**
>
> > [!note]- Důkaz
> > Buď $\mu$ vlastní číslo a $(\vec{x}_1, \dots, \vec{x}_k)$ báze jeho vlastního podprostoru, tedy $k$ je geometrická násobnost. [[věta o doplnění na bázi|Doplníme]] ji na bázi $\mathcal{X} = (\vec{x}_1, \dots, \vec{x}_n)$ prostoru $L$. Protože $A\vec{x}_i = \mu\vec{x}_i$ pro $i \le k$, má matice blokový tvar
> >
> > $$
> > [A]^{\mathcal{X}} = \begin{pmatrix} \mu E_k & B \\ O & D \end{pmatrix}, \qquad p_A(x) = \det([A]^{\mathcal{X}} - xE_n) = (\mu - x)^k\,p_D(x)
> > $$
> >
> > (rozvojem podle prvních $k$ sloupců). Tedy $\mu$ je aspoň $k$-násobný kořen $p_A$.

^veta-geom-alg

> [!lidsky] Lidsky
> Algebraická násobnost je „kapacita“, kolik nezávislých vlastních vektorů se k danému číslu vejde; geometrická říká, kolik jich opravdu je. Kapacita se nikdy nepřekročí, jen nemusí být naplněná.

> [!example] Příklad
> $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$: algebraická násobnost $2$ je $2$, geometrická $1$ ($1 < 2$, kapacita nenaplněná). $2E_2$: obě násobnosti jsou $2$ (naplněná). Matice, která by měla geometrickou $3$ a algebraickou $2$, neexistuje.

> [!veta] Věta 11.32 · kritérium diagonalizovatelnosti
> ==Buď $L$ lineární prostor nad $\mathbb{F}$, $\dim L = n \in \mathbb{N}$, $A \in \operatorname{Lin}(L)$.== Potom **$A$ je diagonalizovatelný, právě když**
>
> - **$A$ má $n$ vlastních čísel včetně algebraických násobností** (tj. $p_A$ se nad $\mathbb{F}$ rozloží na kořenové činitele) **a**
> - **geometrická násobnost každého vlastního čísla se rovná jeho algebraické násobnosti.**
>
> > [!note]- Důkaz
> > ($\Rightarrow$) Nechť $\mathcal{X} = (\vec{x}_{11}, \dots, \vec{x}_{1k_1}, \vec{x}_{21}, \dots, \vec{x}_{2k_2}, \dots)$ je báze z vlastních vektorů, seřazená tak, že prvních $k_1$ patří k $\lambda_1$, dalších $k_2$ k $\lambda_2$ atd. (čísla $\lambda_i$ vzájemně různá). Pak
> >
> > $$
> > [A]^{\mathcal{X}} = \operatorname{diag}(\underbrace{\lambda_1, \dots, \lambda_1}_{k_1}, \underbrace{\lambda_2, \dots, \lambda_2}_{k_2}, \dots), \qquad p_A(t) = \det([A]^{\mathcal{X}} - tE) = (\lambda_1 - t)^{k_1}(\lambda_2 - t)^{k_2}\cdots.
> > $$
> >
> > Polynom se tedy rozloží na kořenové činitele, $k_1 + k_2 + \cdots = n$, a algebraická násobnost $\lambda_i$ je $k_i$. Vlastní podprostor k $\lambda_i$ obsahuje LN posloupnost $(\vec{x}_{i1}, \dots, \vec{x}_{ik_i})$, takže geometrická násobnost je $\ge k_i$, a podle věty 11.30\* $\le k_i$. Rovnají se.
> >
> > ($\Leftarrow$) Pro každé vlastní číslo $\lambda_i$ vezmeme bázi $(\vec{x}_{i1}, \dots, \vec{x}_{ik_i})$ jeho vlastního podprostoru; $k_i$ je geometrická $=$ algebraická násobnost, takže dohromady máme $\sum k_i = n$ vektorů. Zbývá LN. Nechť $\sum_{i}\sum_{j}\alpha_{ij}\vec{x}_{ij} = \vec{0}$ a označme $\vec{y}_i = \sum_j\alpha_{ij}\vec{x}_{ij}$, takže $\vec{y}_1 + \vec{y}_2 + \cdots = \vec{0}$. Každé nenulové $\vec{y}_i$ je vlastní vektor k $\lambda_i$; kdyby některé nenulové byly, dostali bychom netriviální kombinaci vlastních vektorů k různým vlastním číslům rovnou nule, spor s větou 11.26. Tedy $\vec{y}_i = \vec{0}$ pro všechna $i$, a z LN bází vlastních podprostorů $\alpha_{ij} = 0$.

^veta-kriterium-diagonalizovatelnosti

> [!lidsky] Lidsky
> Diagonalizace potřebuje $n$ nezávislých vlastních vektorů. Vlastní čísla dohromady nabízejí kapacitu nejvýš $n$ (součet algebraických násobností). Diagonalizovat jde, právě když je kapacita plná ([[věta o geometrické a algebraické násobnosti]]) ($n$ kořenů) a každé vlastní číslo ji celou naplní (geometrická $=$ algebraická).

> [!example] Příklad
> $\begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}$ má vlastní čísla $4$ (jednoduché) a $1$ (algebraická násobnost $2$). Vlastní podprostor k $1$ je $\ker(A - E) = \{x_1 + x_2 + x_3 = 0\}$, rovina, geometrická násobnost $2$. Obě podmínky platí, matice **je** diagonalizovatelná. Nepříklad: $\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}$ má u $\lambda = 1$ algebraickou násobnost $2$, ale $\operatorname{rank}(A - E) = 2$, takže geometrickou jen $1$: **není**.

> [!veta] Důsledek 11.33
> ==Buď $A \in \mathbb{C}^{n \times n}$.== Potom **$A$ je diagonalizovatelná, právě když se geometrická násobnost každého vlastního čísla rovná algebraické.**

^dusledek-kriterium-nad-c

> [!lidsky] Lidsky
> Nad $\mathbb{C}$ má podle [[základní věta algebry|základní věty algebry]] každý polynom stupně $n$ právě $n$ kořenů, takže první podmínka platí vždy a kontroluje se jen druhá.

> [!example] Příklad
> Otočení o $90°$: nad $\mathbb{C}$ má jednoduchá vlastní čísla $\pm\mathrm{i}$, obě násobnosti jsou $1$, diagonalizovatelné **je**. Nad $\mathbb{R}$ selže první podmínka (žádný kořen). $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ selže i nad $\mathbb{C}$ na druhé podmínce ($1 \neq 2$).

> [!pozor] Postup u konkrétní matice
> 1. Spočti $p_A$ a jeho kořeny s násobnostmi; nad $\mathbb{R}$ zkontroluj, že jich je $n$.
> 2. Jsou-li všechny jednoduché, hotovo (důsledek 11.29).
> 3. U každého vícenásobného $\lambda$ spočti geometrickou násobnost jako $n - \operatorname{rank}(A - \lambda E)$ ([[věta o dimenzi jádra a obrazu]]) a porovnej. U jednoduchých kořenů je geometrická násobnost automaticky $1$.

## §4 Diagonální matice jsou prima

S [[diagonální matice|diagonální maticí]] se počítá po prvcích: mocnina, odmocnina, exponenciála. Diagonalizace $A = TDT^{-1}$ to přenese na každou diagonalizovatelnou matici, protože vnitřní $T^{-1}T$ se vykrátí. Tato část (pozn. 11.3\*) není nutná ke zkouškové písemce, ale ukazuje, k čemu je diagonalizace dobrá.

### Odmocnina z matice (úloha 11.34)

Úloha: k $A \in \mathbb{C}^{n \times n}$ najdi $B$ s $B^2 = A$. Pro diagonální matici je to snadné:

$$
A = \begin{pmatrix} \lambda_1 & & O \\ & \ddots & \\ O & & \lambda_n \end{pmatrix} \implies B = \begin{pmatrix} \sqrt{\lambda_1} & & O \\ & \ddots & \\ O & & \sqrt{\lambda_n} \end{pmatrix}, \qquad B^2 = A.
$$

Obecněji, je-li $A = TDT^{-1}$ s $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, položíme $B = T\sqrt{D}\,T^{-1}$ se $\sqrt{D} = \operatorname{diag}(\sqrt{\lambda_1}, \dots, \sqrt{\lambda_n})$ a

$$
B^2 = T\sqrt{D}\,\underbrace{T^{-1}T}_{E}\,\sqrt{D}\,T^{-1} = T\,D\,T^{-1} = A.
$$

> [!definice] Definice · pozn. 12.39 ♥ a poznámka za úlohou 11.34
> Matice $A \in \mathbb{R}^{n \times n}$ se nazývá *symetrická*, jestliže $A = A^{\mathsf{T}}$, tedy $a_{ij} = a_{ji}$ pro všechna $i, j$.
>
> Symetrická matice $A \in \mathbb{R}^{n \times n}$ se nazývá *pozitivně semidefinitní* (značíme $A \ge 0$), jestliže má všechna vlastní čísla nezáporná.

^def-pozitivne-semidefinitni

> [!lidsky] Lidsky
> Symetrická matice je souměrná podle diagonály ([[transponovaná matice|transpozice]] ji nezmění). Každá reálná symetrická matice je diagonalizovatelná a má reálná vlastní čísla (dokáže se v kap. 13), což je potřeba pro odmocninu níže. Pozitivně semidefinitní je taková, která žádný ze svých vlastních směrů nepřevrací, jen natahuje nebo zkracuje (nebo vynuluje).

> [!example] Příklad
> $\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$ je symetrická, $\begin{pmatrix} 1 & 2 \\ 3 & 5 \end{pmatrix}$ ne. $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ má vlastní čísla $1$ a $3$, je **pozitivně semidefinitní**. $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ je symetrická, ale má vlastní čísla $3$ a $-1$, pozitivně semidefinitní **není** (směr $(1; -1)$ převrátí).

> [!veta] Věta · poznámka za úlohou 11.34
> ==Buď $A \in \mathbb{R}^{n \times n}$ pozitivně semidefinitní.== Potom **existuje právě jedna pozitivně semidefinitní matice $B$ taková, že $B^2 = A$.** Nazývá se *odmocnina z matice* $A$ a značí se $B = \sqrt{A}$.

^veta-odmocnina

> [!lidsky] Lidsky
> Odmocnina z matice je matice, která udělá „půlku“ toho, co $A$: natahuje stejné vlastní směry, ale jen odmocninou koeficientu, takže dvakrát po sobě dá $A$. Odmocnin $B^2 = A$ bývá víc (třeba se znaménky $\pm$), požadavek $B \ge 0$ vybere jedinou.

> [!example] Příklad · $\sqrt{\begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}}$
> $A = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ má vlastní čísla $9$ (vektor $(1; 1)$) a $1$ (vektor $(1; -1)$), tedy $T = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$, $D = \operatorname{diag}(9, 1)$, $T^{-1} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$. Pak
>
> $$
> \sqrt{A} = T\begin{pmatrix} 3 & 0 \\ 0 & 1 \end{pmatrix}T^{-1} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}\begin{pmatrix} 3 & 3 \\ 1 & -1 \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}.
> $$
>
> Kontrola: $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$. ✓ Nepříklad jednoznačnosti bez $B \ge 0$: $E_2$ má odmocniny $E_2$, $-E_2$, $\operatorname{diag}(1, -1)$ i $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, pozitivně semidefinitní je jen $E_2$.

> [!obrazek] Odmocnina dělá „půlku“ natažení
> ![[lag17-odmocnina.png]]
> *Modrá je jednotková kružnice. Vlevo oranžová elipsa je její obraz při $B = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$: podél zelené přímky $\operatorname{span}\{(1; 1)\}$ natažení $3\times$, podél červené $\operatorname{span}\{(1; -1)\}$ $1\times$. Vpravo zelená elipsa je obraz při $A = B^2$: tytéž směry, natažení $9\times$ a $1\times$.*

### Nilpotentní matice

> [!definice] Definice · pozn. 11.43
> Buď $L$ lineární prostor nad $\mathbb{F}$. Operátor $N \in \operatorname{Lin}(L)$ (matice $N \in \mathbb{F}^{n \times n}$) se nazývá *nilpotentní*, jestliže existuje $k \in \mathbb{N}_0$ takové, že $N^k = O$.

^def-nilpotentni

> [!lidsky] Lidsky
> Nilpotentní matice po několika opakováních „všechno vynuluje“: každým krokem posune vektory o patro níž, až z nich nic nezbude. Je to opak regulární matice, která nikdy nic nevynuluje.

> [!example] Příklad
> $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$: $N^2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$. Ostře horní trojúhelníková $\begin{pmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{pmatrix}$ má $N^2 = \begin{pmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}$ a $N^3 = O$. Nepříklad: $\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ nilpotentní není, rovná se své druhé mocnině.

**Diagonalizovatelná [[nilpotentní matice]] je nulová.** Je-li $A = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ a $A^k = O$, pak

$$
A^k = \operatorname{diag}(\lambda_1^k, \dots, \lambda_n^k) = O \implies \lambda_1 = \cdots = \lambda_n = 0.
$$

Obecně z $A = TDT^{-1}$ a $A^k = TD^kT^{-1} = O$ plyne $D^k = O$, tedy $D = O$ a $A = TOT^{-1} = O$. Matice $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ je nenulová a $N^2 = O$, takže diagonalizovatelná být nemůže: druhý důkaz příkladu 11.31.

> [!obrazek] Co dělá nilpotentní $N$
> ![[lag17-nilpotentni.png]]
> *Vlevo modrý jednotkový čtverec se zeleným $\vec{e}_1$ a oranžovým $\vec{e}_2$. Uprostřed po použití $N$: $\vec{e}_1$ se vynuluje (červený bod), $\vec{e}_2$ přejde na $\vec{e}_1$ a čtverec se zplacatí na úsečku na ose $x$. Vpravo po druhém použití zbude jen počátek, $N^2 = O$.*

### Komutující matice

> [!definice] Definice
> Matice $A, B \in \mathbb{F}^{n \times n}$ *komutují*, jestliže $AB = BA$.

^def-komutujici

> [!lidsky] Lidsky
> U čísel na pořadí násobení nezáleží, u [[součin matic|matic]] obecně ano. Komutující matice jsou dvojice, u kterých je jedno, které zobrazení provedeš dřív. Diagonální matice komutují vždy, protože se násobí po prvcích.

> [!example] Příklad
> $\operatorname{diag}(1, 2)\operatorname{diag}(3, 4) = \operatorname{diag}(3, 8) = \operatorname{diag}(3, 4)\operatorname{diag}(1, 2)$. Nepříklad: $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, ale v opačném pořadí vyjde $\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$.

Pro diagonalizovatelné $A = T_1D_1T_1^{-1}$ a $B = T_2D_2T_2^{-1}$ je obecně $AB = T_1D_1T_1^{-1}T_2D_2T_2^{-1}$ a nic se nevykrátí. Jsou-li ale **diagonalizovatelné stejnou maticí** $T = T_1 = T_2$ (mají společnou bázi z vlastních vektorů), pak

$$
AB = TD_1T^{-1}TD_2T^{-1} = TD_1D_2T^{-1} = TD_2D_1T^{-1} = BA.
$$

> [!navic] Platí i obrácení
> Dvě diagonalizovatelné matice, které komutují, jdou diagonalizovat stejnou maticí $T$ (mají společnou bázi z vlastních vektorů). Důkaz se zde neuvádí. Třeba $A$ a $\sqrt{A}$ komutují, protože mají tytéž vlastní vektory.

## §5 Soustavy diferenciálních rovnic a kmity

Rovnice $y' = \lambda y$ pro neznámou funkci $y(x)$ má řešení právě $y = c\,\mathrm{e}^{\lambda x}$, kde $c = y(0)$ (exponenciála „přežije“ derivování). Soustava, ve které jsou rovnice provázané, se řeší hůř:

$$
\begin{aligned}
y_1' &= 2y_1 + 3y_2 \\
y_2' &= y_1 - 2y_2
\end{aligned}
\qquad\iff\qquad
\begin{pmatrix} y_1 \\ y_2 \end{pmatrix}' = \underbrace{\begin{pmatrix} 2 & 3 \\ 1 & -2 \end{pmatrix}}_{A}\begin{pmatrix} y_1 \\ y_2 \end{pmatrix}.
$$

Kdyby byla matice diagonální, rozpadla by se soustava na nezávislé rovnice $\tilde{y}_1' = \lambda_1\tilde{y}_1$, $\tilde{y}_2' = \lambda_2\tilde{y}_2$ s řešením $\tilde{y}_i = c_i\mathrm{e}^{\lambda_ix}$. [[diagonalizovatelná matice|Diagonalizace]] $A = TDT^{-1}$ a substituce $\vec{\tilde{y}} = T^{-1}\vec{y}$ ji na takovou převedou: $\vec{\tilde{y}}\,' = T^{-1}\vec{y}\,' = T^{-1}A\vec{y} = DT^{-1}\vec{y} = D\vec{\tilde{y}}$. Zpětně $\vec{y} = T\vec{\tilde{y}}$, tedy

$$
\vec{y}(x) = c_1\mathrm{e}^{\lambda_1x}\vec{v}_1 + c_2\mathrm{e}^{\lambda_2x}\vec{v}_2,
$$

kde $\vec{v}_i$ jsou vlastní vektory (sloupce $T$) a $c_1, c_2$ se určí z počátečních podmínek.

> [!example] Výpočet pro $A = \begin{pmatrix} 2 & 3 \\ 1 & -2 \end{pmatrix}$
> $p_A(\lambda) = (2 - \lambda)(-2 - \lambda) - 3 = \lambda^2 - 7$, vlastní čísla $\pm\sqrt{7}$. Pro $\lambda = \sqrt{7}$: $A - \sqrt{7}E = \begin{pmatrix} 2 - \sqrt{7} & 3 \\ 1 & -2 - \sqrt{7} \end{pmatrix}$, druhý řádek dá $y_1 = (2 + \sqrt{7})y_2$, vektor $\vec{v}_1 = (2 + \sqrt{7}; 1)$. Pro $-\sqrt{7}$ obdobně $\vec{v}_2 = (2 - \sqrt{7}; 1)$. Řešení:
>
> $$
> \vec{y}(x) = c_1\mathrm{e}^{\sqrt{7}x}\begin{pmatrix} 2 + \sqrt{7} \\ 1 \end{pmatrix} + c_2\mathrm{e}^{-\sqrt{7}x}\begin{pmatrix} 2 - \sqrt{7} \\ 1 \end{pmatrix}.
> $$

> [!obrazek] Řešení soustavy $\vec{y}\,' = A\vec{y}$
> ![[lag17-ode.png]]
> *Šedé čáry ukazují, kam se stav $(y_1; y_2)$ s rostoucím $x$ pohybuje. Zelená přímka je vlastní směr k $+\sqrt{7}$: řešení na ní exponenciálně rostou. Oranžová je vlastní směr k $-\sqrt{7}$: řešení na ní klesají k nule. Modré křivky jsou konkrétní řešení: složka podél oranžové zaniká, takže se přimknou k zelené.*

> [!navic] Kmity a vlastní frekvence
> Závaží na pružině splňuje $m\ddot{x} = F = -kx$ a kmitá jako $x = A\sin(\omega t + \varphi)$, kde $\omega^2 = k/m$. Most (nebo struna, budova) je spousta spojených závaží: soustava $\ddot{\vec{x}} = -K\vec{x}$ s maticí tuhostí $K$. V bázi z vlastních vektorů $K$ se rozpadne na nezávislé oscilátory $\ddot{\tilde{x}}_i = -\omega_i^2\tilde{x}_i$, kde $\omega_i^2$ jsou vlastní čísla $K$. Vlastní vektory jsou *vlastní módy* kmitání, $\omega_i$ *vlastní frekvence*. Když vnější síla (vítr, pochodující vojáci) kmitá s frekvencí blízko některé $\omega_i$, nastane rezonance. Víc v předmětu Diferenciální rovnice.

## §6 Jordanův kanonický tvar

Co s maticemi, které diagonalizovat nejde? Jdou „skoro diagonalizovat“. Pro zkoušku z tohoto oddílu (pozn. 11.4\*) stačí vědět, co Jordanův tvar je a že existuje.

> [!definice] Definice · pozn. 11.36
> Buď $\lambda \in \mathbb{F}$, $k \in \mathbb{N}$. Matice
>
> $$
> J_{\lambda, k} = \begin{pmatrix} \lambda & 1 & & O \\ & \lambda & \ddots & \\ & & \ddots & 1 \\ O & & & \lambda \end{pmatrix} \in \mathbb{F}^{k \times k}
> $$
>
> ($\lambda$ na diagonále, jedničky těsně nad ní, jinde nuly) se nazývá *Jordanova buňka*. Matice $J$ je v *Jordanově tvaru*, jestliže je blokově diagonální s Jordanovými buňkami na diagonále:
>
> $$
> J = \begin{pmatrix} J_{\lambda_1, k_1} & & O \\ & \ddots & \\ O & & J_{\lambda_s, k_s} \end{pmatrix}.
> $$

^def-jordanova-bunka

> [!lidsky] Lidsky
> Jordanova buňka je diagonální matice s jedním vlastním číslem, ke které je přidaná „schodová“ [[nilpotentní matice|nilpotentní]] část: $J_{\lambda, k} = \lambda E_k + N_k$, kde $N_k$ má jedničky těsně nad diagonálou. Buňka $1 \times 1$ je obyčejné číslo $(\lambda)$, takže diagonální matice je speciální případ Jordanova tvaru.

> [!example] Příklad
> $J_{3,2} = \begin{pmatrix} 3 & 1 \\ 0 & 3 \end{pmatrix}$, $J_{0,2} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = N$, $J_{5,1} = (5)$. Matice $\begin{pmatrix} 3 & 1 \\ 0 & 2 \end{pmatrix}$ v Jordanově tvaru **není**: jednička nad diagonálou stojí mezi různými čísly $3$ a $2$, nepatří do žádné buňky.

> [!veta] Věta 11.37 a důsledek 11.38 · Jordanův rozklad
> ==Buď $L$ lineární prostor nad $\mathbb{F}$, $\dim L = n \in \mathbb{N}$, a nechť $A \in \operatorname{Lin}(L)$ má právě $n$ vlastních čísel včetně násobností.== Potom **existuje báze $\mathcal{X}$ prostoru $L$ taková, že $[A]^{\mathcal{X}}$ je v Jordanově tvaru.**
>
> Speciálně: **každá matice $A \in \mathbb{C}^{n \times n}$ je [[podobné matice|podobná]] matici v Jordanově tvaru**, $A = TJT^{-1}$. Důkaz v plné obecnosti se zde neuvádí.

^veta-jordan

> [!lidsky] Lidsky
> Diagonalizovat jde jen někdy, ale „skoro diagonalizovat“ vždy (nad $\mathbb{C}$): v dobře zvolené bázi má každá matice na diagonále vlastní čísla a nad ní nanejvýš pár jedniček, které chybějící vlastní vektory „slepí“ do řetízků. Tvar je jednoznačný až na pořadí buněk, proto *kanonický*.

> [!example] Příklad
> Matice v Jordanově tvaru z buněk $J_{0,2}$, $J_{3,1}$, $J_{3,3}$ (níže na obrázku) má charakteristický polynom $\lambda^2(\lambda - 3)^4$: vlastní číslo $0$ s algebraickou násobností $2$ a $3$ s algebraickou násobností $4$. Každá buňka nese jediný vlastní vektor, takže geometrická násobnost $0$ je $1$ (jedna buňka) a $3$ je $2$ (dvě buňky). Jordanův tvar je diagonální, právě když jsou všechny buňky $1 \times 1$, tedy právě když je matice diagonalizovatelná.

> [!obrazek] Matice v Jordanově tvaru
> ![[lag17-jordan.png]]
> *Zelená buňka $J_{0,2}$, oranžová $J_{3,1}$ a modrá $J_{3,3}$. Na diagonále stojí vlastní čísla, jedničky jsou jen uvnitř buněk těsně nad diagonálou, mimo buňky samé nuly (šedé).*

> [!navic]- Pro zájem: dimenze 2 a mocniny Jordanovy buňky (tvrzení 11.39 a 11.40)
> Pro $A \in \operatorname{Lin}(L)$, $\dim L = 2$, nad $\mathbb{C}$ nastane jedna ze tří možností:
>
> ![[lag17-rozhodovani.png]]
>
> **Tvrzení 11.39.** Má-li $A$ jediné vlastní číslo $\lambda$ algebraické násobnosti $2$ a geometrické násobnosti $1$, existuje báze $\mathcal{X} = (\vec{x}, \vec{y})$ s $[A]^{\mathcal{X}} = \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}$. Chceme tedy $A\vec{x} = \lambda\vec{x}$ a $A\vec{y} = \vec{x} + \lambda\vec{y}$, neboli pro $B = A - \lambda\,\mathrm{id}$: $B\vec{x} = \vec{0}$, $B\vec{y} = \vec{x}$, $[B]^{\mathcal{X}} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$.
>
> *Konstrukce.* $\ker B$ je vlastní podprostor, $\operatorname{def} B = 1$, takže $\operatorname{rank} B = 1$ a $\operatorname{im} B = \operatorname{span}\{\vec{x}\}$ pro nějaké $\vec{x} \neq \vec{0}$. Protože $B\vec{x} \in \operatorname{im} B$, je $B\vec{x} = \mu\vec{x}$, tedy $A\vec{x} = B\vec{x} + \lambda\vec{x} = (\mu + \lambda)\vec{x}$; jediné vlastní číslo je $\lambda$, proto $\mu = 0$ a $B\vec{x} = \vec{0}$. Vezmeme $\vec{z} \notin \ker B$; pak $B\vec{z} = \alpha\vec{x}$ s $\alpha \neq 0$ a $\vec{y} = \frac{1}{\alpha}\vec{z}$ splňuje $B\vec{y} = \vec{x}$.
>
> **Mocniny.** $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}^2 = \begin{pmatrix} \lambda^2 & 2\lambda \\ 0 & \lambda^2 \end{pmatrix}$, $\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}^k = \begin{pmatrix} \lambda^k & k\lambda^{k-1} \\ 0 & \lambda^k \end{pmatrix}$, třeba $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}^3 = \begin{pmatrix} 8 & 12 \\ 0 & 8 \end{pmatrix}$. Obecně $J_{\lambda, k} = \lambda E + N$, kde $\lambda E$ a $N$ [[komutující matice|komutují]], takže platí binomická věta a řada se utne, protože $N^k = O$:
>
> $$
> (J_{\lambda, k})^\ell = (\lambda E + N)^\ell = \lambda^\ell E + \ell\lambda^{\ell-1}N + \binom{\ell}{2}\lambda^{\ell-2}N^2 + \cdots + N^\ell.
> $$
>
> Mocnina celé matice v Jordanově tvaru se počítá po buňkách: $J^\ell = \operatorname{diag}(J_{\lambda_1, k_1}^\ell, \dots, J_{\lambda_s, k_s}^\ell)$.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že vlastní vektory $\vec{x}_1, \dots, \vec{x}_k$ příslušné vzájemně různým vlastním číslům tvoří LN posloupnost.
> Sporem: vezmi **první** $\vec{x}_i$, který je kombinací předchozích, $\vec{x}_i = \sum_{j<i}\alpha_j\vec{x}_j$, přičemž $(\vec{x}_1, \dots, \vec{x}_{i-1})$ je LN. Použij $A$ a porovnej s $\lambda_i$-násobkem: $\vec{0} = \sum_{j<i}\alpha_j(\lambda_j - \lambda_i)\vec{x}_j$. Z LN a **$\lambda_j \neq \lambda_i$** plyne $\alpha_j = 0$, tedy $\vec{x}_i = \vec{0}$, **spor** s nenulovostí vlastního vektoru.

> [!karta|02]- Proč je matice $n \times n$ s $n$ vzájemně různými vlastními čísly diagonalizovatelná?
> Ke každému vlastnímu číslu vezmi jeden vlastní vektor. Jsou k **různým** vlastním číslům, takže tvoří **LN posloupnost** (věta 11.26). $n$ LN vektorů v prostoru dimenze $n$ je **báze**, a báze z vlastních vektorů znamená diagonalizovatelnost.

> [!karta|03]- Musí mít diagonalizovatelná matice $n \times n$ vzájemně různá vlastní čísla?
> **Ne**, důsledek 11.29 obrátit nejde. $E_n$ je diagonální (tedy diagonalizovatelná) a má jediné vlastní číslo $1$ s algebraickou i geometrickou násobností $n$. Různá vlastní čísla jsou **postačující**, ne nutná podmínka.

> [!karta|04]- Proč není $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ diagonalizovatelná ani nad $\mathbb{C}$? Uveď dva důvody.
> (1) $p_N(\lambda) = \lambda^2$, vlastní číslo $0$ má **algebraickou násobnost $2$**, ale $\ker N = \operatorname{span}\{(1; 0)\}$, **geometrickou $1$**: báze z vlastních vektorů neexistuje. (2) $N^2 = O$: diagonalizovatelná **nilpotentní** matice má všechna vlastní čísla $0$, tedy $D = O$ a $N = TOT^{-1} = O$, ale $N \neq O$.

> [!karta|05]- Které dvě překážky mohou bránit diagonalizaci? Uveď příklad na každou.
> (1) $p_A$ **nemá $n$ kořenů** v tělese: otočení o $90°$ nad $\mathbb{R}$, $p_A(\lambda) = \lambda^2 + 1$. (2) U některého vlastního čísla je **geometrická násobnost menší než algebraická**: $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$, kde $1 < 2$. Kritérium 11.32 říká, že jiné překážky nejsou.

> [!karta|06]- Ukaž implikaci ($\Rightarrow$) kritéria: proč má diagonalizovatelný operátor geometrické násobnosti rovné algebraickým?
> V bázi z vlastních vektorů seřazené podle vlastních čísel je $[A]^{\mathcal{X}} = \operatorname{diag}(\lambda_1, \dots, \lambda_1, \lambda_2, \dots)$ s $\lambda_i$ celkem $k_i$-krát, takže **$p_A(t) = (\lambda_1 - t)^{k_1}(\lambda_2 - t)^{k_2}\cdots$**: algebraická násobnost $\lambda_i$ je $k_i$ a kořenů je $n$. Vlastní podprostor k $\lambda_i$ obsahuje $k_i$ LN bázových vektorů, geometrická je tedy $\ge k_i$, a podle **věty 11.30** $\le k_i$.

> [!karta|07]- Proč nad $\mathbb{C}$ stačí k diagonalizovatelnosti kontrolovat jen geometrické násobnosti?
> Kritérium má dvě podmínky: $n$ vlastních čísel s násobnostmi a geometrická $=$ algebraická. Nad $\mathbb{C}$ má podle **základní věty algebry** každý polynom stupně $n$ právě $n$ kořenů s násobnostmi, takže **první podmínka platí vždy** (důsledek 11.33).

> [!karta|08]- Jak najdeš matici $B$ s $B^2 = A$, je-li $A = TDT^{-1}$ diagonalizovatelná? Proč to funguje?
> **$B = T\sqrt{D}\,T^{-1}$**, kde $\sqrt{D} = \operatorname{diag}(\sqrt{\lambda_1}, \dots, \sqrt{\lambda_n})$. Pak $B^2 = T\sqrt{D}\,T^{-1}T\sqrt{D}\,T^{-1} = T\sqrt{D}^2T^{-1} = TDT^{-1} = A$: vnitřní **$T^{-1}T = E$ se vykrátí** a diagonální matice se umocňují po prvcích.

> [!karta|09]- Proč se u odmocniny z matice požaduje $B \ge 0$? Kolik matic $B$ splňuje $B^2 = E_2$?
> Bez podmínky odmocnina **není jednoznačná**: $B^2 = E_2$ splňuje $E_2$, $-E_2$, $\operatorname{diag}(1, -1)$, $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ a nekonečně mnoho dalších. **Pozitivně semidefinitní** (symetrická s vlastními čísly $\ge 0$) je jen $E_2$; pro $A \ge 0$ je taková $B$ právě jedna, $\sqrt{A}$.

> [!karta|10]- Proč je diagonalizovatelná nilpotentní matice nulová?
> $A = TDT^{-1}$ a $A^k = O$ dává $TD^kT^{-1} = O$, tedy **$D^k = \operatorname{diag}(\lambda_1^k, \dots, \lambda_n^k) = O$** a všechna $\lambda_i = 0$. Pak $D = O$ a **$A = TOT^{-1} = O$**. Nenulová nilpotentní matice (třeba $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$) proto diagonalizovatelná není.

> [!karta|11]- Proč komutují dvě matice diagonalizovatelné stejnou maticí $T$?
> $A = TD_1T^{-1}$, $B = TD_2T^{-1}$: $AB = TD_1T^{-1}TD_2T^{-1} = TD_1D_2T^{-1}$ a **diagonální matice komutují**, $D_1D_2 = D_2D_1$, takže $AB = TD_2D_1T^{-1} = BA$. S různými $T_1 \neq T_2$ se $T_1^{-1}T_2$ nevykrátí a komutovat nemusí.

> [!karta|12]- Jak pomůže diagonalizace vyřešit soustavu $\vec{y}\,' = A\vec{y}$?
> Pro $A = TDT^{-1}$ a substituci $\vec{\tilde{y}} = T^{-1}\vec{y}$ je $\vec{\tilde{y}}\,' = D\vec{\tilde{y}}$: soustava se **rozpadne na nezávislé rovnice** $\tilde{y}_i' = \lambda_i\tilde{y}_i$ s řešením $\tilde{y}_i = c_i\mathrm{e}^{\lambda_ix}$. Zpět: **$\vec{y} = \sum_i c_i\mathrm{e}^{\lambda_ix}\vec{v}_i$**, kde $\vec{v}_i$ jsou vlastní vektory (sloupce $T$) a $c_i$ dají počáteční podmínky.

> [!karta|13]- Proč má každá komplexní matice Jordanův tvar, ale reálná nad $\mathbb{R}$ obecně ne?
> Jordanova věta předpokládá, že $A$ má **$n$ vlastních čísel včetně násobností**, protože na diagonále Jordanova tvaru stojí právě ta. Nad $\mathbb{C}$ to zaručí **základní věta algebry**. Nad $\mathbb{R}$ může kořen chybět: otočení o $90°$ ($\lambda^2 + 1$) nemá reálné vlastní číslo, a tak nad $\mathbb{R}$ Jordanův tvar nemá.

> [!karta|14]- Kdy je Jordanův tvar matice diagonální?
> Právě když jsou **všechny Jordanovy buňky $1 \times 1$**, a to je právě když je matice **diagonalizovatelná**. Každá buňka nese jen jeden vlastní vektor, takže buňka $k \times k$ s $k > 1$ znamená, že u jejího vlastního čísla chybí vlastní vektory (geometrická $<$ algebraická).

### Příklady na procvičení

> [!priklad|15]- Je $A = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{pmatrix}$ diagonalizovatelná? Rozhodni bez počítání vlastních vektorů.
> $A$ je horní trojúhelníková, vlastní čísla jsou na diagonále: $1$, $4$, $6$. Jsou to **tři různá** vlastní čísla matice $3 \times 3$, takže podle důsledku 11.29 **ano, je diagonalizovatelná**.

> [!priklad|16]- Je $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}$ diagonalizovatelná?
> Vlastní čísla z diagonály: $1$ (algebraická násobnost $2$) a $2$. $A - E = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ má hodnost $2$, takže geometrická násobnost $1$ je $3 - 2 = 1 < 2$. **Není diagonalizovatelná.**

> [!priklad|17]- Je $A = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}$ diagonalizovatelná? Urči vlastní čísla a jejich násobnosti.
> $A - E$ má všechny řádky $(1, 1, 1)$, hodnost $1$, takže $\lambda = 1$ má geometrickou násobnost $3 - 1 = 2$ (rovina $x_1 + x_2 + x_3 = 0$). Stopa $= 6 = 1 + 1 + \lambda_3$ dá $\lambda_3 = 4$ s vektorem $(1; 1; 1)$. $p_A(\lambda) = -(\lambda - 1)^2(\lambda - 4)$: algebraické násobnosti $2$ a $1$ se rovnají geometrickým, **je diagonalizovatelná**, třeba $T = \begin{pmatrix} -1 & -1 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix}$, $D = \operatorname{diag}(1, 1, 4)$.

> [!priklad|18]- Najdi pozitivně semidefinitní matici $B$ s $B^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$.
> $p_A(\lambda) = (5 - \lambda)^2 - 16$, vlastní čísla $9$ (vektor $(1; 1)$) a $1$ (vektor $(1; -1)$). $T = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$, $T^{-1} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$, $B = T\operatorname{diag}(3, 1)T^{-1} = $ **$\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$**. Je symetrická s vlastními čísly $3, 1 \ge 0$; kontrola $B^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ ✓.

> [!priklad|19]- Najdi funkce $f, g$ s $f' = -f + 6g$, $g' = f - 2g$, $f(0) = 1$, $g(0) = 0$.
> $A = \begin{pmatrix} -1 & 6 \\ 1 & -2 \end{pmatrix}$, $p_A(\lambda) = \lambda^2 + 3\lambda - 4 = (\lambda + 4)(\lambda - 1)$. Vlastní vektory $(-2; 1)$ k $-4$ a $(3; 1)$ k $1$. Obecně $(f; g) = a\mathrm{e}^{-4x}(-2; 1) + b\mathrm{e}^{x}(3; 1)$. Podmínky: $-2a + 3b = 1$, $a + b = 0$, tedy $b = \frac{1}{5}$, $a = -\frac{1}{5}$: **$f = \frac{2}{5}\mathrm{e}^{-4x} + \frac{3}{5}\mathrm{e}^{x}$, $g = -\frac{1}{5}\mathrm{e}^{-4x} + \frac{1}{5}\mathrm{e}^{x}$**.

> [!priklad|20]- Je $N = \begin{pmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{pmatrix}$ nilpotentní? Je diagonalizovatelná?
> $N^2 = \begin{pmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}$, $N^3 = O$, tedy **nilpotentní**. Diagonalizovatelná nilpotentní matice je nulová, a $N \neq O$, takže **není diagonalizovatelná**. (Jinak: jediné vlastní číslo $0$ s algebraickou násobností $3$, ale $\operatorname{rank} N = 2$, geometrická jen $1$.)

---
← [[LAG 16 – Vlastní čísla, charakteristický polynom a diagonalizace|18. 11. 2026 Vlastní čísla, charakteristický polynom a diagonalizace]] · [[LAG 18 – Skalární součin a norma|27. 11. 2026 Skalární součin a norma]] →

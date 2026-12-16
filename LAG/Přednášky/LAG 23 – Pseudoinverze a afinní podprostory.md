---
predmet: LAG
prednaska: 23
datum: 2026-12-16
zdroj: "notes.pdf, pozn. 13.24–13.28, def. 8.26, kap. 14.1, pozn. 14.1–14.10"
tags: [prednaska, LAG]
---

# LAG 23 – Pseudoinverze a afinní podprostory

*Přednáška 23 · středa 16. 12. 2026* · [[LAG – Lineární algebra|LAG]] · [poznámky k přednášce, pozn. 13.24 a kap. 14 ↗](https://math.fel.cvut.cz/cz/lide/gromadan/LA26/notes.pdf)

Témata: `(AB)⁻¹ = B⁻¹A⁻¹` `CB = E ⇒ BC = E` `A⁻¹ = VΣ⁻¹Uᵀ` `pravá a levá inverze` `nejkratší vzor` `Mooreova–Penroseova pseudoinverze` `Penroseovy podmínky` `A⁺ = VΣ⁺Uᵀ` `body a vektory` `afinní obal a afinní kombinace` `afinní podprostor a zaměření` `nadrovina` `rovnoběžné, různoběžné, mimoběžné` `Q ⊆ R ⟺ a − b ∈ W` `a − b ∈ V + W`

V [[LAG 22 – Spektrální rozklad a singulární rozklad|LAG 22]] jsme každou matici rozložili jako $A = U\Sigma V^{\mathsf{T}}$. Dnes z rozkladu nejdřív přečteme inverzi regulární matice a pak „co nejlepší inverzi“ matice, která žádnou inverzi nemá: pseudoinverzi, která každému vektoru přiřadí nejkratší vzor jeho průmětu do obrazu. Druhá polovina otevírá kapitolu 14 o geometrii bodů. Přímky a roviny, které nejdou přes počátek, nejsou lineární podprostory, ale afinní; naučíme se rozhodnout, zda jsou dva takové útvary rovnoběžné, různoběžné nebo mimoběžné.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| inverze součinu | $(AB)^{-1} = B^{-1}A^{-1}$, pořadí se otočí | ponožky a boty |
| inverze ze SVD | regulární $A = U\Sigma V^{\mathsf{T}}$ $\Rightarrow$ $A^{-1} = V\Sigma^{-1}U^{\mathsf{T}}$ | $\Sigma^{-1} = \operatorname{diag}(1/\sigma_i)$ |
| pravá / levá inverze | $AB = E$ / $CA = E$, u obdélníkových matic nejsou jednoznačné | $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ má pravou |
| pseudoinverze $A^+$ | $\vec{y} \mapsto$ nejkratší $\vec{x}$, pro které je $A\vec{x}$ průmět $\vec{y}$ do $\operatorname{im}A$ | $(1\ \ 1)^+ = \frac{1}{2}(1; 1)$ |
| Penroseovy podmínky | $AA^+A = A$, $A^+AA^+ = A^+$, $AA^+$ a $A^+A$ symetrické | určují $A^+$ jednoznačně |
| pseudoinverze ze SVD | $A^+ = V\Sigma^+U^{\mathsf{T}}$, $\Sigma^+ = \operatorname{diag}_{n \times m}(1/\sigma_i)$ | $\frac{1}{3}\begin{pmatrix} 2 & -1 \\ 1 & 1 \\ -1 & 2 \end{pmatrix}$ |
| afinní obal dvou bodů | $\operatorname{aff}\{\vec{a}, \vec{b}\} = \{(1 - t)\vec{a} + t\vec{b}\}$, přímka přes $\vec{a}$, $\vec{b}$ | $t = \frac{1}{2}$: střed úsečky |
| afinní podprostor ♥ | $Q = \vec{a} + V$, $V \le L$ je zaměření, $\dim Q = \dim V$ | řešení soustavy $\vec{x}_p + S_0$ |
| rovnoběžné ♥ | $V \le W$ nebo $W \le V$ | přímka v rovině |
| různoběžné / mimoběžné ♥ | nejsou rovnoběžné a $Q \cap R \ne \emptyset$ / $= \emptyset$ | mimoběžky až v $\mathbb{R}^3$ |
| test vnoření | $V \le W$: $Q \subseteq R \iff \vec{a} - \vec{b} \in W$ | věta 14.6 |
| test různoběžnosti | nerovnoběžné: různoběžné $\iff \vec{a} - \vec{b} \in V + W$ | věta 14.9 |

## §1 Inverze součinu a inverze ze singulárního rozkladu

> [!veta] Tvrzení (inverze součinu)
> ==Nechť $A, B \in \mathbb{F}^{n \times n}$ jsou [[regulární matice|regulární]].== Potom **$AB$ je regulární a $(AB)^{-1} = B^{-1}A^{-1}$.**
> > [!note]- Důkaz
> > Stačí ověřit, že $B^{-1}A^{-1}$ je inverzí k $AB$: díky [[asociativita násobení matic|asociativitě]]
> > $$
> > (AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AEA^{-1} = AA^{-1} = E.
> > $$
> > U čtvercových matic už z jedné rovnosti $CB = E$ plyne i $BC = E$ (viz [[inverzní matice]]), takže druhou rovnost ověřovat nemusíme.

^veta-inverze-soucinu

> [!lidsky] Lidsky
> Kdo si ráno obuje nejdřív ponožky ($B$) a pak boty ($A$), musí večer zout nejdřív boty ($A^{-1}$) a pak ponožky ($B^{-1}$). Inverze složení vrací kroky v obráceném pořadí.

> [!example] Příklad
> $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, $B = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$, $AB = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$. Pak $B^{-1}A^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} \\ 0 & 1 \end{pmatrix}$ a opravdu $\begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} \frac{1}{2} & -\frac{1}{2} \\ 0 & 1 \end{pmatrix} = E$. Špatné pořadí $A^{-1}B^{-1} = \begin{pmatrix} \frac{1}{2} & -1 \\ 0 & 1 \end{pmatrix}$ inverzí není.

> [!pozor] U obdélníkových matic z $CB = E$ neplyne $BC = E$
> Pro čtvercové matice stačí ověřit jen jednu z rovností $CB = E$, $BC = E$. U obdélníkových to neplatí: v §2 uvidíme $A \in \mathbb{R}^{2 \times 3}$ a $B \in \mathbb{R}^{3 \times 2}$ s $AB = E_2$, ale $BA \ne E_3$ (matice $BA$ má hodnost nejvýš 2).

> [!veta] Tvrzení (inverze ze singulárního rozkladu) · speciální případ věty 13.27
> ==Nechť $A \in \mathbb{R}^{n \times n}$ je regulární a má [[singulární rozklad]] $A = U\Sigma V^{\mathsf{T}}$ se [[singulární hodnota|singulárními hodnotami]] $\sigma_i$.== Potom **$\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_n)$ má všechna $\sigma_i > 0$ a**
> $$
> A^{-1} = V\Sigma^{-1}U^{\mathsf{T}}, \qquad \Sigma^{-1} = \operatorname{diag}\Bigl(\frac{1}{\sigma_1}, \dots, \frac{1}{\sigma_n}\Bigr).
> $$
> > [!note]- Důkaz
> > Regulární $A$ má hodnost $n$, takže singulárních hodnot je $n$ a všechny jsou kladné; $\Sigma$ je tedy regulární diagonální matice. Podle tvrzení o inverzi součinu a protože pro [[ortogonální matice]] je $U^{-1} = U^{\mathsf{T}}$, $(V^{\mathsf{T}})^{-1} = V$:
> > $$
> > A^{-1} = (U\Sigma V^{\mathsf{T}})^{-1} = (V^{\mathsf{T}})^{-1}\Sigma^{-1}U^{-1} = V\Sigma^{-1}U^{\mathsf{T}}.
> > $$

^veta-inverze-svd

> [!lidsky] Lidsky
> $A$ otočí ($V^{\mathsf{T}}$), natáhne podél os ($\Sigma$) a otočí ($U$). Inverze dělá totéž pozpátku: otočí zpět ($U^{\mathsf{T}}$), osy smrští stejným poměrem, jakým se natáhly ($1/\sigma_i$), a otočí zpět ($V$). Geometricky: $A$ posílá $\vec{v}_i \mapsto \sigma_i\vec{u}_i$, takže $A^{-1}$ posílá $\vec{u}_i \mapsto \frac{1}{\sigma_i}\vec{v}_i$.

> [!example] Příklad
> Z [[LAG 22 – Spektrální rozklad a singulární rozklad|LAG 22]] (příklad 21): $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix} = U\Sigma V^{\mathsf{T}}$ s $U = \frac{1}{\sqrt{10}}\begin{pmatrix} 1 & 3 \\ 3 & -1 \end{pmatrix}$, $\Sigma = \operatorname{diag}(3\sqrt{5}, \sqrt{5})$, $V = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$. Pak $V\Sigma^{-1}U^{\mathsf{T}} = \frac{1}{15}\begin{pmatrix} 5 & 0 \\ -4 & 3 \end{pmatrix}$ a to je přesně $A^{-1}$ (zkouška: $A \cdot \frac{1}{15}\begin{pmatrix} 5 & 0 \\ -4 & 3 \end{pmatrix} = E$).

> [!navic] Proč je to užitečné
> Pro výpočet inverze ruční $2 \times 2$ nebo $3 \times 3$ matice je eliminace rychlejší. Vzorec ale ukazuje, kde je inverze „nebezpečná“: malá singulární hodnota $\sigma_n$ se v $A^{-1}$ změní na obrovské $1/\sigma_n$, takže malá chyba ve vstupu se zesílí. Na tom stojí numerická nestabilita téměř singulárních soustav (poznámka k úloze 12.66).

## §2 Pravá a levá inverze, nejkratší vzor

Matice
$$
A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} : \mathbb{R}^3 \to \mathbb{R}^2
$$
z úlohy 13.21 je na ($\operatorname{rank}A = 2$), ale není prostá: [[jádro]] je $\ker A = \operatorname{span}\{(1; -1; 1)\}$. Inverzi tedy nemá. Každý $\vec{y} \in \mathbb{R}^2$ ale nějaký vzor má, takže můžeme pro každý $\vec{y}$ jeden vybrat. Uděláme-li to lineárně, dostaneme matici $B \in \mathbb{R}^{3 \times 2}$. Například z $A(x; 0; y) = (x; y)$ plyne volba $(x; y) \mapsto (x; 0; y)$, tedy $B = \begin{pmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 1 \end{pmatrix}$ (pozn. 13.24).

> [!definice] Definice (pravá a levá inverze) · pozn. 13.24
> Buď $A \in \mathbb{F}^{m \times n}$. Matice $B \in \mathbb{F}^{n \times m}$ se nazývá **pravá inverze** matice $A$, jestliže $AB = E_m$. Matice $C \in \mathbb{F}^{n \times m}$ se nazývá **levá inverze** matice $A$, jestliže $CA = E_n$.

^def-prava-leva-inverze

> [!lidsky] Lidsky
> Pravá inverze ke každému výstupu $\vec{y}$ vybere jeden vstup, ze kterého se do $\vec{y}$ dá dojít: $A(B\vec{y}) = \vec{y}$. Existuje, když je $A$ na (každý výstup má vzor). Levá inverze ke každému obrazu najde jeho jediný vzor: $C(A\vec{x}) = \vec{x}$. Existuje, když je $A$ prostá. Čtvercová regulární matice má obě a obě jsou rovny $A^{-1}$; obdélníková jich má obvykle nekonečně mnoho.

> [!example] Příklad
> Pro $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ je $B = \begin{pmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 1 \end{pmatrix}$ pravá inverze: $AB = E_2$. Jiná pravá inverze je $B' = \begin{pmatrix} 1 & -1 \\ 0 & 1 \\ 0 & 0 \end{pmatrix}$ (také $AB' = E_2$). Levou inverzi $A$ nemá: $CA$ by měla hodnost nejvýš $2$, ale $E_3$ má hodnost $3$. Naopak sloupec $(1; 2)$ má levou inverzi $(1\ \ 0)$ i $(\frac{1}{5}\ \ \frac{2}{5})$, pravou žádnou.

Součin v opačném pořadí jednotkový není. Pro [[pravá inverze|pravou inverzi]] $B$ výše je $P = BA = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ a platí $P^2 = BABA = B(AB)A = BA = P$: je to projekce na $\operatorname{im}B$, ale ne [[ortogonální projekce|ortogonální]] ($P \ne P^{\mathsf{T}}$).

**Jak vybrat jednoznačně?** Všechny vzory vektoru $\vec{y}$ tvoří množinu $\vec{x}_0 + \ker A$ ([[věta o struktuře vzoru]]). Přirozená volba je ten **nejkratší**. Podle [[Pythagorova věta|Pythagorovy věty]] je to ten, který je kolmý k jádru: rozložíme-li vzor $\vec{x} = \vec{x}_\perp + \vec{z}$ s $\vec{x}_\perp \in (\ker A)^\perp$ a $\vec{z} \in \ker A$, je $\Vert\vec{x}\Vert^2 = \Vert\vec{x}_\perp\Vert^2 + \Vert\vec{z}\Vert^2$ a nejmenší pro $\vec{z} = \vec{o}$.

> [!example] Výpočet nejkratšího vzoru · pozn. 13.24
> Vzory vektoru $(1; 0)$ při $A$ jsou řešení soustavy $\left(\begin{smallmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{smallmatrix}\middle\vert\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}\right)$, tedy
> $$
> \vec{x} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} + t\begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix} = \begin{pmatrix} 1 + t \\ -t \\ t \end{pmatrix}.
> $$
> Podmínka kolmosti na jádro: $\left\langle(1 + t; -t; t)\middle\vert(1; -1; 1)\right\rangle = 1 + 3t = 0$, tedy $t = -\frac{1}{3}$ a nejkratší vzor je $\frac{1}{3}(2; 1; -1)$. Stejně pro $(0; 1)$: vzory $(0; 0; 1) + t(1; -1; 1)$, podmínka $1 + 3t = 0$, nejkratší vzor $\frac{1}{3}(-1; 1; 2)$. Tyto dva vzory jsou sloupce matice
> $$
> A^+ = \frac{1}{3}\begin{pmatrix} 2 & -1 \\ 1 & 1 \\ -1 & 2 \end{pmatrix}, \qquad AA^+ = E_2, \qquad A^+A = \frac{1}{3}\begin{pmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}.
> $$
> Teď už je $A^+A = E - \frac{1}{3}\begin{pmatrix} 1 & -1 & 1 \\ -1 & 1 & -1 \\ 1 & -1 & 1 \end{pmatrix}$ symetrická: ortogonální projekce na $(\ker A)^\perp$. A platí $A^+AA^+ = A^+$.

> [!obrazek] Pseudoinverze ve dvou situacích
> ![[lag23-pseudoinverze.png]]
> *Vlevo $A = (1\ \ 1) : \mathbb{R}^2 \to \mathbb{R}$, která je na, ale ne prostá. Šedá přímka je jádro, modré čárkované přímky jsou všechny vzory čísel $1$ a $2$. Nejkratší vzory (oranžové) leží na zelené přímce $(\ker A)^\perp$; červený je jiný, delší vzor čísla $1$. Vpravo sloupec $B = (1; 2) : \mathbb{R} \to \mathbb{R}^2$, který je prostý, ale ne na: červený vektor $\vec{z}$ v zeleném obrazu neleží, tak se nejdřív kolmo promítne (oranžový $BB^+\vec{z}$) a teprve průmět se převede zpět na jediný vzor.*

Obrácená situace: $B = A^+ \in \mathbb{R}^{3 \times 2}$ je prostá, ale ne na. Vektory mimo $\operatorname{im}B$ žádný vzor nemají, tak je nejdřív kolmo promítneme do $\operatorname{im}B$ a pak vezmeme jediný vzor průmětu. To je přesně [[přibližné řešení metodou nejmenších čtverců]]: místo $(B \mid E)$ řešíme [[normální rovnice]] $(B^{\mathsf{T}}B \mid B^{\mathsf{T}})$. Vyjde [[levá inverze]] $(B^{\mathsf{T}}B)^{-1}B^{\mathsf{T}}$ a v tomto příkladu je to zpátky $A$: platí $AB = E$, $BAB = B$ a $BA$ je ortogonální projekce.

## §3 Mooreova–Penroseova pseudoinverze

> [!definice] Definice · pozn. 13.25
> Buďte $V$ a $W$ [[lineární prostor se skalárním součinem|lineární prostory se skalárním součinem]], $A \in \operatorname{Lin}(V, W)$. Lineární zobrazení $A^+ \in \operatorname{Lin}(W, V)$, které vektoru $\vec{y} \in W$ přiřadí **nejkratší** vektor $\vec{x} \in V$ takový, že $A\vec{x}$ je ortogonální projekcí $\vec{y}$ do $\operatorname{im}A$, se nazývá **Mooreova–Penroseova pseudoinverze** zobrazení $A$.

^def-pseudoinverze

> [!lidsky] Lidsky
> Pseudoinverze je „nejlepší náhradní inverze“ pro matici, která žádnou inverzi nemá. Dělá dva kroky: (1) když $\vec{y}$ není dosažitelný, nahradí ho nejbližším dosažitelným výstupem (průmětem do obrazu, jako u nejmenších čtverců); (2) když má ten výstup víc vzorů, vybere nejkratší (kolmý k jádru). Pro regulární matici nemusí nic nahrazovat ani vybírat, takže $A^+ = A^{-1}$.

> [!example] Příklad
> $A = (1\ \ 1)$: obraz je celé $\mathbb{R}$, krok (1) nic nedělá. Vzory čísla $y$ jsou $(x_1; x_2)$ s $x_1 + x_2 = y$, nejkratší je $(\frac{y}{2}; \frac{y}{2})$, tedy $A^+ = \frac{1}{2}\begin{pmatrix} 1 \\ 1 \end{pmatrix}$. Sloupec $B = (1; 2)$: průmět $\vec{z}$ do $\operatorname{im}B = \operatorname{span}\{(1; 2)\}$ je $\frac{z_1 + 2z_2}{5}(1; 2)$, jeho vzor je $\frac{z_1 + 2z_2}{5}$, tedy $B^+ = \frac{1}{5}(1\ \ 2)$. Nulová matice má pseudoinverzi nulovou.

> [!navic] Pseudoinverze jako složení tří zobrazení · pozn. 13.25
> Zúžení $B : (\ker A)^\perp \to \operatorname{im}A$ je prosté i na, takže má inverzi $B^{-1}$. Označme $P : W \to \operatorname{im}A$ ortogonální projekci a $I : (\ker A)^\perp \to V$ vnoření. Potom $A^+ = IB^{-1}P$: promítni, obrať, vnoř zpět.

> [!veta] Věta (Penroseovy podmínky) · věta 13.26
> ==Buď $A \in \mathbb{R}^{m \times n}$.== Potom **[[pseudoinverze|Mooreova–Penroseova pseudoinverze]] $A^+$ je jediná matice $X \in \mathbb{R}^{n \times m}$ splňující**
> 1. $AXA = A$,
> 2. $XAX = X$,
> 3. $(AX)^{\mathsf{T}} = AX$,
> 4. $(XA)^{\mathsf{T}} = XA$.
>
> Důkaz se zde neuvádí.

^veta-penrose

> [!lidsky] Lidsky
> Podmínka 1 říká, že $X$ vrací vzory: z $A\vec{x}$ udělá vektor, který se pomocí $A$ zobrazí zase na $A\vec{x}$. Podmínka 2 je totéž obráceně. Podmínky 3 a 4 vynucují, aby $AX$ a $XA$ byly ortogonální projekce (symetrické), tedy průmět „kolmo“, a právě kolmost dělá volbu jednoznačnou.

> [!example] Příklad
> Pro $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ je pravá inverze $B = \begin{pmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 1 \end{pmatrix}$ splňuje podmínky 1–3 ($AB = E$ je symetrická), ale ne 4: $BA = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ symetrická není. Proto $B \ne A^+$. Matice $A^+ = \frac{1}{3}\begin{pmatrix} 2 & -1 \\ 1 & 1 \\ -1 & 2 \end{pmatrix}$ splňuje všechny čtyři.

> [!veta] Věta (pseudoinverze ze singulárního rozkladu) · věta 13.27
> ==Buď $A \in \mathbb{R}^{m \times n}$, $\operatorname{rank}A = r$, a nechť $A = U\Sigma V^{\mathsf{T}}$ je její singulární rozklad, $\Sigma = \operatorname{diag}_{m \times n}(\sigma_1, \dots, \sigma_r)$.== Potom
> $$
> A^+ = V\Sigma^+U^{\mathsf{T}}, \qquad \Sigma^+ = \operatorname{diag}_{n \times m}\Bigl(\frac{1}{\sigma_1}, \dots, \frac{1}{\sigma_r}\Bigr).
> $$
> Důkaz se zde neuvádí.

^veta-pseudoinverze-svd

> [!lidsky] Lidsky
> Stejný recept jako u inverze regulární matice, jen se nenulové singulární hodnoty obrátí a nuly zůstanou nulami: $A$ posílá $\vec{v}_i \mapsto \sigma_i\vec{u}_i$, pseudoinverze posílá $\vec{u}_i \mapsto \frac{1}{\sigma_i}\vec{v}_i$ pro $i \le r$ a zbylé $\vec{u}_i$ (kolmé k obrazu) na $\vec{o}$. Matice $\Sigma^+$ je transponovaná k $\Sigma$, tedy rozměru $n \times m$.

> [!example] Příklad · pozn. 13.28
> Pro $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$ je $\sigma_1 = \sqrt{3}$, $\sigma_2 = 1$ a
> $$
> A^+ = \frac{1}{\sqrt{6}}\begin{pmatrix} 1 & -\sqrt{3} & \sqrt{2} \\ 2 & 0 & -\sqrt{2} \\ 1 & \sqrt{3} & \sqrt{2} \end{pmatrix}\begin{pmatrix} \frac{1}{\sqrt{3}} & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix}\frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix} = \frac{1}{3}\begin{pmatrix} 2 & -1 \\ 1 & 1 \\ -1 & 2 \end{pmatrix},
> $$
> tedy totéž, co dal výpočet nejkratších vzorů v §2. Třetí sloupec $V$ (směr jádra) se vynásobí nulovým řádkem $\Sigma^+$, a proto do výsledku nepřispěje.

> [!pozor] $V$ a $V^{\mathsf{T}}$ se snadno prohodí
> V rozkladu $A = U\Sigma V^{\mathsf{T}}$ jsou pravé singulární vektory $\vec{v}_i$ **sloupce** $V$, takže v $V^{\mathsf{T}}$ stojí v řádcích. V $A^+ = V\Sigma^+U^{\mathsf{T}}$ je $V$ vlevo a $\vec{v}_i$ jsou opět sloupce. Kdo zapíše vektory $\vec{v}_i$ do řádků na obou místech, dostane špatný výsledek. Kontrola: rozměry $V\Sigma^+U^{\mathsf{T}}$ jsou $(n \times n)(n \times m)(m \times m) = n \times m$.

> [!obrazek] Co pseudoinverze obrací
> ![[lag22-svd-3d.png]]
> *Obrázek z LAG 22: vlevo jednotková sféra v $\mathbb{R}^3$ s modrým $\vec{v}_1$, oranžovým $\vec{v}_2$ a červeným $\vec{v}_3$ (směr jádra), vpravo zelená elipsa, na kterou ji $A$ zobrazí: $\vec{v}_1 \mapsto \sqrt{3}\vec{u}_1$, $\vec{v}_2 \mapsto \vec{u}_2$, $\vec{v}_3 \mapsto \vec{o}$. Pseudoinverze šipky obrátí, $\vec{u}_1 \mapsto \frac{1}{\sqrt{3}}\vec{v}_1$, $\vec{u}_2 \mapsto \vec{v}_2$, a do směru $\vec{v}_3$ nikdy nevede.*

> [!navic] Pseudoinverze a nejmenší čtverce
> Má-li $A$ lineárně nezávislé sloupce, je $A^{\mathsf{T}}A$ regulární a $A^+ = (A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$; vektor $A^+\vec{b}$ je pak přesně řešení metodou nejmenších čtverců. Nejsou-li sloupce nezávislé, má soustava normálních rovnic nekonečně mnoho řešení a $A^+\vec{b}$ z nich vybere to nejkratší. Proto se v numerice soustavy s téměř rovnoběžnými sloupci řeší přes SVD a pseudoinverzi (úloha 12.66), kde se navíc zanedbají velmi malé $\sigma_i$.

## §4 Body a vektory, afinní podprostory

Prvky $\mathbb{R}^n$ jsme dosud brali jako vektory: dají se sčítat, násobit a jeden z nich, nulový, je výjimečný. Na $\mathbb{R}^n$ se ale dá dívat i jako na **množinu bodů**. Bod s nulovými souřadnicemi pak ničím výjimečný není, přímka přes počátek není lepší než jiná přímka a otočení kolem počátku není lepší než otočení kolem jiného bodu. Smysl mají jen tyto operace (úvod kap. 14):
- bod + vektor = bod (posunutí), $\vec{a} + \vec{x}$;
- bod − bod = vektor, který je spojuje, $\vec{x} = \vec{b} - \vec{a}$;
- vektor + vektor = vektor.

Body značíme písmeny ze začátku abecedy ($\vec{a}, \vec{b}, \vec{c}, \vec{d}$), vektory z konce ($\vec{v}, \vec{w}, \vec{x}, \vec{y}, \vec{z}$). Součet dvou bodů $\vec{a} + \vec{b}$ smysl nemá: závisí na tom, kam položíme počátek.

| geometrický útvar | [[afinní podprostor]] | [[lineární podprostor]] | dimenze |
| --- | --- | --- | --- |
| bod | bod | $\{\vec{o}\}$ | 0 |
| křivka | přímka | přímka přes $\vec{o}$ | 1 |
| plocha | rovina | rovina přes $\vec{o}$ | 2 |
| ⋮ | ⋮ | ⋮ | ⋮ |
| nadplocha | [[nadrovina]] | nadrovina přes $\vec{o}$ | $n - 1$ |
| celý prostor | $\mathbb{R}^n$ | $\mathbb{R}^n$ | $n$ |

Lineární útvary (prostřední sloupce) jsou „rovné“ verze křivek a ploch. Jeden takový útvar už dávno známe: podle [[Frobeniova věta|Frobeniovy věty]] je množina řešení soustavy $S = \vec{x}_p + S_0$, partikulární řešení plus řešení homogenní soustavy.

> [!definice] Definice (afinní obal a afinní kombinace) · pozn. 14.2\*
> Pro body $\vec{a}, \vec{b}$ definujeme jejich **afinní obal** jako přímku, která je spojuje (nejmenší afinní podprostor obsahující oba body):
> $$
> \operatorname{aff}\{\vec{a}, \vec{b}\} = \{\vec{a} + t(\vec{b} - \vec{a}) \mid t \in \mathbb{R}\} = \{(1 - t)\vec{a} + t\vec{b} \mid t \in \mathbb{R}\}.
> $$
> Výraz $(1 - t)\vec{a} + t\vec{b}$, tedy kombinace bodů s koeficienty se součtem $1$, se nazývá **afinní kombinace** bodů $\vec{a}$ a $\vec{b}$.

^def-afinni-obal

> [!lidsky] Lidsky
> Body se sčítat nesmí, ale „vážený průměr“ bodů smí, pokud se váhy sečtou na jedničku: pak nezáleží na tom, kde je počátek. $t = 0$ je bod $\vec{a}$, $t = 1$ bod $\vec{b}$, $t = \frac{1}{2}$ střed úsečky, $t \in [0, 1]$ celá úsečka a ostatní $t$ zbytek přímky za krajními body.

> [!example] Příklad
> $\vec{a} = (1; 1)$, $\vec{b} = (3; 2)$: $\operatorname{aff}\{\vec{a}, \vec{b}\} = \{(1 + 2t; 1 + t) \mid t \in \mathbb{R}\}$. Pro $t = \frac{1}{2}$ dostaneme střed $(2; 1{,}5)$, pro $t = 2$ bod $(5; 3)$ za bodem $\vec{b}$, pro $t = -\frac{1}{2}$ bod $(0; 0{,}5)$ před bodem $\vec{a}$. Nepříklad: $\vec{a} + \vec{b} = (4; 3)$ (koeficienty $1 + 1 = 2$) na přímce neleží a po posunutí počátku by vyšel jiný bod.

> [!obrazek] Přímka jako afinní podprostor
> ![[lag23-afinni.png]]
> *Šedá přímka je zaměření $V = \operatorname{span}\{\vec{v}\}$ a prochází počátkem. Modrá přímka $P = \vec{a} + V$ je posunutá o červený vektor $\vec{a}$ a s počátkem nemá nic společného. Oranžový směrový vektor $\vec{v} = \vec{b} - \vec{a}$ je rozdíl dvou bodů. Body na modré přímce jsou afinní kombinace $(1 - t)\vec{a} + t\vec{b}$; červeně $t = 0$ a $t = 1$.*

> [!definice] Definice ♥ · def. 8.26, pozn. 14.1
> Buď $L$ lineární prostor nad $\mathbb{F}$. Podmnožina $Q \subseteq L$ tvaru
> $$
> Q = \vec{a} + V = \{\vec{a} + \vec{v} \mid \vec{v} \in V\},
> $$
> kde $\vec{a} \in L$ a $V \le L$ je [[lineární podprostor]], se nazývá **afinní podprostor** (lineární varieta) prostoru $L$. Lineární podprostor $V$ se nazývá **zaměření** $Q$, generátory $V$ (vektory s $V = \operatorname{span}\{\vec{x}_1, \dots, \vec{x}_k\}$) se nazývají **směrové vektory**. **Dimenze** afinního podprostoru je $\dim Q = \dim V$.
> - Je-li $\dim Q = 1$, nazývá se $Q$ **přímka**.
> - Je-li $\dim Q = 2$, nazývá se $Q$ **rovina**.
> - Je-li $\dim Q = \dim L - 1$, nazývá se $Q$ **nadrovina**.

^def-afinni-podprostor

> [!lidsky] Lidsky
> Afinní podprostor je lineární podprostor posunutý pryč z počátku: jeden bod $\vec{a}$, odkud se vychází, plus všechny směry z $V$, kterými se smí jít. Zaměření je „stejný útvar přesunutý do počátku“. Nadrovina je o jednu dimenzi menší než celý prostor: přímka v rovině, rovina v prostoru; v $\mathbb{R}^n$ ji popíše jediná rovnice $c_1x_1 + \dots + c_nx_n = d$.

> [!example] Příklad
> $Q = \{(x_1; x_2; x_3) \in \mathbb{R}^3 \mid x_1 + x_2 - x_3 = 2\}$ je afinní podprostor: podle Frobeniovy věty $Q = (2; 0; 0) + \operatorname{span}\{(-1; 1; 0), (1; 0; 1)\}$. Zaměření je rovina $x_1 + x_2 - x_3 = 0$ přes počátek, $\dim Q = 2$, takže $Q$ je rovina a zároveň nadrovina v $\mathbb{R}^3$. Každý lineární podprostor je afinní ($\vec{a} = \vec{o}$). Nepříklad: kružnice $x_1^2 + x_2^2 = 1$ afinní podprostor není, s body $(1; 0)$ a $(-1; 0)$ by musela obsahovat celou přímku $x_2 = 0$.

> [!veta] Pozorování (zaměření je určené jednoznačně) · pozn. 8.27, 14.1
> ==Buď $Q = \vec{a} + V$ afinní podprostor.== Potom **$V = \{\vec{c} - \vec{d} \mid \vec{c}, \vec{d} \in Q\}$, takže zaměření je určené množinou $Q$ jednoznačně. Naopak bod $\vec{a}$ lze nahradit libovolným bodem $\vec{b} \in Q$: $Q = \vec{b} + V$.**
> > [!note]- Důkaz
> > Pro $\vec{c} = \vec{a} + \vec{v}$, $\vec{d} = \vec{a} + \vec{w}$ z $Q$ je $\vec{c} - \vec{d} = \vec{v} - \vec{w} \in V$, a naopak $\vec{v} = (\vec{a} + \vec{v}) - \vec{a}$ je rozdíl dvou bodů $Q$. Je-li $\vec{b} = \vec{a} + \vec{w} \in Q$, pak $\vec{b} + V = \vec{a} + (\vec{w} + V) = \vec{a} + V$, protože $\vec{w} + V = V$ pro $\vec{w} \in V$.

^veta-zamereni

> [!lidsky] Lidsky
> Směry, kterými se po přímce dá jít, jsou dané přímkou samotnou. Bod, ze kterého jsme ji začali popisovat, je ale libovolný: přímku můžeš „pověsit“ za kterýkoli její bod. Proto dvě různé parametrizace téže přímky mohou mít různé body $\vec{a}$ i různé směrové vektory (násobky), ale vždy stejné zaměření.

> [!pozor] Lineární podprostor ≠ afinní podprostor
> Afinní podprostor $\vec{a} + V$ je lineární právě tehdy, když obsahuje $\vec{o}$, tedy když $\vec{a} \in V$. Přímka $y = x + 1$ v $\mathbb{R}^2$ je afinní, ale ne lineární: součet jejích bodů $(0; 1) + (1; 2) = (1; 3)$ na ní neleží.

> [!navic] Afinní prostor obecně · pozn. 14.2\*
> Axiomaticky je afinní prostor neprázdná množina bodů $A$ spolu s lineárním prostorem $L$ a operací posunutí $+ : A \times L \to A$. Zvolíme-li v $A$ jeden bod za počátek, ztotožní se $A$ s $L$, takže pro praktické účely stačí pracovat v $\mathbb{R}^n$. Zobrazení zachovávající afinní strukturu, **afinní zobrazení** $\mathbb{R}^n \to \mathbb{R}^m$, mají tvar $f(\vec{x}) = A\vec{x} + \vec{b}$: lineární zobrazení plus posunutí, jako školní „lineární“ funkce $kx + q$ z [[LAG 07 – Lineární zobrazení|LAG 07]].

## §5 Vzájemná poloha afinních podprostorů

> [!definice] Definice ♥ · def. 14.3
> Řekneme, že [[afinní podprostor|afinní podprostory]] $Q = \vec{a} + V$ a $R = \vec{b} + W$ prostoru $\mathbb{R}^n$ jsou
> - **rovnoběžné**, pokud $V \le W$ nebo $W \le V$,
> - **různoběžné**, pokud nejsou rovnoběžné a $Q \cap R \ne \emptyset$,
> - **mimoběžné**, pokud nejsou rovnoběžné a $Q \cap R = \emptyset$.

^def-vzajemna-poloha

> [!lidsky] Lidsky
> Nejdřív se porovnají jen směry: jsou-li směry jednoho útvaru obsažené ve směrech druhého, jsou rovnoběžné, ať jsou kdekoli. Teprve když rovnoběžné nejsou, rozhoduje, jestli se potkají (různoběžné) nebo míjejí (mimoběžné). Rovnoběžné útvary se buď míjejí (disjunktní), nebo leží jeden ve druhém (pozn. 14.4: totožné a vnořené počítáme mezi rovnoběžné).

> [!example] Příklad
> V $\mathbb{R}^3$: přímka $P = (0; 0; 5) + \operatorname{span}\{(1; 0; 0)\}$ a rovina $R = \{x_3 = 0\} = \operatorname{span}\{\vec{e}_1, \vec{e}_2\}$ jsou rovnoběžné ($\operatorname{span}\{\vec{e}_1\} \le \operatorname{span}\{\vec{e}_1, \vec{e}_2\}$) a disjunktní. Osa $x_1$ a osa $x_2$ jsou různoběžné (protnou se v $\vec{o}$). Osa $x_1$ a přímka $(0; 0; 1) + \operatorname{span}\{\vec{e}_2\}$ jsou mimoběžné. Nepříklad: dvě přímky v $\mathbb{R}^2$ mimoběžné být nemohou.

> [!obrazek] Čtyři možnosti
> ![[lag23-poloha.png]]
> *Nahoře rovnoběžné: vlevo modrá přímka $P$ leží v zelené rovině $R$ (vnořené), vpravo dvě rovnoběžky bez společného bodu (disjunktní). Dole nerovnoběžné: vlevo různoběžky s červeným průsečíkem, vpravo mimoběžky z úlohy 14.8 v $\mathbb{R}^3$, které nemají ani společný směr, ani společný bod.*

> [!pozor] Rovnoběžnost je v kurzu definovaná přes vnoření, ne přes rovnost zaměření
> Přímka a rovina mohou být rovnoběžné, i když mají různé dimenze: stačí $V \le W$. Ze střední školy se rovnoběžnost přímky s rovinou zavádí zvlášť; tady je to jedna definice.

**Postup rozhodování** (úlohy 14.5 a 14.8):
1. Rozhodni, zda $V \le W$ nebo $W \le V$ ([[rovnoběžné afinní podprostory|rovnoběžnost]]). Stačí ověřit, že směrové vektory menšího zaměření leží v lineárním obalu směrových vektorů většího (soustava s rozšířenou maticí).
2. Jsou-li rovnoběžné, rozhodni podle [[věta o vnoření rovnoběžných podprostorů|věty 14.6]], zda $\vec{a} - \vec{b} \in W$ (vnořené), nebo ne (disjunktní).
3. Nejsou-li rovnoběžné, rozhodni podle [[věta o různoběžnosti|věty 14.9]], zda $\vec{a} - \vec{b} \in V + W$ (různoběžné), nebo ne (mimoběžné).

> [!example] Příklad · úloha 14.5
> $$
> P = \begin{pmatrix} 0 \\ 5 \\ 3 \end{pmatrix} + \operatorname{span}\left\{\begin{pmatrix} 1 \\ -2 \\ -1 \end{pmatrix}\right\}, \qquad R = \begin{pmatrix} 2 \\ 1 \\ 1 \end{pmatrix} + \operatorname{span}\left\{\begin{pmatrix} 3 \\ 1 \\ 2 \end{pmatrix}, \begin{pmatrix} 2 \\ 3 \\ 3 \end{pmatrix}\right\}.
> $$
> **Rovnoběžnost.** Z dimenzí nemůže být $W \le V$. Ptáme se, zda $V \le W$, tedy zda $\vec{v} = (1; -2; -1) \in W$:
> $$
> \left(\begin{array}{cc|c} 3 & 2 & 1 \\ 1 & 3 & -2 \\ 2 & 3 & -1 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 3 & -2 \\ 0 & -7 & 7 \\ 0 & -3 & 3 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 3 & -2 \\ 0 & 1 & -1 \end{array}\right).
> $$
> Soustava má řešení ($\vec{v} = 1\cdot(3; 1; 2) - 1\cdot(2; 3; 3)$), takže $P$ a $R$ jsou rovnoběžné.
> **Vnoření.** To, že body $\vec{a} = (0; 5; 3)$ a $\vec{b} = (2; 1; 1)$ jsou různé, nic neznamená. Ptáme se, zda $\vec{a} - \vec{b} = (-2; 4; 2) \in W$:
> $$
> \left(\begin{array}{cc|c} 3 & 2 & -2 \\ 1 & 3 & 4 \\ 2 & 3 & 2 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 3 & 4 \\ 0 & -7 & -14 \\ 0 & -3 & -6 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 3 & 4 \\ 0 & 1 & 2 \end{array}\right).
> $$
> Má řešení, tedy **$P \subseteq R$**: přímka leží v rovině. Šlo to vidět i přímo: $\vec{a} + 2\vec{v} = (2; 1; 1) = \vec{b}$, takže $\vec{b}$ leží na $P$.

> [!veta] Věta (vnoření rovnoběžných podprostorů) · věta 14.6
> ==Nechť pro afinní podprostory $Q = \vec{a} + V$ a $R = \vec{b} + W$ platí $V \le W$.== Potom **$Q \subseteq R$ právě tehdy, když $\vec{a} - \vec{b} \in W$.**
> > [!note]- Důkaz
> > $(\Rightarrow)$ Je-li $Q \subseteq R$, pak speciálně $\vec{a} \in R = \{\vec{b} + \vec{w} \mid \vec{w} \in W\}$, tedy existuje $\vec{w} \in W$ s $\vec{a} = \vec{b} + \vec{w}$, a proto $\vec{a} - \vec{b} = \vec{w} \in W$.
> > $(\Leftarrow)$ Je-li $\vec{a} - \vec{b} = \vec{w}_0 \in W$, pak pro libovolný bod $\vec{a} + \vec{v} \in Q$ ($\vec{v} \in V \le W$) je
> > $$
> > \vec{a} + \vec{v} = \vec{b} + (\vec{w}_0 + \vec{v}), \qquad \vec{w}_0 + \vec{v} \in W,
> > $$
> > tedy $\vec{a} + \vec{v} \in R$. Stručně: $R = \vec{b} + W = \vec{b} + (\vec{a} - \vec{b}) + W = \vec{a} + W \supseteq \vec{a} + V = Q$.

^veta-vnoreni

> [!lidsky] Lidsky
> Mají-li oba útvary „kompatibilní“ směry, rozhoduje jediný bod: leží-li jeden bod $Q$ v $R$, leží tam celé $Q$, protože z toho bodu se jde jen směry, které $R$ obsahuje. A $\vec{a} \in R$ je totéž jako „spojnice $\vec{a} - \vec{b}$ je jeden z povolených směrů $R$“. Bod $\vec{a}$ i $\vec{b}$ přitom smíš nahradit libovolným jiným bodem $Q$ a $R$ (pozn. 14.7).

> [!example] Příklad
> Rovnoběžky $P = (0; 1) + \operatorname{span}\{(1; 1)\}$ a $Q = (2; 3) + \operatorname{span}\{(2; 2)\}$ v $\mathbb{R}^2$ mají stejné zaměření. $(0; 1) - (2; 3) = (-2; -2) \in \operatorname{span}\{(2; 2)\}$, takže $P \subseteq Q$ a z rovnosti dimenzí $P = Q$: dva zápisy téže přímky $y = x + 1$. Kdyby místo $(2; 3)$ bylo $(2; 4)$, vyšlo by $(-2; -3) \notin W$ a přímky by byly rovnoběžné disjunktní.

> [!example] Příklad · úloha 14.8
> $$
> P = \begin{pmatrix} 2 \\ 1 \\ 3 \end{pmatrix} + \operatorname{span}\left\{\begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix}\right\} = \{\vec{a} + t\vec{v}\}, \qquad Q = \begin{pmatrix} 1 \\ 3 \\ 2 \end{pmatrix} + \operatorname{span}\left\{\begin{pmatrix} 3 \\ 0 \\ 2 \end{pmatrix}\right\} = \{\vec{b} + s\vec{w}\}.
> $$
> **Rovnoběžnost.** U přímek $V \le W$ nebo $W \le V$ znamená $V = W$, tedy směrový vektor jedné je násobkem druhého. $(1; 0; 2)$ a $(3; 0; 2)$ násobky nejsou, přímky rovnoběžné nejsou.
> **Průsečík** ([[věta o různoběžnosti]]). Hledáme $\vec{c} \in P \cap Q$: $\vec{c} = \vec{a} + t\vec{v} = \vec{b} + s\vec{w}$, tedy $\vec{a} - \vec{b} = s\vec{w} - t\vec{v} \in V + W$. Je $\vec{a} - \vec{b} = (1; -2; 1)$ a
> $$
> \left(\begin{array}{cc|c} 1 & 3 & 1 \\ 0 & 0 & -2 \\ 2 & 2 & 1 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 3 & 1 \\ 0 & -4 & -1 \\ 0 & 0 & -2 \end{array}\right).
> $$
> Poslední řádek je $0 = -2$, soustava nemá řešení, $P \cap Q = \emptyset$ a **přímky jsou mimoběžné**. (Obě přímky mají druhou souřadnici konstantní, $1$ a $3$, takže leží v různých rovnoběžných rovinách $x_2 = 1$ a $x_2 = 3$.)

> [!veta] Věta (různoběžnost) · věta 14.9
> ==Nechť afinní podprostory $Q = \vec{a} + V$ a $R = \vec{b} + W$ nejsou rovnoběžné.== Potom **jsou různoběžné právě tehdy, když $\vec{a} - \vec{b} \in V + W$**. Tedy jsou mimoběžné právě tehdy, když $\vec{a} - \vec{b} \notin V + W$.
> > [!note]- Důkaz
> > $Q \cap R \ne \emptyset$ $\iff$ existují $\vec{v} \in V$, $\vec{w} \in W$ s $\vec{a} + \vec{v} = \vec{b} + \vec{w}$ $\iff$ existují $\vec{v} \in V$, $\vec{w} \in W$ s $\vec{a} - \vec{b} = \vec{w} - \vec{v}$ $\iff$ $\vec{a} - \vec{b} \in V + W$ (protože s $\vec{v}$ probíhá $V$ i $-\vec{v}$, je $\{\vec{w} - \vec{v}\} = V + W$, viz [[součet podprostorů]]).

^veta-ruznobeznost

> [!lidsky] Lidsky
> Z bodu $\vec{a}$ se dá dojít do průsečíku jen směry z $V$ a z bodu $\vec{b}$ jen směry z $W$. Průsečík existuje právě tehdy, když se spojnice $\vec{a} - \vec{b}$ dá poskládat z kousku směru $V$ a kousku směru $W$. Prakticky: soustava se sloupci směrových vektorů obou útvarů a pravou stranou $\vec{a} - \vec{b}$; řešení = průsečík, $0 = c \ne 0$ = mimoběžky.

> [!example] Příklad
> Osa $x_1$, $Q = \operatorname{span}\{\vec{e}_1\}$, a přímka $R = (0; 0; 1) + \operatorname{span}\{\vec{e}_2\}$ v $\mathbb{R}^3$: nejsou rovnoběžné, $V + W = \operatorname{span}\{\vec{e}_1, \vec{e}_2\}$ je rovina $x_3 = 0$ a $\vec{a} - \vec{b} = (0; 0; -1) \notin V + W$, tedy **mimoběžné**. Přímka $(0; 1; 0) + \operatorname{span}\{\vec{e}_2\}$ místo $R$ dá $\vec{a} - \vec{b} = (0; -1; 0) \in V + W$: **různoběžné** (protnou se v $\vec{o}$).

> [!navic] Proč v rovině mimoběžky nejsou
> Dvě nerovnoběžné přímky v $\mathbb{R}^2$ mají $V + W$ dimenze $2$, tedy $V + W = \mathbb{R}^2$ a $\vec{a} - \vec{b} \in V + W$ vždy. Obecně: je-li $V + W = \mathbb{R}^n$, nerovnoběžné útvary se vždy protnou. Mimoběžnost tedy potřebuje $\dim(V + W) < n$, proto se objeví až v $\mathbb{R}^3$ (dvě přímky: $\dim(V + W) = 2 < 3$).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč je $(AB)^{-1} = B^{-1}A^{-1}$, a ne $A^{-1}B^{-1}$?
> Ověří se jedno násobení: $(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AA^{-1} = E$. S $A^{-1}B^{-1}$ by se $B$ a $B^{-1}$ nepotkaly, protože matice nekomutují. **Inverze složení vrací kroky v obráceném pořadí** (nejdřív se zují boty, pak ponožky).

> [!karta|02]- Proč u čtvercových matic z $CB = E$ plyne $BC = E$, ale u obdélníkových ne?
> Čtvercová $B$ s $CB = E$ je prostá, tedy **regulární**, a $C = CBB^{-1} = B^{-1}$, takže $BC = E$. Obdélníková $B \in \mathbb{R}^{3 \times 2}$ s $AB = E_2$ dá $BA \in \mathbb{R}^{3 \times 3}$ hodnosti nejvýš $2$, takže **$BA \ne E_3$**.

> [!karta|03]- Jak ze singulárního rozkladu $A = U\Sigma V^{\mathsf{T}}$ regulární matice dostaneš $A^{-1}$ a proč?
> **$A^{-1} = V\Sigma^{-1}U^{\mathsf{T}}$**, $\Sigma^{-1} = \operatorname{diag}(1/\sigma_i)$: inverze součinu obrátí pořadí a u ortogonálních matic je inverze transpozice. Geometricky $A$ posílá $\vec{v}_i \mapsto \sigma_i\vec{u}_i$, inverze $\vec{u}_i \mapsto \frac{1}{\sigma_i}\vec{v}_i$.

> [!karta|04]- Kdy má matice $A \in \mathbb{R}^{m \times n}$ pravou inverzi a kdy levou? Proč matice $2 \times 3$ nikdy nemá levou?
> Pravou ($AB = E_m$), když je $A$ **na** ($\operatorname{rank}A = m$); levou ($CA = E_n$), když je **prostá** ($\operatorname{rank}A = n$). Matice $2 \times 3$ má hodnost nejvýš $2$, takže $CA$ má hodnost nejvýš $2 < 3 = \operatorname{rank}E_3$.

> [!karta|05]- Proč je nejkratší vzor vektoru $\vec{y}$ při zobrazení $A$ ten, který je kolmý k $\ker A$?
> Všechny vzory jsou $\vec{x}_\perp + \vec{z}$, $\vec{z} \in \ker A$, kde $\vec{x}_\perp \in (\ker A)^\perp$ je pevný. Podle **Pythagorovy věty** $\Vert\vec{x}_\perp + \vec{z}\Vert^2 = \Vert\vec{x}_\perp\Vert^2 + \Vert\vec{z}\Vert^2$, což je nejmenší pro **$\vec{z} = \vec{o}$**.

> [!karta|06]- Čemu se rovná pseudoinverze regulární matice a čemu pseudoinverze matice s lineárně nezávislými sloupci?
> Regulární: **$A^+ = A^{-1}$** (průmět do obrazu nic nemění a vzor je jediný). LN sloupce: **$A^+ = (A^{\mathsf{T}}A)^{-1}A^{\mathsf{T}}$**, tedy řešení metodou nejmenších čtverců (vzor průmětu je jediný).

> [!karta|07]- Co geometricky jsou matice $AA^+$ a $A^+A$?
> **$AA^+$ je ortogonální projekce na $\operatorname{im}A$** (průmět výstupu do obrazu) a **$A^+A$ ortogonální projekce na $(\ker A)^\perp$** (vstup bez složky v jádře). Proto jsou obě symetrické, jak říkají Penroseovy podmínky 3 a 4.

> [!karta|08]- Jak ze singulárního rozkladu dostaneš pseudoinverzi a čím se liší od vzorce pro inverzi?
> **$A^+ = V\Sigma^+U^{\mathsf{T}}$**, kde $\Sigma^+ \in \mathbb{R}^{n \times m}$ má na diagonále $1/\sigma_1, \dots, 1/\sigma_r$ a jinak nuly. Rozdíl: obracejí se **jen nenulové** singulární hodnoty a $\Sigma^+$ má transponovaný rozměr.

> [!karta|09]- Proč nedává smysl sčítat body, ale afinní kombinace $(1 - t)\vec{a} + t\vec{b}$ smysl dává?
> Posuneme-li počátek o $\vec{p}$, součet $\vec{a} + \vec{b}$ se posune o $2\vec{p}$, takže výsledný bod **závisí na volbě počátku**. Afinní kombinace má **součet koeficientů 1**, posune se přesně o $\vec{p}$, takže jde o tentýž bod: $(1 - t)\vec{a} + t\vec{b} = \vec{a} + t(\vec{b} - \vec{a})$, bod plus vektor.

> [!karta|10]- Proč je zaměření afinního podprostoru určené jednoznačně, ale bod $\vec{a}$ v zápisu $Q = \vec{a} + V$ ne?
> **$V = \{\vec{c} - \vec{d} \mid \vec{c}, \vec{d} \in Q\}$**: zaměření jsou všechny rozdíly bodů $Q$, tedy je dané samotnou množinou. Bod lze nahradit libovolným $\vec{b} = \vec{a} + \vec{w} \in Q$, protože $\vec{w} + V = V$.

> [!karta|11]- Kdy je afinní podprostor $\vec{a} + V$ zároveň lineárním podprostorem?
> **Právě když obsahuje $\vec{o}$, tj. když $\vec{a} \in V$** (pak $\vec{a} + V = V$). Lineární podprostor musí obsahovat nulu; naopak každý lineární podprostor je afinní s $\vec{a} = \vec{o}$.

> [!karta|12]- Proč z toho, že body $\vec{a}$ a $\vec{b}$ v zápisech dvou rovnoběžných podprostorů jsou různé, neplyne, že jsou podprostory disjunktní?
> Bod v zápisu **lze nahradit libovolným jiným bodem** podprostoru. V úloze 14.5 je $\vec{a} \ne \vec{b}$, a přesto $\vec{a} + 2\vec{v} = \vec{b}$ a přímka leží v rovině. Rozhoduje podmínka **$\vec{a} - \vec{b} \in W$**.

> [!karta|13]- Dokaž: je-li $V \le W$, pak $\vec{a} + V \subseteq \vec{b} + W \iff \vec{a} - \vec{b} \in W$.
> $(\Rightarrow)$ $\vec{a} \in \vec{b} + W$, tedy $\vec{a} = \vec{b} + \vec{w}$ a **$\vec{a} - \vec{b} = \vec{w} \in W$**. $(\Leftarrow)$ $\vec{b} + W = \vec{b} + (\vec{a} - \vec{b}) + W = \vec{a} + W \supseteq \vec{a} + V$, protože **$V \le W$**.

> [!karta|14]- Dokaž: nerovnoběžné $\vec{a} + V$ a $\vec{b} + W$ jsou různoběžné $\iff \vec{a} - \vec{b} \in V + W$.
> Společný bod $\iff$ $\vec{a} + \vec{v} = \vec{b} + \vec{w}$ pro nějaká $\vec{v} \in V$, $\vec{w} \in W$ $\iff$ **$\vec{a} - \vec{b} = \vec{w} - \vec{v}$** $\iff$ $\vec{a} - \vec{b} \in V + W$ (s $\vec{v}$ probíhá $V$ i $-\vec{v}$).

> [!karta|15]- Popiš postup, jak rozhodnout o vzájemné poloze $Q = \vec{a} + V$ a $R = \vec{b} + W$.
> 1. **$V \le W$ nebo $W \le V$?** (směrové vektory menšího zaměření v obalu většího) 2. Rovnoběžné: **$\vec{a} - \vec{b} \in W$** → vnořené, jinak disjunktní. 3. Nerovnoběžné: **$\vec{a} - \vec{b} \in V + W$** → různoběžné, jinak mimoběžné. Každý krok je soustava s rozšířenou maticí.

> [!karta|16]- Proč dvě přímky v $\mathbb{R}^2$ nemohou být mimoběžné?
> Nerovnoběžné přímky mají různé směry, takže **$V + W = \mathbb{R}^2$** a $\vec{a} - \vec{b} \in V + W$ vždy; podle věty 14.9 jsou různoběžné. Mimoběžnost potřebuje **$\dim(V + W) < n$**, poprvé tedy v $\mathbb{R}^3$.

### Příklady na procvičení

> [!priklad|17]- Najdi pseudoinverzi řádkové matice $A = (1\ \ 1)$ a ověř $AA^+A = A$.
> Vzory čísla $y$ jsou $x_1 + x_2 = y$, nejkratší je kolmý k jádru $\operatorname{span}\{(1; -1)\}$, tedy $(\frac{y}{2}; \frac{y}{2})$. **$A^+ = \frac{1}{2}\begin{pmatrix} 1 \\ 1 \end{pmatrix}$**. $AA^+ = (1)$, takže $AA^+A = A$.

> [!priklad|18]- Najdi pseudoinverzi sloupce $B = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$.
> Sloupec je LN, $B^+ = (B^{\mathsf{T}}B)^{-1}B^{\mathsf{T}} = \frac{1}{5}(1\ \ 2)$. **$B^+ = (\frac{1}{5}\ \ \frac{2}{5})$**. Kontrola: $B^+B = 1$ a $BB^+ = \frac{1}{5}\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ je projekce na přímku $\operatorname{span}\{(1; 2)\}$.

> [!priklad|19]- Spočti $A^{-1}$ pro $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$ ze singulárního rozkladu $U = \frac{1}{\sqrt{10}}\begin{pmatrix} 1 & 3 \\ 3 & -1 \end{pmatrix}$, $\Sigma = \operatorname{diag}(3\sqrt{5}, \sqrt{5})$, $V = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$.
> $A^{-1} = V\Sigma^{-1}U^{\mathsf{T}} = \frac{1}{\sqrt{20}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}\begin{pmatrix} \frac{1}{3\sqrt{5}} & 0 \\ 0 & \frac{1}{\sqrt{5}} \end{pmatrix}\begin{pmatrix} 1 & 3 \\ 3 & -1 \end{pmatrix} =$ **$\frac{1}{15}\begin{pmatrix} 5 & 0 \\ -4 & 3 \end{pmatrix}$**. Zkouška: $A \cdot A^{-1} = E$.

> [!priklad|20]- Najdi nejkratší vzor vektoru $(0; 1)$ při zobrazení $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$.
> Vzory: $(0; 0; 1) + t(1; -1; 1)$. Kolmost na jádro: $\langle(t; -t; 1 + t)\vert(1; -1; 1)\rangle = 1 + 3t = 0$, $t = -\frac{1}{3}$. **Nejkratší vzor $\frac{1}{3}(-1; 1; 2)$**, druhý sloupec $A^+$.

> [!priklad|21]- Urči vzájemnou polohu rovin $Q = (3; 1; -1) + \operatorname{span}\{(2; 1; 0), (1; 1; 2)\}$ a $R = (2; 2; 5) + \operatorname{span}\{(1; 0; -2), (1; -1; 6)\}$ v $\mathbb{R}^3$.
> Čtyři směrové vektory mají hodnost $3$, takže $\dim(V + W) = 3 > 2$ a **roviny nejsou rovnoběžné**. $V + W = \mathbb{R}^3 \ni \vec{a} - \vec{b}$, tedy **různoběžné**; průsečík je přímka $(2; 2; 5) + \operatorname{span}\{(1; 0; -2)\}$.

> [!priklad|22]- Urči vzájemnou polohu přímky $Q = (2; 1; 3) + \operatorname{span}\{(-1; 2; 2)\}$ a roviny $R = (1; 6; -1) + \operatorname{span}\{(3; 1; 2), (2; -2; 3)\}$.
> $(-1; 2; 2) \notin W$ (tři vektory mají hodnost $3$), takže **nejsou rovnoběžné**. $V + W = \mathbb{R}^3 \ni \vec{a} - \vec{b} = (1; -5; 4)$, tedy **různoběžné**: $\vec{a} - \vec{b} = 0\cdot(-1; 2; 2) - (3; 1; 2) + 2(2; -2; 3)$, průsečík je bod **$(2; 1; 3)$**.

> [!priklad|23]- Urči vzájemnou polohu přímky $Q = (2; 1; 1) + \operatorname{span}\{(3; -2; 5)\}$ a roviny $R = (1; 3; 2) + \operatorname{span}\{(1; -1; 2), (-1; -1; 0)\}$.
> $(3; -2; 5) = \frac{5}{2}(1; -1; 2) - \frac{1}{2}(-1; -1; 0) \in W$, takže **rovnoběžné**. $\vec{a} - \vec{b} = (1; -2; -1)$: matice $(W \mid \vec{a} - \vec{b})$ má hodnost $3 > 2$, tedy $\vec{a} - \vec{b} \notin W$ a **přímka s rovinou je rovnoběžná disjunktní**.

> [!priklad|24]- Je $Q = \{\vec{x} \in \mathbb{R}^3 \mid x_1 + x_2 - x_3 = 2\}$ afinní podprostor? Najdi bod, zaměření a dimenzi.
> Ano, řešení soustavy (Frobeniova věta). Partikulární řešení $(2; 0; 0)$, homogenní řešení $\operatorname{span}\{(-1; 1; 0), (1; 0; 1)\}$. **$Q = (2; 0; 0) + \operatorname{span}\{(-1; 1; 0), (1; 0; 1)\}$, $\dim Q = 2$**: rovina, a protože $2 = 3 - 1$, i nadrovina.

---
← [[LAG 22 – Spektrální rozklad a singulární rozklad|11. 12. 2026 Spektrální rozklad a singulární rozklad]]

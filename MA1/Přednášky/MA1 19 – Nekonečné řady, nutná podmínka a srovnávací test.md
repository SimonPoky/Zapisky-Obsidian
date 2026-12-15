---
predmet: MA1
prednaska: 19
datum: 2026-12-02
zdroj: "handout 10B, slajdy 3–12"
tags: [prednaska, MA1]
---

# MA1 19 – Nekonečné řady, nutná podmínka a srovnávací test

*Přednáška 19 · středa 2. 12. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 10B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout10b.pdf)

Témata: `IIR filtr` `impulsní odezva` `nekonečná řada` `částečný součet` `konvergence a divergence řady` `Σ 1/2ⁿ, Σ 1, Σ (−1)ⁿ` `linearita řad` `geometrická řada` `teleskopická řada` `nutná podmínka konvergence` `kontrapozice` `řady s nezápornými členy` `srovnávací test` `majoranta a minoranta`

Dosud jsme sčítali konečně mnoho čísel, nebo jsme „nekonečně mnoho“ sčítali integrálem. Dnes začíná nové téma: součet nekonečně mnoha čísel $a_0 + a_1 + a_2 + \dots$. Definuje se úplně stejně jako [[nevlastní integrál]], tedy jako limita: sečteš prvních $k$ členů a pošleš $k \to +\infty$. Ukážeme dva typy řad, které umíme sečíst přesně (geometrická a teleskopická), první test, kterým se divergence pozná hned, a srovnávací test pro řady s nezápornými členy.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| impulsní odezva IIR filtru | odezva $y_k = a^{k-1}b$ na jednotkový impuls; filtr je stabilní, když $\sum \vert y_k\vert$ je konečné | $a = \frac{1}{2}$, $b = 1$: součet $2$ |
| nekonečná řada, částečný součet | $s_k = a_0 + \dots + a_k$, $\sum_{n=0}^{+\infty} a_n = \lim_{k \to +\infty} s_k$ | $\sum \frac{1}{2^n} = 2$ |
| konvergence / divergence | limita je reálné číslo / je $\pm\infty$ nebo neexistuje | $\sum 1 = +\infty$, $\sum (-1)^n$ neexistuje |
| linearita řad | $\sum (ra_n + sb_n) = rA + sB$, pokud je $rA + sB$ definováno | |
| geometrická řada | $a_0q^n$: konverguje $\Leftrightarrow \vert q\vert < 1$, součet $\frac{a_0}{1 - q}$ | $\sum (\frac{2}{3})^n = 3$ |
| teleskopická řada | $a_n = b_n - b_{n+1}$: $s_k = b_0 - b_{k+1}$ | $\sum_{n \ge 1}\frac{1}{n^2 + n} = 1$ |
| nutná podmínka konvergence | řada konverguje $\Rightarrow \lim a_n = 0$; opačně neplatí | $\lim a_n \ne 0 \Rightarrow$ diverguje |
| řada s nezápornými členy | $a_n \ge 0$: částečné součty neklesají | |
| srovnávací test | $0 \le a_n \le b_n$: $\sum b_n$ konverguje $\Rightarrow \sum a_n$ konverguje; $\sum a_n$ diverguje $\Rightarrow \sum b_n$ diverguje | $\frac{3}{2^n + 1} \le \frac{3}{2^n}$ |

## §1 Motivace: impulsní odezva IIR filtru

V [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí|MA1 16]] jsme vyhlazovali signál [[konvoluce|konvolucí]] s konečným „razítkem“ vah. Filtr typu IIR (Infinite Impulse Response) místo toho používá zpětnou vazbu: nový výstup je vážený nový vstup plus násobek předchozího výstupu (slajd 3),

$$
y_0 = 0, \qquad y_k = b \cdot x_k + a \cdot y_{k-1} \quad \text{pro } k \ge 1.
$$

Tady $x_k$ je vstup, $y_k$ výstup, $b$ váha nového měření a $a$ koeficient zpětné vazby. Stabilitu filtru zjistíme tak, že pošleme **jednotkový impuls** $x_0 = 1$, $x_k = 0$ pro $k \ge 1$ (na váhu skočí kočka a hned seskočí) a sečteme všechno, co filtr vydá. Této posloupnosti výstupů se říká **impulsní odezva**; filtr je stabilní, když je $\sum_{k=0}^{+\infty}\vert y_k\vert$ reálné číslo. ^impulsni-odezva

Výpočet (slajd 4): $y_0 = 0$, $y_1 = b$, $y_2 = ab$, $y_3 = a^2b$, …, tedy $y_k = a^{k-1}b$ pro $k \ge 1$. Pro $n \ge 1$ je

$$
\sum_{k=0}^{n} y_k = \sum_{k=1}^{n} a^{k-1}b = b\sum_{k=0}^{n-1} a^k = \begin{cases} b \cdot n, & a = 1, \\[2pt] b \cdot \dfrac{1 - a^n}{1 - a}, & a \ne 1. \end{cases}
$$

Pro $n \to +\infty$ (a $b > 0$) dostaneme

$$
\sum_{k=0}^{+\infty} y_k = \lim_{n \to +\infty}\sum_{k=0}^{n} y_k = \begin{cases} +\infty, & a \ge 1, \\ \text{neexistuje}, & a \le -1, \\ \dfrac{b}{1 - a}, & \vert a\vert < 1. \end{cases}
$$

> [!lidsky] Lidsky
> Kočka na váze dá jeden „ťuk“ a filtr ho pak ozvěnou opakuje, pokaždé $a$-krát slabší. Když je $\vert a\vert < 1$, ozvěny slábnou a jejich součet je konečný: filtr se uklidní. Když $\vert a\vert \ge 1$, ozvěny neslábnou a filtr „rozkmitá“ nebo uteče do nekonečna.

> [!example] Příklad
> $a = 0{,}8$, $b = 2$: odezva $2;\ 1{,}6;\ 1{,}28;\ \dots$ a součet $\frac{2}{1 - 0{,}8} = 10$. Pro $a = 1$ je odezva samé $b$ a součet $+\infty$, pro $a = -1$ se součty střídají $b, 0, b, 0, \dots$ a limita neexistuje.

> [!obrazek] Impulsní odezva pro různá $a$
> ![[ma119-iir.png]]
> *Vlevo odezva $y_k = a^{k-1}$ pro $b = 1$: modře $a = 0{,}5$, zeleně $a = -0{,}5$ (ozvěny slábnou), oranžově $a = 1$ (neslábnou), červeně $a = -1{,}1$ (rostou). Vpravo součty $y_0 + \dots + y_n$: modrá se blíží k $\frac{1}{1 - 0{,}5} = 2$ (tečkovaná čára), zelená k $\frac{1}{1 + 0{,}5} = \frac{2}{3}$, oranžová roste nade všechny meze, červená kmitá stále víc.*

## §2 Nekonečná řada a její součet

> [!definice] Definice · slajd 5
> Pro posloupnost $a_n$ definovanou pro všechna $n \ge n_0$ označme
> $$
> s_k = \sum_{n=n_0}^{k} a_n, \qquad k \ge n_0.
> $$
> Číslu $s_k$ říkáme **$k$-tý částečný součet** řady $\sum_{n=n_0}^{+\infty} a_n$. Pokud $\lim_{k \to +\infty} s_k = S$, píšeme $S = \sum_{n=n_0}^{+\infty} a_n$ a $S$ je **součet řady**.
> - Je-li $S \in \mathbb{R}$, řada **konverguje**.
> - Je-li $S \in \{-\infty, +\infty\}$ nebo limita neexistuje, řada **diverguje**.

^def-rada

> [!lidsky] Lidsky
> Nekonečný součet se nedá „dosčítat“, tak sčítáš postupně: $s_0 = a_0$, $s_1 = a_0 + a_1$, $s_2 = a_0 + a_1 + a_2$, … a díváš se, kam se mezisoučty blíží. Je to stejný trik jako u [[nevlastní integrál|nevlastního integrálu]]: integrál do $x$ a pak $x \to +\infty$, tady součet do $k$ a pak $k \to +\infty$. Řada je tedy jen [[limita ve směru|limita]] [[posloupnost|posloupnosti]] částečných součtů.

> [!example] Příklad · slajd 6
> 1. $\sum_{n=0}^{+\infty}\frac{1}{2^n}$: $s_k = 1 + \frac{1}{2} + \dots + \frac{1}{2^k} = 2 - \frac{1}{2^k} \to 2$, **konverguje**, $S = 2$.
> 2. $\sum_{n=0}^{+\infty} 1$: $s_k = k + 1 \to +\infty$, **diverguje** ($S = +\infty$).
> 3. $\sum_{n=0}^{+\infty}(-1)^n$: $s_0 = 1$, $s_1 = 0$, $s_2 = 1$, $s_3 = 0$, …, tedy $s_{2k} = 1$ a $s_{2k+1} = 0$. Podle věty o [[limita sudých a lichých členů|sudých a lichých členech]] limita neexistuje, **diverguje**.

> [!obrazek] Částečné součty tří řad
> ![[ma119-castecne-soucty.png]]
> *Modře $\sum\frac{1}{2^n}$: částečné součty se blíží zelené čáře $2$. Oranžově $\sum 1$: rostou nade všechny meze. Červeně $\sum(-1)^n$: skáčou mezi $1$ a $0$ a limitu nemají.*

> [!pozor] Divergentní neznamená „nekonečný“
> Řada $\sum(-1)^n$ má omezené částečné součty, a přesto diverguje: diverguje každá řada, která nekonverguje, tedy i ta, jejíž součty jen kmitají.

> [!navic] Konvence
> V obecných úvahách bereme $a_n$ definovanou pro všechna $n \ge 0$ a píšeme $\sum_{n=0}^{+\infty} a_n$. Na začátku nezáleží: změna nebo vynechání konečně mnoha členů **může změnit součet, ale ne konvergenci** (všechny částečné součty od jistého $k$ se posunou o stejné číslo, které může být i $0$, viz [[limita posunuté posloupnosti]]).

## §3 Aritmetika řad

> [!veta] Tvrzení (linearita řad) · slajd 7
> Ať ==$\sum_{n=0}^{+\infty} a_n = A$ a $\sum_{n=0}^{+\infty} b_n = B$ a $r, s \in \mathbb{R}$==. Pak
> $$
> \sum_{n=0}^{+\infty}(r a_n + s b_n) = rA + sB,
> $$
> **pokud je výraz $rA + sB$ definován**. Speciálně pro $A, B \in \mathbb{R}$ je řada $\sum(ra_n + sb_n)$ konvergentní.
> > [!note]- Důkaz
> > Označ $s_k = \sum_{n=0}^{k} a_n$, $t_k = \sum_{n=0}^{k} b_n$, takže $A = \lim s_k$, $B = \lim t_k$. Konečný součet se dá rozdělit:
> > $$
> > r s_k + s t_k = r\sum_{n=0}^{k} a_n + s\sum_{n=0}^{k} b_n = \sum_{n=0}^{k}(r a_n + s b_n).
> > $$
> > Vpravo je $k$-tý částečný součet nové řady. Podle [[linearita limity|linearity limity]] je $\lim_{k \to +\infty}(r s_k + s t_k) = r\lim s_k + s\lim t_k = rA + sB$, pokud je pravá strana definována.

^veta-linearita-rad

> [!lidsky] Lidsky
> Konvergentní řady se sčítají a násobí číslem „člen po členu“, stejně jako konečné součty. Řada je limita, takže tvrzení je jen linearita limity použitá na částečné součty.

> [!example] Příklad
> $\sum_{n=0}^{+\infty}\left(\frac{3}{2^n} - \frac{1}{3^n}\right) = 3 \cdot 2 - \frac{3}{2} = \frac{9}{2}$, protože $\sum\frac{1}{2^n} = 2$ a $\sum\frac{1}{3^n} = \frac{1}{1 - 1/3} = \frac{3}{2}$.

> [!pozor] Podmínka „pokud je $rA + sB$ definováno“
> $\sum 1 = +\infty$ a $\sum(-1) = -\infty$, ale řada členů $1 + (-1) = 0$ má součet $0$. Výraz $(+\infty) + (-\infty)$ definován není, takže linearita tady nic neříká a „$\infty - \infty = 0$“ z ní vyvodit nejde.

## §4 Geometrická a teleskopická řada

> [!veta] Geometrická řada · slajd 7
> Řada s členy $a_n = a_0q^n$, kde $q \ne 0$ je **kvocient**, se nazývá **geometrická**. Pro $q \ne 1$ je
> $$
> s_k = a_0\frac{1 - q^{k+1}}{1 - q},
> $$
> takže ==pro $a_0 \ne 0$== řada **konverguje právě pro $\vert q\vert < 1$** a pak $S = \dfrac{a_0}{1 - q}$. Pro $\vert q\vert \ge 1$ diverguje.

^veta-geometricka-rada

> [!lidsky] Lidsky
> Každý člen je $q$-násobek předchozího. Když $\vert q\vert < 1$, členy se zmenšují tak rychle, že se nasčítají jen do konečného čísla $\frac{a_0}{1 - q}$ (první člen děleno „kolik zbývá do jedničky“). Vzorec pro $s_k$ plyne z $(1 - q)(1 + q + \dots + q^k) = 1 - q^{k+1}$.

> [!example] Příklad
> $\sum_{n=0}^{+\infty}\left(\frac{2}{3}\right)^n = \frac{1}{1 - 2/3} = 3$. $\sum_{n=1}^{+\infty} 5\left(-\frac{1}{2}\right)^n$ začíná členem $-\frac{5}{2}$, tedy $S = \frac{-5/2}{1 + 1/2} = -\frac{5}{3}$. $\sum 2^n$ diverguje ($q = 2$).

> [!veta] Teleskopická řada · slajd 7
> Řada $\sum_{n=0}^{+\infty} a_n$, kde $a_n = b_n - b_{n+1}$ pro nějakou posloupnost $b_n$, se nazývá **teleskopická**. Pak
> $$
> s_k = (b_0 - b_1) + (b_1 - b_2) + \dots + (b_k - b_{k+1}) = b_0 - b_{k+1},
> $$
> a ==existuje-li vlastní limita $\lim_{k \to +\infty} b_k = B$==, řada **konverguje a $S = b_0 - B$**.

^veta-teleskopicka-rada

> [!lidsky] Lidsky
> Jako vysunovací dalekohled: vnitřní členy se navzájem zruší ($-b_1 + b_1$, $-b_2 + b_2$, …) a z celého součtu zbude jen první a poslední kousek.

> [!example] Příklady · slajd 8
> 1. $\frac{1}{n^2 + n} = \frac{1}{n} - \frac{1}{n + 1}$, tedy $b_n = \frac{1}{n}$ a $s_k = b_1 - b_{k+1} = 1 - \frac{1}{k + 1} \to 1$. **$\sum_{n=1}^{+\infty}\frac{1}{n^2 + n} = 1$** (řada začíná $n = 1$, proto se odečítá od $b_1$).
> 2. $\frac{1}{\sqrt{n + 1} + \sqrt{n}} = \sqrt{n + 1} - \sqrt{n} = (-\sqrt{n}) - (-\sqrt{n + 1})$, tedy $b_n = -\sqrt{n}$ a $s_k = \sqrt{k + 1} \to +\infty$. **$\sum_{n=0}^{+\infty}\frac{1}{\sqrt{n + 1} + \sqrt{n}} = +\infty$**, přestože členy jdou k nule.

> [!navic] Proč potřebujeme testy
> Většina řad není ani geometrická, ani teleskopická, a jejich součet přesně nespočítáme. Často ale stačí vědět, **jestli** konvergují. K tomu slouží testy konvergence (slajd 8).

## §5 Nutná podmínka konvergence

> [!veta] Nutná podmínka konvergence (také: test divergence) · slajd 9
> ==Pokud řada $\sum_{n=0}^{+\infty} a_n$ konverguje==, potom **$\lim_{n \to +\infty} a_n = 0$**.
> > [!note]- Důkaz
> > Ať $S = \lim s_k \in \mathbb{R}$. Pro $n \ge 1$ je $a_n = s_n - s_{n-1}$ a obě posloupnosti $s_n$, $s_{n-1}$ jdou k $S$ ([[limita posunuté posloupnosti]]). Podle [[linearita limity|linearity limity]] je $\lim a_n = S - S = 0$. Rozdíl je definovaný právě proto, že $S$ je reálné číslo.

^veta-nutna-podminka

> [!lidsky] Lidsky
> Když se mezisoučty ustálí, musí přidávané kousky mizet: kdyby se pořád přidávalo aspoň něco pevného, součet by nikdy nezastavil. Opačně to ale neplatí: kousky mohou mizet, a součet přesto uteče do nekonečna.

Používá se v **kontrapozici**: je-li $\lim a_n \ne 0$, tedy buď $\lim a_n$ neexistuje, nebo existuje a je různá od nuly, pak **řada diverguje**.

> [!example] Příklad
> $\sum\frac{n}{n + 1}$ diverguje, protože $\frac{n}{n + 1} \to 1 \ne 0$. $\sum(-1)^n$ diverguje, protože $\lim(-1)^n$ neexistuje.

> [!pozor] Opačná implikace neplatí
> $\lim a_n = 0$ konvergenci **nezaručuje**: test v tom případě nerozhodne. Protipříklad máme už teď: $a_n = \frac{1}{\sqrt{n + 1} + \sqrt{n}} \to 0$, ale teleskopická řada z §4 diverguje. Příště uvidíme, že diverguje i $\sum\frac{1}{n}$.

## §6 Řady s nezápornými členy a srovnávací test

> [!definice] Definice · slajd 10
> Řada $\sum_{n=0}^{+\infty} a_n$ je **řada s nezápornými členy**, jestliže $a_n \ge 0$ pro všechna $n$.

^def-nezaporne-cleny

> [!lidsky] Lidsky
> Když se pořád jen přičítá, částečné součty nemůžou klesat. Taková řada proto nemůže „kmitat“ jako $\sum(-1)^n$: buď se ustálí na reálném čísle, nebo uteče do $+\infty$.

> [!example] Příklad
> $\sum\frac{1}{2^n}$, $\sum 1$ a $\sum\frac{3}{2^n + 1}$ mají nezáporné členy. $\sum(-1)^n$ ne ($a_1 = -1$).

Částečné součty řady s nezápornými členy tvoří [[neklesající posloupnost]] ($s_{k+1} = s_k + a_{k+1} \ge s_k$). Podle [[věta o limitě monotónní posloupnosti|věty o limitě monotónní posloupnosti]] má proto vždy limitu: konečnou, jsou-li $s_k$ shora omezené, jinak $+\infty$. Proto se dnešní testy týkají právě takových řad a jsou založené na **porovnání dvou řad**. Test může být **neprůkazný**: ne vždy rozhodne.

> [!veta] Srovnávací test · slajd 11
> Ať ==$\sum_{n=0}^{+\infty} a_n$ a $\sum_{n=0}^{+\infty} b_n$ jsou řady s nezápornými členy a $a_n \le b_n$ pro všechna $n$==. Potom
> 1. jestliže **$\sum b_n$ konverguje, pak $\sum a_n$ konverguje**;
> 2. jestliže **$\sum a_n$ diverguje, pak $\sum b_n$ diverguje**.
>
> Řadě $\sum b_n$ se říká **majoranta**, řadě $\sum a_n$ **minoranta**.
> > [!note]- Důkaz
> > Pro částečné součty platí $s_k = \sum_{n=0}^{k} a_n \le \sum_{n=0}^{k} b_n = t_k$. Obě posloupnosti neklesají, tedy mají limity $S = \lim s_k$, $T = \lim t_k$ v $\mathbb{R} \cup \{+\infty\}$, a z nerovnosti plyne $S \le T$ ([[nerovnost ve směru]], [[věta o sevření]]).
> > (1) $T \in \mathbb{R}$ ⇒ $S \le T < +\infty$, takže $S \in \mathbb{R}$.
> > (2) je kontrapozice (1): $S = +\infty$ ⇒ $T = +\infty$.

^veta-srovnavaci-test

> [!lidsky] Lidsky
> Konvergentní majoranta je „strop“: řada pod ním má menší mezisoučty a nemá kam utéct. Divergentní minoranta je „podlaha“: když utíká do nekonečna i to menší, větší řada musí taky. Zbylé dvě kombinace nic neříkají: pod divergentní řadou může být cokoli a nad konvergentní taky.

> [!example] Příklad · slajd 12
> $\sum_{n=0}^{+\infty}\frac{3}{2^n + 1}$ má nezáporné členy a $2^n + 1 > 2^n$, tedy $\frac{3}{2^n + 1} \le \frac{3}{2^n}$. Majoranta $\sum\frac{3}{2^n} = 3\sum\frac{1}{2^n} = 3 \cdot 2 = 6$ je geometrická a konverguje, takže **$\sum\frac{3}{2^n + 1}$ konverguje** (a její součet je nejvýš $6$; numericky $\approx 3{,}79$).

> [!obrazek] Srovnávací test
> ![[ma119-srovnani.png]]
> *Vlevo členy: oranžově majoranta $\frac{3}{2^n}$, modře $\frac{3}{2^n + 1}$, modrý sloupec je vždy nižší. Vpravo částečné součty: oranžové se blíží k $6$, modré leží pod nimi, a proto mají konečnou limitu ($\approx 3{,}79$).*

> [!pozor] Bez nezápornosti test neplatí
> $a_n = -1 \le 0 = b_n$: $\sum b_n = 0$ konverguje, ale $\sum a_n = -\infty$ diverguje. Nerovnost $a_n \le b_n$ hlídá jen „strop“, záporné členy mohou utéct dolů.

> [!navic] Stačí „od jistého $n$“
> Nerovnost $a_n \le b_n$ stačí mít pro všechna $n \ge n_0$ (konvence ze slajdu 6): konečně mnoho prvních členů konvergenci neovlivní. Příště: další příklad srovnání (slajd 13), srovnávací test v limitním tvaru a integrální test (slajdy 14–19), pak testy, které nepotřebují druhou řadu.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Jak souvisí součet řady $\sum a_n$ s limitou posloupnosti a s nevlastním integrálem?
> Součet je **limita posloupnosti částečných součtů** $s_k = a_0 + \dots + a_k$. Stejně jako u nevlastního integrálu ($\lim_{x \to +\infty}\int_a^x f$) se „nekonečno“ obejde tak, že se sečte jen kus a pak se jde **limitou** k nekonečnu.

> [!karta|02]- Proč diverguje $\sum_{n=0}^{+\infty}(-1)^n$, i když jsou její částečné součty omezené?
> $s_{2k} = 1$ a $s_{2k+1} = 0$, takže posloupnost $s_k$ má dvě různé „limity“ sudých a lichých členů a **limita neexistuje**. Divergence znamená „limita není reálné číslo“, tedy i **neexistence**, ne jen $\pm\infty$.

> [!karta|03]- Dokaž: je-li $\sum a_n = A$ a $\sum b_n = B$ ($A, B \in \mathbb{R}$), pak $\sum(r \cdot a_n + s \cdot b_n) = rA + sB$.
> Označme částečné součty $A_k = \sum_{n=0}^{k} a_n \to A$ a $B_k = \sum_{n=0}^{k} b_n \to B$. Pak $\sum_{n=0}^{k}(ra_n + sb_n) = rA_k + sB_k$ (**konečný součet jde rozdělit**) a podle **linearity limity** $\lim_{k \to +\infty}(rA_k + sB_k) = rA + sB$.

> [!karta|04]- Proč linearita řad vyžaduje, aby byl výraz $rA + sB$ definován?
> Jinak by vyšel nesmysl: $\sum 1 = +\infty$, $\sum(-1) = -\infty$, ale $\sum(1 - 1) = 0$. **$(+\infty) + (-\infty)$ není definováno**, takže z linearity nic neplyne.

> [!karta|05]- Odvoď součet geometrické řady $\sum_{n=0}^{+\infty} a_0q^n$ pro $\vert q\vert < 1$.
> $(1 - q)(1 + q + \dots + q^k) = 1 - q^{k+1}$, tedy $s_k = a_0\frac{1 - q^{k+1}}{1 - q}$. Pro $\vert q\vert < 1$ je **$q^{k+1} \to 0$**, takže $S = \frac{a_0}{1 - q}$.

> [!karta|06]- Proč geometrická řada s $a_0 \ne 0$ a $\vert q\vert \ge 1$ diverguje?
> Členy $a_0q^n$ nejdou k nule ($\vert a_0q^n\vert \ge \vert a_0\vert > 0$), takže diverguje podle **nutné podmínky konvergence**.

> [!karta|07]- Proč je částečný součet teleskopické řady $s_k = b_0 - b_{k+1}$ a kdy taková řada konverguje?
> V $(b_0 - b_1) + (b_1 - b_2) + \dots + (b_k - b_{k+1})$ se **vnitřní členy zruší**. Konverguje, právě když má $b_k$ **vlastní limitu** $B$; pak $S = b_0 - B$.

> [!karta|08]- Dokaž nutnou podmínku konvergence: $\sum a_n$ konverguje $\Rightarrow \lim a_n = 0$.
> **$a_n = s_n - s_{n-1}$** a obě posloupnosti jdou k téže reálné $S$, takže $\lim a_n = S - S = 0$ (linearita limity).

> [!karta|09]- Jak se nutná podmínka konvergence používá v praxi a co z ní neplyne?
> V **kontrapozici**: $\lim a_n \ne 0$ (neexistuje, nebo je nenulová) ⇒ **řada diverguje**. Z $\lim a_n = 0$ **neplyne nic**: $\frac{1}{\sqrt{n + 1} + \sqrt{n}} \to 0$, a řada přesto diverguje.

> [!karta|10]- Proč má řada s nezápornými členy vždy součet (reálné číslo nebo $+\infty$)?
> Částečné součty **neklesají** ($s_{k+1} = s_k + a_{k+1} \ge s_k$), a monotónní posloupnost má vždy limitu: **konečnou**, je-li shora omezená, jinak $+\infty$.

> [!karta|11]- Dokaž srovnávací test pro $0 \le a_n \le b_n$.
> $s_k \le t_k$ a obě neklesají, tedy mají limity $S \le T$ (**nerovnost se zachová v limitě**). $T \in \mathbb{R}$ ⇒ $S \in \mathbb{R}$; (2) je **kontrapozice** (1).

> [!karta|12]- Platí $0 \le a_n \le b_n$ a $\sum a_n$ konverguje. Co lze říct o $\sum b_n$?
> **Nic**: test je neprůkazný. $a_n = 0$, $b_n = 1$: $\sum a_n = 0$, $\sum b_n = +\infty$; ale také $b_n = \frac{1}{2^n}$ konverguje.

> [!karta|13]- Proč srovnávací test potřebuje nezáporné členy?
> Nerovnost $a_n \le b_n$ hlídá jen strop. Protipříklad: $a_n = -1 \le 0 = b_n$, **$\sum b_n$ konverguje, $\sum a_n = -\infty$**.

> [!karta|14]- Kdy je IIR filtr $y_k = bx_k + ay_{k-1}$ stabilní a proč?
> Impulsní odezva je $y_k = a^{k-1}b$, tedy $\sum\vert y_k\vert = \vert b\vert\sum\vert a\vert^{k-1}$ je **geometrická řada**: pro $b \ne 0$ je konečná, **právě když $\vert a\vert < 1$**.

> [!karta|22]- Proč srovnávací test vyžaduje řady s nezápornými členy? Uveď protipříklad, kde $a_n \le b_n$ a $\sum b_n$ konverguje, ale $\sum a_n$ ne.
> Bez nezápornosti nerovnost $a_n \le b_n$ omezuje $a_n$ jen **shora**, ne zdola. Protipříklad: **$a_n = -1$, $b_n = \frac{1}{n^2}$**: $a_n \le b_n$, $\sum b_n$ konverguje, ale $\sum a_n = -\infty$ **diverguje**. U nezáporných členů jsou částečné součty $\sum a_n$ neklesající a shora omezené součtem $\sum b_n$, proto konvergují.

> [!karta|23]- Dokažte nebo vyvraťte: je-li $\lim a_n = 0$, pak $\sum a_n$ konverguje.
> **Tvrzení neplatí.** Protipříklad $a_n = \frac{1}{\sqrt{n + 1} + \sqrt{n}}$, $n \ge 0$: jmenovatel jde k $+\infty$, takže $\lim a_n = 0$. Rozšířením $a_n = \frac{\sqrt{n + 1} - \sqrt{n}}{(n + 1) - n} = \sqrt{n + 1} - \sqrt{n}$, řada je **teleskopická** a $s_k = \sum_{n=0}^{k}(\sqrt{n + 1} - \sqrt{n}) = \sqrt{k + 1} \to +\infty$. Řada tedy **diverguje**. (Nutná podmínka je jen nutná, ne postačující.)

### Příklady na procvičení

> [!priklad|15]- Spočti $\sum_{n=0}^{+\infty}\left(\frac{2}{3}\right)^n$ a $\sum_{n=1}^{+\infty} 5\left(-\frac{1}{2}\right)^n$.
> Geometrické řady: $\frac{1}{1 - 2/3} = $ **$3$**; první člen $-\frac{5}{2}$, kvocient $-\frac{1}{2}$: $\frac{-5/2}{1 + 1/2} = $ **$-\frac{5}{3}$**.

> [!priklad|16]- Spočti $\sum_{n=1}^{+\infty}\frac{1}{n^2 + 3n + 2}$.
> $\frac{1}{(n + 1)(n + 2)} = \frac{1}{n + 1} - \frac{1}{n + 2}$, teleskopická s $b_n = \frac{1}{n + 1}$: $s_k = \frac{1}{2} - \frac{1}{k + 2} \to$ **$\frac{1}{2}$**.

> [!priklad|17]- Rozhodni, zda konverguje $\sum_{n=0}^{+\infty}\frac{n}{n + 1}$.
> $\lim\frac{n}{n + 1} = 1 \ne 0$, podle nutné podmínky **diverguje** (součet $+\infty$, členy jsou nezáporné).

> [!priklad|18]- Rozhodni, zda konverguje $\sum_{n=1}^{+\infty}\frac{1}{3^n + n}$.
> Nezáporné členy a $\frac{1}{3^n + n} \le \frac{1}{3^n}$; majoranta $\sum_{n \ge 1}\frac{1}{3^n} = \frac{1/3}{1 - 1/3} = \frac{1}{2}$ konverguje. **Konverguje** (součet $\le \frac{1}{2}$, numericky $\approx 0{,}392$).

> [!priklad|19]- Konverguje $\sum_{n=1}^{+\infty}\ln\left(1 + \frac{1}{n}\right)$? Členy přece jdou k nule.
> $\ln\frac{n + 1}{n} = \ln(n + 1) - \ln n$, teleskopická s $b_n = -\ln n$: $s_k = \ln(k + 1) \to +\infty$. **Diverguje**, přestože $a_n \to 0$.

> [!priklad|20]- IIR filtr má $a = 0{,}8$ a $b = 2$. Spočti součet impulsní odezvy.
> $y_k = 2 \cdot 0{,}8^{k-1}$ pro $k \ge 1$: $\sum y_k = \frac{2}{1 - 0{,}8} = $ **$10$**, filtr je stabilní.

> [!priklad|21]- Spočti $\sum_{n=0}^{+\infty}\left(\frac{3}{2^n} - \frac{1}{3^n}\right)$.
> Obě řady konvergují: $3 \cdot 2 - \frac{1}{1 - 1/3} = 6 - \frac{3}{2} = $ **$\frac{9}{2}$** (linearita řad).

---
← [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma|26. 11. 2026 Vztah norem, nejlepší aproximace a Sobolevova norma]] · [[MA1 20 – Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test|3. 12. 2026 Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test]] →

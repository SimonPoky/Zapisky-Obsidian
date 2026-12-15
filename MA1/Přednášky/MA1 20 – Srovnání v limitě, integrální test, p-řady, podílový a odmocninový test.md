---
predmet: MA1
prednaska: 20
datum: 2026-12-03
zdroj: "handout 10B, slajdy 13–19; handout 11A, slajdy 3–7"
tags: [prednaska, MA1]
---

# MA1 20 – Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test

*Přednáška 20 · čtvrtek 3. 12. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 10B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout10b.pdf) · [handout 11A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout11a.pdf)

Témata: `Σ 1/√n diverguje` `srovnávací test v limitním tvaru` `integrální test` `p-řada` `věta o testovacích p-řadách` `harmonická řada` `„chová se jako“ 1/nᵖ` `intrinsický test` `d'Alembertův podílový test` `Cauchyův odmocninový test` `neprůkazný test`

Navazujeme na [[MA1 19 – Nekonečné řady, nutná podmínka a srovnávací test|MA1 19]]: pro [[řada s nezápornými členy|řady s nezápornými členy]] máme [[srovnávací test]], ale nerovnost $a_n \le b_n$ se často hledá pracně. Dnes ji nahradíme limitou podílu $a_n/b_n$, přidáme integrální test (řada se porovná s integrálem) a z něj dostaneme celou rodinu „měřítek“ $\sum 1/n^p$. Ve druhé části přijdou dva testy, které nepotřebují žádnou druhou řadu: podílový a odmocninový.

## §0 Přehled na jedné stránce

| test / věta | předpoklady | závěr | typické použití |
| --- | --- | --- | --- |
| srovnávací test v limitním tvaru | $a_n \ge 0$, $b_n > 0$, $\lim\frac{a_n}{b_n} = L$ | $0 < L < +\infty$: obě konvergují, nebo obě divergují | podíl polynomů, odmocniny: srovnat s $\frac{1}{n^p}$ |
| integrální test | $f$ kladná, spojitá, nerostoucí na $[1; +\infty)$ | $\int_1^{+\infty} f$ konverguje $\Leftrightarrow \sum f(n)$ konverguje | $\frac{1}{n^p}$, $\frac{1}{n\ln n}$ |
| věta o testovacích p-řadách | $p \in \mathbb{R}$ | $\sum\frac{1}{n^p}$ konverguje $\Leftrightarrow p > 1$ | měřítko pro srovnání |
| harmonická řada | $\sum\frac{1}{n}$ (p = 1) | diverguje, i když $\frac{1}{n} \to 0$ | protipříklad |
| d'Alembertův podílový test | $a_n > 0$, $\lim\frac{a_{n+1}}{a_n} = A$ | $A < 1$ konv., $A > 1$ div., $A = 1$ nerozhodne | faktoriály, $2^n$ |
| Cauchyův odmocninový test | $a_n \ge 0$, $\lim\sqrt[n]{a_n} = C$ | $C < 1$ konv., $C > 1$ div., $C = 1$ nerozhodne | členy tvaru $(\dots)^n$ |

## §1 Ještě jedno srovnání: $\sum 1/\sqrt{n}$ diverguje

V MA1 19 jsme ukázali, že teleskopická řada $\sum\frac{1}{\sqrt{n + 1} + \sqrt{n}}$ diverguje (má $s_k = \sqrt{k + 1} - 1 \to +\infty$ pro součet od $n = 1$). Teď ji použijeme jako **divergentní minorantu** (slajd 13). Pro $n \ge 1$ je $\sqrt{n + 1} > \sqrt{n}$, tedy

$$
\frac{1}{\sqrt{n + 1} + \sqrt{n}} \le \frac{1}{\sqrt{n} + \sqrt{n}} = \frac{1}{2\sqrt{n}}.
$$

Podle [[srovnávací test|srovnávacího testu]] (část 2) diverguje $\sum_{n=1}^{+\infty}\frac{1}{2\sqrt{n}}$, a protože $\sum\frac{1}{\sqrt{n}} = 2\sum\frac{1}{2\sqrt{n}}$ ([[linearita řad]]), **diverguje i $\sum_{n=1}^{+\infty}\frac{1}{\sqrt{n}}$**.

> [!pozor] Směr nerovnosti
> Na divergenci potřebuješ, aby byla **menší** řada ta divergentní. Kdybys ukázal jen $\frac{1}{2\sqrt{n}} \le$ (něco divergentního), nedokázal bys nic: pod divergentní řadou může ležet i konvergentní.

## §2 Srovnávací test v limitním tvaru

> [!veta] Srovnávací test v limitním tvaru · slajd 14
> Ať ==$\sum_{n=0}^{+\infty} a_n$ a $\sum_{n=0}^{+\infty} b_n$ jsou řady s nezápornými členy, $b_n > 0$ pro všechna $n$, a existuje (vlastní nebo nevlastní) limita $\lim_{n \to +\infty}\frac{a_n}{b_n} = L$==. Potom:
> 1. Je-li $0 < L < +\infty$, pak **obě řady konvergují, nebo obě divergují**.
> 2. Je-li $L = 0$, pak **z divergence $\sum a_n$ plyne divergence $\sum b_n$** (ekvivalentně: z konvergence $\sum b_n$ plyne konvergence $\sum a_n$).
> 3. Je-li $L = +\infty$, pak **z konvergence $\sum a_n$ plyne konvergence $\sum b_n$** (ekvivalentně: z divergence $\sum b_n$ plyne divergence $\sum a_n$).
> > [!note]- Důkaz
> > (1) Protože $L > 0$, je $\frac{L}{2} > 0$ a podle definice limity existuje $n_0$ takové, že $\left\vert\frac{a_n}{b_n} - L\right\vert < \frac{L}{2}$ pro všechna $n \ge n_0$. Tedy $\frac{L}{2} < \frac{a_n}{b_n} < \frac{3L}{2}$ a po vynásobení kladným $b_n$
> > $$
> > \frac{L}{2}\,b_n < a_n < \frac{3L}{2}\,b_n \qquad (n \ge n_0).
> > $$
> > Konverguje-li $\sum a_n$, je to konvergentní majoranta řady $\sum\frac{L}{2}b_n$, ta tedy konverguje a s ní i $\sum b_n = \frac{2}{L}\sum\frac{L}{2}b_n$. Konverguje-li $\sum b_n$, konverguje i $\sum\frac{3L}{2}b_n$, a to je konvergentní majoranta řady $\sum a_n$. Nerovnosti platí jen od $n_0$, ale konečně mnoho členů konvergenci neovlivní.
> > (2) $L = 0$: existuje $n_0$ s $\frac{a_n}{b_n} < 1$, tedy $a_n < b_n$ pro $n \ge n_0$. Diverguje-li $\sum a_n$, je to divergentní minoranta a $\sum b_n$ diverguje.
> > (3) $L = +\infty$: existuje $n_0$ s $\frac{a_n}{b_n} > 1$, tedy $b_n < a_n$ pro $n \ge n_0$. Konverguje-li $\sum a_n$, je to konvergentní majoranta a $\sum b_n$ konverguje.

^veta-limitni-srovnavaci-test

> [!lidsky] Lidsky
> Když se podíl $\frac{a_n}{b_n}$ ustálí na kladném čísle $L$, jsou členy obou řad „až na konstantu stejně velké“: od jistého místa je $a_n$ mezi $\frac{L}{2}b_n$ a $\frac{3L}{2}b_n$. Konstanta konvergenci nezmění, takže se obě řady chovají stejně. Výhoda proti obyčejnému srovnání: nemusíš hledat žádnou nerovnost, stačí spočítat limitu.

> [!example] Příklad
> $\sum_{n=1}^{+\infty}\frac{3n + 1}{n^3 + 2n + 5}$ porovnáme s $b_n = \frac{1}{n^2}$:
> $$
> \lim_{n \to +\infty}\frac{\frac{3n + 1}{n^3 + 2n + 5}}{\frac{1}{n^2}} = \lim_{n \to +\infty}\frac{3n^3 + n^2}{n^3 + 2n + 5} = 3 \in (0; +\infty).
> $$
> Řada $\sum\frac{1}{n^2}$ konverguje ([[věta o testovacích p-řadách]], §4), takže **zadaná řada konverguje** (numericky $\approx 2{,}003$).

> [!obrazek] Podíl $a_n/b_n$ se usadí v pásu
> ![[ma120-limitni-srovnani.png]]
> *Body jsou podíly $\frac{a_n}{b_n}$ pro $a_n = \frac{3n + 1}{n^3 + 2n + 5}$ a $b_n = \frac{1}{n^2}$. Zelená čárkovaná čára je limita $L = 3$, zelený pás je $(\frac{L}{2}; \frac{3L}{2}) = (1{,}5; 4{,}5)$ z důkazu. Červený bod $n = 1$ (podíl $0{,}5$) leží mimo pás, od $n_0 = 2$ jsou všechny body (modré) uvnitř. Proto platí $1{,}5\,b_n < a_n < 4{,}5\,b_n$ pro $n \ge 2$.*

> [!pozor] Případy $L = 0$ a $L = +\infty$ fungují jen jedním směrem
> $a_n = \frac{1}{n^2}$, $b_n = \frac{1}{n}$: $L = \lim\frac{n}{n^2} = 0$, $\sum b_n$ diverguje a $\sum a_n$ přesto konverguje. Při $L = 0$ je $a_n$ „mnohem menší“ než $b_n$, takže $\sum b_n$ hraje roli majoranty: o $\sum a_n$ rozhodne jen konvergence $\sum b_n$, ne její divergence.

## §3 Integrální test

> [!veta] Integrální test · slajd 15
> Ať je ==$f$ kladná, spojitá a nerostoucí na $[1; +\infty)$==. Potom
> $$
> \int_1^{+\infty} f(t)\,\mathrm{d}t \text{ konverguje} \iff \sum_{n=1}^{+\infty} f(n) \text{ konverguje}.
> $$
> > [!note]- Myšlenka důkazu
> > Ať $F$ je [[primitivní funkce]] k $f$ (existuje, $f$ je spojitá). Řada $\sum_{n=1}^{+\infty}\big(F(n + 1) - F(n)\big)$ je [[teleskopická řada]] ($b_n = -F(n)$) a její částečné součty jsou
> > $$
> > s_k = \sum_{n=1}^{k}\big(F(n + 1) - F(n)\big) = F(k + 1) - F(1) = \int_1^{k+1} f(t)\,\mathrm{d}t.
> > $$
> > Řada tedy konverguje, právě když konverguje [[integrál na neomezeném intervalu|nevlastní integrál]]. Podle [[Lagrangeova věta|Lagrangeovy věty]] je $F(n + 1) - F(n) = f(\xi)$ pro nějaké $\xi \in (n; n + 1)$ a protože $f$ je nerostoucí,
> > $$
> > f(n + 1) \le F(n + 1) - F(n) = \int_n^{n+1} f \le f(n).
> > $$
> > Zbytek je dvakrát [[srovnávací test]] (všechny členy jsou kladné): konverguje-li $\sum f(n)$, je to konvergentní majoranta teleskopické řady; konverguje-li teleskopická řada, je konvergentní majorantou řady $\sum f(n + 1)$, a tedy i $\sum f(n)$ (liší se jen prvním členem).

^veta-integralni-test

> [!lidsky] Lidsky
> Člen řady $f(n)$ je obsah obdélníku o šířce $1$ a výšce $f(n)$. U klesající funkce leží takové obdélníky střídavě nad grafem a pod grafem, a proto je součet obdélníků a plocha pod grafem „buď obojí konečné, nebo obojí nekonečné“. Integrál se často spočítá snáz než součet.

> [!example] Příklad
> $\sum_{n=1}^{+\infty}\frac{1}{n^2 + 1}$: funkce $f(t) = \frac{1}{t^2 + 1}$ je na $[1; +\infty)$ kladná, spojitá a klesající a
> $$
> \int_1^{+\infty}\frac{\mathrm{d}t}{t^2 + 1} = \lim_{x \to +\infty}(\operatorname{arctg} x - \operatorname{arctg} 1) = \frac{\pi}{2} - \frac{\pi}{4} = \frac{\pi}{4}.
> $$
> Integrál konverguje, takže **řada konverguje** (numericky $\approx 1{,}077$). Pozor, součet řady **není** $\frac{\pi}{4}$: test říká jen, jestli řada konverguje, ne kolik je součet.

> [!obrazek] Obdélníky nad grafem a pod grafem
> ![[ma120-integralni-test.png]]
> *Modrá křivka je $f(t) = \frac{1}{t^2}$. Oranžový obdélník nad $[n; n + 1]$ má výšku $f(n)$ a leží nad grafem, zelený má výšku $f(n + 1)$ a leží pod grafem. Plocha pod grafem na $[n; n + 1]$ je proto mezi $f(n + 1)$ a $f(n)$: oranžové obdélníky dohromady dávají $\sum f(n)$, zelené $\sum f(n + 1)$.*

> [!navic] Nemusí se začínat od $1$
> Stejně funguje test na $[n_0; +\infty)$ pro libovolné $n_0$: konečně mnoho členů konvergenci nezmění. Tak se třeba ukáže, že $\sum_{n=2}^{+\infty}\frac{1}{n\ln n}$ diverguje (příklad 17). Integrální test zároveň dává odhad součtu: $\int_1^{k+1} f \le s_k \le f(1) + \int_1^{k} f$.

> [!pozor] Bez monotonie test neplatí
> $f(t) = \sin^2(\pi t) + \frac{1}{t^2}$ je kladná a spojitá, ale není nerostoucí. V celých číslech je $\sin(\pi n) = 0$, takže $\sum f(n) = \sum\frac{1}{n^2}$ konverguje, zatímco $\int_1^{+\infty} f = +\infty$ (průměrná hodnota $\sin^2$ je $\frac{1}{2}$). Hodnoty v celých číslech pak o ploše nic neříkají.

## §4 Testovací p-řady a harmonická řada

> [!definice] Definice · slajd 16
> Ať $p \in \mathbb{R}$ je konstanta. Řadě
> $$
> \sum_{n=1}^{+\infty}\frac{1}{n^p}
> $$
> říkáme **p-řada**.

^def-p-rada

> [!lidsky] Lidsky
> Rodina „měřítek“: $p$ říká, jak rychle členy klesají. $p = 2$ je $1 + \frac{1}{4} + \frac{1}{9} + \dots$, $p = \frac{1}{2}$ je $1 + \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{3}} + \dots$ Neznámou řadu pak srovnáš s vhodnou p-řadou.

> [!example] Příklad
> $p = 3$: $\sum\frac{1}{n^3} = 1 + \frac{1}{8} + \frac{1}{27} + \dots$; $p = 0$: $\sum 1$; $p = -1$: $\sum n = 1 + 2 + 3 + \dots$ Řada $\sum\frac{1}{2^n}$ p-řada **není**: proměnná $n$ je v exponentu, ne v základu.

> [!veta] Věta o testovacích p-řadách · slajd 16
> ==Ať $p \in \mathbb{R}$.== Potom
> 1. **pro $p > 1$ p-řada $\sum_{n=1}^{+\infty}\frac{1}{n^p}$ konverguje**;
> 2. **pro $p \le 1$ p-řada diverguje**.
> > [!note]- Důkaz
> > $p \le 0$: pak $\frac{1}{n^p} = n^{-p}$ s $-p \ge 0$, tedy $\frac{1}{n^p} \ge 1$ a členy nejdou k nule (pro $p = 0$ je limita $1$, pro $p < 0$ je $+\infty$). Řada diverguje podle [[nutná podmínka konvergence řady|nutné podmínky konvergence]].
> > $p > 0$: $f(t) = \frac{1}{t^p}$ je na $[1; +\infty)$ kladná, spojitá a klesající, použijeme integrální test. Pro $p \ne 1$:
> > $$
> > \int_1^{+\infty}\frac{\mathrm{d}t}{t^p} = \lim_{x \to +\infty}\left[\frac{t^{1-p}}{1 - p}\right]_1^x = \lim_{x \to +\infty}\frac{x^{1-p} - 1}{1 - p} = \begin{cases}\dfrac{1}{p - 1}, & p > 1, \\[4pt] +\infty, & 0 < p < 1,\end{cases}
> > $$
> > protože pro $p > 1$ je $x^{1-p} \to 0$ a pro $p < 1$ je $x^{1-p} \to +\infty$. Pro $p = 1$ je $\int_1^x\frac{\mathrm{d}t}{t} = \ln x \to +\infty$. Integrál tedy konverguje právě pro $p > 1$.

^veta-p-rady

> [!lidsky] Lidsky
> Hranice je přesně u $p = 1$: $\frac{1}{n^{1{,}01}}$ ještě klesá dost rychle, aby se nasčítalo jen konečné číslo, $\frac{1}{n}$ už ne. Věta je nejpoužívanější nástroj celé kapitoly, protože skoro každou řadu s „polynomiálními“ členy na nějakou p-řadu převedeš.

> [!example] Příklad · slajd 17
> $\sum_{n=1}^{+\infty}\frac{n^2 + 27n - 576}{487n^5 - 76n^3 + 9n^2 - 172n + 12}$: nejvyšší mocniny dají „$\frac{n^2}{487n^5} = \frac{1}{487n^3}$“, srovnáme tedy s 3-řadou:
> $$
> \lim_{n \to +\infty}\frac{\frac{n^2 + 27n - 576}{487n^5 - 76n^3 + 9n^2 - 172n + 12}}{\frac{1}{n^3}} = \frac{1}{487} \in (0; +\infty).
> $$
> Podle [[srovnávací test v limitním tvaru|srovnávacího testu v limitním tvaru]] zadaná řada konverguje, právě když konverguje 3-řada, a ta konverguje ($p = 3 > 1$, [[věta o testovacích p-řadách]]). **Řada konverguje.** (Pár prvních členů je záporných, ale od $n = 15$ je čitatel kladný a na konečně mnoha členech nezáleží.)

> [!navic] Neformální „stupeň“ · slajd 18
> Rychlá úvaha před výpočtem: čitatel $\sqrt[3]{n^2 + 4}$ má „stupeň“ $\frac{2}{3}$, jmenovatel $(\sqrt[3]{n} + 21)^5$ má „stupeň“ $\frac{5}{3}$, zlomek má „stupeň“ $\frac{2}{3} - \frac{5}{3} = -1$. Řada $\sum\frac{\sqrt[3]{n^2 + 4}}{(\sqrt[3]{n} + 21)^5}$ se tedy „chová jako“ $\sum\frac{1}{n}$ a **diverguje**. Do písemky to ale nestačí: pořádně se spočítá limita podílu s $\frac{1}{n}$ (vyjde $1$) a použije srovnávací test v limitním tvaru.

> [!definice] Definice · slajd 19
> Divergentní 1-řadě
> $$
> \sum_{n=1}^{+\infty}\frac{1}{n} = 1 + \frac{1}{2} + \frac{1}{3} + \dots
> $$
> se říká **harmonická řada**.

^def-harmonicka-rada

> [!lidsky] Lidsky
> Nejslavnější protipříklad: členy jdou k nule, a přesto součet roste nade všechny meze. Roste ale hrozně pomalu, zhruba jako $\ln k$: po milionu členů je součet jen asi $14{,}39$.

> [!example] Příklad
> $s_4 = 1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} = \frac{25}{12} \approx 2{,}08$. Z odhadu integrálním testem $\ln(k + 1) \le s_k \le 1 + \ln k$ dostaneš pro $k = 10^6$ meze $13{,}82 \le s_k \le 14{,}82$; skutečně $s_{10^6} \approx 14{,}39$.

> [!navic] Proč „harmonická“
> Pro $n \ge 2$ je každý člen **harmonickým průměrem** sousedů: $a_n = \frac{2a_{n-1}a_{n+1}}{a_{n-1} + a_{n+1}}$ (třeba $\frac{2 \cdot \frac{1}{2} \cdot \frac{1}{4}}{\frac{1}{2} + \frac{1}{4}} = \frac{1}{3}$). Název pochází z pythagorejské teorie hudebních intervalů: struny délek $1, \frac{1}{2}, \frac{1}{3}, \dots$ dávají alikvotní tóny.

> [!obrazek] Částečné součty tří p-řad
> ![[ma120-p-rady.png]]
> *Červeně $p = \frac{1}{2}$: součty rostou rychle (jako $2\sqrt{k}$) do nekonečna. Oranžově harmonická řada ($p = 1$): roste pomalu, ale nade všechny meze; tečkované oranžové křivky jsou meze $\ln(k + 1)$ a $1 + \ln k$ z integrálního testu. Modře $p = 2$: součty se rychle usadí pod modrou čárkovanou čarou $\frac{\pi^2}{6} \approx 1{,}645$.*

## §5 Intrinsické testy

> [!definice] Definice · handout 11A, slajd 3
> Test konvergence řady $\sum_{n=0}^{+\infty} a_n$ je **intrinsický**, jestliže o konvergenci rozhoduje **jen ze znalosti chování posloupnosti $a_n$**, bez porovnání s jinou řadou.

^def-intrinsicky-test

> [!lidsky] Lidsky
> Dosavadní testy (srovnávací, v limitním tvaru, integrální) potřebovaly „soupeře“: druhou řadu nebo funkci, se kterou se zadaná řada porovná, a toho soupeře musíš uhodnout. Intrinsický test se dívá jen na samotné členy, třeba na podíl dvou sousedních.

> [!example] Příklad
> Intrinsické jsou podílový test (§6, počítá $\lim\frac{a_{n+1}}{a_n}$) a odmocninový test (§7, počítá $\lim\sqrt[n]{a_n}$), právě tyto dva uvádí handout 11A na slajdu 3. Jen z $a_n$ pracuje i [[nutná podmínka konvergence řady|nutná podmínka konvergence]] (počítá $\lim a_n$), ta ale umí rozhodnout jen o divergenci, nikdy o konvergenci, a proto se mezi testy konvergence neřadí. Srovnávací test intrinsický **není**: k $\frac{3}{2^n + 1}$ musíš sám vymyslet majorantu $\frac{3}{2^n}$.

Oba dnešní intrinsické testy jsou „schované srovnání s [[geometrická řada|geometrickou řadou]]“ a dokazujeme jen jejich limitní varianty (slajd 3).

## §6 D'Alembertův podílový test

> [!veta] D'Alembertův podílový test · handout 11A, slajd 4
> Ať ==řada $\sum_{n=0}^{+\infty} a_n$ má kladné členy a existuje $\lim_{n \to +\infty}\frac{a_{n+1}}{a_n} = A$== (vlastní nebo nevlastní). Potom:
> 1. Je-li $A < 1$, **řada konverguje**.
> 2. Je-li $A > 1$ (včetně $A = +\infty$), **řada diverguje**.
> 3. Je-li $A = 1$, **podílovým testem nelze rozhodnout** (test je neprůkazný).
> > [!note]- Důkaz
> > (1) Zvol $q$ s $A < q < 1$. Protože $\lim\frac{a_{n+1}}{a_n} = A < q$, existuje $n_0$ takové, že $\frac{a_{n+1}}{a_n} \le q$ pro všechna $n \ge n_0$. Pro $n > n_0$ vynásob podíly „teleskopicky“:
> > $$
> > \frac{a_n}{a_{n_0}} = \frac{a_n}{a_{n-1}} \cdot \frac{a_{n-1}}{a_{n-2}} \cdots \frac{a_{n_0+1}}{a_{n_0}} \le q^{\,n - n_0},
> > $$
> > protože součin má $n - n_0$ činitelů a každý je nejvýš $q$. Tedy $a_n \le \frac{a_{n_0}}{q^{n_0}} \cdot q^n$ pro $n \ge n_0$. Vpravo je konstanta krát člen geometrické řady s kvocientem $0 < q < 1$, ta konverguje, a podle srovnávacího testu konverguje i $\sum a_n$.
> > (2) Pro $A > 1$ existuje $n_0$ s $\frac{a_{n+1}}{a_n} > 1$, tedy $a_{n+1} > a_n$ pro $n \ge n_0$. Členy od $n_0$ rostou a jsou kladné, takže $a_n \ge a_{n_0} > 0$ a $a_n \not\to 0$: řada diverguje podle nutné podmínky.
> > (3) Pro [[harmonická řada|harmonickou řadu]] $\sum\frac{1}{n}$ je $\frac{a_{n+1}}{a_n} = \frac{n}{n + 1} \to 1$ a řada diverguje; pro $\sum\frac{1}{n^2}$ je $\frac{a_{n+1}}{a_n} = \frac{n^2}{(n + 1)^2} \to 1$ a řada konverguje. Stejné $A = 1$ tedy připouští obojí.

^veta-podilovy-test

> [!lidsky] Lidsky
> Podíl $\frac{a_{n+1}}{a_n}$ říká, kolikrát je další člen menší než předchozí. Když se blíží číslu $A < 1$, chová se řada od jistého místa jako geometrická řada s kvocientem o kousek větším než $A$, a ta konverguje. Při $A > 1$ členy rostou a nemůžou jít k nule. Při $A = 1$ klesají členy „pomaleji než geometricky“ a o výsledku rozhodnou jemnější rozdíly, které podíl nevidí.

> [!example] Příklad · slajd 5
> $\sum_{n=0}^{+\infty}\frac{2^n}{n!}$ má kladné členy a
> $$
> \lim_{n \to +\infty}\frac{a_{n+1}}{a_n} = \lim_{n \to +\infty}\frac{2^{n+1}}{(n + 1)!} \cdot \frac{n!}{2^n} = \lim_{n \to +\infty}\frac{2}{n + 1} = 0 < 1,
> $$
> takže **řada konverguje** (její součet je $e^2 \approx 7{,}389$, to ale test neřekne). Faktoriál se zkrátí, protože $(n + 1)! = (n + 1) \cdot n!$.

> [!obrazek] Člen pod geometrickou majorantou
> ![[ma120-podilovy-test.png]]
> *Modré body jsou členy $a_n = \frac{2^n}{n!}$ (svislá osa je logaritmická, geometrická posloupnost je v ní přímka). Od $n_0 = 3$ je $\frac{a_{n+1}}{a_n} = \frac{2}{n + 1} \le \frac{1}{2} = q$, takže body leží pod oranžovou přímkou $a_3 \cdot (\frac{1}{2})^{n-3} = \frac{4}{3} \cdot (\frac{1}{2})^{n-3}$, tedy pod konvergentní geometrickou majorantou z důkazu.*

> [!example] Příklad, kdy podílový test nerozhodne · slajd 5
> $\sum_{n=0}^{+\infty}\frac{(n!)^2}{(2n)!} \cdot 4^n$ má kladné členy a
> $$
> \frac{a_{n+1}}{a_n} = \frac{((n + 1)!)^2 \, 4^{n+1}}{(2n + 2)!} \cdot \frac{(2n)!}{(n!)^2 \, 4^n} = \frac{4(n + 1)^2}{(2n + 1)(2n + 2)} = \frac{2(n + 1)}{2n + 1} \to 1,
> $$
> takže podílový test nerozhodne. Rozhodne ale přímo tvar podílu: $\frac{2(n + 1)}{2n + 1} > 1$ pro všechna $n$, členy tedy rostou, $a_n \ge a_0 = 1$ a **řada diverguje** podle nutné podmínky.

> [!pozor] $A = 1$ neznamená „konverguje“ ani „diverguje“
> Při limitě podílu rovné $1$ se musí použít jiný test (srovnání s p-řadou, nutná podmínka). Častá chyba je psát „$A = 1$, tedy řada diverguje“: $\sum\frac{1}{n^2}$ má $A = 1$ a konverguje.

## §7 Cauchyův odmocninový test

> [!veta] Cauchyův odmocninový test · handout 11A, slajd 6
> Ať ==řada $\sum_{n=0}^{+\infty} a_n$ má nezáporné členy a existuje $\lim_{n \to +\infty}\sqrt[n]{a_n} = C$== (vlastní nebo nevlastní). Potom:
> 1. Je-li $C < 1$, **řada konverguje**.
> 2. Je-li $C > 1$ (včetně $C = +\infty$), **řada diverguje**.
> 3. Je-li $C = 1$, **odmocninovým testem nelze rozhodnout**.
> > [!note]- Důkaz
> > (1) Zvol $q$ s $C < q < 1$. Existuje $n_0$ takové, že $\sqrt[n]{a_n} \le q$, tedy $a_n \le q^n$ pro $n \ge n_0$. Geometrická řada $\sum q^n$ konverguje a podle srovnávacího testu konverguje i $\sum a_n$.
> > (2) Pro $C > 1$ existuje $n_0$ s $\sqrt[n]{a_n} > 1$, tedy $a_n > 1$ pro $n \ge n_0$. Členy nejdou k nule a řada diverguje podle nutné podmínky.
> > (3) $\sqrt[n]{1/n} = \frac{1}{\sqrt[n]{n}} \to 1$ i $\sqrt[n]{1/n^2} = \frac{1}{(\sqrt[n]{n})^2} \to 1$ (protože $\sqrt[n]{n} \to 1$), ale $\sum\frac{1}{n}$ diverguje a $\sum\frac{1}{n^2}$ konverguje.

^veta-odmocninovy-test

> [!lidsky] Lidsky
> $\sqrt[n]{a_n}$ je „průměrný kvocient“: kdyby byla řada geometrická, $a_n = q^n$, vyšlo by přesně $q$. Test se ptá, jestli členy klesají aspoň jako nějaká geometrická posloupnost s kvocientem pod $1$. Hodí se tam, kde je celý člen umocněný na $n$: odmocnina mocninu přesně zruší.

> [!example] Příklad · slajd 7
> $\sum_{n=0}^{+\infty}\left(\frac{2n - 3}{7n - 4}\right)^n$ má kladné členy až od $n = 2$ (pro $n = 1$ je člen $-\frac{1}{3}$). Proto rozdělíme
> $$
> \sum_{n=0}^{+\infty}\left(\frac{2n - 3}{7n - 4}\right)^n = \sum_{n=0}^{1}\left(\frac{2n - 3}{7n - 4}\right)^n + \sum_{n=2}^{+\infty}\left(\frac{2n - 3}{7n - 4}\right)^n.
> $$
> Pro druhou řadu je $\lim\sqrt[n]{a_n} = \lim\frac{2n - 3}{7n - 4} = \frac{2}{7} < 1$, konverguje podle odmocninového testu. První součet je konečný ($1 - \frac{1}{3}$), takže **celá řada konverguje** (numericky $\approx 0{,}685$).

> [!navic] Který test kdy
> - Podíl polynomů nebo odmocnin z nich → **[[srovnávací test v limitním tvaru]]** s [[p-řada|p-řadou]] (exponent $p$ = rozdíl „stupňů“).
> - Faktoriály, součiny, $c^n$ krát polynom → **[[d'Alembertův podílový test|podílový test]]** (faktoriály se v podílu zkrátí).
> - Celý člen tvaru $(\dots)^n$ → **[[Cauchyův odmocninový test|odmocninový test]]**.
> - Nejdřív vždy zkontroluj **nutnou podmínku**: když $a_n \not\to 0$, je hotovo.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž část $0 < L < +\infty$ srovnávacího testu v limitním tvaru.
> Z definice limity s $\varepsilon = \frac{L}{2}$: od jistého $n_0$ je $\frac{L}{2}b_n < a_n < \frac{3L}{2}b_n$. Pak **$\sum a_n$ je majoranta $\sum\frac{L}{2}b_n$** a **$\sum\frac{3L}{2}b_n$ je majoranta $\sum a_n$**; konstanta ani konečně mnoho členů konvergenci nezmění.

> [!karta|02]- Proč při $\lim\frac{a_n}{b_n} = 0$ plyne z divergence $\sum b_n$ nic o $\sum a_n$?
> $L = 0$ dává jen $a_n < b_n$ od jistého $n_0$, tedy **$\sum b_n$ je majoranta**: rozhoduje jen její konvergence. Protipříklad: $a_n = \frac{1}{n^2}$, $b_n = \frac{1}{n}$, $L = 0$, **$\sum b_n$ diverguje, $\sum a_n$ konverguje**.

> [!karta|03]- Jak se případ $\lim\frac{a_n}{b_n} = +\infty$ převede na případ $L = 0$?
> **Prohozením rolí**: $\lim\frac{b_n}{a_n} = 0$ (pro $a_n > 0$ od jistého místa), tedy $b_n < a_n$ od $n_0$ a **$\sum a_n$ je majoranta $\sum b_n$**: z konvergence $\sum a_n$ plyne konvergence $\sum b_n$.

> [!karta|04]- Jak rozhodneš o konvergenci řady, jejíž člen je podíl polynomů v $n$?
> Rozdíl stupňů $d = \deg(\text{jmenovatel}) - \deg(\text{čitatel})$; **srovnávací test v limitním tvaru s $b_n = \frac{1}{n^d}$** (limita podílu je podíl vedoucích koeficientů, kladné číslo). Řada **konverguje, právě když $d > 1$** (věta o p-řadách).

> [!karta|05]- Vysvětli myšlenku důkazu integrálního testu.
> $F$ primitivní k $f$: **teleskopická řada $\sum(F(n + 1) - F(n))$ má $s_k = \int_1^{k+1} f$**. Z monotonie $f(n + 1) \le \int_n^{n+1} f \le f(n)$, pak **srovnávací test** oběma směry.

> [!karta|06]- Proč integrální test potřebuje, aby $f$ byla nerostoucí? Uveď protipříklad.
> Jen díky monotonii je $f(n + 1) \le \int_n^{n+1} f \le f(n)$. Protipříklad: $f(t) = \sin^2(\pi t) + \frac{1}{t^2}$ je kladná a spojitá, **$\sum f(n) = \sum\frac{1}{n^2}$ konverguje, ale $\int_1^{+\infty} f = +\infty$**.

> [!karta|07]- Dokaž větu o testovacích p-řadách.
> $p \le 0$: $\frac{1}{n^p} \ge 1$, **nutná podmínka** neplatí. $p > 0$: **integrální test** s $\frac{1}{t^p}$; $\int_1^{+\infty} t^{-p}\,\mathrm{d}t = \lim\frac{x^{1-p} - 1}{1 - p}$ je $\frac{1}{p - 1}$ pro $p > 1$ a $+\infty$ pro $p < 1$; pro $p = 1$ je $\lim\ln x = +\infty$.

> [!karta|08]- Co ukazuje harmonická řada o nutné podmínce konvergence a jak rychle rostou její částečné součty?
> **$\frac{1}{n} \to 0$, a řada přesto diverguje**: nutná podmínka není postačující. Součty rostou jako logaritmus, **$\ln(k + 1) \le s_k \le 1 + \ln k$** (integrální test); $s_{10^6} \approx 14{,}39$.

> [!karta|09]- Dokaž d'Alembertův podílový test pro $A < 1$.
> Zvol $A < q < 1$; od $n_0$ je $\frac{a_{n+1}}{a_n} \le q$. **Teleskopický součin** podílů dá $a_n \le a_{n_0}q^{n-n_0} = \frac{a_{n_0}}{q^{n_0}}q^n$: **konvergentní geometrická majoranta**.

> [!karta|10]- Proč podílový test při $A > 1$ dává divergenci?
> Od jistého $n_0$ je $\frac{a_{n+1}}{a_n} > 1$, tedy **členy rostou**: $a_n \ge a_{n_0} > 0$. Nejdou k nule, řada diverguje podle **nutné podmínky**.

> [!karta|11]- Proč jsou podílový i odmocninový test při $A = 1$, resp. $C = 1$ neprůkazné?
> Pro $\sum\frac{1}{n}$ (diverguje) i $\sum\frac{1}{n^2}$ (konverguje) vychází **$\frac{a_{n+1}}{a_n} \to 1$ i $\sqrt[n]{a_n} \to 1$**. Stejná hodnota limity tedy připouští **obojí**.

> [!karta|12]- Dokaž Cauchyův odmocninový test pro $C < 1$ a $C > 1$.
> $C < q < 1$: od $n_0$ je $\sqrt[n]{a_n} \le q$, tedy **$a_n \le q^n$**, geometrická majoranta. $C > 1$: od $n_0$ je $\sqrt[n]{a_n} > 1$, tedy **$a_n > 1$** a členy nejdou k nule.

> [!karta|13]- Kdy použiješ podílový, kdy odmocninový a kdy limitní srovnávací test?
> **Faktoriály a $c^n$** → podílový (zkrácení). **Celý člen na $n$-tou** → odmocninový. **Podíl polynomů a odmocnin** → limitní srovnání s **p-řadou**. Předtím vždy nutná podmínka.

> [!karta|14]- Které z testů srovnávací, v limitním tvaru, integrální, podílový a odmocninový jsou intrinsické?
> **Podílový a odmocninový** (rozhodují jen z $a_n$). Srovnávací, v limitním tvaru a integrální **potřebují druhou řadu nebo funkci**, kterou musíš sám najít. (Nutná podmínka také počítá jen s $a_n$, ale umí rozhodnout jen o divergenci, takže ji mezi intrinsické testy konvergence neřadíme.)

> [!karta|22]- Proč integrální test potřebuje nerostoucí $f$? Uveď protipříklad pro kladnou spojitou funkci.
> Monotonie zajišťuje, že $f(n)$ odhaduje $f$ na celém intervalu $[n; n + 1]$ (shora i zdola sousedními hodnotami). Bez ní: **$f(t) = \sin^2(\pi t) + \frac{1}{t^2}$** je kladná a spojitá, $\sum f(n) = \sum \frac{1}{n^2}$ **konverguje**, ale $\int_1^{+\infty} f = +\infty$, protože $\sin^2(\pi t)$ má na každém intervalu délky 1 integrál $\frac{1}{2}$. Hodnoty v celých číslech o integrálu nic neřeknou.

> [!karta|23]- Dokažte nebo vyvraťte: je-li $a_n > 0$ a $\frac{a_{n+1}}{a_n} < 1$ pro všechna $n$, pak $\sum a_n$ konverguje.
> **Tvrzení neplatí.** Protipříklad $a_n = \frac{1}{n + 1}$, $n \ge 0$ (harmonická řada $\sum_{n=1}^{+\infty}\frac{1}{n}$): $a_n > 0$ a $\frac{a_{n+1}}{a_n} = \frac{n + 1}{n + 2} < 1$ pro všechna $n$, ale řada **diverguje** (p-řada s $p = 1$). Podílový test potřebuje **limitu** podílu $A < 1$; tady $\frac{n + 1}{n + 2} \to 1$, podíly jsou menší než $1$, ale ne „menší než nějaké $q < 1$“.

### Příklady na procvičení

> [!priklad|15]- Ukaž, že $\sum_{n=1}^{+\infty}\frac{1}{\sqrt{n}}$ diverguje, pomocí teleskopické řady $\sum\frac{1}{\sqrt{n + 1} + \sqrt{n}}$.
> $\frac{1}{\sqrt{n + 1} + \sqrt{n}} \le \frac{1}{2\sqrt{n}}$ a teleskopická řada diverguje ($s_k = \sqrt{k + 1} - 1$), takže je to divergentní minoranta: $\sum\frac{1}{2\sqrt{n}}$ diverguje, a tedy **$\sum\frac{1}{\sqrt{n}} = 2\sum\frac{1}{2\sqrt{n}}$ diverguje**. (Rychleji: p-řada s $p = \frac{1}{2} \le 1$.)

> [!priklad|16]- Rozhodni, zda konverguje $\sum_{n=1}^{+\infty}\frac{3n + 1}{n^3 + 2n + 5}$.
> Rozdíl stupňů $3 - 1 = 2$, srovnáme s $\frac{1}{n^2}$: $\lim\frac{3n^3 + n^2}{n^3 + 2n + 5} = 3 \in (0; +\infty)$ a 2-řada konverguje. **Konverguje** (srovnávací test v limitním tvaru).

> [!priklad|17]- Rozhodni, zda konverguje $\sum_{n=2}^{+\infty}\frac{1}{n\ln n}$.
> $f(t) = \frac{1}{t\ln t}$ je na $[2; +\infty)$ kladná, spojitá a klesající; substitucí $z = \ln t$ je $\int_2^x\frac{\mathrm{d}t}{t\ln t} = \ln(\ln x) - \ln(\ln 2) \to +\infty$. Podle integrálního testu **diverguje**.

> [!priklad|18]- Rozhodni, zda konverguje $\sum_{n=1}^{+\infty}\frac{\sqrt[3]{n^2 + 4}}{(\sqrt[3]{n} + 21)^5}$.
> „Stupeň“ $\frac{2}{3} - \frac{5}{3} = -1$, srovnáme s $\frac{1}{n}$: $\lim\frac{n\sqrt[3]{n^2 + 4}}{(\sqrt[3]{n} + 21)^5} = \lim\frac{\sqrt[3]{1 + 4/n^2}}{(1 + 21/\sqrt[3]{n})^5} = 1$. Harmonická řada diverguje, takže **zadaná řada diverguje**.

> [!priklad|19]- Rozhodni, zda konverguje $\sum_{n=1}^{+\infty}\frac{n!}{n^n}$.
> Podílový test: $\frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \left(\frac{n}{n + 1}\right)^n = \frac{1}{(1 + \frac{1}{n})^n} \to \frac{1}{e} < 1$. **Konverguje** (numericky $\approx 1{,}880$).

> [!priklad|20]- Ukaž, že podílový test o $\sum_{n=0}^{+\infty}\frac{(n!)^2}{(2n)!}4^n$ nerozhodne, a rozhodni jinak.
> $\frac{a_{n+1}}{a_n} = \frac{4(n + 1)^2}{(2n + 1)(2n + 2)} = \frac{2(n + 1)}{2n + 1} \to 1$: neprůkazné. Podíl je ale vždy $> 1$, členy rostou, $a_n \ge a_0 = 1$, takže $a_n \not\to 0$ a řada **diverguje** (nutná podmínka).

> [!priklad|21]- Rozhodni, zda konverguje $\sum_{n=0}^{+\infty}\left(\frac{n}{2n + 1}\right)^n$.
> Odmocninový test: $\sqrt[n]{a_n} = \frac{n}{2n + 1} \to \frac{1}{2} < 1$. **Konverguje** (numericky $\approx 1{,}650$).

---
← [[MA1 19 – Nekonečné řady, nutná podmínka a srovnávací test|2. 12. 2026 Nekonečné řady, nutná podmínka a srovnávací test]] · [[MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady|9. 12. 2026 Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady]] →

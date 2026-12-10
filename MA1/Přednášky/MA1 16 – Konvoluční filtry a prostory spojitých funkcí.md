---
predmet: MA1
prednaska: 16
datum: 2026-11-19
zdroj: "handout 9A, handout 9B (slajdy 1–18)"
tags: [prednaska, MA1]
---

# MA1 16 – Konvoluční filtry a prostory spojitých funkcí

*Přednáška 16 · čtvrtek 19. 11. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 9A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout09a.pdf) · [handout 9B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout09b.pdf)

Témata: `vyhlazení signálu` `konvoluce` `f ⋆ g = g ⋆ f` `box, tent, B-spline, Gauss` `problém aproximace` `Cᵏ([a; b]) a C∞([a; b])` `Cᵏ ⊆ Cᵐ pro k ≥ m` `nekonečná dimenze` `norma` `sup-norma ‖f‖∞` `vzdálenost ‖f − g‖∞`

Minule jsme integrálem počítali průměr funkce. První část ho používá na „vyhlazení“ signálu: každou hodnotu nahradíme průměrem z okolí, a ukáže se, že je to speciální případ konvoluce. Druhá část dělá velký krok: spojitou funkci přestaneme brát jako předpis a začneme ji brát jako **jeden bod** v lineárním prostoru $C([a; b])$. Abychom mohli říct, že jedna funkce dobře aproximuje druhou, potřebujeme v tom prostoru měřit vzdálenost, a k tomu slouží norma, nejdřív sup-norma.

## §0 Přehled na jedné stránce

| pojem / věta | co říká | příklad |
| --- | --- | --- |
| vyhlazení signálu | $f(x)$ nahradíme průměrem $f$ na $[x - 0{,}5; x + 0{,}5]$ | box výšky $1$ se vyhladí na tent $1 - \lvert x \rvert$ |
| konvoluce | $(f \star g)(x) = \int_{-\infty}^{+\infty} f(t)\,g(x - t)\,\mathrm{d}t$ | $(\mathrm{box}_1 \star x^2)(x) = x^2 + \frac{1}{3}$ |
| vlastnosti konvoluce | $f \star g = g \star f$, $h \star (g \star f) = (h \star g) \star f$ | substituce $s = x - t$ |
| box, tent, B-spline, Gauss | filtry, kterými se vyhlazuje; $\mathrm{tent} = \mathrm{box}_{1/2} \star \mathrm{box}_{1/2}$ | $\mathrm{box}_r \star f$ = průměr na $[x - r; x + r]$ |
| problém aproximace | jak vyčíslit, že $p$ „dobře“ nahrazuje $f$ na celém intervalu | $T_3(\sin, 0)$ má na $[-\pi; \pi]$ chybu až $2{,}026$ |
| $C^k([a; b])$, $C^\infty([a; b])$ | lineární prostory funkcí se spojitými derivacemi do řádu $k$ (všech řádů) | $\lvert x \rvert \in C([-1; 1])$, $\lvert x \rvert \notin C^1([-1; 1])$ |
| věta o vnoření | $k \geq m$ ⇒ $C^k([a; b])$ je podprostor $C^m([a; b])$ | $C^\infty \subseteq \dots \subseteq C^2 \subseteq C^1 \subseteq C$ |
| nekonečná dimenze | žádný $C^k([a; b])$ ani $C^\infty([a; b])$ nemá konečnou dimenzi | $(1, x, x^2, \dots)$ jsou LN |
| norma | $\lVert \vec{x} \rVert \geq 0$ (a $= 0$ jen pro $\vec{0}$), $\lVert r\vec{x} \rVert = \lvert r \rvert\,\lVert \vec{x} \rVert$, trojúhelníková nerovnost | $\lvert x \rvert$ na $\mathbb{R}$ |
| sup-norma | $\lVert f \rVert_\infty = \max_{t \in [a; b]} \lvert f(t) \rvert$ | $\lVert t - t^2 \rVert_\infty = \frac{1}{4}$ na $[0; 1]$ |
| vzdálenost | $\lVert f - g \rVert_\infty$ = největší svislá mezera mezi grafy | $\lVert f - g \rVert_\infty < \varepsilon$: $g$ leží v pásu $\pm\varepsilon$ kolem $f$ |

## §1 Digitalizace a vyhlazení signálu (handout 9A)

Signál (zvuk, obraz) se při digitalizaci **vzorkuje**: uloží se jen hodnoty v konečně mnoha bodech, a při rekonstrukci se mezi nimi dopočítávají. Málo vzorků dá „zubatou“ rekonstrukci, nevhodná rekonstrukce může vyrobit **alias**, falešný průběh, který v původním signálu nebyl (slajdy 3–4). Proti tomu se signál před vzorkováním **vyhlazuje**. Plnou odpověď (vzorkovací frekvence, volba filtrů) dává až analýza funkcí více proměnných; tady jde o to, jak vyhlazení souvisí s integrálem.

> [!definice] Definice · handout 9A, slajd 5
> **Vyhlazení** funkce $f$ (s oknem délky $1$) je funkce, která každou hodnotu $f(x)$ nahradí [[průměr funkce|průměrem]] $f$ na intervalu $[x - 0{,}5; x + 0{,}5]$:
> $$
> \text{„vyhlazená“ } f(x) = \operatorname*{avg}_{s \in [x - 0{,}5;\, x + 0{,}5]} f(s) = \int_{x - 0{,}5}^{x + 0{,}5} f(s)\,\mathrm{d}s.
> $$
> (Okno má délku $1$, takže se integrálem nedělí.)

^def-vyhlazeni

> [!lidsky] Lidsky
> Klouzavý průměr: posouváš po ose okénko šířky $1$ a do bodu $x$ zapíšeš průměr toho, co je v okénku vidět. Ostré skoky se rozmažou do svahů, drobné výkyvy se zprůměrují.

> [!example] Příklad
> $f = 1$ na $[-0{,}5; 0{,}5)$, jinde $0$ (krabička). Pro $x = 0{,}3$ je okno $[-0{,}2; 0{,}8]$ a $f = 1$ na jeho části $[-0{,}2; 0{,}5)$ délky $0{,}7$, takže vyhlazená hodnota je $0{,}7$. Obecně (z polohy okna vůči krabičce):
> $$
> \text{„vyhlazená“ } f(x) = \begin{cases} 0, & \lvert x \rvert \geq 1,\\ 1 - \lvert x \rvert, & \lvert x \rvert < 1.\end{cases}
> $$
> Z krabičky se stane stříška (tent).

> [!obrazek] Vyhlazení krabičky
> ![[ma116-box-tent.png]]
> *Vlevo modrá krabička $f$, oranžově okno kolem $x = 0{,}3$, zeleně část okna, kde $f = 1$; její délka $0{,}7$ je vyhlazená hodnota. Vpravo oranžový výsledek pro všechna $x$, stříška $1 - \lvert x \rvert$, zelený bod je hodnota v $x = 0{,}3$, modře tečkovaně původní krabička.*

Zajímavé pozorování (slajd 6): stejný výsledek dává integrál
$$
\int_{-0{,}5}^{0{,}5} f(x - t)\,\mathrm{d}t = \int_{-\infty}^{+\infty} f(t) \cdot f(x - t)\,\mathrm{d}t,
$$
protože $f(t)$ je $1$ přesně pro $t \in [-0{,}5; 0{,}5)$ a jinde vynuluje integrand. To není náhoda: $f(t)$ tu hraje roli **filtru**, kterým se vyhlazuje, a celý výraz je [[konvoluce]].

> [!navic] Odkud ta rovnost
> Substituce $s = x - t$ ($\mathrm{d}s = -\mathrm{d}t$, meze $t = -0{,}5 \mapsto s = x + 0{,}5$, $t = 0{,}5 \mapsto s = x - 0{,}5$) převede $\int_{-0{,}5}^{0{,}5} f(x - t)\,\mathrm{d}t$ na $\int_{x - 0{,}5}^{x + 0{,}5} f(s)\,\mathrm{d}s$, tedy na průměr z definice.

## §2 Konvoluce

> [!definice] Definice (konvoluce) · handout 9A, slajd 7
> Ať $f$ a $g$ jsou funkce, pro které existuje $\int_{-\infty}^{+\infty} f(t) \cdot g(x - t)\,\mathrm{d}t$. Toto reálné číslo značíme $(f \star g)(x)$ a říkáme mu **hodnota konvoluce $f$ a $g$ v bodě $x$**:
> $$
> (f \star g)(x) = \int_{-\infty}^{+\infty} f(t) \cdot g(x - t)\,\mathrm{d}t.
> $$
> Je-li $(f \star g)(x)$ definováno pro všechna $x \in \mathbb{R}$, říkáme funkci $x \mapsto (f \star g)(x)$ **konvoluce** funkcí $f$ a $g$ a značíme ji $f \star g$.

^def-konvoluce

> [!lidsky] Lidsky
> Do bodu $x$ zapíšeš vážený průměr hodnot $g$ kolem $x$, kde váhy dává $f$: hodnota $g(x - t)$ dostane váhu $f(t)$. Filtr $f$ je „razítko“ vah, které se posouvá po signálu $g$. Integrál je [[nevlastní integrál]], ale u filtrů nulových mimo omezený interval se z něj stane obyčejný [[určitý integrál]].

> [!example] Příklad
> $\mathrm{box}_1 = \frac{1}{2}$ na $[-1; 1)$, jinde $0$, a $g(x) = x^2$:
> $$
> (\mathrm{box}_1 \star g)(x) = \frac{1}{2}\int_{-1}^{1} (x - t)^2\,\mathrm{d}t = \frac{1}{2}\int_{x - 1}^{x + 1} s^2\,\mathrm{d}s = \frac{(x + 1)^3 - (x - 1)^3}{6} = x^2 + \frac{1}{3}.
> $$
> Vyhlazená parabola leží o $\frac{1}{3}$ výš: průměr konvexní funkce přes okno je větší než hodnota uprostřed. Nepříklad: pro $f = g = 1$ na celém $\mathbb{R}$ integrál $\int_{-\infty}^{+\infty} 1\,\mathrm{d}t$ neexistuje, konvoluce není definovaná.

> [!veta] Pozorování (vlastnosti konvoluce) · handout 9A, slajd 7
> Pro funkce, pro které jsou konvoluce definované, platí
> $$
> f \star g = g \star f, \qquad h \star (g \star f) = (h \star g) \star f.
> $$
> > [!note]- Důkaz komutativity
> > Substituce $s = x - t$: $t = x - s$, $\mathrm{d}t = -\mathrm{d}s$ a meze $-\infty$, $+\infty$ se prohodí, takže
> > $$
> > (f \star g)(x) = \int_{-\infty}^{+\infty} f(t)\,g(x - t)\,\mathrm{d}t = \int_{-\infty}^{+\infty} f(x - s)\,g(s)\,\mathrm{d}s = (g \star f)(x).
> > $$
> > Asociativita vyžaduje prohodit pořadí integrace ve dvojném integrálu (MA2), důkaz se zde neuvádí.

^veta-vlastnosti-konvoluce

> [!lidsky] Lidsky
> Je jedno, co nazveš filtrem a co signálem, a vyhlazovat postupně dvěma filtry je totéž jako jednou jejich konvolucí. Proto jde stavět filtry „skládáním“ jednodušších (tent, B-spline v §3).
>
> *Příklad:* $(\mathrm{box}_1 \star x^2)(x) = x^2 + \frac{1}{3}$ a stejně tak $(x^2 \star \mathrm{box}_1)(x) = \int_{-\infty}^{+\infty} t^2\,\mathrm{box}_1(x - t)\,\mathrm{d}t = \frac{1}{2}\int_{x - 1}^{x + 1} t^2\,\mathrm{d}t = x^2 + \frac{1}{3}$.

Vyhlazení z §1 je tedy konvoluce [[box filtr|krabičky]] se signálem (slajd 8): pro $f = 1$ na $[-0{,}5; 0{,}5)$ je
$$
(f \star g)(x) = \int_{-0{,}5}^{0{,}5} g(x - t)\,\mathrm{d}t = \int_{x - 0{,}5}^{x + 0{,}5} g(s)\,\mathrm{d}s = \operatorname*{avg}_{s \in [x - 0{,}5;\, x + 0{,}5]} g(s).
$$

> [!pozor] U zkoušky
> Z tématu konvolučních filtrů se u zkoušky může objevit **jen výpočet konvoluce dvou funkcí** (handout 9A, poznámka na slajdu 2). Postup: zjisti, kde je filtr nenulový, tím se nevlastní integrál zúží na konečný; pak rozděl $x$ na případy podle toho, jak se posunuté okno překrývá se signálem (jako u krabičky v §1).

> [!navic] Proč filtr „průměruje“
> Všechny filtry v §3 jsou nezáporné a mají $\int_{-\infty}^{+\infty} f = 1$. Pak je $(f \star g)(x)$ vážený průměr hodnot $g$ a konstantní signál zůstane beze změny: $(f \star c)(x) = c\int f = c$.

## §3 Zoologická zahrada filtrů

> [!definice] Definice (box filtr) · handout 9A, slajd 9
> Pro pevné $r > 0$ je **box filtr**
> $$
> \mathrm{box}_r(x) = \begin{cases} \frac{1}{2r}, & x \in [-r; r),\\ 0, & x \notin [-r; r),\end{cases}
> \qquad
> (\mathrm{box}_r \star f)(x) = \frac{1}{2r}\int_{x - r}^{x + r} f(s)\,\mathrm{d}s = \operatorname*{avg}_{s \in [x - r;\, x + r]} f(s).
> $$

^def-box-filtr

> [!lidsky] Lidsky
> Obdélník s plochou $1$: čím širší okno ($r$), tím nižší. Konvoluce s ním je klouzavý průměr s oknem šířky $2r$; větší $r$ vyhlazuje víc.

> [!example] Příklad
> $\mathrm{box}_{1/2}$ je krabička výšky $1$ na $[-0{,}5; 0{,}5)$ z §1. $\mathrm{box}_2$ má výšku $\frac{1}{4}$ na $[-2; 2)$ a $(\mathrm{box}_2 \star x)(x) = \frac{1}{4}\int_{x - 2}^{x + 2} s\,\mathrm{d}s = x$: lineární signál vyhlazení nezmění.

> [!definice] Definice (tent filtr) · handout 9A, slajd 10
> $$
> \mathrm{tent}(x) = \begin{cases} 1 - \lvert x \rvert, & x \in (-1; 1),\\ 0, & x \notin (-1; 1).\end{cases}
> $$

^def-tent-filtr

> [!lidsky] Lidsky
> Trojúhelníková „stříška“ nad $(-1; 1)$ s vrcholem výšky $1$ v nule a plochou $1$. Při vyhlazení dostane bod $x$ největší váhu a vzdálenější body lineárně menší.

> [!example] Příklad
> - Hodnoty: $\mathrm{tent}(0{,}25) = 0{,}75$, $\mathrm{tent}(-0{,}8) = 0{,}2$, $\mathrm{tent}(1{,}5) = 0$.
> - Vyhlazení paraboly $f(s) = s^2$: $(\mathrm{tent} \star f)(x) = \int_{-1}^{1}(1 - \lvert t \rvert)(x - t)^2\,\mathrm{d}t = x^2 + \int_{-1}^{1}(1 - \lvert t \rvert)\,t^2\,\mathrm{d}t = x^2 + \frac{1}{6}$ (lichý člen $-2xt$ vypadne). Stříška parabolu jen zvedne o $\frac{1}{6}$, třeba v $x = 1$ dá $\frac{7}{6}$ místo $1$.
> - Nepříklad: $1 - x^2$ na $(-1; 1)$ má také vrchol $1$ a nulu v $\pm 1$, ale plochu $\frac{4}{3} \neq 1$ a není to tent.

> [!veta] Tvrzení (tent jako konvoluce) · handout 9A, slajd 10
> $\mathrm{tent} = \mathrm{box}_{1/2} \star \mathrm{box}_{1/2}$, a proto
> $$
> (\mathrm{tent} \star f)(x) = \big(\mathrm{box}_{1/2} \star (\mathrm{box}_{1/2} \star f)\big)(x) = \operatorname*{avg}_{s \in [x - 0{,}5;\, x + 0{,}5]} (\mathrm{box}_{1/2} \star f)(s).
> $$
> > [!note]- Důkaz
> > $(\mathrm{box}_{1/2} \star \mathrm{box}_{1/2})(x) = \int_{-0{,}5}^{0{,}5} \mathrm{box}_{1/2}(x - t)\,\mathrm{d}t$ je délka té části $[-0{,}5; 0{,}5)$, kde $x - t \in [-0{,}5; 0{,}5)$, tj. $t \in (x - 0{,}5; x + 0{,}5]$. Dva intervaly délky $1$ posunuté o $\lvert x \rvert$ se překrývají v délce $1 - \lvert x \rvert$ pro $\lvert x \rvert < 1$ a vůbec pro $\lvert x \rvert \geq 1$. To je přesně výpočet z §1. Druhá rovnost plyne z [[vlastnosti konvoluce|asociativity konvoluce]].

^veta-tent-box

> [!lidsky] Lidsky
> Stříška: bod $x$ má váhu $1$, sousedé čím dál menší, ve vzdálenosti $1$ už nulovou. Vyhladit stříškou je totéž jako vyhladit krabičkou dvakrát, tedy udělat **průměr průměrů**.

> [!example] Příklad
> $\mathrm{tent}(0{,}3) = 0{,}7$, $\mathrm{tent}(-0{,}5) = 0{,}5$, $\mathrm{tent}(1) = 0$; plocha pod stříškou je $\frac{1}{2} \cdot 2 \cdot 1 = 1$, jak má filtr mít.

> [!definice] Definice (kubický B-spline filtr) · handout 9A, slajd 11
> $\mathrm{Bspline} = \underbrace{\mathrm{box}_{1/2} \star \mathrm{box}_{1/2}}_{\mathrm{tent}} \star \underbrace{\mathrm{box}_{1/2} \star \mathrm{box}_{1/2}}_{\mathrm{tent}}$, tj.
> $$
> \mathrm{Bspline}(x) = \begin{cases} \frac{1}{6}\left(-3(1 - \lvert x \rvert)^3 + 3(1 - \lvert x \rvert)^2 + 3(1 - \lvert x \rvert) + 1\right), & \lvert x \rvert \leq 1,\\ \frac{1}{6}(2 - \lvert x \rvert)^3, & 1 \leq \lvert x \rvert \leq 2,\\ 0, & \text{jindy.}\end{cases}
> $$

^def-b-spline

> [!lidsky] Lidsky
> Čtyřikrát po sobě klouzavý průměr krabičkou. Výsledek je hladký „zvon“ na $[-2; 2]$, složený z kubických kousků; vyhlazuje jemněji než stříška, protože nemá ostrý vrchol.

> [!example] Příklad
> $\mathrm{Bspline}(0) = \frac{1}{6}(-3 + 3 + 3 + 1) = \frac{2}{3}$, $\mathrm{Bspline}(1) = \frac{1}{6}$ (z obou větví vzorce stejně), $\mathrm{Bspline}(2) = 0$. Odvodit vzorec z $\mathrm{tent} \star \mathrm{tent}$ je užitečné cvičení z integrování.

> [!definice] Definice (Gaussův filtr) · handout 9A, slajd 12
> Pro pevné $\sigma > 0$ je **Gaussův filtr**
> $$
> \mathrm{gauss}_\sigma(x) = \frac{1}{\sigma\sqrt{2\pi}} \cdot e^{-\frac{x^2}{2\sigma^2}}.
> $$

^def-gauss-filtr

> [!lidsky] Lidsky
> Hustota normálního rozdělení: váhy klesají se vzdáleností plynule a nikde nejsou úplně nulové. $\sigma$ určuje šířku zvonu, tedy jak silně se vyhlazuje.

> [!example] Příklad
> Pro $\sigma = 0{,}5$ je $\mathrm{gauss}_{0{,}5}(0) = \frac{2}{\sqrt{2\pi}} \approx 0{,}798$ a $\mathrm{gauss}_{0{,}5}(1) = 0{,}798 \cdot e^{-2} \approx 0{,}108$. Na rozdíl od boxu, stříšky a B-spline je kladný na celém $\mathbb{R}$, takže konvoluce s ním je opravdu nevlastní integrál.

> [!obrazek] Zoologická zahrada filtrů
> ![[ma116-filtry.png]]
> *Modře $\mathrm{box}_{1/2}$, oranžově tent $= \mathrm{box}_{1/2} \star \mathrm{box}_{1/2}$, zeleně kubický B-spline $= \mathrm{tent} \star \mathrm{tent}$, červeně Gaussův filtr se $\sigma = 0{,}5$. Každý má plochu $1$; s každou další konvolucí je tvar hladší.*

## §4 Problém aproximace (handout 9B)

[[Taylorův polynom]] dává aproximaci jen **u jednoho bodu**. $T_3(\sin, 0)(x) = x - \frac{x^3}{6}$ je kolem nuly výborný, ale na konci $[-\pi; \pi]$ je chyba $\lvert \sin \pi - T_3(\pi) \rvert = \frac{\pi^3}{6} - \pi \approx 2{,}026$ (slajd 4). Prakticky používaná aproximace $p(x) = 0{,}8542x - 0{,}0934x^3$ je stejného typu (kubický polynom), ale na celém $[-\pi; \pi]$ se od $\sin$ liší jen asi o $0{,}21$, nejvíc na krajích (přesně $\approx 0{,}212$ v $\pm\pi$; slajd 5). Jak takovou najít, je téma příští přednášky; dnes je cílem umět **vyčíslit**, jak dobrá aproximace je.

> [!obrazek] Taylor vs. aproximace na celém intervalu
> ![[ma116-taylor.png]]
> *Modře $\sin x$, červeně $T_3(\sin, 0)$ s chybou $\approx 2{,}026$ na krajích, zeleně čárkovaně $p(x)$, která se drží blízko $\sin$ po celé délce $[-\pi; \pi]$.*

Co je „lepší“ aproximace, není samozřejmé (slajdy 6–7). Dva možné požadavky:

1. **Všechny** hodnoty aproximace jsou téměř shodné s hodnotami funkce. Hodí se pro *safety critical* úlohy: dráha dronu se od plánu nesmí nikde moc odchýlit, jinak narazí do zdi.
2. Hodnoty jsou téměř shodné **až na opravdu malé kousky** intervalu. Hodí se pro signály: krátké prasknutí v mikrofonu nemá znamenat, že nahrávka je úplně jiná; jde o celkovou energii.

> [!obrazek] Která aproximace konstanty je lepší?
> ![[ma116-spicka.png]]
> *Modře konstanta $f = 1$. Vlevo oranžová $g_1$ se liší všude, ale nejvýš o $0{,}12$. Vpravo oranžová $g_2$ je všude přesná kromě úzké špičky hloubky $0{,}9$. Podle požadavku 1 je lepší $g_1$, podle požadavku 2 $g_2$.*

Navíc mohou být požadavky i na derivace: dron se nemá „třást“, takže nesmí kmitat rychlost (1. derivace) ani zrychlení (2. derivace). Ze všeho plyne, že spojitou funkci je třeba brát jako **jeden nedělitelný objekt**, bod v [[prostor Cᵏ|prostoru funkcí]], a mezi takovými body měřit [[vzdálenost dvou funkcí|vzdálenost]] (slajd 8).

## §5 Prostory $C^k([a; b])$ a $C^\infty([a; b])$

Mají-li $f$ a $g$ na $[a; b]$ spojité derivace až do řádu $k \geq 0$, má je i $r \cdot f + s \cdot g$, protože $(rf + sg)^{(j)} = r f^{(j)} + s g^{(j)}$ a součet spojitých funkcí je spojitý (slajd 9).

> [!definice] Definice (třída $C^k$, hladkost) · handout 9B, slajd 9
> Má-li $f$ na $[a; b]$ spojité derivace až do řádu $k$ (v krajních bodech jednostranné), říkáme, že $f$ je **třídy $C^k$** na $[a; b]$ (také **hladká řádu $k$**). Má-li $f$ na $[a; b]$ spojité derivace všech řádů, je **třídy $C^\infty$** (**nekonečně hladká**). Hladká řádu $0$ znamená [[spojitost na intervalu|spojitá]]; místo $C^0$ píšeme $C$.

^def-trida-ck

> [!lidsky] Lidsky
> $k$ říká, kolikrát smíš funkci zderivovat a pořád dostaneš spojitou funkci. Zlom v grafu (jako u $\lvert x \rvert$) shodí hladkost na $0$, skok v derivaci na $1$ atd. Polynomy, $\sin$, $e^x$ jdou derivovat donekonečna.

> [!example] Příklad
> Na $[-1; 1]$: $\lvert x \rvert$ je třídy $C^0$, ale ne $C^1$ (v nule derivace neexistuje). $x\lvert x \rvert$ má derivaci $2\lvert x \rvert$, spojitou, takže je třídy $C^1$, ale ne $C^2$. $x^5 - 3x$ i $\sin x$ jsou třídy $C^\infty$.

> [!definice] Definice (prostory $C^k([a; b])$ a $C^\infty([a; b])$) · handout 9B, slajd 10
> Pro $k \geq 0$ je $C^k([a; b])$ [[lineární prostor]] nad $\mathbb{R}$ všech funkcí třídy $C^k$ na $[a; b]$; $C^\infty([a; b])$ je lineární prostor nad $\mathbb{R}$ všech nekonečně hladkých funkcí na $[a; b]$. Operace jsou
> $$
> (f, g) \mapsto f + g, \qquad (r, f) \mapsto r \cdot f
> $$
> (bodově: $(f + g)(t) = f(t) + g(t)$, $(r \cdot f)(t) = r \cdot f(t)$). Místo $C^0([a; b])$ píšeme $C([a; b])$, **lineární prostor spojitých funkcí** na $[a; b]$.

^def-prostor-ck

> [!lidsky] Lidsky
> Celá funkce je jeden vektor. Sčítají se „graf ke grafu“ a násobí se svisle. Nulový vektor je nulová funkce $t \mapsto 0$.

> [!example] Příklad
> V $C([0; 1])$ jsou $f(t) = t^2$ a $g(t) = \lvert t - \frac{1}{2} \rvert$ dva vektory a $2f - g$ je funkce $t \mapsto 2t^2 - \lvert t - \frac{1}{2} \rvert$. Do $C([0; 1])$ nepatří $\frac{1}{t}$ (v $0$ není definovaná) ani funkce se skokem.

> [!veta] Tvrzení (o prostorech $C^k([a; b])$), část 1 · handout 9B, slajd 11
> Ať ==$k, m \in \mathbb{N}^\ast$ (mohou být i $\infty$) a $k \geq m$==. Pak **$C^k([a; b])$ je [[lineární podprostor]] $C^m([a; b])$**. Speciálně každý $C^k([a; b])$ i $C^\infty([a; b])$ je podprostor $C([a; b])$.
> > [!note]- Důkaz
> > Funkce se spojitými derivacemi do řádu $k$ má i ty nižší, a ty jsou spojité (mají derivaci), takže $C^k([a; b]) \subseteq C^m([a; b])$. Nulová funkce leží v $C^k([a; b])$. Pro $f, g \in C^k([a; b])$ a $r \in \mathbb{R}$ jsou $f + g$ a $r \cdot f$ zase třídy $C^k$ (derivace součtu je součet derivací), a operace jsou v obou prostorech tytéž. Podmnožina uzavřená na sčítání a násobení je podprostor.

^veta-vnoreni-ck

> [!lidsky] Lidsky
> Čím víc hladkosti požaduješ, tím méně funkcí projde, a ty, co projdou, tvoří menší prostor uvnitř většího. Součet dvou hladkých funkcí neztratí hladkost, takže nikdy „nevypadneš ven“.

> [!example] Příklad
> $C^\infty([-1; 1]) \subseteq C^2([-1; 1]) \subseteq C^1([-1; 1]) \subseteq C([-1; 1])$ a inkluze jsou ostré: $\lvert x \rvert \in C \setminus C^1$, $x\lvert x \rvert \in C^1 \setminus C^2$, $x^2\lvert x \rvert \in C^2 \setminus C^3$.

> [!obrazek] Vnořené prostory
> ![[ma116-vnoreni.png]]
> *Modrý kruh $C([a; b])$, uvnitř oranžový $C^1$, zelený $C^2$ a červený $C^\infty$ (mezi nimi všechny další $C^k$). Body jsou funkce na intervalu obsahujícím $0$: $\lvert x \rvert$ jen ve vnějším prstenci, $x\lvert x \rvert$ v $C^1$ mimo $C^2$, $x^2\lvert x \rvert$ v $C^2$ mimo $C^3$, polynomy a $\sin$ úplně uvnitř.*

> [!veta] Tvrzení (o prostorech $C^k([a; b])$), část 2 · handout 9B, slajd 12
> Pro ==$a < b$== **žádný z prostorů $C^k([a; b])$, $k \geq 0$, ani $C^\infty([a; b])$ nemá konečnou [[dimenze|dimenzi]]**.
> > [!note]- Důkaz
> > Stačí, že funkce $f_n(x) = x^n$ na $[a; b]$, $n \in \mathbb{N}$, jsou [[lineární nezávislost|lineárně nezávislé]] v $C^\infty([a; b])$; leží ve všech $C^k([a; b])$. Ať $\alpha_0 + \alpha_1 x + \dots + \alpha_N x^N = 0$ pro **všechna** $x \in [a; b]$. Nenulový polynom stupně nejvýš $N$ má nejvýš $N$ kořenů, kdežto $[a; b]$ má nekonečně mnoho bodů; proto je polynom nulový a $\alpha_0 = \dots = \alpha_N = 0$. Kdyby měl prostor dimenzi $n$, měla by každá LN posloupnost nejvýš $n$ prvků, ale $(1, x, \dots, x^n)$ je LN s $n + 1$ prvky. Spor.

^veta-nekonecna-dimenze

> [!lidsky] Lidsky
> Mocniny $1, x, x^2, \dots$ jsou nekonečně mnoho „nových směrů“: žádnou z nich neposkládáš z ostatních. Do konečné báze se proto prostor funkcí nikdy nevejde.

> [!example] Příklad
> Může platit $\pi x^7 + (-\sqrt{2})x^{12} + 6x^3 = 0$ pro všechna $x \in [a; b]$? Ne: vlevo je nenulový polynom stupně $12$, ten má nejvýš $12$ kořenů, a interval jich potřebuje nekonečně mnoho. Rovnost „$= 0$ na $[a; b]$“ by se splnila jen se všemi koeficienty nulovými.

> [!navic] Co z toho plyne
> V $C^k([a; b])$ nejsou konečné souřadnice, takže **nejde použít maticový počet**. Pro problém aproximace potřebujeme v těchto prostorech pojem vzdálenosti, a ze vzdálenosti se dá vybudovat i limita posloupnosti funkcí $\lim_{n \to +\infty} f_n = f$ (slajd 12).

## §6 Norma

Připomenutí (slajdy 13–15): $\lim_{n \to +\infty} a_n = L$ potřebovala směr $n \to +\infty$ a systém [[okolí]] bodu $L$, intervaly $(L - \varepsilon; L + \varepsilon)$. Ty se dají zapsat [[absolutní hodnota|absolutní hodnotou]]:
$$
(L - \varepsilon; L + \varepsilon) = \{x \in \mathbb{R} \mid \lvert x - L \rvert < \varepsilon\},
$$
a absolutní hodnota má tři vlastnosti: $\lvert x \rvert \geq 0$ s rovností jen pro $x = 0$, $\lvert r x \rvert = \lvert r \rvert\,\lvert x \rvert$, $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$. Okolí je tedy vnitřek „koule“ se středem $L$ a poloměrem $\varepsilon$. Chceme-li totéž pro funkce, $\lim f_n = f$ v $C([a; b])$, potřebujeme na $C([a; b])$ něco jako absolutní hodnotu: [[norma|normu]].

> [!definice] Definice (norma) · handout 9B, slajd 16
> Ať $L$ je lineární prostor nad $\mathbb{R}$. **Norma** na $L$ je zobrazení $\lVert - \rVert : L \to \mathbb{R}$ ($\lVert \vec{x} \rVert$ je „velikost“ vektoru $\vec{x}$), které pro všechna $\vec{x}, \vec{y} \in L$ a $r \in \mathbb{R}$ splňuje
> 1. $\lVert \vec{x} \rVert \geq 0$ a $\lVert \vec{x} \rVert = 0$ právě tehdy, když $\vec{x} = \vec{0}$,
> 2. $\lVert r \cdot \vec{x} \rVert = \lvert r \rvert \cdot \lVert \vec{x} \rVert$,
> 3. $\lVert \vec{x} + \vec{y} \rVert \leq \lVert \vec{x} \rVert + \lVert \vec{y} \rVert$ (trojúhelníková nerovnost).

^def-norma

> [!lidsky] Lidsky
> Norma je „délka“ vektoru: nikdy záporná, nulová jen u nulového vektoru, dvojnásobný vektor je dvakrát delší a oklikou přes dva vektory to nikdy nemáš kratší než přímo. Absolutní hodnota je norma na $\mathbb{R}$.

> [!example] Příklad
> Na $\mathbb{R}^2$ je norma $\lVert (x; y) \rVert = \sqrt{x^2 + y^2}$, např. $\lVert (3; 4) \rVert = 5$, a také $\lVert (x; y) \rVert = \lvert x \rvert + \lvert y \rvert$, kde $\lVert (3; 4) \rVert = 7$. Nepříklad: $\lVert (x; y) \rVert = \lvert x \rvert$ normou není, protože $\lVert (0; 1) \rVert = 0$, ačkoli $(0; 1) \neq \vec{0}$.

> [!definice] Definice (vzdálenost z normy) · handout 9B, slajdy 15 a 17
> Je-li $\lVert - \rVert$ norma na $L$, je **vzdálenost** vektorů $\vec{x}, \vec{y}$ číslo $\lVert \vec{x} - \vec{y} \rVert$. Pro funkce $f, g \in C([a; b])$ tedy $\lVert f - g \rVert$.

^def-vzdalenost

> [!lidsky] Lidsky
> Jak daleko je $g$ od $f$ = jak velká je chyba $f - g$. Na $\mathbb{R}$ je to obvyklé $\lvert x - y \rvert$. Funkce se tím stávají body prostoru $C([a; b])$ a délka úsečky mezi body $f$ a $g$ je jejich vzdálenost.

> [!example] Příklad
> Na $\mathbb{R}$: vzdálenost $-2$ a $3$ je $\lvert -2 - 3 \rvert = 5$. V $C([0; 1])$ se [[sup-norma|sup-normou]] (§7) je vzdálenost $f(t) = t$ a $g(t) = t^2$ rovna $\max_{t \in [0; 1]} (t - t^2) = \frac{1}{4}$.

> [!navic] Odkud může norma přijít
> Z lineární algebry: skalární součin dá normu ($\lVert \vec{x} \rVert = \sqrt{\langle \vec{x} \mid \vec{x} \rangle}$) a norma dá vzdálenost, ale ani jednu šipku nejde obrátit (slajd 17). Pro $C([a; b])$ uvidíme obojí: sup-norma ze skalárního součinu nevzniká, $L^2$-norma ano (handout 9B, slajdy 19–21).

## §7 Sup-norma na $C([a; b])$

> [!definice] Definice ($L^\infty$-norma, sup-norma) · handout 9B, slajd 18
> Pro $f \in C([a; b])$ definujeme
> $$
> \lVert f \rVert_\infty = \max_{t \in [a; b]} \lvert f(t) \rvert.
> $$

^def-sup-norma

> [!lidsky] Lidsky
> Velikost funkce = její nejvyšší výchylka od nuly, nahoru i dolů. Vzdálenost $\lVert f - g \rVert_\infty$ je **největší svislá mezera** mezi grafy, tedy chyba v nejhorším bodě. To je požadavek 1 z §4 (dron).

> [!example] Příklad
> Na $[-1; 2]$ má $f(t) = t^2 - 1$ minimum $-1$ (v $0$) a maximum $3$ (v $2$), takže $\lVert f \rVert_\infty = 3$; absolutní hodnota bere i záporné výchylky. Na $[0; 2\pi]$ je $\lVert \sin \rVert_\infty = 1$. Na $[0; 1]$ je $\lVert t - t^2 \rVert_\infty = \frac{1}{4}$ (v $t = \frac{1}{2}$).

> [!pozor] Proč tam smí být maximum
> $\lvert f \rvert$ je spojitá ([[věta o aritmetice spojitých funkcí|absolutní hodnota spojité funkce]]) na **uzavřeném omezeném** intervalu, takže podle [[věta o extrémech|věty o extrémech]] maxima nabývá. Na $(0; 1]$ by $\frac{1}{t}$ maximum ani supremum neměla, proto se sup-norma definuje na $C([a; b])$.

> [!veta] Věta · handout 9B, slajd 18
> $\lVert - \rVert_\infty$ je **norma na $C([a; b])$** (takzvaná $L^\infty$-norma nebo sup-norma).
> > [!note]- Důkaz
> > 1. $\lvert f(t) \rvert \geq 0$, tedy i maximum. Je-li $\max \lvert f \rvert = 0$, je $\lvert f(t) \rvert = 0$ pro všechna $t$, tedy $f$ je nulová funkce; obráceně $\lVert 0 \rVert_\infty = 0$.
> > 2. $\lvert r f(t) \rvert = \lvert r \rvert\,\lvert f(t) \rvert$ pro každé $t$, a násobení nezáporným $\lvert r \rvert$ maximum zachová: $\lVert r f \rVert_\infty = \lvert r \rvert\,\lVert f \rVert_\infty$.
> > 3. Pro **každé** $t$: $\lvert f(t) + g(t) \rvert \leq \lvert f(t) \rvert + \lvert g(t) \rvert \leq \lVert f \rVert_\infty + \lVert g \rVert_\infty$. Pravá strana nezávisí na $t$, platí tedy i v bodě, kde $\lvert f + g \rvert$ nabývá maxima: $\lVert f + g \rVert_\infty \leq \lVert f \rVert_\infty + \lVert g \rVert_\infty$.

^veta-sup-norma-je-norma

> [!lidsky] Lidsky
> Nejvyšší výchylka splňuje všechna tři pravidla délky. Klíčový trik je v bodě 3: odhad platí bod po bodu se stejnou konstantou vpravo, takže platí i pro nejhorší bod.

**Důsledek** (slajd 18): všechny [[prostor Cᵏ|prostory]] $C^k([a; b])$ a $C^\infty([a; b])$ jsou podprostory $C([a; b])$, takže je lze vybavit sup-normou.

> [!obrazek] Vzdálenost v sup-normě
> ![[ma116-sup-norma.png]]
> *Vlevo modrá $f(t) = t$, oranžová $g(t) = t^2$ a červeně největší svislá mezera $0{,}25$ v $t = \frac{1}{2}$, to je $\lVert f - g \rVert_\infty$. Vpravo modrá $f$ a zelený pás šířky $\pm\varepsilon$ kolem ní; oranžová $g$ v něm celá leží, tedy $\lVert f - g \rVert_\infty < \varepsilon$.*

> [!navic] Okolí funkce
> Množina $\{g \in C([a; b]) \mid \lVert f - g \rVert_\infty < \varepsilon\}$ je „koule“ kolem $f$, obdoba intervalu $(L - \varepsilon; L + \varepsilon)$. V sup-normě to jsou přesně funkce, jejichž graf leží v pásu $\pm\varepsilon$ kolem grafu $f$ (pravý obrázek). Formálně se tato okolí zavádějí v handoutu 10A, slajd 3.

> [!pozor] Sup-norma neodpouští špičky
> V obrázku z §4 je $\lVert f - g_2 \rVert_\infty = 0{,}9$, ačkoli $g_2$ je přesná všude kromě úzké špičky; $g_1$ má $\lVert f - g_1 \rVert_\infty = 0{,}12$. Sup-norma měří jen nejhorší bod. Pro požadavek 2 (energie signálu) je potřeba jiná norma, $L^2$-norma.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč je vyhlazení $\int_{x - 0{,}5}^{x + 0{,}5} f(s)\,\mathrm{d}s$ totéž jako $\int_{-\infty}^{+\infty} \mathrm{box}_{1/2}(t)\,f(x - t)\,\mathrm{d}t$?
> $\mathrm{box}_{1/2}(t) = 1$ jen pro $t \in [-0{,}5; 0{,}5)$, jinde vynuluje integrand, takže zbude $\int_{-0{,}5}^{0{,}5} f(x - t)\,\mathrm{d}t$. **Substituce $s = x - t$** převede meze na $x + 0{,}5$ a $x - 0{,}5$ a dá $\int_{x - 0{,}5}^{x + 0{,}5} f(s)\,\mathrm{d}s$. Vyhlazení je tedy **konvoluce s krabičkou**.

> [!karta|02]- Dokaž, že konvoluce je komutativní: $f \star g = g \star f$.
> V $(f \star g)(x) = \int_{-\infty}^{+\infty} f(t)\,g(x - t)\,\mathrm{d}t$ substituuj **$s = x - t$**: $\mathrm{d}t = -\mathrm{d}s$ a meze $\pm\infty$ se prohodí, mínus je zruší. Vyjde $\int_{-\infty}^{+\infty} f(x - s)\,g(s)\,\mathrm{d}s = (g \star f)(x)$.

> [!karta|03]- Proč je vyhlazení tent filtrem „průměr průměrů“?
> $\mathrm{tent} = \mathrm{box}_{1/2} \star \mathrm{box}_{1/2}$ a konvoluce je **asociativní**, takže $\mathrm{tent} \star f = \mathrm{box}_{1/2} \star (\mathrm{box}_{1/2} \star f)$. Vnitřní konvoluce je klouzavý průměr $f$, vnější z něj udělá **klouzavý průměr ještě jednou**.

> [!karta|04]- Proč konvoluce s filtrem, který je nezáporný a má $\int_{-\infty}^{+\infty} f = 1$, „průměruje“ a nemění konstantní signál?
> $(f \star g)(x) = \int f(t)\,g(x - t)\,\mathrm{d}t$ je **vážený průměr** hodnot $g$ kolem $x$ s vahami $f(t) \geq 0$, které dají dohromady $1$. Pro $g = c$ je $(f \star c)(x) = c \int f = c$, konstanta zůstane.

> [!karta|05]- Proč je Taylorův polynom $T_3(\sin, 0)$ špatná aproximace $\sin$ na celém $[-\pi; \pi]$?
> Taylorův polynom používá jen derivace **v jednom bodě**, takže dává **lokální** informaci. U nuly je výborný, ale na konci $\lvert \sin \pi - T_3(\pi) \rvert = \frac{\pi^3}{6} - \pi \approx$ **$2{,}026$**. Polynom stejného stupně $0{,}8542x - 0{,}0934x^3$ má na celém intervalu chybu jen asi $0{,}21$ (největší na krajích, $\approx 0{,}212$).

> [!karta|06]- Jaké dva (protichůdné) požadavky na aproximaci funkce se nabízejí a kdy se hodí který?
> 1. **Všechny** hodnoty téměř shodné: *safety critical*, např. dráha dronu, nesmí se nikde moc odchýlit.
> 2. Hodnoty téměř shodné **až na malé kousky** intervalu: signály, krátké prasknutí v mikrofonu nemá znamenat jinou nahrávku, jde o celkovou energii.
>
> Prvnímu odpovídá **sup-norma**, druhému $L^2$-norma.

> [!karta|07]- Dokaž, že pro $k \geq m$ je $C^k([a; b])$ lineární podprostor $C^m([a; b])$.
> **Inkluze:** spojité derivace do řádu $k$ zahrnují i ty do řádu $m \leq k$. **Nula:** nulová funkce má všechny derivace nulové. **Uzavřenost:** $(f + g)^{(j)} = f^{(j)} + g^{(j)}$ a $(rf)^{(j)} = r f^{(j)}$ jsou spojité, takže $f + g$, $rf \in C^k([a; b])$. Operace jsou v obou prostorech stejné.

> [!karta|08]- Proč je inkluze $C^{k+1}([a; b]) \subseteq C^k([a; b])$ ostrá (pro $a < b$)?
> Pro $c \in (a; b)$ je $(x - c)^k \lvert x - c \rvert \in C^k \setminus C^{k+1}$: $k$-tá derivace je **$(k + 1)! \cdot \lvert x - c \rvert$**, spojitá, ale v $c$ už derivaci nemá. Nejmenší případ: $\lvert x - c \rvert \in C \setminus C^1$.

> [!karta|09]- Dokaž, že $C^k([a; b])$ (pro $a < b$) nemá konečnou dimenzi.
> Funkce $1, x, x^2, \dots$ jsou **LN**: je-li $\alpha_0 + \alpha_1 x + \dots + \alpha_N x^N = 0$ pro všechna $x \in [a; b]$, má polynom **nekonečně mnoho kořenů**, tedy je nulový a všechna $\alpha_i = 0$. V prostoru dimenze $n$ má LN posloupnost nejvýš $n$ prvků, ale $(1, x, \dots, x^n)$ má $n + 1$. **Spor.**

> [!karta|10]- Proč se v prostorech $C^k([a; b])$ nedá počítat maticemi a proč tam potřebujeme normu?
> Nemají **konečnou bázi**, takže funkce nemá konečný vektor souřadnic a maticový počet nejde použít. Problém aproximace se tam formuluje přes **vzdálenost** funkcí $\lVert f - g \rVert$, a ze vzdálenosti dostaneme okolí a limitu $\lim f_n = f$.

> [!karta|11]- Jak souvisí okolí $(L - \varepsilon; L + \varepsilon)$ s absolutní hodnotou a co z toho plyne pro funkce?
> $(L - \varepsilon; L + \varepsilon) = \{x \mid \lvert x - L \rvert < \varepsilon\}$ je „koule“ kolem $L$ a **absolutní hodnota je norma na $\mathbb{R}$**. Pro limitu funkcí $\lim f_n = f$ v $C([a; b])$ proto potřebujeme normu na $C([a; b])$; okolí $f$ pak bude $\{g \mid \lVert f - g \rVert < \varepsilon\}$.

> [!karta|12]- Proč v definici sup-normy na $C([a; b])$ maximum $\max_{t \in [a; b]} \lvert f(t) \rvert$ vždy existuje?
> $\lvert f \rvert$ je **spojitá** (absolutní hodnota spojité funkce) na **uzavřeném omezeném** intervalu, takže podle **věty o extrémech** maxima nabývá. Na $(0; 1]$ by to neplatilo: $\frac{1}{t}$ je spojitá, ale neomezená.

> [!karta|13]- Dokaž, že sup-norma splňuje trojúhelníkovou nerovnost $\lVert f + g \rVert_\infty \leq \lVert f \rVert_\infty + \lVert g \rVert_\infty$.
> Pro **každé** $t$: $\lvert f(t) + g(t) \rvert \leq \lvert f(t) \rvert + \lvert g(t) \rvert \leq \lVert f \rVert_\infty + \lVert g \rVert_\infty$. Pravá strana je **konstanta**, platí tedy i v bodě, kde $\lvert f + g \rvert$ nabývá maxima, a to je $\lVert f + g \rVert_\infty$.

> [!karta|14]- Ukaž, že sup-norma splňuje vlastnosti (1) a (2) normy.
> (1) $\lvert f(t) \rvert \geq 0$, tedy i max. Je-li $\max \lvert f \rvert = 0$, je $f(t) = 0$ pro **všechna** $t$, tj. $f$ je nulová funkce. (2) $\lvert r f(t) \rvert = \lvert r \rvert\,\lvert f(t) \rvert$ a násobení **nezáporným** $\lvert r \rvert$ zachová maximum: $\lVert rf \rVert_\infty = \lvert r \rvert\,\lVert f \rVert_\infty$.

> [!karta|15]- Co geometricky znamená $\lVert f - g \rVert_\infty < \varepsilon$ a proč sup-norma „neodpouští“ úzkou špičku?
> Graf $g$ leží celý v **pásu $\pm\varepsilon$** kolem grafu $f$; $\lVert f - g \rVert_\infty$ je **největší svislá mezera**. Sup-norma měří jen nejhorší bod, takže jediná úzká špička hloubky $0{,}9$ dá vzdálenost $0{,}9$, i když jinde je $g$ přesná. Pro „energii“ signálu je potřeba $L^2$-norma.

### Příklady na procvičení

> [!priklad|16]- Spočítej $\mathrm{box}_{1/2} \star \mathrm{box}_{1/2}$ ($\mathrm{box}_{1/2} = 1$ na $[-0{,}5; 0{,}5)$, jinde $0$).
> $(\mathrm{box}_{1/2} \star \mathrm{box}_{1/2})(x) = \int_{-0{,}5}^{0{,}5} \mathrm{box}_{1/2}(x - t)\,\mathrm{d}t$ = délka překryvu $[-0{,}5; 0{,}5)$ s $(x - 0{,}5; x + 0{,}5]$. Intervaly délky $1$ posunuté o $\lvert x \rvert$: **$1 - \lvert x \rvert$ pro $\lvert x \rvert < 1$, jinak $0$** (tent).

> [!priklad|17]- Spočítej $(\mathrm{box}_1 \star g)(x)$ pro $g(x) = x^2$, kde $\mathrm{box}_1 = \frac{1}{2}$ na $[-1; 1)$, jinde $0$.
> $(\mathrm{box}_1 \star g)(x) = \frac{1}{2}\int_{x - 1}^{x + 1} s^2\,\mathrm{d}s = \frac{(x + 1)^3 - (x - 1)^3}{6} = \frac{6x^2 + 2}{6} =$ **$x^2 + \frac{1}{3}$**.

> [!priklad|18]- Spočítej $f \star g$ pro $f = 1$ na $[0; 1]$, $g = 1$ na $[0; 2]$ (jinde obě $0$).
> $(f \star g)(x) = \int_0^1 g(x - t)\,\mathrm{d}t$ = délka $[0; 1] \cap [x - 2; x]$:
> **$0$** pro $x \leq 0$, **$x$** pro $0 \leq x \leq 1$, **$1$** pro $1 \leq x \leq 2$, **$3 - x$** pro $2 \leq x \leq 3$, **$0$** pro $x \geq 3$ (lichoběžník).

> [!priklad|19]- Platí $\pi x^7 + (-\sqrt{2})x^{12} + 6x^3 = 0$ pro všechna $x \in [a; b]$, $a < b$?
> **Ne.** Vlevo je nenulový polynom stupně $12$, ten má nejvýš $12$ kořenů, ale $[a; b]$ má nekonečně mnoho bodů. Nulová kombinace mocnin na intervalu musí mít všechny koeficienty nulové, proto jsou $x^3, x^7, x^{12}$ LN v $C([a; b])$.

> [!priklad|20]- Patří $\lvert x \rvert$ a $x\lvert x \rvert$ do $C([-1; 1])$, $C^1([-1; 1])$, $C^2([-1; 1])$?
> $\lvert x \rvert$: spojitá, v $0$ bez derivace, tedy **jen $C$**. $x\lvert x \rvert$: derivace $2\lvert x \rvert$ je spojitá, ale v $0$ už derivaci nemá, tedy **$C$ a $C^1$, ne $C^2$**.

> [!priklad|21]- Spočítej $\lVert f \rVert_\infty$ pro $f(t) = t^2 - t$ na $[0; 2]$.
> $f'(t) = 2t - 1 = 0$ v $t = \frac{1}{2}$, $f(\frac{1}{2}) = -\frac{1}{4}$; na krajích $f(0) = 0$, $f(2) = 2$. $\max \lvert f \rvert = \max\{\frac{1}{4}, 0, 2\} =$ **$2$**.

> [!priklad|22]- Spočítej vzdálenost $\lVert f - g \rVert_\infty$ pro $f(t) = t$, $g(t) = t^2$ na $[0; 1]$.
> $f - g = t - t^2 \geq 0$ na $[0; 1]$, derivace $1 - 2t = 0$ v $t = \frac{1}{2}$, hodnota $\frac{1}{4}$; na krajích $0$. **$\lVert f - g \rVert_\infty = \frac{1}{4}$.**

> [!priklad|23]- Je $\lVert f \rVert = \lvert f(a) \rvert$ norma na $C([a; b])$, $a < b$?
> **Ne**, selže vlastnost (1): $f(t) = t - a$ je nenulová funkce, ale $\lVert f \rVert = \lvert a - a \rvert = 0$. (Vlastnosti (2) a (3) by platily.)

---
← [[MA1 15 – Momenty, střední hodnota, sinus, kosinus a logaritmus|18. 11. 2026 Momenty, střední hodnota, sinus, kosinus a logaritmus]] · [[MA1 17 – Skalární součin, L²-norma a okolí funkcí|25. 11. 2026 Skalární součin, L²-norma a okolí funkcí]] →

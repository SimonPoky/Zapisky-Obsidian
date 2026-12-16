---
predmet: MA1
prednaska: 22
datum: 2026-12-10
zdroj: "handout 11B, slajdy 10–17; handout 12A, slajdy 1–23"
tags: [prednaska, MA1]
---

# MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi

*Přednáška 22 · čtvrtek 10. 12. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 11B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout11b.pdf) · [handout 12A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout12a.pdf)

Témata: `derivování mocninných řad` `integrování mocninných řad` `f″ + f = 0` `řada pro kosinus` `diferenciální rovnice` `model prokrastinace` `panic point` `Newtonův zákon ochlazování` `chladnutí kávy` `závaží na pružině` `Alice a Bob` `Romeo a Julie` `soustava lineárních rovnic`

V [[MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady|MA1 21]] jsme zavedli [[mocninná řada|mocninné řady]] a jejich [[poloměr konvergence]]. Dnes nejdřív dvě věty, které dovolují mocninnou řadu derivovat a integrovat člen po členu, a jejich hlavní použití: hledání řešení rovnice $f'' + f = 0$ ve tvaru řady, ze kterého vyjde kosinus. Druhá část (handout 12A) je úvod do modelování: čtyři příběhy (prokrastinace, chladnoucí káva, Bob, který nechce tančit, a Romeo s Julií) ukazují, proč se dynamika jevů popisuje [[diferenciální rovnice|diferenciálními rovnicemi]] a proč pro ně potřebujeme teorii, kterou budou budovat další přednášky.

## §0 Přehled na jedné stránce

| pojem / věta | rovnice nebo předpoklad | výsledek | co si odnést |
| --- | --- | --- | --- |
| věta o derivování mocninných řad | $f(x) = \sum a_n(x - p)^n$, $R > 0$ | $f'(x) = \sum_{n \ge 1}na_n(x - p)^{n-1}$, poloměr opět $R$ | derivuj člen po členu |
| věta o integrování mocninných řad | totéž | $F(x) = \sum a_n\frac{(x - p)^{n+1}}{n + 1}$, poloměr opět $R$ | integruj člen po členu |
| řada pro kosinus | $f'' + f = 0$, $f(0) = 1$, $f'(0) = 0$ | $\cos x = \sum_{k \ge 0}\frac{(-1)^kx^{2k}}{(2k)!}$ | řešení ve tvaru řady |
| diferenciální rovnice | vztah mezi $x(t)$ a jejími derivacemi | řešení = funkce | dynamika v čase |
| model prokrastinace | $\dot W = \frac{K}{(T_1 - t) + \alpha}$, $W(T_0) = 0$ | $W(t) = K\ln\frac{T_1 - T_0 + \alpha}{T_1 - t + \alpha}$ | první model bývá naivní |
| panic point | $W(t_{panic}) = V_{max}$ | $t_{panic} = T_1 + \alpha - (T_1 - T_0 + \alpha)e^{-V_{max}/K}$ | kdy úkol nestihneš |
| Newtonův zákon ochlazování | $\dot T = -k(T - T_{env})$, $T(0) = T_0$ | $T(t) = (T_0 - T_{env})e^{-kt} + T_{env}$ | káva na 58 °C za ≈ 15 min |
| model závaží na pružině | $m\ddot y + c\dot y + ky = F_0\cos(\omega t)$ | tvar řešení zatím neznáme | rovnice 2. řádu |
| model Romea a Julie | $\begin{pmatrix}\dot R\\ \dot J\end{pmatrix} = \begin{pmatrix}a & b\\ c & d\end{pmatrix}\begin{pmatrix}R\\ J\end{pmatrix}$ | závisí na matici | soustava = matice |

## §1 Derivování a integrování mocninných řad

V [[MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady|MA1 21]] jsme u [[exponenciální řada|exponenciální řady]] derivovali řadu člen po členu a slíbili, že to obhájíme. Derivace součtu řady je [[záměna pořadí limit|záměna dvou limit]], takže to obecně nejde zadarmo. U mocninných řad to uvnitř intervalu konvergence jde.

> [!veta] Věta (o derivování mocninných řad) · handout 11B, slajd 10
> ==Ať mocninná řada $\sum_{n=0}^{+\infty}a_n(x - p)^n$ má [[poloměr konvergence]] $R > 0$== a $f(x) = \sum_{n=0}^{+\infty}a_n(x - p)^n$ pro $\vert x - p\vert < R$. Pak **$f$ má [[derivace v bodě|derivaci]] na $(p - R; p + R)$ a**
> $$
> f'(x) = \sum_{n=1}^{+\infty}n\,a_n(x - p)^{n-1}\quad\text{pro všechna } x \in (p - R; p + R).
> $$
> **Poloměr konvergence derivované řady je opět $R$.** Důkaz se zde neuvádí.

^veta-derivovani-mocninnych-rad

> [!veta] Věta (o integrování mocninných řad) · handout 11B, slajd 11
> ==Za stejných předpokladů (poloměr $R > 0$, $f$ jako výše)== **má $f$ na $(p - R; p + R)$ [[primitivní funkce|primitivní funkci]]**
> $$
> F(x) = \sum_{n=0}^{+\infty}a_n\frac{(x - p)^{n+1}}{n + 1},
> $$
> **a tato řada má opět poloměr konvergence $R$.** Důkaz se zde neuvádí.

^veta-integrovani-mocninnych-rad

> [!lidsky] Lidsky
> Mocninná řada se uvnitř svého intervalu konvergence chová jako obyčejný polynom: derivuješ a integruješ ji člen po členu, přesně jak bys to dělal s $a_0 + a_1x + a_2x^2$. A interval konvergence se tím nezmenší ani nezvětší. Proč se poloměr nemění: podle [[Cauchyho–Hadamardův vzorec|Cauchyho–Hadamardova vzorce]] rozhoduje $\lim\sqrt[n]{\vert a_n\vert}$ a násobení $n$ nebo dělení $n + 1$ ji nezmění, protože $\sqrt[n]{n} \to 1$. Krajní body se ale chovat jinak mohou.

> [!example] Příklad
> **Derivace:** [[geometrická řada]] dává $\frac{1}{1 - x} = \sum_{n \ge 0}x^n$ pro $\vert x\vert < 1$ ($R = 1$). Derivací $\frac{1}{(1 - x)^2} = \sum_{n \ge 1}nx^{n-1} = 1 + 2x + 3x^2 + \dots$, opět pro $\vert x\vert < 1$. Pro $x = \frac{1}{2}$: $\sum_{n \ge 1}\frac{n}{2^{n-1}} = \frac{1}{(1/2)^2} = 4$.
> **Integrace:** primitivní funkce k $\frac{1}{1 - x}$ s hodnotou $0$ v nule je $-\ln(1 - x)$, takže $-\ln(1 - x) = \sum_{n \ge 0}\frac{x^{n+1}}{n + 1}$ pro $\vert x\vert < 1$. Pro $x = \frac{1}{2}$ vyjde $\ln 2 = \sum_{n \ge 1}\frac{1}{n2^n} = \frac{1}{2} + \frac{1}{8} + \frac{1}{24} + \dots \approx 0{,}6931$.

> [!pozor] Poloměr ano, krajní body ne
> Věta zaručuje stejný **poloměr**, ne stejný obor konvergence. $\sum\frac{x^n}{n^2}$ konverguje v $x = \pm 1$, ale její derivace $\sum\frac{x^{n-1}}{n}$ v $x = 1$ diverguje (harmonická řada).

> [!navic] Proč je to důležité · slajd 12
> V inženýrské a fyzikální praxi se řešení problému často hledá ve tvaru mocninné řady, protože to bývá jediný způsob, jak se o něm něco dozvědět. A přitom se řada vždy derivuje nebo integruje. Teď to můžeme dělat s čistým svědomím a zpětně je obhájen i výpočet $f' = f$ u [[exponenciální řada|exponenciály]] (tam $R = +\infty$).

## §2 Rovnice $f'' + f = 0$ řešená řadou

> [!example] Úloha · slajd 13
> Hledáme funkci $f$ na $[-\pi; \pi]$ s aspoň dvěma spojitými derivacemi, pro kterou
> $$
> f''(x) + f(x) = 0,\qquad f(0) = 1,\qquad f'(0) = 0.
> $$
> Je to [[diferenciální rovnice]]. Řešení je vidět ($\cos x$), ale je poučné hrát si na to, že ho neznáme.

Postup „happy-go-lucky“: počítáme bezstarostně, jako by všechny kroky byly dovolené, a až dostaneme výsledek, zpětně je pečlivě ověříme.

**1. Předpoklad.** $f(x) = \sum_{n=0}^{+\infty}a_nx^n$. Podle [[věta o derivování mocninných řad|věty o derivování]] (zatím doufáme, že $R > 0$) je
$$
f'(x) = \sum_{n=1}^{+\infty}na_nx^{n-1} = \sum_{n=0}^{+\infty}(n + 1)a_{n+1}x^n,\qquad f''(x) = \sum_{n=2}^{+\infty}n(n - 1)a_nx^{n-2} = \sum_{n=0}^{+\infty}(n + 2)(n + 1)a_{n+2}x^n.
$$
Počáteční podmínky dávají $a_0 = f(0) = 1$ a $a_1 = f'(0) = 0$. Druhá úprava je jen posun indexu, aby všude stálo $x^n$.

**2. Dosazení.** $f'' + f = \sum_{n=0}^{+\infty}\big((n + 2)(n + 1)a_{n+2} + a_n\big)x^n = 0$. Mocninná řada, která je na okolí nuly identicky nulová, má všechny koeficienty nulové (koeficient je $a_n = \frac{g^{(n)}(0)}{n!}$ a derivace nulové funkce jsou nulové). Proto
$$
a_{n+2} = -\frac{a_n}{(n + 2)(n + 1)}\quad (n \ge 0),\qquad a_0 = 1,\ a_1 = 0.
$$
Je to rekurence podobná [[lineární rekurentní rovnice|lineární rekurentní rovnici]] z LAG.

**3. Koeficienty.** Z $a_1 = 0$ plyne $a_n = 0$ pro všechna lichá $n$. Sudé: $a_2 = -\frac{1}{2\cdot 1}$, $a_4 = \frac{1}{4\cdot 3\cdot 2\cdot 1}$, $a_6 = -\frac{1}{6!}$. Hypotéza $a_{2k} = \frac{(-1)^k}{(2k)!}$ se dokáže indukcí: $a_{2k+2} = -\frac{a_{2k}}{(2k + 2)(2k + 1)} = \frac{(-1)^{k+1}}{(2k + 2)!}$.

**4. Zpětné ověření.** Řada $\sum_k\frac{(-1)^k}{(2k)!}x^{2k}$ má poloměr $R = +\infty$ (např. podílovým testem pro $\vert x\vert^{2k}/(2k)!$: podíl $\frac{x^2}{(2k + 2)(2k + 1)} \to 0$). Derivace člen po členu je tedy dovolená na celém $\mathbb{R}$ a všechny kroky platí.

> [!veta] Tvrzení (řada pro kosinus) · slajdy 15–17
> ==Pro každé $x \in \mathbb{R}$== platí
> $$
> \cos x = \sum_{k=0}^{+\infty}\frac{(-1)^k}{(2k)!}x^{2k} = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \dots
> $$
> **Řada má poloměr konvergence $+\infty$ a její součet řeší úlohu $f'' + f = 0$, $f(0) = 1$, $f'(0) = 0$.**

^veta-rada-kosinus

> [!lidsky] Lidsky
> [[kosinus|Kosinus]] je „nekonečný polynom“ jen se sudými mocninami a střídajícími se znaménky. Částečné součty jsou [[Taylorův polynom|Taylorovy polynomy]] kosinu se středem $0$. Že výsledek je opravdu $\cos x$, plyne z toho, že $\cos$ řeší stejnou úlohu a řešení je jediné (jednoznačnost ukáže teorie z dalších přednášek).

> [!example] Příklad
> Pro $x = \pi$ dávají částečné součty do $N = 2, 3, 4$ (tj. do $x^4$, $x^6$, $x^8$) hodnoty $0{,}124$; $-1{,}211$; $-0{,}976$, přesně je $\cos\pi = -1$. Pro $x = 0{,}5$ dá už $1 - \frac{0{,}25}{2} + \frac{0{,}0625}{24} = 0{,}877604$, přesně $\cos 0{,}5 = 0{,}877583$.

> [!obrazek] Částečné součty řady pro kosinus
> ![[ma122-kosinus.png]]
> *Černá je $\cos x$ na $[-\pi; \pi]$, čárkované jsou částečné součty $\sum_{k=0}^{N}\frac{(-1)^k}{(2k)!}x^{2k}$: červená $N = 2$, oranžová $N = 3$, modrá $N = 4$. Uprostřed sedí všechny, chyba roste ke krajům; pro $N = 4$ je aproximace na celém intervalu dobrá.*

> [!pozor] Index v rekurenci
> Z $a_nn(n - 1) + a_{n-2} = 0$ vychází $a_n = -\frac{a_{n-2}}{n(n - 1)}$, ne $n(n + 1)$. Kontrola: $a_2 = -\frac{a_0}{2\cdot 1} = -\frac{1}{2}$.

## §3 Proč diferenciální rovnice · handout 12A, slajd 2

Dynamiku naprosté většiny jevů lze popsat diferenciálními rovnicemi a ty mohou být velmi složité: Einsteinovy rovnice obecné relativity jsou soustava šestnácti parciálních diferenciálních rovnic. Začneme proto zlehka, lineárními obyčejnými rovnicemi a jejich soustavami.

> [!definice] Definice (diferenciální rovnice, neformálně)
> **Diferenciální rovnice** je rovnice, ve které je neznámou funkce $x(t)$ a která svazuje hodnoty $x(t)$ s hodnotami jejích derivací $\dot x(t), \ddot x(t), \dots$ (případně s $t$). **Řešením** je funkce, která po dosazení rovnici splňuje na zadaném intervalu. **Řád** rovnice je nejvyšší derivace, která v ní vystupuje. Rovnice je **obyčejná**, když v ní jsou derivace funkce jedné proměnné; **parciální**, když jde o funkci více proměnných a její parciální derivace. Předepsané hodnoty v počátečním čase $t_0$ ($x(t_0)$, případně $\dot x(t_0), \dots$) jsou **počáteční podmínky**.

^def-diferencialni-rovnice

> [!lidsky] Lidsky
> Obyčejná rovnice hledá neznámé číslo, diferenciální rovnice hledá neznámou funkci. Typicky říká, jak rychle se něco mění podle toho, v jakém je to stavu: „káva chladne tím rychleji, čím je teplejší“. Počáteční podmínka řekne, odkud vývoj začíná; bez ní je řešení obvykle nekonečně mnoho.

> [!example] Příklad
> $\dot x(t) = x(t)$ je obyčejná rovnice 1. řádu. Řešením je každá funkce $x(t) = Ce^t$; podmínka $x(7) = -15$ vybere $u(t) = -15e^{t-7}$: opravdu $\dot u(t) = -15e^{t-7} = u(t)$ a $u(7) = -15e^0 = -15$. Rovnice $\ddot y + y = 0$ z §2 je 2. řádu a potřebuje dvě počáteční podmínky. Nepříklad: $x(t)^2 + t = 1$ není diferenciální rovnice, nevystupuje v ní žádná derivace.

> [!navic] Značení
> Derivace podle času se značí tečkou: $\dot x = \frac{\mathrm{d}x}{\mathrm{d}t}$, $\ddot x = \frac{\mathrm{d}^2x}{\mathrm{d}t^2}$. Konvence je převzatá z fyziky a od handoutu 12B se používá běžně.

## §4 Prokrastinace s hyperbolickým tlakem · slajdy 3–11

**Situace:** úkol je zadán v čase $T_0$ a má deadline v čase $T_1 > T_0$. Pozorování: rychlost práce na úkolu je nepřímo úměrná času, který zbývá do deadline. $W(t)$ je kumulativní množství vykonané práce v čase $t$.

**Naivní model:** $\dot W(t) = \frac{1}{T_1 - t}$, $W(T_0) = 0$, pro $T_0 \le t < T_1$. Pravá strana nezávisí na $W$, takže stačí integrovat:
$$
W(t) = \int_{T_0}^{t}\frac{1}{T_1 - s}\,\mathrm{d}s = \big[-\ln(T_1 - s)\big]_{T_0}^{t} = \ln\frac{T_1 - T_0}{T_1 - t}.
$$
Jenže $\lim_{t\to T_1^-}W(t) = +\infty$: do deadline bychom vykonali nekonečně mnoho práce. Model je nerealistický.

> [!definice] Definice (vylepšený model prokrastinace) · slajd 5
> Pro $t \in [T_0; T_1]$ má kumulativní množství vykonané práce $W(t)$ splňovat
> $$
> \dot W(t) = \frac{K}{(T_1 - t) + \alpha},\qquad W(T_0) = 0,
> $$
> kde **$\alpha > 0$ je míra ignorace deadline** (malé $\alpha$ = vysoká prokrastinace) a **$K > 0$ je vnímaná náročnost úkolu** (velké $K$ = úkol vnímáme jako těžký). Řešení je
> $$
> W(t) = \int_{T_0}^{t}\frac{K}{(T_1 - s) + \alpha}\,\mathrm{d}s = K\ln\frac{T_1 - T_0 + \alpha}{T_1 - t + \alpha}.
> $$

^def-model-prokrastinace

> [!lidsky] Lidsky
> Člověk pracuje tím rychleji, čím blíž je deadline, ale díky $\alpha$ ve jmenovateli rychlost u deadline nevyletí do nekonečna. Malé $\alpha$ znamená, že až do poslední chvíle skoro nic neděláš a pak prudce zrychlíš; velké $\alpha$ znamená rovnoměrnější práci. Velké $K$ celou křivku natáhne nahoru.

> [!example] Příklad
> $T_0 = 0$, $T_1 = 10$ dní, $K = 2$, $\alpha = 1$: $W(t) = 2\ln\frac{11}{11 - t}$. Po 5 dnech $W(5) = 2\ln\frac{11}{6} \approx 1{,}21$, v deadline $W(10) = 2\ln 11 \approx 4{,}80$, konečné číslo. Naivní model by v $t = 9{,}99$ dával $\ln 1000 \approx 6{,}91$ a dál neomezeně rostl.

> [!obrazek] Naivní a vylepšený model
> ![[ma122-prokrastinace.png]]
> *Vlevo: červená je naivní model $\ln\frac{10}{10 - t}$, který u deadline $T_1 = 10$ (šedá tečkovaná) utíká do nekonečna; modrá je vylepšený model s $K = 2$, $\alpha = 1$, který končí v konečné hodnotě. Vpravo vliv $\alpha$ při $K = 2$: červená $\alpha = 0{,}3$ (silná prokrastinace, prudký konec), modrá $\alpha = 1$, zelená $\alpha = 5$ (skoro rovnoměrná práce).*

> [!definice] Definice (panic point) · slajd 9
> Ať $V_{max} > 0$ je maximální pracovní kapacita. **Panic point** je čas $t_{panic}$, kdy $W(t_{panic}) = V_{max}$; od něj je potřebné množství práce vyšší, než zvládneme, a úkol nestihneme. Z rovnice $K\ln\frac{T_1 - T_0 + \alpha}{T_1 - t_{panic} + \alpha} = V_{max}$ plyne
> $$
> t_{panic} = T_1 + \alpha - (T_1 - T_0 + \alpha)\,e^{-V_{max}/K}.
> $$

^def-panic-point

> [!lidsky] Lidsky
> Je to okamžik, kdy si uvědomíš, že to už nedáš. Panikaříš dřív, když je úkol náročnější (větší $K$), a později, když máš větší kapacitu (větší $V_{max}$) nebo méně ignoruješ deadline (větší $\alpha$). Ideál je $t_{panic} = T_1$, což nastane přesně pro $\alpha(e^{V_{max}/K} - 1) = T_1 - T_0$: prokrastinaci lze „naplánovat“. Obvyklé varování před aplikací matematických modelů na reálné situace platí.

> [!example] Příklad
> $T_0 = 0$, $T_1 = 10$, $K = 2$, $\alpha = 1$, $V_{max} = 4$: $t_{panic} = 11 - 11e^{-2} \approx 11 - 1{,}489 = 9{,}51$ dne, tedy asi půl dne před deadline. Ideální $\alpha$ pro tyto $K$ a $V_{max}$ je $\frac{10}{e^2 - 1} \approx 1{,}57$. Nepříklad: s $V_{max} = 5 > W(T_1) \approx 4{,}80$ panic point v $[T_0; T_1]$ vůbec nenastane.

> [!obrazek] Panic point
> ![[ma122-panic.png]]
> *Modrá je $W(t) = 2\ln\frac{11}{11 - t}$, oranžová čárkovaná kapacita $V_{max} = 4$. Červený bod a svislice ukazují $t_{panic} \approx 9{,}51$, kde křivka práce kapacitu protne.*

> [!navic] Dvě ponaučení · slajd 11
> (1) Chceme-li studovat vývoj čehokoli v čase, přirozeně začneme pracovat s derivacemi. (2) První model bývá tak naivní, že popisuje systém nerealisticky a je potřeba ho upravit. Model prokrastinace šel vyřešit pouhou integrací, protože pravá strana nezávisí na $W$. U složitějších problémů to nepůjde, a proto je potřeba teorie.

## §5 Chladnoucí káva a Newtonův zákon · slajdy 12–15

**Problém:** do místnosti s teplotou $20\,°\mathrm{C}$ přineseme hrnek kávy o teplotě $90\,°\mathrm{C}$. Ideální teplota k pití je $58\,°\mathrm{C}$. Za jak dlouho začít pít? Problém zní fyzikálně, takže se vyplatí zeptat fyziky; stačí ho umět srozumitelně zformulovat.

> [!definice] Definice (Newtonův zákon ochlazování, 1701) · slajd 13
> Teplota $T(t)$ tělesa v prostředí o stálé teplotě $T_{env}$ se pro $t \ge 0$ řídí rovnicí
> $$
> \dot T(t) = -k\cdot\big(T(t) - T_{env}\big),\qquad T(0) = T_0,
> $$
> kde $k > 0$ je konstanta tepelné vodivosti (rychlost chladnutí; poměr schopnosti teplo odevzdávat a schopnosti ho uchovat), rozměr $\mathrm{min}^{-1}$. Řešení je
> $$
> T(t) = (T_0 - T_{env})\,e^{-kt} + T_{env}.
> $$

^def-newtonuv-zakon

> [!lidsky] Lidsky
> Čím větší je rozdíl teplot, tím rychleji se vyrovnává. Rozdíl $T - T_{env}$ proto klesá exponenciálně a teplota se asymptoticky blíží teplotě okolí, nikdy ji ale nepřekročí. Řešení se zatím „uhodlo“ a ověřilo dosazením: $\dot T = -k(T_0 - T_{env})e^{-kt} = -k(T - T_{env})$ a $T(0) = T_0$. Technika výpočtu přijde v handoutu 12B.

> [!example] Příklad · slajd 14
> Standardní hrnek má $k = 0{,}04\ \mathrm{min}^{-1}$, $T_0 = 90$, $T_{env} = 20$, takže $T(t) = 70e^{-0{,}04t} + 20$. Z $58 = 70e^{-0{,}04t} + 20$ plyne $e^{-0{,}04t} = \frac{38}{70}$ a $t = 25\ln\frac{70}{38} \approx 15{,}3$ minuty.

> [!obrazek] Chladnoucí káva
> ![[ma122-kava.png]]
> *Modrá je teplota kávy $T(t) = 70e^{-0{,}04t} + 20$, šedá tečkovaná teplota místnosti $20\,°\mathrm{C}$, ke které se křivka blíží. Oranžová čárkovaná je ideálních $58\,°\mathrm{C}$; červený bod ukazuje okamžik $t \approx 15{,}3$ min.*

> [!pozor] Jednotky
> Ve fyzice má všechno jednotky. $\dot T$ má rozměr °C/min, $T - T_{env}$ má °C, takže $k$ musí mít rozměr $\mathrm{min}^{-1}$. S $k$ v $\mathrm{s}^{-1}$ a časem v minutách vyjde nesmysl.

> [!navic] Zlaté pravidlo: co funguje jinde, funguje i tady · slajd 15
> Stejná rovnice popisuje vychládání těla po smrti v soudním lékařství (algor mortis) a v počítačových hrách tepelnou stopu pneumatik a hlavní v termovizi, adaptaci oka při výstupu z jeskyně na světlo, kameru, která se k postavě postupně přitahuje, nebo tuhnoucí lávu a tající led.

## §6 Bob, který nechce tančit: závaží na pružině · slajdy 16–19

Alice periodicky vyzývá Boba k tanci, Bob sedí u piva jako balvan. Na první pohled sociologie, ale vlastně fyzika: balvan je potřeba periodicky rozhýbat. To fyzici studovali.

> [!definice] Definice (model závaží na pružině) · slajdy 17–18
> Výchylka $y(t)$ závaží z rovnovážné polohy se řídí rovnicí 2. řádu
> $$
> m\,\ddot y(t) + c\,\dot y(t) + k\,y(t) = F_0\cos(\omega t),\qquad y(t_0) = y_0,\ \dot y(t_0) = y_1,
> $$
> kde **$m > 0$ je hmotnost**, **$c \ge 0$ tlumicí faktor** (brzdí úměrně rychlosti), **$k > 0$ elasticita pružiny**, **$F_0$ amplituda a $\omega$ frekvence vnější síly**. Bez vnějších vlivů a tlumení ($c = 0$, $F_0 = 0$) je to $m\ddot y + ky = 0$. Vše plyne z Newtonových pohybových zákonů a Hookeova zákona.

^def-model-pruzina

> [!lidsky] Lidsky
> Pružina táhne závaží zpět ($-ky$), tření ho brzdí ($-c\dot y$), vnější síla ho periodicky postrkuje. Pro Boba: $m$ je sociální setrvačnost (neochota měnit klid), $c$ sociální viskozita (stud jít tančit), $k$ sociální rigidita (síla, která ho vrací ke stolu), $F_0$ naléhavost Aliciny výzvy a $\omega$ to, jak často ho vyzývá.

> [!example] Příklad
> $m = 1$, $k = 4$, $c = 0$, $F_0 = 0$, $y(0) = 1$, $\dot y(0) = 0$: řešením je $y(t) = \cos 2t$, protože $\ddot y = -4\cos 2t = -4y$. Závaží kmitá navždy s periodou $\pi$. S tlumením $c = 0{,}5$ a buzením $F_0 = 1$, $\omega = 1{,}5$ vlastní kmity utlumí a zbude kmitání v rytmu Aliciny výzvy; tvar takového řešení zatím hádat neumíme.

> [!obrazek] Pružina bez buzení a s buzením
> ![[ma122-pruzina.png]]
> *Modrá je $y(t) = \cos 2t$ pro $m = 1$, $k = 4$ bez tlumení a buzení. Oranžová je numerické řešení s tlumením $c = 0{,}5$ a buzením $\cos(1{,}5t)$ ze stejného počátku: po krátkém přechodu se ustálí na kmitání s frekvencí vnější síly $\omega = 1{,}5$.*

## §7 Romeo a Julie: soustava rovnic · slajdy 20–23

Intenzitu vztahu Romea k Julii v čase $t$ označíme $R(t)$, Julie k Romeovi $J(t)$; $t_0$ je osudové setkání. Zkusíme nejjednodušší, lineární závislost.

> [!definice] Definice (lineární model Romea a Julie) · slajd 21
> Pro $t \ge t_0$ se $R(t)$ a $J(t)$ řídí soustavou
> $$
> \dot R(t) = aR(t) + bJ(t),\quad \dot J(t) = cR(t) + dJ(t),\qquad R(t_0) = R_0,\ J(t_0) = J_0,
> $$
> kde konstanty $a, b, c, d$ reprezentují romantický styl obou. Maticově
> $$
> \begin{pmatrix}\dot R(t)\\ \dot J(t)\end{pmatrix} = \begin{pmatrix}a & b\\ c & d\end{pmatrix}\cdot\begin{pmatrix}R(t)\\ J(t)\end{pmatrix},\qquad \begin{pmatrix}R(t_0)\\ J(t_0)\end{pmatrix} = \begin{pmatrix}R_0\\ J_0\end{pmatrix}.
> $$

^def-model-romeo

> [!lidsky] Lidsky
> Rychlost, jakou se mění Romeův cit, závisí na jeho vlastním citu ($a$: jak ho živí sám sebe) a na Juliině citu ($b$: jak reaguje na ni). Totéž pro Julii s $c$ a $d$. Dvě neznámé funkce, které se navzájem ovlivňují, jsou soustava a zapisuje se [[matice|maticí]]. Vývoj vztahu tedy určují vlastnosti matice $\begin{pmatrix}a & b\\ c & d\end{pmatrix}$; jak přesně, ukážou další přednášky.

> [!example] Příklad
> $a = d = 0$, $b = 1$, $c = -1$ (Romea Juliin cit povzbuzuje, Julii Romeův cit odrazuje), $R(0) = 1$, $J(0) = 0$. Řešením je $R(t) = \cos t$, $J(t) = -\sin t$: $\dot R = -\sin t = J$ a $\dot J = -\cos t = -R$. Vztah se donekonečna točí v kruhu: láska, nejistota, chlad, zase láska.

> [!obrazek] Nekonečný cyklus lásky
> ![[ma122-romeo.png]]
> *Vlevo modrá $R(t) = \cos t$ a oranžová $J(t) = -\sin t$, posunuté o čtvrt periody. Vpravo totéž v rovině $(R; J)$: zelená kružnice se proběhne po směru hodinových ručiček (šipka) z červeného počátečního bodu $(1; 0)$. Takový obrázek se nazývá fázový portrét.*

> [!navic] Naivní klasifikace stylů · slajd 22
> Handout klade otázky, na které odpoví teorie: horlivý Romeo ($a > 0$, $b > 0$) a zdrženlivá Julie ($c < 0$, $d > 0$); romantické kopie ($b = c$, $a = d$): nekonečná nuda, nebo nekonečné štěstí?; Romeo jako necitlivý robot ($a = b = 0$, pak $R$ je konstantní). Hlavní otázky: dávají takové klasifikace smysl a umíme inteligentně zakreslit vývoj $R(t)$ a $J(t)$? Další přednášky vybudují základy teorie lineárních obyčejných rovnic a jejich soustav (handouty 12B a 13A).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč se při derivování mocninné řady člen po členu nezmění poloměr konvergence?
> Podle Cauchyho–Hadamardova vzorce rozhoduje $\lim\sqrt[n]{\vert a_n\vert}$. Derivovaná řada má koeficienty $na_n$ a **$\sqrt[n]{n\vert a_n\vert} = \sqrt[n]{n}\cdot\sqrt[n]{\vert a_n\vert}$, kde $\sqrt[n]{n} \to 1$**, takže limita i $R$ zůstanou stejné. U integrace totéž s $\frac{1}{n + 1}$.

> [!karta|02]- Proč derivování řady člen po členu vyžaduje větu a nedá se brát jako samozřejmost?
> Derivace i součet řady jsou limity, derivovat řadu člen po členu znamená **prohodit pořadí dvou limit**, a to obecně nejde. U mocninných řad to věta dovoluje **uvnitř** intervalu konvergence $(p - R; p + R)$.

> [!karta|03]- Co znamená postup „happy-go-lucky“ u řešení $f'' + f = 0$ řadou a co se pak musí zpětně ověřit?
> Počítáme bezstarostně, jako by $f = \sum a_nx^n$ šlo derivovat člen po členu, a najdeme koeficienty. Zpětně je nutné ověřit, že **vzniklá řada má kladný poloměr konvergence** (zde $R = +\infty$); pak věta o derivování zaručí, že všechny kroky platily.

> [!karta|04]- Proč z $\sum_{n \ge 0}\big((n + 2)(n + 1)a_{n+2} + a_n\big)x^n = 0$ plyne, že každý koeficient je nulový?
> Mocninná řada, která je na okolí bodu identicky nulová, má **všechny koeficienty nulové**: koeficient u $x^n$ je $\frac{g^{(n)}(0)}{n!}$ a všechny derivace nulové funkce jsou $0$. Proto $(n + 2)(n + 1)a_{n+2} + a_n = 0$ pro každé $n$.

> [!karta|05]- Proč je naivní model prokrastinace $\dot W = \frac{1}{T_1 - t}$ nerealistický a jak to opraví parametr $\alpha$?
> Řešení $W(t) = \ln\frac{T_1 - T_0}{T_1 - t}$ jde pro $t \to T_1^-$ do **$+\infty$**: do deadline by vznikla nekonečná práce. Ve vylepšeném modelu je jmenovatel $(T_1 - t) + \alpha \ge \alpha > 0$, rychlost práce je omezená a **$W(T_1) = K\ln\frac{T_1 - T_0 + \alpha}{\alpha}$ je konečné**.

> [!karta|06]- Jak se posune $t_{panic}$, když vzroste $K$, $V_{max}$, nebo $\alpha$?
> $t_{panic} = T_1 + \alpha - (T_1 - T_0 + \alpha)e^{-V_{max}/K}$. Větší $K$ zvětší $e^{-V_{max}/K}$, panic **přijde dřív**; větší $V_{max}$ ho **oddálí**; větší $\alpha$ ho také **oddálí** (derivace podle $\alpha$ je $1 - e^{-V_{max}/K} > 0$).

> [!karta|07]- Proč šel model prokrastinace vyřešit pouhou integrací, ale Newtonův zákon nebo pružina už ne?
> V modelu prokrastinace **pravá strana závisí jen na $t$**, ne na $W$, takže $W$ je primitivní funkce ke známé funkci. U Newtonova zákona i pružiny **pravá strana obsahuje hledanou funkci** ($T$, $y$, $\dot y$), integrovat není co a je potřeba teorie (variace konstant, handout 12B).

> [!karta|08]- Ověř, že $T(t) = (T_0 - T_{env})e^{-kt} + T_{env}$ řeší Newtonův zákon ochlazování. Co se děje pro $t \to +\infty$?
> $\dot T(t) = -k(T_0 - T_{env})e^{-kt} = -k\big(T(t) - T_{env}\big)$ a $T(0) = T_0 - T_{env} + T_{env} = T_0$. Pro $t \to +\infty$ je $e^{-kt} \to 0$, takže **$T(t) \to T_{env}$**: těleso se blíží teplotě okolí.

> [!karta|09]- Proč má konstanta $k$ v Newtonově zákoně ochlazování rozměr $1/\text{čas}$?
> Levá strana $\dot T$ má rozměr **teplota/čas**, na pravé stojí $k\cdot(T - T_{env})$ s rozměrem $[k]\cdot$teplota. Obě strany musí mít stejný rozměr, takže **$[k] = 1/\text{čas}$**, např. $\mathrm{min}^{-1}$.

> [!karta|10]- Co znamenají jednotlivé členy rovnice $m\ddot y + c\dot y + ky = F_0\cos(\omega t)$ a jakého je řádu?
> $m\ddot y$ setrvačnost (hmotnost krát zrychlení), $c\dot y$ **tlumení úměrné rychlosti**, $ky$ **vratná síla pružiny**, $F_0\cos(\omega t)$ **periodická vnější síla**. Nejvyšší derivace je $\ddot y$, takže je to rovnice **2. řádu** a potřebuje dvě počáteční podmínky ($y(t_0)$ a $\dot y(t_0)$).

> [!karta|11]- Proč se model Romea a Julie zapisuje maticí a co určuje vývoj vztahu?
> Jde o **soustavu dvou lineárních rovnic**, kde $\dot R$ i $\dot J$ jsou lineární kombinace $R$ a $J$: $\dot{\mathbf{x}} = A\mathbf{x}$ pro $\mathbf{x} = (R; J)^T$. Vývoj určují **vlastnosti matice $A = \begin{pmatrix}a & b\\ c & d\end{pmatrix}$** (romantické styly) a počáteční podmínky.

### Příklady na procvičení

> [!priklad|12]- Ukaž, že $u(t) = 3e^{2(t-1)}$ je řešením rovnice $\dot x(t) = 2x(t)$ s počáteční podmínkou $x(1) = 3$.
> $u$ má derivaci na celém $\mathbb{R}$ a podle věty o derivaci složené funkce $\dot u(t) = 3\cdot 2e^{2(t-1)} = 2u(t)$ pro všechna $t$. Dále $u(1) = 3e^0 = 3$. **Funkce $u$ splňuje rovnici i počáteční podmínku, je to tedy řešení.**

> [!priklad|13]- Káva má $80\,°\mathrm{C}$, místnost $22\,°\mathrm{C}$, $k = 0{,}04\ \mathrm{min}^{-1}$. Kdy bude mít kávu $50\,°\mathrm{C}$?
> $T(t) = 58e^{-0{,}04t} + 22$. Z $50 = 58e^{-0{,}04t} + 22$ plyne $e^{-0{,}04t} = \frac{28}{58}$, tedy $t = 25\ln\frac{58}{28} \approx$ **$18{,}2$ minuty**.

> [!priklad|14]- Model prokrastinace s $T_0 = 0$, $T_1 = 10$ dní, $K = 2$, $\alpha = 1$, $V_{max} = 4$: kdy nastane panic point a jaké $\alpha$ by bylo ideální?
> $t_{panic} = 11 - 11e^{-2} \approx$ **$9{,}51$ dne**. Ideál $t_{panic} = T_1$ nastane pro $\alpha(e^{V_{max}/K} - 1) = T_1 - T_0$, tj. $\alpha = \frac{10}{e^2 - 1} \approx$ **$1{,}57$**.

> [!priklad|15]- Najdi řadou řešení $f'' + f = 0$, $f(0) = 0$, $f'(0) = 1$.
> Rekurence $a_{n+2} = -\frac{a_n}{(n + 2)(n + 1)}$, teď $a_0 = 0$, $a_1 = 1$. Sudé koeficienty jsou nulové, $a_3 = -\frac{1}{3!}$, $a_5 = \frac{1}{5!}$, … **$f(x) = \sum_{k \ge 0}\frac{(-1)^k}{(2k + 1)!}x^{2k+1} = \sin x$**, poloměr $R = +\infty$.

> [!priklad|16]- Z $\frac{1}{1 - x} = \sum_{n \ge 0}x^n$ odvoď mocninnou řadu pro $\frac{1}{(1 - x)^2}$ a sečti $\sum_{n \ge 1}\frac{n}{2^{n-1}}$.
> Derivace člen po členu pro $\vert x\vert < 1$: **$\frac{1}{(1 - x)^2} = \sum_{n \ge 1}nx^{n-1}$**, poloměr opět $1$. Pro $x = \frac{1}{2}$: $\sum\frac{n}{2^{n-1}} = \frac{1}{(1/2)^2} =$ **$4$**.

> [!priklad|17]- Integrací geometrické řady najdi řadu pro $-\ln(1 - x)$ a vyjádři $\ln 2$ jako řadu.
> Pro $\vert x\vert < 1$: $\int_0^x\frac{\mathrm{d}s}{1 - s} = -\ln(1 - x) = \sum_{n \ge 0}\frac{x^{n+1}}{n + 1}$. Pro $x = \frac{1}{2}$ je $-\ln\frac{1}{2} = \ln 2$, tedy **$\ln 2 = \sum_{n \ge 1}\frac{1}{n\,2^n}$** $\approx 0{,}6931$.

> [!priklad|18]- Ověř, že $R(t) = \cos t$, $J(t) = -\sin t$ řeší soustavu $\dot R = J$, $\dot J = -R$, $R(0) = 1$, $J(0) = 0$, a zapiš ji maticově.
> $\dot R = -\sin t = J$, $\dot J = -\cos t = -R$, $R(0) = 1$, $J(0) = 0$. **Maticově $\begin{pmatrix}\dot R\\ \dot J\end{pmatrix} = \begin{pmatrix}0 & 1\\ -1 & 0\end{pmatrix}\begin{pmatrix}R\\ J\end{pmatrix}$**, tj. $a = d = 0$, $b = 1$, $c = -1$.

> [!priklad|19]- Ověř, že $y(t) = \cos 2t$ řeší $\ddot y + 4y = 0$, $y(0) = 1$, $\dot y(0) = 0$. Co to znamená pro závaží na pružině?
> $\dot y = -2\sin 2t$, $\ddot y = -4\cos 2t = -4y$, $y(0) = 1$, $\dot y(0) = 0$. **Je to řešení.** Pro $m = 1$, $k = 4$ bez tlumení a buzení závaží **kmitá navždy s amplitudou $1$ a periodou $\pi$**.

---
← [[MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady|9. 12. 2026 Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady]] · [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant|16. 12. 2026 Lineární diferenciální rovnice 1. řádu a variace konstant]] →

---
predmet: MA1
prednaska: 21
datum: 2026-12-09
zdroj: "handout 11A, slajdy 8–15; handout 11B, slajdy 1–9"
tags: [prednaska, MA1]
---

# MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady

*Přednáška 21 · středa 9. 12. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 11A ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout11a.pdf) · [handout 11B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout11b.pdf)

Témata: `desetinný rozvoj` `0,999… = 1` `Cauchyho kondenzační test` `kondenzovaná řada` `alternující řada` `Leibnizův test` `absolutní konvergence` `neabsolutní konvergence` `∑ (−1)ⁿ/n` `absolutní ⇒ konvergence` `záměna pořadí limit` `eˣ jako řada` `mocninná řada` `poloměr konvergence` `R = 1/L` `krajní body`

V [[MA1 20 – Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test|MA1 20]] jsme dokončili intrinsické testy pro [[řada s nezápornými členy|řady s nezápornými členy]] (podílový a odmocninový). Dnes přibudou dva testy, které handout uvádí bez důkazu: kondenzační (pro nerostoucí členy) a Leibnizův (pro střídající se znaménka). Pak přejdeme k řadám s obecnými členy, kde rozhoduje rozdíl mezi absolutní a neabsolutní konvergencí. Ve druhé části se členy řady stanou funkcemi $x$: vznikne mocninná řada, exponenciála jako „Taylorův polynom nekonečného stupně“ a poloměr konvergence.

## §0 Přehled na jedné stránce

| pojem / věta | předpoklady | závěr | typické použití |
| --- | --- | --- | --- |
| desetinný rozvoj | $0 \le a_n \le 9$ | $0{,}a_1a_2\ldots = \sum\frac{a_n}{10^n} \in [0; 1]$ | $0{,}999\ldots = 1$ |
| Cauchyho kondenzační test | $a_1 \ge a_2 \ge \dots \ge 0$ | $\sum a_n$ konv. $\Leftrightarrow$ $\sum 2^ka_{2^k}$ konv. | $\frac{1}{n^p}$, $\frac{1}{n\ln n}$ |
| alternující řada | $a_n \ge 0$ | $\sum(-1)^na_n$, znaménka se střídají | $1 - \frac{1}{2} + \frac{1}{3} - \dots$ |
| Leibnizův test | $a_n \ge a_{n+1} \ge 0$ od $n_0$ | $\sum(-1)^na_n$ konv. $\Leftrightarrow$ $a_n \to 0$ | $\sum\frac{(-1)^n}{n}$ |
| absolutní konvergence | — | $\sum\vert a_n\vert$ konverguje | $\sum\frac{(-1)^n}{n^2}$ |
| neabsolutní konvergence | — | $\sum a_n$ konv., $\sum\vert a_n\vert$ div. | $\sum\frac{(-1)^n}{n}$ |
| absolutní ⇒ konvergence | $\sum\vert a_n\vert$ konv. | $\sum a_n$ konv. | $\sum\frac{\sin n}{n^2}$ |
| záměna pořadí limit | — | obecně nelze | $\frac{n}{n + m}$: $0 \ne 1$ |
| exponenciální řada | $x \in \mathbb{R}$ | $\sum\frac{x^n}{n!}$ konv. absolutně, součet $e^x$ | výpočet $e^x$ |
| mocninná řada | $p \in \mathbb{R}$, $(a_n)$ | $\sum a_n(x - p)^n$ | „nekonečný polynom“ |
| základní věta o mocninných řadách | — | $\vert x - p\vert < R$ abs. konv., $> R$ div., $= R$ nevíme | obor konvergence |
| Cauchyho–Hadamardův vzorec | $\lim\sqrt[n]{\vert a_n\vert} = L$ | $R = \frac{1}{L}$, pro $L = 0$ je $R = +\infty$ | výpočet $R$ |

## §1 Desetinný rozvoj

Teorie řad zpětně ospravedlňuje obyčejná desetinná čísla.

> [!definice] Definice (desetinný rozvoj) · slajd 8
> Buď $(a_n)_{n \ge 1}$ posloupnost číslic, $0 \le a_n \le 9$. **Desetinný rozvoj** $0{,}a_1a_2a_3\ldots$ je jiný zápis součtu řady
> $$
> 0{,}a_1a_2a_3\ldots = \sum_{n=1}^{+\infty}\frac{a_n}{10^n}.
> $$
> Řada vždy konverguje a její součet $S$ leží v $[0; 1]$. Obráceně každé $S \in [0; 1]$ má desetinný rozvoj, ne nutně jediný. Stejně se zavádí **rozvoj v bázi** $b \ge 2$: $\sum_{n \ge 1}\frac{a_n}{b^n}$ s $0 \le a_n \le b - 1$.

^def-desetinny-rozvoj

> [!lidsky] Lidsky
> Nekonečné desetinné číslo není „číslo s nekonečně mnoha ciframi“, ale součet řady: první cifra počítá desetiny, druhá setiny a tak dál. Řada konverguje, protože má nezáporné členy a [[geometrická řada|geometrickou]] majorantu $\sum\frac{9}{10^n} = 1$ ([[srovnávací test]]).

> [!example] Příklad
> $0{,}999\ldots = \sum_{n=1}^{+\infty}\frac{9}{10^n} = \frac{9/10}{1 - 1/10} = 1$, takže číslo $1$ má dva rozvoje, $1{,}000\ldots$ a $0{,}999\ldots$ Podobně $0{,}1666\ldots = \frac{1}{10} + \sum_{n=2}^{+\infty}\frac{6}{10^n} = \frac{1}{10} + \frac{6/100}{9/10} = \frac{1}{10} + \frac{1}{15} = \frac{1}{6}$. Ve dvojkové soustavě $0{,}111\ldots_2 = \sum_{n \ge 1}\frac{1}{2^n} = 1$.

> [!pozor] $0{,}999\ldots = 1$ přesně
> Nejde o „skoro jedničku“. Částečný součet s $k$ devítkami je $1 - 10^{-k}$ a součet řady je limita částečných součtů, tedy přesně $1$.

## §2 Řady s nerostoucími členy: kondenzační test

> [!veta] Věta (Cauchyho kondenzační test) · slajd 9
> ==Buď $a_1 \ge a_2 \ge \dots \ge 0$.== Pak **[[nekonečná řada|řada]] $\sum_{n=1}^{+\infty}a_n$ konverguje, právě když konverguje řada $\sum_{k=0}^{+\infty}2^k\,a_{2^k}$** (tzv. **kondenzovaná řada**).
> > [!note]- Myšlenka důkazu (handout důkaz neuvádí)
> > Rozdělíme indexy do bloků $B_k = \{2^k, \dots, 2^{k+1} - 1\}$, blok $B_k$ má $2^k$ členů. Členy nerostou, takže v bloku je největší $a_{2^k}$ a každý člen je aspoň $a_{2^{k+1}}$:
> > $$
> > 2^ka_{2^{k+1}} \le \sum_{n \in B_k}a_n \le 2^ka_{2^k}.
> > $$
> > Sečtením přes všechna $k \ge 0$ vyjde $\frac{1}{2}\sum_{k \ge 1}2^ka_{2^k} \le \sum_{n \ge 1}a_n \le \sum_{k \ge 0}2^ka_{2^k}$. Pravá nerovnost dává konvergentní majorantu, levá divergentní minorantu; zbytek obstará [[srovnávací test]].

^veta-kondenzacni-test

> [!lidsky] Lidsky
> Místo všech členů stačí sledovat členy na místech $1, 2, 4, 8, 16, \dots$, každý vynásobený délkou bloku, který zastupuje. Řada se „zhustí“ na mnohem řidší řadu, která se často pozná na první pohled (bývá geometrická). Je to diskrétní obdoba [[věta o substituci v určitém integrálu|substituce]] $s = \varphi(k) = 2^k$: rozdíl $\varphi(k + 1) - \varphi(k) = 2^k$ hraje roli $\varphi'(t)$ ve vzorci $\int f(\varphi(t))\varphi'(t)\,\mathrm{d}t = \int f(s)\,\mathrm{d}s$, a $a_{2^k}$ roli $f(\varphi(k))$.

> [!example] Příklad
> **[[p-řada|p-řady]]:** pro $a_n = \frac{1}{n^p}$, $p > 0$, je $2^ka_{2^k} = \frac{2^k}{2^{kp}} = (2^{1-p})^k$, geometrická řada s kvocientem $2^{1-p}$. Konverguje, právě když $2^{1-p} < 1$, tj. $p > 1$: [[věta o testovacích p-řadách]] bez integrálu. **$\sum_{n \ge 2}\frac{1}{n\ln n}$:** $2^ka_{2^k} = \frac{2^k}{2^k\cdot k\ln 2} = \frac{1}{\ln 2}\cdot\frac{1}{k}$, kondenzovaná řada je násobek [[harmonická řada|harmonické]], tedy **diverguje**, i když $\frac{1}{n\ln n}$ klesá k nule rychleji než $\frac{1}{n}$.

> [!obrazek] Bloky harmonické řady
> ![[ma121-kondenzace.png]]
> *Sloupce jsou členy $a_n = \frac{1}{n}$, bloky $B_k = \{2^k, \dots, 2^{k+1} - 1\}$ jsou střídavě modré a oranžové. Červená čárkovaná úroveň je první člen bloku $a_{2^k}$, zelená $a_{2^{k+1}}$. Každý blok má $2^k$ členů mezi těmito úrovněmi, takže jeho součet leží mezi $2^ka_{2^{k+1}} = \frac{1}{2}$ a $2^ka_{2^k} = 1$. Nekonečně mnoho bloků se součtem aspoň $\frac{1}{2}$ dává divergenci.*

> [!pozor] Bez monotonie test neplatí
> Pro $a_n = \frac{1}{n}$, je-li $n$ mocnina dvojky, a $a_n = 0$ jinak je $\sum a_n = \sum_k\frac{1}{2^k} = 2$, ale kondenzovaná řada $\sum 2^k\cdot\frac{1}{2^k} = \sum 1$ diverguje. Členy nejsou nerostoucí, takže věta se použít nesmí.

> [!navic] Zobecnění
> Mocniny dvojky nejsou podstatné: Schlömilchův test připouští i jiné rychle rostoucí posloupnosti indexů. Kondenzační test je hlavně teoretický nástroj; v praxi se k p-řadám a $\frac{1}{n\ln n}$ dostaneš i [[integrální test|integrálním testem]].

## §3 Alternující řady a Leibnizův test

> [!definice] Definice (alternující řada)
> Řada tvaru $\sum_{n=0}^{+\infty}(-1)^na_n$ (nebo $\sum(-1)^{n+1}a_n$) s $a_n \ge 0$ se nazývá **alternující**: znaménka jejích členů se pravidelně střídají.

^def-alternujici-rada

> [!lidsky] Lidsky
> Plus, minus, plus, minus. Částečné součty pak skáčou nahoru a dolů jako kyvadlo; když se skoky zmenšují k nule, kyvadlo se ustálí v jednom bodě.

> [!example] Příklad
> $\sum_{n=1}^{+\infty}\frac{(-1)^{n+1}}{n} = 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \dots$ je alternující s $a_n = \frac{1}{n}$. Nepříklad: $\sum\frac{\sin n}{n^2}$ alternující není, znaménka $\sin n$ se střídají nepravidelně ($\sin 1, \sin 2, \sin 3 > 0$, $\sin 4 < 0$).

> [!veta] Věta (Leibnizův test) · slajd 9
> ==Buď $a_n \ge a_{n+1} \ge 0$ pro všechna $n \ge n_0$.== Pak **$\sum_{n=0}^{+\infty}(-1)^na_n$ konverguje, právě když $\lim_{n\to+\infty}a_n = 0$.**
> > [!note]- Myšlenka důkazu (handout důkaz neuvádí)
> > Směr ⇒ je [[nutná podmínka konvergence řady]]. Směr ⇐ (pro $n_0 = 0$, řada $a_0 - a_1 + a_2 - \dots$): sudé částečné součty klesají, $s_{2k+2} = s_{2k} - (a_{2k+1} - a_{2k+2}) \le s_{2k}$, liché rostou, $s_{2k+1} = s_{2k-1} + (a_{2k} - a_{2k+1}) \ge s_{2k-1}$, a vždy $s_{2k+1} = s_{2k} - a_{2k+1} \le s_{2k}$. Obě posloupnosti jsou monotónní a omezené ($s_1 \le s_n \le s_0$), mají tedy limitu ([[věta o limitě monotónní posloupnosti]]). Limity se rovnají, protože $s_{2k} - s_{2k+1} = a_{2k+1} \to 0$, a pak konverguje celá $(s_k)$ ([[limita sudých a lichých členů]]).

^veta-leibnizuv-test

> [!lidsky] Lidsky
> U alternující řady s nerostoucími členy stačí, aby členy šly k nule, a řada konverguje. To je velký rozdíl proti řadám s kladnými členy, kde $a_n \to 0$ nestačí (harmonická řada). Kladné a záporné členy se navzájem vyruší. Monotonii stačí mít **od jistého $n_0$**, konečně mnoho prvních členů konvergenci nezmění.

> [!example] Příklad · slajd 10
> **(1)** $\sum_{n=1}^{+\infty}(-1)^{n+1}\frac{n}{n^2 + 10}$: funkce $f(x) = \frac{x}{x^2 + 10}$ má $f'(x) = \frac{10 - x^2}{(x^2 + 10)^2} < 0$ pro $x > \sqrt{10}$, takže $a_n = \frac{n}{n^2 + 10}$ klesají od $n_0 = 3$ ($a_3 \approx 0{,}158 > a_4 \approx 0{,}154 > \dots$, ale $a_1 \approx 0{,}091 < a_2 \approx 0{,}143$). A $a_n \to 0$, takže řada **konverguje**.
> **(2)** $\sum_{n=2}^{+\infty}(-1)^n\frac{n}{2n - 1}$: $a_n = \frac{n}{2n - 1} = \frac{1}{2} + \frac{1}{2(2n - 1)}$ klesají, ale $\lim a_n = \frac{1}{2} \ne 0$. Řada **diverguje** (už podle [[nutná podmínka konvergence řady|nutné podmínky]]).

> [!pozor] Monotonie jen od jistého indexu
> V příkladu (1) první členy rostou ($a_1 < a_2 < a_3$), Leibnizův test se přesto použije. Monotonii ověř derivací funkce $f$ s $f(n) = a_n$, nebo podílem $\frac{a_{n+1}}{a_n} \le 1$. Samotné $a_n \to 0$ bez monotonie nestačí (protipříklad je v kartičkách).

> [!obrazek] Částečné součty alternující harmonické řady
> ![[ma121-leibniz.png]]
> *Částečné součty $s_k = \sum_{n=1}^{k}\frac{(-1)^{n+1}}{n}$: modré (liché $k$) klesají, oranžové (sudé $k$) rostou a obě skupiny se z opačných stran blíží k zelené úrovni součtu $\ln 2 \approx 0{,}693$. Sousední body jsou od sebe $\frac{1}{k + 1} \to 0$.*

> [!navic] Proč je Leibnizův test „zajímavý i prakticky“: odhad chyby
> Z důkazu plyne, že součet $S$ leží vždy mezi dvěma sousedními částečnými součty, tedy $\vert S - s_k\vert \le a_{k+1}$: chyba je nejvýš první vynechaný člen. Pro $\sum\frac{(-1)^{n+1}}{n} = \ln 2$ je $s_{10} \approx 0{,}6456$ a skutečná chyba $\approx 0{,}0475 \le a_{11} = \frac{1}{11} \approx 0{,}0909$. Pro zaručenou chybu nejvýš $10^{-3}$ je potřeba sečíst $999$ členů; tahle řada konverguje pomalu.

Obecně pro každou řadu platí jen jeden směr: $\sum a_n$ konverguje $\Rightarrow$ $\lim a_n = 0$; obrácení neplatí ani pro kladné členy ($\sum\frac{1}{n}$). Leibnizův test říká, že u alternujících řad s nerostoucími $a_n$ obrácení platí.

## §4 Absolutní a neabsolutní konvergence

Pro $a_n = \frac{1}{n}$ řada $\sum\frac{(-1)^n}{n}$ podle Leibnize konverguje, ale řada absolutních hodnot $\sum\frac{1}{n}$ diverguje (slajd 11). U řad s obecnými členy se tedy $\sum a_n$ a $\sum\vert a_n\vert$ mohou chovat různě.

> [!definice] Definice · slajd 12
> Buď $\sum_{n=0}^{+\infty}a_n$ řada s libovolnými (reálnými) členy. Řekneme, že tato řada
> 1. **konverguje absolutně**, pokud konverguje řada $\sum_{n=0}^{+\infty}\vert a_n\vert$;
> 2. **konverguje neabsolutně**, pokud řada $\sum_{n=0}^{+\infty}a_n$ konverguje, ale řada $\sum_{n=0}^{+\infty}\vert a_n\vert$ diverguje.

^def-absolutni-konvergence

> [!lidsky] Lidsky
> Absolutní konvergence: řada konverguje, i když všem členům vezmeš znaménko, tedy „silou malých velikostí“. Neabsolutní konvergence: konverguje jen díky tomu, že se kladné a záporné členy vyruší; s [[absolutní hodnota|absolutními hodnotami]] by utekla do nekonečna.

> [!example] Příklad
> $\sum\frac{(-1)^n}{n^2}$ konverguje absolutně ($\sum\frac{1}{n^2}$ je konvergentní p-řada). $\sum\frac{(-1)^n}{n}$ konverguje neabsolutně ($\sum\frac{1}{n}$ diverguje). $\sum(-1)^n$ nekonverguje vůbec. Pro řadu s nezápornými členy je absolutní konvergence totéž co konvergence.

> [!veta] Věta (z absolutní konvergence plyne konvergence) · slajd 13
> ==Konverguje-li řada $\sum_{n=1}^{+\infty}a_n$ absolutně==, pak **řada $\sum_{n=1}^{+\infty}a_n$ konverguje**.
> > [!note]- Důkaz
> > Položme $b_n = a_n + \vert a_n\vert$. Pak $0 \le b_n \le 2\vert a_n\vert$ (pro $a_n \ge 0$ je $b_n = 2a_n$, pro $a_n < 0$ je $b_n = 0$). Řada $\sum 2\vert a_n\vert$ konverguje, podle [[srovnávací test|srovnávacího testu]] konverguje i $\sum b_n$. Z [[linearita řad|linearity řad]] pak konverguje
> > $$
> > \sum_{n=1}^{+\infty}a_n = \sum_{n=1}^{+\infty}b_n - \sum_{n=1}^{+\infty}\vert a_n\vert
> > $$
> > jako rozdíl dvou konvergentních řad.

^veta-absolutni-konvergence

> [!lidsky] Lidsky
> Když řada konverguje i bez pomoci rušení znamének, se znaménky to zvládne tím spíš. Prakticky: u řady s obecnými členy nejdřív zkus $\sum\vert a_n\vert$, na tu máš všechny testy pro nezáporné členy. Opačná implikace neplatí: $\sum\frac{(-1)^n}{n}$.

> [!example] Příklad · slajd 14
> $\sum_{n=1}^{+\infty}(-1)^{n+1}\frac{\sin n}{n^2}$: Leibnizův test použít nejde, čísla $\frac{\sin n}{n^2}$ nemají stálé znaménko a řada není alternující. Ale $\left\vert(-1)^{n+1}\frac{\sin n}{n^2}\right\vert \le \frac{1}{n^2}$ a $\sum\frac{1}{n^2}$ konverguje, takže řada **konverguje absolutně**, a tedy konverguje (součet $\approx 0{,}650$).

> [!navic] Slovník pro konvergenci řad · slajd 15
> Každá řada je právě jedno z: **divergentní**, **absolutně konvergentní**, nebo **neabsolutně konvergentní**. U řad s nezápornými členy třetí možnost nenastane. Rozdíl je i praktický: absolutně konvergentní řadu smíš libovolně přerovnat a součet se nezmění, kdežto neabsolutně konvergentní řadu lze vhodným přerovnáním sečíst na jakékoli číslo (Riemannova věta).

## §5 Záměna pořadí limit

Druhá část (handout 11B) je o řadách, jejichž členy nejsou konstanty, ale funkce $x$. Nejdřív varování.

> [!veta] Tvrzení (na pořadí limit záleží) · slajd 3
> **Obecně $\lim_{n}\lim_{m}a_{n,m} \ne \lim_{m}\lim_{n}a_{n,m}$.** Například pro $a_{n,m} = \frac{n}{n + m}$:
> $$
> \lim_{n\to+\infty}\Bigl(\lim_{m\to+\infty}\frac{n}{n + m}\Bigr) = \lim_{n\to+\infty}0 = 0, \qquad \lim_{m\to+\infty}\Bigl(\lim_{n\to+\infty}\frac{n}{n + m}\Bigr) = \lim_{m\to+\infty}1 = 1.
> $$

^veta-zamena-limit

> [!lidsky] Lidsky
> Zlomek $\frac{n}{n + m}$ je „podíl $n$ na celku“. Pošleš-li do nekonečna nejdřív $m$, podíl $n$ zmizí; pošleš-li nejdřív $n$, zmizí podíl $m$. Spojitost, derivace, integrál i součet řady jsou limity, takže kdykoli chceš dvě takové operace prohodit (derivovat řadu člen po členu, integrovat limitu funkcí), musíš to zdůvodnit.

> [!example] Příklad
> Funkce $f_n(x) = x^n$ jsou spojité na $[0; 1]$, ale $\lim_{n\to+\infty}x^n$ je $0$ pro $x < 1$ a $1$ pro $x = 1$: limita spojitých funkcí spojitá být nemusí (otázka 1 ze slajdu 4). V řeči limit: $\lim_{x\to1^-}\lim_{n}x^n = 0$, ale $\lim_{n}\lim_{x\to1^-}x^n = 1$.

> [!obrazek] Dvě pořadí limit
> ![[ma121-zamena-limit.png]]
> *Vlevo modře $\frac{n}{n + m}$ jako funkce $m$ pro pevná $n = 1, 3, 10$: každá křivka klesá k zelené nule. Vpravo oranžově jako funkce $n$ pro pevná $m = 1, 3, 10$: každá roste k zelené jedničce. Výsledek závisí na tom, který index pustíš do nekonečna první.*

## §6 Exponenciála jako řada

> [!veta] Tvrzení (exponenciální řada) · slajdy 5–6
> ==Pro každé $x \in \mathbb{R}$== **řada $\sum_{n=0}^{+\infty}\frac{x^n}{n!}$ konverguje absolutně** a platí
> $$
> e^x = \sum_{n=0}^{+\infty}\frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \dots
> $$
> Její [[částečný součet|částečné součty]] $s_k(x) = \sum_{n=0}^{k}\frac{x^n}{n!}$ jsou [[Taylorův polynom exponenciály|Taylorovy polynomy $e^x$]] se středem v $0$.
> > [!note]- Konvergence
> > Pro $x = 0$ je součet $1$. Pro $x \ne 0$ použijeme [[d'Alembertův podílový test]] na řadu absolutních hodnot členů $a_n(x) = \frac{x^n}{n!}$:
> > $$
> > \lim_{n\to+\infty}\left\vert\frac{a_{n+1}(x)}{a_n(x)}\right\vert = \lim_{n\to+\infty}\left\vert\frac{x^{n+1}}{(n + 1)!}\cdot\frac{n!}{x^n}\right\vert = \vert x\vert\cdot\lim_{n\to+\infty}\frac{1}{n + 1} = 0 < 1.
> > $$
>
> > [!note]- Proč je součet právě $e^x$ (myšlenka)
> > Označme $f(x) = \sum_{n=0}^{+\infty}\frac{x^n}{n!}$. Kdyby šlo derivovat člen po členu,
> > $$
> > f'(x) = \sum_{n=0}^{+\infty}\Bigl(\frac{x^n}{n!}\Bigr)' = \sum_{n=1}^{+\infty}\frac{nx^{n-1}}{n!} = \sum_{n=1}^{+\infty}\frac{x^{n-1}}{(n - 1)!} = \sum_{n=0}^{+\infty}\frac{x^n}{n!} = f(x).
> > $$
> > Tedy $f' = f$ a $f(0) = 1$. Funkce $g(x) = f(x)e^{-x}$ pak má $g' = f'e^{-x} - fe^{-x} = 0$, podle [[věta o nulové derivaci|věty o nulové derivaci]] je konstantní, $g = g(0) = 1$, a proto $f(x) = e^x$. Derivování člen po členu je [[záměna pořadí limit|záměna dvou limit]] (derivace a součtu řady); u mocninných řad je uvnitř intervalu konvergence dovolené (věta o derivování mocninných řad, slajd 10).

^veta-exponencialni-rada

> [!lidsky] Lidsky
> Exponenciála je „Taylorův polynom nekonečného stupně“. Řada konverguje pro každé $x$, protože faktoriál ve jmenovateli nakonec přeroste jakoukoli mocninu $x^n$. Kdo zná řadu, spočítá $e^x$ jen sčítáním a násobením.

> [!example] Příklad
> $x = 1$: $s_1 = 2$, $s_2 = 2{,}5$, $s_3 \approx 2{,}667$, $s_4 \approx 2{,}708$, $s_5 \approx 2{,}717$, $s_7 \approx 2{,}71825$, zatímco [[Eulerovo číslo|$e$]] $\approx 2{,}71828$. Pro $x = -2$ se součty přelévají kolem $e^{-2} \approx 0{,}1353$: $s_6 \approx 0{,}156$, $s_7 \approx 0{,}130$, $s_8 \approx 0{,}137$.

> [!obrazek] Částečné součty exponenciální řady
> ![[ma121-exponenciala.png]]
> *Zelená je $e^x$, tenké křivky jsou částečné součty $s_1(x) = 1 + x$ (červená), $s_2$ (oranžová), $s_3$ (šedá) a $s_4$ (modrá). Kolem $0$ přiléhají všechny, s rostoucím $k$ se oblast dobré shody rozšiřuje dál od středu.*

## §7 Mocninné řady a poloměr konvergence

> [!definice] Definice · slajd 7
> Buď $p \in \mathbb{R}$ a $(a_n)_{n \ge 0}$ posloupnost reálných čísel. **Mocninná řada se středem v bodě $p$** je nekonečná řada
> $$
> \sum_{n=0}^{+\infty}a_n(x - p)^n,
> $$
> chápaná pro každé pevné $x \in \mathbb{R}$ jako číselná řada. Čísla $a_n$ jsou její **koeficienty**.

^def-mocninna-rada

> [!lidsky] Lidsky
> „Polynom nekonečného stupně“ v proměnné $x - p$. Pro každé $x$ dostaneš obyčejnou číselnou řadu, která konverguje, nebo ne. Funkce $f(x) = \sum a_n(x - p)^n$ je definovaná tam, kde řada konverguje.

> [!example] Příklad
> Exponenciální řada $\sum\frac{x^n}{n!}$ má $p = 0$, $a_n = \frac{1}{n!}$. Geometrická řada $\sum x^n$ má $a_n = 1$ a pro $\vert x\vert < 1$ součet $\frac{1}{1 - x}$. $\sum_{n=0}^{+\infty}\frac{(x - 2)^n}{3^n}$ má střed $p = 2$ a $a_n = 3^{-n}$. Nepříklady: $\sum\frac{1}{x^n}$ (záporné mocniny) a $\sum\sin^nx$ mocninné řady nejsou.

> [!veta] Věta (základní věta o mocninných řadách) · slajd 7
> ==Ke každé mocninné řadě $\sum_{n=0}^{+\infty}a_n(x - p)^n$== **existuje $R \in [0; +\infty]$** takové, že:
> 1. je-li $\vert x - p\vert < R$, je řada **absolutně konvergentní**;
> 2. je-li $\vert x - p\vert > R$, je řada **divergentní**;
> 3. je-li $\vert x - p\vert = R$, nelze o chování řady **obecně říci nic**.

^veta-zakladni-mocninne

> [!definice] Definice (poloměr konvergence) · slajd 7
> Číslo $R \in [0; +\infty]$ ze základní věty se nazývá **poloměr konvergence** mocninné řady. Interval $(p - R; p + R)$ je **interval konvergence**; množina všech $x$, kde řada konverguje (**obor konvergence**), je tento interval, případně s jedním nebo oběma krajními body.

^def-polomer-konvergence

> [!lidsky] Lidsky
> Mocninná řada konverguje na intervalu souměrném kolem středu $p$ a jinde ne: uvnitř bezpečně (absolutně), venku vůbec. Šedou zónou jsou jen dva krajní body $p \pm R$, které se vyšetřují zvlášť jako obyčejné číselné řady. $R = 0$ znamená konvergenci jen v $x = p$, $R = +\infty$ konvergenci všude.

> [!example] Příklad
> $\sum x^n$: $R = 1$, uvnitř $(-1; 1)$ konverguje absolutně k $\frac{1}{1 - x}$, v $x = \pm 1$ diverguje (členy nejdou k nule); obor konvergence je $(-1; 1)$. $\sum n!\,x^n$ má $R = 0$: pro $x \ne 0$ je podíl $\frac{(n + 1)!\vert x\vert^{n+1}}{n!\vert x\vert^n} = (n + 1)\vert x\vert \to +\infty$.

> [!veta] Věta (Cauchyho–Hadamardův vzorec) · slajd 8
> ==Existuje-li $L = \lim_{n\to+\infty}\sqrt[n]{\vert a_n\vert} \in [0; +\infty]$==, pak poloměr konvergence řady $\sum a_n(x - p)^n$ je
> $$
> R = \begin{cases} \frac{1}{L}, & 0 < L < +\infty, \\ +\infty, & L = 0, \\ 0, & L = +\infty. \end{cases}
> $$
> Pokud limita neexistuje, vezme se místo ní $\limsup\sqrt[n]{\vert a_n\vert}$ (Cauchyho–Hadamardova věta v plné síle; v MA1 se nepoužívá).
> > [!note]- Proč (myšlenka, handout vzorec nedokazuje)
> > Na řadu $\sum\vert a_n\vert\vert x - p\vert^n$ použij [[Cauchyův odmocninový test]]: $\sqrt[n]{\vert a_n\vert\vert x - p\vert^n} = \sqrt[n]{\vert a_n\vert}\,\vert x - p\vert \to L\vert x - p\vert$. To je $< 1$ pro $\vert x - p\vert < \frac{1}{L}$ (absolutní konvergence) a $> 1$ pro $\vert x - p\vert > \frac{1}{L}$; pak členy nejdou k nule a řada diverguje.

^veta-polomer-vzorec

> [!lidsky] Lidsky
> Koeficienty se chovají zhruba jako $\vert a_n\vert \approx L^n$, takže řada je zhruba geometrická s kvocientem $L(x - p)$. Ta konverguje pro $\vert L(x - p)\vert < 1$, tedy $\vert x - p\vert < \frac{1}{L}$. Když se snáz počítá podíl: existuje-li $\lim\left\vert\frac{a_n}{a_{n+1}}\right\vert$, je to také $R$.

> [!example] Příklad · slajd 9
> **(1)** $\sum\frac{x^n}{n!}$: $\sqrt[n]{1/n!} \to 0$, **$R = +\infty$**, konverguje absolutně pro všechna $x \in \mathbb{R}$.
> **(2)** $\sum n^3x^n$: $\sqrt[n]{n^3} = (\sqrt[n]{n})^3 \to 1$, **$R = 1$**. Pro $\vert x\vert = 1$ je $\vert n^3x^n\vert = n^3 \not\to 0$, v obou krajních bodech **diverguje**. Obor konvergence $(-1; 1)$.
> **(3)** $\sum_{n \ge 1}\frac{x^n}{n^2}$: **$R = 1$**. Pro $\vert x\vert = 1$ je $\sum\left\vert\frac{x^n}{n^2}\right\vert = \sum\frac{1}{n^2}$ konvergentní, v obou krajních bodech **konverguje absolutně**. Obor $[-1; 1]$.
> **(4)** $\sum_{n \ge 1}\frac{x^n}{n}$: **$R = 1$**. V $x = 1$ je to harmonická řada, **diverguje**; v $x = -1$ řada $\sum\frac{(-1)^n}{n}$ **konverguje neabsolutně** (Leibniz). Obor $[-1; 1)$.

> [!obrazek] Poloměr konvergence a krajní body
> ![[ma121-polomer.png]]
> *Nahoře obecný obraz: uvnitř $(p - R; p + R)$ zelená absolutní konvergence, venku červená čárkovaná divergence, krajní body šedé s otazníkem. Pod tím čtyři řady ze slajdu 9 se středem $0$: $\sum\frac{x^n}{n!}$ konverguje všude, ostatní mají $R = 1$ a liší se jen v krajních bodech. Prázdný červený kroužek znamená divergenci, plný zelený absolutní konvergenci, plný oranžový neabsolutní konvergenci.*

> [!pozor] Krajní body se vždy vyšetřují ručně
> Řady (2)–(4) mají stejné $R = 1$, a přesto se v krajních bodech chovají všemi možnými způsoby. Krajní body dosaď a vyšetři jako číselné řady (nutná podmínka, p-řady, Leibniz). A pozor na střed: pro $\sum a_n(x - 2)^n$ s $R = 1$ jsou krajní body $1$ a $3$, ne $\pm 1$.

> [!navic] Co následuje · slajdy 10–17
> Uvnitř intervalu konvergence jde mocninnou řadu derivovat i integrovat člen po členu a poloměr konvergence se nezmění. Tím se zpětně ospravedlní výpočet $f' = f$ u exponenciály. Hlavní využití: řešení diferenciálních rovnic ve tvaru mocninné řady (například $f'' + f = 0$, $f(0) = 1$, $f'(0) = 0$ vede na řadu pro $\cos x$). Probírá se v [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi|MA1 22]] ([[věta o derivování mocninných řad]], [[řada pro kosinus]]).

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Vysvětli myšlenku důkazu kondenzačního testu.
> Bloky $B_k = \{2^k, \dots, 2^{k+1} - 1\}$ mají $2^k$ členů. Díky monotonii je **$2^ka_{2^{k+1}} \le \sum_{n \in B_k}a_n \le 2^ka_{2^k}$**. Sečtením přes $k$: $\frac{1}{2}\sum_{k \ge 1}2^ka_{2^k} \le \sum a_n \le \sum_{k \ge 0}2^ka_{2^k}$, zbytek je **srovnávací test**.

> [!karta|02]- Jak plyne z kondenzačního testu, že $\sum\frac{1}{n^p}$ konverguje právě pro $p > 1$?
> Pro $p > 0$ členy klesají a $2^ka_{2^k} = 2^{k(1-p)} = (2^{1-p})^k$: **geometrická řada s kvocientem $2^{1-p}$**, konverguje $\Leftrightarrow 2^{1-p} < 1 \Leftrightarrow p > 1$. Pro $p \le 0$ selže **nutná podmínka** ($\frac{1}{n^p} \ge 1$).

> [!karta|03]- Proč kondenzační test potřebuje nerostoucí členy? Uveď protipříklad.
> Jen díky monotonii zastoupí člen $a_{2^k}$ celý blok. Protipříklad: $a_n = \frac{1}{n}$ pro $n = 2^k$, jinak $a_n = 0$. **$\sum a_n = \sum\frac{1}{2^k} = 2$ konverguje, ale kondenzovaná $\sum 2^k\cdot\frac{1}{2^k} = \sum 1$ diverguje.**

> [!karta|04]- Proč v Leibnizově testu nestačí $a_n \to 0$ bez monotonie? Uveď protipříklad.
> Bez monotonie se kladné a záporné členy nemusí vyrušit. Řada $1 - 1 + \frac{1}{2} - \frac{1}{4} + \frac{1}{3} - \frac{1}{9} + \dots$ (kladné $\frac{1}{k}$, záporné $\frac{1}{k^2}$) střídá znaménka a členy jdou k nule, ale **$s_{2K} = \sum_{k=1}^{K}\frac{1}{k} - \sum_{k=1}^{K}\frac{1}{k^2} \to +\infty$**, takže diverguje.

> [!karta|05]- Vysvětli myšlenku důkazu Leibnizova testu.
> Sudé částečné součty **klesají**, liché **rostou** a každý lichý leží pod každým sudým. Obě posloupnosti jsou monotónní a omezené, mají limity a ty se rovnají, protože **$s_{2k} - s_{2k+1} = a_{2k+1} \to 0$**. Pak konverguje celá $(s_k)$.

> [!karta|06]- Jak přesný je částečný součet řady, která splňuje předpoklady Leibnizova testu?
> Součet $S$ leží mezi každými dvěma sousedními částečnými součty, proto **$\vert S - s_k\vert \le a_{k+1}$**: chyba je nejvýš první vynechaný člen. Pro $\sum\frac{(-1)^{n+1}}{n} = \ln 2$ je $\vert\ln 2 - s_{10}\vert \le \frac{1}{11}$ (skutečně $\approx 0{,}048$).

> [!karta|07]- Dokaž, že z absolutní konvergence plyne konvergence.
> $b_n = a_n + \vert a_n\vert$ splňuje **$0 \le b_n \le 2\vert a_n\vert$**, takže $\sum b_n$ konverguje (srovnávací test). Pak **$\sum a_n = \sum b_n - \sum\vert a_n\vert$** je rozdíl dvou konvergentních řad (linearita).

> [!karta|08]- Proč neplatí obrácení věty „absolutní konvergence ⇒ konvergence“? Jaké tři možnosti chování řady existují?
> **$\sum\frac{(-1)^n}{n}$ konverguje (Leibniz), ale $\sum\frac{1}{n}$ diverguje.** Každá řada je právě jedno z: **divergentní, absolutně konvergentní, neabsolutně konvergentní**; u řad s nezápornými členy třetí možnost nenastane.

> [!karta|09]- Jak postupuješ při vyšetřování řady s členy různých znamének?
> 1. **Nutná podmínka**: nejde-li $a_n \to 0$, řada diverguje.
> 2. **Absolutní konvergence**: na $\sum\vert a_n\vert$ použij testy pro nezáporné členy; konverguje-li, hotovo.
> 3. Jinak u **alternující řady s nerostoucími $\vert a_n\vert$ Leibniz**: konverguje neabsolutně.

> [!karta|10]- Proč nesmíš obecně prohodit pořadí dvou limit? Uveď příklad a důsledek.
> Výsledek na pořadí závisí: pro $\frac{n}{n + m}$ je **$\lim_n\lim_m = 0$, ale $\lim_m\lim_n = 1$**. Derivace, integrál, spojitost i součet řady jsou limity, takže derivování řady člen po členu nebo integrování limity funkcí je záměna limit a **musí se zdůvodnit** (u mocninných řad uvnitř intervalu konvergence to platí).

> [!karta|11]- Dokaž, že řada $\sum\frac{x^n}{n!}$ konverguje absolutně pro každé $x \in \mathbb{R}$.
> Pro $x \ne 0$ podílový test na absolutní hodnoty členů: **$\frac{\vert x\vert^{n+1}/(n + 1)!}{\vert x\vert^n/n!} = \frac{\vert x\vert}{n + 1} \to 0 < 1$**. Pro $x = 0$ je součet $1$.

> [!karta|12]- Jak se z řady $f(x) = \sum\frac{x^n}{n!}$ odvodí, že $f(x) = e^x$? Který krok je potřeba obhájit?
> Derivací člen po členu **$f'(x) = \sum_{n \ge 1}\frac{x^{n-1}}{(n - 1)!} = f(x)$** a $f(0) = 1$. Pak $(fe^{-x})' = 0$, tedy $fe^{-x} = 1$. Obhájit je třeba **derivování člen po členu** (záměnu limit); dovoluje ho věta o derivování mocninných řad, zde $R = +\infty$.

> [!karta|13]- Co říká základní věta o mocninných řadách o krajních bodech $\vert x - p\vert = R$? Uveď příklad každé možnosti.
> **Obecně nic.** Pro $R = 1$: $\sum n^3x^n$ v obou krajních bodech **diverguje**, $\sum\frac{x^n}{n^2}$ v obou **konverguje absolutně**, $\sum\frac{x^n}{n}$ v $x = -1$ **konverguje neabsolutně** a v $x = 1$ diverguje.

> [!karta|14]- Proč z odmocninového testu plyne vzorec $R = \frac{1}{L}$ pro $L = \lim\sqrt[n]{\vert a_n\vert}$?
> Pro řadu $\sum\vert a_n\vert\vert x - p\vert^n$ je **$\sqrt[n]{\vert a_n\vert\vert x - p\vert^n} \to L\vert x - p\vert$**. Pro $\vert x - p\vert < \frac{1}{L}$ je limita $< 1$ a řada konverguje absolutně; pro $\vert x - p\vert > \frac{1}{L}$ je $> 1$, členy nejdou k nule a řada **diverguje**.

> [!karta|15]- Proč nemůže mocninná řada konvergovat třeba přesně na $(-1; 1) \cup (2; 3)$?
> Podle základní věty konverguje absolutně pro **všechna $x$ s $\vert x - p\vert < R$** a diverguje pro všechna $x$ s $\vert x - p\vert > R$. Obor konvergence je proto vždy **interval se středem $p$** (s krajními body, nebo bez nich), případně jen $\{p\}$ nebo celé $\mathbb{R}$.

### Příklady na procvičení

> [!priklad|16]- Rozhodni kondenzačním testem o konvergenci $\sum_{n \ge 2}\frac{1}{n(\ln n)^2}$.
> Členy klesají k $0$. $2^ka_{2^k} = \frac{2^k}{2^k(k\ln 2)^2} = \frac{1}{(\ln 2)^2}\cdot\frac{1}{k^2}$, násobek konvergentní řady $\sum\frac{1}{k^2}$. **Konverguje.**

> [!priklad|17]- Konverguje $\sum_{n=1}^{+\infty}(-1)^{n+1}\frac{n}{n^2 + 10}$? Ověř předpoklady testu.
> $f(x) = \frac{x}{x^2 + 10}$ má $f'(x) = \frac{10 - x^2}{(x^2 + 10)^2} < 0$ pro $x > \sqrt{10}$, tedy $a_n$ klesají **od $n_0 = 3$** (první členy rostou: $a_1 = \frac{1}{11}$, $a_2 = \frac{1}{7}$). $a_n \to 0$, podle Leibnize **konverguje**. Absolutně ne: $a_n \sim \frac{1}{n}$ (srovnání v limitě s harmonickou řadou).

> [!priklad|18]- Konverguje $\sum_{n=2}^{+\infty}(-1)^n\frac{n}{2n - 1}$?
> $a_n = \frac{n}{2n - 1} \to \frac{1}{2} \ne 0$, členy řady nejdou k nule. **Diverguje** (nutná podmínka; Leibnizův test s $\lim a_n \ne 0$ dává totéž).

> [!priklad|19]- Konverguje $\sum_{n=1}^{+\infty}(-1)^{n+1}\frac{\sin n}{n^2}$, a jakým způsobem?
> Leibniz nejde, $\sin n$ mění znaménko nepravidelně. Ale $\left\vert\frac{\sin n}{n^2}\right\vert \le \frac{1}{n^2}$ a $\sum\frac{1}{n^2}$ konverguje. **Konverguje absolutně**, tedy konverguje.

> [!priklad|20]- Konverguje $\sum_{n=1}^{+\infty}\frac{(-1)^n}{\sqrt{n}}$ absolutně, neabsolutně, nebo diverguje?
> $\sum\frac{1}{\sqrt{n}}$ je p-řada s $p = \frac{1}{2} \le 1$, diverguje, takže absolutně ne. $\frac{1}{\sqrt{n}}$ klesá k $0$, podle Leibnize řada konverguje. **Konverguje neabsolutně.**

> [!priklad|21]- Urči poloměr a obor konvergence řady $\sum_{n=1}^{+\infty}\frac{2^n}{n}x^n$.
> $\sqrt[n]{\frac{2^n}{n}} = \frac{2}{\sqrt[n]{n}} \to 2$, **$R = \frac{1}{2}$**. V $x = \frac{1}{2}$ vyjde $\sum\frac{1}{n}$, diverguje. V $x = -\frac{1}{2}$ vyjde $\sum\frac{(-1)^n}{n}$, konverguje neabsolutně. **Obor $[-\frac{1}{2}; \frac{1}{2})$.**

> [!priklad|22]- Urči poloměr a obor konvergence řady $\sum_{n=1}^{+\infty}\frac{(x - 2)^n}{n\cdot 3^n}$.
> $\sqrt[n]{\frac{1}{n\cdot 3^n}} = \frac{1}{3\sqrt[n]{n}} \to \frac{1}{3}$, **$R = 3$**, střed $p = 2$, krajní body $-1$ a $5$. V $x = 5$ vyjde $\sum\frac{1}{n}$, diverguje. V $x = -1$ vyjde $\sum\frac{(-1)^n}{n}$, konverguje neabsolutně. **Obor $[-1; 5)$.**

> [!priklad|23]- Zapiš $0{,}999\ldots$ a $0{,}1666\ldots$ jako řady a sečti je.
> $0{,}999\ldots = \sum_{n \ge 1}\frac{9}{10^n} = \frac{9/10}{1 - 1/10} =$ **$1$**. $0{,}1666\ldots = \frac{1}{10} + \sum_{n \ge 2}\frac{6}{10^n} = \frac{1}{10} + \frac{6/100}{9/10} = \frac{1}{10} + \frac{1}{15} =$ **$\frac{1}{6}$**.

---
← [[MA1 20 – Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test|3. 12. 2026 Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test]] · [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi|10. 12. 2026 Derivování mocninných řad a modely s diferenciálními rovnicemi]] →

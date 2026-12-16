---
predmet: MA1
prednaska: 23
datum: 2026-12-16
zdroj: "handout 12B, slajdy 1–21"
tags: [prednaska, MA1]
---

# MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant

*Přednáška 23 · středa 16. 12. 2026* · [[MA1 – Matematická analýza 1|MA1]] · [handout 12B ↗](https://math.fel.cvut.cz/en/people/velebil/files/b0b01ma1/ma1_handout12b.pdf)

Témata: `lineární diferenciální rovnice 1. řádu` `počáteční podmínka` `ẋ = ax` `vzorec pro řešení` `D(x) = b` `p + ker D` `partikulární řešení` `variace konstant` `farmakokinetika` `poločas eliminace` `seskok padákem` `terminální rychlost` `rovnice řádu n` `převod na soustavu ẋ = Ax + b`

V [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi|MA1 22]] jsme viděli modely, u kterých se řešení „uhodlo“ a ověřilo dosazením. Dnes poprvé teorie: pro rovnici $\dot x = a\cdot x + b(t)$ s konstantním $a$ dokážeme, že řešení s danou počáteční podmínkou existuje, je jediné a má explicitní vzorec. Klíčem je pohled z lineární algebry: rovnice je $D(x) = b$ pro [[lineární zobrazení]] $D$, takže všechna řešení jsou „jedno partikulární plus [[jádro]]“. Na konci se ukáže, že rovnice vyššího řádu se převedou na soustavu prvního řádu se stejně vypadajícím vzorcem.

## §0 Přehled na jedné stránce

| pojem / věta | zápis | výsledek | co si odnést |
| --- | --- | --- | --- |
| lineární rovnice 1. řádu | $\dot x = a\cdot x + b(t)$, $x(t_0) = c$ | $a$ konstanta, $b$ spojitá na $I$ | „rychlost = konstanta krát stav + vnější vliv“ |
| homogenní případ $b = 0$ | $\dot x = a\cdot x$ | jediné řešení $u(t) = e^{a(t - t_0)}c$ | exponenciála |
| obecný vzorec | $\dot x = ax + b$ | $u(t) = e^{a(t-t_0)}c + \int_{t_0}^{t}e^{a(t-s)}b(s)\,\mathrm{d}s$ | homogenní část + partikulární |
| struktura řešení | $D(x) = \dot x - ax$ | řešení $= p + \ker D$, $\ker D = \operatorname{span}(e^{a(t-t_0)})$ | jako soustava $A\mathbf{x} = \mathbf{b}$ v LAG |
| variace konstant | $u = e^{a(t-t_0)}c(t)$ | $\dot c(t) = e^{-a(t-t_0)}b(t)$ | konstantu nahraď funkcí a integruj |
| eliminace léčiva | $\dot C = -kC$ | $k = \ln 2/T_{1/2}$ | Tiletamin u kočky: $k = \ln 2/150\ \mathrm{min}^{-1}$ |
| seskok padákem | $\dot v = -\frac{k}{m}v + g$ | $v \to \frac{gm}{k}$ | terminální rychlost |
| rovnice řádu $n$ | $a_nx^{(n)} + \dots + a_0x = b$ | řešení opět $p + \ker D$ | potřeba $n$ počátečních podmínek |
| převod na soustavu | $\dot{\mathbf{x}} = A\mathbf{x} + \mathbf{b}$ | $\mathbf{u}(t) = e^{A(t-t_0)}\mathbf{c} + \int_{t_0}^{t}e^{A(t-s)}\mathbf{b}(s)\,\mathrm{d}s$ | formálně stejný vzorec |

## §1 Značení a definice · slajdy 2–4

Rovnice, které studujeme, jsou **obyčejné**: vystupují v nich derivace funkce jedné reálné proměnné (na rozdíl od parciálních rovnic s parciálními derivacemi funkcí více proměnných).

> [!navic] Konvence · slajd 3
> Studujeme reálné funkce $x, y, \dots$ proměnné $t$; hodnota $x(t)$ je hodnota „jevu“ v čase $t$. Počáteční okamžik je $t_0$ a funkce jsou definované na intervalu $I = [t_0; t_1]$ nebo $I = [t_0; +\infty)$. Derivace podle $t$ se značí tečkami: $\dot x, \ddot x, \dddot x$ místo $x', x'', x'''$ nebo $\frac{\mathrm{d}x}{\mathrm{d}t}, \frac{\mathrm{d}^2x}{\mathrm{d}t^2}, \dots$ Konvence je vypůjčená z fyziky.

> [!definice] Definice (lineární diferenciální rovnice 1. řádu) · slajd 4
> Zápisu
> $$
> \dot x(t) = a\cdot x(t) + b(t),
> $$
> kde **$a$ je konstanta** a $t \mapsto b(t)$ je **spojitá funkce na $I$**, říkáme **lineární diferenciální rovnice 1. řádu** (s konstantními koeficienty). Hodnotě $x(t_0)$ říkáme **počáteční podmínka**. Řešením je funkce $u$ třídy $C^1$ na $I$, která rovnici splňuje pro všechna $t \in I$.

^def-ldr1

> [!lidsky] Lidsky
> Rychlost změny veličiny je „konstanta krát současný stav“ plus vnější vliv $b(t)$, který na stavu nezávisí. Lineární znamená, že $x$ i $\dot x$ vystupují jen v první mocnině a nenásobí se mezi sebou. Jiné než konstantní koeficienty $a$ v MA1 studovat nebudeme, proto se dovětek „s konstantními koeficienty“ dál vynechává.

> [!example] Příklad · slajd 4
> [[Newtonův zákon ochlazování]] $\dot T(t) = -k\cdot\big(T(t) - T_{env}\big)$, $T(0) = T_0$ je takovou rovnicí: po roznásobení
> $$
> \dot T(t) = \underbrace{(-k)}_{=a}\cdot T(t) + \underbrace{k\cdot T_{env}}_{=b(t)},\qquad \underbrace{T(t_0)}_{=x(t_0)} = T_0.
> $$
> Pravá strana $b(t) = kT_{env}$ je tu konstantní funkce. **Nepříklady:** $\dot x = x^2$ (stav ve druhé mocnině), $\dot x = t\cdot x$ (koeficient závisí na $t$, lineární je, ale ne s konstantním koeficientem), $\dot x\cdot x = 1$ (součin $\dot x$ a $x$).

## §2 Homogenní případ $b = 0$ · slajd 5

> [!veta] Věta (o řešení rovnice $\dot x = ax$) · slajd 5
> ==Ať $a, c \in \mathbb{R}$ a $I$ je interval s počátkem $t_0$.== Pak **existuje jediná funkce $u$ třídy $C^1$, která na $I$ řeší problém $\dot x(t) = a\cdot x(t)$, $x(t_0) = c$, a sice**
> $$
> u(t) = e^{a(t - t_0)}\cdot c,\qquad t \in I.
> $$
> > [!note]- Důkaz
> > **Existence.** $\dot u(t) = a\,e^{a(t-t_0)}c = a\cdot u(t)$ a $u(t_0) = e^0c = c$.
> > **Jednoznačnost.** Ať $v$ je libovolné řešení. Položme $w(t) = v(t)\cdot e^{-a(t-t_0)}$. Podle pravidla pro derivaci součinu
> > $$
> > \dot w(t) = \dot v(t)e^{-a(t-t_0)} - a\,v(t)e^{-a(t-t_0)} = \big(\dot v(t) - a\,v(t)\big)e^{-a(t-t_0)} = 0
> > $$
> > na $I$, protože $\dot v = av$. Podle [[věta o nulové derivaci|věty o nulové derivaci]] je $w$ na intervalu $I$ konstantní, a protože $w(t_0) = v(t_0) = c$, je $w(t) = c$ všude. Tedy $v(t) = e^{a(t-t_0)}c = u(t)$ na $I$.

^veta-homogenni

> [!lidsky] Lidsky
> „Rychlost růstu úměrná stavu“ dává vždy exponenciálu: pro $a > 0$ roste (úroky, bakterie), pro $a < 0$ klesá (rozpad, chladnutí, odbourávání léku). Trik v důkazu: kdyby existovalo jiné řešení, po vydělení exponenciálou by z něj zbyla funkce s nulovou derivací, tedy konstanta, a ta je podle počáteční podmínky právě $c$.

> [!example] Příklad
> $\dot x = -0{,}5\,x$, $x(2) = 8$: řešení je $u(t) = 8e^{-0{,}5(t-2)}$, takže $u(4) = 8e^{-1} \approx 2{,}94$. Kontrola: $\dot u = -0{,}5\cdot 8e^{-0{,}5(t-2)} = -0{,}5\,u$ a $u(2) = 8$.

## §3 Obecný vzorec a pohled přes lineární algebru · slajdy 6–10

> [!veta] Věta (o řešení lineární rovnice 1. řádu) · slajdy 6 a 10
> ==Ať $a, c \in \mathbb{R}$ a $b$ je spojitá na intervalu $I$ s počátkem $t_0$.== Pak **existuje jediná funkce $u$ třídy $C^1$, která na $I$ řeší $\dot x(t) = a\cdot x(t) + b(t)$, $x(t_0) = c$, a sice**
> $$
> u(t) = e^{a(t - t_0)}\cdot c + \int_{t_0}^{t}e^{a(t-s)}\cdot b(s)\,\mathrm{d}s,\qquad t \in I.
> $$
> Důkaz plyne z §3 níže (struktura řešení + partikulární řešení + počáteční podmínka).

^veta-reseni-ldr1

> [!lidsky] Lidsky
> První sčítanec je „co by se stalo bez vnějšího vlivu“: počáteční stav $c$ se jen exponenciálně vyvíjí. Druhý sčítanec sčítá vlivy $b(s)$ ze všech minulých okamžiků $s \in [t_0; t]$, každý „vyvinutý“ o dobu $t - s$, která od něj uběhla. Pro $a < 0$ se staré vlivy postupně zapomínají.

> [!example] Příklad
> $\dot x = -2x + 4$, $x(0) = 0$ (ohřívání k rovnovážné hodnotě 2): $u(t) = 0 + \int_0^t e^{-2(t-s)}\cdot 4\,\mathrm{d}s = 4e^{-2t}\Big[\frac{e^{2s}}{2}\Big]_0^t = 2(1 - e^{-2t})$. Kontrola: $\dot u = 4e^{-2t}$ a $-2u + 4 = -4 + 4e^{-2t} + 4 = 4e^{-2t}$; $u(0) = 0$.

Proč vzorec platí, vysvětluje lineární algebra. Pro interval $I$ jsou $C^1(I)$ a $C(I)$ (viz [[prostor Cᵏ]]) lineární prostory nad $\mathbb{R}$ s operacemi sčítání funkcí a násobení číslem; žádný z nich nemá konečnou dimenzi.

> [!veta] Věta (o struktuře řešení lineární rovnice) · slajdy 7–10
> ==Ať $a \in \mathbb{R}$ a $b \in C(I)$.== Zobrazení
> $$
> D: C^1(I) \to C(I),\qquad x \mapsto \dot x - a\cdot x
> $$
> **je lineární**, rovnice $\dot x = ax + b$ je tedy rovnice $D(x) = b$. Proto:
> 1. **množina všech řešení je $p + \ker D$**, kde $p$ je libovolné [[partikulární řešení]];
> 2. **$\ker D = \operatorname{span}\big(t \mapsto e^{a(t - t_0)}\big)$**, tj. $D(x) = 0$ právě když $x(t) = e^{a(t-t_0)}r$ pro nějaké $r \in \mathbb{R}$;
> 3. **$p(t) = \int_{t_0}^{t}e^{a(t-s)}b(s)\,\mathrm{d}s$ je partikulární řešení** a splňuje $p(t_0) = 0$.
>
> Všechna řešení jsou tedy $u(t) = e^{a(t-t_0)}r + p(t)$, $r \in \mathbb{R}$, a počáteční podmínka $x(t_0) = c$ vynutí $r = c$.
> > [!note]- Důkaz
> > **Linearita.** $D\big(\sum r_ix_i\big) = \frac{\mathrm{d}}{\mathrm{d}t}\sum r_ix_i - a\sum r_ix_i = \sum r_i(\dot x_i - ax_i) = \sum r_iD(x_i)$.
> > **(1)** Je-li $D(p) = b$ a $D(x) = b$, pak $D(x - p) = b - b = 0$, tedy $x - p \in \ker D$. Obráceně pro $k \in \ker D$ je $D(p + k) = b + 0 = b$.
> > **(2)** $\frac{\mathrm{d}}{\mathrm{d}t}e^{a(t-t_0)} - a\,e^{a(t-t_0)} = 0$, takže $\operatorname{span}(e^{a(t-t_0)}) \subseteq \ker D$; opačnou inkluzi dává [[věta o řešení rovnice ẋ = ax|věta z §2]] (řešení $\dot x = ax$ s $x(t_0) = r$ je $e^{a(t-t_0)}r$).
> > **(3)** Zapíšeme $p(t) = e^{at}\int_{t_0}^{t}e^{-as}b(s)\,\mathrm{d}s$. Podle pravidla pro derivaci součinu a [[věta o derivaci integrálu podle horní meze|věty o derivaci integrálu podle horní meze]] ($b$ je spojitá):
> > $$
> > \dot p(t) = a\,e^{at}\int_{t_0}^{t}e^{-as}b(s)\,\mathrm{d}s + e^{at}e^{-at}b(t) = a\,p(t) + b(t),
> > $$
> > tedy $D(p) = \dot p - ap = b$. A $p(t_0) = \int_{t_0}^{t_0}\dots = 0$.
> > **Počáteční podmínka.** $u(t_0) = e^0r + p(t_0) = r$, takže $u(t_0) = c$ právě pro $r = c$.

^veta-struktura-reseni

> [!lidsky] Lidsky
> Je to přesně [[věta o struktuře vzoru]] z LAG: řešení soustavy $A\mathbf{x} = \mathbf{b}$ jsou „jedno konkrétní řešení plus cokoli z jádra“. Tady jsou „vektory“ funkce a „matice“ je operátor $D$. Jádro je jednorozměrné (přímka násobků jedné exponenciály), proto má řešení jeden volný parametr $r$, a ten počáteční podmínka přesně určí.

> [!example] Příklad
> $\dot x = -x + e^t$ na $[0; +\infty)$: partikulární řešení je $p(t) = \frac{1}{2}e^t$ (opravdu $\dot p + p = e^t$), jádro tvoří $re^{-t}$. Všechna řešení: $u(t) = \frac{1}{2}e^t + re^{-t}$, $r \in \mathbb{R}$. Pro $x(0) = 4$ vyjde $r = \frac{7}{2}$. Vzorec z věty dá jiné $p$, totiž $\frac{1}{2}(e^t - e^{-t})$ s $p(0) = 0$; liší se o prvek jádra $\frac{1}{2}e^{-t}$, výsledek $u$ je stejný.

> [!definice] Definice (partikulární řešení) · slajd 8
> **Partikulární řešení** rovnice $D(x) = b$ je jedno libovolné (konkrétní) řešení $p$, tj. funkce s $D(p) = b$, bez ohledu na počáteční podmínku.

^def-partikularni

> [!lidsky] Lidsky
> „Partikulární“ = jedno konkrétní. Je jich nekonečně mnoho (liší se o prvky jádra) a stačí najít kterékoli; zbytek dodá jádro a počáteční podmínka.

> [!example] Příklad
> Pro $\dot x = 2x + 6$ je partikulárním řešením konstanta $p(t) = -3$: $\dot p = 0 = 2\cdot(-3) + 6$. Stejně dobře je jím $p(t) = -3 + 5e^{2t}$. Nepříklad: $p(t) = 3$ není, protože $2\cdot 3 + 6 = 12 \ne 0$.

> [!pozor] Vzorec, ne kouzlo
> V $\int_{t_0}^{t}e^{a(t-s)}b(s)\,\mathrm{d}s$ je integrační proměnná $s$, ne $t$; $t$ je horní mez a zároveň parametr v exponentu. Častá chyba: napsat $\int_{t_0}^{t}e^{a(t-t)}b(t)\,\mathrm{d}t$, což je nesmysl. Před integrací vytkni $e^{at}$ před integrál.

## §4 Variace konstant · slajdy 11–13

Odkud se vzal vzorec pro partikulární řešení? Z triku Eulera a Lagrange.

> [!definice] Definice (metoda variace konstant) · slajd 11
> Homogenní rovnice $\dot x = ax$ má řešení $e^{a(t-t_0)}\cdot c$ s konstantou $c$. Pro rovnici $\dot x = ax + b(t)$ hledáme řešení ve tvaru
> $$
> u(t) = e^{a(t - t_0)}\cdot c(t),
> $$
> kde **konstantu nahradíme funkcí $c(t)$ třídy $C^1$**. Dosazením $a\,e^{a(t-t_0)}c(t) + e^{a(t-t_0)}\dot c(t) = a\,e^{a(t-t_0)}c(t) + b(t)$ se členy s $c(t)$ odečtou a zbude požadavek
> $$
> \dot c(t) = e^{-a(t - t_0)}\cdot b(t),
> $$
> který se vyřeší integrací.

^def-variace-konstant

> [!lidsky] Lidsky
> „Variace“ = necháme konstantu, aby se měnila v čase. Funguje to vždy, protože při dosazení se člen $a\cdot u$ na obou stranách vyruší a zbude jen rovnice pro $\dot c$, kterou umíš zintegrovat. Integrační konstanta z té integrace je pak volný parametr z jádra.

> [!example] Příklad (hrajme si, že vzorec neznáme) · slajdy 12–13
> Vyřeš $\dot x(t) = -x(t) + e^t$ na $[0; +\infty)$, $x(0) = 4$.
> 1. Homogenní rovnice $\dot x = -x$ má řešení $e^{-t}c$.
> 2. Variace: $u(t) = e^{-t}c(t)$, tedy $\dot u = -e^{-t}c(t) + e^{-t}\dot c(t)$.
> 3. Dosazení: $-e^{-t}c(t) + e^{-t}\dot c(t) = -e^{-t}c(t) + e^t$, neboli $\dot c(t) = e^{2t}$.
> 4. $c(t) = \frac{1}{2}e^{2t} + K$, takže $u(t) = e^{-t}\big(\frac{1}{2}e^{2t} + K\big) = \frac{1}{2}e^t + Ke^{-t}$.
> 5. $x(0) = \frac{1}{2} + K = 4$ dá $K = \frac{7}{2}$.
>
> **Řešení: $u(t) = \frac{1}{2}e^t + \frac{7}{2}e^{-t}$.** Kontrola: $\dot u = \frac{1}{2}e^t - \frac{7}{2}e^{-t}$ a $-u + e^t = -\frac{1}{2}e^t - \frac{7}{2}e^{-t} + e^t$, shoda.

> [!obrazek] Všechna řešení jako partikulární + jádro
> ![[ma123-variace.png]]
> *Šedé křivky jsou řešení $\frac{1}{2}e^t + Ke^{-t}$ rovnice $\dot x = -x + e^t$ pro $K = -2, -1, 0, 1, 2, 5$; oranžová čárkovaná je partikulární řešení $\frac{1}{2}e^t$ ($K = 0$). Modrá je řešení s počáteční podmínkou $x(0) = 4$ (červený bod), tedy $K = \frac{7}{2}$. Pro velká $t$ člen z jádra $Ke^{-t}$ vymizí a všechna řešení splývají s partikulárním.*

> [!pozor] Nezapomeň integrační konstantu
> Když v kroku 4 vynecháš $K$, dostaneš jen jedno partikulární řešení a počáteční podmínku pak nejde splnit ($\frac{1}{2}e^0 = \frac{1}{2} \ne 4$).

## §5 Aplikace: farmakokinetika a padák · slajdy 14–17

> [!definice] Definice (model eliminace látky, eliminační konstanta) · slajdy 14–15
> Koncentrace $C(t)$ látky v organismu se pro $t \in [0; +\infty)$ řídí rovnicí
> $$
> \dot C(t) = -k\cdot C(t),\qquad C(0) = C_0,
> $$
> kde **$k > 0$ je eliminační konstanta** (rozměr $1/\text{čas}$). Řešení je $C(t) = e^{-kt}C_0$. **Poločas eliminace** $T_{1/2}$ je doba, za kterou koncentrace klesne na polovinu; z $e^{-kT_{1/2}} = \frac{1}{2}$ plyne
> $$
> k = \frac{\ln 2}{T_{1/2}}.
> $$

^def-eliminacni-konstanta

> [!lidsky] Lidsky
> Organismus odbourává látku tím rychleji, čím víc jí v něm je, takže koncentrace klesá exponenciálně: za každý poločas na polovinu, za dva na čtvrtinu, za tři na osminu. Rozměr $k$ je $1/\text{čas}$, protože $\dot C$ má rozměr koncentrace/čas a stejný musí mít $k\cdot C$. Je to velmi jednoduchý model farmakokinetiky; v praxi se používají složitější kompartmentové modely.

> [!example] Příklad (anestetikum Tiletamin u kočky) · slajdy 14–15
> Průměrná kočka (asi 4 kg) má poločas eliminace Tiletaminu 150 minut. Pak $k = \frac{\ln 2}{150} \approx 0{,}00462\ \mathrm{min}^{-1}$. Po hodině zbývá $e^{-0{,}00462\cdot 60} \approx 75{,}8\,\%$, na $10\,\%$ klesne koncentrace za $150\cdot\log_2 10 \approx 498$ min, tedy asi 8,3 hodiny.

> [!obrazek] Odbourávání Tiletaminu
> ![[ma123-kocka.png]]
> *Modrá je $C(t)/C_0 = e^{-kt}$ s $k = \ln 2/150$. Oranžové body leží na 50, 25 a 12,5 % po 150, 300 a 450 minutách (každý poločas půlí koncentraci). Červená čárkovaná je hranice 10 %, protnutá v $t \approx 498$ min.*

> [!definice] Definice (model seskoku padákem, terminální rychlost) · slajdy 16–17
> Parašutista o hmotnosti $m$ padá rychlostí $v$ a otevřený padák klade odpor $-k\cdot v$ s **koeficientem odporu $k > 0$** (rozměr kg/s). Podle druhého Newtonova zákona
> $$
> m\cdot\dot v(t) = -k\cdot v(t) + m\cdot g,\qquad\text{neboli}\qquad \dot v(t) = -\frac{k}{m}\,v(t) + g,\quad v(t_0) = v_0.
> $$
> Podle vzorce z §3 je
> $$
> v(t) = e^{-\frac{k}{m}(t - t_0)}\,v_0 + g\cdot\frac{m}{k}\Big(1 - e^{-\frac{k}{m}(t - t_0)}\Big),
> $$
> a **terminální rychlost** je $\lim_{t\to+\infty}v(t) = \frac{gm}{k}$.

^def-terminalni-rychlost

> [!lidsky] Lidsky
> Gravitace zrychluje, odpor padáku brzdí tím víc, čím rychleji padáš. Ustálí se rychlost, kdy se obě síly vyrovnají: $kv = mg$, tedy $v = \frac{gm}{k}$. Teoreticky jí dosáhneš „za nekonečný čas“, v praxi se bere čas $t_{term}$, kdy je dosaženo asi 99 %. Realističtější model má odpor úměrný $v^2$ ($m\dot v = -kv^2 + mg$), to už ale lineární rovnice není.

> [!example] Příklad
> $m = 80$ kg, $k = 160$ kg/s (ilustrační hodnota), $g = 9{,}81\ \mathrm{m/s^2}$: terminální rychlost $\frac{9{,}81\cdot 80}{160} \approx 4{,}91$ m/s, $\frac{k}{m} = 2\ \mathrm{s}^{-1}$. Z klidu ($v_0 = 0$) je $v(t) = 4{,}905(1 - e^{-2t})$ a 99 % terminální rychlosti nastane pro $e^{-2t} = 0{,}01$, tj. $t = \frac{\ln 100}{2} \approx 2{,}30$ s. Otevře-li se padák při $v_0 = 50$ m/s, je za 1 s rychlost $4{,}905 + 45{,}095e^{-2} \approx 11{,}0$ m/s.

> [!obrazek] Rychlost s otevřeným padákem
> ![[ma123-padak.png]]
> *Modrá: start z klidu ($v_0 = 0$), oranžová: otevření padáku při $v_0 = 50$ m/s, obojí pro $m = 80$ kg, $k = 160$ kg/s. Šedá tečkovaná je terminální rychlost $4{,}905$ m/s, ke které se obě křivky blíží zdola i shora. Zelená čárkovaná je $t \approx 2{,}30$ s, kdy modrá dosáhne 99 %.*

> [!pozor] Rozměry
> V obou modelech kontroluj jednotky: v $\dot v = -\frac{k}{m}v + g$ musí mít $\frac{k}{m}$ rozměr $\mathrm{s}^{-1}$, takže $k$ má rozměr kg/s. U eliminace mají $k$ a $T_{1/2}$ převrácené jednotky: s $T_{1/2}$ v hodinách vyjde $k$ v $\mathrm{h}^{-1}$.

## §6 Rovnice vyššího řádu a převod na soustavu · slajdy 18–21

> [!definice] Definice (lineární diferenciální rovnice řádu $n$) · slajd 18
> Ať $n \ge 1$ je přirozené číslo a $a_n, \dots, a_0$ jsou konstanty. Zápisu
> $$
> a_n\frac{\mathrm{d}^nx}{\mathrm{d}t^n}(t) + a_{n-1}\frac{\mathrm{d}^{n-1}x}{\mathrm{d}t^{n-1}}(t) + \dots + a_1\frac{\mathrm{d}x}{\mathrm{d}t}(t) + a_0x(t) = b(t)
> $$
> říkáme **lineární diferenciální rovnice řádu $n$** (s konstantními koeficienty), spojité funkci $b$ **pravá strana**. **Řešením** je funkce $u$ třídy $C^n$, která rovnici splňuje na intervalu $I$. **Počáteční podmínka** je $n$ požadavků
> $$
> \frac{\mathrm{d}^{n-1}x}{\mathrm{d}t^{n-1}}(t_0) = c_{n-1},\quad\dots,\quad \frac{\mathrm{d}x}{\mathrm{d}t}(t_0) = c_1,\quad x(t_0) = c_0.
> $$

^def-ldrn

> [!lidsky] Lidsky
> Stejná myšlenka jako u 1. řádu, jen se v rovnici objeví i vyšší derivace. Rovnice řádu $n$ potřebuje $n$ počátečních údajů: u pružiny (řád 2) musíš znát polohu i rychlost na začátku, samotná poloha nestačí. Opět jde o $D(x) = b$ pro lineární $D: C^n(I) \to C(I)$, takže řešení jsou $p + \ker D$. Zbývají dva problémy: popsat jádro (kolik lineárně nezávislých funkcí ho generuje?) a najít partikulární řešení (půjde variace konstant?).

> [!example] Příklad
> [[model závaží na pružině|Závaží na pružině]] $m\ddot y + c\dot y + ky = F_0\cos(\omega t)$ je rovnice řádu 2 s $a_2 = m$, $a_1 = c$, $a_0 = k$ a pravou stranou $b(t) = F_0\cos(\omega t)$. Počáteční podmínka je dvojice $y(t_0) = c_0$, $\dot y(t_0) = c_1$. Nepříklad: $\ddot x + \sin x = 0$ (kyvadlo) lineární není, $x$ je uvnitř sinu.

> [!veta] Tvrzení (převod rovnice řádu $n$ na soustavu 1. řádu) · slajdy 20–21
> Rovnici $D(x) = b$ řádu $n$ lze převést na „rovnici 1. řádu“
> $$
> \dot{\mathbf{x}} = A\cdot\mathbf{x} + \mathbf{b},
> $$
> kde **$\mathbf{x}$ a $\mathbf{b}$ jsou vektory funkcí a $A$ je [[matice]] $n\times n$**. Pro vektor počáteční podmínky $\mathbf{c}$ bude řešení
> $$
> \mathbf{u}(t) = e^{A(t - t_0)}\cdot\mathbf{c} + \int_{t_0}^{t}e^{A(t-s)}\cdot\mathbf{b}(s)\,\mathrm{d}s,
> $$
> **formálně stejně jako pro rovnici 1. řádu.** Co znamená $e^{A(t - t_0)}$ pro matici a proč vzorec platí, ukáže handout 13A.

^veta-prevod-na-soustavu

> [!lidsky] Lidsky
> Trik: neznámou nejsou jen $x$, ale celý „stav“ $(x, \dot x, \dots, x^{(n-1)})$. Derivace každé složky je buď další složka, nebo (u poslední) se vyjádří z rovnice. Tím vznikne soustava jako u [[model Romea a Julie|Romea a Julie]] a pro ni bude fungovat stejný vzorec, jen s maticí místo čísla. Stačí to pochopit pro $n = 2$.

> [!example] Příklad
> $\ddot x + 3\dot x + 2x = \cos t$. Polož $x_1 = x$, $x_2 = \dot x$. Pak $\dot x_1 = x_2$ a z rovnice $\dot x_2 = \ddot x = -2x_1 - 3x_2 + \cos t$, tedy
> $$
> \begin{pmatrix}\dot x_1\\ \dot x_2\end{pmatrix} = \begin{pmatrix}0 & 1\\ -2 & -3\end{pmatrix}\begin{pmatrix}x_1\\ x_2\end{pmatrix} + \begin{pmatrix}0\\ \cos t\end{pmatrix},\qquad \mathbf{c} = \begin{pmatrix}x(t_0)\\ \dot x(t_0)\end{pmatrix}.
> $$

> [!navic] Don't panic · slajd 21
> Obecný problém $2\times 2$: $\begin{pmatrix}\dot x_1\\ \dot x_2\end{pmatrix} = \begin{pmatrix}a & b\\ c & d\end{pmatrix}\begin{pmatrix}x_1\\ x_2\end{pmatrix} + \begin{pmatrix}b_1(t)\\ b_2(t)\end{pmatrix}$, $\begin{pmatrix}x_1(t_0)\\ x_2(t_0)\end{pmatrix} = \begin{pmatrix}c_1\\ c_2\end{pmatrix}$, je mírně zobecněný problém Romea a Julie z [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi|MA1 22]]. Výhoda maticového přístupu: půjde snadno nakreslit „portrét dynamiky“ řešení, a vlastnosti matice ([[vlastní číslo|vlastní čísla]] z LAG) určí, jak se systém chová. Doporučená nepovinná literatura (slajd 2): Arnold, *Ordinary differential equations*; Strogatz, *Nonlinear dynamics and chaos*; Wirkus a Swift, *A course in ordinary differential equations*.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že problém $\dot x = ax$, $x(t_0) = c$ má na intervalu $I$ jediné řešení.
> Ať $v$ je řešení. Pro $w(t) = v(t)e^{-a(t-t_0)}$ je $\dot w = (\dot v - av)e^{-a(t-t_0)} = 0$, takže **$w$ je na intervalu konstantní** (věta o nulové derivaci). Z $w(t_0) = c$ plyne $w \equiv c$, tedy **$v(t) = e^{a(t-t_0)}c$**.

> [!karta|02]- Proč je zobrazení $D: C^1(I) \to C(I)$, $x \mapsto \dot x - ax$ lineární?
> Derivace je lineární, proto $D\big(\sum r_ix_i\big) = \sum r_i\dot x_i - a\sum r_ix_i = \sum r_i(\dot x_i - ax_i) = $ **$\sum r_iD(x_i)$**. Linearita vyžaduje, aby **$a$ byla konstanta** a $x$ vystupovalo jen v první mocnině.

> [!karta|03]- Dokaž, že všechna řešení $D(x) = b$ jsou právě $p + \ker D$, kde $D(p) = b$.
> Je-li $D(x) = b$, pak **$D(x - p) = b - b = 0$**, tedy $x - p \in \ker D$. Obráceně pro $k \in \ker D$ je **$D(p + k) = b + 0 = b$**. Je to tatáž úvaha jako u soustav $A\mathbf{x} = \mathbf{b}$ v LAG.

> [!karta|04]- Čemu se rovná $\ker D$ pro $D(x) = \dot x - ax$ a jakou má dimenzi?
> **$\ker D = \operatorname{span}(t \mapsto e^{a(t-t_0)})$**: exponenciála do jádra patří, protože $\frac{\mathrm{d}}{\mathrm{d}t}e^{a(t-t_0)} = a\,e^{a(t-t_0)}$, a podle věty o řešení $\dot x = ax$ je každé řešení jejím násobkem. **Dimenze je 1**, proto má obecné řešení jeden volný parametr.

> [!karta|05]- Ověř, že $p(t) = \int_{t_0}^{t}e^{a(t-s)}b(s)\,\mathrm{d}s$ splňuje $\dot p = ap + b$.
> $p(t) = e^{at}\int_{t_0}^{t}e^{-as}b(s)\,\mathrm{d}s$. Derivace součinu a **věta o derivaci integrálu podle horní meze** ($b$ spojitá): $\dot p = a\,e^{at}\int_{t_0}^{t}e^{-as}b(s)\,\mathrm{d}s + e^{at}e^{-at}b(t) =$ **$a\,p(t) + b(t)$**.

> [!karta|06]- Proč počáteční podmínka $x(t_0) = c$ ve vzorci $u(t) = e^{a(t-t_0)}r + \int_{t_0}^{t}e^{a(t-s)}b(s)\,\mathrm{d}s$ vynutí $r = c$?
> V $t = t_0$ je $e^0r = r$ a **integrál přes interval nulové délky je $0$**. Tedy $u(t_0) = r$ a podmínka $u(t_0) = c$ dá **$r = c$**; to dokazuje i jednoznačnost řešení.

> [!karta|07]- Jaký předpoklad dělá variace konstant pro $\dot x = ax + b$ a jakou rovnici z něj dostaneš?
> Řešení hledáme ve tvaru **$u(t) = e^{a(t-t_0)}c(t)$** s funkcí $c$ místo konstanty. Po dosazení se členy $a\,e^{a(t-t_0)}c(t)$ odečtou a zbude **$\dot c(t) = e^{-a(t-t_0)}b(t)$**, což se vyřeší integrací (integrační konstanta = parametr z jádra).

> [!karta|08]- Jak souvisí eliminační konstanta $k$ s poločasem $T_{1/2}$ v modelu $\dot C = -kC$ a jaký má $k$ rozměr?
> Z $C(T_{1/2}) = e^{-kT_{1/2}}C_0 = \frac{C_0}{2}$ plyne **$k = \frac{\ln 2}{T_{1/2}}$**. Rozměr je **$1/\text{čas}$**: $\dot C$ má rozměr koncentrace/čas a stejný musí mít $kC$.

> [!karta|09]- Jak odvodíš terminální rychlost v modelu $m\dot v = -kv + mg$, aniž bys rovnici řešil?
> V ustáleném stavu se rychlost nemění, $\dot v = 0$, takže **$kv = mg$ a $v = \frac{gm}{k}$**. Totéž dá limita řešení: $e^{-\frac{k}{m}(t - t_0)} \to 0$, takže $v(t) \to g\frac{m}{k}$.

> [!karta|10]- Proč je množina řešení lineární rovnice řádu $n$ tvaru $p + \ker D$ a jaké dva problémy tím zbývají?
> Levá strana $x \mapsto a_nx^{(n)} + \dots + a_0x$ je **lineární zobrazení $D: C^n(I) \to C(I)$**, takže platí stejná úvaha jako u 1. řádu. Zbývá **popsat jádro** (kolik LN funkcí ho generuje) a **najít partikulární řešení** (zda půjde variace konstant).

> [!karta|11]- Jak převedeš rovnici $a_2\ddot x + a_1\dot x + a_0x = b$ ($a_2 \ne 0$) na soustavu $\dot{\mathbf{x}} = A\mathbf{x} + \mathbf{b}$?
> Polož **$x_1 = x$, $x_2 = \dot x$**. Pak $\dot x_1 = x_2$ a $\dot x_2 = -\frac{a_0}{a_2}x_1 - \frac{a_1}{a_2}x_2 + \frac{b}{a_2}$, tedy **$A = \begin{pmatrix}0 & 1\\ -a_0/a_2 & -a_1/a_2\end{pmatrix}$**, $\mathbf{b} = (0; b/a_2)^T$, počáteční podmínka $\mathbf{c} = (x(t_0); \dot x(t_0))^T$.

### Příklady na procvičení

> [!priklad|12]- Vyřeš $\dot x = 3x$, $x(0) = 2$.
> Homogenní rovnice s $a = 3$, $t_0 = 0$, $c = 2$: **$u(t) = 2e^{3t}$**. Kontrola: $\dot u = 6e^{3t} = 3u$, $u(0) = 2$.

> [!priklad|13]- Vzorcem pro řešení vyřeš $\dot x = 2x + 6$, $x(1) = 0$.
> $u(t) = e^{2(t-1)}\cdot 0 + \int_1^te^{2(t-s)}\cdot 6\,\mathrm{d}s = 6e^{2t}\Big[-\frac{e^{-2s}}{2}\Big]_1^t = 3e^{2t}(e^{-2} - e^{-2t})$, tedy **$u(t) = 3e^{2(t-1)} - 3$**. Kontrola: $\dot u = 6e^{2(t-1)} = 2u + 6$, $u(1) = 0$.

> [!priklad|14]- Variací konstant vyřeš $\dot x = x + t$, $x(0) = 1$.
> Homogenní: $e^tc$. Variace $u = e^tc(t)$ dá $\dot c = te^{-t}$, per partes $c(t) = -(t + 1)e^{-t} + K$, takže $u(t) = -(t + 1) + Ke^t$. Z $u(0) = -1 + K = 1$ je $K = 2$: **$u(t) = 2e^t - t - 1$**. Kontrola: $\dot u = 2e^t - 1 = u + t$.

> [!priklad|15]- Vyřeš $\dot x = -x + e^{-t}$, $x(0) = 0$.
> Variace $u = e^{-t}c(t)$ dá $\dot c(t) = e^{t}e^{-t} = 1$, tedy $c(t) = t + K$ a $u(t) = (t + K)e^{-t}$. Z $u(0) = K = 0$: **$u(t) = te^{-t}$**. Pravá strana je tu „v jádře“, proto se objeví násobek $t$. Kontrola: $\dot u = e^{-t} - te^{-t} = -u + e^{-t}$.

> [!priklad|16]- Tiletamin má u kočky poločas 150 min. Urči eliminační konstantu a za jak dlouho klesne koncentrace na 10 %.
> **$k = \frac{\ln 2}{150} \approx 0{,}00462\ \mathrm{min}^{-1}$**. Z $e^{-kt} = 0{,}1$ plyne $t = \frac{\ln 10}{k} = 150\log_2 10 \approx$ **$498$ min** (asi 8,3 h).

> [!priklad|17]- Parašutista $m = 80$ kg, padák s $k = 160$ kg/s, $g = 9{,}81\ \mathrm{m/s^2}$, start z klidu. Urči terminální rychlost a kdy dosáhne 99 % z ní.
> $v_{term} = \frac{gm}{k} =$ **$4{,}905$ m/s**, $\frac{k}{m} = 2\ \mathrm{s}^{-1}$ a $v(t) = 4{,}905(1 - e^{-2t})$. Z $e^{-2t} = 0{,}01$: **$t = \frac{\ln 100}{2} \approx 2{,}30$ s**.

> [!priklad|18]- Převeď $\ddot x + 3\dot x + 2x = \cos t$ na soustavu $\dot{\mathbf{x}} = A\mathbf{x} + \mathbf{b}$.
> $x_1 = x$, $x_2 = \dot x$: $\dot x_1 = x_2$, $\dot x_2 = -2x_1 - 3x_2 + \cos t$. **$A = \begin{pmatrix}0 & 1\\ -2 & -3\end{pmatrix}$, $\mathbf{b}(t) = \begin{pmatrix}0\\ \cos t\end{pmatrix}$.**

> [!priklad|19]- Zapiš Newtonův zákon ochlazování $\dot T = -k(T - T_{env})$, $T(0) = T_0$ jako lineární rovnici 1. řádu a ověř vzorcem jeho řešení.
> $a = -k$, $b(t) = kT_{env}$, $t_0 = 0$. Vzorec: $T(t) = e^{-kt}T_0 + \int_0^te^{-k(t-s)}kT_{env}\,\mathrm{d}s = e^{-kt}T_0 + T_{env}(1 - e^{-kt})$, tedy **$T(t) = (T_0 - T_{env})e^{-kt} + T_{env}$**, stejně jako v MA1 22.

---
← [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi|10. 12. 2026 Derivování mocninných řad a modely s diferenciálními rovnicemi]]

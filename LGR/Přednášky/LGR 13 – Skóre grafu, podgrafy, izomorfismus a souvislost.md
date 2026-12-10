---
predmet: LGR
prednaska: 13
datum: 2026-11-19
zdroj: "handout 8, slajdy 8–20 a 23 (slajdy 21–22 o doplňku grafu a vzdálenosti zde nejsou)"
tags: [prednaska, LGR]
---

# LGR 13 – Skóre grafu, podgrafy, izomorfismus a souvislost

*Přednáška 13 · čtvrtek 19. 11. 2026* · [[LGR – Logika a grafy|LGR]] · [handout 8 ↗](https://math.fel.cvut.cz/en/people/gollova/lgr/lgr_8.pdf)

Témata: `stupeň vrcholu` · `handshaking lemma` · `regulární graf` · `skóre grafu` · `věta o skóre` · `multigraf` · `podgraf, faktor, indukovaný podgraf` · `izomorfismus grafů` · `cesta Pn, kružnice Cn` · `sled, tah, cesta, kružnice` · `lemma o zkrácení na cestu` · `souvislost, komponenty`

Minule jsme definovali [[graf]] jako dvojici množin $(V, E)$ a viděli první speciální grafy. Dnes se z grafu začnou počítat čísla: kolik hran vede z každého vrcholu (stupeň, skóre) a jak poznat, zda daná posloupnost stupňů vůbec nějakému grafu patří. Pak přijde, kdy jsou dva grafy „stejné“ (izomorfismus), jak z grafu vybírat menší grafy (podgrafy) a jak se po grafu chodí (sled, tah, cesta), což vede k souvislosti. Celá přednáška je základ ke 2. semestrálnímu testu (grafy).

## §0 Přehled na jedné stránce

| pojem | co to je | pozor na |
|---|---|---|
| [[stupeň vrcholu]] $d(v)$ | počet hran, které z $v$ vedou | smyčka obecného grafu se počítá dvakrát |
| [[lemma o podávání rukou\|handshaking lemma]] | $\sum_{v \in V} d(v) = 2\lvert E \rvert$ | ⇒ sudý počet vrcholů lichého stupně |
| [[regulární graf]] | všechny vrcholy stejného stupně $r$ | $n$ i $r$ lichá: takový graf neexistuje |
| [[skóre grafu]] | stupně všech vrcholů sestupně | izomorfní ⇒ stejné skóre, **ne naopak** |
| [[věta o skóre]] | $(d_1, \dots, d_n)$ je skóre ⟺ zkrácená posloupnost je skóre | odečti 1 od dalších $d_1$ čísel a **setřiď** |
| [[věta o skóre obecného grafu]] | se smyčkami a paralelními hranami stačí sudý součet | pro obyčejný graf sudý součet nestačí |
| [[podgraf]], [[faktor grafu]], [[indukovaný podgraf]] | $V' \subseteq V$, $E' \subseteq E$; faktor $V' = V$; indukovaný: všechny hrany mezi $V'$ | indukovaný podgraf je určen jen množinou $V'$ |
| [[izomorfní grafy]] | bijekce $f$ zachovávající hrany oběma směry | „dají se nakreslit stejně“ |
| [[cesta]] $P_n$, [[kružnice]] $C_n$ | $n$ hran; $P_n$ má $n + 1$ vrcholů, $C_n$ jen $n$ | $P_0$ je bod, kružnice má aspoň 3 hrany |
| [[sled]] → [[tah]] → [[cesta]] → [[kružnice]] | procházka; bez opakování hran; bez opakování vrcholů; uzavřená cesta | každá cesta je tah, každý tah je sled |
| [[lemma o zkrácení na cestu]] | ze sledu z $u$ do $v$ jde vystřihnout cestu z $u$ do $v$ | cesta není delší než sled |
| [[souvislý graf]], [[komponenta souvislosti]] | mezi každými dvěma vrcholy cesta; maximální souvislé kusy | stačí ověřit sled |

## §1 Stupeň vrcholu a handshaking lemma

> [!definice] Stupeň vrcholu · handout 8, slajd 8
> *Stupeň vrcholu* $v$ je počet [[hrana|hran]], které jsou incidentní s vrcholem $v$. Značí se $d(v)$, případně $\deg(v)$. V obecném grafu (§2) se smyčka $\varepsilon(e) = \{v\}$ počítá do $d(v)$ **dvakrát**.

^def-stupen

> [!lidsky] Lidsky
> Kolik čar vychází z tečky. Na večírku, kde hrana znamená „podali si ruku“, je stupeň člověka počet lidí, se kterými si podal ruku.

> [!example] Příklad
> V grafu $G = (\{1, \dots, 6\}, \{12, 13, 14, 15, 23, 24, 25, 36\})$ (nakreslený v §2) je $d(1) = 4$ (sousedé 2, 3, 4, 5), $d(2) = 4$, $d(3) = 3$, $d(4) = d(5) = 2$, $d(6) = 1$. V $K_n$ má každý vrchol stupeň $n - 1$, v [[diskrétní graf|diskrétním grafu]] stupeň 0.

> [!veta] Handshaking lemma (lemma o podávání rukou) · handout 8, slajd 8
> ==Pro každý graf $G = (V, E)$== platí **$\sum_{v \in V} d(v) = 2\lvert E \rvert$**.
>
> **Důsledek:** každý graf má **sudý počet vrcholů lichého stupně**.
>
> > [!note]- Důkaz
> > Sečti, kolikrát se která hrana objeví v součtu stupňů. Hrana $\{u, v\}$ přispěje jedničkou do $d(u)$ a jedničkou do $d(v)$, tedy přesně 2 (smyčka v obecném grafu taky 2, proto se počítá dvakrát). Součet je proto $2\lvert E \rvert$.
> >
> > Důsledek: součet stupňů je sudý. Sudé stupně dají sudý příspěvek, takže i součet lichých stupňů je sudý, a součet lichých čísel je sudý jen při sudém počtu sčítanců.

^veta-handshaking

> [!lidsky] Lidsky
> Při každém podání ruky jsou ve hře dvě ruce. Když každý řekne, kolikrát si podal ruku, a čísla sečteš, dostaneš dvojnásobek počtu podání ruky. Proto taky nemůže být lichý počet lidí, kteří si podali ruku lichým počtem lidí.

> [!example] Příklad
> Pro stupně $(4, 4, 3, 2, 2, 1)$: $4 + 4 + 3 + 2 + 2 + 1 = 16 = 2 \cdot 8$, graf s tímto skóre má **8 hran**. Vrcholy lichého stupně jsou dva (stupně 3 a 1), sudý počet. Naopak posloupnost $(3, 3, 3, 3, 3)$ skóre být nemůže: součet 15 je lichý.

> [!definice] Regulární graf · handout 8, slajd 9
> Graf je *regulární* (přesněji *$r$-regulární*), mají-li všechny jeho vrcholy stejný [[stupeň vrcholu|stupeň]] (stupeň $r$).

^def-regularni

> [!lidsky] Lidsky
> Všichni na večírku si podali ruku se stejným počtem lidí.

> [!example] Příklad
> $K_4$ je 3-regulární, [[kružnice]] $C_5$ je 2-regulární, $D_3$ je 0-regulární. $K_{2,3}$ regulární není: vrcholy první partity mají stupeň 3, druhé stupeň 2.

> [!navic] Pozorování · slajd 9
> - $K_n$ je $(n - 1)$-regulární.
> - $K_{m,n}$ je regulární, právě když $m = n$ (vrcholy jedné partity mají stupeň $n$, druhé $m$).
> - Pro $n$ i $r$ lichá **neexistuje** $r$-regulární graf na $n$ vrcholech: součet stupňů $n \cdot r$ by byl lichý, ale podle [[lemma o podávání rukou|handshaking lemmatu]] je to $2\lvert E \rvert$.

## §2 Skóre grafu a věta o skóre

> [!definice] Skóre grafu · handout 8, slajd 10
> Buď $G$ graf o $n$ vrcholech. *Skóre grafu* je $n$-tice stupňů jeho vrcholů setříděná sestupně (nerostoucí).

^def-skore

> [!lidsky] Lidsky
> Seznam „kolik čar má která tečka“, od největšího čísla. Které číslo patří které tečce, se zapomene.

> [!example] Příklad
> Graf $G$ z §1 má skóre $(4, 4, 3, 2, 2, 1)$. $K_4$ má skóre $(3, 3, 3, 3)$, cesta $P_3$ (4 vrcholy v řadě) $(2, 2, 1, 1)$.

Otázka „existuje (obyčejný) graf s daným skóre?“ se řeší větou, která posloupnost zkrátí o jedno číslo a problém převede na menší.

> [!veta] Věta o skóre · handout 8, slajd 10
> ==Buď $(d_1, \dots, d_n)$ nerostoucí posloupnost přirozených čísel.== **$(d_1, \dots, d_n)$ je [[skóre grafu|skóre]] obyčejného [[graf|grafu]] o $n$ vrcholech, právě když posloupnost**
> $$
> (d_2 - 1, \dots, d_k - 1, d_{k+1}, \dots, d_n), \qquad k = d_1 + 1,
> $$
> **po sestupném setřídění je skóre obyčejného grafu o $n - 1$ vrcholech.** Tedy: první číslo $d_1$ škrtni a od **následujících $d_1$ čísel** odečti 1.
>
> > [!note]- Důkaz ⇐ (zpětná konstrukce)
> > Buď $G_{n-1}$ graf se skóre $(d_2 - 1, \dots, d_k - 1, d_{k+1}, \dots, d_n)$. Přidáme nový vrchol a spojíme ho hranou s těmi $d_1$ vrcholy, které mají stupně $d_2 - 1, \dots, d_k - 1$. Těm se stupeň zvýší o 1, nový vrchol má stupeň $d_1$, ostatní se nezmění. Vznikne graf $G_n$ o $n$ vrcholech se skóre $(d_1, \dots, d_n)$. (Nový vrchol nemá smyčku ani dvojitou hranu, takže graf je obyčejný.)
>
> > [!note]- Důkaz ⇒ (prohazování hran)
> > Buď $G_n$ obyčejný graf s vrcholy $1, \dots, n$, kde $d(i) = d_i$. Chceme, aby vrchol 1 byl spojený **přesně** s vrcholy $2, \dots, k$; pak stačí vrchol 1 smazat a zbylý graf má skóre $(d_2 - 1, \dots, d_k - 1, d_{k+1}, \dots, d_n)$.
> >
> > Jenže hrany z 1 nemusí vést do $2, \dots, k$. Kolik hran vede z 1 do vrcholů $i > k$, právě tolik je vrcholů $j \leq k$, které s 1 spojené **nejsou**. Zpracujeme je po dvojicích: vezmeme jedno $j \leq k$ nespojené s 1 a jedno $i > k$ spojené s 1. Posloupnost je nerostoucí a $j < i$, proto $d_j \geq d_i \geq 1$.
> >
> > Najdeme soused $\ell$ vrcholu $j$, který **není** $i$ a **není** soused $i$ (proč existuje, viz box Pozor níže). Pak hrany $\{1, i\}$ a $\{j, \ell\}$ vyhodíme a přidáme $\{1, j\}$ a $\{\ell, i\}$. Každý ze čtyř vrcholů $1, i, j, \ell$ jednu hranu ztratil a jednu získal, **skóre se nezmění**, a vrchol 1 je teď spojený s $j$ místo s $i$. Opakujeme pro všechny dvojice, nejvýš $d_1$-krát.

^veta-o-skore

> [!pozor] Díra v důkazu: vznikne zase obyčejný graf?
> Při výměně $\{j, \ell\} \to \{\ell, i\}$ by mohla vzniknout **smyčka** (kdyby $\ell = i$) nebo **paralelní hrana** (kdyby $\{\ell, i\}$ už byla hrana). Proto se $\ell$ musí vybrat opatrně. Že vhodné $\ell$ existuje, ukáže počítání:
> - Vrchol $j$ má $d_j$ sousedů a vrchol 1 mezi nimi není.
> - „Špatní“ sousedé $j$ jsou $i$ sám a sousedé vrcholu $i$. Vrchol $i$ má $d_i$ sousedů, jeden z nich je 1, a ten soused $j$ není. Zbývá nejvýš $d_i - 1$ kandidátů.
> - Je-li navíc $i$ soused $j$ (přibude špatný soused $i$), je i $j$ soused $i$, a $j$ není soused sám sebe (jeden kandidát odpadne). Počet se nezvýší.
> - Špatných sousedů $j$ je tedy nejvýš $d_i - 1 < d_i \leq d_j$, takže aspoň jeden soused $\ell$ je dobrý.

> [!obrazek] Prohození hran v důkazu ⇒
> ![[lgr13-prohozeni.png]]
> *Červeně hrany, které se vyhodí ($1i$, $j\ell$), zeleně hrany, které se přidají ($1j$, $\ell i$), šedě čárkovaně hrany, které v grafu v tu chvíli nejsou. Vrchol $\ell$ musí být různý od $i$ a nesmí s ním už sousedit.*

> [!lidsky] Lidsky
> Vrchol s největším stupněm se vždycky dá napojit na ty „nejžíznivější“ vrcholy (s největšími stupni). Když ho tak napojíš a smažeš, zbydou menší požadavky, které řešíš znovu. Proto stačí opakovat jednoduchý krok, dokud nezbydou samé nuly (graf existuje: diskrétní) nebo nevyjde nesmysl (graf neexistuje).

> [!example] Příklad (slajd 11): existuje graf se skóre $(4, 4, 3, 2, 2, 1)$?
> $$
> (4, 4, 3, 2, 2, 1) \;\to\; (3, 2, 1, 1, 1) \;\to\; (1, 0, 0, 1) \sim (1, 1, 0, 0) \;\to\; (0, 0, 0).
> $$
> V prvním kroku škrtneme 4 a od dalších čtyř čísel $4, 3, 2, 2$ odečteme 1. Ve druhém škrtneme 3 a odečteme od $2, 1, 1$. Výsledek $(1, 0, 0, 1)$ **musíme setřídit** na $(1, 1, 0, 0)$, teprve pak pokračovat. $(0, 0, 0)$ je skóre diskrétního grafu $D_3$, takže **ano**, graf existuje.
>
> Graf se sestrojí zpětně podle důkazu ⇐: k $D_3$ přidáváme vrcholy a spojujeme je. Vyjde $G = (\{1, \dots, 6\}, \{12, 13, 14, 15, 23, 24, 25, 36\})$ s 8 hranami.

> [!obrazek] Věta o skóre krok za krokem
> ![[lgr13-havel-hakimi.png]]
> *Vlevo posloupnosti; šedě čísla, od kterých se odečítá 1, červeně škrtnuté první číslo. Vpravo graf sestrojený zpětně: modře hrany z vrcholu 1 (první krok), oranžově z vrcholu 2 (druhý krok), zeleně hrana 36 (krok $(1, 1, 0, 0) \to (0, 0, 0)$).*

> [!pozor] Kdy posloupnost skóre není
> - Vyjde **záporné číslo**: $(3, 3, 3, 1) \to (2, 2, 0) \to (1, -1)$, není skóre (i když součet 10 je sudý).
> - $d_1 > n - 1$: vrchol nemůže mít víc sousedů, než je ostatních vrcholů. $(5, 3, 3, 2, 1)$ má $n = 5$ a $d_1 = 5 > 4$, není skóre.
> - Lichý součet: neprojde už [[lemma o podávání rukou|handshaking lemma]].
>
> Sudý součet je pro obyčejný graf **nutný, ale ne postačující**.

### Obecné grafy: stačí sudý součet

> [!definice] Obecný graf · handout 8, slajdy 6–7
> *Obecný graf* je trojice $G = (V, E, \varepsilon)$, kde $V$ je neprázdná konečná množina vrcholů, $E$ konečná množina hran a $\varepsilon$ přiřazuje každé hraně $e$ množinu $\{u, v\}$ jejích koncových vrcholů ($u = v$ je povoleno). Hrana s $\varepsilon(e) = \{u\}$ je *smyčka*, hrany se stejnými konci jsou *paralelní*. Graf bez paralelních hran je *prostý*; prostý bez smyček je obyčejný graf $(V, E)$.

^def-obecny-graf

> [!lidsky] Lidsky
> Hrany už nejsou jen dvojice vrcholů, ale samostatné objekty se jménem. Proto jich mezi dvěma vrcholy může být víc a hrana smí vést z vrcholu zpátky do něj. Takovému grafu se říká i multigraf.

> [!example] Příklad
> $V = \{1, 2\}$, $E = \{a, b, c\}$, $\varepsilon(a) = \varepsilon(b) = \{1, 2\}$, $\varepsilon(c) = \{1\}$: hrany $a$, $b$ jsou paralelní, $c$ je smyčka. Stupně: $d(1) = 1 + 1 + 2 = 4$, $d(2) = 2$; součet $6 = 2 \cdot 3$ hran.

> [!veta] Tvrzení (skóre obecného grafu) · handout 8, slajd 11
> ==Buď $(d_1, \dots, d_n)$ nerostoucí posloupnost přirozených čísel.== **Je skóre obecného grafu, právě když $\sum_{i=1}^{n} d_i$ je sudý.**
>
> > [!note]- Důkaz
> > ⇒: handshaking lemma (smyčka se počítá dvakrát, takže platí i pro obecné grafy).
> >
> > ⇐: Je-li součet sudý, je vrcholů lichého stupně sudý počet. Spáruj je a každou dvojici spoj jednou hranou. Teď má každý vrchol ještě „dluh“ sudé velikosti: sudé $d_i$, nebo $d_i - 1$ u lichých. Splatíš ho smyčkami, každá přidá 2.

^veta-skore-obecneho

> [!lidsky] Lidsky
> Smyčky a paralelní hrany dovolí „vyřídit“ jakýkoli sudý požadavek na místě, bez ohledu na sousedy. Proto zbude jen podmínka parity. Obyčejný graf je přísnější: hrana musí vést do jiného vrcholu, a ten ji musí unést.

> [!obrazek] Multigraf se skóre $(4, 4, 3, 2, 2, 1)$
> ![[lgr13-multigraf.png]]
> *Zeleně jediná „opravdová“ hrana mezi oběma vrcholy lichého stupně (3 a 6), oranžově smyčky, každá přidá ke stupni 2.*

## §3 Podgrafy

> [!definice] Podgraf, faktor, indukovaný podgraf · handout 8, slajd 12
> Buď $G = (V, E)$ obyčejný [[graf]].
> - *Podgraf* grafu $G$ je graf $G' = (V', E')$, kde $V' \subseteq V$ a $E' \subseteq E$ (koncové vrcholy každé hrany z $E'$ musí ležet ve $V'$, aby $G'$ byl graf).
> - Podgraf $G'$ je *faktor* grafu $G$, jestliže obsahuje všechny vrcholy: $V' = V$.
> - Podgraf $G'$ je *podgraf indukovaný množinou $V'$*, jestliže $E'$ obsahuje **všechny** hrany grafu $G$, které mají oba koncové vrcholy ve $V'$.

^def-podgraf

> [!lidsky] Lidsky
> Podgraf: z grafu něco vygumuješ, vrcholy i hrany (s vrcholem musí zmizet i jeho hrany). Faktor: gumuješ jen hrany, tečky zůstanou všechny. Indukovaný podgraf: gumuješ jen tečky (i s jejich hranami), ze zbylých hran nesmíš vygumovat žádnou.

> [!example] Příklad (slajd 13)
> $G = K_5$ na $\{1, 2, 3, 4, 5\}$. Podgraf indukovaný $\{1, 2, 3, 4\}$ je $K_4$ (vyhodili jsme vrchol 5 a jeho hrany). $D_5$ a kružnice $C_5 = (V, \{12, 23, 34, 45, 51\})$ jsou faktory (vyhodili jsme jen hrany). Kružnice $C_4 = (\{1, 2, 3, 4\}, \{12, 23, 34, 41\})$ je podgraf, ale ani faktor, ani indukovaný: chybí vrchol 5 i hrany 13, 24.

> [!obrazek] Podgraf, faktor a indukovaný podgraf
> ![[lgr13-podgrafy.png]]
> *Graf $G$ s 8 hranami a tři jeho podgrafy. Modře hrany, které zůstaly, šedě čárkovaně vyhozené hrany, šedé tečky vyhozené vrcholy. Podgraf $C_4$ na $\{2, 3, 4, 5\}$ není indukovaný: chybí hrana 35, kterou indukovaný podgraf na téže množině obsahuje.*

> [!navic] Indukovaný podgraf je určen množinou vrcholů
> Pro danou $V'$ existuje **jediný** indukovaný podgraf, kdežto podgrafů s vrcholy $V'$ je obecně mnoho (libovolná podmnožina hran mezi nimi). Proto se indukovaný podgraf někdy zapisuje jen jako $G[V']$.

## §4 Izomorfismus grafů

> [!definice] Izomorfní grafy · handout 8, slajd 14
> Obyčejné [[graf|grafy]] $G_1 = (V_1, E_1)$ a $G_2 = (V_2, E_2)$ jsou *izomorfní*, jestliže existuje bijekce $f : V_1 \to V_2$ taková, že
> $$
> \{u, v\} \in E_1 \iff \{f(u), f(v)\} \in E_2 .
> $$
> Bijekce $f$ se nazývá *izomorfismus*.

^def-izomorfni

> [!lidsky] Lidsky
> Grafy jsou izomorfní, když se dají nakreslit stejně: liší se jen jmény vrcholů. Izomorfismus je „přejmenování“ vrcholů, po kterém hrany sedí přesně (žádná nechybí a žádná nepřebývá).

> [!example] Příklad
> Graf $G_1 = (\{1, \dots, 6\}, \{12, 13, 14, 15, 23, 24, 25, 36\})$ ze §2 a graf $G_2$ nakreslený jako „kosočtverec“ na obrázku jsou izomorfní, izomorfismus je
> $$
> f :\; 1 \mapsto 3,\; 2 \mapsto 5,\; 3 \mapsto 2,\; 4 \mapsto 4,\; 5 \mapsto 6,\; 6 \mapsto 1 .
> $$
> Kontrola jedné hrany: $\{3, 6\} \in E_1$ a $\{f(3), f(6)\} = \{2, 1\} \in E_2$. Stejně se ověří všech 8 hran. Nepříklad: $C_4$ a $P_3$ mají oba 4 vrcholy, ale $C_4$ má 4 hrany a $P_3$ jen 3, izomorfní nejsou.

> [!obrazek] Dva obrázky téhož grafu
> ![[lgr13-izomorfismus.png]]
> *Vlevo $G_1$ jako řada vrcholů s oblouky (vznikl zpětnou konstrukcí ze §2), pod čísly vrcholů oranžově jejich obrazy $f(v)$. Vpravo $G_2$. Modrá hrana 36 v $G_1$ odpovídá modré hraně 21 v $G_2$.*

> [!pozor] Stejné skóre neznamená izomorfní (slajd 14)
> Izomorfní grafy mají stejné [[skóre grafu|skóre]] ($f$ přenáší sousedy, takže $d(v) = d(f(v))$). **Opačně to neplatí.** Oba grafy na obrázku mají skóre $(3, 2, 2, 2, 1)$:
> - $G_1$ je trojúhelník s „ocáskem“ délky 2, $G_2$ je čtverec s jedním přívěskem.
> - V $G_1$ má vrchol stupně 3 tři sousedy stupně 2, v $G_2$ má vrchol stupně 3 souseda stupně 1.
> - $G_2$ obsahuje [[kružnice|kružnici]] délky 4 (jako [[podgraf]]), $G_1$ ne; $G_1$ obsahuje trojúhelník, $G_2$ ne.
>
> Izomorfismus by musel zachovat i tohle, takže **izomorfní nejsou**.

> [!obrazek] Neizomorfní grafy se skóre $(3, 2, 2, 2, 1)$
> ![[lgr13-stejne-skore.png]]
> *Oranžově vrchol stupně 3. V $G_1$ leží na trojúhelníku (zeleně), v $G_2$ na čtverci, tedy kružnici délky 4 (zeleně).*

> [!navic] Jak dokazovat, že grafy izomorfní nejsou
> Najdi vlastnost, kterou izomorfismus zachovává a kterou má jen jeden z grafů: počet vrcholů, počet hran, skóre, stupně sousedů, počet trojúhelníků, kružnice dané délky jako podgraf, [[souvislý graf|souvislost]], [[bipartitní graf|bipartitnost]]. Naopak „jsou izomorfní“ se dokazuje **vypsáním bijekce** a kontrolou všech hran.

## §5 Cesty a kružnice jako grafy

> [!definice] Cesta $P_n$ a kružnice $C_n$ · handout 8, slajdy 15–16
> - Pro $n \geq 0$ je *cesta (délky $n$)* graf izomorfní grafu s vrcholy $V = \{0, 1, \dots, n\}$ a hranami $E = \{\{0, 1\}, \{1, 2\}, \dots, \{n - 1, n\}\}$. Značí se $P_n$, její *délka* je počet hran: $\mathrm{len}(P_n) = n$.
> - Pro $n \geq 3$ je *kružnice (délky $n$)* graf izomorfní grafu s vrcholy $V = \{1, \dots, n\}$ a hranami $E = \{\{1, 2\}, \{2, 3\}, \dots, \{n - 1, n\}, \{n, 1\}\}$. Značí se $C_n$.

^def-cesta-kruznice

> [!lidsky] Lidsky
> Cesta: tečky navlečené na provázek, $n$ úseků a $n + 1$ teček. Kružnice: provázek zavázaný do kruhu, $n$ úseků a $n$ teček. Délka je vždy počet **hran**, ne vrcholů.

> [!example] Příklad
> $P_4$: vrcholy $0, 1, 2, 3, 4$, hrany $01, 12, 23, 34$, délka 4. $P_0$ je jediný vrchol bez hran (*triviální cesta*), délka 0. $C_3$ je trojúhelník, nejmenší kružnice v obyčejném grafu. $C_5$ je pětiúhelník.

> [!obrazek] Cesty a kružnice
> ![[lgr13-cesty-kruznice.png]]
> *Nahoře $P_0$ a $P_4$ (5 vrcholů, 4 hrany), dole $C_3$ a $C_5$ (5 vrcholů, 5 hran).*

> [!pozor] Krajní případy (slajd 16)
> - Jednovrcholový graf bez hran je triviální **cesta** délky 0, ale **není kružnice**.
> - Kružnice jako obyčejný graf má délku $n \geq 3$. V obecném grafu by šlo mluvit i o kružnici délky 1 (smyčka) a 2 (dvě paralelní hrany).

## §6 Sled, tah, cesta a kružnice v grafu

Teď se po daném grafu „chodí“. Procházka je posloupnost, ne graf.

> [!definice] Sled · handout 8, slajd 17
> *Sled (délky $k$)* v [[graf|grafu]] $G$ je posloupnost vrcholů a [[hrana|hran]]
> $$
> v_0, e_1, v_1, e_2, \dots, v_{k-1}, e_k, v_k,
> $$
> ve které je hrana $e_i$ incidentní s vrcholy $v_{i-1}$ a $v_i$ pro každé $i = 1, \dots, k$. Sled je *uzavřený*, jestliže $v_0 = v_k$. *Triviální sled* obsahuje jediný vrchol a žádnou hranu.
>
> V obyčejném grafu je sled určen posloupností vrcholů, píše se $v_0 - v_1 - \dots - v_k$.

^def-sled

> [!lidsky] Lidsky
> Procházka po grafu, při které smíš chodit jen po hranách a cokoli opakovat: vracet se, kroužit, jít po stejné hraně znovu. Délka je počet kroků (prošlých hran, i opakovaných).

> [!example] Příklad
> V trojúhelníku $C_3$ s vrcholy $1, 2, 3$ je $1 - 2 - 1 - 3$ sled délky $3$ (hranu $\{1, 2\}$ prošel dvakrát), $1 - 2 - 3 - 1$ uzavřený sled délky $3$ a samotný vrchol $2$ triviální sled délky $0$. Posloupnost $1 - 3 - 3$ sled není: smyčka $\{3, 3\}$ v obyčejném grafu neexistuje.

> [!definice] Tah, cesta, kružnice v grafu · handout 8, slajd 18
> - *Tah* je sled, ve kterém se **neopakují hrany**. *Uzavřený tah* je uzavřený sled bez opakování hran.
> - *Cesta* je tah, ve kterém se **neopakují vrcholy** (s jedinou výjimkou: smí být $v_0 = v_k$).
> - *Kružnice* je uzavřená cesta, která má aspoň jednu hranu (v obyčejném grafu má pak automaticky aspoň tři hrany).
>
> Triviální sled je (uzavřený) tah i cesta, není to ale kružnice.

^def-tah-cesta

> [!lidsky] Lidsky
> Čím dál přísnější procházky. Sled: cokoli. Tah: po žádném „mostě“ dvakrát (jako kreslení obrázku jedním tahem). Cesta: navíc žádné místo dvakrát. Kružnice: cesta, která se vrátí na start.

> [!example] Příklad
> Graf $G = (\{1, \dots, 7\}, \{12, 23, 14, 25, 26, 45, 56, 67\})$:
> - $1 - 2 - 5 - 6 - 2 - 5 - 4$ je **sled**, ne tah: hrana 25 je v něm dvakrát.
> - $1 - 2 - 5 - 6 - 2 - 3$ je **tah**, ne cesta: hrany se neopakují, ale vrchol 2 ano.
> - $1 - 2 - 3$ je **cesta** (a zároveň podgraf izomorfní $P_2$).
> - $2 - 5 - 6 - 2$ je **kružnice** délky 3.
> - Samotný vrchol 1 je triviální sled, tah i cesta, ne kružnice.

> [!obrazek] Sled, tah, cesta a kružnice
> ![[lgr13-sled-tah-cesta.png]]
> *Tentýž graf čtyřikrát. Oranžově použité hrany a vrcholy, číslo u hrany = kolikrát se po ní jde. Červeně to, co se opakuje: hrana 25 ve sledu, vrchol 2 v tahu.*

> [!navic] Cesta a kružnice dvakrát (slajd 19)
> Cesta v grafu jde chápat i jako **podgraf**, který je izomorfní $P_t$ pro nějaké $t \geq 0$, a kružnice jako podgraf izomorfní $C_t$. Používá se obojí podle potřeby: posloupnost i podgraf z jejích vrcholů a hran. Sled ani tah s opakováním podgrafem „nejsou“, opakování by se ztratilo.

## §7 Lemma o zkrácení na cestu a souvislost

> [!veta] Lemma o zkrácení na cestu · handout 8, slajd 20
> ==Pokud v grafu $G$ existuje sled z vrcholu $u$ do vrcholu $v$==, pak **v něm existuje i cesta z $u$ do $v$, která není delší než daný sled.**
>
> > [!note]- Důkaz
> > Mějme [[sled]] $u = v_0 - v_1 - \dots - v_n = v$.
> > 1. Je-li $u = v$, stačí triviální cesta (jediný vrchol $u$, délka 0). Pozor: uzavřený sled $v_0 - v_1 - v_0$ sám cestou není, hrana $v_0 v_1$ se v něm opakuje.
> > 2. Neopakují-li se ve sledu vrcholy, je to už cesta: s různými vrcholy se nemůže opakovat ani hrana.
> > 3. Opakuje-li se vrchol, $v_i = v_j$ pro $i < j$, vyhodíme úsek mezi nimi:
> > $$
> > v_0 - \dots - v_i - \underbrace{v_{i+1} - \dots - v_j}_{\text{vyhodit}} - v_{j+1} - \dots - v_n .
> > $$
> > Zbytek $v_0 - \dots - v_i - v_{j+1} - \dots - v_n$ je zase sled (hrana $v_j v_{j+1}$ vede z $v_i = v_j$), z $u$ do $v$ a kratší. Opakujeme, dokud se nějaký vrchol opakuje; délka pokaždé klesne, takže postup skončí, a to cestou.

^veta-zkraceni

> [!lidsky] Lidsky
> Když se při procházce vrátíš na místo, kde už jsi byl, celou smyčku mezi tím můžeš vynechat: z „domu“ jsi došel do „domu“ zbytečně. Po vyškrtání všech takových smyček zbude cesta bez opakování a kratší (nebo stejně dlouhá).

> [!example] Příklad
> V grafu z §6 je $1 - 2 - 5 - 6 - 2 - 3$ tah z 1 do 3. Vrchol 2 se opakuje, vyhodíme úsek $5 - 6 - 2$ a dostaneme cestu $1 - 2 - 3$ délky 2 (místo 5).

> [!obrazek] Zkrácení sledu na cestu
> ![[lgr13-zkraceni.png]]
> *Šedě čárkovaně vystřižená smyčka $2 - 5 - 6 - 2$, oranžově výsledná cesta $1 - 2 - 3$.*

> [!definice] Souvislý graf · handout 8, slajd 20
> Graf $G$ je *souvislý*, pokud mezi každými dvěma jeho vrcholy existuje [[cesta]].

^def-souvisly

> [!lidsky] Lidsky
> Graf je „z jednoho kusu“: z každé tečky se dá po čarách dojít do každé jiné.

> [!example] Příklad
> $K_n$, $P_n$, $C_n$ a graf z §6 jsou souvislé. $D_2$ (dva vrcholy bez hrany) souvislý není. Graf na obrázku níže taky ne: z vrcholu 1 se do vrcholu 3 dojít nedá.

> [!veta] Tvrzení · handout 8, slajd 20
> **Graf $G$ je souvislý, právě když mezi každými dvěma vrcholy existuje sled.**
>
> > [!note]- Důkaz
> > ⇒: každá cesta je sled. ⇐: sled z $u$ do $v$ jde podle lemmatu o zkrácení zkrátit na cestu z $u$ do $v$.

^veta-souvisly-sled

> [!lidsky] Lidsky
> Při dokazování souvislosti se nemusíš starat o to, aby procházka byla „čistá“. Stačí ukázat, že se dá někudy dojít; cestu z toho udělá lemma.

> [!definice] Komponenta souvislosti · handout 8, slajd 23
> Každý **maximální** [[podgraf]] grafu $G$, který je [[souvislý graf|souvislý]], se nazývá *komponenta souvislosti* grafu $G$. Maximální je myšleno vzhledem k inkluzi: přidáním libovolného vrcholu či hrany by se porušila souvislost, nebo by to přestal být podgraf.
>
> Komponenta je určena množinou svých vrcholů (je to podgraf indukovaný touto množinou), proto se komponenty zapisují jako množiny vrcholů.

^def-komponenta

> [!lidsky] Lidsky
> Komponenty jsou „ostrovy“ grafu: co je spojené, patří na jeden ostrov, mezi ostrovy žádná hrana nevede. Souvislý graf má právě jednu komponentu.

> [!example] Příklad
> Graf $G = (\{1, \dots, 6\}, \{15, 16, 56, 26, 34\})$ není souvislý a má **2 komponenty souvislosti** $\{1, 2, 5, 6\}$ a $\{3, 4\}$. Podgraf $(\{1, 5, 6\}, \{15, 16, 56\})$ je souvislý, ale komponenta to není: jde k němu přidat vrchol 2 s hranou 26 a souvislost zůstane.

> [!obrazek] Dvě komponenty souvislosti
> ![[lgr13-komponenty.png]]
> *Modře komponenta $\{1, 2, 5, 6\}$, oranžově komponenta $\{3, 4\}$. Mezi nimi žádná hrana nevede.*

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč je součet stupňů všech vrcholů grafu roven $2\lvert E \rvert$?
> Každá hrana $\{u, v\}$ se v součtu započítá **dvakrát**: jednou do $d(u)$, jednou do $d(v)$. Proto $\sum_v d(v) = 2\lvert E \rvert$.

> [!karta|02]- Proč má každý graf sudý počet vrcholů lichého stupně?
> Součet všech stupňů je $2\lvert E \rvert$, tedy **sudý**. Sudé stupně dají sudý příspěvek, takže i součet lichých stupňů je sudý, a to jde jen při **sudém počtu** lichých sčítanců.

> [!karta|03]- Proč neexistuje $r$-regulární graf na $n$ vrcholech, jsou-li $n$ i $r$ lichá?
> Součet stupňů by byl $n \cdot r$, **liché** číslo. Podle handshaking lemmatu je ale roven $2\lvert E \rvert$, tedy sudý. Spor.

> [!karta|04]- Jak se podle věty o skóre rozhodne, zda je posloupnost skóre obyčejného grafu, a kdy postup končí?
> Opakuj: škrtni první (největší) číslo $d_1$, od **následujících $d_1$ čísel** odečti 1 a **setřiď** sestupně.
> - Samé nuly: **ano** (diskrétní graf).
> - Záporné číslo nebo $d_1$ větší než počet zbylých čísel: **ne**.

> [!karta|05]- Jak se dokáže směr ⇐ věty o skóre (ze skóre zkrácené posloupnosti sestrojit graf)?
> Vezmi graf $G_{n-1}$ se zkráceným skóre, **přidej nový vrchol** a spoj ho s těmi $d_1$ vrcholy, které mají stupně $d_2 - 1, \dots, d_k - 1$. Těm stupeň vzroste o 1, nový má $d_1$: vznikne graf se skóre $(d_1, \dots, d_n)$.

> [!karta|06]- Jak se dokáže směr ⇒ věty o skóre?
> Chceme, aby vrchol 1 (stupeň $d_1$) byl spojený právě s $2, \dots, k$. Když je spojený s $i > k$, ale ne s $j \leq k$, **prohodíme hrany**: najdeme souseda $\ell$ vrcholu $j$, který není $i$ ani soused $i$, a hrany $1i$, $j\ell$ nahradíme $1j$, $\ell i$. Skóre se nezmění. Nakonec vrchol 1 smažeme.

> [!karta|07]- Proč v důkazu věty o skóre existuje vrchol $\ell$, se kterým prohození hran nevytvoří smyčku ani paralelní hranu?
> $j$ má $d_j$ sousedů (1 mezi nimi není). Špatní jsou $i$ a sousedé $i$. Vrchol $i$ má $d_i$ sousedů, z nich 1 sousedem $j$ není; je-li $i$ soused $j$, odpadne navíc $j$ (není soused sám sebe). Špatných je tedy nejvýš **$d_i - 1 < d_i \leq d_j$**, takže dobrý soused zbude.

> [!karta|08]- Proč je každá posloupnost se sudým součtem skóre nějakého obecného grafu (se smyčkami a paralelními hranami)?
> Vrcholů lichého stupně je **sudý počet**: spáruj je hranami. Pak má každý vrchol zbývající stupeň sudý a doplní se **smyčkami** (každá přidá 2).

> [!karta|09]- Uveď podgraf $K_4$ na $\{1, 2, 3, 4\}$, který není faktor ani indukovaný podgraf, a zdůvodni.
> Např. **$G' = (\{1, 2, 3\}, \{12, 23\})$**. **Není faktor:** chybí vrchol 4 ($V' \neq V$). **Není indukovaný:** vrcholy 1 a 3 leží ve $V'$, hrana $13$ v $K_4$ je, ale v $E'$ chybí (indukovaný podgraf na $\{1, 2, 3\}$ je celý trojúhelník). Podgraf to je: $V' \subseteq V$, $E' \subseteq E$ a konce hran leží ve $V'$.

> [!karta|10]- Proč mají izomorfní grafy stejné skóre?
> Izomorfismus $f$ zachovává hrany oběma směry, takže sousedé $v$ přejdou přesně na sousedy $f(v)$. Proto **$d(v) = d(f(v))$** pro každý vrchol a $f$ jen přeuspořádá stupně.

> [!karta|11]- Plyne ze stejného skóre, že jsou grafy izomorfní? Uveď protipříklad.
> **Ne.** Skóre $(3, 2, 2, 2, 1)$ má trojúhelník s ocáskem délky 2 i čtverec s přívěskem. První má trojúhelník a druhý kružnici délky 4, takže **izomorfní nejsou**.

> [!karta|12]- Proč je každá cesta tah a každý tah sled, ale ne naopak? Uveď protipříklady v $K_4$ na $\{1, 2, 3, 4\}$.
> Podmínky se jen **přidávají**: tah je sled bez opakování hran, cesta je tah navíc bez opakování vrcholů. Protipříklady:
> - $1 - 2 - 1$ je **sled, ale ne tah** (hrana $12$ dvakrát),
> - $1 - 2 - 3 - 1 - 4$ je **tah, ale ne cesta** (hrany $12, 23, 31, 14$ různé, vrchol 1 se opakuje a nejde o $v_0 = v_k$).

> [!karta|13]- Proč má kružnice v obyčejném grafu aspoň 3 hrany a proč triviální sled není kružnice?
> Kružnice je uzavřená cesta s **aspoň jednou hranou**, takže triviální sled (žádná hrana) jí není. Délka 1 by byla smyčka. Délka 2 by byla $v_0 - v_1 - v_0$ po **téže hraně** (paralelní nejsou), to není tah.

> [!karta|14]- Jak se dokáže lemma o zkrácení na cestu?
> Je-li $u = v$, stačí triviální cesta. Jinak: opakuje-li se ve sledu vrchol $v_i = v_j$, **vyhodíme úsek mezi nimi**; zbytek je kratší sled z $u$ do $v$. Opakujeme, dokud se vrcholy opakují. Výsledek je cesta, ne delší než sled.

> [!karta|15]- Proč je graf souvislý, právě když mezi každými dvěma vrcholy existuje sled?
> ⇒: každá cesta je sled. ⇐: sled z $u$ do $v$ se podle **lemmatu o zkrácení na cestu** zkrátí na cestu z $u$ do $v$.

### Příklady na procvičení

> [!priklad|16]- Je $(4, 4, 2, 1, 1)$ skóre obyčejného grafu?
> Součet 12 je sudý a $d_1 = 4 = n - 1$, parita ani velikost nerozhodnou. Věta o skóre: $(4, 4, 2, 1, 1) \to (3, 1, 0, 0) \to (0, -1, -1)$, vyšlo záporné číslo.
>
> **Ne, není.** (Přímo: oba vrcholy stupně 4 by byly spojené se všemi ostatními, takže vrchol stupně 1 by měl aspoň 2 sousedy.)

> [!priklad|17]- Je $(6, 4, 3, 3, 2, 2)$ skóre obyčejného grafu?
> **Ne.** Graf má $n = 6$ vrcholů, takže vrchol má nejvýš $5$ sousedů (bez smyček a paralelních hran), ale $d_1 = 6$. Součet 20 je přitom sudý, takže parita sama nestačí.

> [!priklad|18]- Je $(3, 3, 2, 2, 2, 2)$ skóre obyčejného grafu? Pokud ano, sestroj graf.
> $(3, 3, 2, 2, 2, 2) \to (2, 1, 1, 2, 2) \sim (2, 2, 2, 1, 1) \to (1, 1, 1, 1) \to (0, 1, 1) \sim (1, 1, 0) \to (0, 0)$. **Ano.**
>
> Zpětně, vrcholy $a, b, c, d, e, f$ se stupni $3, 3, 2, 2, 2, 2$: $a$ spoj s $b, c, d$; pak $b$ s $e, f$; zbývají $c, d, e, f$ se stupni $1, 1, 1, 1$: spoj $c$ s $d$ a $e$ s $f$. Graf $\{ab, ac, ad, be, bf, cd, ef\}$ má 7 hran a skóre $(3, 3, 2, 2, 2, 2)$.

> [!priklad|19]- V grafu $G = (\{1, \dots, 7\}, \{12, 23, 14, 25, 26, 45, 56, 67\})$ urči, čím je $4 - 5 - 2 - 6 - 5 - 4$ (sled, tah, cesta, kružnice).
> Je to uzavřený **sled**. Tah to není: hrana 45 je v něm dvakrát. Proto to není ani cesta, ani kružnice.

> [!priklad|20]- Zkrať sled $7 - 6 - 2 - 5 - 6 - 5 - 4$ v grafu $G = (\{1, \dots, 7\}, \{12, 23, 14, 25, 26, 45, 56, 67\})$ na cestu.
> Vrchol 6 se opakuje (pozice 1 a 4): vyhodíme $2 - 5 - 6$, zbude $7 - 6 - 5 - 4$. V ní se už nic neopakuje.
>
> **Cesta $7 - 6 - 5 - 4$ délky 3** (sled měl délku 6).

> [!priklad|21]- Jaký je podgraf grafu $G = (\{1, \dots, 7\}, \{12, 23, 14, 25, 26, 45, 56, 67\})$ indukovaný množinou $\{1, 2, 5, 6\}$? Je to kružnice $C_4$?
> Hrany $G$ s oběma konci v množině: **$12, 25, 26, 56$**. Je to trojúhelník $2, 5, 6$ s přívěskem 1, skóre $(3, 2, 2, 1)$, takže **ne**, $C_4$ má skóre $(2, 2, 2, 2)$.

> [!priklad|22]- Jsou $C_4$ a $K_{2,2}$ izomorfní?
> **Ano.** $C_4 = (\{1, 2, 3, 4\}, \{12, 23, 34, 41\})$, $K_{2,2}$ s partitami $\{a, b\}$, $\{x, y\}$. Bijekce $1 \mapsto a$, $2 \mapsto x$, $3 \mapsto b$, $4 \mapsto y$ převede hrany $12, 23, 34, 41$ na $ax, xb, by, ya$, což jsou právě všechny 4 hrany $K_{2,2}$.

> [!priklad|23]- Kolik komponent souvislosti má graf $(\{1, \dots, 8\}, \{12, 23, 31, 45, 67\})$ a které to jsou?
> Z 1 se dojde do 2, 3; ze 4 do 5; z 6 do 7; vrchol 8 nemá hranu. **4 komponenty: $\{1, 2, 3\}$, $\{4, 5\}$, $\{6, 7\}$, $\{8\}$.**

### Typové příklady na semestrální test

*Grafy jsou látkou 2. semestrálního testu (handouty 8–11, 13. týden). Ukázka 2. testu zatím není, typy úloh jsou podle starých písemek. Každé tvrzení zdůvodni.*

> [!priklad|24]- Existuje obyčejný graf se skóre $(6, 6, 5, 4, 3, 3, 1)$?
> Součet 28 je sudý a $d_1 = 6 = n - 1$, nic z toho nevylučuje. Věta o skóre:
> $$
> (6, 6, 5, 4, 3, 3, 1) \to (5, 4, 3, 2, 2, 0) \to (3, 2, 1, 1, -1).
> $$
> Vyšlo záporné číslo, takže **takový graf neexistuje**. (Přímo: oba vrcholy stupně 6 musí být spojené se všemi ostatními, takže vrchol stupně 1 by měl aspoň 2 sousedy.)

> [!priklad|25]- Rozhodni, zda existuje obyčejný graf se skóre $(6, 5, 5, 4, 3, 3, 2)$, a pokud ano, sestroj ho.
> $(6, 5, 5, 4, 3, 3, 2) \to (4, 4, 3, 2, 2, 1) \to (3, 2, 1, 1, 1) \to (1, 1, 0, 0) \to (0, 0, 0)$. **Ano.**
>
> Zpětně, vrcholy $1, \dots, 7$ se stupni $6, 5, 5, 4, 3, 3, 2$: vrchol 1 spoj se všemi; zbývají požadavky $4, 4, 3, 2, 2, 1$ na vrcholech $2, \dots, 7$, a to je graf ze §2 (posunutý o 1): $23, 24, 25, 26, 34, 35, 36, 47$. Celkem **$\{12, 13, 14, 15, 16, 17, 23, 24, 25, 26, 34, 35, 36, 47\}$**, 14 hran ($28 / 2$).

> [!priklad|26]- Najdi dva neizomorfní obyčejné grafy se skóre $(2, 2, 2, 2, 2, 2)$ a zdůvodni, proč izomorfní nejsou.
> **$C_6$** a **dva disjunktní trojúhelníky** ($C_3$ vedle $C_3$, hrany $12, 23, 31, 45, 56, 64$). Oba jsou 2-regulární na 6 vrcholech. $C_6$ je souvislý, druhý graf má 2 komponenty souvislosti; izomorfismus zachovává souvislost, takže **izomorfní nejsou**.

---
← [[LGR 12 – Unifikace, rezoluce v predikátové logice a první grafy|12. 11. 2026 Unifikace, rezoluce v predikátové logice a první grafy]] · [[LGR 14 – Doplněk grafu, vzdálenost a stromy|26. 11. 2026 Doplněk grafu, vzdálenost a stromy]] →

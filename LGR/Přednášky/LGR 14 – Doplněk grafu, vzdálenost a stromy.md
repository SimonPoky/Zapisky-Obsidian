---
predmet: LGR
prednaska: 14
datum: 2026-11-26
zdroj: "handout 8, slajdy 21, 22 a 24; handout 10, slajdy 3–9 a 11"
tags: [prednaska, LGR]
---

# LGR 14 – Doplněk grafu, vzdálenost a stromy

*Přednáška 14 · čtvrtek 26. 11. 2026* · [[LGR – Logika a grafy|LGR]] · [handout 8 ↗](https://math.fel.cvut.cz/en/people/gollova/lgr/lgr_8.pdf) · [handout 10 ↗](https://math.fel.cvut.cz/en/people/gollova/lgr/lgr_10.pdf)

Témata: `doplněk grafu` · `G nebo Gᵈᵒᵖ je souvislý` · `vzdálenost vrcholů` · `metrika` · `relace dostupnosti` · `strom` · `listy` · `Eulerův vzorec |E| = |V| − 1` · `charakterizace stromů` · `most` · `počet stromů nⁿ⁻²` · `skóre stromu` · `les` · `kostra grafu`

Minule jsme po grafu začali chodit (sled, tah, cesta) a z toho vznikla souvislost a komponenty. Dnes se tyto pojmy dotáhnou: doplněk grafu, vzdálenost vrcholů jako délka nejkratší cesty a dostupnost jako relace ekvivalence. Pak přijdou stromy, nejjednodušší souvislé grafy: souvislé a bez kružnic. Ukážeme, že mají vždy listy a přesně $n - 1$ hran, a několik ekvivalentních popisů stromu, které se při důkazech hodí. Nakonec les a kostra, ze které se v další části hledá kostra nejlevnější.

## §0 Přehled na jedné stránce

| pojem | co to je | pozor na |
|---|---|---|
| [[doplněk grafu]] $G^{\mathrm{dop}}$ | stejné vrcholy, právě ty hrany, které v $G$ nejsou | jen pro obyčejné grafy |
| [[věta o souvislosti doplňku]] | aspoň jeden z $G$, $G^{\mathrm{dop}}$ je souvislý | oba souvislé být mohou ($P_3$, $C_5$) |
| [[vzdálenost vrcholů]] $\operatorname{dist}(u, v)$ | délka nejkratší cesty z $u$ do $v$ | je to metrika; jen v souvislém grafu |
| [[relace dostupnosti]] | $u \sim v$ ⟺ z $u$ vede cesta do $v$ | třídy ekvivalence = komponenty |
| [[strom]] | souvislý graf bez kružnic | vždy obyčejný graf |
| [[lemma o listech]] | strom s $n \geq 2$ vrcholy má aspoň 2 listy | důkaz přes nejdelší cestu |
| [[Eulerův vzorec pro stromy]] | $\lvert E \rvert = \lvert V \rvert - 1$ | indukcí: odtrhni list |
| [[charakterizace stromu počtem hran]] | strom ⟺ souvislý a $n - 1$ hran ⟺ bez kružnic a $n - 1$ hran | stačí dvě ze tří vlastností |
| [[charakterizace stromů]], [[most]] | minimální souvislý, maximální bez kružnic, právě jedna cesta | ve stromu je každá hrana most |
| [[Cayleyho vzorec]], [[věta o skóre stromu]] | $n^{n-2}$ stromů na $n$ vrcholech; skóre ⟺ $\sum d_i = 2(n - 1)$ | neizomorfních stromů je mnohem méně |
| [[les]], [[kostra grafu]] | graf bez kružnic ($n - k$ hran); faktor, který je strom | každý souvislý graf má kostru |

## §1 Doplněk grafu (handout 8, slajd 21)

> [!definice] Doplněk grafu · handout 8, slajd 21
> *Doplněk* obyčejného [[graf|grafu]] $G = (V, E)$ je obyčejný graf
> $$
> G^{\mathrm{dop}} = \left(V, \tbinom{V}{2} \setminus E\right),
> $$
> kde $\binom{V}{2}$ je množina všech dvouprvkových podmnožin $V$. V doplňku jsou tedy právě ty hrany, které nejsou v $G$.

^def-doplnek

> [!lidsky] Lidsky
> Na stejných tečkách nakreslíš přesně ty čáry, které v původním grafu chybí. Graf a jeho doplněk dohromady dají [[úplný graf]] $K_n$ a nemají společnou hranu.

> [!example] Příklad
> $G = P_3$ (cesta se 4 vrcholy) na $\{1, 2, 3, 4\}$ s hranami $12, 23, 34$: všech dvojic je $\binom{4}{2} = 6$, doplněk má zbylé hrany $13, 14, 24$, tedy cestu $3 - 1 - 4 - 2$, zase $P_3$. Doplněk $K_n$ je [[diskrétní graf]] $D_n$. Doplněk $C_5$ je opět $C_5$ (pentagram).

> [!veta] Tvrzení · handout 8, slajd 21 (věta o souvislosti doplňku)
> ==Ať $G = (V, E)$ je obyčejný graf.== Pak **aspoň jeden z grafů $G$ a $G^{\mathrm{dop}}$ je [[souvislý graf|souvislý]]**.
>
> > [!note]- Důkaz
> > Je-li $G$ souvislý, není co dokazovat. Ať $G$ souvislý není a $u, v \in V$ jsou libovolné vrcholy.
> > - Leží-li $u$ a $v$ v **různých** [[komponenta souvislosti|komponentách]] $G$, hrana $uv$ v $G$ není, takže je v $G^{\mathrm{dop}}$.
> > - Leží-li ve **stejné** komponentě, vezmi vrchol $w$ z jiné komponenty (existuje, $G$ není souvislý). Hrany $uw$ a $wv$ v $G$ nejsou, takže $u - w - v$ je cesta v $G^{\mathrm{dop}}$.
> >
> > Mezi každými dvěma vrcholy tedy vede v $G^{\mathrm{dop}}$ cesta délky nejvýš 2 a $G^{\mathrm{dop}}$ je souvislý.

^veta-doplnek

> [!lidsky] Lidsky
> Když se graf rozpadne na ostrovy, doplněk propojí každý ostrov se všemi ostatními „mosty“. Z libovolného vrcholu se pak dá dojít kamkoli, nejvýš přes jeden mezikrok na jiném ostrově.

> [!example] Příklad
> $G$ s hranami $12, 13, 23, 45$ na $\{1, \dots, 5\}$ má komponenty $\{1, 2, 3\}$ a $\{4, 5\}$. V doplňku jsou všechny hrany mezi nimi ($14, 15, 24, 25, 34, 35$), takže doplněk je souvislý; z 1 do 2 se dojde přes 4: $1 - 4 - 2$.

> [!obrazek] Doplněk grafu
> ![[lgr14-doplnek.png]]
> *Modře graf $G$, oranžově jeho doplněk na stejných vrcholech. Vlevo $P_3$ a jeho doplněk, opět $P_3$ (oba souvislé). Vpravo nesouvislý graf s komponentami $\{1, 2, 3\}$, $\{4, 5\}$ a jeho souvislý doplněk.*

## §2 Vzdálenost vrcholů (handout 8, slajd 22)

> [!definice] Vzdálenost vrcholů · handout 8, slajd 22
> Ať $G$ je [[souvislý graf]]. Délka nejkratší [[cesta|cesty]] z vrcholu $u$ do vrcholu $v$ se nazývá *vzdálenost* vrcholů $u$ a $v$, značí se $\operatorname{dist}(u, v)$.
>
> **Tvrzení:** vzdálenost je **metrika** na množině vrcholů $V$, tj. pro všechna $u, v, w \in V$:
> 1. $\operatorname{dist}(u, v) \geq 0$ a $\operatorname{dist}(u, v) = 0 \iff u = v$;
> 2. $\operatorname{dist}(u, v) = \operatorname{dist}(v, u)$;
> 3. $\operatorname{dist}(u, v) \leq \operatorname{dist}(u, w) + \operatorname{dist}(w, v)$ (trojúhelníková nerovnost).

^def-vzdalenost

> [!lidsky] Lidsky
> Kolik nejméně hran musíš přejít, abys se dostal z $u$ do $v$, jako počet přestupů v síti. Chová se jako obyčejná vzdálenost: je nezáporná, symetrická a oklika přes $w$ nikdy není kratší než přímá cesta.

> [!example] Příklad
> V grafu $G = (\{1, \dots, 7\}, \{12, 13, 23, 24, 35, 46, 56, 67\})$: $\operatorname{dist}(1, 7) = 4$ (cesta $1 - 2 - 4 - 6 - 7$, kratší není), $\operatorname{dist}(3, 4) = 2$ (přes 2), $\operatorname{dist}(1, 1) = 0$. Trojúhelníková nerovnost: $\operatorname{dist}(1, 7) = 4 \leq \operatorname{dist}(1, 4) + \operatorname{dist}(4, 7) = 2 + 2$.

> [!obrazek] Vzdálenost od vrcholu 1
> ![[lgr14-vzdalenost.png]]
> *Zeleně $\operatorname{dist}(1, v)$ u každého vrcholu. Červeně jedna nejkratší cesta z 1 do 7 délky 4; vrcholy se stejnou vzdáleností tvoří „vrstvy“.*

> [!pozor] Nejkratší cesta, ne libovolná
> $\operatorname{dist}$ je délka **nejkratší** cesty. Cesta $1 - 3 - 5 - 6 - 7$ má taky délku 4, ale $1 - 3 - 2 - 4 - 6 - 7$ délku 5; vzdálenost je minimum přes všechny cesty. V nesouvislém grafu by pro vrcholy z různých komponent cesta neexistovala, proto definice předpokládá souvislý graf.

## §3 Relace dostupnosti (handout 8, slajd 24)

> [!definice] Relace dostupnosti · handout 8, slajd 24
> *Relace dostupnosti* na vrcholech grafu $G$: $u \sim v$, právě když v $G$ existuje cesta z $u$ do $v$. Říkáme, že $v$ je *dostupný* z $u$.
>
> **Tvrzení:** relace dostupnosti je **relace ekvivalence** na $V$ a její třídy jsou právě množiny vrcholů [[komponenta souvislosti|komponent souvislosti]] grafu $G$.

^def-dostupnost

> [!lidsky] Lidsky
> „Dá se tam dojít“ je reflexivní (triviální cesta), symetrické (cestu projdeš pozpátku) a tranzitivní (dvě cesty navážeš za sebe). Proto rozdělí vrcholy na skupiny, mezi kterými se chodit nedá, a ty skupiny jsou přesně ostrovy grafu.

> [!example] Příklad
> Graf $(\{1, \dots, 8\}, \{12, 23, 31, 45, 67\})$: třídy dostupnosti jsou $\{1, 2, 3\}$, $\{4, 5\}$, $\{6, 7\}$, $\{8\}$, tedy 4 komponenty. $1 \sim 3$, ale $1 \not\sim 4$.

> [!navic] Tranzitivita přes sled
> Cesta z $u$ do $w$ a cesta z $w$ do $v$ za sebou nemusí být cesta (vrcholy se mohou opakovat), ale je to [[sled]] z $u$ do $v$. [[lemma o zkrácení na cestu|Lemma o zkrácení na cestu]] z něj udělá cestu, takže $u \sim v$.

## §4 Strom a listy (handout 10, slajdy 3–4)

> [!definice] Strom · handout 10, slajd 3
> *Strom* je souvislý graf, který neobsahuje [[kružnice|kružnici]] (jako svůj [[podgraf]]).
>
> Každý strom je obyčejný graf: smyčka i dvojice paralelních hran by byly kružnicí.

^def-strom

> [!lidsky] Lidsky
> Síť, ve které se dá dojít všude, ale nikde nejde chodit dokola. Rodokmen, rozvětvená elektrická síť, síť bez zbytečné hrany.

> [!example] Příklad
> [[cesta|Cesta]] $P_n$ ($n$ hran, $n + 1$ vrcholů) a „hvězda“ $K_{1,4}$ jsou stromy. $C_3$ strom není (kružnice), $D_2$ taky ne (není souvislý). $(\{1, \dots, 6\}, \{12, 23, 24, 45, 46\})$ je strom.

> [!veta] Tvrzení · handout 10, slajd 4 (lemma o listech)
> ==Každý strom s $n \geq 2$ vrcholy== má **aspoň dva vrcholy stupně 1**, tzv. *listy*.
>
> Obecněji: ==každý graf bez kružnic s $n \geq 2$ vrcholy a $m \geq 1$ hranami== má aspoň dva vrcholy stupně 1.
>
> > [!note]- Důkaz
> > Graf má hranu, takže má i cestu s aspoň jednou hranou. Vezmi **nejdelší** cestu $v_0 - v_1 - \dots - v_k$, $k \geq 1$. Ukážeme, že $d(v_0) = 1$ (pro $v_k$ stejně). Vrchol $v_0$ má souseda $v_1$. Kdyby měl dalšího souseda $w$:
> > - $w$ leží na cestě, $w = v_i$ s $i \geq 2$: pak $v_0 - v_1 - \dots - v_i - v_0$ je kružnice, spor;
> > - $w$ na cestě neleží: pak $w - v_0 - v_1 - \dots - v_k$ je delší cesta, spor s volbou nejdelší.
> >
> > Takže $d(v_0) = d(v_k) = 1$ a $v_0 \neq v_k$.

^veta-listy

> [!lidsky] Lidsky
> Jdi po stromě co nejdál. Oba konce nejdelší cesty musí být „slepé uličky“: kdyby z konce vedla další hrana, buď by tě vrátila na cestu (kružnice, kterou strom nemá), nebo by cestu prodloužila.

> [!obrazek] Nejdelší cesta končí v listech
> ![[lgr14-listy.png]]
> *Červeně nejdelší cesta $1 - 2 - 3 - 4 - 5$, zeleně listy (vrcholy stupně 1). Konce nejdelší cesty jsou vždy listy; listů může být i víc.*

> [!veta] Věta · handout 10, slajd 4 (Eulerův vzorec pro stromy)
> ==Každý strom $T = (V, E)$ o $n$ vrcholech== má **$n - 1$ hran**, tj. $\lvert E \rvert = \lvert V \rvert - 1$.
>
> > [!note]- Důkaz
> > Indukcí podle $n$. Pro $n = 1$ je strom jeden vrchol bez hran: $0 = 1 - 1$. Indukční krok: strom $T$ s $n \geq 2$ vrcholy má podle lemmatu o listech [[list stromu|list]] $\ell$. Graf $T - \ell$ (bez $\ell$ a jeho jediné hrany) je pořád souvislý (list neleží uvnitř žádné cesty) a bez kružnic, tedy strom s $n - 1$ vrcholy. Podle indukčního předpokladu má $n - 2$ hran, takže $T$ má $n - 2 + 1 = n - 1$ hran.

^veta-euler-strom

> [!lidsky] Lidsky
> Strom „rosteš“ od jednoho vrcholu: každý nový vrchol přivěsíš jednou hranou. $n$ vrcholů tedy potřebuje přesně $n - 1$ hran. Méně by nestačilo na souvislost, víc by udělalo kružnici.

> [!example] Příklad
> Strom na 10 vrcholech má 9 hran. $P_3$: 4 vrcholy, 3 hrany. Graf $(\{1, \dots, 5\}, \{12, 23, 31, 45\})$ má 4 hrany, ale strom to není: je to trojúhelník plus hrana (kružnice a dvě komponenty).

## §5 Charakterizace stromů (handout 10, slajdy 5–6)

> [!veta] Věta · handout 10, slajd 5 (charakterizace stromu počtem hran)
> ==Ať $G$ je graf o $n$ vrcholech.== Následující tvrzení jsou ekvivalentní:
> 1. **$G$ je strom.**
> 2. **$G$ je souvislý a má $n - 1$ hran.**
> 3. **$G$ je bez kružnic a má $n - 1$ hran.**
>
> Pomocné tvrzení (slajd 5): má-li graf $n \geq 2$ vrcholů, $n - 1$ hran a žádný vrchol stupně 0, má aspoň dva vrcholy stupně 1.
>
> > [!note]- Myšlenka důkazu
> > (1 ⇒ 2), (1 ⇒ 3): Eulerův vzorec. (2 ⇒ 1): souvislý graf s kružnicí by šel zmenšit odebráním hrany z kružnice (souvislost zůstane) až na strom, ten má $n - 1$ hran, takže by $G$ měl víc. (3 ⇒ 1): les s $k$ komponentami má $n - k$ hran (§7), takže $n - k = n - 1$ dává $k = 1$, souvislost.

^veta-strom-hrany

> [!lidsky] Lidsky
> Strom poznáš podle dvou ze tří vlastností: souvislý, bez kružnic, $n - 1$ hran. Třetí plyne z ostatních dvou. Při kontrole tedy stačí spočítat hrany a ověřit jen jednu z vlastností.

> [!example] Příklad
> Graf na 6 vrcholech s 5 hranami $12, 23, 24, 45, 46$ je souvislý, takže je to strom (kružnice hledat nemusíš). Graf na 6 vrcholech s 5 hranami $12, 23, 31, 45, 56$ souvislý není (komponenty $\{1, 2, 3\}$ a $\{4, 5, 6\}$), takže strom není a podle věty musí mít kružnici: $1 - 2 - 3 - 1$.

> [!definice] Most · handout 10, slajd 6
> Hrana grafu $G$ se nazývá *most*, pokud její odebrání zvětší počet [[komponenta souvislosti|komponent souvislosti]] grafu.

^def-most

> [!lidsky] Lidsky
> Hrana, na které „visí“ souvislost: přestřihneš ji a graf se rozpadne na víc kusů. Hrana na kružnici most není, protože se dá obejít druhou stranou kružnice.

> [!example] Příklad
> V grafu $\{12, 23, 31, 34\}$ je hrana $34$ most (bez ní se odtrhne vrchol 4), hrany trojúhelníku $12, 23, 31$ mosty nejsou. V $C_n$ není mostem žádná hrana, v $P_n$ každá.

> [!veta] Věta · handout 10, slajd 6 (charakterizace stromů)
> ==Ať $G$ je graf.== Následující tvrzení jsou ekvivalentní:
> 1. **$G$ je strom.**
> 2. **$G$ je souvislý a odebráním libovolné hrany přestane být souvislý** ($G$ je *minimální souvislý*; každá hrana je most).
> 3. **$G$ je bez kružnic a přidáním libovolné hrany vznikne přesně jedna kružnice** ($G$ je *maximální bez kružnic*).
> 4. **Mezi každými dvěma vrcholy vede právě jedna cesta.**
>
> > [!note]- Myšlenka důkazu
> > (1 ⇒ 4): cesta existuje ze souvislosti; dvě různé cesty z $u$ do $v$ by se někde rozešly a znovu sešly a jejich úseky by daly kružnici. (4 ⇒ 2): kdyby po odebrání hrany $xy$ zůstal graf souvislý, vedla by z $x$ do $y$ druhá cesta mimo hranu $xy$. (4 ⇒ 3): přidaná hrana $uv$ uzavře kružnici s jedinou cestou z $u$ do $v$, a jinou kružnici s $uv$ by dala jen druhá cesta. (2 ⇒ 1), (3 ⇒ 1): kružnice by obsahovala hranu, která není most; graf s 3 a dvěma komponentami by šel spojit hranou bez kružnice.

^veta-charakterizace

> [!lidsky] Lidsky
> Strom je přesně na hraně: každá hrana je potřeba (bez ní se rozpadne) a žádná nesmí přibýt (vznikla by kružnice). Proto taky mezi dvěma místy vede jediná cesta, žádná alternativní trasa.

> [!example] Příklad
> Strom $(\{1, \dots, 6\}, \{12, 23, 24, 45, 46\})$: přidáním hrany $36$ vznikne jediná kružnice $3 - 2 - 4 - 6 - 3$ (jediná cesta z 3 do 6 plus nová hrana). Odebráním hrany $24$ se rozpadne na komponenty $\{1, 2, 3\}$ a $\{4, 5, 6\}$.

> [!obrazek] Strom: přidat hranu a ubrat hranu
> ![[lgr14-charakterizace.png]]
> *Vlevo modře strom na 6 vrcholech. Uprostřed přidaná červená čárkovaná hrana $36$ uzavře právě jednu kružnici (červeně). Vpravo po odebrání mostu $24$ dvě komponenty: oranžová $\{1, 2, 3\}$ a zelená $\{4, 5, 6\}$.*

## §6 Počet stromů a skóre stromu (handout 10, slajdy 7–8)

> [!veta] Tvrzení · handout 10, slajd 7 (Cayleyho vzorec a skóre stromu)
> 1. **Počet stromů na $n$ (pojmenovaných) vrcholech je $n^{n-2}$.**
> 2. ==Ať $d_1 \geq d_2 \geq \dots \geq d_n > 0$, $n \geq 2$.== Strom se [[skóre grafu|skóre]] $(d_1, \dots, d_n)$ existuje, **právě když $\sum_{i=1}^{n} d_i = 2(n - 1)$**.
>
> Důkazy používají Prüferovy kódy (Matoušek, Nešetřil: *Kapitoly z diskrétní matematiky*) a zde se neuvádějí.

^veta-pocet-stromu

> [!lidsky] Lidsky
> Stromů na pevné množině vrcholů je obrovsky mnoho: na 4 vrcholech $4^2 = 16$, na 10 vrcholech $10^8$. Které stupně strom může mít, je naopak jednoduché: stačí, aby všechny byly kladné a sečetly se na dvojnásobek počtu hran $2(n - 1)$ (to plyne z [[lemma o podávání rukou|lemmatu o podávání rukou]] a Eulerova vzorce).

> [!example] Příklad
> - $(3, 3, 1, 1, 1, 1)$: $n = 6$, součet $10 = 2 \cdot 5$, **strom existuje** (dva spojené vrcholy stupně 3, každý se dvěma listy).
> - $(3, 2, 2, 1, 1)$: $n = 5$, součet $9 \neq 8$, **strom neexistuje**.
> - $K_4$ má $4^{4-2} = 16$ koster (každý strom na jeho 4 vrcholech je jeho kostra).

**Neizomorfní stromy (slajd 8).** Počet $n^{n-2}$ počítá stromy na pojmenovaných vrcholech, takže cesty s hranami $12, 23, 34$ a s hranami $13, 32, 24$ jsou dva různé stromy (oba izomorfní s $P_3$). Až na [[izomorfní grafy|izomorfismus]] je stromů mnohem méně. Je jich aspoň tolik, kolik je možných stromových skóre, ale jedno skóre může mít i víc neizomorfních stromů. Počty $t_n$ neizomorfních stromů:

| $n$ | 3 | 4 | 5 | 6 | 7 | 10 | 20 |
|---|---|---|---|---|---|---|---|
| $t_n$ | 1 | 2 | 3 | 6 | 11 | 106 | 823 065 |

(V handoutu 10, slajd 8 je u $t_{20}$ překlep 832 065, správně je 823 065.)

> [!obrazek] Všechny stromy na 5 vrcholech a les
> ![[lgr14-stromy.png]]
> *Modře tři neizomorfní stromy na 5 vrcholech se svými skóre: cesta $P_4$ (5 vrcholů, 4 hrany), „vidlička“ a hvězda $K_{1,4}$. Zeleně les na 6 vrcholech se 3 komponentami a $6 - 3 = 3$ hranami.*

## §7 Les a kostra (handout 10, slajdy 9 a 11)

> [!definice] Les · handout 10, slajd 9
> Graf, který neobsahuje kružnice, se nazývá *les*. Jeho komponenty souvislosti jsou stromy.
>
> **Tvrzení:** les o $n$ vrcholech a $k$ komponentách souvislosti má **$n - k$ hran**.

^def-les

> [!lidsky] Lidsky
> Několik stromů vedle sebe. Každý strom má o hranu míň než vrcholů, takže $k$ stromů má dohromady o $k$ hran míň než vrcholů.

> [!example] Příklad
> Les z komponent $\{1, 2, 3\}$ (hrany $12, 23$), $\{4, 5\}$ (hrana $45$) a $\{6\}$: $n = 6$, $k = 3$, hran $6 - 3 = 3$. Les na 12 vrcholech se 3 komponentami má 9 hran; strom je les s $k = 1$.

> [!definice] Kostra grafu · handout 10, slajd 11
> Ať $G$ je souvislý graf. [[faktor grafu|Faktor]] grafu $G$, který je stromem, se nazývá *kostra* grafu $G$ (anglicky *spanning tree*). Obecněji faktor, který je lesem, je *vepsaný les* (*spanning forest*).
>
> **Tvrzení:** každý souvislý graf má aspoň jednu kostru.

^def-kostra

> [!lidsky] Lidsky
> Z grafu vyhodíš co nejvíc hran tak, aby zůstal souvislý: zbude strom přes všechny vrcholy. Jako minimální síť kabelů, která pořád propojí všechna města.

> [!example] Příklad
> $G = (\{1, \dots, 6\}, \{12, 13, 23, 24, 34, 35, 45, 46, 56\})$ má 9 hran; kostra má $6 - 1 = 5$ hran, třeba $12, 13, 24, 35, 46$. Musíš vyhodit $9 - 5 = 4$ hrany. $C_6$ má 6 koster (vyhodíš libovolnou z 6 hran).

> [!obrazek] Kostra grafu
> ![[lgr14-kostra.png]]
> *Vlevo modře souvislý graf $G$ s 9 hranami. Vpravo zeleně jeho kostra s 5 hranami, šedé hrany se vyhodily. Zelený podgraf obsahuje všechny vrcholy, je souvislý a bez kružnic.*

> [!navic] Proč kostra existuje
> Dokud má souvislý graf kružnici, odeber z ní libovolnou hranu: ta není most (kružnici obejdeš druhou stranou), takže graf zůstane souvislý. Hran ubývá, proces skončí a výsledek je souvislý graf bez kružnic na všech vrcholech, tedy kostra. Navazuje problém **minimální kostry** (handout 10, od slajdu 10): když mají hrany ceny, hledá se kostra s nejmenším součtem cen.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Dokaž, že je-li obyčejný graf $G$ nesouvislý, je $G^{\mathrm{dop}}$ souvislý.
> $u, v$ v **různých komponentách** $G$: hrana $uv$ v $G$ není, je v $G^{\mathrm{dop}}$. Ve **stejné komponentě**: vezmi $w$ z jiné komponenty, pak $u - w - v$ je cesta v $G^{\mathrm{dop}}$. Vždy tedy existuje cesta délky $\leq 2$.

> [!karta|02]- Proč platí pro vzdálenost vrcholů trojúhelníková nerovnost $\operatorname{dist}(u, v) \leq \operatorname{dist}(u, w) + \operatorname{dist}(w, v)$?
> Nejkratší cesty $u \to w$ a $w \to v$ za sebou dají **sled** z $u$ do $v$ délky $\operatorname{dist}(u, w) + \operatorname{dist}(w, v)$. Lemma o zkrácení z něj udělá cestu **ne delší**, a nejkratší cesta je ještě kratší nebo stejná.

> [!karta|03]- Proč je relace dostupnosti relace ekvivalence?
> **Reflexivní:** triviální cesta $u$. **Symetrická:** cestu projdeš pozpátku. **Tranzitivní:** cesty $u \to w$ a $w \to v$ dají sled $u \to v$ a ten se zkrátí na cestu.

> [!karta|04]- Proč je každý strom obyčejný graf?
> Smyčka je kružnice délky 1 a dvě paralelní hrany tvoří kružnici délky 2. Strom **nemá kružnice**, takže nemá ani smyčky, ani paralelní hrany.

> [!karta|05]- Dokaž, že každý strom s $n \geq 2$ vrcholy má aspoň dva listy.
> Vezmi **nejdelší cestu** $v_0 - \dots - v_k$. Další soused $v_0$ na cestě by dal **kružnici**, mimo cestu **delší cestu**. Obojí spor, takže $d(v_0) = d(v_k) = 1$.

> [!karta|06]- Jak se indukcí dokáže, že strom o $n$ vrcholech má $n - 1$ hran?
> $n = 1$: 0 hran. Krok: strom s $n \geq 2$ má **list**; po jeho odebrání (i s hranou) zůstane **strom s $n - 1$ vrcholy**, ten má $n - 2$ hran, takže původní má **$n - 1$**.

> [!karta|07]- Graf na $n$ vrcholech má $n - 1$ hran. Stačí to, aby byl strom?
> **Ne.** Musí navíc být **souvislý** nebo **bez kružnic** (jedno z toho stačí). Protipříklad: $\{12, 23, 31\}$ na $\{1, 2, 3, 4\}$ má $3 = n - 1$ hran, ale trojúhelník a izolovaný vrchol 4.

> [!karta|08]- Proč je ve stromu každá hrana most?
> Kdyby po odebrání hrany $xy$ zůstal graf souvislý, vedla by z $x$ do $y$ cesta mimo $xy$ a s hranou $xy$ by dala **kružnici**. Strom kružnici nemá.

> [!karta|09]- Proč mezi dvěma vrcholy stromu vede právě jedna cesta?
> **Aspoň jedna:** strom je souvislý. **Nejvýš jedna:** dvě různé cesty z $u$ do $v$ se někde rozejdou a znovu sejdou; úseky mezi rozchodem a setkáním dají **kružnici**.

> [!karta|10]- Proč po přidání nové hrany $uv$ do stromu vznikne právě jedna kružnice?
> Kružnice s hranou $uv$ = hrana $uv$ + cesta z $u$ do $v$ ve stromu. Ta je **jediná**, takže kružnice je jedna. Kružnice bez $uv$ by ležela ve stromu, a ten žádnou nemá.

> [!karta|11]- Proč má les o $n$ vrcholech a $k$ komponentách $n - k$ hran?
> Komponenty jsou **stromy** s $n_1, \dots, n_k$ vrcholy, každý má $n_i - 1$ hran (Eulerův vzorec). Součet: $(n_1 + \dots + n_k) - k = $ **$n - k$**.

> [!karta|12]- Proč má každý souvislý graf kostru?
> Dokud je v grafu kružnice, odeber z ní hranu: **není to most**, graf zůstane souvislý. Hran ubývá, takže to skončí souvislým grafem **bez kružnic** na všech vrcholech, tedy stromem a faktorem.

> [!karta|13]- Čím se liší počet stromů $n^{n-2}$ od počtu neizomorfních stromů $t_n$?
> $n^{n-2}$ počítá stromy na **pojmenovaných** vrcholech (různé hrany = různé stromy), $t_n$ až na **izomorfismus**. Pro $n = 4$: $16$ proti $2$ ($P_3$ a hvězda $K_{1,3}$).

### Příklady na procvičení

> [!priklad|14]- Najdi doplněk $C_5 = (\{1, \dots, 5\}, \{12, 23, 34, 45, 51\})$. Je izomorfní s $C_5$?
> Dvojic je 10, doplněk má zbylých 5 hran $13, 35, 52, 24, 41$, tedy kružnici $1 - 3 - 5 - 2 - 4 - 1$. **Ano, doplněk je zase $C_5$** (pentagram).

> [!priklad|15]- V grafu $G = (\{1, \dots, 8\}, \{12, 15, 23, 26, 34, 37, 48, 56, 67, 78\})$ urči $\operatorname{dist}(1, 8)$ a $\operatorname{dist}(5, 4)$.
> Vrstvy od 1: $\{2, 5\}$ (1), $\{3, 6\}$ (2), $\{4, 7\}$ (3), $\{8\}$ (4), nejkratší cesta např. $1 - 2 - 3 - 4 - 8$: **$\operatorname{dist}(1, 8) = 4$.** Vrstvy od 5: $\{1, 6\}$ (1), $\{2, 7\}$ (2), $\{3, 8\}$ (3), $\{4\}$ (4), např. $5 - 1 - 2 - 3 - 4$: **$\operatorname{dist}(5, 4) = 4$** (kratší cesta není, 4 v prvních třech vrstvách neleží).

> [!priklad|16]- Kolik hran má strom s 10 vrcholy? A les s 12 vrcholy a 3 komponentami?
> Strom: $10 - 1 = $ **9 hran**. Les: $12 - 3 = $ **9 hran**.

> [!priklad|17]- Je $(3, 3, 2, 1, 1, 1, 1)$ skóre stromu? A $(4, 3, 1, 1, 1, 1)$?
> $(3, 3, 2, 1, 1, 1, 1)$: $n = 7$, všechna čísla kladná, součet $12 = 2 \cdot 6$, **ano**: $a$ spoj s $b, c, \ell_1$; $b$ s $\ell_2, \ell_3$; $c$ s $\ell_4$ (6 hran, souvislý). $(4, 3, 1, 1, 1, 1)$: $n = 6$, součet $11 \neq 2 \cdot 5 = 10$, **ne**.

> [!priklad|18]- Kolik koster má kružnice $C_8$? A úplný graf $K_5$?
> $C_8$: 8 vrcholů a 8 hran, kostra má 7 hran, takže se vyhodí právě jedna hrana, a libovolná z 8 (zbytek je cesta přes všechny vrcholy): **8 koster**. $K_5$: každý strom na jeho 5 vrcholech je kostra, podle Cayleyho vzorce **$5^{5-2} = 125$ koster**.

> [!priklad|19]- Nakresli všechny neizomorfní stromy na 5 vrcholech a urči jejich skóre.
> **Tři:** cesta $P_4$ se skóre $(2, 2, 2, 1, 1)$, „vidlička“, tj. cesta $P_3$ (4 vrcholy), ke které je ve vnitřním vrcholu přivěšený list, se skóre $(3, 2, 1, 1, 1)$, a hvězda $K_{1,4}$ $(4, 1, 1, 1, 1)$. Každý má $5 - 1 = 4$ hrany.

> [!priklad|20]- Najdi kostru grafu $G = (\{1, \dots, 7\}, \{12, 13, 23, 24, 35, 45, 46, 57, 67\})$.
> Kostra má $7 - 1 = 6$ hran. Například **$12, 13, 24, 35, 46, 57$** (z 1 se jde do 2, 3; z 2 do 4; z 3 do 5; ze 4 do 6; z 5 do 7): obsahuje všech 7 vrcholů, je souvislá a má $n - 1$ hran, takže je to strom a faktor $G$.

### Typové příklady na semestrální test

*Grafy jsou látkou 2. semestrálního testu (handouty 8–11, 13. týden). Ukázka 2. testu zatím není, typy úloh jsou podle starých písemek. Každé tvrzení zdůvodni.*

> [!priklad|21]- Sestrojte souvislý obyčejný graf $G$ na 5 vrcholech, jehož doplněk $G^{\mathrm{dop}}$ je také souvislý.
> $G = C_5$ s hranami $12, 23, 34, 45, 51$. Doplněk má hrany $13, 35, 52, 24, 41$, tedy kružnici $1 - 3 - 5 - 2 - 4 - 1$ přes **všech 5 vrcholů**, takže je souvislý. (Funguje i cesta $P_4$ s 5 vrcholy.)

> [!priklad|22]- Dokažte, že každý graf, ve kterém má každý vrchol stupeň aspoň 2, obsahuje kružnici.
> Vezmi **nejdelší cestu** $v_0 - \dots - v_k$. Vrchol $v_0$ má kromě $v_1$ dalšího souseda $w$ ($d(v_0) \geq 2$). Mimo cestu ležet nemůže (cesta by šla prodloužit), takže $w = v_i$, $i \geq 2$, a **$v_0 - v_1 - \dots - v_i - v_0$ je kružnice**.

> [!priklad|23]- Dokažte, že strom, jehož největší stupeň vrcholu je $\Delta$, má aspoň $\Delta$ listů.
> Pro $\Delta \leq 1$ je tvrzení triviální (strom $K_1$ má $\Delta = 0$, strom $K_2$ má $\Delta = 1$ a 2 listy). Ať $\Delta \geq 2$ a $\ell$ je počet listů. Součet stupňů je $2(n - 1)$ (handshaking + Eulerův vzorec). Vrchol stupně $\Delta$ přispěje $\Delta$ (pro $\Delta \geq 2$ to není list), listy $\ell$, zbylých $n - \ell - 1$ vrcholů nejsou listy, takže aspoň 2 každý:
> $$
> 2n - 2 \geq \Delta + \ell + 2(n - \ell - 1) \iff \ell \geq \Delta.
> $$
> **Tedy aspoň $\Delta$ listů.**

> [!priklad|24]- Les má 20 vrcholů a 16 hran. Kolik má komponent souvislosti? Může být souvislý?
> Les o $n$ vrcholech a $k$ komponentách má $n - k$ hran: $20 - k = 16$, **$k = 4$ komponenty**. Souvislý (strom) by musel mít 19 hran, **takže ne**.

> [!priklad|25]- Rozhodněte, zda existuje strom se skóre $(4, 3, 2, 1, 1, 1, 1, 1)$, a pokud ano, sestrojte ho. Totéž pro $(3, 3, 2, 2, 1, 1)$.
> $(4, 3, 2, 1, 1, 1, 1, 1)$: $n = 8$, součet $14 = 2 \cdot 7$, **existuje**: $a$ spoj s $b, c, \ell_1, \ell_2$; $b$ s $\ell_3, \ell_4$; $c$ s $\ell_5$ (7 hran, souvislý). $(3, 3, 2, 2, 1, 1)$: $n = 6$, součet $12 \neq 10$, **neexistuje**.

---
← [[LGR 13 – Skóre grafu, podgrafy, izomorfismus a souvislost|19. 11. 2026 Skóre grafu, podgrafy, izomorfismus a souvislost]] · [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy|3. 12. 2026 Minimální kostra, reprezentace grafu a eulerovské grafy]] →

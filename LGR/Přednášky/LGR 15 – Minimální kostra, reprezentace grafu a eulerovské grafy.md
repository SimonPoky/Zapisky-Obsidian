---
predmet: LGR
prednaska: 15
datum: 2026-12-03
zdroj: "handout 10, slajdy 12–26; handout 9"
tags: [prednaska, LGR]
---

# LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy

*Přednáška 15 · čtvrtek 3. 12. 2026* · [[LGR – Logika a grafy|LGR]] · [handout 10 ↗](https://math.fel.cvut.cz/en/people/gollova/lgr/lgr_10.pdf) · [handout 9 ↗](https://math.fel.cvut.cz/en/people/gollova/lgr/lgr_9.pdf)

Témata: `ohodnocený graf` `minimální kostra` `obecný algoritmus` `důkaz korektnosti výměnou hran` `Borůvkův–Kruskalův algoritmus` `Jarníkův–Primův algoritmus` `variant a invariant` `O-notace` `reprezentace grafu` `matice sousednosti` `matice incidence` `eulerovský tah` `eulerovský graf` `algoritmus na eulerovský tah`

Minule jsme skončili kostrou: každý souvislý graf má strom, který obsahuje všechny vrcholy. Dnes mají hrany ceny a hledá se kostra nejlevnější. Ukážeme obecný hladový algoritmus, dokážeme, že je správný, a dva jeho konkrétní případy (Kruskal a Jarník) i s odhadem času. K tomu je potřeba vědět, jak se graf ukládá do počítače (seznamy, matice). Druhá půlka je první úloha historie teorie grafů: kdy jde graf nakreslit jedním uzavřeným tahem (eulerovský graf) a jak takový tah rychle najít.

## §0 Přehled na jedné stránce

| pojem | co to je | pozor na |
|---|---|---|
| ohodnocený graf, minimální kostra | hrany mají ceny $c(e) > 0$; kostra s nejmenším součtem cen | minimální kostra nemusí být jediná |
| obecný algoritmus | spojuje komponenty hranou, která je pro jednu z nich nejlevnější trčící ven | invariant: $L$ leží v nějaké minimální kostře |
| kružnicové a řezové kritérium | mimo kostru: nejdražší na své kružnici; v kostře: nejlevnější mezi dvěma kusy | obě jsou „právě když“ |
| Borůvkův–Kruskalův algoritmus | hrany od nejlevnější, přeskoč ty, co by udělaly kružnici | $O(m \log n)$, nejdéle trvá třídění |
| Jarníkův–Primův algoritmus | jedna komponenta roste vždy o nejlevnější hranu ven | $O(n^2)$ s polem nejlevnějších napojení |
| totální korektnost, variant, invariant | terminace + parciální korektnost | variant hlídá konec, invariant správnost |
| O-notace | $f = O(g)$: od nějakého $x_0$ je $\lvert f \rvert \leq c \cdot g$ | konstanty a menší členy se zahodí |
| seznam hran, seznam sousedů | prostor $O(m)$, resp. $O(n + m)$ | hrana $\{i, j\}$ je v obou seznamech |
| matice sousednosti, matice incidence | $n \times n$, resp. $n \times m$ nul a jedniček | $A^k$ počítá sledy; $\operatorname{hod} B = n - p$ nad $\mathbb{Z}_2$ |
| eulerovský tah, eulerovský graf | tah přes všechny hrany; existuje uzavřený | platí i pro obecné grafy (paralelní hrany) |
| věta o eulerovských grafech | eulerovský ⟺ souvislý a všechny stupně sudé | otevřený tah ⟺ právě 2 liché vrcholy |
| algoritmus na eulerovský tah | prodlužuj tah náhodně, vkládej uzavřené tahy | čas $O(m)$ |

## §1 Minimální kostra (handout 10, slajdy 12–16)

> [!definice] Definice · handout 10, slajd 12
> **Ohodnocený graf** je graf $G = (V, E)$ spolu se zobrazením $c : E \to \mathbb{R}^+$; číslo $c(e)$ je **cena** hrany $e$. Cena podgrafu je součet cen jeho hran.

^def-ohodnoceny-graf

> [!lidsky] Lidsky
> Silniční síť, kde u každé silnice stojí, kolik stojí ji opravit (nebo jak je dlouhá). Ceny jsou kladná čísla, nula ani záporná cena se nepřipouští.

> [!example] Příklad
> Graf z handoutu: $V = \{1, \dots, 5\}$, hrany s cenami $c(13) = 1$, $c(34) = 1$, $c(14) = 2$, $c(12) = 3$, $c(23) = 3$, $c(35) = 4$, $c(25) = 5$, $c(24) = 6$. Zadává se často **maticí cen**: na pozici $(i, j)$ je $c(\{i, j\})$, pomlčka znamená, že hrana není.
> $$
> \begin{pmatrix} - & 3 & 1 & 2 & - \\ 3 & - & 3 & 6 & 5 \\ 1 & 3 & - & 1 & 4 \\ 2 & 6 & 1 & - & - \\ - & 5 & 4 & - & - \end{pmatrix}
> $$

> [!definice] Definice · handout 10, slajd 12
> Buď $G = (V, E)$ souvislý ohodnocený graf. **Minimální kostra** grafu $G$ je taková [[kostra grafu|kostra]] $K = (V, L)$, která má nejmenší součet cen $\sum_{e \in L} c(e)$ mezi všemi kostrami $G$.

^def-minimalni-kostra

> [!lidsky] Lidsky
> Chceš propojit všechna města co nejlevněji: stačí strom (kružnice by byla zbytečná utráta) a z těch stromů vybereš ten s nejmenším účtem. Koster je konečně mnoho, takže nejlevnější existuje vždy; jich ale může být víc se stejnou cenou.

> [!example] Příklad
> V grafu výše mají dvě různé kostry cenu 9: $\{13, 34, 12, 35\}$ a $\{13, 34, 23, 35\}$ (liší se jen hranou ceny 3). Levnější kostra neexistuje (ověřeno projitím všech koster), takže obě jsou minimální. **Nemusí být jediná.**
>
> > [!obrazek] Dvě minimální kostry téhož grafu
> > ![[lgr15-kostry.png]]
> > *Modře kostra, kterou najde Jarníkův algoritmus z vrcholu 1, oranžově kostra z Kruskalova algoritmu (při pořadí hran z handoutu). Šedě čárkovaně hrany mimo kostru, čísla jsou ceny hran.*

> [!definice] Obecný algoritmus na minimální kostru · handout 10, slajdy 13–14
> **Vstup:** souvislý graf $G = (V, E)$ s cenami $c : E \to \mathbb{R}^+$. **Výstup:** hrany $L$ minimální kostry $K = (V, L)$.
> - $\mathcal{S} \leftarrow \{\{v\} : v \in V\}$ (komponenty budoucí kostry, zatím jednotlivé vrcholy), $L \leftarrow \emptyset$.
> - Dokud $\lvert \mathcal{S} \rvert > 1$: vyber hranu $e$, která spojuje dvě různé komponenty $S, S' \in \mathcal{S}$ a **pro aspoň jednu z nich je nejlevnější hranou, která z ní trčí ven**; $L \leftarrow L \cup \{e\}$; v $\mathcal{S}$ nahraď $S$ a $S'$ jejich sjednocením.
> - Vrať $L$.

^def-obecny-algoritmus

> [!lidsky] Lidsky
> Na začátku je každé město samo. V každém kroku si jeden ostrov řekne „postavím nejlevnější most, který ze mě vede ven“ a spojí se s ostrovem na druhém konci. Po $n - 1$ mostech je všechno jeden ostrov. Algoritmus nechává volné, **který** ostrov v daném kroku vybírá; Kruskal a Jarník jsou dvě konkrétní volby.

> [!example] Příklad
> Na grafu výše: komponenta $\{5\}$ má nejlevnější hranu ven $35$ (cena 4), vezmeme ji: $\{3, 5\}$. Teď třeba komponenta $\{1\}$: nejlevnější ven je $13$ (cena 1), spojí se s $\{3, 5\}$ na $\{1, 3, 5\}$. Komponenta $\{4\}$: $34$ (1). Komponenta $\{2\}$: nejlevnější ven je $12$ nebo $23$ (obě 3), vezmeme $23$. Výsledek $\{35, 13, 34, 23\}$, cena 9: minimální.

> [!veta] Věta · handout 10, slajd 15
> Buď $G = (V, E)$ ==souvislý ohodnocený graf== a $K = (V, L)$ jeho ==kostra==. Pak **$K$ je minimální kostra, právě když každá hrana $e \in E \setminus L$ je nejdražší hranou na kružnici, která vznikne přidáním $e$ ke $K$.**

^veta-kruznicove-kriterium

> [!veta] Věta · handout 10, slajd 15
> Buď $G = (V, E)$ ==souvislý ohodnocený graf== a $K = (V, L)$ jeho ==kostra==. Pak **$K$ je minimální kostra, právě když každá hrana $e \in L$ je nejlevnější hranou mezi množinami vrcholů dvou komponent, na které se $K$ rozpadne po odebrání $e$.**

^veta-rezove-kriterium

> [!lidsky] Lidsky
> Dva testy, jestli je kostra opravdu nejlevnější, bez porovnávání se všemi ostatními:
> - **kružnicový:** přidej libovolnou nepoužitou hranu. Vznikne právě jedna kružnice ([[charakterizace stromů]]). Kdyby na ní byla nějaká hrana dražší než ta přidaná, vyměníš je a kostra zlevní.
> - **řezový:** vyhoď hranu kostry, kostra se rozpadne na dva kusy (hrana je [[most]]). Kdyby mezi kusy vedla levnější hrana, vezmeš ji místo vyhozené.
>
> *Příklad:* u modré kostry výše přidej $23$ (3): vznikne kružnice $1 - 2 - 3 - 1$ s cenami 3, 3, 1, nejdražší je 3, test projde. Přidej $14$ (2): kružnice $1 - 3 - 4 - 1$ s cenami 1, 1, 2, $14$ je nejdražší, projde.

> [!veta] Věta (korektnost obecného algoritmu) · handout 10, slajd 16
> Pro ==souvislý ohodnocený graf $G$== obecný algoritmus **skončí po $n - 1$ průchodech cyklem a vrátí hrany minimální kostry**. Variant je počet komponent $\lvert \mathcal{S} \rvert$, invariant je „existuje minimální kostra $K'$ s $L \subseteq E(K')$“.
>
> > [!note]- Důkaz
> > **Terminace.** Každý průchod spojí dvě komponenty, $\lvert \mathcal{S} \rvert$ klesne o 1. Začíná se na $n$, končí se na 1, tedy po $n - 1$ krocích. Hrana vhodná k výběru vždy existuje: $G$ je souvislý, takže z každé komponenty $S \neq V$ nějaká hrana trčí ven, a z nich je některá nejlevnější.
> >
> > **Invariant indukcí podle počtu kroků $k$.** Označme $L_k$ hrany vybrané v prvních $k$ krocích. Tvrzení $V(k)$: existuje minimální kostra $K$ s $L_k \subseteq E(K)$.
> > - $k = 0$: $L_0 = \emptyset$ je podmnožinou hran libovolné minimální kostry (ta existuje, koster je konečně mnoho).
> > - $k \to k + 1$: podle indukčního předpokladu existuje minimální kostra $K'$ s $L_k \subseteq E(K')$ („svědek“). V kroku $k + 1$ vybereme hranu $e = \{u, v\}$ mezi $S$ a $S'$, nejlevnější trčící z $S$ (bez újmy na obecnosti $u \in S$).
> >   - Je-li $e \in E(K')$, pak $L_{k+1} = L_k \cup \{e\} \subseteq E(K')$ a $K'$ je svědkem i pro $k + 1$.
> >   - Je-li $e \notin E(K')$: $K'$ je souvislá, takže v ní vede cesta z $u$ do $v$. Začíná v $S$ a končí mimo $S$, takže obsahuje hranu $f$, která trčí z $S$. Protože $e$ je nejlevnější trčící z $S$, je $c(e) \leq c(f)$. Graf $K''$, který vznikne z $K'$ přidáním $e$ a odebráním $f$, je opět kostra (přidáním $e$ vznikne jediná kružnice, $f$ na ní leží, jejím odebráním zůstane souvislý graf s $n - 1$ hranami). Platí $c(K'') = c(K') + c(e) - c(f) \leq c(K')$, a protože $K'$ je minimální, je $c(K'') = c(K')$, tedy i $K''$ je minimální. Hrana $f$ trčí z $S$, takže nepatří do $L_k$ (hrany $L_k$ vedou uvnitř komponent), proto $L_{k+1} \subseteq E(K'')$.
> >
> > **Závěr.** Po $n - 1$ krocích existuje minimální kostra $K$ s $L_{n-1} \subseteq E(K)$. Ale $\lvert L_{n-1} \rvert = n - 1 = \lvert E(K) \rvert$, takže $L_{n-1} = E(K)$ a výstup $(V, L_{n-1}) = K$ je minimální kostra. ∎

^veta-korektnost-obecneho-algoritmu

> [!obrazek] Výměna hran v důkazu
> ![[lgr15-vymena.png]]
> *Modře cesta z $u$ do $v$ v minimální kostře $K'$, zeleně vybraná hrana $e$ (nejlevnější trčící z $S$), červeně čárkovaně hrana $f$ té cesty, která z $S$ vystupuje. Výměnou $f$ za $e$ cena neroste.*

> [!lidsky] Lidsky
> Důkaz je „výměnný trik“: vezmi nejlevnější kostru, která zatím souhlasí se vším, co algoritmus vybral. Když nový výběr $e$ v ní není, najdi v ní hranu $f$, která dělá stejnou práci (vede ze stejného ostrova ven), a vyměň ji za $e$. Protože $e$ je nejlevnější ven, kostra nezdraží. Takže nejlevnější kostra souhlasící s výběrem existuje pořád.

## §2 Korektnost a složitost algoritmu (handout 9, slajdy 3–7)

> [!definice] Definice · handout 9, slajd 4
> **Totální korektnost** algoritmu znamená dvě věci:
> - **terminace**: algoritmus zastaví pro každý přípustný vstup,
> - **parciální korektnost**: pokud algoritmus zastaví, dá očekávaný výstup.

^def-totalni-korektnost

> [!lidsky] Lidsky
> Kuchař musí jednak skončit (nevařit donekonečna), jednak když skončí, musí na talíři být to, co sis objednal. Každá polovina zvlášť nestačí: algoritmus, který se nikdy nezastaví, je parciálně korektní „zadarmo“.

> [!example] Příklad
> Obecný algoritmus na minimální kostru: terminace, protože po $n - 1$ krocích je jedna komponenta; parciální korektnost, protože pak $L$ jsou hrany minimální kostry. Naopak „dokud má graf víc než $n - 1$ hran, odeber libovolnou hranu“ zastaví (variant = počet hran, každým krokem klesne o 1), ale parciálně korektní není: může odebrat [[most]], takže výsledek s $n - 1$ hranami nemusí být [[kostra grafu|kostra]].

> [!definice] Definice · handout 9, slajd 5
> - **Variant** je veličina, která se během algoritmu mění a jejíž jistá hodnota zaručí, že algoritmus skončí (slouží k důkazu terminace).
> - **Invariant** je vlastnost, která se během algoritmu nemění a která při skončení zaručí správný výstup (slouží k důkazu parciální korektnosti). Neměnnost invariantu se většinou dokazuje indukcí podle počtu průchodů cyklem.

^def-variant-invariant

> [!lidsky] Lidsky
> **Variant** je odpočet: číslo, které každým krokem klesne (třeba počet nepoužitých hran), a protože nemůže klesat donekonečna, algoritmus skončí. **Invariant** je slib, který platí před každým krokem i po něm („to, co mám, je kus nějakého správného řešení“); na konci z něj vyplyne, že výsledek je správný.

> [!example] Příklad
> Obecný algoritmus na minimální kostru: variant $\lvert \mathcal{S} \rvert$ (počet komponent, klesá z $n$ na 1), invariant „existuje minimální kostra $K'$ s $L \subseteq E(K')$“. Algoritmus na eulerovský tah (§6): variant počet nepoužitých hran, invariant „každý neprodloužitelný tah z kroku 2 je uzavřený“.

> [!definice] Definice · handout 9, slajd 7
> Buďte $f, g$ reálné funkce, $g(x) \geq 0$ pro všechna dostatečně velká $x$. Funkce **$f$ je $O(g)$**, když existují $c > 0$ a $x_0 \in \mathbb{R}$ taková, že pro všechna $x \geq x_0$ platí $\lvert f(x) \rvert \leq c \cdot g(x)$.

^def-o-notace

> [!lidsky] Lidsky
> „$f$ neroste rychleji než nějaký násobek $g$, aspoň od jistého místa dál.“ Konstanty a pomalejší členy se zahodí: čas $3n^2 + 5n + 7$ je prostě $O(n^2)$. Časová složitost grafového algoritmu se měří v počtu vrcholů $n$ a hran $m$, základní operace (porovnání, přiřazení) stojí jednotku času.

> [!example] Příklad
> $f(n) = 3n^2 + 5n \log_2 n$ je $O(n^2)$: pro $n \geq 1$ je $\log_2 n \leq n$, takže $f(n) \leq 3n^2 + 5n^2 = 8n^2$; stačí $c = 8$, $x_0 = 1$. Naopak $n^3$ **není** $O(n^2)$: $n^3 \leq c n^2$ by znamenalo $n \leq c$ pro všechna velká $n$.

> [!navic] Proč $O(m \log m) = O(m \log n)$
> V obyčejném grafu je $m \leq \binom{n}{2} < n^2$, takže $\log m < 2 \log n$. Obě vyjádření se tedy liší jen konstantou 2 a v O-notaci jsou stejná. Pro **řídký** graf ($m \approx n$) to dává $O(n \log n)$, pro **hustý** ($m \approx n^2$) $O(n^2 \log n)$.

## §3 Reprezentace grafu (handout 9, slajdy 8–13)

Graf $G = (V, E)$ má $n$ vrcholů $V = \{1, \dots, n\}$ a $m$ hran. Na volbě datové struktury závisí čas i paměť algoritmu. Všechny příklady v tomto oddílu jsou pro jeden graf:

> [!obrazek] Graf pro příklady
> ![[lgr15-reprezentace.png]]
> *Vrcholy 1–4, oranžově jména hran v pořadí $e_1 = 12$, $e_2 = 23$, $e_3 = 13$, $e_4 = 34$.*

> [!definice] Definice · handout 9, slajd 9
> - **Seznam hran**: všechny hrany, např. jako dvě pole $U$, $W$ délky $m$, kde $e_i = \{U[i], W[i]\}$ (lze částečně setřídit: menší konec do $U$, $U$ vzestupně).
> - **Seznam sousedů** (seznam incidentních hran): pro každý vrchol seznam hran, které z něj vedou, nebo rovnou sousedních vrcholů. Hrana $\{i, j\}$ je v seznamu $i$ **i** v seznamu $j$.

^def-seznam-hran

> [!lidsky] Lidsky
> Seznam hran je jako telefonní seznam hovorů „kdo s kým“; seznam sousedů je jako kontakty v telefonu každého zvlášť. Druhý je rychlejší na otázku „koho zná vrchol 3“, protože se nemusí procházet všechny hrany.

> [!example] Příklad
> Seznam hran: $U = (1, 2, 1, 3)$, $W = (2, 3, 3, 4)$. Seznam sousedů: $1: 2, 3$; $2: 1, 3$; $3: 1, 2, 4$; $4: 3$. Součet délek seznamů je $2 + 2 + 3 + 1 = 8 = 2m$ ([[lemma o podávání rukou]]).

> [!definice] Definice · handout 9, slajd 10
> **Matice sousednosti** grafu $G$ je čtvercová matice $A = (a_{i,j})$ typu $n \times n$, kde $a_{i,j} = 1$, když $\{i, j\} \in E$, a $a_{i,j} = 0$ jinak. Pro [[obecný graf]] je $a_{i,j}$ počet hran s konci $i$ a $j$. Matice sousednosti neorientovaného grafu je **symetrická**. Varianty: matice délek hran, [[ohodnocený graf|matice cen]] hran.

^def-matice-sousednosti

> [!lidsky] Lidsky
> Tabulka „kdo s kým“: řádek je jeden vrchol, sloupec druhý, jednička znamená hranu. Odpověď na „je $\{i, j\}$ hrana?“ je okamžitá (podíváš se do jednoho políčka), ale tabulka zabírá $n^2$ políček, i když je hran málo.

> [!example] Příklad
> Pro graf výše:
> $$
> A = \begin{pmatrix} 0 & 1 & 1 & 0 \\ 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}, \qquad
> A^2 = \begin{pmatrix} 2 & 1 & 1 & 1 \\ 1 & 2 & 1 & 1 \\ 1 & 1 & 3 & 0 \\ 1 & 1 & 0 & 1 \end{pmatrix}
> $$
> Na diagonále $A^2$ jsou stupně $2, 2, 3, 1$; $(A^2)_{1,4} = 1$ je jediný sled $1 - 3 - 4$ délky 2.

> [!veta] Věta · handout 9, slajd 11
> Buď $A$ ==matice sousednosti neorientovaného grafu $G$==. Pak
> 1. **matice $A^2$ má na pozici $(i, i)$ stupeň vrcholu $i$**,
> 2. **matice $A^k$ má na pozici $(i, j)$ počet sledů délky $k$ z vrcholu $i$ do vrcholu $j$.**
>
> > [!note]- Důkaz (idea)
> > Indukcí podle $k$. Pro $k = 1$ je $a_{i,j}$ počet sledů délky 1 (hran). Krok: $(A^{k+1})_{i,j} = \sum_{\ell} (A^k)_{i,\ell}\, a_{\ell,j}$. Každý sled délky $k + 1$ z $i$ do $j$ je sled délky $k$ z $i$ do nějakého $\ell$ a pak hrana $\ell j$; součet přes $\ell$ je přesně tento počet. Bod 1: sled délky 2 z $i$ do $i$ je „tam a zpátky“ po jedné hraně, takže jich je $d(i)$.

^veta-mocniny-matice-sousednosti

> [!lidsky] Lidsky
> Násobení matic samo „chodí po grafu“: jeden součin = jeden krok navíc. $(A^3)_{1,1} = 2$ v grafu výše jsou dvě procházky trojúhelníku $1 - 2 - 3 - 1$ a $1 - 3 - 2 - 1$.

> [!definice] Definice · handout 9, slajd 12
> **Matice incidence** grafu $G$ s uspořádanými hranami $e_1, \dots, e_m$ je obdélníková matice $B = (b_{i,j})$ typu $n \times m$, kde $b_{i,j} = 1$, je-li $i$ krajní vrchol hrany $e_j$, a $b_{i,j} = 0$ jinak. Je-li $e_j = \{i, k\}$, má $j$-tý sloupec jedničky právě na pozicích $i$ a $k$.

^def-matice-incidence

> [!lidsky] Lidsky
> Řádky jsou vrcholy, sloupce hrany, jednička říká „tahle hrana se dotýká tohohle vrcholu“. Každý sloupec má přesně dvě jedničky; součet řádku je stupeň vrcholu.

> [!example] Příklad
> Pro graf výše (sloupce $e_1, \dots, e_4$):
> $$
> B = \begin{pmatrix} 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 1 \end{pmatrix}
> $$
> Součty řádků $2, 2, 3, 1$ jsou stupně.

> [!veta] Věta · handout 9, slajd 13
> Buď $B$ ==matice incidence neorientovaného grafu $G$ s $n$ vrcholy==, počítáno nad tělesem $\mathbb{Z}_2$. Pak
> 1. **$G$ obsahuje kružnici, právě když jsou sloupce $B$ lineárně závislé**,
> 2. **$G$ je souvislý, právě když $\operatorname{hod} B = n - 1$**,
> 3. **$G$ má $p$ komponent souvislosti, právě když $\operatorname{hod} B = n - p$.**

^veta-hodnost-matice-incidence

> [!lidsky] Lidsky
> Nad $\mathbb{Z}_2$ je $1 + 1 = 0$. Sečti sloupce hran jedné kružnice: každý vrchol kružnice se v nich objeví dvakrát, takže vyjde nulový vektor, a to je [[lineární závislost]]. [[hodnost|Hodnost]] pak počítá, kolik hran je „opravdu potřeba“: pro souvislý graf $n - 1$, tolik, kolik má kostra.
>
> *Příklad:* v grafu výše $e_1 + e_2 + e_3 = (1 + 0 + 1,\ 1 + 1 + 0,\ 0 + 1 + 1,\ 0) = \mathbf{0}$ (kružnice $1 - 2 - 3$), $\operatorname{hod} B = 3 = 4 - 1$, graf je souvislý.

> [!navic] Srovnání reprezentací
> | reprezentace | paměť | test „je $\{i, j\}$ hrana?“ |
> |---|---|---|
> | seznam hran | $O(m)$ | $O(m)$ (projít všechny hrany) |
> | seznam sousedů | $O(n + m)$ | $O(d(i)) \leq O(n)$ |
> | matice sousednosti | $O(n^2)$ | $O(1)$ |
> | matice incidence | $O(n \cdot m)$ | $O(m)$ (projít řádek $i$) |
>
> Pro řídké grafy se vyplatí seznamy, pro husté nebo pro časté dotazy na konkrétní hranu matice sousednosti.

## §4 Borůvkův–Kruskalův algoritmus (handout 10, slajdy 17–20)

> [!definice] Algoritmus · handout 10, slajdy 17–18
> **Vstup:** ohodnocený (ne nutně souvislý) graf $G = (V, E)$. **Výstup:** hrany $L$ minimální kostry (u nesouvislého grafu minimálního vepsaného [[les|lesa]]).
> - $\mathcal{S} \leftarrow \{\{v\} : v \in V\}$, $L \leftarrow \emptyset$, $i \leftarrow 1$; seřaď hrany podle ceny $e_1, \dots, e_m$, $c(e_1) \leq \dots \leq c(e_m)$.
> - Dokud $\lvert \mathcal{S} \rvert > 1$ a $i \leq m$: má-li $e_i = \{u, v\}$ konce v **různých** komponentách $S \ni u$, $S' \ni v$, přidej $e_i$ do $L$ a sjednoť $S$, $S'$. Pak $i \leftarrow i + 1$.
> - Vrať $L$.

^def-kruskal

> [!lidsky] Lidsky
> Hladový algoritmus: ber hrany od nejlevnější a každou přijmi, pokud nevytvoří [[kružnice|kružnici]] (tj. pokud její konce ještě nejsou ve stejném ostrově). Je to případ obecného algoritmu: celkově nejlevnější hrana mezi dvěma komponentami je nejlevnější trčící ven **pro obě**.

> [!example] Příklad
> Graf z §1, pořadí z handoutu $13, 34, 14, 23, 12, 35, 25, 24$ (ceny $1, 1, 2, 3, 3, 4, 5, 6$):
> - $13$ ✓, $34$ ✓, $14$ ✗ (1 a 4 už jsou spojené přes 3, vznikla by kružnice), $23$ ✓, $12$ ✗, $35$ ✓; teď je jedna komponenta, konec.
> - Výsledek $\{13, 34, 23, 35\}$, cena 9 (oranžová kostra na obrázku v §1).

> [!navic] FIND a UNION
> Algoritmus potřebuje dvě operace nad rozkladem $\mathcal{S}$ množiny $V$: **FIND($v$)** = do které komponenty patří $v$, a **UNION($S, S'$)** = sjednoť dvě komponenty. Jednoduchá struktura: pole $\mathcal{S}$ délky $n$, kde $\mathcal{S}(v)$ je jméno komponenty s vrcholem $v$. Pak FIND trvá $O(1)$ a UNION $O(\min\{\lvert S \rvert, \lvert S' \rvert\})$: přejmenují se vrcholy **menší** komponenty.

> [!veta] Časová náročnost · handout 10, slajd 20
> S polem jmen komponent trvá přidávání hran celkem **$O(m + n \log n)$** a třídění hran **$O(m \log m) = O(m \log n)$**. Celkem tedy **$O(m \log n)$**, nejdelší fází je třídění.
>
> > [!note]- Proč UNION stojí dohromady jen $O(n \log n)$
> > Vrchol se přejmenovává jen tehdy, když je v menší komponentě, a jeho komponenta se tím aspoň zdvojnásobí. Komponenta má nejvýš $n$ vrcholů, takže se jeden vrchol přejmenuje nejvýš $\log_2 n$-krát. Přes všech $n$ vrcholů je to $O(n \log n)$. K tomu $m$ dotazů FIND po $O(1)$, tedy $O(m)$.

^veta-slozitost-kruskal

> [!lidsky] Lidsky
> Nejvíc práce je hrany na začátku srovnat podle ceny. Samotné procházení a slučování ostrovů je díky triku „menší ostrov se přejmenuje podle většího“ skoro zadarmo.

## §5 Jarníkův–Primův algoritmus (handout 10, slajdy 21–25)

> [!definice] Algoritmus · handout 10, slajdy 21–22
> **Vstup:** ohodnocený (ne nutně souvislý) graf $G = (V, E)$. **Výstup:** hrany $L$ minimální kostry (u nesouvislého grafu kostry komponenty startovního vrcholu).
> - Vyber vrchol $v$, $S \leftarrow \{v\}$, $L \leftarrow \emptyset$.
> - Dokud $S \neq V$ a z $S$ trčí nějaká hrana: vyber nejlevnější hranu $e = \{u, w\}$ s $u \in S$, $w \notin S$; $L \leftarrow L \cup \{e\}$, $S \leftarrow S \cup \{w\}$.
> - Vrať $L$.

^def-jarnik

> [!lidsky] Lidsky
> Jeden ostrov roste jako krystal: v každém kroku přibere ten soused, ke kterému vede nejlevnější hrana. Je to obecný algoritmus, ve kterém se vždy rozhoduje za tuto jednu komponentu, takže stačí pamatovat si jen její vrcholy.

> [!example] Příklad
> Graf z §1, start ve vrcholu 1: z $\{1\}$ nejlevnější ven $13$ (1); z $\{1, 3\}$: $34$ (1); z $\{1, 3, 4\}$: kandidáti $12$ (3), $23$ (3), $35$ (4), vezme se $12$; z $\{1, 2, 3, 4\}$: $35$ (4) (lepší než $25$ s cenou 5). Výsledek $\{13, 34, 12, 35\}$, cena 9 (modrá kostra v §1).

> [!veta] Časová náročnost · handout 10, slajd 23
> Drží-li se v paměti pro každý vrchol $w \notin S$ nejlevnější hrana z $S$ do $w$, je časová náročnost **$O(n^2)$**.
>
> > [!note]- Proč
> > Pole $P$ délky $n$: $P[w] = c(\{v, w\})$ pro nejlevnější hranu z $S$ do $w$ ($\infty$, když žádná není), pole $O$ délky $n$: $O[w] = v$, odkud je $w$ nejlevněji napojený. Krok cyklu: najdi $w \notin S$ s nejmenším $P[w]$ ($O(n)$), přidej hranu $\{O[w], w\}$, a pro sousedy $x \notin S$ vrcholu $w$ zkontroluj, jestli $c(\{w, x\}) < P[x]$, a případně přepiš $P[x]$, $O[x]$ ($O(n)$). Kroků je $n - 1$, celkem $O(n^2)$.

^veta-slozitost-jarnik

> [!lidsky] Lidsky
> Každé kolo stojí jedno projití pole délky $n$, kol je $n - 1$. U hustého grafu ($m \approx n^2$) je to lepší než Kruskal ($O(n^2 \log n)$), u řídkého ($m \approx n$) naopak vyhrává Kruskal ($O(n \log n)$).

> [!pozor] Častá chyba
> Jarník bere nejlevnější hranu **trčící z rostoucí komponenty**, ne nejlevnější hranu v celém grafu. Na grafu z §1 je po $\{1, 3, 4\}$ v grafu ještě levná hrana $14$ (2), ale ta vede uvnitř komponenty, takže se nebere.

## §6 Eulerovské grafy (handout 9, slajdy 14–27)

> [!navic] Sedm mostů města Královce
> Obyvatelé Královce (dnes Kaliningrad) se sázeli, zda jde přejít každý ze sedmi mostů přes řeku Pregolu právě jednou a vrátit se domů. Leonhard Euler to roku 1736 vyřešil: pevniny nahradil vrcholy a mosty hranami a ukázal, že to nejde. Tím vznikla teorie grafů.
>
> > [!obrazek] Graf Královce
> > ![[lgr15-kralovec.png]]
> > *Vrcholy A–D jsou čtyři pevniny (A ostrov), modré hrany sedm mostů (mezi A a B i mezi A a C po dvou, je to obecný graf s paralelními hranami). Červeně stupně: všechny čtyři jsou liché.*

> [!definice] Definice · handout 9, slajdy 16–17
> **Eulerovský tah** v grafu $G$ je [[tah]], který obsahuje všechny hrany a všechny vrcholy $G$ (každou hranu právě jednou, každý vrchol aspoň jednou); může být uzavřený nebo otevřený. Graf, ve kterém existuje **uzavřený** eulerovský tah, je **eulerovský graf**. Platí i pro [[obecný graf|obecné grafy]].

^def-eulerovsky-tah

> [!lidsky] Lidsky
> Eulerovský tah = nakreslit celý graf jedním tahem tužky, aniž bys čáru kreslil dvakrát. Eulerovský graf = jde to tak, že skončíš tam, kde jsi začal.

> [!example] Příklad
> $K_5$ je eulerovský: např. $1 - 2 - 3 - 4 - 5 - 1 - 3 - 5 - 2 - 4 - 1$ projde všech 10 hran. „Domeček“ (čtverec $1 2 3 4$ s úhlopříčkami $13$, $24$ a střechou $3 - 5 - 4$) má otevřený eulerovský tah $1 - 2 - 3 - 1 - 4 - 3 - 5 - 4 - 2$, ale eulerovský není. Cesta $P_2$ má otevřený eulerovský tah, kružnice $C_n$ je eulerovská.

> [!veta] Věta · handout 9, slajd 17
> **Neorientovaný graf je eulerovský, právě když je ==souvislý== a ==každý jeho vrchol má sudý stupeň==.**
>
> > [!note]- Důkaz
> > **⇒** Buď $T$ uzavřený eulerovský tah. Mezi libovolnými dvěma vrcholy $u$, $v$ vede úsek tahu $T$ (sled), ten se podle [[lemma o zkrácení na cestu|lemmatu o zkrácení]] zkrátí na cestu, takže $G$ je [[souvislý graf|souvislý]]. Stupně: kdykoli tah projde vrcholem $v$, jednou hranou do něj vejde a druhou vyjde; také začátek a konec se spárují, protože tah je uzavřený. Prochází-li tah vrcholem $v$ $k$-krát, je $d(v) = 2k$, sudé číslo.
> >
> > **⇐** Algoritmem níže: v souvislém grafu se sudými stupni najde uzavřený eulerovský tah.
> > 1. Vyber libovolný vrchol $v$.
> > 2. Z $v$ prodlužuj náhodně tah po dosud nepoužitých hranách, dokud to jde. Protože jsou všechny stupně sudé, neprodloužitelný tah je uzavřený (lemma o neprodloužitelném tahu).
> > 3. Obsahuje-li tah všechny hrany, konec. Jinak (graf je souvislý) leží v tahu vrchol $w$, ze kterého trčí nepoužitá hrana (lemma o nepoužité hraně); tah ve $w$ rozpoj, polož $v := w$ a pokračuj krokem 2. Nový uzavřený tah z $w$ se vloží do starého.
> >
> > Variant: počet nepoužitých hran klesá až na 0. Invariant: každý neprodloužitelný tah z kroku 2 je uzavřený. Na konci je tedy tah uzavřený a obsahuje všechny hrany. ∎

^veta-eulerovske-grafy

> [!lidsky] Lidsky
> Do každého vrcholu musíš vejít a zase vyjít, takže hrany se v každém vrcholu spotřebovávají po dvojicích. Lichý stupeň by znamenal, že v tom vrcholu jednou zůstaneš trčet (nebo jsi tam začal). A graf musí být z jednoho kusu, jinak se na druhý ostrov nedostaneš.
>
> *Příklad:* Královec má stupně $5, 3, 3, 3$, žádný uzavřený (ani otevřený) eulerovský tah neexistuje. $K_5$ má všechny stupně 4 a je souvislý, takže je eulerovský.

> [!veta] Lemma 1 · handout 9, slajd 19
> Má-li graf ==všechny vrcholy sudého stupně==, pak **tah, který už nejde prodloužit (na jeho konec nelze přidat nepoužitou hranu), je uzavřený**.
>
> > [!note]- Důkaz
> > Tah $T$ začíná ve $v_0$ a končí ve $v_k \neq v_0$. Každý průchod vnitřkem tahu přes $v_k$ spotřebuje 2 hrany, a konec ještě jednu, takže tah použil z $v_k$ lichý počet hran. Stupeň $v_k$ je sudý, zbývá tedy aspoň jedna nepoužitá hrana z $v_k$ a tah jde prodloužit. Spor.

^veta-lemma-neprodlouzitelny-tah

> [!veta] Lemma 2 · handout 9, slajd 19
> Je-li graf ==souvislý== a ==tah $T$ v něm není eulerovský==, pak **v tahu $T$ leží vrchol, ze kterého trčí hrana neležící v $T$**.
>
> > [!note]- Důkaz
> > Nějaká hrana $\{x, y\}$ v tahu není. Graf je souvislý, takže z vrcholu tahu $v_0$ vede cesta do $x$; prodluž ji hranou $\{x, y\}$. Na tomto sledu najdi **první hranu, která v tahu neleží** (existuje, aspoň $\{x, y\}$). Její počáteční vrchol je buď $v_0$, nebo koncem předchozí hrany sledu, která v tahu leží; v obou případech leží v tahu, a z něj tato nepoužitá hrana trčí. ∎

^veta-lemma-nepouzita-hrana

> [!lidsky] Lidsky
> Lemma 1: se sudými stupni nikde neuvízneš, jinde než doma. Lemma 2: když jsi ještě něco nepřešel, dá se na to navázat z místa, kde už jsi byl, protože graf je z jednoho kusu.

> [!definice] Algoritmus na eulerovský tah · handout 9, slajdy 18 a 21–23
> **Vstup:** souvislý graf $G = (V, E)$, každý vrchol kladného sudého stupně, $\lvert E \rvert = m$. **Výstup:** uzavřený eulerovský tah $T = (v_0 e_1 v_1 \dots e_m v_m)$.
> - Vyber vrchol $v$, $T \leftarrow (v)$, všechny hrany nepoužité, $j \leftarrow 0$ (délka zkontrolované části tahu).
> - Dokud $T$ nemá všech $m$ hran: posouvej $j$, dokud z $v_j$ netrčí nepoužitá hrana; z $u_0 = v_j$ prodlužuj nový tah $F$ po nepoužitých hranách, dokud to jde (skončí ve $v_j$); **vlož $F$ do $T$ na místo $v_j$**.
> - Vrať $T$.
>
> Datové struktury: graf jako seznam incidentních hran pro každý vrchol (nepoužitá hrana z $v$ se najde v čase $O(1)$), tah jako spojový seznam (vložení $F$ = přepsání dvou ukazatelů). Časová náročnost **$O(m)$**.

^def-algoritmus-eulerovsky-tah

> [!lidsky] Lidsky
> Jdi náhodně, dokud to jde; vrátíš se domů. Pak se podívej, kde na cestě zbyla nepřejitá odbočka, projdi ji jako okružní výlet a vlož ho do trasy. Opakuj, dokud nezůstane nic. Každou hranu vezmeš do ruky jen dvakrát (při přidání a při kontrole odboček), proto lineární čas.

> [!example] Příklad
> Graf s hranami $12, 23, 31, 25, 56, 64, 42$ (dva „okruhy“ spojené ve vrcholu 2, stupně $2, 4, 2, 2, 2, 2$):
> - start v 1, náhodný tah $T = 1 - 2 - 3 - 1$, uzavřený;
> - kontrola: z 1 nic nevede, z 2 trčí nepoužitá $25$; tah $F = 2 - 5 - 6 - 4 - 2$;
> - vložení: $T = 1 - 2 - 5 - 6 - 4 - 2 - 3 - 1$, všech 7 hran, konec.
>
> > [!obrazek] Vkládání uzavřeného tahu
> > ![[lgr15-euler.png]]
> > *Modře první neprodloužitelný tah $T$, šedě čárkovaně hrany, které zatím nikdo nepoužil; zeleně tah $F$ z vrcholu 2 (zvýrazněn), který se vloží do $T$ na místo vrcholu 2.*

> [!veta] Věta · handout 9, slajd 25
> **V neorientovaném grafu existuje otevřený eulerovský tah, právě když je graf ==souvislý== a má ==právě dva vrcholy lichého stupně==.** Tah pak začíná v jednom a končí ve druhém z nich; algoritmus je stejný, jen se začne ve vrcholu lichého stupně.

^veta-otevreny-eulerovsky-tah

> [!lidsky] Lidsky
> Začátek a konec tahu jsou jediná místa, kde se hrany nespárují, takže lichý stupeň smí mít právě ony dva. Trik: spoj je jednou hranou navíc, najdi uzavřený tah a přidanou hranu zase vyhoď.
>
> *Příklad:* domeček z příkladu u definice eulerovského tahu má stupně $3, 3, 4, 4, 2$, liché jsou vrcholy 1 a 2, takže jde nakreslit jedním tahem z 1 do 2 (ale ne uzavřeným).

> [!veta] Věta · handout 9, slajd 26
> Má-li ==souvislý neorientovaný graf $G$ celkem $2k > 0$ vrcholů lichého stupně==, pak **ho lze pokrýt $k$ hranově disjunktními tahy**.
>
> > [!note]- Důkaz (algoritmus)
> > Spoj liché vrcholy libovolně do dvojic $k$ novými hranami (mohou vzniknout paralelní hrany, to nevadí). Teď jsou všechny stupně sudé a graf je souvislý, takže má uzavřený eulerovský tah. Vyhozením $k$ přidaných hran se tah rozpadne na $k$ tahů, které dohromady obsahují každou původní hranu právě jednou.

^veta-pokryti-tahy

> [!lidsky] Lidsky
> Kolikrát musíš zvednout tužku? Počet lichých vrcholů vyděl dvěma. Méně to nejde: každý tah „spotřebuje“ nejvýš dva liché vrcholy (svůj začátek a konec).
>
> *Příklad:* Královec má 4 liché vrcholy, pokryje se 2 tahy. $K_4$ má 4 vrcholy stupně 3, také 2 tahy.

## Kartičky

*Oranžové kartičky (pojmy a teorie) jsou v aplikaci [[Archiv přednášek#Kartičky|Kartičky]] povinné k dennímu opakování, pojmy z této přednášky taky. Zelené příklady jsou tam jen na procvičení. Nejdřív odpověz nahlas nebo na papír, pak rozklikni.*

> [!karta|01]- Proč obecný algoritmus na minimální kostru v souvislém grafu vždy skončí, a po kolika krocích?
> **Variant** je počet komponent $\lvert \mathcal{S} \rvert$: každý krok spojí dvě komponenty, takže klesne o 1, z $n$ na 1, tedy **po $n - 1$ krocích**. Vhodná hrana vždy existuje, protože z každé komponenty $S \neq V$ souvislého grafu nějaká hrana trčí.

> [!karta|02]- Ukaž indukční krok důkazu, že hrany $L$ obecného algoritmu leží v nějaké minimální kostře.
> Svědek $K'$ s $L_k \subseteq E(K')$, nová hrana $e = \{u, v\}$ je nejlevnější z $S$. Je-li $e \in K'$, hotovo. Jinak cesta $u \to v$ v $K'$ obsahuje hranu $f$ ven z $S$, $c(e) \leq c(f)$; **$K'' = K' + e - f$** je kostra, $c(K'') \leq c(K')$, tedy minimální, a $L_{k+1} \subseteq E(K'')$.

> [!karta|03]- Proč je výstup obecného algoritmu minimální kostra, když platí invariant „$L \subseteq E(K')$ pro nějakou minimální kostru $K'$“?
> Na konci je $\lvert L \rvert = n - 1$ a každá kostra má $n - 1$ hran. Z $L \subseteq E(K')$ a **stejného počtu prvků** plyne $L = E(K')$, takže $(V, L) = K'$ je minimální kostra.

> [!karta|04]- Proč je Borůvkův–Kruskalův algoritmus speciálním případem obecného algoritmu?
> Kruskal bere **celkově nejlevnější** hranu, jejíž konce jsou v různých komponentách. Ta je pak nejlevnější hranou trčící ven z **obou** těch komponent (každá levnější hrana z nich už leží uvnitř nějaké komponenty), takže splňuje podmínku obecného algoritmu.

> [!karta|05]- Proč stojí v Kruskalově algoritmu všechny operace UNION dohromady jen $O(n \log n)$?
> Přejmenovávají se vrcholy **menší** komponenty a ta se sloučením aspoň **zdvojnásobí**. Komponenta má nejvýš $n$ vrcholů, takže se každý vrchol přejmenuje nejvýš $\log_2 n$-krát; přes $n$ vrcholů $O(n \log n)$.

> [!karta|06]- Jaká je časová složitost Borůvkova–Kruskalova algoritmu a která fáze je nejdelší?
> Třídění hran **$O(m \log m) = O(m \log n)$** (protože $m < n^2$). Přidávání hran: $m$ krát FIND po $O(1)$ a UNION celkem $O(n \log n)$, tedy $O(m + n \log n)$. Celkem **$O(m \log n)$**, nejdelší je **třídění**.

> [!karta|07]- Jaká pole si drží Jarníkův–Primův algoritmus a proč je jeho složitost $O(n^2)$?
> $P[w]$ = cena nejlevnější hrany z $S$ do $w \notin S$, $O[w]$ = odkud je $w$ napojený. Každý z $n - 1$ kroků: najdi minimum v $P$ (**$O(n)$**) a aktualizuj $P$, $O$ pro sousedy nového vrcholu (**$O(n)$**). Celkem **$O(n^2)$**.

> [!karta|08]- Čím se liší Kruskalův a Jarníkův algoritmus a kdy je který rychlejší?
> - **Kruskal:** hrany globálně od nejlevnější, roste víc komponent naráz; $O(m \log n)$; nesouvislý vstup ⇒ minimální vepsaný les.
> - **Jarník:** roste jedna komponenta; $O(n^2)$; nesouvislý vstup ⇒ kostra komponenty startu.
> - Řídký graf ($m \approx n$): rychlejší **Kruskal**; hustý ($m \approx n^2$): **Jarník**.

> [!karta|09]- Porovnej seznam hran, seznam sousedů, matici sousednosti a matici incidence podle paměti a času testu „je $\{i, j\}$ hrana?“.
> - seznam hran: $O(m)$, test **$O(m)$**
> - seznam sousedů: $O(n + m)$, test **$O(d(i)) \leq O(n)$**
> - matice sousednosti: **$O(n^2)$**, test **$O(1)$**
> - matice incidence: $O(n \cdot m)$, test $O(m)$

> [!karta|10]- Proč je na diagonále $A^2$ (matice sousednosti obyčejného grafu na druhou) stupeň vrcholu?
> $(A^2)_{i,i} = \sum_\ell a_{i,\ell}\, a_{\ell,i} = \sum_\ell a_{i,\ell}^2 = \sum_\ell a_{i,\ell}$, a to je **počet sousedů** vrcholu $i$, tedy $d(i)$. Jinak řečeno: sled délky 2 z $i$ do $i$ je „tam a zpátky“ po jedné hraně.

> [!karta|11]- Proč jsou sloupce matice incidence hran jedné kružnice lineárně závislé nad $\mathbb{Z}_2$?
> Každý vrchol kružnice je koncem **právě dvou** jejích hran. Součet jejich sloupců má v každém řádku $0$ nebo $1 + 1 = 0$ (nad $\mathbb{Z}_2$), tedy je to **nulový vektor**: netriviální lineární kombinace dává nulu.

> [!karta|12]- Dokaž, že eulerovský graf je souvislý a má všechny stupně sudé.
> **Souvislost:** mezi $u$, $v$ vede úsek uzavřeného eulerovského tahu, ten se zkrátí na cestu. **Sudost:** každým průchodem vrcholem tah spotřebuje 2 hrany (dovnitř a ven), začátek a konec se spárují, protože tah je uzavřený. Prochází-li vrcholem $k$-krát, je **$d(v) = 2k$**.

> [!karta|13]- Proč je v grafu se sudými stupni neprodloužitelný tah vždy uzavřený?
> Kdyby tah končil ve $v_k \neq v_0$, použil by z $v_k$ **lichý** počet hran (2 za každý průchod + 1 na konci). Stupeň $v_k$ je sudý, takže by zbyla **nepoužitá hrana** a tah by šel prodloužit. Spor.

> [!karta|14]- Proč algoritmus na eulerovský tah zastaví a proč dá uzavřený eulerovský tah?
> **Variant:** počet nepoužitých hran, každým provedením kroku 2 klesne; podle lemmatu 2 (souvislost) se dá vždy navázat, dokud není nula. **Invariant:** každý neprodloužitelný tah z kroku 2 je uzavřený (lemma 1, sudé stupně), takže vkládání drží $T$ uzavřený. Na konci obsahuje **všechny hrany**.

> [!karta|15]- Proč algoritmus na eulerovský tah běží v čase $O(m)$?
> Každou hranou se projde **dvakrát**: jednou při přidání do tahu, jednou při kontrole, zda z vrcholu tahu netrčí nepoužitá hrana. Nepoužitá hrana se díky **seznamům incidentních hran** najde v $O(1)$ a vložení $F$ do spojového seznamu $T$ je přepsání **dvou ukazatelů**.

> [!karta|16]- Proč má souvislý graf otevřený eulerovský tah, právě když má právě dva vrcholy lichého stupně?
> **⇒** Ve vnitřních vrcholech se hrany párují (dovnitř a ven), liché stupně mají jen **začátek a konec**. **⇐** Spoj ty dva vrcholy novou hranou $e$: všechny stupně jsou sudé, graf má uzavřený eulerovský tah, a po vyhození $e$ zbude **otevřený** eulerovský tah.

### Příklady na procvičení

> [!priklad|17]- Najdi Kruskalovým algoritmem minimální kostru grafu s hranami $12$ (4), $13$ (2), $23$ (1), $24$ (5), $34$ (8), $35$ (10), $45$ (2), $46$ (6), $56$ (3) (v závorce ceny).
> Pořadí: $23$ (1) ✓, $13$ (2) ✓, $45$ (2) ✓, $56$ (3) ✓, $12$ (4) ✗ (kružnice $1 - 2 - 3$), $24$ (5) ✓, teď je jedna komponenta.
>
> **Kostra $\{23, 13, 45, 56, 24\}$, cena 13.**

> [!priklad|18]- Najdi Jarníkovým algoritmem minimální kostru téhož grafu ($12$ (4), $13$ (2), $23$ (1), $24$ (5), $34$ (8), $35$ (10), $45$ (2), $46$ (6), $56$ (3)) se startem ve vrcholu 1.
> $\{1\}$: $13$ (2); $\{1, 3\}$: $23$ (1); $\{1, 2, 3\}$: kandidáti $24$ (5), $34$ (8), $35$ (10), vezme se $24$; $\{1, 2, 3, 4\}$: $45$ (2); pak $56$ (3).
>
> **$\{13, 23, 24, 45, 56\}$, cena 13**, stejná kostra jako u Kruskala (je jediná).

> [!priklad|19]- Graf má hrany $12, 23, 34, 41, 13$. Napiš jeho matici sousednosti $A$ a z $A^2$, $A^3$ urči: stupeň vrcholu 1, počet sledů délky 2 z 2 do 4 a počet uzavřených sledů délky 3 z vrcholu 1.
> $A = \begin{pmatrix} 0 & 1 & 1 & 1 \\ 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 \\ 1 & 0 & 1 & 0 \end{pmatrix}$, $A^2 = \begin{pmatrix} 3 & 1 & 2 & 1 \\ 1 & 2 & 1 & 2 \\ 2 & 1 & 3 & 1 \\ 1 & 2 & 1 & 2 \end{pmatrix}$, $(A^3)_{1,1} = 4$.
>
> **$d(1) = (A^2)_{1,1} = 3$**, **$(A^2)_{2,4} = 2$** (sledy $2 - 1 - 4$ a $2 - 3 - 4$), **$(A^3)_{1,1} = 4$** (trojúhelníky $1 2 3$ a $1 3 4$, každý oběma směry).

> [!priklad|20]- Napiš matici incidence grafu na vrcholech $1, \dots, 5$ s hranami $e_1 = 12$, $e_2 = 34$, $e_3 = 45$, $e_4 = 35$ a z její hodnosti nad $\mathbb{Z}_2$ urči počet komponent.
> $B = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{pmatrix}$. Sloupce $e_2 + e_3 + e_4 = \mathbf{0}$ (kružnice $3 - 4 - 5$), $e_1, e_2, e_3$ jsou nezávislé (každý má jedničku v řádku, kde ostatní dva mají nulu: řádky 1, 3, 5), $\operatorname{hod} B = 3 = n - p = 5 - p$ ⇒ **$p = 2$ komponenty** ($\{1, 2\}$ a $\{3, 4, 5\}$).

> [!priklad|21]- Dá se v Královci projít každý z mostů právě jednou (s návratem i bez návratu)? Graf má stupně pevnin $5, 3, 3, 3$.
> Všechny čtyři stupně jsou **liché**. Uzavřený tah by potřeboval 0 lichých vrcholů, otevřený právě 2. **Nejde ani jedno.** Pokrýt mosty jde nejméně **2 tahy** ($4 / 2$).

> [!priklad|22]- Je „domeček“ s hranami $12, 23, 34, 41, 13, 24, 35, 45$ eulerovský? Dá se nakreslit jedním tahem?
> Stupně: $d(1) = 3$, $d(2) = 3$, $d(3) = 4$, $d(4) = 4$, $d(5) = 2$. Dva liché vrcholy ⇒ **eulerovský není**, ale má **otevřený eulerovský tah z 1 do 2**, např. $1 - 2 - 3 - 1 - 4 - 3 - 5 - 4 - 2$.

> [!priklad|23]- Je $K_5$ eulerovský graf? A $K_4$? Pokud ne, kolika tahy se dá pokrýt?
> $K_5$: všechny stupně **4**, souvislý ⇒ **eulerovský**. $K_4$: všechny 4 stupně jsou **3** (liché) ⇒ není eulerovský ani nemá otevřený eulerovský tah; pokryje se **2 hranově disjunktními tahy**.

> [!priklad|24]- Dokaž z definice, že $f(n) = 2n^3 + 7n^2 \log_2 n + 4$ je $O(n^3)$.
> Pro $n \geq 1$ je $\log_2 n \leq n$ a $4 \leq 4n^3$, takže $\lvert f(n) \rvert = f(n) \leq 2n^3 + 7n^3 + 4n^3 = 13n^3$. **Stačí $c = 13$, $x_0 = 1$.**

### Typové příklady na semestrální test

> [!priklad|25]- Graf na vrcholech $1, \dots, 5$ má hrany s cenami $c(12) = 2$, $c(13) = 6$, $c(15) = 5$, $c(23) = 3$, $c(24) = 8$, $c(34) = 4$, $c(35) = 7$, $c(45) = 1$. Najděte Borůvkovým–Kruskalovým algoritmem minimální kostru a zdůvodněte každý krok.
> Seřazeno: $45$ (1), $12$ (2), $23$ (3), $34$ (4), $15$ (5), $13$ (6), $35$ (7), $24$ (8).
> - $45$: 4, 5 v různých komponentách, přidat; $12$: přidat; $23$: 3 je samo, přidat ($\{1, 2, 3\}$); $34$: spojí $\{1, 2, 3\}$ a $\{4, 5\}$, přidat. Jedna komponenta, konec.
>
> **$L = \{45, 12, 23, 34\}$, cena $1 + 2 + 3 + 4 = 10$.** Minimální díky korektnosti obecného algoritmu (Kruskal je jeho případ).

> [!priklad|26]- Pro graf s cenami $c(12) = 2$, $c(13) = 6$, $c(15) = 5$, $c(23) = 3$, $c(24) = 8$, $c(34) = 4$, $c(35) = 7$, $c(45) = 1$ proveďte Jarníkův algoritmus ze startu ve vrcholu 3 a vypište pořadí přidaných hran.
> $\{3\}$: ven $23$ (3), $34$ (4), $13$ (6), $35$ (7), vezmi **$23$**. $\{2, 3\}$: $12$ (2) je nejlevnější, vezmi **$12$**. $\{1, 2, 3\}$: $34$ (4), $15$ (5), $35$ (7), $24$ (8), vezmi **$34$**. $\{1, 2, 3, 4\}$: $45$ (1), vezmi **$45$**.
>
> **Pořadí $23, 12, 34, 45$, cena 10**, stejná kostra jako Kruskal.

> [!priklad|27]- Graf má hrany $12, 23, 31, 34, 45, 53, 36, 67, 73$. Rozhodněte, zda je eulerovský, a pokud ano, najděte algoritmem z přednášky uzavřený eulerovský tah se startem ve vrcholu 1.
> Stupně $d(1) = 2$, $d(2) = 2$, $d(3) = 6$, $d(4) = d(5) = d(6) = d(7) = 2$, všechny sudé, graf je souvislý (vše visí na vrcholu 3) ⇒ **eulerovský**. Tah z 1: např. $1 - 2 - 3 - 1$ (neprodloužitelný, uzavřený). Kontrola: z 1 a 2 nic nevede, ze 3 trčí nepoužitá $34$: $F = 3 - 4 - 5 - 3 - 6 - 7 - 3$ (po návratu do 3 se tah ještě prodlouží po hranách $36$, $67$, $73$). Vložením na místo 3: **$T = 1 - 2 - 3 - 4 - 5 - 3 - 6 - 7 - 3 - 1$** (všech 9 hran).

> [!priklad|28]- Kolika nejméně hranově disjunktními tahy lze pokrýt graf krychle $Q_3$ (8 vrcholů, každý stupně 3, souvislý)? Zdůvodněte, proč to nejde méně.
> Lichých vrcholů je $8 = 2k$, podle věty stačí **$k = 4$ tahy**. Méně ne: vrchol lichého stupně musí být začátkem nebo koncem nějakého tahu (jinak by se jeho hrany v tazích párovaly a stupeň by byl sudý). Každý tah má **nejvýš 2** konce, 3 tahy pokryjí nejvýš 6 lichých vrcholů.

> [!priklad|29]- Dokažte, že souvislý graf, ve kterém má každý vrchol sudý stupeň, nemá most.
> Ať $e = \{u, v\}$ je most. Odebráním $e$ vznikne komponenta $C$ obsahující $u$, ale ne $v$. V podgrafu $C$ má $u$ stupeň $d(u) - 1$, **lichý**, a ostatní vrcholy $C$ mají sudý. Jeden vrchol lichého stupně je spor s **lemmatem o podávání rukou** (lichých vrcholů je sudý počet). **Most tedy neexistuje.** (Jinak: graf je eulerovský a $e$ leží na uzavřeném tahu, tedy na kružnici.)

---
← [[LGR 14 – Doplněk grafu, vzdálenost a stromy|26. 11. 2026 Doplněk grafu, vzdálenost a stromy]]

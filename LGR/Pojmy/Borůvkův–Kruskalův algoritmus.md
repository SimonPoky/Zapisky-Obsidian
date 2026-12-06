---
aliases: ["Kruskalův algoritmus", "Kruskal", "Borůvkův-Kruskalův algoritmus", "Borůvkova–Kruskalova algoritmu"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 10, slajdy 17–20"
---

# Borůvkův–Kruskalův algoritmus

> [!lidsky] Lidsky
> Hladový algoritmus: ber hrany od nejlevnější a přijmi každou, která nevytvoří kružnici (konce v různých komponentách). Čas O(m log n), nejdéle trvá třídění.
>
> *Příklad:* hrany v pořadí 13 (1), 34 (1), 14 (2), 23 (3), 12 (3), 35 (4): bere 13, 34, 14 přeskočí (kružnice), bere 23, 12 přeskočí, bere 35; kostra ceny 9.

**Formálně:** seřaď e₁, …, eₘ s c(e₁) ≤ … ≤ c(eₘ); pro i = 1, …, m: konce eᵢ v různých komponentách ⇒ přidej eᵢ a sjednoť je (FIND O(1), UNION O(min{|S|, |S′|})); čas O(m log m) = O(m log n); nesouvislý vstup ⇒ minimální vepsaný les

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-kruskal|přednáška 15, 3. 12. 2026]] · handout 10, slajdy 17–18 · složitost: [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^veta-slozitost-kruskal|slajd 20]]

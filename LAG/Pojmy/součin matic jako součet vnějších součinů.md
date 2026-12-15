---
aliases: ["AB = Σ aₖbₖᵀ", "násobení sloupec krát řádek", "součin po vrstvách"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 22
zdroj: "pozn. 13.16"
---

# součin matic jako součet vnějších součinů

> [!lidsky] Lidsky
> Součin matic jde spočítat po vrstvách: k-tý sloupec A krát k-tý řádek B dá matici hodnosti nejvýš 1 a všechny vrstvy se sečtou.
>
> *Příklad:* (1 2; 3 4)(5 6; 7 8) = (1; 3)(5 6) + (2; 4)(7 8) = (5 6; 15 18) + (14 16; 28 32) = (19 22; 43 50).

**Formálně:** A = (a₁ ⋯ aₖ) ∈ ℝᵐˣᵏ se sloupci aₗ, B ∈ ℝᵏˣⁿ s řádky b₁ᵀ, …, bₖᵀ ⇒ AB = a₁b₁ᵀ + ⋯ + aₖbₖᵀ

**Definice:** [[LAG 22 – Spektrální rozklad a singulární rozklad#^veta-soucin-vnejsi|přednáška 22, 11. 12. 2026]] · pozn. 13.16

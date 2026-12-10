---
aliases: ["metoda nejmenších čtverců", "metodou nejmenších čtverců", "MNČ", "least squares"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 20
zdroj: "def. 12.58"
---

# přibližné řešení metodou nejmenších čtverců

> [!lidsky] Lidsky
> Když soustava Ax = b nemá řešení (víc rovnic než neznámých, chyby měření), vezmi x, pro které je vektor chyb Ax − b nejkratší, tedy součet čtverců odchylek nejmenší.
>
> *Příklad:* x − 2y = −4, 3x − y = 0, 2x + y = 5 nemá řešení; přibližné řešení (1; 8/3) má chybu ‖Ax − b‖ = 1/√3 ≈ 0,58, bod (4/5; 12/5) má chybu 1.

**Formálně:** Buďte A ∈ ℝᵐˣⁿ, b ∈ ℝᵐ. Vektor x ∈ ℝⁿ je přibližné řešení soustavy Ax = b metodou nejmenších čtverců, jestliže minimalizuje ‖Ax − b‖ (norma ze standardního skalárního součinu v ℝᵐ)

**Definice:** [[LAG 20 – Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců#^def-mnc|přednáška 20, 4. 12. 2026]] · def. 12.58

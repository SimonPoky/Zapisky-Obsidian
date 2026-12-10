---
aliases: ["Rx = Qᵀb", "nejmenší čtverce přes QR"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 21
zdroj: "věta 12.59 + QR"
---

# metoda nejmenších čtverců pomocí QR rozkladu

> [!lidsky] Lidsky
> Když máš A = QR, přibližné řešení Ax = b nejmenšími čtverci dostaneš z trojúhelníkové soustavy Rx = Qᵀb zpětnou substitucí, bez počítání AᵀA a inverze.
>
> *Příklad:* A = (1 −2; 3 −1; 2 1), b = (−4; 0; 5): Qᵀb = (6/√14; 40/√42), zdola y = 8/3, pak x = 1.

**Formálně:** A ∈ ℝᵐˣⁿ s LN sloupci, A = QR její QR rozklad, b ∈ ℝᵐ ⇒ přibližné řešení Ax = b metodou nejmenších čtverců je jediné řešení soustavy Rx = Qᵀb (z AᵀAx = Aᵀb: RᵀQᵀQRx = RᵀQᵀb, QᵀQ = E, Rᵀ regulární)

**Definice:** [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice#^veta-mnc-qr|přednáška 21, 9. 12. 2026]] · normální rovnice: věta 12.59

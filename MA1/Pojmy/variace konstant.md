---
aliases: ["metoda variace konstant", "variace konstanty", "variací konstant"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 23
zdroj: "handout 12B, slajdy 11–13"
---

# variace konstant

> [!lidsky] Lidsky
> V řešení homogenní rovnice e^(a(t−t₀))·c nahradíš konstantu c funkcí c(t). Po dosazení se členy s c(t) vyruší a zbude rovnice pro ċ, kterou stačí zintegrovat. Metoda Eulera a Lagrange.
>
> *Příklad:* ẋ = −x + eᵗ: u = e^(−t)c(t) dá ċ = e^(2t), c = ½e^(2t) + K, u = ½eᵗ + Ke^(−t); x(0) = 4 dá K = 7/2.

**Formálně:** pro ẋ = a·x + b(t) hledej u(t) = e^(a(t−t₀))·c(t), c ∈ C¹; dosazení dá ċ(t) = e^(−a(t−t₀))·b(t), tedy c(t) = ∫ e^(−a(t−t₀))b(t) dt + K

**Definice:** [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant#^def-variace-konstant|přednáška 23, 16. 12. 2026]] · handout 12B, slajdy 11–13

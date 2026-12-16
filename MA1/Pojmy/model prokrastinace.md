---
aliases: ["prokrastinace s hyperbolickým tlakem", "modelu prokrastinace", "vylepšený model prokrastinace"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 22
zdroj: "handout 12A, slajdy 3–8"
---

# model prokrastinace

> [!lidsky] Lidsky
> Rychlost práce roste s blížící se deadline jako K/((T₁ − t) + α). α = míra ignorace deadline (malé α = velká prokrastinace), K = vnímaná náročnost. Bez α (naivní model) by práce u deadline vyrostla do nekonečna.
>
> *Příklad:* T₀ = 0, T₁ = 10, K = 2, α = 1: W(t) = 2 ln(11/(11 − t)), W(5) ≈ 1,21, W(10) = 2 ln 11 ≈ 4,80.

**Formálně:** t ∈ [T₀; T₁], Ẇ(t) = K/((T₁ − t) + α), W(T₀) = 0, K > 0, α > 0 ⇒ W(t) = K·ln((T₁ − T₀ + α)/(T₁ − t + α)); naivní model Ẇ = 1/(T₁ − t) dává W(t) = ln((T₁ − T₀)/(T₁ − t)) → +∞ pro t → T₁⁻

**Definice:** [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi#^def-model-prokrastinace|přednáška 22, 10. 12. 2026]] · handout 12A, slajdy 3–8

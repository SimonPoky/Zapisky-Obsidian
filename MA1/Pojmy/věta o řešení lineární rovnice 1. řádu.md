---
aliases: ["vzorec pro řešení lineární rovnice", "řešení ẋ = ax + b", "vzorec u(t) = e^(a(t−t₀))c + ∫ e^(a(t−s))b(s) ds"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 23
zdroj: "handout 12B, slajdy 6 a 10"
---

# věta o řešení lineární rovnice 1. řádu

> [!lidsky] Lidsky
> Řešení = vývoj počátečního stavu bez vnějšího vlivu plus součet všech minulých vlivů b(s), každý vyvinutý o dobu t − s. Existuje a je jediné.
>
> *Příklad:* ẋ = −2x + 4, x(0) = 0: u(t) = ∫₀ᵗ e^(−2(t−s))·4 ds = 2(1 − e^(−2t)).

**Formálně:** a, c ∈ ℝ, b spojitá na intervalu I s počátkem t₀ ⇒ problém ẋ = a·x + b(t), x(t₀) = c má na I jediné řešení třídy C¹: u(t) = e^(a(t−t₀))·c + ∫_{t₀}^t e^(a(t−s))·b(s) ds

**Definice:** [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant#^veta-reseni-ldr1|přednáška 23, 16. 12. 2026]] · handout 12B, slajdy 6 a 10

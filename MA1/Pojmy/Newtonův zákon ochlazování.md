---
aliases: ["Newton's Cooling Law", "zákon ochlazování", "Newtonova zákona ochlazování", "chladnutí kávy"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 22
zdroj: "handout 12A, slajdy 12–15"
---

# Newtonův zákon ochlazování

> [!lidsky] Lidsky
> Těleso chladne tím rychleji, čím větší je rozdíl jeho teploty a teploty okolí; teplota se exponenciálně blíží teplotě okolí. Konstanta k má rozměr 1/čas.
>
> *Příklad:* Káva 90 °C v místnosti 20 °C, k = 0,04 min⁻¹: T(t) = 70e^(−0,04t) + 20, na 58 °C vychladne za t = 25 ln(70/38) ≈ 15,3 min.

**Formálně:** Ṫ(t) = −k·(T(t) − T_env), T(0) = T₀, k > 0 ⇒ T(t) = (T₀ − T_env)·e^(−kt) + T_env, t ≥ 0; T(t) → T_env pro t → +∞

**Definice:** [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi#^def-newtonuv-zakon|přednáška 22, 10. 12. 2026]] · handout 12A, slajdy 13–14

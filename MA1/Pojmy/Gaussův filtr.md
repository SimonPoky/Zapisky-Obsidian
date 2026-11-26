---
aliases: ["Gauss filter", "gauss_σ", "Gaussova filtru"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 12"
---

# Gaussův filtr

> [!lidsky] Lidsky
> Zvon hustoty normálního rozdělení: váhy klesají se vzdáleností plynule a nikde nejsou nulové; σ určuje šířku, tedy sílu vyhlazení.
>
> *Příklad:* σ = 0,5: gauss(0) = 2/√(2π) ≈ 0,798, gauss(1) ≈ 0,798·e⁻² ≈ 0,108. Je kladný na celém ℝ, takže konvoluce s ním je opravdu nevlastní integrál.

**Formálně:** σ > 0: gauss_σ(x) = 1/(σ√(2π)) · e^{−x²/(2σ²)}

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-gauss-filtr|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 12

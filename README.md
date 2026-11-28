# Structural Playground

Interactive single-page web apps for teaching structural engineering : strength of materials, reinforced concrete and other courses of the civil engineering curriculum. Move a slider and the drawing and every number follow at once.

Each app is one self-contained HTML file : no installation, no server, no internet connection. Download the file and open it in Chrome (or any modern browser).

## Apps

Each app has its own chapter below, complete on its own : subject, inputs, outputs, method and assumptions.

| Subject | App | File | What it shows |
|---|---|---|---|
| Reinforced concrete | [Rectangular section under flexure](#rectangular-section-under-flexure) | [section-flexure.html](section-flexure.html) | Design and assessment of a rectangular section in bending with or without a small axial force, at the ultimate limit state. Cross-section, side view, strain profile, stress profile and internal forces on common levels, with compression reinforcement when ξ would exceed 0.45 |

More apps will follow in the same style, for reinforced concrete and for other subjects such as strength of materials.

## Rectangular section under flexure

**Subject :** reinforced concrete · **File :** [section-flexure.html](section-flexure.html) · **Code :** Eurocode 2 (EN 1992-1-1)

Two modes, chosen with the buttons above the controls : **Design** (M and N given, reinforcement required) and **Assessment** (reinforcement and N given, moment resistance M<sub>R</sub> required).

**Inputs**

- Width b (20 to 40 cm) and height h (40 to 100 cm), in steps of 5 cm
- Concrete class C12/15 to C50/60, with α<sub>cc</sub> = 0.85 or 1.00
- Steel B500C
- Design : moment M (any sign, up to ±1000 kNm) and axial force N (tension positive, up to ±500 kN)
- Assessment : tension bars (2 to 8, Ø12 to Ø25), compression bars (none or up to 8) and axial force N, for positive moment

**Outputs**

- Drawing in five columns that share the same levels : section, side view, strains ε, stresses σ, forces F
- Neutral axis depth x, lever arm z, ε<sub>s1</sub>, σ<sub>s1</sub> and, when needed, ε<sub>s2</sub>, σ<sub>s2</sub>
- Design : required reinforcement A<sub>s1</sub> and A<sub>s2</sub>, with ρ, ρ<sub>min</sub>, A<sub>s,max</sub>
- Assessment : moment resistance M<sub>R</sub>, with the steel stresses from the strain profile (the steel may not yield)
- Dimensionless quantities μ, μ<sub>lim</sub>, ξ, ζ, ω
- Checks (ξ ≤ 0.45, ξ ≤ 0.617, minimum and maximum reinforcement, bars in one layer) and an indicative choice of bars (Ø14 to Ø20)

**Method**

- Concrete classes up to C50/60
- Concrete fails first : ε<sub>c</sub> = -3.5 ‰ at the extreme compression fibre
- Equivalent rectangular stress block, λ = 0.8, η = 1.0 : F<sub>c</sub> = 0.8·x·b·f<sub>cd</sub> at 0.4·x, z = d - 0.4·x
- Moment about the tension reinforcement : M<sub>s1</sub> = |M| - N·y<sub>s1</sub>, μ = M<sub>s1</sub> / (b·d²·f<sub>cd</sub>)
- μ ≤ μ<sub>lim</sub> = 0.295 : ζ = 0.5 + √(0.25 - μ/2), A<sub>s1</sub> = (M<sub>s1</sub>/z + N) / f<sub>yd</sub>
- μ > μ<sub>lim</sub> : x is kept at 0.45·d and the remaining moment is taken by compression reinforcement A<sub>s2</sub> with lever arm d - d<sub>2</sub>
- Assessment : x from the equilibrium F<sub>c</sub> + F<sub>s2</sub> = F<sub>s1</sub> - N with σ<sub>s</sub> = E<sub>s</sub>·ε<sub>s</sub> ≤ f<sub>yd</sub>, then M<sub>R</sub> = F<sub>c</sub>·z + F<sub>s2</sub>·(d - d<sub>2</sub>) + N·y<sub>s1</sub>
- γ<sub>c</sub> = 1.5, γ<sub>s</sub> = 1.15, E<sub>s</sub> = 200 GPa, steel without hardening, c<sub>tot</sub> = d<sub>2</sub> = 5 cm

## Common conventions

- Design apps follow the Eurocodes. Each app states its code, assumptions and method in its own chapter
- Compression negative, tension positive. In profiles tension is drawn to the left and compression to the right
- Positive bending moment : tension at the bottom. Negative moment : the drawing is mirrored
- Section dimensions in cm, forces in kN, moments in kNm, stresses in MPa, strains in ‰
- English and Greek interface (EN / GR switch at the top right)
- Four colour themes, chosen with the round buttons at the top right : Brick, Slate, Dark and Blueprint

## Disclaimer

These apps are teaching aids. They are not design software and must not be used for the design or assessment of real structures.

## Authors

- Vassilis K. Papanikolaou, Associate Professor, Laboratory of Reinforced Concrete and Masonry Structures, School of Civil Engineering, Aristotle University of Thessaloniki
- Aristotelis E. Charalampakis, Assistant Professor, Department of Civil Engineering, University of West Attica

## License

[MIT](LICENSE)

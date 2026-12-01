# Structural Playground

![Structural Playground : interactive web apps for teaching structural engineering](images/social-preview.png)

Interactive single-page web apps for teaching structural engineering : strength of materials, reinforced concrete and other courses of the civil engineering curriculum. Move a slider and the drawing and every number follow at once.

**Start here : [the catalogue of all the apps](https://rclab-auth.github.io/structural-playground/structural-playground.html)** ([structural-playground.html](structural-playground.html)), with the authors, the version and a card for every app, each opening in a new tab.

Each app is one self-contained HTML file : no installation, no server. Run it in the browser from GitHub Pages (the **Run in the browser** links below), or download the file and open it offline in Chrome or any modern browser.

## Apps

Each app has its own chapter below, complete on its own : subject, inputs, outputs, method and assumptions.

<table>
<thead>
<tr><th>Subject</th><th>App</th><th>Open in browser</th><th>File</th><th>What it shows</th></tr>
</thead>
<tbody>
<tr><td rowspan="3" valign="middle" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/subject-reinforced-concrete-dark.svg"><img src="images/subject-reinforced-concrete-light.svg" alt="Reinforced concrete"></picture></td><td><a href="#rectangular-section-under-flexure-">Rectangular section under flexure</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/section-rect-flexure.html"><img src="images/open-in-browser.svg" width="40" alt="Open section-rect-flexure.html in the browser"></a></td><td><a href="section-rect-flexure.html">section-rect-flexure.html</a></td><td>Design and assessment of a rectangular section in bending with or without a small axial force, at the ultimate limit state. Cross-section, side view, strain profile, stress profile and internal forces on common levels, with compression reinforcement when ξ would exceed 0.45</td></tr>
<tr><td><a href="#t-beam-section-under-flexure-">T-beam section under flexure</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/section-tee-flexure.html"><img src="images/open-in-browser.svg" width="40" alt="Open section-tee-flexure.html in the browser"></a></td><td><a href="section-tee-flexure.html">section-tee-flexure.html</a></td><td>Design and assessment of a T-beam section in bending with or without axial force, at the ultimate limit state. Compressed zone in the flange only or also in the web, flange and web forces, the flange in tension under negative moment, with compression reinforcement when ξ would exceed 0.45</td></tr>
<tr><td><a href="#rectangular-slabs-after-czerny-">Rectangular slabs after Czerny</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/plates-czerny.html"><img src="images/open-in-browser.svg" width="40" alt="Open plates-czerny.html in the browser"></a></td><td><a href="plates-czerny.html">plates-czerny.html</a></td><td>Bending moments, shear forces and deflections of a rectangular slab under a uniform load, with any of its four sides fixed, against the Czerny tables. Four upright slabs with the diagrams along two sections that move, the support forces and the reinforcement with bent-up and extra top bars</td></tr>
<tr><td rowspan="13" valign="middle" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/subject-strength-of-materials-dark.svg"><img src="images/subject-strength-of-materials-light.svg" alt="Strength of materials"></picture></td><td><a href="#simple-bending-">Simple bending</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/simple-bending.html"><img src="images/open-in-browser.svg" width="40" alt="Open simple-bending.html in the browser"></a></td><td><a href="simple-bending.html">simple-bending.html</a></td><td>Normal stresses of a beam in bending. Beam with an overhang or cantilever, bending moment and shear diagrams, the section at any position with its stress profile, allowable tensile and compressive stresses, allowable moments and radius of curvature</td></tr>
<tr><td><a href="#beam-deflection-">Beam deflection</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/beam-deflection.html"><img src="images/open-in-browser.svg" width="40" alt="Open beam-deflection.html in the browser"></a></td><td><a href="beam-deflection.html">beam-deflection.html</a></td><td>Elastic curve of a beam with segments of different stiffness, under point loads, couples and linearly varying loads, for six kinds of supports (also statically indeterminate). Exact solution, diagrams of M*, θ and y, and the formulas with generalized functions</td></tr>
<tr><td><a href="#eccentric-axial-loading-">Eccentric axial loading</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/eccentric-loading.html"><img src="images/open-in-browser.svg" width="40" alt="Open eccentric-loading.html in the browser"></a></td><td><a href="eccentric-loading.html">eccentric-loading.html</a></td><td>Normal stresses of any section under an eccentric axial force. Neutral axis, core (kern) with its vertices and antipolar lines, rotatable 3D stress solid and stress diagram. Also a material without tensile strength, with its inactive zone</td></tr>
<tr><td><a href="#oblique-bending-">Oblique bending</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/oblique-bending.html"><img src="images/open-in-browser.svg" width="40" alt="Open oblique-bending.html in the browser"></a></td><td><a href="oblique-bending.html">oblique-bending.html</a></td><td>Normal stresses of any section under a bending moment at any angle. Loading plane, principal axes, neutral axis between the moment vector and the weaker principal axis, rotatable 3D stress solid and stress diagram</td></tr>
<tr><td><a href="#column-buckling-">Column buckling</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/column-buckling.html"><img src="images/open-in-browser.svg" width="40" alt="Open column-buckling.html in the browser"></a></td><td><a href="column-buckling.html">column-buckling.html</a></td><td>Critical load of a column for four kinds of supports, the steels S235 to S460 and the materials of the classical Tetmajer table, after Euler and Tetmajer. Buckled shape with its points of contraflexure, critical stress against slenderness, critical load against length, and the temperature rise that makes a restrained column buckle</td></tr>
<tr><td><a href="#torsion-">Torsion</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/torsion.html"><img src="images/open-in-browser.svg" width="40" alt="Open torsion.html in the browser"></a></td><td><a href="torsion.html">torsion.html</a></td><td>Shaft of up to four circular segments, solid or hollow, fixed at one or both ends, under torques at the nodes. Generators drawn as helices with a fixed magnification, diagrams of torque, angle of twist and largest shear stress, and the section at any position with its shear stresses</td></tr>
<tr><td><a href="#shear-stress-">Shear stress</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/shear-stress.html"><img src="images/open-in-browser.svg" width="40" alt="Open shear-stress.html in the browser"></a></td><td><a href="shear-stress.html">shear-stress.html</a></td><td>Shear stresses of any section under shear forces V<sub>y</sub>, V<sub>z</sub> (Jourawski). The section coloured by the shear stress, a cut that moves across it, and the distributions τ<sub>xy</sub> and τ<sub>xz</sub></td></tr>
<tr><td><a href="#method-of-sections-">Method of sections</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/method-of-sections.html"><img src="images/open-in-browser.svg" width="40" alt="Open method-of-sections.html in the browser"></a></td><td><a href="method-of-sections.html">method-of-sections.html</a></td><td>Internal forces of a plane bar by the method of sections. Straight beam or circular arch, simply supported with an inclined roller or cantilever, point forces at any angle, point moments and a uniform load; the section t–t moves along the bar, the two parts are shown apart with equal and opposite internal forces and the right part reduced to the section, with the diagrams N, V, M</td></tr>
<tr><td><a href="#axially-loaded-bars-">Axially loaded bars</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/axially-loaded-bars.html"><img src="images/open-in-browser.svg" width="40" alt="Open axially-loaded-bars.html in the browser"></a></td><td><a href="axially-loaded-bars.html">axially-loaded-bars.html</a></td><td>Normal stresses and deformations of bars under axial load. A stepped or tapered bar, horizontal or hanging under its own weight, with the diagrams N(x), σ(x), u(x); the node of two bars, with small displacements against the exact geometry; bars in parallel or in series and their equivalent bar</td></tr>
<tr><td><a href="#centroids-and-moments-of-inertia-">Centroids and moments of inertia</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/section-properties.html"><img src="images/open-in-browser.svg" width="40" alt="Open section-properties.html in the browser"></a></td><td><a href="section-properties.html">section-properties.html</a></td><td>Centroid and moments of inertia of a composite section. Up to ten parts (rectangles, triangles, trapezoids, circles, semicircles, quarter circles, parabolic spandrels), solid or holes, moved by dragging; the tables of the centroid and of Steiner, the principal axes, turned axes and the ellipse of inertia</td></tr>
<tr><td><a href="#mohr-circle-">Mohr circle</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/mohr-circle.html"><img src="images/open-in-browser.svg" width="40" alt="Open mohr-circle.html in the browser"></a></td><td><a href="mohr-circle.html">mohr-circle.html</a></td><td>Transformation of plane stress and plane strain with the Mohr circle. Stresses, strains or a rosette of strain gauges; the principal values and axes, the element in the rotated system, and the stresses as functions of the angle θ</td></tr>
<tr><td><a href="#failure-criteria-">Failure criteria</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/failure-criteria.html"><img src="images/open-in-browser.svg" width="40" alt="Open failure-criteria.html in the browser"></a></td><td><a href="failure-criteria.html">failure-criteria.html</a></td><td>The failure criteria of Rankine, Tresca and von Mises. The envelopes in the plane σ<sub>1</sub>–σ<sub>2</sub> and the failure surfaces in 3D, the Mohr circles with the limit of Tresca, the safety factors and the stresses at failure under proportional loading</td></tr>
<tr><td><a href="#rectangular-plates-">Rectangular plates</a></td><td align="center"><a href="https://rclab-auth.github.io/structural-playground/rectangular-plates.html"><img src="images/open-in-browser.svg" width="40" alt="Open rectangular-plates.html in the browser"></a></td><td><a href="rectangular-plates.html">rectangular-plates.html</a></td><td>Bending of thin rectangular plates by finite elements and by Navier's series. Isotropic, stiffened (symmetric, on one side or in two directions), reinforced concrete or orthotropic plates, any support on each edge and columns at the corners, four kinds of load; the deflected plate in 3D coloured by w or a moment, sections, and the largest load by Tresca, von Mises and the deflection limit.</td></tr>
</tbody>
</table>

More apps will follow in the same style.

## Rectangular section under flexure <a href="https://rclab-auth.github.io/structural-playground/section-rect-flexure.html"><img src="images/thumb-section-rect-flexure.png" width="380" align="right" alt=""></a>

**Subject :** reinforced concrete · **File :** [section-rect-flexure.html](section-rect-flexure.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/section-rect-flexure.html) · **Code :** Eurocode 2 (EN 1992-1-1)

Two modes, chosen with the buttons above the controls : **Design** (M and N given, reinforcement required) and **Assessment** (reinforcement and N given, moment resistance M<sub>R</sub> required).

**Inputs**

- Width b (20 to 40 cm) and height h (40 to 100 cm), in steps of 5 cm
- Concrete class C12/15 to C50/60, with α<sub>cc</sub> = 0.85 or 1.00
- Steel B500C
- Design : moment M, of either sign; the slider reaches the moment that, without compression reinforcement and with N = 0, would put the neutral axis at the tension reinforcement (x = d, ±0.48·b·d²·f<sub>cd</sub>, rounded to 100 kNm), so it follows the section and the concrete, and axial force N from -1000 kN (compression) to +200 kN (tension)
- Assessment : tension bars (2 to 8, Ø12 to Ø25), compression bars (none or up to 8) and axial force N (-1000 to +200 kN), for positive moment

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

## T-beam section under flexure <a href="https://rclab-auth.github.io/structural-playground/section-tee-flexure.html"><img src="images/thumb-section-tee-flexure.png" width="380" align="right" alt=""></a>

**Subject :** reinforced concrete · **File :** [section-tee-flexure.html](section-tee-flexure.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/section-tee-flexure.html) · **Code :** Eurocode 2 (EN 1992-1-1)

Two modes, chosen with the buttons above the controls : **Design** (M and N given, reinforcement required) and **Assessment** (reinforcement and N given, moment resistance M<sub>R</sub> required).

**Inputs**

- Effective width b<sub>eff</sub> (50 to 250 cm, steps of 5 cm), flange thickness h<sub>f</sub> (10 to 30 cm, steps of 1 cm), web width b<sub>w</sub> (20 to 40 cm) and height h (40 to 100 cm), in steps of 5 cm; b<sub>eff</sub> ≥ b<sub>w</sub> and h<sub>f</sub> ≤ h - 15 cm are kept by moving the other slider
- Concrete class C12/15 to C50/60, with α<sub>cc</sub> = 0.85 or 1.00
- Steel B500C
- Design : moment M, of either sign; the slider reaches the moment that, without compression reinforcement and with N = 0, would put the neutral axis at the tension reinforcement (x = d, on the T for positive and on the web b<sub>w</sub> for negative moment, rounded to 100 kNm), so it follows the section and the concrete, and axial force N from -1000 kN (compression) to +200 kN (tension)
- Assessment : tension bars (2 to 8, Ø12 to Ø25), compression bars (none or up to 8) and axial force N (-1000 to +200 kN), for positive moment

**Outputs**

- Drawing in five columns that share the same levels : the T section with its compressed zone (flange only or flange and web), side view with the flange, strains ε, stresses σ, forces F (flange and web forces and their resultant when the web is compressed)
- Case : 0.8x ≤ h<sub>f</sub> (rectangle b<sub>eff</sub>·h), 0.8x > h<sub>f</sub> (flange and web compressed) or M < 0 (rectangle b<sub>w</sub>·h, flange in tension)
- Centroid y<sub>cg</sub> of the T, y<sub>s1</sub>, M<sub>f</sub> and, when the web is compressed, M<sub>w</sub>, μ<sub>w</sub>, s<sub>w</sub>, F<sub>f</sub>, F<sub>w</sub>
- Neutral axis depth x, lever arm z, ε<sub>s1</sub>, σ<sub>s1</sub> and, when needed, ε<sub>s2</sub>, σ<sub>s2</sub>
- Design : required reinforcement A<sub>s1</sub> and A<sub>s2</sub>, with ρ and ρ<sub>min</sub> on b<sub>w</sub> and A<sub>s,max</sub> on the gross area of the T
- Assessment : moment resistance M<sub>R</sub>, with the steel stresses from the strain profile (the steel may not yield)
- Dimensionless quantities μ, μ<sub>lim</sub>, ξ, ζ, ω
- Checks (case, ξ ≤ 0.45, ξ ≤ 0.617, minimum and maximum reinforcement, bars in one layer in b<sub>w</sub>) and an indicative choice of bars (Ø14 to Ø20)

**Method**

- b<sub>eff</sub> is given, not computed from the plan
- Concrete fails first : ε<sub>c</sub> = -3.5 ‰ at the extreme compression fibre; equivalent rectangular stress block, λ = 0.8, η = 1.0
- M > 0 : N acts at the centroid of the T, y<sub>s1</sub> = y<sub>cg</sub> - c<sub>tot</sub>, M<sub>s1</sub> = M - N·y<sub>s1</sub>; M < 0 : rectangle b<sub>w</sub>·h, y<sub>s1</sub> = h/2 - c<sub>tot</sub>
- M<sub>f</sub> = b<sub>eff</sub>·h<sub>f</sub>·f<sub>cd</sub>·(d - h<sub>f</sub>/2). M<sub>s1</sub> ≤ M<sub>f</sub> : rectangle b<sub>eff</sub>·h, μ = M<sub>s1</sub> / (b<sub>eff</sub>·d²·f<sub>cd</sub>), ζ = 0.5 + √(0.25 - μ/2), A<sub>s1</sub> = (M<sub>s1</sub>/z + N) / f<sub>yd</sub>
- M<sub>s1</sub> > M<sub>f</sub> : the whole flange carries F<sub>f</sub> = f<sub>cd</sub>·b<sub>eff</sub>·h<sub>f</sub> at d - h<sub>f</sub>/2, the web below it M<sub>w</sub> = M<sub>s1</sub> - M<sub>f</sub> = f<sub>cd</sub>·b<sub>w</sub>·s<sub>w</sub>·(d - h<sub>f</sub> - s<sub>w</sub>/2), x = (h<sub>f</sub> + s<sub>w</sub>)/0.8, A<sub>s1</sub> = (F<sub>f</sub> + F<sub>w</sub> + N) / f<sub>yd</sub>
- x > 0.45·d : x is kept at 0.45·d, M<sub>lim</sub> = 0.295·f<sub>cd</sub>·b<sub>w</sub>·d² + f<sub>cd</sub>·(b<sub>eff</sub> - b<sub>w</sub>)·h<sub>f</sub>·(d - h<sub>f</sub>/2) (b<sub>eff</sub> alone when the block stays in the flange), the remaining moment is taken by A<sub>s2</sub> with lever arm d - d<sub>2</sub>
- Assessment : x from the equilibrium F<sub>c</sub> + F<sub>s2</sub> = F<sub>s1</sub> - N with the block 0.8·x on the T (b<sub>eff</sub> down to h<sub>f</sub>, then b<sub>w</sub>) and σ<sub>s</sub> = E<sub>s</sub>·ε<sub>s</sub> ≤ f<sub>yd</sub>, then M<sub>R</sub> = F<sub>c</sub>·z + F<sub>s2</sub>·(d - d<sub>2</sub>) + N·y<sub>s1</sub>
- Checked against the TK5200 handout 03, the slides 11 (examples 2.1 to 2.6), the general applications 2 to 5 and the T-beam examples of the whiteboards
- γ<sub>c</sub> = 1.5, γ<sub>s</sub> = 1.15, E<sub>s</sub> = 200 GPa, steel without hardening, c<sub>tot</sub> = d<sub>2</sub> = 5 cm

## Rectangular slabs after Czerny <a href="https://rclab-auth.github.io/structural-playground/plates-czerny.html"><img src="images/thumb-plates-czerny.png" width="380" align="right" alt=""></a>

**Subject :** reinforced concrete · **File :** [plates-czerny.html](plates-czerny.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/plates-czerny.html) · **Code :** Eurocode 2 (EN 1992-1-1)

A single rectangular slab under a uniform load, each side simply supported or fixed. The fixed sides give one of the nine Czerny types; the long side l<sub>y</sub> is always upright.

**Inputs**

- Short side l<sub>x</sub> (2.0 to 8.0 m) and long side l<sub>y</sub> (l<sub>x</sub> to 2·l<sub>x</sub>, the range of the tables), in steps of 0.1 m, and thickness h (10 to 30 cm, steps of 1 cm)
- Each side (left, right, bottom, top) simply supported, fixed, unilateral (a support that only pushes, so that the slab may lift off it) or free; the Czerny type follows from the fixed sides. With a free or unilateral side the table columns stay blank and there is no reinforcement design
- Concrete class C12/15 to C50/60, with α<sub>cc</sub> = 0.85 or 1.00, steel B500C
- Self weight g<sub>0</sub> = 25·h, additional dead load g (0 to 10 kN/m²) and imposed load q (0 to 20 kN/m²), p = 1.35·(g<sub>0</sub> + g) + 1.5·q
- Two sections, one along x and one along y, moved by a click or a drag on a slab

**Outputs**

- Four upright slabs side by side : bending moments, shear forces, deflections and reinforcement
- Moments m<sub>x</sub> and m<sub>y</sub> along the two sections, and the support moments along the fixed sides, drawn outside the slab
- Shear forces v<sub>x</sub> and v<sub>y</sub> along the two sections, the shear forces v along every side, and the corner forces R where two simply supported sides meet. v is the shear force per metre, q in the Czerny tables
- Deflections w along the two sections and along every free side (outwards) and unilateral side (an uplift outwards, as in the paper), meeting at the deflection of the corner itself; a spinner shows while the finite elements run
- Reinforcement drawn as in a slab drawing : one bar of each kind through the middle, straight and bent up, and the extra top bars over the fixed sides
- The values at the crossing of the two sections : m<sub>x</sub>, m<sub>y</sub>, m<sub>xy</sub>, v<sub>x</sub>, v<sub>y</sub>, w
- The Czerny type, with the table values next to the exact solution and their difference : the moments of the light tables for every type, and for type 1 also the twisting moment, the corner force, the shear forces and the deflection of the full table
- Reinforcement per metre for both spans and every fixed side : m<sub>Ed</sub>, d, μ, ω, A<sub>s,min</sub>, A<sub>s,req</sub>, A<sub>s,prov</sub> and the bars, with the length of the extra top bars, and the checks μ ≤ μ<sub>lim</sub>, bars found and span to depth ratio

**Method**

- Kirchhoff plate with ν = 0, as in the Czerny tables : D·∇⁴w = p, D = E<sub>cm</sub>·h³/12, m<sub>x</sub> = -D·w<sub>,xx</sub>, m<sub>y</sub> = -D·w<sub>,yy</sub>, m<sub>xy</sub> = -D·w<sub>,xy</sub>, v<sub>x</sub> = ∂m<sub>x</sub>/∂x + ∂m<sub>xy</sub>/∂y, corner force R = 2·|m<sub>xy</sub>|
- Finite differences on two grids, 20 and 40 intervals along l<sub>x</sub>, combined by Richardson extrapolation. The mirrored points outside the slab are odd at a simple support and even at a fixed side
- With a free or unilateral side : finite elements of Bogner, Fox and Schmit (16 degrees of freedom, as in Rectangular plates), 20 along l<sub>x</sub>. A unilateral side holds only where it pushes : an active set lets go of the nodes that pull and holds again those that would sink, until nothing changes, as in Papanikolaou and Doudoumis, Computers and Structures 79 (2001) 2559-2578. The response is linear in p, so the contact depends only on l<sub>y</sub>/l<sub>x</sub> and the sides. Shear forces are zero where the slab lifts off; a unilateral side is drawn as a support where the slab rests on it and dotted where it lifts off, a free side with a thin grey line. A slab that is not held enough (a mechanism) is reported
- The finite elements agree with the finite differences within 0.5 % on simply supported and fixed slabs, and with the tables of the paper above within about 1 % (for example type 1, all four sides unilateral, at 1.5 : m<sub>xm</sub> = p·l<sub>x</sub>²/12.07 against 12.10, f<sub>m</sub> 0.1057 against 0.1060)
- Table values by linear interpolation in l<sub>y</sub>/l<sub>x</sub>. m<sub>xm</sub> and m<sub>ym</sub> are taken at the middle of the slab, m<sub>ymax</sub> is the largest m<sub>y</sub> on the line x = l<sub>x</sub>/2 (extra rows, not in the tables, with the table columns blank : m<sub>xmax</sub>, the largest m<sub>x</sub> over the whole slab, where it exceeds m<sub>xm</sub>; in y the value the table leaves out, m<sub>ym</sub> at the middle next to m<sub>ymax</sub>, or the largest m<sub>y</sub> over the slab next to m<sub>ym</sub>), m<sub>xerm</sub> and m<sub>yerm</sub> are the support moments at the middle of the side, m<sub>xermin</sub> and m<sub>yermin</sub> the largest along it
- Checked against the nine light tables (moments mostly within 1 %), the full table of type 1 (within 0.7 %), the figure of type 2β at l<sub>y</sub>/l<sub>x</sub> = 1.5 (Beton-Kalender) and the Czerny exercise of TK6200 (6.0 × 4.0 m, h = 15 cm). The light tables differ more in a few places : m<sub>ymax</sub> of types 4 and 6 and m<sub>ym</sub> of type 5β by 2 to 4 %, and m<sub>ymax</sub> of type 5α at large ratios (p·l<sub>x</sub>²/97 against p·l<sub>x</sub>²/77.6 at 2.0, where the exact value tends to that of type 3α)
- Design per metre : the span moment is the largest over the slab, not the table value at the middle. The larger span moment goes in the bottom layer with d = h - 3 cm, the other one bar diameter higher; supports with d = h - 3 cm and 0.9 of the support moment, the moment at the face
- Rectangular stress block, λ = 0.8, η = 1.0, μ<sub>lim</sub> = 0.295 (ξ = 0.45), A<sub>s,min</sub> = max(0.26·f<sub>ctm</sub>/f<sub>yk</sub>, 0.0013)·d in both directions, spacing up to min(2h, 250 mm)
- Bars Ø8, Ø10 or Ø12 at 100 to 400 mm. Half of the span bars are bent up at 0.2·l to the supports; over a fixed side the bent bars count as top reinforcement and extra top bars cover the rest, so that the top bars together keep A<sub>s,min</sub> and the spacing s<sub>max</sub>
- The extra top bars run past the point where the bent bars alone carry the moment by d (the shift of the moment curve) and the anchorage length l<sub>bd</sub> = Ø/4·f<sub>yd</sub>/f<sub>bd</sub>, f<sub>bd</sub> = 2.25·η<sub>1</sub>·f<sub>ctd</sub> (η<sub>1</sub> = 0.7 for h > 25 cm), at least 0.25·l, in steps of 5 cm
- Span to depth ratio of the short span after EC2 7.4.2, as in the course : l<sub>x</sub>/d ≤ K·c, c = 11 + 1.5·√f<sub>ck</sub>·ρ<sub>0</sub>/ρ + 3.2·√f<sub>ck</sub>·(ρ<sub>0</sub>/ρ - 1)<sup>1.5</sup> for ρ ≤ ρ<sub>0</sub> = √f<sub>ck</sub>·10<sup>-3</sup>, ρ from the steel the span moment needs, K = 1.0, 1.3 or 1.5 for none, one or both long sides fixed, times 7/l<sub>x</sub> beyond 7 m
- γ<sub>c</sub> = 1.5, γ<sub>s</sub> = 1.15, E<sub>cm</sub> = 22·(f<sub>cm</sub>/10)<sup>0.3</sup> GPa

## Simple bending <a href="https://rclab-auth.github.io/structural-playground/simple-bending.html"><img src="images/thumb-simple-bending.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [simple-bending.html](simple-bending.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/simple-bending.html)

**Inputs**

- Supports : pin and roller anywhere along the beam (so also a beam with an overhang), or a cantilever fixed at the left or at the right
- Length ℓ (0.5 to 20 m) and up to four loads : point forces P (up to ±1000 kN), couples M (up to ±1000 kNm) and distributed loads that vary linearly from q<sub>1</sub> to q<sub>2</sub> (up to ±300 kN/m)
- Section : rectangle, I, T, channel (U), box, circle or ring, with its dimensions in cm, and a turn by 180° about the beam axis
- Modulus of elasticity E (1 to 250 GPa), allowable tensile and compressive stress (1 to 600 MPa)
- The position x of the section shown, by dragging along the beam, and a fibre y of the section, also by pointing at the drawing of the stresses

**Outputs**

- Beam with its loads and reactions, diagrams of the bending moment M* and the shear force V, both positive downwards (positive upwards in American English), with the largest positive and negative moments and the values at the position x on the diagrams themselves
- Section at x coloured by the normal stress, neutral axis through the centroid, stress profile, and the stress at the fibre under the pointer or the chosen one
- Section properties (A, I<sub>z</sub>, extreme fibres, section moduli), largest tensile and compressive stresses along the beam, allowable moments for both signs, utilization, radius of curvature R = EI/M*

**Method**

- Reactions from equilibrium, M*(x) exactly as piecewise polynomials, extremes where V = 0
- σ = M*·y/I<sub>z</sub>, with y downwards from the centroid and M* positive when the bottom fibre is in tension
- Sections with principal axes y, z only (the angle and Z sections bend obliquely : see the oblique bending app)

## Beam deflection <a href="https://rclab-auth.github.io/structural-playground/beam-deflection.html"><img src="images/thumb-beam-deflection.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [beam-deflection.html](beam-deflection.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/beam-deflection.html)

**Inputs**

- Supports : simply supported, cantilever fixed at the left or at the right, fixed and roller, pin and fixed, fixed at both ends
- Up to three segments with their lengths (0.2 to 12 m) and stiffness k·EI (k = 0.25 to 5, e.g. 2EI)
- Up to four loads : point forces P (up to ±500 kN), couples M (up to ±500 kNm) and distributed loads that vary linearly from q<sub>1</sub> to q<sub>2</sub> (up to ±200 kN/m)
- Modulus of elasticity E (1 to 250 GPa) and second moment of area I (10 to 200 000 cm⁴), whose product EI is shown next to them

**Outputs**

- Beam with its loads, reactions and the elastic curve drawn magnified, with the largest deflection
- Diagrams of M*, θ in rad and y in mm, all positive downwards as the y axis (M* positive upwards in American English), with their values at the position x on the diagrams themselves
- Reactions, largest deflection and its position, largest moment, the readings at any position x
- M*(x), EI·θ(x) and EI·y(x) from the double integration, as functions of two, three or more branches, one per interval; M*(x) and EI·y(x) also with generalized functions (Macaulay); the end conditions. x in m, M* in kNm, EI·θ in kNm², EI·y in kNm³

**Method**

- EI·y″ = -M*, integrated exactly as polynomials on every interval between load points and changes of stiffness
- The unknowns EI·y(0), EI·θ(0) and the reactions at the left end follow from the four end conditions, so statically indeterminate beams need no extra step
- Euler-Bernoulli, small deformations, linear elastic material, unyielding supports

## Eccentric axial loading <a href="https://rclab-auth.github.io/structural-playground/eccentric-loading.html"><img src="images/thumb-eccentric-loading.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [eccentric-loading.html](eccentric-loading.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/eccentric-loading.html)

**Inputs**

- Section : rectangle, I, T, channel (U), angle (L), Z, box, circle or ring, with its dimensions (up to 150 cm)
- Axial force N (tension positive, up to ±2000 kN) and its eccentricities y<sub>N</sub>, z<sub>N</sub>, typed or by clicking and dragging the point N on the section
- Material : elastic, or without tensile strength (plain concrete, masonry, soil)

**Outputs**

- Section with stress colours and contours, neutral axis with its intercepts, core (kern) with its vertices and their antipolar lines, convex envelope and principal axes
- Rotatable 3D stress solid and stress diagram normal to the neutral axis
- Section properties (A, centroid, I<sub>y</sub>, I<sub>z</sub>, I<sub>yz</sub>, radii of gyration, principal axes), moments M<sub>z</sub>* = N·y<sub>N</sub> and M<sub>y</sub> = N·z<sub>N</sub>, extreme stresses and their points, position of N relative to the core
- Without tensile strength : inactive zone, its boundary line δδ, compressed area and the stresses of the compressed zone, compared with the elastic solution
- Tour of the core : N runs along the boundary of the core and the neutral axis rolls around the section

**Method**

- σ = N/A + [(M<sub>z</sub>*·I<sub>y</sub> - M<sub>y</sub>·I<sub>yz</sub>)·y + (M<sub>y</sub>·I<sub>z</sub> - M<sub>z</sub>*·I<sub>yz</sub>)·z] / (I<sub>y</sub>·I<sub>z</sub> - I<sub>yz</sub>²), so y and z need not be principal axes
- Exact areas and second moments of polygons and circles
- Core : the antipoles of the edges of the convex envelope of the section
- Without tensile strength : the linear stress field of the compressed zone alone, found iteratively from its equilibrium (∫σ dA = N, ∫σ·y dA = N·y<sub>N</sub>, ∫σ·z dA = N·z<sub>N</sub>)
- Linear elastic material, plane sections, small deformations. Axes : x along the beam towards the viewer, y downwards, z to the right, origin at the centroid C

## Oblique bending <a href="https://rclab-auth.github.io/structural-playground/oblique-bending.html"><img src="images/thumb-oblique-bending.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [oblique-bending.html](oblique-bending.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/oblique-bending.html)

**Inputs**

- Section : rectangle, I, T, channel (U), angle (L), Z, box, circle or ring, with its dimensions (up to 150 cm)
- Bending moment M (up to ±300 kNm) and the angle θ (-180° to 180°) of its vector with the z axis, positive towards y. θ is also the angle of the trace of the loading plane with y. The moment vector also turns by clicking or dragging on the section
- Buttons : moment vector on a principal axis, and a full turn of θ

**Outputs**

- Section with stress colours and contours, moment vector with its components, trace of the loading plane, principal axes with the weaker one marked, neutral axis with its angle β, and the sector between the moment vector and the weaker principal axis, where the neutral axis always lies
- Rotatable 3D stress solid with the translucent loading plane, and stress diagram normal to the neutral axis
- Section properties with θ<sub>p</sub>, I<sub>y′</sub>, I<sub>z′</sub>; moment components M<sub>y</sub>, M<sub>z</sub>, M<sub>z</sub>* and, for non-principal axes, M<sub>y′</sub>, M<sub>z′</sub>*; extreme stresses and their points; angles β, β - θ and β′
- The stress formula in general form (Swain), in the principal axes and with numbers

**Method**

- M<sub>z</sub> = M·cosθ, M<sub>y</sub> = M·sinθ, M<sub>z</sub>* = -M<sub>z</sub>, and the general formula above with N = 0
- Principal axes : tan 2θ<sub>p</sub> = -2I<sub>yz</sub>/(I<sub>y</sub> - I<sub>z</sub>), |θ<sub>p</sub>| ≤ 45°, counter-clockwise
- Neutral axis through the centroid, tan β′ = (I<sub>z′</sub>/I<sub>y′</sub>)·tan θ′ in the principal axes : it lies between the moment vector and the principal axis with the smaller second moment of area
- Linear elastic material, plane sections, small deformations. Axes as in the eccentric loading app

## Column buckling <a href="https://rclab-auth.github.io/structural-playground/column-buckling.html"><img src="images/thumb-column-buckling.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [column-buckling.html](column-buckling.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/column-buckling.html)

**Inputs**

- Supports : pinned at both ends (β = 1), cantilever (β = 2), fixed and pinned (β = 0.7), fixed at both ends (β = 0.5), and the length ℓ (0.2 to 20 m)
- Section : rectangle, I, T, channel (U), angle (L), Z, box, circle or ring, with its dimensions
- Material : the structural steels S235, S275, S355, S420 and S460 of EN 10025, and the classical Tetmajer table (three old steels, nickel steel, wrought iron, cast iron, aluminium alloys and three kinds of timber)
- Compressive load P (0 to 5000 kN), safety factor k (1 to 10) and coefficient of thermal expansion α (0 to 50 ×10⁻⁶/°C)

**Outputs**

- Column with its supports, buckled shape, points of contraflexure and buckling length ℓ<sub>a</sub>, and the section with the axis it buckles about
- Critical stress against slenderness, with the ranges of short, intermediate and slender columns, and the point of the column
- Critical load against length, with the longest column that carries k·P
- Section properties, β, ℓ<sub>a</sub>, λ, the constants of the material, σ<sub>cr</sub>, P<sub>cr</sub>, P<sub>cr</sub>/k and the temperature rise ΔT<sub>cr</sub> that makes a restrained column buckle

**Method**

- Buckling about the principal axis with the smallest second moment of area, λ = ℓ<sub>a</sub>/i<sub>min</sub>
- Euler σ<sub>cr</sub> = π²E/λ² for λ ≥ λ<sub>A</sub>, Tetmajer σ<sub>cr</sub> = a - bλ (+ cλ² for cast iron) for λ<sub>Δ</sub> ≤ λ < λ<sub>A</sub>, σ<sub>Δ</sub> below λ<sub>Δ</sub>; E of each material from the continuity of the two at λ<sub>A</sub>
- The steels S235 to S460 are not in the classical tables : their line follows the rule of the steels of the table, σ = f<sub>y</sub> at λ<sub>Δ</sub> = 60 and continuity with Euler at λ<sub>A</sub> = 100, with E = 210 GPa
- Straight column, centric load, the same supports in both planes

## Torsion <a href="https://rclab-auth.github.io/structural-playground/torsion.html"><img src="images/thumb-torsion.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [torsion.html](torsion.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/torsion.html)

**Inputs**

- Supports : fixed at the left, at the right or at both ends
- Up to four segments, each with its length ℓ (0.1 to 10 m), diameter D (1 to 60 cm) and inner diameter d (d = 0 : solid)
- Torques at the free nodes (up to ±50 kNm), positive when the vector points towards positive x, and the shear modulus G (1 to 200 GPa)
- The position x of the section shown, by dragging along the shaft

**Outputs**

- Shaft with its torque vectors, reactions and the twist : twelve generators that become helices, with a magnification that stays fixed while the torques change (×1 is the real twist), so the helices steepen as the torques grow
- Diagrams of the torque M<sub>t</sub>, the angle of twist φ and the largest shear stress τ<sub>max</sub>
- Section at x with the shear stresses along a diameter and at the rim, the sense of the torque, and a radius turned by the (magnified) angle of twist
- Reactions, angles of twist at the nodes, a table of the segments (I<sub>p</sub>, GI<sub>p</sub>, M<sub>t</sub>, θ, Δφ, τ<sub>max</sub>), the thin-walled tube approximation, and the compatibility condition with numbers

**Method**

- τ = M<sub>t</sub>·r/I<sub>p</sub>, φ = M<sub>t</sub>·ℓ/(G·I<sub>p</sub>), I<sub>p</sub> = π(R⁴ - r⁴)/2
- Fixed at both ends : one redundant reaction, from the condition that the angle of twist adds up to zero from one end to the other
- Circular sections that stay plane and rotate as rigid discs, Hooke's law τ = Gγ, no stress concentrations at changes of section

## Shear stress <a href="https://rclab-auth.github.io/structural-playground/shear-stress.html"><img src="images/thumb-shear-stress.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [shear-stress.html](shear-stress.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/shear-stress.html)

**Inputs**

- Section : rectangle, I, T, channel (U), angle (L), Z, box, circle, ring, or a trough (⊔)
- Shear forces V<sub>y</sub> and V<sub>z</sub> (up to ±1000 kN each)
- A horizontal and a vertical cut, both shown and moved together by clicking or dragging on the section; the chosen one (horizontal or vertical) also by its slider

**Outputs**

- Section coloured by the shear stress, with arrows, the part cut off and the force V. In the sections made of walls the arrows, the colours and the read-out at the pointer show only the component along each wall (τ<sub>xz</sub> in the flanges, τ<sub>xy</sub> in the webs); the other one is ignored
- Distributions of τ<sub>xy</sub> along the height, beside the section, and τ<sub>xz</sub> along the width, below it, each at the scale of the section, so that each cut runs on into its diagram, where its stresses are written; the flange stresses extended to the axis of the web
- At the chosen cut : width b, area A<sup>u</sup> and first moment S<sup>u</sup> of the part cut off (hatched), and the stress, on both sides when the cut meets a change of width

**Method**

- Jourawski : τ·b = (V<sub>y</sub>·I<sub>y</sub> - V<sub>z</sub>·I<sub>yz</sub>)·S<sub>z</sub>/D + (V<sub>z</sub>·I<sub>z</sub> - V<sub>y</sub>·I<sub>yz</sub>)·S<sub>y</sub>/D, D = I<sub>y</sub>·I<sub>z</sub> - I<sub>yz</sub>², the mean stress across the cut
- The part cut off is split into connected pieces, so flanges carry their own flow; closed sections are solved from their symmetry; circle and ring exactly
- Equilibrium ∫τ dA = V checked for every section

## Method of sections <a href="https://rclab-auth.github.io/structural-playground/method-of-sections.html"><img src="images/thumb-method-of-sections.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [method-of-sections.html](method-of-sections.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/method-of-sections.html)

**Inputs**

- Structure : straight beam or circular arch, span L (1 to 30 m), rise f (0.1 m to L/2)
- Supports : pin at A and roller at B, with the reaction of the roller turned by β (-60° to 60°) from the vertical, or fixed at A and free at B
- Up to five point forces, each with its position x, magnitude F (up to ±10000 kN) and angle from the axis x; up to two point moments; a uniform vertical load q per metre of horizontal projection, from x<sub>1</sub> to x<sub>2</sub>
- The position x of the section t–t, by its slider or by dragging on the drawings

**Outputs**

- The structure with its loads, the reactions and the section t–t
- The two parts apart : the internal forces N, V, M at the section, equal and opposite on the two faces, and the external forces of the right part reduced to the section (ΣF, ΣM)
- Diagrams of the axial force N, the shear force V and the bending moment M along the bar, with the values at the section and the largest ones
- Reactions with an equilibrium check, the resultant of the right part, the internal forces just before and just after a load, and the relations with numbers

**Method**

- Reactions from the equilibrium of the whole bar
- At the section : N = ΣF·t, V = -ΣF·n, M = ΣM<sub>C</sub>, where ΣF and ΣM<sub>C</sub> are the forces of the right part and their moment about the point C of the axis, t and n the tangent and the normal there
- Signs : N > 0 tension, V > 0 clockwise, M > 0 when it stretches the lower (inner) fibres

## Axially loaded bars <a href="https://rclab-auth.github.io/structural-playground/axially-loaded-bars.html"><img src="images/thumb-axially-loaded-bars.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [axially-loaded-bars.html](axially-loaded-bars.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/axially-loaded-bars.html)

**Inputs**

- Problem : bar, node of two bars or composite bar
- Bar : horizontal or hanging, up to four segments, each with its length L, the area at its start and at its end (equal : prismatic, different : truncated cone) and the modulus E; a load at the end of each segment; the specific weight γ of the hanging bar
- Node of two bars : length L (0.5 to 20 m), distance of the supports b (0.2 to 30 m), area A (0.1 to 100 cm²), E (1 to 400 GPa) and load P (0 to 10000 kN)
- Composite bar : the moduli E<sub>1</sub>, E<sub>2</sub>, the areas (in parallel) or the lengths (in series) of the two bars and the load P

**Outputs**

- Bar coloured by the normal stress, with the loads, the deformed shape (magnified) and the diagrams of the axial force N(x), the stress σ(x) and the displacement u(x), with the values under the pointer
- Total elongation, largest force and stress, self-weight, and a table of the segments (N, σ, ΔL)
- Node of two bars : the geometry, the force and the elongation of each bar, the displacement KK′ with small displacements, by iteration and with the exact geometry, and the error of the small-displacement approximation
- Composite bar : the equivalent bar (E, A, L) and the share of each bar (force, stress, elongation)

**Method**

- σ = N/A, ΔL = ∫N dx/(E·A(x)), by Simpson's rule when the section varies or the bar carries its own weight
- Node of two bars : 2N·cosφ = P and KK′ = ΔL/cosφ; then the angle of the stretched bars, iterated, and the exact position from the stretched lengths
- In parallel (Voigt) : E = Σ(A<sub>i</sub>E<sub>i</sub>)/ΣA<sub>i</sub>; in series (Reuss) : E = E<sub>1</sub>E<sub>2</sub>(L<sub>1</sub> + L<sub>2</sub>)/(E<sub>2</sub>L<sub>1</sub> + E<sub>1</sub>L<sub>2</sub>)

## Centroids and moments of inertia <a href="https://rclab-auth.github.io/structural-playground/section-properties.html"><img src="images/thumb-section-properties.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [section-properties.html](section-properties.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/section-properties.html)

**Inputs**

- Axes y–z or x–y, unit of length mm, cm or m
- Up to ten parts, each solid or a hole, with its position and dimensions, also moved by dragging on the drawing; standard sections (I, T, C or U, hollow section, equal and unequal angle, tube), schematic, without fillets
- The angle φ of the turned axes (-90° to 90°), by its slider, by the round handle on the section or on the chart I(φ)

**Outputs**

- Section with the parts and their centroids, the centroid K with its axes, the principal axes u, v with the angle φ<sub>0</sub>, the turned axes and, on request, the ellipse of inertia
- Charts : the moments and the product of inertia of the turned axes against φ, and the moment about a parallel axis against its distance (Steiner)
- Table of the centroid (areas, centroids, static moments of the parts) and table of Steiner (own moments, distances, A·d² terms); moments about K and about O, polar moment, radii of gyration, principal moments and the turned axes; in cm⁴ as well when the unit is mm
- Warnings for overlapping solid parts and for holes outside the solid parts

**Method**

- y<sub>K</sub> = ΣA<sub>i</sub>y<sub>i</sub>/ΣA<sub>i</sub>, with holes as negative areas; I<sub>y</sub> = Σ(I<sub>y,Ki</sub> + A<sub>i</sub>d<sub>zi</sub>²), I<sub>yz</sub> = Σ(I<sub>yz,Ki</sub> + A<sub>i</sub>d<sub>yi</sub>d<sub>zi</sub>)
- Turned axes : I<sub>y′</sub> = (I<sub>y</sub> + I<sub>z</sub>)/2 + (I<sub>y</sub> - I<sub>z</sub>)/2·cos2φ - I<sub>yz</sub>·sin2φ; principal axes from tan2φ<sub>0</sub> = -2I<sub>yz</sub>/(I<sub>y</sub> - I<sub>z</sub>), with -45° < φ<sub>0</sub> ≤ 45°
- Polygons exactly by their line integrals; the circular parts and the parabolic spandrel by closed forms

## Mohr circle <a href="https://rclab-auth.github.io/structural-playground/mohr-circle.html"><img src="images/thumb-mohr-circle.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [mohr-circle.html](mohr-circle.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/mohr-circle.html)

**Inputs**

- What is given : the stresses σ<sub>x</sub>, σ<sub>y</sub>, τ<sub>xy</sub> (each -300 to 300 MPa), the strains ε<sub>x</sub>, ε<sub>y</sub>, ε<sub>xy</sub> (each -1500 to 1500 ×10⁻⁶), or the readings of a rosette of three strain gauges at any angles, with E (1 to 400 GPa) and ν (0 to 0.5)
- The angle θ of the rotated system (-90° to 90°), by its slider or by dragging on the circle, the element or the curves

**Outputs**

- Mohr circle with the points X and Y, the centre, the principal points, the pole and the point of the rotated system
- The element in the rotated system with its stresses or its deformation, and the principal element
- The stresses as functions of θ, with the principal angles
- Principal stresses and strains, their axes, the largest shear stress, the stresses in the rotated system and the relations with numbers

**Method**

- σ<sub>x′</sub> = (σ<sub>x</sub> + σ<sub>y</sub>)/2 + (σ<sub>x</sub> - σ<sub>y</sub>)/2·cos2θ + τ<sub>xy</sub>·sin2θ, and the same for the strains with ε<sub>xy</sub> = γ<sub>xy</sub>/2
- The principal axis 1 is the one nearest to the stronger of x and y, with -45° ≤ θ<sub>0</sub> ≤ 45°; on the circle +τ<sub>xy</sub> is drawn downwards
- Stresses from the strains by Hooke's law in the plane; the rosette by solving the equations of its three gauges

## Failure criteria <a href="https://rclab-auth.github.io/structural-playground/failure-criteria.html"><img src="images/thumb-failure-criteria.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [failure-criteria.html](failure-criteria.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/failure-criteria.html)

**Inputs**

- What is given : σ<sub>x</sub>, σ<sub>y</sub>, τ<sub>xy</sub> or the principal stresses σ<sub>1</sub>, σ<sub>2</sub> (each -1000 to 1000 MPa), the latter also by dragging the point on the plane σ<sub>1</sub>–σ<sub>2</sub>
- The third principal stress σ<sub>3</sub> (-1000 to 1000 MPa) and the yield stress σ<sub>Y</sub> (1 to 1500 MPa)

**Outputs**

- Envelopes of the three criteria in the plane σ<sub>1</sub>–σ<sub>2</sub> (square, hexagon, ellipse) as sections of the surfaces at σ<sub>3</sub>, with the state of stress and the ray of proportional loading
- Failure surfaces in the space σ<sub>1</sub>, σ<sub>2</sub>, σ<sub>3</sub> (cylinder, hexagonal prism, cube), the π-plane and the hydrostatic axis, turned by dragging, with three ready views
- The three Mohr circles with the limit τ = σ<sub>Y</sub>/2, and the utilisation of each criterion
- Principal stresses, the equivalent stress and the safety factor of each criterion, the most conservative one, and the stresses at failure under proportional loading

**Method**

- Rankine : max|σ<sub>i</sub>| = σ<sub>Y</sub>; Tresca : max|σ<sub>i</sub> - σ<sub>j</sub>| = σ<sub>Y</sub>; von Mises : √(½[(σ<sub>1</sub> - σ<sub>2</sub>)² + (σ<sub>2</sub> - σ<sub>3</sub>)² + (σ<sub>3</sub> - σ<sub>1</sub>)²]) = σ<sub>Y</sub>
- Safety factor SF = σ<sub>Y</sub>/σ<sub>eq</sub>, the factor by which all the stresses can grow in proportion up to failure

## Rectangular plates <a href="https://rclab-auth.github.io/structural-playground/rectangular-plates.html"><img src="images/thumb-rectangular-plates.png" width="380" align="right" alt=""></a>

**Subject :** strength of materials · **File :** [rectangular-plates.html](rectangular-plates.html) · **Run :** [in the browser](https://rclab-auth.github.io/structural-playground/rectangular-plates.html)

**Inputs**

- Material : steel, aluminium, reinforced concrete or an orthotropic material (E<sub>x</sub>, E<sub>y</sub>, ν<sub>xy</sub>, G)
- Stiffeners of steel or aluminium : none, along x symmetric about the middle surface, along x and y, or along x on one side (T-section), each with its spacing t, width b and total height H<sub>1</sub>. Reinforced concrete : two layers of bars in each direction (diameter, spacing, distance of the layers), or ribs on one side
- Dimensions a and b (0.5 to 30 m) and the thickness h; each edge simply supported, fixed or free, and columns at the four corners
- Load : uniform, on a rectangle, a point force or hydrostatic (growing along x); the method (finite elements, or Navier when all four edges are simply supported) and the mesh; σ<sub>Y</sub> and the deflection limit

**Outputs**

- The deflected plate in 3D, turned by dragging (on a phone two fingers zoom), coloured by w, M<sub>x</sub>, M<sub>y</sub>, M<sub>xy</sub> or σ<sub>vM</sub>, with the supports, the loads and the ribs
- Plan with contours and two sections that follow the pointer, and the diagrams of w, M<sub>x</sub>, M<sub>y</sub> along them
- Rigidities D<sub>x</sub>, D<sub>y</sub>, D<sub>1</sub>, D<sub>s</sub>, H, the largest values with their positions, and the values and the stresses at the crossing of the sections
- The largest load by Tresca, von Mises and the deflection limit, the governing one, w/h with a warning when the plate is no longer stiff, the equilibrium of the finite elements, and Navier against the finite elements with the convergence of the series

**Method**

- D<sub>x</sub>∂⁴w/∂x⁴ + 2H∂⁴w/∂x²∂y² + D<sub>y</sub>∂⁴w/∂y⁴ = p, with M<sub>x</sub> = -(D<sub>x</sub>w<sub>,xx</sub> + D<sub>1</sub>w<sub>,yy</sub>) and M<sub>xy</sub> = -2D<sub>s</sub>w<sub>,xy</sub>
- Finite elements : the conforming rectangle of Bogner, Fox and Schmit (w, ∂w/∂x, ∂w/∂y, ∂²w/∂x∂y at each node), checked against the series of Navier and Lévy
- Navier : w = ΣΣ p<sub>mn</sub> sin(mπx/a) sin(nπy/b) / π⁴[D<sub>x</sub>(m/a)⁴ + 2H(m/a)²(n/b)² + D<sub>y</sub>(n/b)⁴]
- Rigidities of the stiffened and the reinforced concrete plates after E. Ventsel and T. Krauthammer, Thin Plates and Shells, Sec. 7.2.3 (cases a, b, c and f)

## Common conventions

- Design apps follow the Eurocodes. Each app states its code, assumptions and method in its own chapter
- Compression negative, tension positive. In profiles tension is drawn to the left and compression to the right
- Positive bending moment : tension at the bottom. Negative moment : the drawing is mirrored
- Section dimensions in cm, forces in kN, moments in kNm, stresses in MPa, strains in ‰. Lengths of beams, columns and shafts in m, deflections in mm, moduli E and G in GPa
- The scales of the strength of materials drawings start at half size and stay fixed while the loads change, so the change shows; a drawing that reaches its full size keeps it and only the numbers change. A button fits the scales again
- Eleven languages, chosen with the flag buttons at the top right : British English (the default), American English, Greek, French, German, Spanish, Italian, Russian, Simplified Chinese, Korean and Japanese
- In American English the diagrams of M* and V follow the American convention, positive upwards; in all other languages they follow the European one, positive downwards, with M* on the side of the tension
- The shear force is V, the international symbol; the Greek texts write [V ή Q], with the Q of the Greek textbooks, and V in the formulas and on the drawings
- The pointer is a cross over the drawings that answer to it (a read-out, a click or a drag), a hand over a solid that turns by dragging, and the plain arrow elsewhere
- Four colour themes, the same in every app, chosen with the round buttons at the top right : Slate (the default), Brick, Dark and Blueprint
- The language and the theme are shared by all the apps : a choice made in one app applies to the others, also to those already open in other tabs
- The assumptions of each app are listed at the bottom of the left pane
- The members (beams, columns) are drawn first, under everything else, in one dark colour of the theme, the same in every app
- The print preview opens in landscape
- Every app shows its version and date in bold under the flags at the top right, e.g. v1.0.11 (01/12/2026); all the apps share one version number, so that a copy can be told from the latest one, followed by a note that it is a teaching aid, in the language of the page

## Disclaimer

These apps are teaching aids. They are not design software and must not be used for the design or assessment of real structures.

## Authors

<p><img src="images/author-papanikolaou.png" width="72" align="left" hspace="12" alt=""><b>Vassilis K. Papanikolaou</b><br>Associate Professor, Laboratory of Reinforced Concrete and Masonry Structures<br>School of Civil Engineering, Aristotle University of Thessaloniki<br clear="left"></p>

<p><img src="images/author-charalampakis.png" width="72" align="left" hspace="12" alt=""><b>Aristotelis E. Charalampakis</b><br>Assistant Professor, Department of Civil Engineering<br>University of West Attica<br clear="left"></p>

## License

[MIT](LICENSE)

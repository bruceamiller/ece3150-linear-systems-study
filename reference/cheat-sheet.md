# Practice cheat sheets (one section at a time)

During timed Midterm/HW practice, use **only** the section you are testing.

---

## Section 1 — Midterm 1 / HW2–3

**Euler:** e^{iθ} − e^{−iθ} = 2i sin(θ) (rect FT → sin/ω).

**Period:** cos(ωt) period 2π/ω. Sum: T₀ = LCM of individual periods.

**Step / pulse:** u(t)=1 for t≥0. Pulse u(t−a)−u(t−b) is 1 on [a,b).

**Delta:** ∫ f(t)δ(t−t₀) dt = f(t₀) if t₀ inside limits; else 0. δ(at)=(1/|a|)δ(t).

**Linear?** Superposition. Fail: y=x², |x|, y=4x−2.

**TI?** Shift input ⇒ shift output. Fail: y=t·x, y=x(2t). Nonlinear but TI: y=x²(t)x(t−2).

**LTI:** y = x∗h. **Causal:** h(t)=0 for t<0.

**Trap:** Even x into LTI does **not** force even y.

**Energy / power:** Nonzero periodic + bounded ⇒ **power**.

**Convolution:** flip h, slide, multiply, integrate. No overlap ⇒ y(t)=0.

**Orthogonality:** ∫₀^T₀ e^{inω₀t}e^{−imω₀t}dt = 0 if n≠m.

---

## Section 2 — Midterm 2 / HW6–7

**Euler:** e^{iθ} − e^{−iθ} = 2i sin(θ) (rect/sinc integrals).

**FT:** X(ω)=∫ x(t)e^{−iωt}dt. **Linearity:** split sums.

**Symmetry:** Real x: X(−ω)=X*(ω). Even x ⇒ real even X; odd x ⇒ imag odd X.

**Delay:** x(t−t₀)↔e^{−iωt₀}X(ω). **Modulation:** x(t)e^{iω_c t}↔X(ω−ω_c). **Scale:** x(at)↔(1/|a|)X(ω/a). **Both:** x(at+b)↔(1/|a|)e^{iωb/a}X(ω/a).

**t·x(t):** i dX/dω. **Conv in time:** Y=XH. **Multiply in time:** Y=(1/2π)(X∗H).

**Derivatives:** F{x′}=iωX; F{x″}=−ω²X.

**X(0):** ∫x dt. Tent e^{−a|t|}: area **2/a**.

**Pairs:** δ↔1; e^{−a|t|}↔2a/(a²+ω²).

**ODE:** Transform → polynomial in iω → Y=G(ω)X. PF: 1/A−1/B=(B−A)/(AB).

**Circuits:** H=V_out/V_in — **name output**. Series Z: R, iωL, 1/(iωC). **H=Z_out/Z_tot**.

**RC:** Out C low-pass 1/(1+iωRC); out R high-pass iωRC/(1+iωRC).

**RL:** Out R |H|↓ as ω↑; out L |H|↑ toward 1.

---

## Section 3 — HW8 / HW4–5

**Euler:** e^{iθ} − e^{−iθ} = 2i sin(θ) (sin/cos ↔ exponentials).

**FS:** ω₀=2π/T₀. Even ⇒ b_n=0; odd ⇒ a₀=0, a_n=0.

**Laplace:** ∫₀^∞ x(t)e^{−st}dt. **Pairs:** 1↔1/s; e^{−at}↔1/(s+a).

**Derivative:** L{x′}=sX(s)−x(0⁺). **Shift:** L{e^{−at}x}=X(s+a).

**ROC:** e^{at} needs Re(s)>a.

**Not on exam:** autocorrelation, Z-transform.
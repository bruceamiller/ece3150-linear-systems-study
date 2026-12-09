# Practice cheat sheets (one section at a time)

During timed Midterm/HW practice, use **only** the section you are testing.

**Final exam (Wed Dec 10 — both sides allowed):** Copy onto your **printed** cheat sheet at least **Section 2 “Definition (x↔X)”** (forward + inverse) and the **“Time → frequency”** table. Add §1 and §3 blocks you still reach for. This repo is the text source; desktop PDF may lag.

---

## Section 1 — Midterm 1 / HW2–3

**Euler:** e^{iθ} − e^{−iθ} = 2i sin(θ). With **θ = aω:** e^{iaω} − e^{−iaω} = 2i sin(aω). **Flip** (FT bounds ±a): e^{−iaω} − e^{iaω} = −2i sin(aω).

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

**Definition (x↔X):**

- **Forward:** X(ω) = ∫_{−∞}^{∞} x(t) e^{−iωt} dt  
- **Inverse:** x(t) = (1/2π) ∫_{−∞}^{∞} X(ω) e^{iωt} dω  

**Linearity:** F{a x₁ + b x₂} = a X₁ + b X₂.

**Symmetry:** Real x: X(−ω)=X*(ω). Even x ⇒ real even X; odd x ⇒ imag odd X.

**Time → frequency (HW6 core):**

| In time | In frequency |
|--------|----------------|
| x(t−t₀) | e^{−iωt₀} X(ω) — phase; not X(ω−t₀) |
| x(t) e^{iω_c t} | X(ω−ω_c) — slide spectrum |
| x(at), a≠0 | (1/\|a\|) X(ω/a) |
| x(at+b) | (1/\|a\|) e^{iωb/a} X(ω/a) |
| t x(t) | i (dX/dω) |
| x′(t) | iω X(ω) |
| x″(t) | −ω² X(ω) |

**u-sub on the integral (derive any row above):**

Start from \(\mathcal{F}\{y\}=\int y(t)\,e^{-i\omega t}\,dt\). Know \(x\leftrightarrow X\).

1. **Delay** \(y(t)=x(t-t_0)\): let \(u=t-t_0\) → \(Y(\omega)=e^{-i\omega t_0}X(\omega)\).
2. **Modulation** \(y(t)=x(t)e^{i\omega_c t}\): combine exponents → \(Y(\omega)=X(\omega-\omega_c)\).
3. **Scale** \(y(t)=x(at)\), \(a\neq 0\): let \(u=at\), \(t=u/a\), \(dt=du/a\) → \(Y(\omega)=\dfrac{1}{|a|}\,X\!\left(\dfrac{\omega}{a}\right)\).
4. **Scale + shift** \(y(t)=x(at+b)\): let \(u=at+b\) → \(Y(\omega)=\dfrac{1}{|a|}\,e^{i\omega b/a}\,X\!\left(\dfrac{\omega}{a}\right)\).
5. **\(t\,x(t)\)** (differentiate \(X\)): \(X(\omega)=\int x(t)e^{-i\omega t}\,dt\) ⇒ \(\dfrac{dX}{d\omega}=\int x(t)(-it)e^{-i\omega t}\,dt\) ⇒ \(\mathcal{F}\{t\,x\}=i\,\dfrac{dX}{d\omega}\).

**Checks:** \(x(t/2)\) ⇒ \(a=1/2\) ⇒ \(2X(2\omega)\). \(x(3t)\) ⇒ \(\tfrac{1}{3}X(\omega/3)\). \((2t+1)x\) ⇒ \(2i\,dX/d\omega + X\).

**LTI time domain:** \(y(t)=(x*h)(t)=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,d\tau\). **Impulse response:** \(h(t)=\) output when \(x(t)=\delta(t)\).

**Pure tone check:** \(x(t)=e^{i\omega_0 t}\) ⇒ \(y(t)=H(\omega_0)\,e^{i\omega_0 t}\) (same \(\omega_0\); scale by \(H\) at that frequency).

**Conv vs multiply (do not swap):**

| Problem shape | \(Y(\omega)\) | HW6 |
|---------------|----------------|-----|
| \(y = x * h\) (convolve in **time**) | **\(X(\omega)H(\omega)\)** | **Q11 → C** |
| \(y(t) = x(t)\,h(t)\) (multiply in **time**) | **\(\frac{1}{2\pi}(X*H)(\omega)\)** | **Q12 → B** |

No 2π on Q11; no plain \(XH\) on Q12.

**DC / energy:** X(0)=∫x dt (not x(0)). ∫|x|² dt = (1/2π)∫|X|² dω.

**Pairs:** δ↔1; e^{−a\|t\|}↔2a/(a²+ω²). Tent e^{−a\|t\|}: area **2/a**.

**Integrate from definition (Part II):**

- **Causal:** \(x(t)=e^{-\alpha t}\,u(t)\), \(\alpha>0\):
  \(X(\omega)=\int_0^{\infty}e^{-\alpha t}e^{-i\omega t}\,dt=\int_0^{\infty}e^{-(\alpha+i\omega)t}\,dt=\dfrac{1}{\alpha+i\omega}\).
- **Euler (rect → sin):** \(e^{i\theta}-e^{-i\theta}=2i\sin\theta\). Set **\(\theta=a\omega\):** \(e^{ia\omega}-e^{-ia\omega}=2i\sin(a\omega)\).
- **Flip after \(\int_{-a}^{a} e^{-i\omega t}\,dt\):** numerator is \(e^{-ia\omega}-e^{ia\omega}=-\bigl(e^{ia\omega}-e^{-ia\omega}\bigr)=-2i\sin(a\omega)\); divide by \(-i\omega\) → **\(2\sin(a\omega)/\omega\)**.
- **Centered rect** height 1, \([-a,a]\): \(X(\omega)=2\sin(a\omega)/\omega\) (\(\omega\neq 0\)); \(X(0)=2a\) (**HW6 Q16:** \(a=2\)).
- **Two-sided tent** \(e^{-a|t|}\): split at \(t=0\) → two integrals \(\int_{-\infty}^0 e^{at}e^{-i\omega t}dt+\int_0^{\infty}e^{-at}e^{-i\omega t}dt\) → **\(2a/(a^2+\omega^2)\)**.

**ODE:** Transform → polynomial in iω → Y=G(ω)X. PF: 1/A−1/B=(B−A)/(AB).

**Circuits:** H=V_out/V_in — **name output**. Series Z: R, iωL, 1/(iωC). **H=Z_out/Z_tot**.

**RC:** Out C low-pass 1/(1+iωRC); out R high-pass iωRC/(1+iωRC).

**RL:** Out R |H|↓ as ω↑; out L |H|↑ toward 1.

---

## Section 3 — HW8 / HW4–5

**Euler:** e^{iθ} − e^{−iθ} = 2i sin(θ); e^{iaω} − e^{−iaω} = 2i sin(aω); flip: e^{−iaω} − e^{iaω} = −2i sin(aω).

**FS:** ω₀=2π/T₀. Even ⇒ b_n=0; odd ⇒ a₀=0, a_n=0.

**Laplace:** ∫₀^∞ x(t)e^{−st}dt. **Pairs:** 1↔1/s; e^{−at}↔1/(s+a).

**Derivative:** L{x′}=sX(s)−x(0⁺). **Shift:** L{e^{−at}x}=X(s+a).

**ROC:** e^{at} needs Re(s)>a.

**Not on exam:** autocorrelation, Z-transform.
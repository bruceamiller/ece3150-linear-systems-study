# Homework 6 — Fourier transform properties

**Goal:** Part I rules + Part II pairs so you can do all 20 HW6 questions with the Section 2 cheat open.

**How to use:** Read one heading, answer the **Pause** on paper, tell the agent your answer, then move on. Log rows **H6.1–H6.12** in `logs/understanding-log.md`.

**Videos (only if stuck on the picture):** 3b1b FT [19:41](https://www.youtube.com/watch?v=spUNpyF58BY) → optional property clip **A** [17:35](https://www.youtube.com/watch?v=Hs6T1webIKs). Full list: `reference/video-guide.md`.

---

## What X(ω) is (Part I)

X(ω) is not “x at frequency ω.” It is a recipe: how much of each steady frequency is inside x(t), including amplitude and phase. Midterm symmetry and DC questions are all special cases of this one definition.

**Pause — H6.1**  
In one sentence: what does X(ω) describe — time samples, frequency content, or average power?

---

## Linearity — split before you transform

The transform is linear: constants pull out and sums go term by term. If x₁↔X₁ and x₂↔X₂, then a x₁ + b x₂ ↔ a X₁ + b X₂. No products of transforms unless you are multiplying signals in **time** (different rule).

**Pause — H6.2**  
If x₁↔X₁ and x₂↔X₂, what is W(ω) if w(t) = 4x₁(t) − x₂(t)?

---

## Delay — phase only

x(t−t₀) multiplies X(ω) by e^{−iωt₀}. Frequency ω is unchanged. Midterm trap: X(ω−t₀).

**Pause — H6.3**  
g(t) = x(t−3). Write G(ω) in terms of X(ω).

---

## Frequency shift — multiply by a spinner in time

If y(t) = x(t) e^{iω_c t}, each time sample is rotated by a carrier at ω_c. In frequency, the whole spectrum slides: **Y(ω) = X(ω−ω_c)**. Memory hook: multiply by e^{iω_c t} → subtract ω_c from the argument of X. (Delay uses e^{−iωt₀} **on** X, not an argument shift.)

**Pause — H6.4**  
x↔X. Let y(t) = x(t) e^{i5t}. What is Y(ω)?

---

## Time scaling — squeeze or stretch

x(at) with a>0 compresses time when a>1. The transform gains a factor 1/|a| and the frequency axis stretches: **F{x(at)} = (1/|a|) X(ω/a)**.

**Pause — H6.5**  
y(t) = x(3t). What is Y(ω)?

---

## Real signals — conjugate symmetry

Every real x(t) satisfies **X(−ω) = X*(ω)**. That is not the same as even or odd. If x is also even, you get X(−ω) = X(ω) so X is real and even. If x is odd, X(−ω) = −X(ω) so X is purely imaginary and odd.

**Pause — H6.6**  
Real even x: is X(ω) real or imaginary? Even or odd in ω?

---

## Derivatives and “multiply by t”

Differentiate in time → multiply by iω: F{x′} = iωX. Second derivative → −ω²X. The dual rule: multiply by t in time → derivative in frequency with a factor i: **F{t x(t)} = i (dX/dω)** (this class’s sign on HW6).

**Pause — H6.7**  
x↔X. What is the transform of y(t) = t·x(t)? (Use d/dω, not an integral.)

---

## Convolution and multiplication — two different doors

**Convolution in time** y = x∗h is what LTI systems do. It becomes a simple product in frequency: **Y(ω) = X(ω) H(ω)** — *no* 2π factor here.

**Multiply in time** y(t) = x(t) h(t): spectra mix with convolution in ω: **Y(ω) = (1/2π)(X∗H)(ω)**. Exam trap: swap these two.

**Pause — H6.8**  
LTI output y = x∗h. Relate Y, X, and H(ω) in one equation.

---

## DC and Parseval

X(0) = ∫_{−∞}^{∞} x(t) dt — total signed area. For e^{−a|t|}, area is 2/a.

Parseval (finite energy): ∫|x(t)|² dt = **(1/2π)** ∫|X(ω)|² dω. The 2π matches the inverse transform in the syllabus.

**Pause — H6.9**  
Does X(0) equal x(0) or ∫x(t) dt?

---

## Gaussian time–frequency tradeoff

A taller, narrower Gaussian in time (larger |coefficient| on t²) dies faster → its transform is **wider** in ω. You cannot sharpen both domains at once.

**Pause — H6.10**  
e^{−t²} vs e^{−9t²}: which is narrower in time? Which has a wider spectrum?

---

## Part II — rectangle pulses → sinc

A flat pulse from a to b can be written with steps or integrated directly. For a centered rect of width W: transform looks like (constant)·sin(ωW/2)/(ω/2). A pulse that starts at t = 1 instead of t = 0 picks up an extra **e^{−iω·(center delay)}** phase factor.

**Pause — H6.11**  
Rect height 1 from −3 to 3 (ω≠0): does X(ω) involve sin(3ω)/ω or sin(ω)/ω with a numeral 6?

---

## Part II — exponentials and inverse pairs

e^{−αt} u(t) for t≥0 → rational 1/(α+iω) style (integrate from 0 to ∞). A two-sided sketch (different exponentials on left and right) splits into two integrals (HW6 Q19). Always check X(0) equals total area.

**Inverse pair to memorize:** e^{−a|t|} ↔ 2a/(a²+ω²). Example: 4/(4+ω²) means a = 2 so x(t) = e^{−2|t|}. Match numerators: 4 = 2a.

**Pause — H6.12**  
X(ω) = 6/(9+ω²). What is a in the pair e^{−a|t|}↔2a/(a²+ω²)? What is x(t)?

---

## HW6 Check (after all pauses)

Try on paper before opening `check-answers.md`.

1. y = x(t) e^{iω_c t}: Y(ω)?
2. y = x(2t): Y(ω)?
3. y = t·x(t): transform?
4. y = x∗h vs y = x·h in frequency?
5. 4/(4+ω²): inverse x(t)?

---

## Next step

Timed **HW6** (20 questions) with **Section 2 cheat only** (`reference/cheat-sheet.md` §2). Log Part I / Part II scores in `logs/understanding-log.md`. Then HW7 on misses.
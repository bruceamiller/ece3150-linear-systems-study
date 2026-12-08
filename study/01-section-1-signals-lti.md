# Section 1 — Signals, LTI, convolution, orthogonality

**Status:** Bruce finished this block (MT1 A 10/10, B 8/10). Use for **review** before the final, especially δ scaling and linearity traps.

**Cheat while timing:** `reference/cheat-sheet.md` §1 only.

---

## What you are looking at

A signal is x(t): a number for each time t. Section 1 is describing signals, classifying systems, and combining input with impulse response to get output.

Read one subtopic, answer the **Pause**, then stop if you are tired.

---

## Even and odd shapes

Fold time at zero. Even: x(t) = x(−t). Odd: x(−t) = −x(t).

**Pause — 1.1**  
Is cos(3t) + sin(3t) even, odd, or neither?

---

## Period

cos(4t) has period π/2; sin(6t) has period π/3. Smallest T that fits both sums is π.

**Pause — 1.2**  
Write individual periods of cos(4t) and sin(6t). Why does T₀ = π work for the sum?

---

## Energy vs power

Energy: ∫|x|² dt finite for pulses that die away. Steady periodic waves → **power** signal (finite average power, not finite total energy).

**Pause — 1.3**  
Square wave ±1 repeating every second — energy or power signal?

---

## Linear and time-invariant

Linear: superposition. Not linear: y = x², y = 4x − 2. TI: shift input shifts output. Not TI: y = t·x(t). Nonlinear but TI: x²(t)x(t−2).

**Pause — 1.4**  
Is y(t) = 3x(t−1) linear? Why is y = 4x − 2 not linear?

**Pause — 1.5**  
Why does y(t) = t·x(t) break time-invariance?

---

## LTI and convolution

Impulse response h(t) characterizes LTI. Output y = x∗h = ∫ x(τ) h(t−τ) dτ.

**Pause — 1.6**  
In one sentence, why does knowing h(t) predict the output for any x(t)?

---

## Trap: even in does not mean even out

h(t) = δ(t−1) delays even x → symmetry moves off t = 0.

**Pause — 1.7**  
Why might “even in → even out” be wrong for LTI?

---

## Causal and delta

Causal: h(t) = 0 for t < 0. δ sifting: ∫ f(t)δ(t−t₀) dt = f(t₀) if t₀ in limits. δ(at) = (1/|a|)δ(t).

**Pause — 1.8**  
Evaluate ∫ (2t+1)δ(t−2) dt from −1 to 3.

---

## Convolution overlap

Two rectangular pulses: y(t) = 0 when supports do not overlap.

**Pause — 1.9**  
For x = u(t)−u(t−2), h = u(t)−u(t−3), why is y(6) = 0?

---

## Orthogonality

Different integer frequencies on one period integrate to zero over a full period.

**Pause — 1.10**  
Why do e^{i2t} and e^{i5t} on [0, 2π] give zero integral when multiplied?

---

## Section 1 Check

1. y = 3x(t−1): linear? TI?
2. h = e^{−2t}u(t) causal?
3. Period of cos(4t)+sin(6t)?
4. ∫(2t+1)δ(t−2) from −1 to 3?

Answers: `study/check-answers.md`

---

## Practice (laptop)

Midterm 1 A/B PDFs in desktop `Notes Files/` or `Section1_Midterm1_Practice/`.
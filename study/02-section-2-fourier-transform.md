# Section 2 — Fourier transform, ODEs, circuits

**Status:** Study pauses and MT2 practice done on desktop. Use this file to **review** weak spots before the final or if HW7 pulls MT2-style questions.

**Cheat while timing:** `reference/cheat-sheet.md` §2 only.

---

## What the Fourier transform answers

So far you lived in time: x(t). The Fourier transform asks which steady frequencies are mixed in, and how strong each is. X(ω) is that frequency picture. Use the class definition: X(ω) = ∫ x(t) e^{−iωt} dt.

Think: for each ω, multiply x(t) by a spinning phasor e^{−iωt} and see how much energy aligns.

**Pause — 2.1**  
For 2y″ + 3y′ + 5y = x with zero ICs, what multiplies Y(ω) on the left side?

---

## Derivatives become algebra

F{x′} = iω X(ω). F{x″} = −ω² X(ω). A plus sign in front of 2y″ becomes −2ω² Y when you transform, because (iω)² = −ω².

**Pause — 2.2**  
(Connected to above — if you already did 2.1, skip or redo for speed.)

---

## Symmetry shortcuts

Real and even x(t) → X(ω) real and even. Real and odd x(t) → X(ω) purely imaginary and odd. Example: t e^{−t²} is odd×even → imaginary odd.

**Pause — 2.3**  
For x(t) = t e^{−t²}, which symmetry class fits X(ω)?

---

## Time delay is a phase twist

Delaying by 2 seconds: Y(ω) = e^{−i2ω} X(ω). Wrong types use X(ω ± 2) instead.

**Pause — 2.4**  
If y(t) = x(t − 2), write Y(ω) in terms of X(ω).

---

## DC component

ω = 0 in the integral integrates x(t) itself. For x(t) = e^{−2|t|}, area is 1, so X(0) = 1.

---

## Circuits: same current, label the output

Z_R = R, Z_L = iωL, Z_C = 1/(iωC). Series: H = V_out/V_in depends on **where** you measure V_out. No output named → not enough information.

**Pause — 2.5**  
Why did Midterm 2 Q8 allow “not enough information”?

---

## RC high-pass across the resistor

H(ω) = iωRC / (1 + iωRC) with output on R. Swapping physical R and C order does not change H if output stays on R.

**Pause — 2.6**  
Series RL with output on R: as ω grows, does |H| increase or decrease?

---

## Section 2 Check

1. t e^{−t²}: X(ω) symmetry?
2. y(t) = x(t−2): Y(ω)?
3. RLC H without output node?

Answers: `study/check-answers.md`

---

## Then

If HW6 is not done yet, go to **[03-homework-6.md](03-homework-6.md)** instead of timed HW7.
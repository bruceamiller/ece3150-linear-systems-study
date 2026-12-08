# Section 3 — Fourier series and Laplace

**Status:** Not started. High priority for final (no Midterm 3) — **HW8**, HW4/5.

**Cheat while timing:** `reference/cheat-sheet.md` §3 only.

**Videos when you reach this block:** 3b1b Fourier series [24:47](https://www.youtube.com/watch?v=r6sGWTCMz2k), Laplace [34:40](https://www.youtube.com/watch?v=j0wJBEZdwLs) + ODE follow-up [23:05](https://www.youtube.com/watch?v=FE-hM1kRK4Y). See `reference/video-guide.md`.

---

## Fourier series — repeating signals

FS handles one repeating pattern with period T₀ and ω₀ = 2π/T₀. Even waveform → only cosines (b_n = 0). Odd → a₀ and a_n = 0.

**Pause — 3.1**  
Real even periodic x(t): which Fourier series coefficients are zero?

---

## Why Laplace shows up

Integrates from 0 to ∞; builds in ICs via sX(s) − x(0⁺). e^{−at} ↔ 1/(s+a) for t≥0.

**Pause — 3.2**  
If x(0⁺) = 3, what is L{x′(t)} in terms of X(s)?

---

## HW8 patterns

Table lookup, derivative + IC, frequency shift L{e^{−at} x} = X(s+a), partial fractions back to exponentials. Circuits with switches in note 16 if asked.

**Pause — 3.3**  
L{e^{−3t}} for t≥0?

---

## Section 3 Check

1. Even periodic: which FS coefficients zero?
2. L{e^{−3t}}?
3. L{x′} with x(0⁺)=3?

Answers: `study/check-answers.md`

---

## Practice (laptop)

HW8 full (two 30-min blocks). HW4 Part I + HW5 if time.
# BGV noise estimator

Average-case noise estimation for BGV circuits, accompanying

> C. Marcolla, N. Murru and M. Urani,
> *From Dependent Ciphertexts to Sharp Bounds for Polynomial Evaluation in BGV*,
> Cryptology ePrint Archive, Paper 2026/2869, <https://eprint.iacr.org/2026/2869>

cited in the source as `[MMU26]`.

You describe a circuit — or just a polynomial and the evaluation algorithm — and the
tool reports the variance of the critical quantity, the resulting noise bound, the
decryption-failure probability and a ciphertext modulus chain. Every estimate uses the
variance bounds proved in the paper for additions, products of dependent ciphertexts and
products of a ciphertext with its rotations.

The tool reproduces all the theoretical values of Section 6 of the paper: Equation (1),
the estimates of Figures 1 to 3, the modulus sizes of Figures 4 and 5 and Table 1, as
`tests/test_paper.py` checks.

No dependencies anywhere: the standard library only, Python 3.10 or later.

## The page

```bash
python3 serve.py          # then open http://localhost:8000
```

The page does no computing of its own: every question goes to `POST /api/estimate`
and is answered by this Python package, so what it shows and what the command line
shows are always the same numbers. It needs the server, so opening `web/index.html`
from disk will not work.

The state of the page lives in the URL, so a link carries the whole question:

    .../#m=p&i=16x%5E5+-+20x%5E3+%2B+5x&n=16384

## SM against BSGS

Typing a polynomial in the page estimates both algorithms of Section 5 and opens with a
comparison: multiplicative depth, number of ciphertext multiplications, log2 variance,
the factor `F` in `Var = F n Vms^2`, the noise bound, the smallest safe modulus, and the
length and total size of the modulus chain, with the smaller of each pair highlighted.

The same table comes out of the command line and out of Python:

```bash
python3 -m bgv_noise_repo.cli "16x^5 - 20x^3 + 5x" --compare     # only the table
python3 -m bgv_noise_repo.cli --poly "x^7"                       # table, then both in full
```

```python
from bgv_noise_repo import compare

c = compare("16x^5 - 20x^3 + 5x")
print(c)                              # the table
c.better("log2 Var(nu)")              # 'BSGS'
c.rows                                # (label, SM, BSGS, difference, decimals, unit)
c.sm, c.bsgs                          # the two full reports
```

```
  quantity                            SM        BSGS      BSGS - SM
  -----------------------------------------------------------------
  multiplicative depth                 3           3          equal
  ciphertext multiplications           4           3             -1
  log2 Var(nu)                    104.68       96.68     -8.00 bits
  factor F in F n Vms^2          1039.36        4.06       -1035.30
  noise bound D sqrt(2V)           55.84       51.84     -4.00 bits
  smallest safe modulus q          56.84       52.84     -4.00 bits
  moduli in the chain                  5           5          equal
  log2 q, Sec. 6.2 bounds          134.3       130.3      -4.0 bits
  log2 q, NTT primes               143.8       139.8      -4.0 bits
```

Above the table the tool reports the comparison of Section 5.2 on its three axes —
depth, noise and number of ciphertext multiplications — and names an algorithm when it
is at least as good as the other on all three; otherwise the choice depends on which of
them matters most for the application.

## `SM(f)` and `BSGS(f)`

Naming the algorithm and the polynomial in one go works everywhere — in both boxes of
the page, on the command line, and in Python:

```bash
python3 -m bgv_noise_repo.cli "BSGS(16x^5 - 20x^3 + 5x)"
python3 -m bgv_noise_repo.cli "SM(x^7)" -n 32768
```

```python
from bgv_noise_repo import SM, BSGS

BSGS("10x^20 + 10x^15")              # prints a short summary in a REPL
SM("16x^5 - 20x^3 + 5x", n=2**15)
SM("x^7").factor                     # 4.06, the F in Var = F n Vms^2
BSGS("x^20")["log2_variance"]        # the full report is still a dict
```

Any keyword of `Params` can be passed: `n`, `t`, `sigma`, `key`, `h`, `D`, `alpha`,
`margin`.

## Command line

```bash
python3 -m bgv_noise_repo.cli "BSGS(x^20 + x^15)"
python3 -m bgv_noise_repo.cli --poly "16x^5 - 20x^3 + 5x"
python3 -m bgv_noise_repo.cli --circuit "y = x*x + 128*x; out = y * rot(y,5)" --trace
python3 -m bgv_noise_repo.cli --poly "x^20" -n 16384 --method bsgs --json
```

Useful flags: `-n`, `-t`, `--sigma`, `--hamming h`, `-D`, `--alpha`, `--no-margin`,
`--compare`, `--trace`, `--json`.

## As a library

```python
from bgv_noise_repo import Params, estimate_circuit, estimate_polynomial

p = Params(n=2**13, t=65537)
estimate_circuit("y = x*x + 128*x\nout = y * rot(y, 5)", p)
estimate_polynomial("16x^5 - 20x^3 + 5x", p)        # SM, BSGS and the closed forms
```

## The circuit language

Undeclared names are fresh ciphertexts; the value of `out` (or the last expression) is
the result.

```
y = x*x + 128*x
z = rot(y, 5)
out = y * z
```

| construct      | meaning                                                      |
|----------------|--------------------------------------------------------------|
| `a * b`        | ciphertext multiplication (both operands modulus switched first) |
| `3 * a`        | multiplication by a plaintext integer                        |
| `a + b`, `a-b` | addition (the operand at the larger modulus is switched down) |
| `a + 1`        | addition of a plaintext constant                             |
| `a ** 5`, `a^5`| power by square-and-multiply                                 |
| `rot(a, k)`    | rotation by `x -> x^k`, with key switching                   |
| `ms(a)`        | an explicit modulus switch                                   |

The engine picks the multiplication rule by itself, and uses only the factors the
theorems prove:

| situation                                   | variance              | source   |
|---------------------------------------------|-----------------------|----------|
| the same ciphertext twice                   | `(4+eps) n Vms^2`     | Thm 2    |
| a ciphertext and a rotation of it           | `(2+eps) n Vms^2`     | Thm 4    |
| any other two ciphertexts sharing an input  | `(4+eps) n Vms^2`     | Thm 3    |
| independent ciphertexts                     | `(2+eps) n Vms^2`     | Thm 1    |

Theorem 4 is used in the configuration it proves: one operand is a ciphertext `c`, up
to modulus switches, and the other is reached from `c` by one or more rotations.
Consecutive rotations are composed into one, so `c * rot(rot(c,3),5)` is `c` times the
single rotation `x -> x^15` and is Theorem 4 as well. So is `y * rot(y,3)` when `y` is
itself `rot(c,5)`.

Two rotations of one ciphertext are not of that form, since neither is reached from
the other: `rot(c,3) * rot(c,5)` is Theorem 3, and so is the same rotation written
twice. Writing a rotation twice makes two of them, each with its own key switching, so
`rot(c,3) * rot(rot(c,3),5)` is Theorem 3 too; naming it, `y = rot(c,3)` followed by
`y * rot(y,5)`, is what makes the pair. A sum, a product, a plaintext scalar or a
plaintext constant ends the chain, so `(c + rot(c)) * rot(c)`, `(c * rot(c)) * rot(c)`,
`(3*c) * rot(c)`, `(c + 1) * rot(c)` and `(a*b) * b` are Theorem 3 too. `rot(c,k)` takes
only odd `k`, and `k = 1 mod 2n` is the identity and is not applied.

`eps = 6 alpha` is the margin of Remark 2, added to every product as in the estimates
of Section 6.1. Powers are built by the binary method of Section 5.1,
`c^j = c^hb c^(j-hb)` with `hb = 2^floor(log2 j)`, so the last multiplication is a
squaring exactly when `j` is a power of two and a product of two distinct powers
otherwise; both cost `(4+eps) n Vms^2`.

Additions follow Proposition 3, in four cases:

| situation                                      | variance                      | source          |
|------------------------------------------------|-------------------------------|-----------------|
| multiples of one and the same critical quantity | `(k1+k2)^2 Var(nu_base)`      | Prop. 1(4)      |
| no input in common                              | `V1 + V2`                     | Prop. 2         |
| polynomials in one ciphertext, no power in common | `V1 + V2`                   | Prop. 3         |
| any other dependent pair                        | `V1 + V2 + 2 sqrt(V1 V2)`     | Prop. 3         |

The first makes `x + x` and `2*x` agree at `4 Vclean`, and `x + x + x` and `3*x` at
`9 Vclean`: the two critical quantities are then exact integer multiples of one and the
same quantity, so they add as `nu = (k1 + k2) nu_base`.

The third is the case of Proposition 3 where the covariance is null for distinct powers
of one ciphertext. It is the case Theorems 5 and 6 use, since both sum the variances of
their terms without a covariance term, so every sum a polynomial evaluation performs
falls here. The engine records which powers of the input each node carries, so two
addends that share a power, such as `x*x + x*x` or `x + ms(x)`, fall to the fourth case
instead: their noises coincide, so the covariance is not null.

The fourth is the general bound of Proposition 3, used for every other dependent pair:
`c + rot(c,5)`, `rot(c,3) + rot(c,5)`, `(a*b) + a`. It never underestimates, and it is
what `x + x` would get if the first case did not apply.

A circuit whose critical quantity cancels exactly, such as `0*x` or `x - x`, is
reported as having no noise to estimate rather than a variance of zero.

## Modulus chain

With multiplicative depth `M` the chain has `M+2` primes, selected as in Section 6.2:
`p_0 > 2D sqrt(2 Vms)`, `p_{M+1} > sqrt(Vclean / alpha Vms)`, and each intermediate
`p_l > sqrt(V / alpha Vms)` with `V` the variance entering that switch, Equation (10).

Three lines are reported:

* **Sec. 6.2** — those bounds, as real numbers.
* **NTT primes** — the smallest prime `1 mod 2n` above each bound, distinct and
  different from `t`, which is what a library actually instantiates and what Figures 4
  and 5 report. The last prime's bound sits far below `2n`, so that prime takes about
  `log2(2n)` bits.
* **one size for the intermediate primes** — `p_1, ..., p_M` all take the size of the
  largest of them, so that a library can use primes of a single size`. p_0` and
  `p_{M+1}` are not changed.

## Reproducing the paper

```bash
python3 tests/test_paper.py
```

recomputes the theoretical values of Section 6 and compares each with the value printed
in the paper, exiting non-zero on any mismatch: Equation (1), the four tables of
Figure 1, the eight of Figures 2 and 3 (each both from the closed form of Theorems 5
and 6 and by simulating the circuit), the twelve modulus sizes of Figures 4 and 5,
Table 1, and the 12-bit gap between Corollary 2 and Theorem 6 on `128x^72 + x^64`
discussed in Section 5.2.

```
Figures 2 and 3, polynomial evaluation (Thms 5 and 6)
                                         2^13      2^14      2^15         2^13      2^14      2^15
                                                 ours                            paper
  T_5    (Fig. 2a)  Thm 5              104.68    107.68    110.68       104.68    107.68    110.68   ok
                   simulated           104.68    107.68    110.68       104.68    107.68    110.68   ok
  T_5    (Fig. 2a)  Thm 6               96.68     99.68    102.68        96.68     99.68    102.68   ok
                   simulated            96.68     99.68    102.68        96.68     99.68    102.68   ok
```

## Running the page on a server

The page answers through the Python package, so it is not a static site: it needs
`serve.py` running next to it, and static hosting will not serve it. 

## Layout

```
README.md
serve.py                     starts the local server
web/index.html               the page
bgv_noise_repo/params.py     parameters, Vclean, Vms, correctness conditions
bgv_noise_repo/circuit.py    ciphertext nodes, the operations and the noise trace
bgv_noise_repo/dsl.py        the circuit language
bgv_noise_repo/polyeval.py   SM / BSGS circuits and the closed forms of Sec. 5
bgv_noise_repo/analysis.py   report and modulus chain selection
bgv_noise_repo/cli.py        command line
bgv_noise_repo/server.py     the page's server and its JSON API
tests/test_paper.py          reproduces the values of Sec. 6
```

## Citing

```bibtex
@misc{cryptoeprint:2026/2869,
      author = {Chiara Marcolla and Nadir Murru and Matilda Urani},
      title = {From Dependent Ciphertexts to Sharp Bounds for Polynomial Evaluation in {BGV}},
      howpublished = {Cryptology {ePrint} Archive, Paper 2026/2869},
      year = {2026},
      url = {https://eprint.iacr.org/2026/2869}
}
```

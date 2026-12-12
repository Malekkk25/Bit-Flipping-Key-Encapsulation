# BIKE-KEM from Scratch: a Post-Quantum Code-Based KEM in Python

A step-by-step, fully commented implementation of a **toy BIKE** (Bit Flipping Key Encapsulation) scheme (QC-MDPC code-based, a NIST post-quantum candidate) written in pure Python and NumPy. It covers everything from polynomial arithmetic to a bit-flipping decoder, with a measured **decoding failure rate (DFR)** analysis and a **benchmark against the C implementation in liboqs and against ML-KEM (Kyber)**.

Built as a university project in the *Quantum* course at **ENICAR**. Every notebook is written to be read top to bottom: short theory, then the code, then the output that proves it works.

---

## What is BIKE?

BIKE is a **Key Encapsulation Mechanism (KEM)** whose security rests on the hardness of decoding random-looking *quasi-cyclic moderate-density parity-check* (QC-MDPC) codes, a problem believed to resist quantum computers. It works in the ring **F2[X] / (X^r - 1)**.

| Step | Who | What happens |
|---|---|---|
| **KeyGen** | Alice | Picks sparse `h0, h1` (private key), computes public key `h = h1 * h0^-1` |
| **Encaps** | Bob | Picks a random error `e = (e0, e1)` of weight `t`, sends ciphertext `c = e0 + h * e1`, derives `K = SHA-256(e)` |
| **Decaps** | Alice | Computes syndrome `s = h0 * c`, runs a **bit-flipping decoder** to recover `e`, derives the same `K` |

---

## Project structure

| Notebook | Topic | Highlights |
|---|---|---|
| [`Task1.ipynb`](Task1.ipynb) | Polynomial arithmetic in F2[X]/(X^r-1) | add (XOR), multiply (shift-and-XOR vs `np.convolve`, cross-checked), sparse random polynomials, inversion via `a^(2^(r-1)-2)`, "good r" test |
| [`Task2.ipynb`](Task2.ipynb) | Key generation | `is_invertible` (verified exhaustively for r = 11), parameter validation, `keygen`, `verify_keys` (`h0 * h = h1`) |
| [`Task3.ipynb`](Task3.ipynb) | Syndrome and decoders | syndrome, counters, **fixed-threshold** bit flipping, **adaptive-threshold** decoder (Black-Gray-Flip inspired) |
| [`Task4.ipynb`](Task4.ipynb) | Encapsulation / decapsulation | SHA-256 shared secret, full KEM round trip, checks for matching secrets, decoding failures and *wrong* secrets (must be 0) |
| [`Task5.ipynb`](Task5.ipynb) | DFR and iterations | Monte-Carlo engine with **Wilson 95% confidence intervals**, sweeps over `t`, `r`, `w`, heat maps, decoder comparison |
| [`Task6.ipynb`](Task6.ipynb) | Performance vs liboqs | fast inversion (~2 log2(r) multiplications instead of r-2), key/ciphertext sizes, timings at real **BIKE-L1** size (r = 12323, w = 142, t = 134) |
| [`Task7.ipynb`](Task7.ipynb) | Bonus: BIKE vs ML-KEM | a toy **ML-KEM** (lattice, Z_3329[X]/(X^256+1)) written from scratch, noise-margin analysis, size and speed comparison |

Data produced by the experiments:

- [`results_task5.csv`](results_task5.csv): every DFR experiment (r, w, t, trials, failures, Wilson CI, average iterations)
- [`results_task7.csv`](results_task7.csv): median timings (microseconds) for toy ML-KEM, toy BIKE, ML-KEM (liboqs) and BIKE-L1 (liboqs)

---

## Key results

- **Correctness:** the KEM produces matching shared secrets whenever decoding succeeds, and the check for *wrong* secrets stays at **0**.
- **Decoder comparison:** the adaptive threshold needs fewer iterations and fails less often than a fixed threshold. For example, at r = 227, w = 26 it decodes `t <= 5` errors with 0 failures in 1000 trials, in about 1 to 1.4 iterations on average.
- **Waterfall behaviour:** the DFR stays near zero, then rises sharply once `t` passes a limit that depends on `r` and `w`. Larger `r` (sparser error) and a suitable `w` push the cliff further out.
- **Python vs C:** at the real BIKE-L1 size, our pure-Python version is several thousand times slower than liboqs, which is expected for an educational implementation (see the log-scale plot in `Task6`).
- **BIKE vs ML-KEM:** ML-KEM works on 256 integers, BIKE on 12 323-bit polynomials. This is why BIKE has larger keys and ciphertexts and slower key generation.

---

## Getting started

### Requirements

- Python 3.9+
- `numpy`, `matplotlib`, `jupyter`
- *(optional)* [`liboqs-python`](https://github.com/open-quantum-safe/liboqs-python) for live C benchmarks. BIKE does **not** build on native Windows, so use WSL or Linux. Without it, the notebooks fall back to stored reference numbers.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook
```

### Run order

The notebooks import each other with `%run`, so keep them in the **same folder**. Each one pulls in the previous ones:

```
Task1 -> Task2 -> Task3 -> Task4 -> Task5 -> Task6 -> Task7
```

Open any notebook and **Run All**. `Task5` and `Task6` run many trials and the full-size BIKE-L1 test takes a few seconds per run, so give them a few minutes.

---

## Parameters used

| Setting | r | w | t | Purpose |
|---|---|---|---|---|
| Toy | 101 to 587 | 26 to 30 | 4 to 20 | fast experiments, DFR sweeps |
| BIKE-L1 | 12323 | 142 | 134 | real NIST level 1 size |

A value of `r` is *good* when `r` is prime and 2 has multiplicative order `r - 1` modulo `r`, which guarantees that a polynomial is invertible exactly when its weight is odd and it is not the all-ones polynomial.

---

## Disclaimer

This is an **educational** implementation. It is not constant-time, not side-channel resistant, and not meant for protecting real data. BIKE was not selected by NIST for standardization. Use a vetted library such as [liboqs](https://github.com/open-quantum-safe/liboqs) for anything real.

## References

- BIKE specification: <https://bikesuite.org>
- Open Quantum Safe / liboqs: <https://openquantumsafe.org>
- NIST FIPS 203 (ML-KEM): <https://csrc.nist.gov/pubs/fips/203/final>
- Drucker, Gueron, Kostic: *QC-MDPC decoders with several shades of gray* (Black-Gray-Flip decoding)

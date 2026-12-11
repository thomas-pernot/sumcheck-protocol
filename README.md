# DISCLAIMER
## This repository is currently undergoing an important refactorisation process

# sumcheck-protocol

A Rust implementation and benchmarking study of the **sum-check protocol** for products of
multilinear polynomials, built on [arkworks](https://github.com/arkworks-rs) over the
BLS12-381 scalar field.

The project reproduces and evaluates the prover-side optimizations of

> Q. Dao, Z. DeStefano, S. Bagad, Y. Domb, J. Thaler —
> *Speeding Up Sum-Check Proving (Extended Version)*, 2026.

in particular **small-big multiplication** (§3.1, App. B.1), **delayed reduction** (§3.3)
and the **`MultiProductEval` / small-value prover** for high-degree products (§4–5).
It compares them against a hand-written naive prover and against arkworks'
reference `ark-linear-sumcheck`.

## The problem

Given multilinear polynomials $p_1, \dots, p_d$ in $\ell$ variables, the prover convinces
the verifier that

$$\sum_{x \in \{0,1\}^\ell} \prod_{k=1}^{d} p_k(x) = C.$$

In each round the prover sends the round polynomial $s_i$ through its evaluations on
$\widehat{U}_d = \{\infty, 1, \dots, d-1\}$. The verifier recovers $s_i(0) = C_{i-1} - s_i(1)$,
then computes $C_i = s_i(r_i)$ with the "interpolation with infinity" of Lemma 2.

## Repository layout

```
src/
├── main.rs                 # runs every benchmark in sequence
├── utils.rs                # polynomial generators and helpers shared by both modules
├── naive/                  # first, hand-written implementation (d = 1, SparsePolynomial)
│   ├── protocol.rs         #   sum-check driver
│   ├── prover.rs / verifier.rs
│   └── benchmark.rs        #   naive vs arkworks vs historical small-value prover
└── improved/               # optimized implementations (AI-assisted, being studied)
    ├── protocol.rs         #   LinearTimeSC and EvalProductSV (SumcheckProtocol trait)
    ├── prover.rs           #   bookkeeping-table prover (compute_s_i, update_p_arrays)
    ├── verifier.rs         #   challenges, s_i(0) recovery, Lemma 2 interpolation, final check
    ├── engine.rs           #   MultiProductEval, multivariate extrapolation, grid folding
    ├── arithmetic.rs       #   small-big multiplication and delayed-reduction dot products
    ├── streaming.rs        #   PolynomialStream trait and in-memory MockStream
    ├── bigint_field.rs     #   StdFr2: BLS12-381 Fr in standard form, Barrett reduction
    ├── bigint_sumcheck.rs  #   LinearTimeSC over StdFr2 (vanilla / sb1 / sb_all)
    └── benchmark.rs        #   time, memory and arithmetic micro-benchmarks
graphs/                     # plots produced by plot_benchmarks.py
plot_benchmarks.py          # reads csv/*.csv and writes graphs/*.png
run_all.sh                  # benchmarks followed by plots
run_perf.sh                 # profiling with perf
```

### Protocol variants

| Variant | Location | Description |
|---|---|---|
| Naive | `naive/` | Direct evaluation over `SparsePolynomial`, d = 1 |
| `LinearTimeSC` | `improved/protocol.rs` | Linear-time prover with halving bookkeeping tables (App. C.1) |
| `LinearTimeSC::run_sb_1` | `improved/protocol.rs` | Same, with small-big multiplications in round 1 |
| `EvalProductSV` | `improved/protocol.rs` | Small-value prover: extrapolated grid over an early window of ω₁ rounds (`MultiProductEval`), then switch to `LinearTimeSC` |
| BigInt `vanilla` / `sb1` / `sb_all` | `improved/bigint_sumcheck.rs` | `LinearTimeSC` over `StdFr2` (standard form, Barrett reduction) |
| arkworks `MLSumcheck` | `ark-linear-sumcheck` 0.4 | Reference implementation |

## Building and running

Requirements:

- **Rust ≥ 1.85**, because the crate uses edition 2024;
- **Python 3** with `pandas` and `matplotlib`, for the plots.

```bash
cargo build --release
```

Run every benchmark and regenerate the plots:

```bash
./run_all.sh
```

`run_all.sh` compiles with `RUSTFLAGS="-C target-cpu=native"`, so the binary is tuned for
the local CPU (BMI2/ADX instructions for multi-precision arithmetic). A full run takes
several minutes: `MAX_VARS = 14`, d ∈ {2, 3, 4, 6, 8}.

### Benchmarks

| Benchmark (`main.rs`) | Measures | CSV output |
|---|---|---|
| `run_multiplication_ratio_benchmark` | small-big vs big-big cost, alone and batched | `multiplication_ratio_{solo,batch}.csv` |
| `run_all_sc_benchmark` | full protocol time: arkworks / LinearTimeSC / sb1 / EvalProductSV | `benchmark_3d_data.csv` |
| `bench_run_seq_vs_parallel` | EvalProductSV with and without rayon | `run_seq_vs_parallel.csv` |
| `run_all_sc_memory_benchmark` | peak heap memory (via `peak_alloc`) | `benchmark_3d_memory_data.csv` |
| `bench_bigint_vanilla_vs_sb` / `bench_bigint_memory` | BigInt protocol, time and memory | `bigint_vanilla_vs_sb.csv`, `bigint_memory.csv` |
| `bench_mul_bb_vs_arkworks` | `StdFr2` Barrett vs arkworks Montgomery multiplication | `mul_bb_vs_arkworks.csv` |
| `bench_barrett_variants` | two experimental Barrett variants | `barrett_variants.csv` |
| `bench_naive_vs_arkworks_vs_optimized` | d = 1: naive vs arkworks vs historical small-value prover | `naive_vs_arkworks_vs_optimized.csv` |

## Status and known issues

This is a research prototype. Known limitations:

- **No automated tests.** `cargo test` runs 0 tests: the only test module, in
  `naive/protocol.rs`, is commented out. Correctness is currently checked by `assert`s
  inside the benchmarks.
- **Bug for d = 1 in `BigIntVerifier::compute_s_i_0`.** It returns `c − s(∞)` instead of
  `(c − s(∞)) / 2`, so honest proofs are rejected when d = 1. The benchmarks only use
  d ≥ 2, so they are not affected.
- **`EvalProductSV::run_sb_1` is a placeholder** that always returns `true`.
- **Montgomery round-trips in `arithmetic.rs`.** `small_big_mul_raw` and the
  delayed-reduction dot product convert operands out of Montgomery form (`into_bigint`)
  and back (`Fr::new`, a full multiplication by R²) on each call. The paper instead
  multiplies the Montgomery limbs directly by the small integer, then applies a
  single-pass Barrett reduction for N+1 limbs (App. B.1, Procedure 6). The result stays
  in Montgomery form. Implementing this is the next planned step: it may explain why
  the small-big speedup was not observed with arkworks' `Fr`.
- **In result, this entire repository is currently undergoing an important refactorisation**

## License

No license has been chosen yet.

# `spur-bootstrap` — Stage-0 Rust Seed Compiler

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

> **For normal Spur development, installs, and packages, go to [`Spur-lang/spur`](https://github.com/Spur-lang/spur)** ([spur-lang.org](https://spur-lang.org)).

`spur-bootstrap` is the frozen **Stage-0 Rust seed compiler** (`sal-cli`) used for reproducible, source-only cold bootstrapping of the self-hosted Spur compiler ([`Spur-lang/spur`](https://github.com/Spur-lang/spur)). It accepts both **`.spur`** and historical **`.sal`** source files.

## Try It in 30 Seconds

Requires stable Rust (`cargo`):

```bash
git clone https://github.com/Spur-lang/spur-bootstrap.git && cd spur-bootstrap

# Build the Stage-0 compiler binary
cargo build --release -p sal-cli

# Smoke-test directly on a .spur or .sal program
./target/release/sal-cli run examples/bank.sal transferDemo 1000 250
./target/release/sal-cli test --stdlib=stdlib examples/pqc_vault.sal
```

## Cold-Bootstrapping `Spur-lang/spur`

Use a compiled Stage-0 / seed compiler to bootstrap Stage-1 (`spur3`) and verify byte-identical fixed-point self-compilation (`build/spur3 == build/spur4`):

```bash
git clone https://github.com/Spur-lang/spur.git && cd spur

# Self-host from a seed binary and verify deterministic fixed point
bash tests/bootstrap/bootstrap.sh --seed /path/to/spur3
```

See [`Spur-lang/spur/tests/bootstrap/README.md`](https://github.com/Spur-lang/spur/blob/main/tests/bootstrap/README.md) for full Stage-0 → Stage-1 → Stage-2 fixed-point details, sharded LLVM emission, and determinism checks.

## One Language, 10 Targets

The Stage-0 Rust compiler supports native JIT/LLVM, WASM, C11, Rust, Swift 6, Kotlin, JS, WGSL, and IEC 61131-3 ST (historical Stage-0 archive; active development continues in [`Spur-lang/spur`](https://github.com/Spur-lang/spur)):

- `crates/`: Stage-0 Rust compiler (`sal-cli`, `sal-core`, `sal-mir`, `sal-codegen`, `sal-emit`, `sal-native`, `sal-prove`, `sal-prop`, `sal-stdlib-ffi`, `sal-sace`, `sal-burnin`).
- `stdlib/` & `examples/`: Stage-0 standard library and reference examples.
- `proofs/` & `models/`: Historical Lean 4 formal proofs (0 `sorry`, 0 custom axioms) and Quint models (see `docs/explanation/FORMAL_VERIFICATION.md` and [docs/README.md](docs/README.md)).

## 6-Repo Spur Ecosystem

| Repository | Scope |
| --- | --- |
| [**`Spur-lang/spur`**](https://github.com/Spur-lang/spur) | **Start here** — Self-hosted compiler (`spur` / `spur3`), `spur-pkg`, lean core stdlib, pure-Spur runtime, proofs |
| [**`Spur-lang/spur-packages`**](https://github.com/Spur-lang/spur-packages) | 10 official packages (`csv`, `sqlite`, `toml`, `compress`, `archive`, `http2`, `ws`, `dns`, `tls_pq`, `audio`) |
| [**`Spur-lang/spur-gfx`**](https://github.com/Spur-lang/spur-gfx) | 2D/3D GPU engine, live Metal 3 / Vulkan 1.3 / WebGPU bindings, zero-JSPI `spur-web` browser runtime |
| [**`Spur-lang/spur-ui`**](https://github.com/Spur-lang/spur-ui) | Cross-platform Web / Desktop / Mobile UI router and deterministic iOS/Android `spur-mobile` bundlers |
| [**`Spur-lang/spur-ai`**](https://github.com/Spur-lang/spur-ai) | Pure-Spur LLM SDK (`spur::ai`) and n-dimensional tensor compute & autograd (`spur::tensor`) |
| [**`Spur-lang/spur-bootstrap`**](https://github.com/Spur-lang/spur-bootstrap) | **This repo** — Frozen Stage-0 Rust seed compiler for reproducible cold bootstrap (accepts `.spur` & `.sal`) |

## License

[MIT](./LICENSE)

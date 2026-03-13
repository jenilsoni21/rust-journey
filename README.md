# 🦀 Rust Journey — Zero to Industry Level

A structured, self-paced Rust course tracking every step from beginner
to production-grade blockchain security engineering.

## Repository Structure

```
rust-journey/
├── phase-1/   # Rust Foundations         (files 01–08)
├── phase-2/   # Intermediate Rust        (files 09–18)
├── phase-3/   # Systems Programming      (files 19–28)
├── phase-4/   # Security & Cryptography  (files 29–38)
├── phase-5/   # Blockchain Implementation (files 39–50)
└── .github/
    └── workflows/
        └── ci.yml  # Runs cargo test + cargo-audit on every push
```

## Phase Branches

| Branch    | Topics                                    | Files   |
|-----------|-------------------------------------------|---------|
| `phase-1` | Variables, Ownership, Borrowing, Lifetimes, Structs, Enums, Pattern Matching, Modules | 01–08 |
| `phase-2` | Traits, Generics, Closures, Iterators, Error Handling, Collections, Smart Pointers | 09–18 |
| `phase-3` | Concurrency, Async/Await, Unsafe, FFI, Memory Layout, Atomics, Macros | 19–28 |
| `phase-4` | Crypto, Constant-time, Secure Memory, Fuzzing, Supply Chain Security | 29–38 |
| `phase-5` | Blockchain Node (Capstone Project) | 39–50 |

## How to Use This Repo

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/rust-journey.git
cd rust-journey

# Work on a phase
git checkout phase-1

# Run any file
rustc phase-1/01_variables.rs -o variables && ./variables

# Or create a Cargo project per phase
cd phase-1
cargo init
# Copy file contents into src/main.rs
cargo run
```

## Commit Convention

```
feat(phase-1): 01_variables - core type system and mutability
feat(phase-1): 02_ownership - move semantics and memory model
...
feat(phase-5): 50_blockchain_node - full secure node capstone
```

## Capstone Project — RustChain

A secure, auditable blockchain node built entirely in Rust:
- PoW consensus with adjustable difficulty
- ECDSA transaction signing (`k256` crate)
- P2P networking via `libp2p`
- HD wallet with BIP-32 derivation
- Merkle proof generation and verification
- Built-in fuzzing targets for all critical paths
- `cargo-audit` CI pipeline, zero `unsafe` in core logic

## Progress

- [x] Phase 1 — Foundations
- [ ] Phase 2 — Intermediate
- [ ] Phase 3 — Systems
- [ ] Phase 4 — Security
- [ ] Phase 5 — Blockchain Capstone
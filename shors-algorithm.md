# Shor's Algorithm and Why ECDSA Is Vulnerable

Shor's algorithm is a quantum algorithm published by Peter Shor in 1994 that solves the **integer factorisation** and **discrete logarithm** problems in polynomial time. Both problems underpin the security of RSA, ECDSA, and Ed25519 — the signature schemes used by almost every blockchain today.

## The classical assumption

ECDSA security relies on the **elliptic curve discrete logarithm problem (ECDLP)**:

> Given points `G` and `Q = k·G` on an elliptic curve, find the integer `k`.

Classically, the best known algorithms (Pollard's rho, baby-step giant-step) solve ECDLP in `O(√n)` time where `n` is the group order. For secp256k1 (used by Bitcoin and Ethereum), `n ≈ 2^256`, so `√n ≈ 2^128` operations — computationally infeasible.

## What Shor's algorithm changes

Shor's algorithm solves ECDLP in `O((log n)^3)` time on a quantum computer — polynomial, not exponential. For secp256k1, this means:

- Classical security: `~2^128` operations (infeasible)
- Quantum security: `~(256)^3 ≈ 16 million` operations (feasible on a CRQC)

A cryptographically relevant quantum computer (CRQC) with sufficient qubits and error correction could derive a Bitcoin private key from its public key in hours.

## Why blockchain addresses are at risk

### Addresses that have spent funds

When you send a transaction from a Bitcoin or Ethereum address, your **public key is revealed in the transaction signature**. It stays on-chain forever. Anyone with a CRQC can use it to derive your private key and drain your address.

This affects:
- Every Ethereum address that has ever sent a transaction
- Every Bitcoin P2PKH address that has ever spent
- All Solana, Cardano, and other Ed25519 chains

### P2PK addresses (Satoshi's coins)

Bitcoin's original address format (P2PK) embeds the public key **directly in the output script** — no transaction required to expose it. Satoshi's early mining rewards (~1M BTC) are in this format.

A CRQC could target these coins immediately, without waiting for the owner to transact.

## The timeline question

How many qubits does a CRQC need to break secp256k1?

Estimates vary by error correction assumptions:

| Study | Logical qubits needed | Timeline estimate |
|-------|----------------------|------------------|
| Webber et al. (2022) | ~317 logical (millions physical) | 2030s–2040s |
| Google/IBM roadmaps | ~4000 physical noise-free | 2030s |
| NIST PQC rationale | — | "Harvest now, decrypt later" threat active today |

"Harvest now, decrypt later" means adversaries may be collecting encrypted data and blockchain keys today, intending to decrypt them once CRQCs exist.

**Further reading:**
- [Q-Day: what happens when quantum breaks Bitcoin](https://www.quanchain.ai/blog/q-day-what-happens-when-quantum-breaks-bitcoin)
- [Google's 2030 quantum deadline for crypto](https://www.quanchain.ai/blog/google-2030-quantum-deadline-crypto)
- [Trump's quantum executive orders and the 2031 deadline](https://www.quanchain.ai/blog/trump-quantum-executive-orders-bitcoin-2031)

## What quantum-resistant signatures look like

Post-quantum signature schemes replace ECDLP-based security with problems that have no known quantum speedup:

| Scheme | Hard problem | NIST standard |
|--------|-------------|---------------|
| Dilithium (ML-DSA) | Module-LWE / Module-SIS | FIPS 204 |
| SPHINCS+ (SLH-DSA) | Hash function security | FIPS 205 |
| FALCON | NTRU lattice | FIPS 206 (forthcoming) |

## References

- [Shor's algorithm (1994)](https://arxiv.org/abs/quant-ph/9508027)
- [Webber et al. qubit estimate (2022)](https://arxiv.org/abs/2206.00843)
- [NIST PQC rationale](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [QuanChain: Shor's algorithm and elliptic curve cryptography](https://www.quanchain.ai/blog/shors-algorithm-explained)

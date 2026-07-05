# CRYSTALS-Dilithium / ML-DSA (FIPS 204) Explained

CRYSTALS-Dilithium is the NIST-standardised post-quantum digital signature algorithm, published as **FIPS 204** in August 2024. It is the primary replacement for ECDSA and Ed25519 in systems that need to remain secure against quantum computers.

## What problem it solves

ECDSA and Ed25519 security rests on the hardness of the elliptic curve discrete logarithm problem (ECDLP). Shor's algorithm, running on a cryptographically relevant quantum computer (CRQC), solves ECDLP in polynomial time — meaning any public key exposed on-chain can be used to derive the corresponding private key.

Dilithium's security rests on the hardness of the **Module Learning With Errors (MLWE)** and **Module Short Integer Solution (MSIS)** problems. No known quantum algorithm solves these efficiently.

## Security levels

FIPS 204 defines three parameter sets:

| Level | Name | NIST Security Level | Public key | Signature | Private key |
|-------|------|---------------------|-----------|-----------|-------------|
| 2 | ML-DSA-44 | II (AES-128 equivalent) | 1312 bytes | 2420 bytes | 2528 bytes |
| 3 | ML-DSA-65 | III (AES-192 equivalent) | 1952 bytes | 3293 bytes | 4000 bytes |
| 5 | ML-DSA-87 | V (AES-256 equivalent) | 2592 bytes | 4595 bytes | 4864 bytes |

For context: an ECDSA signature is **64 bytes**. A Dilithium5 signature is **4595 bytes** — 72× larger.

## How signing works (simplified)

Dilithium uses a **Fiat-Shamir with aborts** construction:

1. **KeyGen**: Sample secret vectors `s1`, `s2` from a small distribution over module lattice. Public key `A·s1 + s2 = t`.
2. **Sign**: Sample random `y`, compute `w = A·y`. Hash `(message, w)` to get challenge `c`. Compute `z = y + c·s1`. Abort and retry if `z` or `c·s2` leaks information about the secret. Output `(z, h)`.
3. **Verify**: Recompute `w' = A·z - c·t`. Check that `w'` matches the hint `h` and that `z` is short enough.

The abort step is why Dilithium is safe even if the same key signs many messages — no secret information leaks across signatures.

## Is ML-DSA the same as CRYSTALS-Dilithium?

Yes. NIST renamed the algorithm during standardisation:

- **CRYSTALS-Dilithium** = the submission name from the competition
- **ML-DSA** = the standardised name in FIPS 204
- **Dilithium2/3/5** → **ML-DSA-44/65/87** (parameter sets)

The underlying algorithm is identical. Systems that implement CRYSTALS-Dilithium are implementing ML-DSA.

[→ QuanChain article: ML-DSA vs CRYSTALS-Dilithium](https://www.quanchain.ai/blog/ml-dsa-vs-crystals-dilithium-same-thing)

## The blockchain throughput problem

Replacing ECDSA with Dilithium naively creates a signature overhead problem:

- **ECDSA**: 64-byte signature, ~250 byte average transaction
- **Dilithium2**: 2420-byte signature → average transaction grows ~10×
- **Dilithium5**: 4595-byte signature → average transaction grows ~18×

For a blockchain targeting 200,000+ TPS, this means either:
- Larger blocks (increases orphan rate and node hardware requirements)
- Lower TPS (defeats the purpose)
- Architectural changes that absorb the overhead (the correct approach)

[→ How QuanChain solves this: Three-Channel Architecture + 70% data compression](https://www.quanchain.ai/technology)

## References

- [FIPS 204 (official)](https://csrc.nist.gov/pubs/fips/204/final)
- [CRYSTALS-Dilithium specification](https://pq-crystals.org/dilithium/data/dilithium-specification-round3-20210208.pdf)
- [QuanChain: CRYSTALS-Dilithium explained](https://www.quanchain.ai/blog/crystals-dilithium-explained)

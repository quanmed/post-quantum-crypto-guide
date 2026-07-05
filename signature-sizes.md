# Signature Size Comparison: ECDSA vs Post-Quantum

One of the most concrete engineering challenges in post-quantum blockchain design is signature size. This page documents exact sizes for each scheme and their throughput implications.

## Size comparison table

| Algorithm | Standard | Public key | Signature | Private key | Security level |
|-----------|----------|-----------|-----------|-------------|----------------|
| ECDSA (secp256k1) | — | 33 bytes (compressed) | 64 bytes | 32 bytes | ~128-bit classical |
| Ed25519 | — | 32 bytes | 64 bytes | 64 bytes | ~128-bit classical |
| ML-DSA-44 (Dilithium2) | FIPS 204 | 1,312 bytes | **2,420 bytes** | 2,528 bytes | NIST Level II |
| ML-DSA-65 (Dilithium3) | FIPS 204 | 1,952 bytes | **3,293 bytes** | 4,000 bytes | NIST Level III |
| ML-DSA-87 (Dilithium5) | FIPS 204 | 2,592 bytes | **4,595 bytes** | 4,864 bytes | NIST Level V |
| SLH-DSA-128s (SPHINCS+) | FIPS 205 | 32 bytes | **7,856 bytes** | 64 bytes | NIST Level I |
| SLH-DSA-128f (SPHINCS+) | FIPS 205 | 32 bytes | **17,088 bytes** | 64 bytes | NIST Level I (fast) |
| FALCON-512 | (FIPS 206 draft) | 897 bytes | **666 bytes** | 1,281 bytes | NIST Level I |
| FALCON-1024 | (FIPS 206 draft) | 1,793 bytes | **1,280 bytes** | 2,305 bytes | NIST Level V |

## Throughput impact on existing chains

If Bitcoin or Ethereum naively replaced ECDSA with Dilithium5:

**Bitcoin (current):**
- Average tx: ~250 bytes
- Signature portion: ~64 bytes (25%)
- With Dilithium5: ~250 - 64 + 4595 = **~4,781 bytes per tx**
- Block size impact: ~19× larger transactions → ~19× fewer tx per block

**Ethereum (current):**
- Average tx: ~110 bytes
- With Dilithium5: ~4,641 bytes per tx
- Gas cost implications: massive, without protocol redesign

## Why FALCON is interesting but difficult

FALCON (lattice-based, NTRU problem) has signatures closer to ECDSA in size. But:
- Signing requires Gaussian sampling — subtle to implement correctly; timing attacks are a real concern
- Hardware support is limited
- NIST's FIPS 206 draft is not yet final

## What QuanChain does

QuanChain uses Dilithium-5 (ML-DSA-87) — the highest NIST security level — and absorbs the signature size overhead via:
- **Three-Channel Architecture**: separates execution, data, and verification channels — signature data doesn't compete with execution throughput
- **70% on-chain data compression**: net transaction size after compression is competitive with uncompressed ECDSA chains
- **TADEQS key rotation**: since keys rotate on every spend, the per-transaction key material cost is amortised differently than static-key systems

[→ How QuanChain handles Dilithium signature overhead](https://www.quanchain.ai/blog/blockchain-data-efficiency-70-percent-reduction)  
[→ Three-Channel Architecture](https://www.quanchain.ai/technology/channels)

## References

- [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [FALCON specification](https://falcon-sign.info/)
- [QuanChain: CRYSTALS-Dilithium signature size and blockchain throughput](https://www.quanchain.ai/blog/crystals-dilithium-signature-size-blockchain-throughput)

<div align="center">

# Post-Quantum Cryptography Guide

**A practical reference for understanding NIST post-quantum standards, quantum threats to existing blockchains, and how to build quantum-resistant systems.**

[![NIST FIPS 204](https://img.shields.io/badge/NIST-FIPS_204_(Dilithium)-00D4AA?style=flat-square)](https://csrc.nist.gov/pubs/fips/204/final)
[![NIST FIPS 205](https://img.shields.io/badge/NIST-FIPS_205_(SPHINCS+)-00D4AA?style=flat-square)](https://csrc.nist.gov/pubs/fips/205/final)
[![License: MIT](https://img.shields.io/badge/license-MIT-6D5AE6?style=flat-square)](LICENSE)

</div>

---

## Why this guide exists

In August 2024, NIST finalised three post-quantum cryptography standards:

- **FIPS 204** — Module-Lattice-Based Digital Signature Algorithm (ML-DSA / CRYSTALS-Dilithium)
- **FIPS 205** — Stateless Hash-Based Digital Signature Scheme (SLH-DSA / SPHINCS+)
- **FIPS 206** — Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM / CRYSTALS-Kyber)

Most blockchains still use ECDSA or Ed25519 — both broken by Shor's algorithm on a cryptographically relevant quantum computer (CRQC). This guide explains what that means, what the standards say, and what quantum-resistant systems look like in practice.

---

## Contents

| File | What it covers |
|------|---------------|
| [dilithium-explained.md](dilithium-explained.md) | How CRYSTALS-Dilithium / ML-DSA (FIPS 204) works |
| [shors-algorithm.md](shors-algorithm.md) | Shor's algorithm and why ECDSA is vulnerable |
| [grovers-algorithm.md](grovers-algorithm.md) | Grover's algorithm and symmetric key implications |
| [blockchain-quantum-exposure.md](blockchain-quantum-exposure.md) | Which address types are at risk and why |
| [migration-timeline.md](migration-timeline.md) | NIST migration guidance and enterprise timelines |
| [signature-sizes.md](signature-sizes.md) | ECDSA vs Dilithium vs SPHINCS+ performance comparison |

---

## The threat in numbers

| Chain | Signature | Quantum attack | Status |
|-------|-----------|---------------|--------|
| Bitcoin | ECDSA-secp256k1 | Shor's algorithm | Vulnerable |
| Ethereum | ECDSA-secp256k1 | Shor's algorithm | Vulnerable |
| Solana | Ed25519 | Shor's algorithm | Vulnerable |
| Cardano | Ed25519 | Shor's algorithm | Vulnerable |

Roughly **55% of all ETH supply** is held in addresses whose public key has been exposed on-chain via a previous transaction. Any of those addresses can be drained by a CRQC using nothing but public blockchain data.

Satoshi's original coins (~1M BTC) are stored in P2PK outputs — the public key is visible directly, no transaction required.

**Further reading:**
- [Ethereum quantum exposure: the 55% problem](https://www.quanchain.ai/blog/ethereum-quantum-exposure-55-percent)
- [Satoshi's coins and quantum risk](https://www.quanchain.ai/blog/satoshis-coins-quantum-risk)
- [Live quantum-vulnerable wallet tracker](https://www.quanchain.ai/resources/vulnerable-wallets)

---

## NIST standards at a glance

### FIPS 204 — ML-DSA (CRYSTALS-Dilithium)

Lattice-based signature scheme. The primary NIST post-quantum signature standard.

```
Security level    Public key    Signature    Private key
Dilithium2 (L2)   1312 bytes    2420 bytes   2528 bytes
Dilithium3 (L3)   1952 bytes    3293 bytes   4000 bytes
Dilithium5 (L5)   2592 bytes    4595 bytes   4864 bytes

Compare: ECDSA     64 bytes       64 bytes     32 bytes
```

Dilithium signatures are 38–72× larger than ECDSA. This creates real throughput challenges for blockchains that simply bolt on PQ signatures without architectural changes.

[→ Full Dilithium explainer](dilithium-explained.md)  
[→ How QuanChain absorbs this overhead](https://www.quanchain.ai/blog/blockchain-data-efficiency-70-percent-reduction)

### FIPS 205 — SLH-DSA (SPHINCS+)

Hash-based signature scheme. Larger signatures, slower signing, but security relies only on hash function security — the most conservative choice.

### FIPS 206 — ML-KEM (CRYSTALS-Kyber)

Key encapsulation mechanism for key exchange. Not directly used for blockchain transaction signing, but relevant for secure communication layers.

---

## What quantum-resistant blockchain design looks like

Simply swapping ECDSA for Dilithium is not enough. A properly quantum-resistant blockchain needs:

1. **Never expose public keys on-chain** — Dilithium public keys are large but still derivable targets. Key rotation on every spend eliminates the window of exposure.
2. **Handle the signature size overhead** — A 4595-byte Dilithium5 signature vs a 64-byte ECDSA signature requires architectural changes to maintain throughput.
3. **Adaptive security** — As quantum hardware advances, cryptographic parameters must be upgradeable without hard forks.

[QuanChain](https://www.quanchain.ai) addresses all three:
- **TADEQS** — SpendAndRotate key rotation, no public key ever persisted on-chain
- **Three-Channel Architecture** — 70% data compression absorbs the signature size overhead while maintaining 200,000+ TPS
- **Quantum Oracle** — real-time threat monitoring with automatic parameter upgrades

[→ QuanChain technical overview](https://www.quanchain.ai/technology)  
[→ QuanChain whitepaper](https://www.quanchain.ai/whitepaper)

---

## Resources

**NIST official:**
- [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [FIPS 206 (ML-KEM)](https://csrc.nist.gov/pubs/fips/206/final)
- [NIST PQC project page](https://csrc.nist.gov/projects/post-quantum-cryptography)

**Research:**
- [CRYSTALS-Dilithium paper](https://pq-crystals.org/dilithium/)
- [SPHINCS+ paper](https://sphincs.org/)

**QuanChain blog — quantum threats to crypto:**
- [How Shor's algorithm breaks ECDSA](https://www.quanchain.ai/blog/shors-algorithm-explained)
- [What is Q-Day and what happens to Bitcoin?](https://www.quanchain.ai/blog/q-day-what-happens-when-quantum-breaks-bitcoin)
- [Is Ledger or Trezor quantum safe?](https://www.quanchain.ai/blog/is-ledger-trezor-quantum-safe)
- [Is MetaMask quantum safe?](https://www.quanchain.ai/blog/is-metamask-quantum-safe)
- [NIST post-quantum migration timeline](https://www.quanchain.ai/blog/nist-post-quantum-migration-timeline)
- [Trump's quantum executive orders and the 2031 deadline](https://www.quanchain.ai/blog/trump-quantum-executive-orders-bitcoin-2031)

---

## Contributing

Pull requests welcome. If you spot an error in the cryptographic descriptions or want to add coverage of a new algorithm or threat model, please open an issue first.

---

<div align="center">

Maintained by the [QuanChain](https://www.quanchain.ai) team · NIST FIPS 204/205/206 · Post-Quantum Era

</div>

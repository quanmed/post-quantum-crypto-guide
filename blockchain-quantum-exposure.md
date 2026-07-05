# Blockchain Quantum Exposure: Which Address Types Are at Risk

Not all blockchain addresses carry the same quantum risk. The exposure depends on whether and how the public key has been revealed on-chain.

## Bitcoin exposure categories

### P2PK (Pay-to-Public-Key) — HIGH RISK
Public key is embedded directly in the output script. No transaction needed to expose it.
- Satoshi's early mining rewards (~1M BTC) are in this format
- Attacks possible immediately on a CRQC

### P2PKH (Pay-to-Public-Key-Hash) — CONDITIONAL RISK
Public key is hidden behind a hash until the address spends. After the first spend, the public key is exposed in the input script — permanently on-chain.
- "Reused" P2PKH addresses (spent at least once) are fully exposed
- "Virgin" P2PKH addresses (received but never spent) are safer — but spending them reveals the key

### P2SH, P2WPKH, P2WSH — CONDITIONAL RISK
Same conditional exposure pattern as P2PKH. Spending reveals the public key or script.

### Ethereum / EVM chains
Every Ethereum address that has ever sent a transaction has its public key on-chain in the transaction's `v, r, s` signature fields. ECDSA public key recovery means the full public key is derivable from any signed transaction.

**~55% of all ETH supply** is in addresses that have already sent transactions — meaning the public keys are already exposed.

[→ Full analysis: Ethereum quantum exposure](https://www.quanchain.ai/blog/ethereum-quantum-exposure-55-percent)

## Risk summary table

| Address type | Key exposed? | Quantum risk | Notes |
|-------------|-------------|--------------|-------|
| BTC P2PK | Always | Immediate | Satoshi coins, early mining |
| BTC P2PKH (spent) | Yes | High | Key in input scriptSig |
| BTC P2PKH (unspent) | No | Low (for now) | Exposed on first spend |
| BTC P2WPKH (spent) | Yes | High | Key in witness |
| ETH (any sent tx) | Yes | High | Key recoverable from ECDSA sig |
| ETH (receive-only) | No | Low (for now) | Exposed on first send |
| SOL (any tx) | Yes | High | Ed25519 public key in tx |

## Live exposure data

[QuanChain's vulnerable wallet tracker](https://www.quanchain.ai/resources/vulnerable-wallets) shows live on-chain data for quantum-exposed addresses and their total value across Bitcoin and Ethereum.

## What quantum-resistant wallets do differently

A properly quantum-resistant wallet system must:

1. **Never publish a public key** — use key-derivation schemes where the on-chain identifier is a hash, and the public key is only revealed for verification, then immediately rotated
2. **Rotate keys on every spend** — so even if a public key is momentarily visible, it is immediately replaced
3. **Use post-quantum signature algorithms** — Dilithium (FIPS 204) instead of ECDSA

[QuanChain's TADEQS architecture](https://www.quanchain.ai/technology/tadeqs) implements all three: SpendAndRotate ensures no public key persists on-chain longer than a single block confirmation.

## References

- [QuanChain: live vulnerable wallet tracker](https://www.quanchain.ai/resources/vulnerable-wallets)
- [P2PK vs P2PKH quantum exposure](https://www.quanchain.ai/blog/p2pk-vs-p2pkh-quantum-exposure)
- [Satoshi's coins and quantum risk](https://www.quanchain.ai/blog/satoshis-coins-quantum-risk)

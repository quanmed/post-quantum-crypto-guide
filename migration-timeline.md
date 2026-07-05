# Post-Quantum Migration Timeline

NIST and major governments have published concrete deadlines for migrating to post-quantum cryptography. This page tracks the key dates and what they mean for blockchain systems.

## Official deadlines

| Body | Deadline | Requirement |
|------|----------|-------------|
| NIST (SP 800-131A rev 3 draft) | 2030 | Deprecate RSA, ECDSA, DH in federal systems |
| NIST | 2035 | Disallow RSA, ECDSA, DH entirely in federal systems |
| NSA CNSA 2.0 | 2030 | Software/firmware signatures must use ML-DSA or SLH-DSA |
| NSA CNSA 2.0 | 2033 | All national security systems must be PQ-ready |
| White House (NSM-10, 2022) | 2035 | Federal civilian agencies migrate to PQC |
| Trump Executive Order (2025) | 2031 | Critical infrastructure cryptography migration |
| EU NIS2 Directive | 2026–2030 | Critical sector organisations begin PQC transition |

## What this means for blockchain

Unlike enterprise software, public blockchains cannot be patched with a server restart. Migration requires:

1. **Protocol upgrade** — new transaction format supporting PQ signatures
2. **Wallet migration** — all users must move funds to new PQ-safe addresses
3. **Network consensus** — miners/validators must agree to the new rules
4. **Address format change** — existing addresses may need to be deprecated

Bitcoin, Ethereum, and other major chains have no published roadmap for completing this before 2030.

## The "harvest now, decrypt later" problem

Even if a CRQC does not exist today, adversaries can collect signed transactions now and decrypt them later. For blockchain:
- Transaction signatures are permanent and public
- There is no forward secrecy — a key broken in 2035 breaks every past transaction signed with it
- **The 2030 deadline means migration must start now**, not when CRQCs appear

## Enterprise migration cost and timeline

For enterprises holding crypto assets or building on blockchain infrastructure:

| Phase | Duration | Actions |
|-------|----------|---------|
| Audit | 3–6 months | Inventory all cryptographic assets and dependencies |
| Planning | 3–6 months | Map migration path, identify PQ-ready vendors |
| Implementation | 12–24 months | Migrate systems, test PQ integrations |
| Verification | 6–12 months | Security audit, compliance certification |

**Total: 2–4 years for a large enterprise.**

[→ Full enterprise migration cost and timeline analysis](https://www.quanchain.ai/blog/post-quantum-migration-cost-timeline-enterprise)

## Chains with a post-quantum migration plan

| Chain | Plan status |
|-------|------------|
| Bitcoin | No published roadmap |
| Ethereum | EIP discussion stage, no timeline |
| QuanChain | Quantum-resistant from genesis — no migration required |

## References

- [NIST SP 800-131A rev 3 (draft)](https://csrc.nist.gov/publications/detail/sp/800-131a/rev-3/draft)
- [NSA CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF)
- [NSM-10 (White House, 2022)](https://www.whitehouse.gov/briefing-room/presidential-actions/2022/05/04/national-security-memorandum-on-promoting-united-states-leadership-in-quantum-computing-while-mitigating-risks-to-vulnerable-cryptographic-systems/)
- [QuanChain: NIST post-quantum migration timeline](https://www.quanchain.ai/blog/nist-post-quantum-migration-timeline)
- [QuanChain: Trump quantum executive orders](https://www.quanchain.ai/blog/trump-quantum-executive-orders-bitcoin-2031)

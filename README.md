# Zano Zarcanum Staking & Yield Simulator

**Zano Zarcanum Staking Simulator** is an open-source, client-side yield estimator, block discovery probability calculator, and UTXO split planner built for Zano's **Zarcanum** Proof-of-Stake consensus.

Zarcanum is the world's first Proof-of-Stake scheme with **hidden amounts**—leveraging Pedersen commitments and Bulletproofs+ so stakers can validate blocks and earn rewards without revealing their wallet balances on-chain.

## Key Features

- **Dynamic APY & APR Modeling:** Computes expected returns from Zano's hybrid PoW/PoS issuance (~720 Zarcanum PoS blocks/day at 1 ZANO per block) relative to total active network stake.
- **Poisson Block Discovery Estimator:** Calculates mean time between solo blocks and the statistical probability of finding at least one block within 24 hours, 7 days, and 30 days ($P(X \ge 1) = 1 - e^{-\lambda}$).
- **Solo vs. Pool Staking Comparison:** Compares zero-fee solo staking against configurable pool staking fees across daily, weekly, monthly, and yearly horizons.
- **UTXO Split Optimizer:** Recommends optimal UTXO splitting counts so a single winning output undergoing maturity cooldown does not pause your remaining staking weight.
- **Zero-Backend Architecture:** 100% self-contained HTML, CSS, and JavaScript with zero external dependencies.

## License

Released under the [MIT License](LICENSE).

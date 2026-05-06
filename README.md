# Arclend
What we're building A private lending &amp; borrowing protocol on Solana where:  Users can deposit collateral and borrow against it Their LTV, health factor, and borrow amounts are never visible onchain Liquidations can still happen but only provably, without exposing position details.
Layer 1 Frontend (Browser)
The React/HTML app users interact with. Connects to Phantom wallet, lets users supply and borrow, shows their positions. This is mostly done.
Layer 2 Solana Anchor Program (On-chain)
The smart contract that holds actual tokens in a vault, stores encrypted position commitments, and enforces rules. It never sees raw LTV values only ciphertexts and proof hashes.
Layer 3 Arcium MXE (Off-chain encrypted compute)
This is where the sensitive math happens LTV calculation, health factor checks, interest accrual, liquidation eligibility. It runs inside an encrypted environment and returns a ZK proof back to the Solana program.

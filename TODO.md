# lemma-wallet-ext — Browser Wallet TODO

> Chrome extension wallet with safety score display

## Core Wallet
- [ ] Account management (create, import, multiple accounts)
- [ ] Key storage (encrypted, hardware-backed where available)
- [ ] Send LEM and tokens
- [ ] Receive (show address, QR code)
- [ ] Transaction history
- [ ] Network switching (mainnet, testnet, local)

## dApp Connection
- [ ] Injected provider (window.lemma)
- [ ] Connect to dApps
- [ ] Transaction signing with clear previews
- [ ] Transaction simulation before signing

## Lemma-Specific Features
- [ ] Safety score display — show score BEFORE signing any token interaction
- [ ] Approval manager — see all active approvals, expiry, one-click revoke
- [ ] Scam warnings — low safety score = warning before TX
- [ ] Account abstraction UI:
  - [ ] Social recovery setup (trusted guardians)
  - [ ] Session keys (temporary, scoped permissions for dApps)
  - [ ] Gas sponsorship (transact without holding LEM)
  - [ ] Signature scheme upgrade (Ed25519 → Dilithium)
  - [ ] Spending limits (daily/per-tx)

## UI
- [ ] Popup UI (React)
- [ ] Onboarding flow (create/import wallet)
- [ ] Settings page
- [ ] Dark/light theme

## Security
- [ ] Keys never leave device
- [ ] Phishing protection (verified dApp registry)
- [ ] Clear TX simulation before signing

## Publishing
- [ ] Chrome Web Store listing
- [ ] Firefox Add-ons listing

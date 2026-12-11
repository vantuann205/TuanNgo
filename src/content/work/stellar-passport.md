---
title: Stellar Passport Voucher
publishDate: 2026-12-01 00:00:00
img: /assets/work/stellar-passport.jpg
img_alt: PassportPerks landing page for Stellar Passport vouchers
featured: true
description: |
  PassportPerks — on-chain vouchers for verified Stellar Passport builders, with passkey wallets and campaign escrow.
tags:
  - Stellar
  - Next.js
  - Passkey
---

Live dApp: [PassportPerks](https://stellar-passport-voucher.vercel.app)

Issuers fund a campaign. Trustless Work-style escrow holds the budget. Builders with a Stellar Passport score, hackathon badge, and verified GitHub can claim a voucher, then redeem it once into a passkey smart wallet on Stellar testnet. No browser-extension wallet.

- Next.js UI: campaigns, claim, wallet, redeem
- Passkey Kit deploys a Soroban smart wallet (fingerprint, Face ID, or PIN)
- Campaigns, vouchers, and payout balances in Neon
- Relayer pays testnet deploy fees

Demo limit: the wallet contract is real on testnet; campaign USDC stays in Neon rather than locked on-chain.

Github: [vantuann205/stellar-passport-voucher](https://github.com/vantuann205/stellar-passport-voucher)

# CoolWallet Pro Review: What a $149 Bluetooth Card Wallet Gets Right — and Where It Asks You to Trust It

The CoolWallet Pro is a hardware wallet the size and weight of a credit card — 85.6 × 54 × 0.8 mm, 6 grams — that pairs with your phone over encrypted Bluetooth and puts a tiny e-paper screen and a confirm button on the card itself. It costs **$149**, supports 35+ blockchains and over 12,000 custom tokens, and is made by CoolBitX, a Taiwanese blockchain security company founded in 2014. All CoolWallet hardware is designed and assembled in Taiwan.

Short version: if you sign transactions from your phone across several chains and want cold storage you can slide into your actual wallet, nothing else at this size does what it does. If you want a desktop app, open-source firmware you can audit yourself, or a device built to sit in a drawer for a decade, this is the wrong card — and I'll point you to better fits further down.

Everything below was checked against CoolWallet's own product pages, help center, and store listings in December 2026. Where the company's own pages disagree with each other, I tell you.

## Current packages and prices

| Package | Price | What you get | Where to buy |
| --- | --- | --- | --- |
| CoolWallet Pro | $149 | Card, charger set, 2 recovery phrase cards, get-started guide | [ CoolWallet Pro on the official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| Artist editions (same hardware) | $149 | Pro with limited-edition card art — Winnie Tsai, Neontenic, Sergi Tugas, STAY COLD 2049 and more | [ Artist editions at CoolWallet](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| Crypto.com x CoolWallet Pro | $149 | Same Pro hardware, Crypto.com co-branded edition | [ Crypto.com x CoolWallet Pro](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| CoolWallet Go (2-card set) | $69 | NFC-only tap card, no screen, no battery, 2-year warranty | [ CoolWallet Go from the official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |
| Pro + Go bundle | $199 | One Pro and the 2-card Go set | [ Pro + Go bundle at CoolWallet](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n) |

Free global shipping kicks in at $299, so a single Pro pays for shipping. The Pro carries a one-year limited warranty and returns must be requested within 7 days of delivery — tighter than most hardware wallet makers, so inspect it the day it arrives.

Heads-up on checkout: CoolWallet's store charges credit card orders in New Taiwan dollars, so your bank may add a foreign transaction fee. CoolWallet also lists Amazon US, UK, DE and JP as official channels. Buy only from the official store or those listings — card wallets bought from random marketplaces are a known counterfeit vector, and a tampered hardware wallet defeats the whole point.

## How it actually works

The card and the app split the jobs:

- **The card** holds your private keys in a CC EAL6+ certified secure element, shows transaction details on its e-paper screen, and needs a physical button press to sign. All cryptographic operations happen on the card; only encrypted results travel over Bluetooth. Your key never leaves the device.
- **The app** (iOS 15.6+, Android 7.0+) is where you compose transactions, see balances, browse Web3, and buy, sell, swap, and stake. The card must stay within about 10 meters of your authorized phone to work at all.

That screen-plus-button combination is the real differentiator. Most card wallets — Tangem, CoolWallet's own Go — are screenless, which means you're trusting whatever your phone displays. On the Pro, a compromised phone can propose a transaction but can't complete it: you still read the details on the card and press the button. Neither a hijacked phone nor a stolen card moves funds alone.

Pairing adds another lock. New phones need a pairing password, five wrong attempts lock the card, and a lost card can't be paired by whoever finds it. If the card is lost or damaged, your funds are safe on the blockchain — restore them with your recovery phrase on a replacement Pro.

## Security: what's verifiable and what isn't

**The good:**

- CC EAL6+ secure element — the same certification tier used in banking cards and passports, and a notch above the EAL5+ era chips in older Ledger devices.
- Seed generation can happen entirely on the card. Choose the "By Card" option at setup: the secure element generates the phrase and displays it on the e-paper screen as numeric groups mapped to BIP39 words. Your 12, 18, or 24 words never touch your internet-connected phone. (Reading numeric groups is fiddly; budget some patience.)
- The backup is a standard BIP39 phrase, so you can restore into any compatible wallet — you're not locked into CoolBitX's ecosystem.
- The help center states the app keeps working even if the company shuts down, and CoolWallet publishes technical documentation for restoring wallets independently.
- No published vulnerability specific to the Pro exists. The two known incidents — Kraken Security Labs findings in April 2020 (sensitive data in Android app logs, no default on-card transaction display) and a Bluetooth seed-replay flaw disclosed in December 2020 — both affected the older CoolWallet S and were fixed. The Pro launched in 2021.

**The honest caveats:**

- The firmware is closed. You cannot verify CoolWallet's code yourself the way you can with Trezor or BitBox.
- The EAL6+ claim has no published certificate number or chip model. A CoolBitX blog post named NXP as the chip vendor; one hands-on review says Infineon. CoolWallet's own materials don't settle it. You're taking the certification claim substantially on the vendor's word, backed by a statement that the firmware has been through independent penetration testing with a bug bounty on top — but no public audit report has been released.
- Firmware updates arrive over Bluetooth through the app and are authorized by a CoolBitX server. There are no hashes or signatures you can independently verify.
- There's no 25th-word passphrase, no PIN on the card itself (PIN and biometrics live in the phone app), and no Bitcoin multisig.

The App Store rating sits at 4.8/5 from about 670 ratings (as of late November 2026) — but ratings measure ease of use, not security. Reddit threads raising closed-source and wireless concerns aren't wrong either. Both things are true, and which one matters more depends on your threat model.

## Coin support: the strongest reason to buy it

The Pro covers 35+ blockchains — CoolWallet's product page says "over 30 main chains," its marketing says 35+, and the help center lists 34 mainnets including Bitcoin, Ethereum, BNB Smart Chain, Polygon, Solana, XRP Ledger, Cardano, Tron, Polkadot, Cosmos, Avalanche C-Chain, Arbitrum, Optimism, Toncoin, Dogecoin, Litecoin, Stellar, Aptos, Kaspa, Linea and Base (added in app version 3.17.0). On top of that: all ERC-20, BEP-20, TRC-20, SPL, Jetton and Sui custom tokens — over 12,000 of them — plus ERC-721 and ERC-1155 NFTs. You can add any custom EVM network.

Integrations matter too: WalletConnect connects the card to dApps, MetaMask can be used via QR sync, and it can sign transactions inside a Safe multisig on EVM chains.

Staking lives in the app. Native staking for ATOM, SOL and XTZ, plus more through partners:

- ETH staking via Kiln, 0.1 ETH minimum, rewards compound into principal
- ADA stays in your wallet while delegated
- Keep at least 0.01 SOL unstaked to cover the unstaking transaction
- BTC staking uses Taproot (bc1p) addresses, mints Lombard's LBTC, and takes about 7–9 days to unstake

One flag: BTC and stablecoin "earn" products route through third-party smart contracts and protocols. That's a different risk category from plain staking — don't treat them as equivalent.

Before you transfer anything, check your exact token is supported in the app. With 12,000 tokens listed, "selective" coverage on some chains still means gaps.

## Daily use: the battery is the deal you're signing

The 15 mAh rechargeable battery lasts up to two weeks at roughly two transactions a day, with 2–3 months of standby. CoolWallet recommends charging at least once a month. A full charge takes a few hours — CoolWallet's own pages disagree here (the spec section says about 2 hours, the FAQ says 4–6), so plan for the longer end. The card charges on a contact-pad dock, not a cable, and the proprietary clip only accepts the card one way up.

Long-term, the battery is the weak point: it's sealed and not user-replaceable. A long-term reviewer reported roughly three years of normal use before needing to ship the card back to Taiwan for replacement. If you're buying this as a vault for a 10-year hold, that math matters — budget for eventual replacement or migration, or consider a USB-powered device instead.

Setup takes minutes, and CoolWallet's guidance is worth following exactly: check the shrink wrap and tamper-evident seal, confirm the screen says "Please Pair" on first power-up (anything else, stop and contact support), download the app only from the official App Store or Google Play listings, pair with the code shown on the card screen, choose the on-card seed option, write the phrase on the included recovery cards by hand, and send a small amount in and out before moving anything serious.

## Fees

- Sending or receiving: no CoolWallet fee — you pay the blockchain network fee, nothing more.
- Buying in-app: priced by partners MoonPay, Banxa and Simplex, shown before you pay. Third-party onramp fees are typically the expensive way to buy.
- Swapping in-app: priced by partners such as Changelly, ChangeHero and SwapKit, plus network gas.
- The app itself is free.

## How it stacks up against the alternatives

Fair comparison, including the cases where you should buy something else:

**Ledger Nano X ($135)** — cheaper, connects over USB or Bluetooth, runs a desktop app, supports a passphrase, and has a much larger app ecosystem. If desktop access matters at all, or you want the bigger screen, Ledger wins on value. Its trade-off: a chunky device you won't carry in a wallet slot.

**Tangem ($54.90 for 2 cards, $69.90 for 3)** — screenless, NFC, no battery, no charging, ever. Cheaper and genuinely simpler. The catch: you confirm everything in the phone app, so you're trusting the screen you're shown. Tangem locks you into its own app; the Pro speaks WalletConnect.

**ELLIPAL Titan 2.0 ($129)** — air-gapped by QR code with a color touchscreen. The pick if any radio on a hardware wallet bothers you on principle. It's a handheld device, not a card.

**BitBox02** — the one to research if open source and verifiability are your top criteria, especially for Bitcoin.

**Coldcard Mk4** — Bitcoin-only maximalists belong here, not here with a Bluetooth card.

The Pro's honest position: it's the only mainstream hardware wallet that fits a physical wallet slot while still making you confirm on the device. Screenless cards are cheaper; conventional devices with bigger screens and USB cost about the same. You're paying $149 for that specific combination — and accepting closed firmware and a sealed battery to get it.

## CoolWallet Go or CoolWallet Pro?

|  | CoolWallet Pro | CoolWallet Go |
| --- | --- | --- |
| Price | $149 | $69 (2 cards) |
| Connection | Encrypted Bluetooth | NFC tap |
| Screen and button | Yes — confirm on the card | No — details checked in the app |
| Battery | Rechargeable | None |
| Backup | Written recovery phrase | Backup card or written phrase |
| Warranty | 1 year | 2 years |

The Go is a fine tap-and-hold vault. The Pro is the one that lets you verify what you're signing without your phone lying to you.

Also worth knowing: the older CoolWallet S was discontinued in mid-2025 (its product page now redirects to the homepage), though app support and warranties continue for existing owners. The current line is Pro and Go.

## Using it with exchanges

Moving coins from an exchange to the Pro is straightforward self-custody: generate a receive address in the app and withdraw to it. Since June 1, 2021, FINTRAC's Travel Rule means Canadian exchanges collect information on transfers of CAD 1,000 or more — expect a "sending to myself" checkbox on Coinbase, a "who are you sending to?" prompt on NDAX, a Travel Rule popup on Kraken, and a saved address book entry requirement on Newton. As for tax: transferring to your own wallet is a transfer, not a sale — but keep records and confirm the details for your jurisdiction.

On shipping to Canada specifically: CoolWallet doesn't state Canadian duties on its pages, so confirm at checkout. One Canadian reviewer reported 7–10 business days from Taiwan with GST/HST collected at the border and no customs duty — treat that as one data point, not a guarantee.

## The verdict

Buy the CoolWallet Pro if you trade and use dApps from your phone, hold across several chains, and want each transaction confirmed on something that fits next to your bank cards. Nothing else at this size gives you a screen and a button, and the WalletConnect + Safe multisig + 12,000-token coverage is real breadth for the money.

Pass on it if you need a desktop app, want firmware you can audit, plan to HODL untouched for a decade behind a passphrase, or treat any wireless connection as an unacceptable surface — Ledger Nano X, ELLIPAL Titan 2.0, BitBox02 or Coldcard fit those cases better and cost less or the same.

If the first description sounds like you, [👉 the CoolWallet Pro is $149 on the official store](https://www.coolwallet.io/products/coolwallet-pro/?ref=mwzin2n), with free shipping once your order passes $299. Set it up with the on-card seed generation, test with a small amount, and put the recovery cards somewhere your phone can't photograph them.

One last disclosure, since you deserve it straight: the links above are affiliate links, so the purchase supports this work at no cost to you. It doesn't change a number in this review — every price and spec here is something you can verify on CoolWallet's own pages in under a minute, and I'd rather you check than trust me.

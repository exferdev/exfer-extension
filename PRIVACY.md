# Privacy Policy — Exfer Wallet

_Last updated: May 2026_

## Overview

Exfer Wallet is a non-custodial browser extension wallet for the Exfer blockchain. We are committed to protecting your privacy. This policy explains what data the extension handles and how.

## Data We Do NOT Collect

- We do **not** collect, transmit, or store any personal information on external servers.
- We do **not** track your browsing activity.
- We do **not** use analytics or telemetry services.
- We do **not** have access to your private keys or recovery phrase at any time.

## Data Stored Locally on Your Device

All wallet data is stored exclusively on your own device using Chrome's built-in storage APIs:

| Data | Storage | Description |
|---|---|---|
| Encrypted wallet vault | `chrome.storage.local` | Your private key, encrypted with Argon2id + AES-GCM using your password. Never leaves your device. |
| Active session | `chrome.storage.session` | Decrypted session held in memory only while the wallet is unlocked. Cleared on lock or browser close. |
| Connected sites | `chrome.storage.local` | List of websites you have approved to connect to your wallet (origin, address). Stored locally only. |

## Network Requests

The extension communicates **only** with the following Exfer blockchain infrastructure:

- `https://api.exfer.dev` — to fetch wallet balances and transaction history.
- `https://rpc.exfer.dev` — to broadcast signed transactions to the Exfer network.

No personal data is included in these requests. Only your public wallet address is used to query on-chain data (which is public by nature of blockchain technology).

## Permissions Used

| Permission | Reason |
|---|---|
| `storage` | Store the encrypted wallet vault and session data locally on your device. |
| `alarms` | Implement an automatic wallet lock timer to protect your funds after inactivity. |
| `tabs` | Send dApp approval/rejection responses back to the requesting web page tab. |
| Content scripts (`<all_urls>`) | Inject the `window.exfer` provider API so decentralized applications can request wallet connections. Scripts do not read or modify page content. |

## dApp Connections

When you approve a website's connection request, the following information is stored **locally**:

- The website's origin (e.g., `https://example.com`)
- Your wallet's public address and public key

This information is used solely to allow the connected site to interact with your wallet. You can disconnect any site at any time from the Settings → Connected Sites menu.

## Security

- Private keys are encrypted using **Argon2id** (memory-hard key derivation) and **AES-256-GCM** (authenticated encryption).
- The decrypted private key exists in memory only while the wallet is unlocked and is cleared when you lock the wallet.
- The extension is open source and can be audited at any time.

## Changes to This Policy

If this policy is updated, the "Last updated" date at the top of this page will be revised. Continued use of the extension after changes constitutes acceptance of the updated policy.

## Contact

For questions or concerns about this privacy policy, please open an issue in the GitHub repository.

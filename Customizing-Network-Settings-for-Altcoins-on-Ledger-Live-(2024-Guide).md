Ledger Live supports hundreds of cryptocurrencies, but some altcoins require custom network settings for full functionality. Whether you’re using privacy coins, EVM-compatible chains, or newer altcoins, this guide will show you how to add, modify, and optimize network settings in Ledger Live.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc_TZfal_Iuf9mpiciU121-y9tE0HFmhVHZXlsui6YDXJXuKdZM7H6EYrMABg6qXYOqgjNZFKkBaVX234fn1ivVX-adbG45aOQ2Tl_HhVIsKK0EyzhMtxBJPFmDi78XIAzxOZNWLUILzzh0V3J4IQ?key=2jMVVOKUBi1aAXaqEia1_78F)



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## 🔧 Why Customize Network Settings?

Some blockchains aren’t natively supported in Ledger Live, or you may need to:
✅ Add a custom RPC node (for faster syncs).
✅ Interact with unsupported EVM chains (Avalanche C-Chain, Polygon zkEVM, etc.).
✅ Fix connection issues with privacy coins (Monero, Zcash).
✅ Use testnets or private networks for development.

## 📌 How to Add Custom Networks in Ledger Live

### 1. Adding EVM-Compatible Chains (Ethereum, BSC, Arbitrum, etc.)

Since Ledger Live doesn’t natively support all EVM chains, you can connect via MetaMask + Ledger:

#### Steps:

1. Install MetaMask ([metamask.io](https://metamask.io/)) and connect your Ledger.
2. Add a Custom RPC Network:
   * Go to Settings > Networks > Add Network.
   * Enter:
     * Network Name: (e.g., “Polygon zkEVM”)
     * RPC URL: (Find at [chainlist.org](https://chainlist.org/))
     * Chain ID: (e.g., 1101 for zkEVM)
     * Symbol: (e.g., ETH)
     * Block Explorer: (e.g., [https://zkevm.polygonscan.com)](https://zkevm.polygonscan.com\))
3. Confirm transactions on your Ledger device.

### 2. Using Privacy Coins (Monero, Zcash, etc.)

Ledger Live has limited native support for privacy coins, but you can use third-party wallets:

#### For Monero (XMR):

1. Download the Monero GUI Wallet ([getmonero.org](https://getmonero.org/)).
2. Connect Ledger (Settings > Hardware Wallet).
3. Use a Remote Node (Default) or Run Your Own Node for full privacy.

#### For Zcash (ZEC):

1. Use ZecWallet Lite ([zecwallet.co](https://zecwallet.co/)) + Ledger.
2. Enable Shielded Transactions (Sapling support).

### 3. Adding Custom Tokens (ERC-20, BEP-20, etc.)

If a token isn’t auto-detected:

1. Go to “Accounts” in Ledger Live.
2. Click “Add Account” and search for the token.
3. Manually Add Contract Address (if not listed):
   * Find the correct contract address on [Etherscan](https://etherscan.io/) or [BscScan](https://bscscan.com/).
   * Paste it into Ledger Live when prompted.

### 4. Using Testnets (Goerli, Sepolia, etc.)

For developers testing dApps:

1. Enable Developer Mode in Ledger Live:
   * Settings > Experimental Features > Developer Mode ON.
2. Add Testnet Accounts:
   * Ethereum Goerli, Polygon Mumbai, etc.
3. Use Faucets to get testnet tokens.

## ⚡ Advanced Customization

### 1. Changing RPC Nodes (For Faster Syncs)

If Ledger Live is slow:

* Use a private node (e.g., your own Bitcoin/Ethereum full node).
* Switch to a reliable public RPC (e.g., [Alchemy](https://alchemy.com/), [Infura](https://infura.io/)).

### 2. Using Ledger with WalletConnect

1. Open a DeFi dApp (e.g., Uniswap, Aave).
2. Select WalletConnect and scan the QR code with Ledger Live Mobile.
3. Confirm transactions on your device.

### 3. Troubleshooting Connection Issues

* Clear Cache (Settings > Help > Clear Cache).
* Update Firmware & Ledger Live.
* Check Blockchain Status (e.g., [Ethereum Outages](https://etherscan.io/status)).

## 🚀 Final Thoughts

While Ledger Live doesn’t support every altcoin natively, you can customize:
✅ EVM chains via MetaMask.
✅ Privacy coins with official wallets.
✅ Testnets & custom tokens manually.

For maximum control, consider running your own node (see our Bitcoin Node Guide).

Need help? Ask in the comments! 🔐
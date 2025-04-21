Sending cryptocurrency with Ledger Live is a secure and user-friendly process that leverages your Ledger hardware wallet to sign transactions while keeping your private keys offline. Whether you’re transferring Bitcoin (BTC), Ethereum (ETH), or another supported cryptocurrency, Ledger Live ensures you maintain control and visibility throughout. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdN0BuuQUc2opqnwWMh-LhpLk3TWXcfhuaucrGIs9ZflSaD4e1fkjeOl-P_lDSl1A_NK5DetKwM4rByIIhJD9Wa_KjnNmI6gkhdkeknD9DAewPUcDpSOXiTdpKleFdu6VuhB757EYJFxI5OWM6qobQ?key=FGpDWkmnju4tRn-GxuA_nEIt)

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

Below, I’ll provide a detailed step-by-step guide for sending crypto with Ledger Live, tailored for clarity and safety.

**Prerequisites**

Before you begin, ensure:

* Your **Ledger hardware wallet** (e.g., Nano S, Nano X) is set up, updated, and unlocked with your PIN.
* **Ledger Live** is installed (download from ledger.com) and updated to the latest version on desktop or mobile.
* The relevant **crypto app** (e.g., Bitcoin, Ethereum) is installed on your Ledger via the “Manager” tab.
* You have an **account** in Ledger Live for the crypto you’re sending (e.g., “Bitcoin – Main”).
* Sufficient **balance** to cover the amount + network fees (e.g., 0.10002 BTC for a 0.1 BTC send with a 0.00002 BTC fee).
* The **recipient’s wallet address** (e.g., bc1… for BTC, 0x… for ETH)—double-check it’s correct and compatible.

**Step-by-Step Guide: Sending Crypto**

**1. Connect and Unlock Your Ledger Device**

* Plug your Ledger into your computer via USB (or connect via Bluetooth for Nano X).
* Enter your PIN to unlock it.
* Open the app for the crypto you’re sending on your Ledger:
  * Navigate to the app (e.g., “Bitcoin,” “Ethereum”) using the buttons, press both to launch.

**2. Open Ledger Live and Select Your Account**

* Launch Ledger Live on desktop or mobile.
* Go to the **“Accounts”** tab (sidebar on desktop, “Wallet” on mobile).
* Click the account holding the crypto you want to send (e.g., “Bitcoin – Savings,” “Ethereum – Main”).

**3. Initiate the Send Transaction**

* Click the **“Send”** button in the account dashboard.
* A send form opens:
  * **Recipient Address**: Paste the destination address (e.g., bc1… for BTC). Verify it matches the intended recipient—copy-paste from a trusted source or scan a QR code.
  * **Amount**: Enter the amount to send (e.g., 0.05 BTC, 1 ETH). Use “Max” to send your full available balance (minus fees).

**4. Set Network Fees**

* After entering the address and amount, click **“Continue.”**
* Ledger Live displays fee options based on network conditions:
  * **Bitcoin (BTC)**:
    * **High**: Fast (e.g., 50 sat/byte, \~10 minutes).
    * **Standard**: Balanced (e.g., 20 sat/byte, \~1 hour).
    * **Low**: Cheap (e.g., 5 sat/byte, hours-days).
    * **Custom**: Enter your sat/byte (e.g., 10—check mempool.space).
  * **Ethereum (ETH)**:
    * **Fast**: High gas price (e.g., 50 Gwei, \~1 minute).
    * **Standard**: Moderate (e.g., 25 Gwei, \~5 minutes).
    * **Slow**: Low (e.g., 10 Gwei, slower).
    * **Advanced**: Set gas price (Gwei) and limit (e.g., 21,000 for simple sends).
  * **Other Coins**: Fees are fixed (e.g., 0.000005 SOL) or dynamic with fewer options.
* Choose a fee level or customize—Ledger Live shows the total cost in your crypto (e.g., 0.00002 BTC, 0.00063 ETH).

**5. Review Transaction Details**

* Check:
  * **Recipient Address**: Matches what you intended.
  * **Amount**: Correct value.
  * **Fee**: Total network fee (e.g., 0.00002 BTC).
  * **Remaining Balance**: Ensures you have enough (amount + fee).
* Click **“Continue”** if all looks good.

**6. Confirm and Sign on Your Ledger Device**

* Ledger Live sends the transaction to your device for signing.
* On your Ledger:
  * **BTC**: Verify address, amount, and fee (scroll through screens).
  * **ETH**: Enable “Blind Signing” (Settings > Experimental Features) for smart contracts/NFTs if prompted, then verify details.
  * Press both buttons to **“Accept and Send”**—reject if anything’s wrong (e.g., tampered address).
* Signing keeps your private keys offline, ensuring security.

**7. Broadcast and Monitor**

* Ledger Live shows “Transaction Sent” with a transaction ID (TXID).
* Status updates to “Pending” in the history.
* Track confirmation:
  * **BTC**: mempool.space (\~10 minutes per confirmation).
  * **ETH**: etherscan.io (\~1-5 minutes).
  * **SOL**: solscan.io (near-instant).
* Once confirmed (e.g., 1 block for BTC/ETH), funds leave your account and arrive at the recipient’s.

**Best Practices**

* **Verify Address**: Always check the recipient address in Ledger Live and on your Ledger device screen—malware can swap clipboard data.
* **Test Small**: Send a tiny amount (e.g., 0.0001 BTC) first to confirm the address works, then send the rest.
* **Fee Strategy**: Use “Standard” for balance, “Custom” to save (e.g., 5 sat/byte BTC off-peak), or “High” for urgency.
* **Network Match**: Ensure the recipient expects the same blockchain (e.g., BTC on Bitcoin network, not Lightning; ETH on Ethereum, not BSC).
* **Sufficient Funds**: Double-check balance covers amount + fee—top up if needed.

**Troubleshooting**

* **Pending Too Long**: Increase fee (RBF for BTC, replace nonce for ETH—see prior response) or wait (drops if unconfirmed).
* **Failed**: Retry with higher fees or fix sync (clear cache: Settings > Help > Clear Cache).
* **Wrong Address**: Irreversible if confirmed—verify before signing.

**Example: Sending 0.1 BTC**

1. Connect Ledger, open Bitcoin app.
2. In Ledger Live, select “Bitcoin – Main,” click “Send.”
3. Enter bc1… address, 0.1 BTC.
4. Choose “Custom” fee: 10 sat/byte (0.00002 BTC total).
5. Verify on Ledger: 0.1 BTC to bc1…, fee 0.00002 BTC.
6. Sign, send, confirm on mempool.space in \~30 minutes.

**Why Ledger Live?**

* **Security**: Hardware signing prevents key exposure.
* **Control**: Flexible fees and clear previews.
* **Ease**: One app for multiple coins (BTC, ETH, SOL, etc.).

Sending crypto with Ledger Live is a breeze—connect, send, sign, and track.
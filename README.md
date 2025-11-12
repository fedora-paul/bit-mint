# 🪙 BitMint Protocol

**Transform idle Bitcoin into productive on-chain capital.**

BitMint is a Bitcoin-backed DeFi lending protocol built on **Stacks**, allowing users to **mint synthetic stablecoins against overcollateralized Bitcoin positions**. By locking BTC or STX as collateral, users can access immediate liquidity while maintaining full exposure to their underlying assets — with settlement guaranteed by Stacks’ native Bitcoin finality.

---

## 🌐 System Overview

**BitMint Protocol** introduces a decentralized mechanism for **Bitcoin-collateralized lending** directly secured by the Bitcoin network via Stacks. The protocol enables users to:

* **Lock BTC or STX as collateral** in a Clarity smart contract.
* **Mint stable synthetic tokens** representing loaned value.
* **Repay loans** with interest to unlock collateral.
* **Undergo liquidation** automatically if collateral ratios fall below the threshold.

The platform is designed for **non-custodial lending**, **transparent interest computation**, and **automated collateral management**.

---

## ⚙️ Core Features

| Feature                      | Description                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| **Overcollateralized Loans** | Users deposit BTC or STX to back synthetic stablecoin loans.                          |
| **On-Chain Price Feeds**     | Protocol-admin updatable asset pricing ensures accurate collateral ratios.            |
| **Liquidation Mechanism**    | Positions automatically liquidate when falling below a configurable ratio.            |
| **Full Transparency**        | All data (loans, collateral ratios, and platform metrics) are on-chain and queryable. |
| **Configurable Parameters**  | Admin can adjust collateral ratios, liquidation thresholds, and platform fees.        |

---

## 🏗️ Contract Architecture

### Smart Contract: `bitmint.clar`

The contract defines all protocol logic, including:

* **Initialization**
* **Collateral management**
* **Loan issuance and repayment**
* **Price oracle updates**
* **Automatic liquidation triggers**

#### **Key Components**

##### **Constants**

* Define system-wide configuration and standardized error codes.

##### **State Variables**

* **Platform Configuration:**
  Stores initialization flag, collateral ratios, and fee rates.
* **Metrics:**
  Tracks total BTC locked and total loans issued.

##### **Data Maps**

* `loans` — Registry of all loan records (collateral, borrower, amounts, status).
* `user-loans` — Mapping of each user to their active loans.
* `collateral-prices` — Oracle-based mapping of asset symbols to price feeds.

##### **Functions**

| Type          | Function                                                                                      | Purpose                                       |
| ------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **Public**    | `initialize-platform`                                                                         | One-time platform setup by owner.             |
|               | `deposit-collateral`                                                                          | User deposits collateral (BTC/STX).           |
|               | `request-loan`                                                                                | Create a new overcollateralized loan.         |
|               | `repay-loan`                                                                                  | Repay principal and interest to close a loan. |
|               | `update-price-feed`                                                                           | Admin updates oracle prices.                  |
|               | `update-collateral-ratio`, `update-liquidation-threshold`                                     | Admin updates protocol parameters.            |
| **Read-Only** | `get-loan-details`, `get-user-loans`, `get-platform-stats`, `get-valid-assets`                | Fetch live data from the protocol.            |
| **Private**   | `calculate-interest`, `calculate-collateral-ratio`, `check-liquidation`, `liquidate-position` | Internal protocol mechanics.                  |

---

## 🧭 System Data Flow

1. **Collateral Deposit**

   * User deposits BTC or STX.
   * Total locked BTC counter increases.

2. **Loan Request**

   * User specifies collateral and desired loan amount.
   * Contract validates collateral ratio based on live price feed.
   * Loan ID is created and added to user’s active loans.

3. **Interest Accrual**

   * Interest calculated based on loan duration and rate.

4. **Repayment**

   * User repays principal + interest.
   * Loan status updates to `repaid` and collateral is released.

5. **Liquidation**

   * If collateral ratio < liquidation threshold, loan auto-liquidates.
   * Collateral seized, loan marked as `liquidated`.

---

## 🛡️ Security & Trust Assumptions

* **Admin Authority:**
  The contract owner controls key parameters and price feeds.
  Future iterations can migrate to DAO-controlled governance.

* **Price Oracle Trust:**
  Prices must be supplied by a trusted feed. Incorrect prices may affect collateral safety.

* **On-Chain Verification:**
  All key data (loans, users, collateral) is fully auditable via Clarity read-only functions.

---

## 🧮 Key Parameters

| Variable                   | Default | Description                                            |
| -------------------------- | ------- | ------------------------------------------------------ |
| `minimum-collateral-ratio` | `150%`  | Required collateralization for new loans.              |
| `liquidation-threshold`    | `120%`  | Collateral ratio below which liquidation is triggered. |
| `platform-fee-rate`        | `1%`    | Fee charged on loans or interest.                      |

---

## 📊 Example Queries

```clarity
;; Get current platform stats
(contract-call? .bitmint get-platform-stats)

;; Fetch specific loan details
(contract-call? .bitmint get-loan-details u1)

;; List a user’s active loans
(contract-call? .bitmint get-user-loans tx-sender)
```

---

## 🚀 Deployment Guide

1. **Deploy the contract:**

   ```bash
   clarinet contract deploy bitmint
   ```

2. **Initialize the platform:**

   ```clarity
   (contract-call? .bitmint initialize-platform)
   ```

3. **Update price feeds:**

   ```clarity
   (contract-call? .bitmint update-price-feed "BTC" u70000000000)
   ```

4. **Deposit collateral & request loan:**

   ```clarity
   (contract-call? .bitmint deposit-collateral u100000)
   (contract-call? .bitmint request-loan u100000 u50000)
   ```

---

## 🧠 Future Enhancements

* ✅ Decentralized Oracle Integration (via Chainlink or ALEX).
* ✅ DAO-controlled governance for parameter updates.
* ✅ Cross-chain collateral support (Lightning, Wrapped BTC).
* ✅ Automated liquidation bots and liquidation auctions.

---

## 🪞 License

This project is released under the **MIT License**.
See `LICENSE` for more information.

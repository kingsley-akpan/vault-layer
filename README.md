# 🏦 VaultLayer Protocol

### **Unlock Bitcoin’s Dormant Value through Verifiable Collateral Vaults**

VaultLayer is a decentralized lending protocol built on **Stacks**, designed to enable **Bitcoin-backed borrowing** without requiring users to surrender ownership of their BTC. The system leverages **Bitcoin settlement finality** to ensure transparency, security, and verifiable collateralization directly anchored to the Bitcoin base layer.

---

## 🧠 System Overview

**VaultLayer** allows Bitcoin holders to generate liquidity without selling their BTC. Users deposit collateral (BTC or STX), open synthetic loan positions, and mint stablecoin-denominated debt while maintaining exposure to BTC price appreciation.

Each vault maintains an **overcollateralized position**, enforced by dynamic on-chain price feeds and liquidation thresholds. The protocol operates with automated safeguards to ensure solvency and liquidation fairness.

### **Key Features**

* ⚡ **Instant Liquidity** — Borrow against BTC without off-chain intermediaries.
* 🔐 **Self-Custody Collateralization** — Assets remain user-controlled, verifiable on-chain.
* 📉 **Automated Liquidation** — Under-collateralized positions liquidate trustlessly.
* 📈 **Bitcoin Settlement Finality** — Security inherited from Bitcoin via Stacks layer.
* ⚙️ **Configurable Parameters** — Protocol owner can update collateral ratios, fees, and thresholds.

---

## ⚙️ Contract Architecture

The VaultLayer contract is composed of **four core layers**:

| Layer                              | Responsibility                                         | Components                                                                                            |
| ---------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| **1. Configuration Layer**         | Initializes and governs platform-level parameters.     | `initialize-platform`, `update-collateral-ratio`, `update-liquidation-threshold`, `update-price-feed` |
| **2. Collateral Management Layer** | Handles deposits and vault collateral tracking.        | `deposit-collateral`, `total-btc-locked`                                                              |
| **3. Loan Lifecycle Layer**        | Creates, maintains, and closes loan positions.         | `request-loan`, `repay-loan`, `liquidate-position`, `check-liquidation`                               |
| **4. Oracle & Validation Layer**   | Manages asset price feeds and ensures accurate ratios. | `collateral-prices`, `is-valid-asset`, `is-valid-price`                                               |

---

## 🧩 Data Structures

### **Protocol State Variables**

| Variable                   | Type   | Description                                               |
| -------------------------- | ------ | --------------------------------------------------------- |
| `platform-initialized`     | `bool` | Marks the platform’s deployment readiness.                |
| `minimum-collateral-ratio` | `uint` | Minimum collateral ratio required for loans (e.g., 150%). |
| `liquidation-threshold`    | `uint` | Ratio below which positions are liquidated.               |
| `total-btc-locked`         | `uint` | Aggregate BTC collateral held in the protocol.            |
| `total-loans-issued`       | `uint` | Total number of loans created.                            |

### **Data Maps**

| Map                 | Key                       | Value                                               | Purpose                            |
| ------------------- | ------------------------- | --------------------------------------------------- | ---------------------------------- |
| `loans`             | `{loan-id: uint}`         | Loan metadata (borrower, collateral, rate, status). | Registry of all loans.             |
| `user-loans`        | `{user: principal}`       | Active loan list per user.                          | Tracks borrower loan positions.    |
| `collateral-prices` | `{asset: string-ascii 3}` | `{price: uint}`                                     | Oracle feed for collateral assets. |

---

## 🔄 Loan Lifecycle & Data Flow

### **1. Deposit Collateral**

Users deposit BTC or supported assets:

```clarity
(deposit-collateral amount)
```

→ Updates total collateral metrics (`total-btc-locked`).

### **2. Request Loan**

A new loan is opened by locking collateral:

```clarity
(request-loan collateral loan-amount)
```

* Fetches BTC price from oracle.
* Verifies collateral ratio ≥ minimum requirement.
* Mints a unique loan ID and registers the loan.

### **3. Interest Accrual**

Interest compounds per block via:

```clarity
(calculate-interest principal rate blocks)
```

Executed during repayment or liquidation checks.

### **4. Repayment**

Borrower repays full debt plus accrued interest:

```clarity
(repay-loan loan-id amount)
```

* Verifies borrower authority.
* Marks loan as `"repaid"`.
* Releases collateral.

### **5. Liquidation**

Triggered when collateral ratio < threshold:

```clarity
(check-liquidation loan-id)
```

→ Calls private `liquidate-position`, seizing collateral and closing the position.

---

## 🧾 Administrative Functions

| Function                       | Access | Description                                   |
| ------------------------------ | ------ | --------------------------------------------- |
| `initialize-platform`          | Owner  | Initializes protocol once.                    |
| `update-collateral-ratio`      | Owner  | Adjusts minimum ratio for new loans.          |
| `update-liquidation-threshold` | Owner  | Modifies system-wide liquidation trigger.     |
| `update-price-feed`            | Owner  | Feeds new oracle prices for supported assets. |

---

## 🧮 Core Read-Only Queries

| Function             | Returns       | Description                                        |
| -------------------- | ------------- | -------------------------------------------------- |
| `get-loan-details`   | `loan struct` | Fetch full metadata for a loan ID.                 |
| `get-user-loans`     | `list<uint>`  | Retrieve active loan IDs for a principal.          |
| `get-platform-stats` | Object        | Protocol-level metrics and config values.          |
| `get-valid-assets`   | List          | Returns supported collateral types (`BTC`, `STX`). |

---

## 🧱 Error Handling & Codes

| Error Code | Identifier                    | Description                       |
| ---------- | ----------------------------- | --------------------------------- |
| `u100`     | `ERR-NOT-AUTHORIZED`          | Unauthorized operation.           |
| `u101`     | `ERR-INSUFFICIENT-COLLATERAL` | Deposit below required ratio.     |
| `u105`     | `ERR-NOT-INITIALIZED`         | Platform not yet initialized.     |
| `u108`     | `ERR-LOAN-NOT-ACTIVE`         | Loan inactive or repaid.          |
| `u111`     | `ERR-INVALID-ASSET`           | Asset not supported or malformed. |

---

## 🛡️ Security & Design Considerations

* **Immutable Configuration:** Once initialized, only owner-authorized updates are permitted.
* **Deterministic Liquidation:** Automated liquidation logic ensures non-custodial enforcement.
* **Overflow-safe Math:** All ratio and interest calculations use capped uint arithmetic.
* **Transparent State Access:** Full auditability through read-only getters.

---

## 📦 Deployment & Integration

### **Contract Setup**

```clarity
(contract-call? .vaultlayer initialize-platform)
```

Initialize before first usage.

### **Oracle Feed Example**

```clarity
(contract-call? .vaultlayer update-price-feed "BTC" u70000000000)
```

### **Loan Lifecycle Example**

```clarity
;; Deposit collateral
(contract-call? .vaultlayer deposit-collateral u1000)

;; Request loan
(contract-call? .vaultlayer request-loan u1000 u500)

;; Repay loan
(contract-call? .vaultlayer repay-loan u1 u520)
```

---

## 📚 Future Extensions

* 🧮 **Dynamic Interest Rates:** Adaptive rates based on utilization ratio.
* 🧱 **Cross-Asset Vaults:** Multi-collateral support beyond BTC/STX.
* 🔄 **Stablecoin Minting:** Integration with native synthetic token module.
* 🧰 **Delegated Liquidation Markets:** Allow third parties to trigger liquidations for rewards.

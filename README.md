# Upgradeable Box (UUPS) -- Foundry Project

This project demonstrates how to build, deploy, and upgrade a
UUPS‑upgradeable smart contract using **OpenZeppelin Upgradeable
Contracts** and **Foundry**.

## 📦 Overview

The project includes two versions of a simple `Box` contract:

-   **BoxV1** -- initial implementation
    -   Stores an internal `value`
    -   Provides `getValue()`
    -   Reports `version() = 1`
    -   Supports UUPS upgrades
-   **BoxV2** -- upgraded implementation
    -   Adds `setValue(uint256)`
    -   Retains storage layout
    -   Reports `version() = 2`

Deployment and upgrading are performed through Foundry scripts using
`ERC1967Proxy`.

A full integration test verifies: - Deployment of V1 - Proxy behavior
before upgrade - Successful upgrade to V2 - Post‑upgrade functionality

------------------------------------------------------------------------

## 🛠 Contracts

### `BoxV1.sol`

-   Inherits `Initializable`, `OwnableUpgradeable`, `UUPSUpgradeable`
-   Stores a single `uint256 value`
-   Constructor disables initializers
-   `initialize()` sets up ownership and UUPS logic
-   No setter function (value cannot be changed in V1)

### `BoxV2.sol`

Extends V1 by adding: - `setValue(uint256)` - `version() = 2`

Maintains the same storage layout to ensure safe upgrades.

------------------------------------------------------------------------

## 🚀 Deployment Script

### `DeployBox.s.sol`

1.  Deploys `BoxV1`
2.  Wraps it inside an `ERC1967Proxy`
3.  Calls `initialize()` on the proxy
4.  Returns the proxy address

Run:

``` bash
forge script script/DeployBox.s.sol --broadcast
```

------------------------------------------------------------------------

## 🔼 Upgrade Script

### `UpgradeBox.s.sol`

1.  Retrieves the last deployed proxy using `foundry-devops`
2.  Deploys `BoxV2`
3.  Calls `upgradeTo()` on the proxy

Run:

``` bash
forge script script/UpgradeBox.s.sol --broadcast
```

------------------------------------------------------------------------

## 🧪 Tests

### `DeployAndUpgradeTest.t.sol`

Covers:

-   Deployment returns V1 implementation\
-   V1 does not allow calling V2 functions\
-   Ownership transfer and upgrade process\
-   V2 functionality after upgrade

Run tests:

``` bash
forge test
```

------------------------------------------------------------------------

## 📁 Project Structure

    src/
      BoxV1.sol
      BoxV2.sol
    script/
      DeployBox.s.sol
      UpgradeBox.s.sol
    test/
      DeployAndUpgradeTest.t.sol

------------------------------------------------------------------------

## ⚠️ Security Notes

-   Only the owner can perform upgrades (`_authorizeUpgrade`)
-   Storage layout is consistent between V1 and V2
-   Upgrade logic uses UUPS (EIP‑1822)

------------------------------------------------------------------------

## 📜 License

MIT

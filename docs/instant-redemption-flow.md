# Instant Redemption with Auto-Tax Remittance

```mermaid
sequenceDiagram
    participant Holder as Token Holder
    participant dApp as Redemption dApp
    participant SC as Smart Contract
    participant TAX as Tax Authority Wallet
    participant MON as Monerium
    participant IBAN as Fiat IBAN

    Holder->>dApp: Submit redemption request
    dApp->>SC: Calculate tax liability
    SC->>SC: Determine jurisdiction & tax rate
    SC->>SC: Split EURe amount
    SC->>TAX: Send tax portion (e.g. Estonia e-Tax)
    SC->>Holder: Send net EURe amount
    SC->>SC: Generate immutable tax receipt
    Holder->>MON: Off-ramp net EURe to fiat
    MON->>IBAN: Transfer fiat to holder's bank
    Holder->>TAX: Receives tax receipt (audit trail)
```

## Description

Optional instant redemption flow where the smart contract automatically calculates tax liability, splits the proceeds, routes the tax portion to the relevant authority, and releases the net amount to the holder — all in one atomic transaction.

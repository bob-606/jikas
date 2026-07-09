# Yield Lock Flow (Tax Deferral Engine)

```mermaid
sequenceDiagram
    participant Tenant as Tenant / Business
    participant IBAN as Monerium IBAN
    participant SPV as SPV Entity
    participant MON as Monerium Protocol
    participant TREAS as On-Chain Treasury
    participant HOLDERS as Token Holders

    Tenant->>IBAN: Pays rent / revenue (fiat)
    IBAN->>MON: Fiat received
    MON->>MON: Mints EURe (1:1)
    MON->>TREAS: Sends EURe tokens
    TREAS->>TREAS: Locks EURe in smart contract
    TREAS->>SPV: Updates NAV
    SPV->>HOLDERS: NAV increase reflected in token price
    Note over HOLDERS: No taxable distribution event

    alt Reinvestment Path
        HOLDERS->>SPV: Vote on reinvestment proposal
        SPV->>TREAS: Unlock funds for approved project
        TREAS->>MON: Burn EURe, release fiat
        MON->>IBAN: Fiat transferred for reinvestment
        IBAN->>Tenant: Funds local renovation / subsidy
    end
```

## Description

Step-by-step flow of how rental income enters via the Monerium IBAN, is tokenized as EURe on-chain, locked in the treasury, and drives NAV appreciation without triggering taxable distributions.

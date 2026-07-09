# Architecture Overview

```mermaid
graph TB
    subgraph "Real World"
        R1[Residential Properties]
        R2[Commercial Properties]
        R3[Local Businesses]
    end

    subgraph "SPV (Estonian e-Resident Company)"
        SPV[SPV Entity]
        BK[Brickken Tokenization Suite]
        MON[Monerium IBAN → EVM Gateway]
        TREAS[EVM Locked Treasury]
    end

    subgraph "On-Chain"
        ST[Security Tokens<br/>Fractional Equity]
        YT[Yield Tokens<br/>Revenue Rights]
        SC[Smart Contracts<br/>Governance / Lock / Redemption]
    end

    subgraph "Participants"
        TH1[Resident Investors]
        TH2[Impact Investors]
        GOV[Community Governance<br/>Voting]
        TAX[Tax Authority<br/>e.g. Estonia]
    end

    R1 -->|Rental Income| SPV
    R2 -->|Rental Income| SPV
    R3 -->|Revenue / Profit| SPV

    SPV -->|Issues Tokens| BK
    BK --> ST
    BK --> YT

    SPV -->|Opens Account| MON
    MON -->|Fiat IBAN| SPV
    MON -->|Mints EURe| TREAS

    TREAS -->|Locked Yield| SC
    SC -->|NAV Accrual| ST
    SC -->|Governance Votes| GOV
    SC -->|Optional Redemption| TH1
    SC -->|Optional Redemption| TH2
    SC -->|Auto-Tax Routing| TAX

    TH1 -->|Buys Tokens| BK
    TH2 -->|Buys Tokens| BK
    GOV -->|Votes on Reinvestment| SC
```

## Description

High-level system architecture showing the relationship between real-world assets, the SPV entity, on-chain components, and participants.

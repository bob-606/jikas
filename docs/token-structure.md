# Token Structure

```mermaid
classDiagram
    class SPV {
        +String jurisdiction
        +String iban
        +String evmWallet
        +issueSecurityTokens()
        +issueYieldTokens()
        +manageTreasury()
        +distributeVotingRights()
    }

    class SecurityToken {
        +String tokenId
        +String holder
        +uint256 quantity
        +uint256 navPerToken
        +bool isTransferable
        +vote()
        +sell()
        +redeem()
    }

    class YieldToken {
        +String tokenId
        +String holder
        +uint256 quantity
        +uint256 accruedValue
        +bool isLocked
        +claimRevenue()  // only if unlocked
        +voteOnReinvestment()
    }

    class LockedTreasury {
        +uint256 totalLockedEURe
        +uint256 totalLockedFiat
        +lockFunds()
        +unlockForProposal()
        +calculateNAV()
        +splitRedemption()
    }

    class Governance {
        +proposeReinvestment()
        +vote()
        +executeProposal()
        +setTaxRules()
    }

    SPV "1" --> "*" SecurityToken : issues
    SPV "1" --> "*" YieldToken : issues
    SPV "1" --> "1" LockedTreasury : owns
    SPV "1" --> "1" Governance : enables
    SecurityToken --> LockedTreasury : derives NAV from
    YieldToken --> LockedTreasury : accrues value from
    Governance --> LockedTreasury : controls unlock
```

## Description

Class diagram showing the core entities — SPV, Security Tokens, Yield Tokens, Locked Treasury, and Governance — and their relationships.

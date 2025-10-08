# DIVER-DWX-BE: Cross-Chain Bridge Service

## Overview

DIVER-DWX-BE is a bidirectional bridge service that enables secure token transfers between Ethereum (chainId=1) and Diver Chain (chainId=5566). The "DWX" nomenclature supports bridging **ANY** wrapped coin, such as:
- WBTC (Ethereum) ” DWBTC (Diver)
- WXRP (Ethereum) ” DWXRP (Diver)
- WSOL (Ethereum) ” DWSOL (Diver)

The system leverages the DIVER-Ethereum-Indexer for event monitoring and uses a multi-signature (2-of-3) validation mechanism to ensure secure cross-chain transfers.

## Architecture

### Components

```mermaid
graph TB
    subgraph "Ethereum Chain (chainId=1)"
        EC[ERC-20 Contracts]
        EBC[Bridge Contract]
    end

    subgraph "Diver Chain (chainId=5566)"
        DC[ERC-20 Contracts]
        DBC[Bridge Contract]
    end

    subgraph "Infrastructure"
        EI[DIVER-Ethereum-Indexer]
        PS[Google Pub/Sub]
        SP[Google Spanner]
    end

    subgraph "Validators"
        S1[Signer 1]
        S2[Signer 2]
        S3[Signer 3]
    end

    EC --> EI
    DC --> EI
    EI --> PS
    PS --> S1
    PS --> S2
    PS --> S3
    S1 --> SP
    S2 --> SP
    S3 --> SP
    S1 --> EBC
    S2 --> EBC
    S3 --> EBC
    S1 --> DBC
    S2 --> DBC
    S3 --> DBC
```

### Key Components

1. **DIVER-Ethereum-Indexer**: Monitors blockchain events on both Ethereum and Diver chains, publishing them to Google Pub/Sub
2. **Google Pub/Sub**: Message broker for distributing blockchain events to signers with chainId filtering
3. **Google Spanner**: Distributed database for signature coordination and state management
4. **Multi-Sig Validators**: Three independent signers that validate and execute bridge transactions (2-of-3 threshold)
5. **Smart Contracts**: ERC-20 compatible contracts on both chains with bridge functionality

## Bridge-In Process (Ethereum ’ Diver Chain)

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant EthContract as Ethereum Contract
    participant Indexer as DIVER-Ethereum-Indexer
    participant PubSub as Google Pub/Sub
    participant Signer1 as Signer 1
    participant Signer2 as Signer 2
    participant Signer3 as Signer 3
    participant Spanner as Google Spanner
    participant DiverContract as Diver Contract

    User->>User: Connect wallet to Diver chain
    User->>EthContract: Call bridge-in (lock tokens)
    EthContract->>Indexer: Emit BridgeIn event
    Note over EthContract: BridgeIn(from, to, netAmount, fee, feeReceiver)

    Indexer->>PubSub: Publish event (chainId=1)
    PubSub->>Signer1: Receive BridgeIn event
    PubSub->>Signer2: Receive BridgeIn event
    PubSub->>Signer3: Receive BridgeIn event

    par Signer 1 Processing
        Signer1->>Signer1: Acquire lock (public key)
        Signer1->>Spanner: Insert/Read record (event="BridgeIn")
        Signer1->>Signer1: Calculate signature
        Signer1->>Spanner: Check signature count (< 2/3?)
        Signer1->>EthContract: SubmitBridgeInSignature(sig, request)
        Signer1->>Spanner: Update signature
        Signer1->>Signer1: Release lock
    and Signer 2 Processing
        Signer2->>Signer2: Acquire lock (public key)
        Signer2->>Spanner: Insert/Read record (event="BridgeIn")
        Signer2->>Signer2: Calculate signature
        Signer2->>Spanner: Check signature count (< 2/3?)
        Signer2->>EthContract: SubmitBridgeInSignature(sig, request)
        Signer2->>Spanner: Update signature
        Signer2->>Signer2: Release lock
    and Signer 3 Processing
        Signer3->>Signer3: Acquire lock (public key)
        Signer3->>Spanner: Insert/Read record (event="BridgeIn")
        Signer3->>Signer3: Calculate signature
        Signer3->>Spanner: Check signature count (< 2/3?)
        Signer3->>EthContract: SubmitBridgeInSignature(sig, request)
        Signer3->>Spanner: Update signature
        Signer3->>Signer3: Release lock
    end

    EthContract->>Indexer: Emit CollectedEnoughBridgeInSignature
    Note over EthContract: CollectedEnoughBridgeInSignature(signer, hashMsg, requiredSignatures)

    Indexer->>PubSub: Publish event (chainId=1)
    PubSub->>Signer1: Receive CollectedEnoughBridgeInSignature
    PubSub->>Signer2: Receive CollectedEnoughBridgeInSignature
    PubSub->>Signer3: Receive CollectedEnoughBridgeInSignature

    Note over Signer1,Signer3: Race condition: only one signer executes

    Signer1->>Signer1: Acquire lock (public key)
    Signer1->>EthContract: Read BridgeIn message
    Signer1->>Spanner: Try update "BridgeIn" ’ "CollectedEnoughBridgeInSignature"
    alt Update successful (optimistic lock acquired)
        Signer1->>DiverContract: ExecuteBridgeIn(message)
        DiverContract->>DiverContract: Mint DWX tokens
        DiverContract->>Indexer: Emit BridgeInCompleted
        Note over DiverContract: BridgeInCompleted(recipient, amount, txHash)
        Signer1->>Spanner: Update tx_hash
        Signer1->>Signer1: Release lock

        Indexer->>PubSub: Publish event (chainId=1)
        PubSub->>Signer1: Receive BridgeInCompleted
        PubSub->>Signer2: Receive BridgeInCompleted
        PubSub->>Signer3: Receive BridgeInCompleted

        Signer1->>Spanner: Update "CollectedEnoughBridgeInSignature" ’ "BridgeInCompleted" with txHash
    else Update failed (already processed)
        Signer1->>Signer1: Release lock
        Note over Signer1: Another signer already executed
    end

    DiverContract->>User: DWX tokens minted
```

### Bridge-In Steps

1. User connects wallet to Diver chain
2. User initiates bridge-in by calling Ethereum contract, which locks tokens and emits `BridgeIn` event
3. Indexer publishes event to Google Pub/Sub with `chainId=1` attribute
4. All signers receive the event and process independently:
   - Acquire distributed lock based on their public key
   - Insert/read record in Spanner with `event="BridgeIn"`
   - Calculate signature for the BridgeIn message
   - Submit signature to Ethereum contract if threshold not met
   - Update Spanner with signature
   - Release lock
5. Ethereum contract collects 2-of-3 signatures and emits `CollectedEnoughBridgeInSignature`
6. Indexer publishes completion event to Pub/Sub
7. Signers race to execute (optimistic locking):
   - First signer to update Spanner from `"BridgeIn"` ’ `"CollectedEnoughBridgeInSignature"` wins
   - Winner calls `ExecuteBridgeIn` on Diver contract
   - Diver contract mints DWX tokens and emits `BridgeInCompleted`
8. Signers update Spanner record to `"BridgeInCompleted"` with transaction hash

## Bridge-Out Process (Diver Chain ’ Ethereum)

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant DiverContract as Diver Contract
    participant Indexer as DIVER-Ethereum-Indexer
    participant PubSub as Google Pub/Sub
    participant Signer1 as Signer 1
    participant Signer2 as Signer 2
    participant Signer3 as Signer 3
    participant Spanner as Google Spanner
    participant EthContract as Ethereum Contract

    User->>User: Connect wallet to Diver chain
    User->>DiverContract: Call bridge-out (lock tokens)
    DiverContract->>Indexer: Emit BridgeOut event
    Note over DiverContract: BridgeOut(from, to, netAmount, fee, feeReceiver)

    Indexer->>PubSub: Publish event (chainId=5566)
    PubSub->>Signer1: Receive BridgeOut event
    PubSub->>Signer2: Receive BridgeOut event
    PubSub->>Signer3: Receive BridgeOut event

    par Signer 1 Processing
        Signer1->>Signer1: Acquire lock (public key)
        Signer1->>Spanner: Insert/Read record (event="BridgeOut")
        Signer1->>Signer1: Calculate signature
        Signer1->>Spanner: Check signature count (< 2/3?)
        Signer1->>DiverContract: SubmitBridgeOutSignature(sig, request)
        Signer1->>Spanner: Update signature
        Signer1->>Signer1: Release lock
    and Signer 2 Processing
        Signer2->>Signer2: Acquire lock (public key)
        Signer2->>Spanner: Insert/Read record (event="BridgeOut")
        Signer2->>Signer2: Calculate signature
        Signer2->>Spanner: Check signature count (< 2/3?)
        Signer2->>DiverContract: SubmitBridgeOutSignature(sig, request)
        Signer2->>Spanner: Update signature
        Signer2->>Signer2: Release lock
    and Signer 3 Processing
        Signer3->>Signer3: Acquire lock (public key)
        Signer3->>Spanner: Insert/Read record (event="BridgeOut")
        Signer3->>Signer3: Calculate signature
        Signer3->>Spanner: Check signature count (< 2/3?)
        Signer3->>DiverContract: SubmitBridgeOutSignature(sig, request)
        Signer3->>Spanner: Update signature
        Signer3->>Signer3: Release lock
    end

    DiverContract->>Indexer: Emit CollectedEnoughBridgeOutSignature
    Note over DiverContract: CollectedEnoughBridgeOutSignature(signer, hashMsg, requiredSignatures)

    Indexer->>PubSub: Publish event (chainId=5566)
    PubSub->>Signer1: Receive CollectedEnoughBridgeOutSignature
    PubSub->>Signer2: Receive CollectedEnoughBridgeOutSignature
    PubSub->>Signer3: Receive CollectedEnoughBridgeOutSignature

    Note over Signer1,Signer3: Race condition: only one signer executes

    Signer1->>Signer1: Acquire lock (public key)
    Signer1->>DiverContract: Read BridgeOut message
    Signer1->>Spanner: Try update "BridgeOut" ’ "CollectedEnoughBridgeOutSignature"
    alt Update successful (optimistic lock acquired)
        Signer1->>EthContract: ExecuteBridgeOut(message)
        EthContract->>EthContract: Unlock/mint WX tokens
        EthContract->>Indexer: Emit BridgeOutCompleted
        Note over EthContract: BridgeOutCompleted(recipient, amount, txHash)
        Signer1->>Spanner: Update tx_hash
        Signer1->>Signer1: Release lock

        Indexer->>PubSub: Publish event (chainId=5566)
        PubSub->>Signer1: Receive BridgeOutCompleted
        PubSub->>Signer2: Receive BridgeOutCompleted
        PubSub->>Signer3: Receive BridgeOutCompleted

        Signer1->>Spanner: Update "CollectedEnoughBridgeOutSignature" ’ "BridgeOutCompleted" with txHash
    else Update failed (already processed)
        Signer1->>Signer1: Release lock
        Note over Signer1: Another signer already executed
    end

    EthContract->>User: WX tokens unlocked/minted
```

### Bridge-Out Steps

1. User connects wallet to Diver chain
2. User initiates bridge-out by calling Diver contract, which locks tokens and emits `BridgeOut` event
3. Indexer publishes event to Google Pub/Sub with `chainId=5566` attribute
4. All signers receive the event and process independently:
   - Acquire distributed lock based on their public key
   - Insert/read record in Spanner with `event="BridgeOut"`
   - Calculate signature for the BridgeOut message
   - Submit signature to Diver contract if threshold not met
   - Update Spanner with signature
   - Release lock
5. Diver contract collects 2-of-3 signatures and emits `CollectedEnoughBridgeOutSignature`
6. Indexer publishes completion event to Pub/Sub
7. Signers race to execute (optimistic locking):
   - First signer to update Spanner from `"BridgeOut"` ’ `"CollectedEnoughBridgeOutSignature"` wins
   - Winner calls `ExecuteBridgeOut` on Ethereum contract
   - Ethereum contract unlocks/mints WX tokens and emits `BridgeOutCompleted`
8. Signers update Spanner record to `"BridgeOutCompleted"` with transaction hash

## Smart Contract Events

### Bridge-In Events

```solidity
// Emitted when user initiates bridge-in on Ethereum
event BridgeIn(
    address indexed from,
    address indexed to,
    uint256 netAmount,
    uint256 fee,
    address indexed feeReceiver
);

// Emitted when 2/3 signatures collected on Ethereum
event CollectedEnoughBridgeInSignature(
    address indexed signer,
    bytes32 indexed hashMsg,
    uint256 requiredSignatures
);

// Emitted when DWX tokens minted on Diver chain
event BridgeInCompleted(
    address indexed recipient,
    uint256 amount,
    bytes32 txHash
);
```

### Bridge-Out Events

```solidity
// Emitted when user initiates bridge-out on Diver
event BridgeOut(
    address indexed from,
    address indexed to,
    uint256 netAmount,
    uint256 fee,
    address indexed feeReceiver
);

// Emitted when 2/3 signatures collected on Diver
event CollectedEnoughBridgeOutSignature(
    address indexed signer,
    bytes32 indexed hashMsg,
    uint256 requiredSignatures
);

// Emitted when WX tokens unlocked/minted on Ethereum
event BridgeOutCompleted(
    address indexed recipient,
    uint256 amount,
    bytes32 txHash
);
```

## Technical Specifications

### Chain IDs
- **Ethereum**: chainId = 1
- **Diver Chain**: chainId = 5566

### Security Mechanisms

1. **Multi-Signature Validation**: 2-of-3 threshold signature requirement
2. **Distributed Locking**: Prevents duplicate processing using public key-based locks
3. **Optimistic Locking**: Database-level concurrency control ensures single execution
4. **Idempotency**: Handles `AlreadyExist` errors gracefully
5. **State Tracking**: Comprehensive event lifecycle in Google Spanner

### State Machine

```
BridgeIn/BridgeOut
  ’ CollectedEnoughBridgeInSignature/CollectedEnoughBridgeOutSignature
  ’ BridgeInCompleted/BridgeOutCompleted
```

### Data Storage (Google Spanner)

Each bridge operation maintains a record with:
- Event type (BridgeIn/BridgeOut/Collected.../Completed)
- Signatures array (up to 3 signatures)
- Transaction hash (populated on completion)
- Optimistic lock flag for execution coordination

## Error Handling

- **AlreadyExist**: Transaction already processed by another signer (mark as done)
- **Insufficient Signatures**: Wait for more signers to submit signatures
- **Lock Acquisition Failure**: Retry or skip (another signer is processing)
- **Database Update Conflict**: Another signer won the race (skip execution)

## Prerequisites

- DIVER-Ethereum-Indexer configured and running
- Google Pub/Sub topics configured with chainId attributes
- Google Spanner instance provisioned
- 3 validator signers with funded wallets on both chains
- ERC-20 compatible bridge contracts deployed on both chains

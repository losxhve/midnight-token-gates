# Bounty #68: Verifying Asset Ownership & Membership Using Token Gates on Midnight

> **Midnight Blockchain** — Privacy-preserving smart contracts with zero-knowledge proofs

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Privacy on Midnight: Shielded vs Unshielded](#2-privacy-on-midnight-shielded-vs-unshielded)
3. [Token Gating Basics](#3-token-gating-basics)
4. [NFT Architecture on Midnight](#4-nft-architecture-on-midnight)
5. [Anonymous Membership Proofs](#5-anonymous-membership-proofs)
6. [Code Walkthrough](#6-code-walkthrough)
7. [Deployment Guide](#7-deployment-guide)
8. [Testing Scenarios](#8-testing-scenarios)
9. [Real-World Use Cases](#9-real-world-use-cases)
10. [Conclusion & Further Resources](#10-conclusion--further-resources)

---

## 1. Introduction

**Token gating** is a mechanism that restricts access to content, features, or services based on ownership of a specific token (NFT, fungible token, or membership pass). Traditional token gating on public blockchains (Ethereum, Solana) is fully transparent — anyone can see who holds what.

**Midnight** solves this privacy gap. With Midnight's zero-knowledge capabilities, you can:

- Verify that someone holds a **specific token** without revealing their full portfolio
- Prove **anonymous membership** — "I am a member" without revealing *which* member
- Build **shielded NFTs** where ownership is private by default
- Combine **public and private** gates in a single contract

This tutorial walks through a complete `token-gates.compact` contract that demonstrates all of these patterns.

---

## 2. Privacy on Midnight: Shielded vs Unshielded

Midnight introduces a fundamental distinction that every developer must understand:

### Unshielded (Public) State

| Property | Detail |
|----------|--------|
| Visibility | Visible to **everyone** on-chain |
| Cost | Cheapest (no ZK overhead) |
| Use case | Public allowlists, verifiable claims, transparency |
| Example | `public_allowlist: Set<ContractAddress>` |

### Shielded (Private) State

| Property | Detail |
|----------|--------|
| Visibility | Visible **only to participants** (caller + contract) |
| Cost | Higher (ZK proof generation) |
| Use case | Private ownership, anonymous voting, confidential identities |
| Example | `shielded.owned_tokens: Map<ContractAddress, Set<Uint64>>` |

### Key Insight

Shielded state in Midnight is **not just encrypted** — it's backed by zero-knowledge proofs. When you read from shielded state, the runtime generates a ZK proof that the data is correct *without revealing the data itself*.

```
Public (unshielded)      Private (shielded)
    |                          |
    v                          v
[Anyone can query]      [Only caller + contract]
    |                          |
    v                          v
Simple gas cost        ZK proof generation cost
```

---

## 3. Token Gating Basics

Token gating answers one question:

> **"Does this address hold a specific token?"**

### Simple Public Gate (Unshielded)

```
if public_allowlist.contains(caller):
    grant_access()
```

- Fully transparent
- Anyone can see who is allowed
- Low cost, fast verification

### Simple Private Gate (Shielded)

```
// Only the caller and contract know the result
if shielded.owned_tokens.contains(caller, token_id):
    grant_access()
```

- Identity is protected
- ZK proof ensures correctness
- Higher gas cost

### Hybrid Gate (Best of Both)

```
// Try cheap public gate first, fall back to ZK
if public_allowlist.contains(caller):
    return true
else:
    return prove_anonymous_membership()
```

This is the pattern we implement in our example contract.

---

## 4. NFT Architecture on Midnight

Midnight supports two NFT models:

### Unshielded (Public) NFTs

```
State:
  public_allowlist: Set<ContractAddress>  // Anyone can see

Functions:
  mint_public_nft(recipient, uri)         // Visible on-chain
  verify_unshielded_holder(address)       // Anyone can query
```

**Pros:** Simple, cheap, composable with external tools
**Cons:** No privacy — everyone sees your NFTs

### Shielded (Private) NFTs

```
Private State:
  owned_tokens: Map<ContractAddress, Set<Uint64>>  // Only holder knows

Public State:
  anon_membership_root: Hash  // Merkle root of all holders

Functions:
  mint_shielded_nft(uri)              // Only caller & minter know
  prove_anonymous_membership()        // ZK proof of membership
  transfer_shielded_nft(token_id, to) // Private transfer
```

**Pros:** Full privacy, anonymous proofs, confidential transfers
**Cons:** More complex, higher cost, harder to compose externally

### Comparison Table

| Aspect | Unshielded NFT | Shielded NFT |
|--------|---------------|--------------|
| Who sees owner? | Everyone | Only owner + minter |
| Transfer privacy | Public | Private |
| Gas cost | Low | Medium-High |
| ZK proof required | No | Yes |
| Composability | High (external indexers) | Low (shielded) |
| Use case | Simple gating, POAPs | Private collections, anonymous access |

---

## 5. Anonymous Membership Proofs

This is the crown jewel of Midnight's capabilities.

### The Problem

Traditional token gating:
```
User A: "I hold Token #42"
Server: "Show me your wallet"
User A: [reveals entire wallet]
Server: "OK, access granted (now I know your full portfolio)"
```

### The Midnight Solution

```
User A: [generates ZK proof]
Server: "Proof verified ✓"
Server: *does not learn* which token, which ID, or User A's identity
```

### How It Works (Simplified)

1. **Merkle Tree Construction**: All shielded NFT holders are leaves in a Merkle tree
2. **Public Root**: The root hash is stored on-chain (public)
3. **ZK Proof Generation**: The holder generates a proof that they are *a leaf* in the tree, without revealing *which leaf*
4. **On-Chain Verification**: The contract verifies the ZK proof against the public root

```
          Public Root
         /            \
       /                \
     /                    \
   [Hash]               [Hash]
  /      \             /      \
[A]      [B]         [C]      [D]
                        ^
                        |
                   User C proves they
                   are in this tree
                   without saying which leaf
```

### What the Verifier Learns

| Learned | Not Learned |
|---------|-------------|
| User holds at least 1 token | Which token ID |
| Proof is valid | User's address |
| Timestamp of proof | User's full balance |
| | User's token metadata |

---

## 6. Code Walkthrough

Our contract at `contracts/token-gates.compact` implements all the patterns above. Here's a detailed breakdown.

### 6.1 State Definitions

```compact
// Public state
struct TokenGateState {
    shielded_nfts: Map<ContractAddress, NFTMetadata>,
    public_allowlist: Set<ContractAddress>,
    anon_membership_root: Hash,
    total_supply: Counter,
    owner: ContractAddress,
}

// Private (shielded) state
struct ShieldedOwnership {
    owned_tokens: Map<ContractAddress, Set<Uint64>>,
    membership_commitment: Hash,
}
```

### 6.2 Public Token Minting

```compact
function mint_public_nft(recipient: ContractAddress, uri: String) {
    require(caller() == state.owner, "Only owner can mint");
    let token_id = state.total_supply.increment();
    state.public_allowlist.insert(recipient);
    emit TokenMinted {
        token_id: token_id,
        recipient: recipient,     // PUBLIC — anyone can see
        is_shielded: false,
    };
}
```

### 6.3 Shielded Token Minting

```compact
function mint_shielded_nft(uri: String) -> Uint64 {
    require(caller() == state.owner, "Only owner can mint");
    let token_id = state.total_supply.increment();
    let recipient = caller();
    
    // Store in SHIELDED state — only caller & contract see
    state.shielded_nfts.insert(recipient, NFTMetadata {...});
    
    // Update private ownership — ONLY holder sees this
    let user_tokens = shielded.owned_tokens.get_or_default(recipient, Set::new());
    user_tokens.insert(token_id);
    shielded.owned_tokens.insert(recipient, user_tokens);
    
    // Update Merkle tree for anonymous proofs
    _update_membership_tree(recipient);
}
```

### 6.4 Simple Public Gate

```compact
function verify_unshielded_holder(address: ContractAddress) -> Boolean {
    return state.public_allowlist.contains(address);
}
```

Anyone can call this. The result is public. Use this for low-stakes gating where privacy isn't needed.

### 6.5 Anonymous Membership Proof

```compact
function prove_anonymous_membership() -> Boolean {
    let caller_addr = caller();
    let user_tokens = shielded.owned_tokens.get_or_default(caller_addr, Set::new());
    require(!user_tokens.is_empty(), "Caller owns no tokens");
    
    // ZK proof: "I am in the Merkle tree" without revealing which leaf
    let membership_proof = _generate_membership_proof(caller_addr);
    require(
        verify_merkle_proof(state.anon_membership_root, membership_proof),
        "Invalid membership proof"
    );
    
    emit MembershipVerified {
        token_id: 0u64,  // HIDDEN — verifier doesn't learn the ID
        timestamp: now(),
    };
    
    return true;
}
```

### 6.6 Hybrid Gate

```compact
function hybrid_gate_access() -> Boolean {
    let caller_addr = caller();
    
    // Cheap path: public allowlist
    if (state.public_allowlist.contains(caller_addr)) {
        return true;
    }
    
    // Private path: ZK membership proof
    return prove_anonymous_membership();
}
```

### 6.7 Shielded Transfer

```compact
function transfer_shielded_nft(token_id: Uint64, new_owner: ContractAddress) {
    // Private ownership check
    let caller_tokens = shielded.owned_tokens.get_or_default(caller_addr, Set::new());
    require(caller_tokens.contains(token_id), "Caller does not own this token");
    
    // Private transfer — no one else sees it
    caller_tokens.remove(token_id);
    shielded.owned_tokens.insert(caller_addr, caller_tokens);
    
    // ... add to new owner ...
    // ... update Merkle trees ...
}
```

---

## 7. Deployment Guide

### Prerequisites

```bash
# Install Midnight toolchain
# (Refer to Midnight docs for latest installation)
curl -sSL https://get.midnight.sh | bash

# Verify installation
midnight --version

# Clone or create your project
mkdir -p my-token-gate && cd my-token-gate
mkdir contracts
```

### Compile the Contract

```bash
# Compile the .compact file
midnight compile contracts/token-gates.compact

# Output: contracts/token-gates.compiled
```

### Deploy to Testnet

```bash
# Deploy with constructor arguments
midnight deploy contracts/token-gates.compiled \
    --arg owner:"0xYourAddressHere" \
    --network testnet

# Output: Contract deployed at 0xDeployedAddress
```

### Interact via CLI

```bash
# Mint a public NFT
midnight call 0xDeployedAddress mint_public_nft \
    --arg recipient:"0xRecipient" \
    --arg uri:"https://example.com/nft.json" \
    --network testnet

# Check public holder
midnight call 0xDeployedAddress verify_unshielded_holder \
    --arg address:"0xRecipient" \
    --network testnet

# Mint a shielded NFT (private)
midnight call 0xDeployedAddress mint_shielded_nft \
    --arg uri:"https://example.com/private-nft.json" \
    --network testnet

# Prove anonymous membership
midnight call 0xDeployedAddress prove_anonymous_membership \
    --network testnet
```

### Using TypeScript SDK

```typescript
import { MidnightClient } from '@midnight/midnight-sdk';

const client = new MidnightClient({
    network: 'testnet',
    privateKey: '0xYourPrivateKey',
});

const contract = client.loadContract('0xDeployedAddress');

// Mint public NFT
await contract.call('mint_public_nft', {
    recipient: '0xRecipient',
    uri: 'https://example.com/nft.json',
});

// Check public holder
const isHolder = await contract.call('verify_unshielded_holder', {
    address: '0xRecipient',
});
console.log('Is holder:', isHolder);

// Prove anonymous membership (generates ZK proof)
const isMember = await contract.call('prove_anonymous_membership');
console.log('Anonymous proof valid:', isMember);
```

---

## 8. Testing Scenarios

### Scenario 1: Simple Public Token Gate

```
Setup:
  - Owner mints public NFT for Alice
  - Owner mints public NFT for Bob

Test:
  1. Alice calls verify_unshielded_holder(Alice)    → true
  2. Bob calls verify_unshielded_holder(Bob)        → true
  3. Charlie calls verify_unshielded_holder(Charlie) → false
  4. Anyone can query Alice's status                 → visible
```

### Scenario 2: Shielded NFT with Anonymous Proof

```
Setup:
  - Owner mints shielded NFT for Alice (private)
  - Owner mints shielded NFT for Bob (private)

Test:
  1. Alice calls prove_anonymous_membership()       → true (ZK proof valid)
  2. Bob calls prove_anonymous_membership()         → true
  3. Charlie calls prove_anonymous_membership()     → false (no token)
  4. External observer queries who holds what        → sees ONLY the Merkle root
  5. External observer cannot tell Alice from Bob    → privacy preserved
```

### Scenario 3: Hybrid Gate

```
Setup:
  - Alice is in public_allowlist
  - Bob holds a shielded NFT (not in public list)
  - Charlie holds nothing

Test:
  1. Alice calls hybrid_gate_access()               → true (via public list, cheap)
  2. Bob calls hybrid_gate_access()                 → true (via ZK proof, private)
  3. Charlie calls hybrid_gate_access()             → false (no access)
```

### Scenario 4: Shielded Transfer Privacy

```
Setup:
  - Alice holds shielded NFT #1
  - Bob holds nothing

Test:
  1. Alice transfers NFT #1 to Bob                  → succeeds (private)
  2. Alice calls prove_anonymous_membership()       → false (transferred)
  3. Bob calls prove_anonymous_membership()         → true (now holds)
  4. Observer sees Merkle root changed              → cannot track who transferred
```

---

## 9. Real-World Use Cases

### 9.1 Private DAO Membership

**Problem:** A DAO wants to allow only NFT holders to vote, but members don't want to reveal their identity.

**Solution with Midnight:**
- Members hold shielded membership NFTs
- Voting uses `prove_anonymous_membership()` to verify eligibility
- Votes are cast anonymously via ZK proofs
- Result: DAO knows all voters are legitimate; no one knows who voted how

### 9.2 Confidential Gated Content

**Problem:** A content platform wants to gate premium articles behind NFT ownership without tracking users.

**Solution with Midnight:**
- Users mint shielded access NFTs
- Content access uses hybrid gate (public allowlist for sponsors, shielded for subscribers)
- Platform never learns which user accessed what

### 9.3 Private Token-Gated Airdrops

**Problem:** A project wants to airdrop to NFT holders but doesn't want to publish the holder list (avoid MEV bots).

**Solution with Midnight:**
- Holders prove membership via `prove_anonymous_membership()`
- Contract verifies eligibility without revealing who claimed
- Bots cannot target specific holders

### 9.4 Enterprise KYC Without Data Leakage

**Problem:** A regulated DeFi protocol needs to verify users are KYC'd without storing PII on-chain.

**Solution with Midnight:**
- KYC provider issues shielded membership NFTs
- Protocol calls `prove_anonymous_membership()` before allowing trades
- PII never touches the blockchain

---

## 10. Conclusion & Further Resources

### Key Takeaways

1. **Midnight enables privacy-preserving token gating** — verify ownership without exposing identity
2. **Shielded vs Unshielded** is a fundamental design choice that affects privacy, cost, and composability
3. **Anonymous membership proofs** are the killer feature — prove you belong without revealing who you are
4. **Hybrid gates** let you optimize: cheap public checks first, ZK proofs fallback
5. **Private transfers** maintain privacy throughout the NFT lifecycle

### When to Use Which Pattern

| Need | Pattern |
|------|---------|
| Simple, public access control | Unshielded token gate |
| Private ownership, anonymous verification | Shielded NFT + anonymous proof |
| Mixed user base (public + private) | Hybrid gate |
| Confidential transfers | Shielded transfer |
| Low gas cost | Unshielded |
| Maximum privacy | Shielded |

### Further Reading

- [Midnight Developer Docs](https://docs.midnight.network)
- [Midnight Compact Language Reference](https://docs.midnight.network/compact)
- [Zero-Knowledge Proofs on Midnight](https://docs.midnight.network/zk)
- [Midnight SDK (TypeScript)](https://www.npmjs.com/package/@midnight/midnight-sdk)
- [Bounty #68 Original Spec](https://github.com/midnight-bounties/68-asset-ownership)

---

## Appendix: Contract Reference

### File: `contracts/token-gates.compact`

| Function | Type | Privacy | Description |
|----------|------|---------|-------------|
| `mint_public_nft` | Public | Unshielded | Mint a publicly visible NFT |
| `verify_unshielded_holder` | Query | Unshielded | Check if address holds public token |
| `add_to_allowlist` | Public | Unshielded | Add address to public allowlist |
| `remove_from_allowlist` | Public | Unshielded | Remove from public allowlist |
| `mint_shielded_nft` | Public | Shielded | Mint a private NFT |
| `prove_anonymous_membership` | Query | Shielded | ZK proof of membership |
| `transfer_shielded_nft` | Public | Shielded | Private NFT transfer |
| `hybrid_gate_access` | Query | Hybrid | Public check + ZK fallback |

---

*Created for Midnight Bounty #68 — Verifying Asset Ownership and Membership*

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

# ink! v6 Developer Curriculum & Roadmap

**Proposed by:** Ibrahim Rabiu  
**Telegram:** @Alhibb  
**X (Twitter):** I_BakonDare

---

## <i class="fa-solid fa-map"></i> Overview

This curriculum represents a complete technical education pathway designed to guide developers from absolute zero to professional competency. The roadmap transitions learners through **Beginner** → **Intermediate** → **Advanced** → **Production-Ready Smart Contract Engineer**.

**Key focus areas include:**
*   Rust fundamentals for blockchain
*   Polkadot & Substrate architecture basics
*   ink! v6 smart contract development
*   Storage patterns and PSP standards
*   Cross-contract architecture and XCM design
*   Security, auditing, and production deployment

**Optimized for:**
*   <i class="fa-solid fa-user"></i> Independent Developers
*   <i class="fa-solid fa-users"></i> DevRel Teams
*   <i class="fa-solid fa-laptop-code"></i> Bootcamps, Workshops & Hackathons
*   <i class="fa-solid fa-building"></i> Web3 Organizations (Internal Training)
*   <i class="fa-solid fa-university"></i> Universities (Polkadot Tracks)

---

## <i class="fa-solid fa-layer-group"></i> Curriculum Structure

The curriculum is divided into **5 major layers**, systematically building complexity.

1.  **Foundations Layer** (Rust & Blockchain Theory)
2.  **Beginner ink! Layer** (Syntax, Tooling, First Deployment)
3.  **Intermediate ink! Layer** (Standards, Upgrades, Optimization)
4.  **Advanced ink! Layer** (Architecture, Security, XCM)
5.  **Production Layer** (Release Engineering)

---

## 1. Foundations Layer
**Goal:** Enable absolute beginners to gain the Rust and blockchain fundamentals required to understand ink!.

### Module 1 — Rust Primer for ink! Developers
*   **Difficulty:** Absolute Beginner
*   **Goal:** A minimal, practical Rust crash course tailored specifically to smart contract constraints.
*   **Topics:**
    *   Ownership, borrowing, and references
    *   Structs, traits, and enums
    *   Implementations and generics
    *   Pattern matching and Error handling (Result, Option)
    *   Macros and Modules
    *   `no_std` mode and Wasm constraints
*   **Hands-On Exercise:** Build a mini Rust calculator and a state machine using enums.
*   **Outcome:** Developer can read and write Rust confidently enough to work in the ink! environment.

### Module 2 — Blockchain & Smart Contract Fundamentals
*   **Difficulty:** Absolute Beginner
*   **Goal:** Build the conceptual foundation before writing code.
*   **Topics:**
    *   What is a blockchain?
    *   Polkadot architecture: Parachains vs. System Chains
    *   Nodes, extrinsics, and transactions
    *   Smart contract determinism (Wasm vs EVM)
    *   Gas, metering, and execution refunds
    *   The Polkadot Account Model
*   **Hands-On Exercise:** Diagram a smart contract lifecycle.
*   **Outcome:** Developer understands blockchain execution and Polkadot’s specific architecture.

---

## 2. Beginner ink! v6 Layer
**Goal:** Learn ink! v6 basics, tooling, and how to build and deploy the first contracts.

### Module 3 — Introduction to Polkadot Smart Contracts
*   **Difficulty:** Beginner
*   **Goal:** Understand the "Why" and "Where" of ink!.
*   **Topics:**
    *   Why Wasm-based smart contracts?
    *   ink! vs. Solidity
    *   Role of `substrate-contracts-node`
    *   Contract storage and execution environments
    *   Metadata generation
*   **Outcome:** Developer understands the role of ink! on Polkadot.

### Module 4 — ink! v6 Core Concepts
*   **Difficulty:** Beginner
*   **Goal:** Master the building blocks of an ink! contract.
*   **Topics:**
    *   Structure of an ink! v6 contract
    *   The new v6 macro system
    *   Storage (`#[ink(storage)]`)
    *   Constructors (`#[ink(constructor)]`)
    *   Messages (`#[ink(message)]`)
    *   Events (`#[ink(event)]`) and Errors (`#[ink(error)]`)
*   **Hands-On Exercise:** Create a simple contract with a constructor, getter, and setter.
*   **Outcome:** Developer can understand and write simple ink! contract logic.

### Module 5 — Setting Up the Toolchain
*   **Difficulty:** Beginner
*   **Goal:** Configure a robust development environment.
*   **Topics:**
    *   Rust stable + nightly toolchains
    *   `cargo-contract` v4+ installation
    *   Running `substrate-contracts-node`
    *   VSCode + Rust Analyzer + Clippy setup
    *   Understanding `.contract` bundles
*   **Outcome:** Developer can build and deploy ink! contracts locally.

### Module 6 — Your First ink! v6 Contract
*   **Difficulty:** Beginner
*   **Goal:** Full walkthrough: Code → Compile → Deploy → Interact.
*   **Topics:**
    *   Project structure
    *   Implementing a counter
    *   Understanding build artifacts
    *   Deploying via Polkadot.js
*   **Project:** "Hello Contract" / Counter.
*   **Outcome:** Developer has manually deployed their first code.

### Module 7 — Beginner ink! Projects
*   **Difficulty:** Beginner
*   **Goal:** Repetition and application of basics.
*   **Projects:**
    *   To-do List Contract
    *   Notes Contract with Events
    *   Game: "Guess the Number"
    *   Basic Voting Contract
    *   Key-Value Database
*   **Outcome:** Developer becomes comfortable writing basic smart contracts independently.

### Module 8 — Interaction Using Polkadot.js Apps
*   **Difficulty:** Beginner
*   **Goal:** Master manual contract interaction.
*   **Topics:**
    *   Instantiating contracts
    *   Calling messages and viewing storage
    *   Verifying types and reading events
    *   Managing gas limits
*   **Outcome:** Developer can interact confidently with live contracts.

### Module 9 — Frontend Integration Basics
*   **Difficulty:** Beginner
*   **Goal:** Connect ink! logic to a web interface.
*   **Topics:**
    *   Using `@polkadot/api`
    *   Connecting accounts and sending extrinsics
    *   Reading storage and handling multi-value results
*   **Project:** UI for the Counter and To-Do List contracts.
*   **Outcome:** Developer understands full-stack dApp integration.

---

## 3. Intermediate ink! v6 Layer
**Goal:** Build real-world, maintainable, multi-contract systems using established standards.

### Module 10 — Cross-Contract Calls
*   **Difficulty:** Intermediate
*   **Goal:** Understand inter-contract communication.
*   **Topics:**
    *   Caller vs. Callee architecture
    *   Selector hashing
    *   `call::build` methodology
    *   Gas forwarding, limits, and reentrancy
*   **Project:** Multi-contract wallet system.
*   **Outcome:** Developer is able to compose multi-contract systems.

### Module 11 — Token Standards: PSP22, PSP34, PSP37
*   **Difficulty:** Intermediate
*   **Goal:** Implement standard assets (Fungible, NFT, Multi-token).
*   **Topics:**
    *   PSP22 (Fungible Tokens)
    *   PSP34 (NFTs)
    *   PSP37 (Multi-Tokens)
    *   Access control, approvals, and royalties
*   **Projects:** Custom Token and NFT Collection.
*   **Outcome:** Developer can create production-ready token systems.

### Module 12 — Modular & Multi-File Architecture
*   **Difficulty:** Intermediate
*   **Goal:** Structure scalable projects.
*   **Topics:**
    *   Internal modules and reusable traits
    *   Splitting logic into separate files
    *   Shared crates for types
*   **Project:** Modular Marketplace.
*   **Outcome:** Developer writes clean, scalable architectures.

### Module 13 — Upgradeable Smart Contracts
*   **Difficulty:** Intermediate
*   **Goal:** Manage contract lifecycles.
*   **Topics:**
    *   Proxy-based upgrades
    *   Storage layout stability
    *   State migration techniques
*   **Project:** Upgradeable Staking Contract.
*   **Outcome:** Developer understands how to maintain evolving contracts.

### Module 14 — Testing ink! Smart Contracts
*   **Difficulty:** Intermediate
*   **Goal:** Ensure reliability and safety.
*   **Topics:**
    *   Unit tests with `#[ink::test]`
    *   Off-chain environment mocking
    *   Testing errors, events, and cross-contract calls
    *   Fuzzing strategies
*   **Outcome:** Developer can test contracts thoroughly.

### Module 15 — Debugging & Diagnostics
*   **Difficulty:** Intermediate
*   **Topics:** `env::debug_println`, interpreting panics, tracing storage, diagnosing Wasm traps.

### Module 16 — Storage & Gas Optimization
*   **Difficulty:** Intermediate
*   **Topics:** Mapping vs Lazy, packed data structures, minimizing R/W operations, hashing strategies.

### Module 17 — Deploying to Live Networks
*   **Difficulty:** Intermediate
*   **Networks:** Astar, Aleph Zero, Phala, Contracts-Parachain.
*   **Topics:** Real gas costs, metadata verification, and safe deployment strategies.

---

## 4. Advanced ink! v6 Layer
**Goal:** Build complex systems, SDKs, cross-chain solutions, and secure apps.

### Module 18 — Advanced Multi-Contract Architecture
*   **Topics:** Orchestrating registries, factories, upgradable services, and DAO governance.

### Module 19 — Gas Engineering & Benchmarking
*   **Topics:** Micro-optimizations, code size reduction, and memory management.

### Module 20 — Custom Environment Implementations
*   **Topics:** Custom randomness, Chain Extensions, and contract-wide config traits.

### Module 21 — Unsafe Rust in ink!
*   **Topics:** Memory models in Wasm, FFI considerations, and when to avoid `unsafe`.

### Module 22 — Security Engineering & Auditing
*   **Topics:** Reentrancy, DoS patterns, storage collisions, access control flaws, and auditing methodologies.
*   **Project:** Perform a security audit on a previous project.

### Module 23 — SDK & Library Development
*   **Topics:** Designing reusable modules, domain-driven libraries, and improving DX.

### Module 24 — Cross-Chain ink! Contracts with XCM
*   **Topics:** XCM messaging basics, contract-to-pallet messaging, and multi-chain orchestration.
*   **Project:** Cross-chain payment router.

### Module 25 — Wallet Integration & Full dApp Architecture
*   **Topics:** Integrating Talisman/Subwallet, frontend caching, and UI/UX best practices.

---

## 5. Production Layer
**Goal:** Prepare for enterprise-grade releases.

### Module 26 — Production Deployment Standards
*   **Difficulty:** Advanced/Production
*   **Topics:**
    *   Documentation generation
    *   Linting and formatting requirements
    *   Versioning strategy and artifact management
    *   Mainnet release checklists
*   **Outcome:** Developer is ready for real enterprise deployments.

---

## <i class="fa-solid fa-list-ul"></i> Tutorials Summary

| Level | Tutorial | Duration (Approx) |
| :--- | :--- | :--- |
| **Beginner** | Rust Primer | 45 min |
| | First Contract & Tooling | 1 hr |
| | Events, Errors & Storage | 2 hrs |
| | Simple Frontend Integration | 1.5 hrs |
| **Intermediate** | Cross-Contract Calls | 1 hr |
| | PSP22 & PSP34 Implementation | 4 hrs |
| | Upgradeable Contracts | 2 hrs |
| | Testing & Optimization | 3.5 hrs |
| **Advanced** | Multi-Contract DAO | 3 hrs |
| | Security Audit Masterclass | 3 hrs |
| | SDK Creation | 3 hrs |
| | XCM Cross-Chain Contracts | 3 hrs |

---

## <i class="fa-solid fa-route"></i> Developer Journey

1.  **Phase 1: Foundations** — Rust proficiency and Blockchain theory.
2.  **Phase 2: Beginner** — "Hello World", local deployment, and simple dApps.
3.  **Phase 3: Intermediate** — Standards (PSP), testing, and gas optimization.
4.  **Phase 4: Advanced** — Ecosystem architecture, security, and XCM.
5.  **Phase 5: Production** — Documentation, auditing, and mainnet launch.

---

## <i class="fa-solid fa-gift"></i> Bonus & Community

### Engagement
*   <i class="fa-solid fa-video"></i> Weekly code-along sessions
*   <i class="fa-solid fa-code-branch"></i> Public GitHub template repos
*   <i class="fa-solid fa-phone"></i> Monthly ink! builders call
*   <i class="fa-solid fa-chalkboard-user"></i> Office hours and mentorship

### Workshop & Hackathon Ideas
*   **NFT Marketplace Bootcamp**
*   **Build a Multi-Contract DAO**
*   **On-chain Payment Streaming**
*   **Cross-chain Subscription Protocol**

### Certifications
*   <i class="fa-solid fa-certificate"></i> **ink! Foundations Certificate**
*   <i class="fa-solid fa-certificate"></i> **ink! Builder Certificate**
*   <i class="fa-solid fa-certificate"></i> **ink! Smart Contract Engineer**
*   <i class="fa-solid fa-shield-halved"></i> **ink! Security Specialist**


---

<div align="center">
<p><em>Start your journey into the future of Wasm smart contracts today.</em></p>
</div>
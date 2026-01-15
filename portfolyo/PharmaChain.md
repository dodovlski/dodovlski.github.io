# PharmaChain

## 📄 Project Overview
**PharmaChain** is an enterprise-grade blockchain solution designed to tackle the global issue of counterfeit medicines. Built on the **Ethereum Sepolia Testnet**, it provides an immutable, transparent, and traceable record of pharmaceutical products from manufacturing to the patient's hands.

This project addresses critical supply chain challenges:
- **Counterfeit Prevention:** Ensuring drug authenticity via blockchain verification.
- **Cold Chain Integrity:** Tracking temperature-sensitive drugs to prevent spoilage.
- **Trust & Transparency:** Eliminating data silos between manufacturers, distributors, and pharmacies.

## 🛠️ Technology Stack

### Blockchain & Smart Contracts
- **Solidity (0.8.20):** Smart contract development.
- **Hardhat:** Development environment for compiling, deploying, and testing contracts.
- **Sepolia Testnet:** Live public test network for realistic simulation.
- **Ethers.js (v6):** Blockchain interaction library.

### Frontend & Application
- **React 18:** Component-based UI methodology.
- **TypeScript:** Type-safety and robust development experience.
- **Vite:** High-performance build tool.
- **Tailwind CSS:** Modern, utility-first styling.
- **Radix UI:** Accessible, unstyled UI primitives.

### Tools & Utilities
- **MetaMask:** Wallet connection and transaction signing.
- **Pinata / IPFS (Planned):** Decentralized storage for metadata.
- **html5-qrcode:** In-browser QR code scanning.

## 🔑 Key Features

### 1. Unified Supply Chain Tracking
Implements a complete lifecycle flow:
- **Manufacturer:** Registers drugs with unique batch IDs and expiration dates.
- **Distributor:** Records transfers and logs storage conditions (temperature/location).
- **Pharmacy:** Verifies provenance before sale to the end consumer.

### 2. Dual-Mode Architecture (Strategy Pattern)
To facilitate rapid development and testing without incurring gas costs, the application implements a Strategy Pattern:
- **Mock Mode:** Simulates blockchain transactions using local storage (instant, free).
- **Live Mode:** Connects to the real Ethereum Sepolia network via generic RPC or MetaMask.

### 3. IoT-Simulated Cold Chain Monitoring
Simulates IoT sensor data integration by allowing authorized entities to record temperature and location updates on-chain. If a drug's temperature exceeds safe limits during transit, the localized record flags it, ensuring patient safety.

### 4. Patient-Centric Verification
Patients can scan a product's QR code (or enter the ID) to view its entire history on the blockchain—transparency without requiring a crypto wallet.

## 🏗️ System Architecture

The application is structured into clear layers:
- **Smart Contract Layer:** `PharmaChain.sol` handles state changes (ownership, status) and event emission.
- **Service Layer:** abstraction over blockchain interactions (`IBlockchainService`), allowing seamless toggling between Real and Mock services.
- **UI Layer:** React components consuming the service layer via Context API.

## 🎓 Academic Context
Developed as the capstone project for **CENG 3550: Decentralized Systems and Applications** at **Muğla Sıtkı Koçman University**. This project demonstrates practical application of distributed ledger technology in solving real-world logistics and healthcare problems.

## 👨‍💻 Contributors
- **Doğukan Taha Tıraş** & **Seyfullah Korkmaz**: System Architecture, Frontend Development, Smart Contract Integration.

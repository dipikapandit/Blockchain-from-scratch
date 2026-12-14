# Bitcoin Blockchain from Scratch with Python

A beginner-friendly implementation of a Bitcoin-inspired blockchain in Python, built while exploring how blockchain technology works under the hood.

This project follows my journey of understanding blockchain fundamentals by implementing them step by step.

## 🚧 Project Status

**Under development.**

Currently exploring blockchain fundamentals, cryptographic operations, and Bitcoin address generation.

## ✅ Implemented So Far

### Blockchain Fundamentals
- [x] Block structure
- [x] Block header implementation
- [x] Blockchain initialization
- [x] Genesis block creation
- [x] SHA-256 double hashing utility (`hash256`)
- [x] Transaction data hashing
- [x] Initial Proof of Work mining integration
- [x] JSON-based blockchain database implementation (currently testing)

### Cryptography & Bitcoin Addresses
- [x] Elliptic Curve Cryptography fundamentals
- [x] Elliptic curve point implementation
- [x] Private key generation
- [x] Public key generation
- [x] Basic Bitcoin address generation

## 🔨 Currently Exploring

- [ ] Complete Proof of Work implementation and validation
- [ ] Merkle tree construction
- [ ] Blockchain validation
- [ ] Transaction handling and verification
- [ ] Extended wallet functionality and key management
- [ ] Peer-to-peer networking

## 🛠️ Tech Stack

- **Python** – Core implementation
- **JSON** – Local blockchain data storage
- **Git & GitHub** – Version control

Additional dependencies used throughout the tutorial are listed in `requirements.txt`.

## 📂 Project Structure

```text
Bitcoin/
├── Blockchain/
│   ├── Backend/
│   │   ├── core/
│   │   │   ├── EllepticCurve/
│   │   │   │   ├── EllepticCurve.py
│   │   │   │   ├── FieldElement.py
│   │   │   │   ├── Point.py
│   │   │   │   ├── Sha256Field.py
│   │   │   │   ├── op.py
│   │   │   │   └── test.py
│   │   │   ├── database/
│   │   │   ├── block.py
│   │   │   ├── blockchain.py
│   │   │   └── blockheader.py
│   │   └── util/
│   │       ├── __init__.py
│   │       └── util.py
│   └── client/
│       └── account.py
├── data/
├── .gitignore
├── README.md
├── demo.py
└── requirements.txt
```

*Project structure is evolving as new components are implemented.*

## ⚙️ Setup

Clone the repository:

```bash
git clone https://github.com/dipikapandit/Blockchain-from-scratch.git
cd Blockchain-from-scratch
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it (macOS):

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 🎯 Learning Goals

- Understand how blocks and block headers work.
- Explore cryptographic hashing and Merkle trees.
- Understand Proof of Work and nonce generation.
- Learn the fundamentals of Elliptic Curve Cryptography.
- Understand private keys, public keys, and Bitcoin address generation.
- Learn how blockchain data is stored and validated.
- Explore consensus mechanisms.
- Eventually implement wallets, transactions, and peer-to-peer networking.

## 📌 Disclaimer

This is an educational project inspired by Bitcoin's architecture. It is not intended for handling real Bitcoin or cryptocurrency transactions.

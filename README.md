# Bitcoin Blockchain from Scratch with Python

A beginner-friendly implementation of a Bitcoin-inspired blockchain in Python, built while exploring how blockchain technology works under the hood.

This project follows my journey of understanding blockchain fundamentals by implementing them step by step.

## 🚧 Project Status

**Under development.**

Currently working on the core blockchain structure, block mining, and persistent data storage.

## ✅ Implemented So Far

- [x] Block structure
- [x] Block header implementation
- [x] Blockchain initialization
- [x] Genesis block creation
- [x] SHA-256 double hashing utility (`hash256`)
- [x] Transaction data hashing
- [x] Initial Proof of Work mining integration
- [x] JSON-based blockchain database implementation (currently testing)

## 🔨 Currently Exploring

- [ ] Complete Proof of Work implementation and validation
- [ ] Merkle tree construction
- [ ] Blockchain validation
- [ ] Transaction handling
- [ ] Wallet creation and key management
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
│   └── Backend/
│       ├── core/
│       │   ├── database/
│       │   │   └── database.py
│       │   ├── block.py
│       │   ├── blockheader.py
│       │   └── blockchain.py
│       └── util/
│           ├── __init__.py
│           └── util.py
├── data/                  # Generated blockchain data
├── demo.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Setup

Clone the repository:

```bash
git clone https://github.com/dipikapandit/Blockchain-from-scratch.git
cd Bitcoin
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
- Learn how blockchain data is stored and validated.
- Explore consensus mechanisms.
- Eventually implement wallets, transactions, and peer-to-peer networking.

## 📌 Disclaimer

This is an educational project inspired by Bitcoin's architecture. It is not intended for handling real Bitcoin or cryptocurrency transactions.

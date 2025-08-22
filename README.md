# Simple Blockchain in Python 🚀

A basic blockchain + cryptocurrency demo built with Python & Flask.

## Features
- Blockchain with proof-of-work
- Mining new blocks
- Adding transactions
- Chain validation
- REST API

## Endpoints
- `/mine_block` → Mine a new block
- `/get_chain` → Get full blockchain
- `/is_valid` → Check chain validity
- `/add_transaction` (POST) → Add new transaction

## How to Run
```bash
git clone https://github.com/your-username/SimpleBlockchain.git
cd SimpleBlockchain
pip install flask
python simple_blockchain.py

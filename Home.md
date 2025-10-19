# Welcome to the Auriumchain Wiki!

Auriumchain is a quantum-ready blockchain built with Rust, featuring 30-second blocks and eco-efficient Proof of Work mining.

## Quick Links

- **[Installation Guide](Installation)** - How to build and run Auriumchain
- **[Mining Guide](Mining)** - Start mining AUR tokens
- **[Wallet Guide](Wallet)** - Create and manage wallets
- **[API Reference](API)** - RPC endpoints documentation
- **[Network Setup](Network)** - Multi-node deployment
- **[Security](Security)** - Best practices and vulnerabilities

## Overview

### Key Features
- **Fast**: 30-second block time
- **Quantum-Ready**: Post-quantum cryptography (Dilithium3, SPHINCS+)
- **Eco-Efficient**: 3000× less energy than Bitcoin
- **Fixed Supply**: 21 million AUR maximum
- **Secure**: Multiple address types (AUR1, AUR2, AUR3)

### Network Stats
- **Genesis Block**: October 19, 2025
- **Current Status**: Live and mining
- **Block Reward**: 50 AUR (halves every 4 years)
- **Difficulty**: Dynamic adjustment

## Getting Started

1. **Clone the repository**
```bash
   git clone https://github.com/Hicham60290/Auriumchain.git
```

2. **Build the project**
```bash
   cargo build --release
```

3. **Create a wallet**
```bash
   ./target/release/auriumchain-secure-wallet generate --name my-wallet
```

4. **Start mining**
```bash
   ./target/release/auriumchain --mining --wallet YOUR_ADDRESS
```

## Community

- **GitHub Issues**: Report bugs and request features
- **Discussions**: Ask questions and share ideas
- **Security**: Report vulnerabilities privately

## Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/Hicham60290/Auriumchain/blob/main/CONTRIBUTING.md) for guidelines.

---

*Built with ❤️ for the quantum era*
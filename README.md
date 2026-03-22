# PathFinder

> Algorithmic SDK for optimizing Strict Receive Path Payments on the Stellar DEX

---

## Overview

PathFinder is an algorithmic SDK that optimizes **Strict Receive Path Payments** across the Stellar DEX. It scans the network for the most efficient multi-hop routes, ensuring users receive the exact target asset amount with minimal spread and slippage — regardless of what asset they're paying with.

---

## Features

- **Multi-Hop Route Optimization** — Scans all viable paths to find the most efficient route
- **Strict Receive Payments** — Guarantees the exact target amount is received
- **Slippage Minimization** — Algorithmically selects routes with the lowest spread
- **Stellar DEX Native** — Built specifically for the Stellar decentralized exchange
- **Lightweight SDK** — Drop-in npm package, easy to integrate into any project

---

## Getting Started

### Installation

Install the SDK via npm:

```bash
npm install @novaprotocol/pathfinder
```

### Basic Usage

See the `/examples/swap.ts` file for a complete working example.

```typescript
import { PathFinder } from '@novaprotocol/pathfinder';

const finder = new PathFinder();

// Find optimal path for a strict receive payment
const route = await finder.findBestPath({
  sourceAsset: 'XLM',
  destinationAsset: 'USDC',
  destinationAmount: '100',
});

console.log(route);
```

---

## Project Structure

```
pathfinder/
├── src/                # SDK source code and routing algorithms
├── examples/
│   └── swap.ts         # Example usage and integration guide
├── tests/              # Unit and integration tests
└── CONTRIBUTING.md     # Contribution guidelines
```

---

## Contributing

Algorithm optimizations are the highest-value contribution area for PathFinder. If you have ideas for improving routing efficiency, reducing slippage, or expanding path discovery, we'd love to hear from you. See [CONTRIBUTING.md](./CONTRIBUTING.md) to get started.

---

## License

This project is licensed under the [MIT License](./LICENSE).

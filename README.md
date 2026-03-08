# Cappuccino Chaos Engineering

A smart contract system designed to introduce foam-based failures to test system resilience in blockchain environments. This project implements chaos engineering principles through Clarity smart contracts.

## Overview

Cappuccino Chaos Engineering is a decentralized chaos testing framework that simulates various failure scenarios in distributed systems. The platform introduces controlled failures to validate auto-healing mechanisms, test recovery procedures, and ensure system resilience under adverse conditions.

## Architecture

The system consists of three core smart contracts that work independently to introduce different types of failures:

### 1. Foam Collapse Simulator
Randomly deflates pods (service instances) to test recovery mechanisms. This contract simulates sudden service failures and tracks recovery metrics.

**Key Features:**
- Random pod selection for failure simulation
- Configurable failure rates and durations
- Recovery time tracking
- Failure history and statistics

### 2. Temperature Spike Injector
Burns services to validate auto-healing capabilities. This contract simulates resource exhaustion and thermal stress conditions.

**Key Features:**
- Service temperature monitoring
- Threshold-based alerts
- Auto-healing validation
- Performance degradation tracking

### 3. Milk Ratio Fuzzer
Randomizes dependency ratios to test system stability under varying load conditions. This contract simulates inconsistent dependency availability.

**Key Features:**
- Dynamic dependency ratio adjustment
- Load balancing simulation
- Resource allocation testing
- Stability metrics collection

## Use Cases

- **Resilience Testing**: Validate system recovery from unexpected failures
- **Auto-Healing Validation**: Ensure automated recovery mechanisms function correctly
- **Dependency Management**: Test system behavior under varying dependency conditions
- **Performance Monitoring**: Track system performance under stress conditions
- **Disaster Recovery**: Validate backup and recovery procedures

## Technical Stack

- **Language**: Clarity (Smart Contract Language for Stacks Blockchain)
- **Development Tool**: Clarinet
- **Testing Framework**: Vitest
- **Blockchain**: Stacks

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/fatimalawalshehu080-art/Cappuccino-Chaos-Engineering.git

# Navigate to project directory
cd Cappuccino-Chaos-Engineering

# Install dependencies
npm install
```

### Development

```bash
# Check contract syntax
clarinet check

# Run tests
npm test

# Start local development environment
clarinet integrate
```

## Contract Specifications

### Data Structures

Each contract maintains:
- State tracking for active experiments
- Historical failure data
- Configuration parameters
- Metrics and statistics

### Security Considerations

- Owner-only administrative functions
- Rate limiting on failure injection
- Emergency stop mechanisms
- Audit trail for all chaos events

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting pull requests.

## License

MIT License

## Contact

For questions and support, please open an issue on GitHub.

## Acknowledgments

Built with Clarity and inspired by chaos engineering principles pioneered by Netflix and other industry leaders.

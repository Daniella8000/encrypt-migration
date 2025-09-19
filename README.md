# Encrypt Migration

A cryptographic migration system for secure device attestation and verification using the Stacks blockchain. This advanced platform enables seamless, privacy-preserving tracking of device interactions through encrypted migrations and immutable cryptographic proofs.

## Overview

Encrypt Migration provides a comprehensive cryptographic migration framework for secure device attestation and verification. The system addresses critical challenges in device interaction tracking:

- Secure, privacy-preserving device activity migrations
- Immutable cryptographic proof generation
- Cross-device verification mechanisms
- Encrypted data transformation and integrity checks

Key features:
- Advanced migration protocol
- Cryptographic attestation generation
- Multi-device verification system
- Secure interaction logging

## Architecture

The system leverages a sophisticated smart contract designed for flexible and secure device interaction tracking. The architecture emphasizes:

1. Decentralized migration tracking
2. Cryptographic proof generation
3. Privacy-preserving verification mechanisms

```mermaid
graph TD
    A[Device Origin] -->|Initiates| B[Migration Protocol]
    B -->|Generates| C[Cryptographic Attestation]
    C -->|Validates| D[Target Device/System]
    D -->|Verifies| E[Blockchain Ledger]
    E -->|Confirms| A
```

## Contract Documentation

### secure-attestation-manager

The main contract handling all IoT logging functionality.

#### Data Storage
- `nest-nodes`: Maps owner principals to NestNode information
- `devices`: Stores registered device information
- `activity-logs`: Contains cryptographic proofs of device activities
- `owner-devices`: Tracks all devices registered to each owner

#### Access Control
- Only registered NestNode owners can register devices and log activities
- Each device can only be registered once per owner
- Activity logs are immutable once recorded

## Getting Started

### Prerequisites
- Clarinet
- Stacks wallet
- NestNode system ID

### Installation

1. Clone the repository
2. Install dependencies with Clarinet
```bash
clarinet integrate
```

### Basic Usage

1. Initiate Migration Protocol:
```clarity
(contract-call? .secure-attestation-manager initiate-migration "source-device-id" "target-system")
```

2. Generate Cryptographic Attestation:
```clarity
(contract-call? .secure-attestation-manager create-attestation "device-id" "migration-context" 0x...)
```

3. Verify Migration:
```clarity
(contract-call? .secure-attestation-manager verify-migration "source-id" "target-id" u1234567890 0x...)
```

## Function Reference

### Registration Functions

```clarity
(register-nest-node (nest-node-id (string-ascii 64)))
```
Registers a new NestNode system for the homeowner.

```clarity
(register-device (device-id (string-ascii 64)) (device-name (string-ascii 64)) (device-type (string-ascii 32)))
```
Registers a new IoT device to the homeowner's network.

### Logging Functions

```clarity
(log-device-activity (device-id (string-ascii 64)) (timestamp uint) (action-hash (buff 32)) (attestation-hash (buff 32)))
```
Records an activity attestation for a device.

### Query Functions

```clarity
(get-nest-node-info (owner principal))
(get-device-info (owner principal) (device-id (string-ascii 64)))
(get-owner-devices (owner principal))
(get-activity-log (owner principal) (device-id (string-ascii 64)) (timestamp uint))
```

### Verification Functions

```clarity
(verify-activity-attestation (owner principal) (device-id (string-ascii 64)) (timestamp uint) (provided-attestation-hash (buff 32)))
(was-device-active (owner principal) (device-id (string-ascii 64)) (timestamp uint))
```

## Development

### Testing

Run the test suite:
```bash
clarinet test
```

### Local Development
1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy contract:
```bash
clarinet deploy
```

## Security Considerations

### Limitations
- Maximum 100 devices per owner
- Activity logs are permanent and cannot be deleted
- Only hash-based attestations are stored on-chain

### Best Practices
- Generate strong, unique device IDs
- Securely store off-chain activity details
- Regularly verify activity attestations
- Keep NestNode credentials secure
- Implement proper hash generation for attestations

### Privacy
- No sensitive device data is stored on-chain
- Only cryptographic hashes are recorded
- Device activities can only be verified with knowledge of the original data
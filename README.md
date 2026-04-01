# TradeLogger Smart Contract

An immutable on-chain trade logging system for the AgroChain AI platform, providing transparent and verifiable records of multi-party trade agreements.

## Overview

TradeLogger is a Solidity smart contract that records trade events on the blockchain, creating an immutable audit trail for agricultural trade transactions. The contract prioritizes privacy by storing hashed participant identities while maintaining transparency of trade states and delivery confirmations.

## Features

- **Immutable Trade Records**: All trade events are permanently recorded on-chain
- **Privacy-Preserving**: Buyer and seller identities are stored as keccak256 hashes
- **Owner-Controlled**: Only the contract owner (AgroChain backend) can log trades
- **Gas-Optimized**: Participant hashes stored in calldata rather than emitted in events
- **Event-Driven**: Emits `TradeLogged` events for easy indexing and querying

## Contract Details

- **Solidity Version**: 0.8.20
- **License**: MIT
- **Dependencies**: OpenZeppelin Contracts (Ownable)
- **Network**: Base Sepolia (Testnet)
- **Contract Address**: `0x03f6E296B81449428380C82a94359D8C2E567299`
- **View on Explorer**: [https://sepolia.basescan.org/address/0x03f6E296B81449428380C82a94359D8C2E567299](https://sepolia.basescan.org/address/0x03f6E296B81449428380C82a94359D8C2E567299)

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file in the project root:

```env
BASE_SEPOLIA_RPC_URL=https://sepolia.base.org
BLOCKCHAIN_PRIVATE_KEY=your_private_key_here
```

## Compilation

```bash
npx hardhat compile
```

## Deployment

Deploy to Base Sepolia testnet:

```bash
npx hardhat run scripts/deploy.ts --network base-sepolia
```

## Contract Functions

### `logTrade`

Records a trade event on-chain. Only callable by the contract owner.

**Parameters:**
- `tradeRef` (string): Unique identifier for the trade (e.g., Order UUID)
- `escrowState` (string): Status of the escrow (e.g., "HELD", "RELEASED")
- `deliveryConfirmed` (bool): Whether delivery was verified
- `timestamp` (uint256): Unix timestamp of the trade event
- `buyerHash` (bytes32): Keccak256 hash of buyer identification
- `sellerHash` (bytes32): Keccak256 hash of seller identification

**Example:**
```solidity
tradeLogger.logTrade(
    "order-uuid-123",
    "RELEASED",
    true,
    1234567890,
    keccak256(abi.encodePacked("buyer-id")),
    keccak256(abi.encodePacked("seller-id"))
);
```

## Events

### `TradeLogged`

Emitted when a trade is successfully logged.

**Indexed Parameters:**
- `tradeRef` (string): The trade reference identifier

**Parameters:**
- `escrowState` (string): The escrow status
- `deliveryConfirmed` (bool): Delivery confirmation status
- `timestamp` (uint256): Event timestamp

## Testing

```bash
npx hardhat test
```

## Security Considerations

- The contract owner has exclusive rights to log trades
- Participant identities are hashed for privacy
- All trade data is immutable once recorded
- The contract uses OpenZeppelin's audited Ownable implementation

## Network Information

### Base Sepolia Testnet
- **Chain ID**: 84532
- **RPC URL**: https://sepolia.base.org
- **Block Explorer**: https://sepolia.basescan.org

## License

MIT

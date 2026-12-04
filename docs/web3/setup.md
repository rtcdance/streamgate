# Web3 Development Environment Setup Guide

## 1. Install MetaMask

### 1.1 Browser Extension
- Chrome: https://metamask.io/download/
- After installation, create wallet (save seed phrase!)

### 1.2 Switch to Testnet
1. Click MetaMask network dropdown at top
2. Enable "Show test networks"
3. Select Sepolia testnet

### 1.3 Get Test Coins
- Google Cloud Web3 Sepolia Faucet: https://cloud.google.com/application/web3/faucet/ethereum/sepolia
- Alternative faucets: https://sepoliafaucet.com/ (Alchemy)

## 2. Get RPC Nodes

### 2.1 Infura (Recommended for Beginners)
1. Register: https://infura.io/
2. Create project
3. Get API Key
4. RPC URL: `https://sepolia.infura.io/v3/YOUR_API_KEY`

### 2.2 Alchemy (More Features)
1. Register: https://www.alchemy.com/
2. Create App
3. Get API Key
4. RPC URL: `https://eth-sepolia.g.alchemy.com/v2/YOUR_API_KEY`

### 2.3 Free Tier
- Infura: 100,000 requests/day
- Alchemy: 300M compute units/month
- Completely sufficient for development!

## 3. Deploy & Test Contracts with Foundry

StreamGate's Solidity contracts live under `contracts/src/` (`DemoNFT.sol`, `DemoERC1155.sol`, `ContentRegistry.sol`, `Study1271Wallet.sol`) and are built/tested with **Foundry** (`forge`, `anvil`, `cast`), with pinned `forge-std` and `openzeppelin-contracts` submodules and `bytecode_hash = "none"` in `contracts/foundry.toml`:

```bash
# Initialize pinned contract dependencies
git submodule update --init --recursive

# Build and run Foundry unit + invariant suites
make contracts-build
make contracts-test

# Local Anvil fullchain deployment (chain 31337, used by make fullchain-deploy / test-anvil)
make contracts-deploy-anvil
make contracts-manifest-anvil
make test-anvil
```

For public Ethereum Sepolia rounds (`chain_id = 11155111`), contracts are deployed via user-controlled MetaMask signing using the compiled artifacts from the CI capsule and verified through `scripts/wallet-testnet/` + `h5-demo/testnet/` (see `skills/sepolia-wallet-round/SKILL.md` — never commit plaintext private keys).

## 4. Solana Development Environment

### 4.1 Install Solana CLI
```bash
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"
```

### 4.2 Configure Testnet
```bash
solana config set --url https://api.devnet.solana.com
```

### 4.3 Create Wallet
```bash
solana-keygen new
```

### 4.4 Get Test Coins
```bash
solana airdrop 2
```

### 4.5 Phantom Wallet
- Install: https://phantom.app/
- Switch to Devnet
- Use for testing Solana NFT

## 5. Development Tools

### 5.1 Blockchain Explorers
- Ethereum Sepolia: https://sepolia.etherscan.io/
- Solana Devnet: https://explorer.solana.com/?cluster=devnet
- Local Anvil: http://localhost:18545 (chain 31337, no block explorer)

### 5.2 Go Dependencies
`go-ethereum` and `solana-go` are already pinned in `go.mod`. Adding or upgrading dependencies requires explicit approval and an entry in `DEPENDENCY_APPROVAL.md`.

### 5.3 Testing Tools
- Postman: Test APIs
- k6: Performance testing
- curl: Quick testing

## 6. Common Questions

### Q: RPC request fails?
A: 
1. Check if API Key is correct
2. Check if network is correct (mainnet vs testnet)
3. Check if free tier limit exceeded
4. Try switching to another RPC provider

### Q: Transaction always pending?
A: 
1. Gas fee might be set too low
2. Network congestion
3. Wait longer (testnet can be slow)

### Q: Contract call returns error?
A: 
1. Check if contract address is correct
2. Check if ABI matches
3. Check function parameter types
4. View transaction details on Etherscan

## 7. Security Notes

### ⚠️ Never:
- Share private key or seed phrase
- Hardcode private key in code
- Commit private key to Git
- Use testnet private key on mainnet

### ✅ Should Do:
- Use environment variables for sensitive info
- Use .gitignore to ignore config files
- Use different wallets for testnet and mainnet
- Backup seed phrase offline regularly

## 8. Learning Resources

### Official Documentation
- Ethereum: https://ethereum.org/developers
- Solana: https://docs.solana.com/
- OpenZeppelin: https://docs.openzeppelin.com/

### Tutorials
- CryptoZombies: https://cryptozombies.io/ (Solidity intro)
- Solana Cookbook: https://solanacookbook.com/
- Ethereum Book: https://github.com/ethereumbook/ethereumbook

### Community
- Ethereum Stack Exchange
- Solana Discord
- Web3 Developer Community

## 9. Quick Verification Checklist

Before starting project, ensure you can:
- [ ] Connect to testnet RPC
- [ ] Query wallet balance
- [ ] Query NFT balance
- [ ] Verify signature
- [ ] Deploy simple contract
- [ ] Call contract function

If you can do all above, you're ready to start the project!

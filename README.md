# BlockchainEcosystem - DeFi + NFT Platform

A unified platform combining a DEX (token swaps) and NFT Marketplace with a native platform token.

---

## Deployed Contracts (Sepolia Testnet)

| Contract         | Address |
|------------------|---------|
| PlatformToken    | `0xe26164298dB8792C0bE7E573fF217E04081CC8d4` |
| TokenA (TUSD)    | `0x866491702f89b27DB07b475e55755b05cC02178d` |
| TokenB (TBTC)    | `0x4723bF78591fFC6824fE96eb1742a7503424Ca5a` |
| TokenFaucet      | `0x5cd372bb5fEfdf1Df5F05deab72dAA0551D2e578` |
| MultiTokenDEX    | `0x18DbEFBDd08f448Cbe936c259B29616D8FCaF2cE` |
| NFTCollection    | `0x25de0541B79aC5eB086C1034B8662cd6F8c5be26` |
| NFTMarketplace   | `0x964F71A81914C7df20354F943b8132E9EeB607bE` |

---

## Project Structure

```
contracts/
├── PlatformToken.sol     # Native ERC-20 token (PLAT)
├── TokenA.sol            # Test token - TestUSD (TUSD)
├── TokenB.sol            # Test token - TestBTC (TBTC)
├── TokenFaucet.sol       # Free PLAT token faucet (24hr cooldown)
├── MultiTokenDEX.sol     # AMM DEX with 3 liquidity pools
├── NFTCollection.sol     # ERC-721 NFT collection (max 20)
└── NFTMarketplace.sol    # Buy NFTs with any supported token
```

---

## Features Implemented

- ERC-20 Platform Token (PLAT) with mint/burn/pause
- Token Faucet with 24-hour cooldown per address
- Multi-Token DEX with 3 pools: PLAT-TUSD, PLAT-TBTC, TUSD-TBTC
- ERC-721 NFT Collection with on-chain traits (rarity, power, element)
- NFT Marketplace supporting payment in PLAT, TUSD, or TBTC
- Automatic price conversion via DEX (AMM formula)
- Emergency pause on Token and Marketplace

---

## How to Use

### Step 1 - Deploy Order (Remix IDE)

```
1. Deploy PlatformToken(1000000)
2. Deploy TokenA(1000000)
3. Deploy TokenB(1000000)
4. Deploy TokenFaucet(platformTokenAddress)
5. Call PlatformToken.addMinter(faucetAddress)
6. Deploy MultiTokenDEX(platAddress, tokenAAddress, tokenBAddress)
7. Deploy NFTCollection()
8. Deploy NFTMarketplace(platAddress, nftCollectionAddress, dexAddress, 100)
9. Call NFTCollection.setMarketplace(marketplaceAddress)
```

### Step 2 - Add Liquidity to DEX

```
// Approve DEX to spend your tokens first
PlatformToken.approve(dexAddress, 10000 * 10^18)
TokenA.approve(dexAddress, 10000 * 10^18)
TokenB.approve(dexAddress, 10000 * 10^18)

// Add liquidity to all 3 pools
MultiTokenDEX.addLiquidity(0, 1000*10^18, 1000*10^18)  // PLAT-TUSD
MultiTokenDEX.addLiquidity(1, 1000*10^18, 500*10^18)   // PLAT-TBTC
MultiTokenDEX.addLiquidity(2, 1000*10^18, 500*10^18)   // TUSD-TBTC
```

### Step 3 - Register Payment Tokens in Marketplace

```
// Add TUSD as payment option (pool 0, isToken0=false because TUSD is token1)
NFTMarketplace.addPaymentToken(tokenAAddress, 0, false, "TUSD")

// Add TBTC as payment option (pool 1, isToken0=false because TBTC is token1)
NFTMarketplace.addPaymentToken(tokenBAddress, 1, false, "TBTC")
```

### Step 4 - User Flow

```
1. User calls TokenFaucet.claimTokens() → gets 100 PLAT
2. User calls MultiTokenDEX.swapToken0ForToken1(0, amount) → PLAT to TUSD
3. User calls NFTMarketplace.calculatePriceInToken(tusdAddress) → see price
4. User approves DEX for that TUSD amount
5. User calls NFTMarketplace.buyNFTWithToken(tusdAddress) → gets NFT
```

---

## Technologies Used

- Solidity ^0.8.20
- ERC-20 (custom implementation)
- ERC-721 (custom implementation)
- AMM constant product formula (x * y = k)
- IPFS / Pinata (for NFT metadata)
- Remix IDE
- MetaMask
- Sepolia Testnet

---

## Contract Interactions Diagram

```
[TokenFaucet] ──mint──> [PlatformToken (PLAT)]
                              |
                    [MultiTokenDEX]
                    Pool 0: PLAT <-> TUSD
                    Pool 1: PLAT <-> TBTC
                    Pool 2: TUSD <-> TBTC
                              |
                    [NFTMarketplace]
                    - accepts PLAT, TUSD, TBTC
                    - swaps via DEX automatically
                              |
                    [NFTCollection]
                    - mints ERC-721 to buyer
```

# Uniswap Foundation Prize Write-Up

Fulcrum is spot-funded leverage: lenders deposit USDC into a vault, traders borrow up to 9x their deposit to buy real spot ETH or BTC. Every entry, exit, and liquidation is an exact-input swap on a Uniswap v4 USDC pool through our own `V4SwapRouter`, which unlocks the PoolManager, swaps with a slippage floor, settles and takes the deltas, and sends the output to the position's isolated TraderProxy wallet. No perps, no funding rate: the position is real tokens in a wallet that lenders are repaid from first.

## Contract Addresses
- **USDC**: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- **WETH**: `0x4200000000000000000000000000000000000006`
- **cbBTC**: `0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf`
- **PoolManager**: `0x498581fF718922c3f8e6A244956aF099B2652b2b`

## How We Use Uniswap
The integration with Uniswap v4 is crucial for our operations. We utilize the `V4SwapRouter` to facilitate swaps, ensuring that our trades are executed with precision and efficiency. The callback flow is designed to maintain the integrity of the trades while adhering to the slippage limits set by the PositionManager.

## Prize Criteria
| Prize | Amount | Description |
|-------|--------|-------------|
| 1st Place | $4,000 | Build on or integrate any part of the Uniswap stack, including the Uniswap API, the Uniswap AMM (v2, v3, or v4), CCA, or any other Uniswap protocol. |
| 2nd Place | $3,000 | |
| 3rd Place | $2,000 | |
| 4th Place | $1,000 | |

## Feedback on Uniswap v4 Integration
Our experience with Uniswap v4 has highlighted several areas for improvement, including transient accounting issues, the need for sync/settle/take mechanisms, and the absence of price history in pools. Additionally, we have identified a gap in hook-less oracles and tooling that could enhance the overall integration experience.

For further details on our integration and usage of Uniswap, please refer to the accompanying documents in this directory.
# [Reward contracts](/docs/reference/contracts/)

Understand the game token, payout distributor and difference between a cumulative allocation and a withdrawal.

Use the [HTTP rewards response](/docs/reference/http/) to show a player's progress. For coins, the portal handles wallet linkage and withdrawal where available. Points stay off-chain. Neither the [Web SDK](/docs/web/) nor the [Unity SDK](/docs/unity/) needs to sign a blockchain transaction.

This page describes the current development contracts. Confirm the network, environment and contract pair for your game before interpreting a balance. A coin symbol alone does not identify a token.

## From a quest to a wallet

1. A qualifying quest credits the ledger. The SDK's `earned` is the net total including adjustments. It includes amounts already withdrawn.
2. The player links a wallet by signing a challenge in a supported portal flow. At payout, eligible credits for linked wallets form a cumulative allocation. A hold or missing link can leave earnings pending.
3. A Merkle root commits to the allocations. Once active, the player can request **Withdraw** in the portal, subject to the minimum and any withdrawal pause. Play.Earn relays the claim with the proof for that wallet.
4. The distributor transfers the difference to the wallet. Wait for settlement before treating a submitted withdrawal as complete.

| SDK field | Meaning in token mode |
| --- | --- |
| `withdrawn` | Sum of recorded settlements |
| `claimable` | Latest live allocation less recorded settlements for its address, floored at zero |
| `pending` | `max(earned - withdrawn - claimable, 0)` |
| `nextPayoutAt` | Estimated payout time, with no guarantee that a particular credit will qualify |

The ledger can lag an on-chain transfer. The wallet's ERC-20 balance can also change when its owner sends or receives coins independently.

## Contracts at launch

| Contract | Role |
| --- | --- |
| `GameFactory` | Verifies the owner-signed launch for the chain and environment. Records one launch per game ID, environment and owner. |
| `UrdDeployer` | Creates the Universal Rewards Distributor with the environment's timelock. |
| `GameToken` | ERC-20 with 18 decimals. The constructor mints the full fixed supply to the distributor. |
| `UniversalRewardsDistributor` | Holds the coins, checks proofs and records cumulative claims per account and reward token. The factory authorizes the configured root poster as updater and transfers distributor ownership to the launch owner. |

The factory's launch tuple and public signatures, in argument order, are

```solidity
struct Launch {
    string name;
    string symbol;
    uint256 supply;
    bytes32 gameId;
    string environment;
    address owner;
}

function launchDigest(Launch calldata l, uint256 chainId) public view returns (bytes32);
function predict(Launch calldata l) external view returns (address token, address distributor);
function launch(Launch calldata l, uint256 chainId, bytes calldata signature) external returns (address token, address distributor);
event GameLaunched(bytes32 indexed gameId, string environment, address indexed ownerWallet, address token, address distributor);
```

Studio converts the displayed supply to integer base units and left-pads the 16 game UUID bytes with 16 zero bytes. The EIP-712 domain uses `Play.Earn GameFactory`, version `1`, the chain ID and the factory as verifying contract. The signed `LaunchCoin` fields follow the tuple order with `uint256 chainId` last. Check the confirmed `GameLaunched` event for the actual token and distributor pair.

## Read a distribution

On the token, use `decimals()`, `totalSupply()` and `balanceOf(address account)`. One whole coin is `1000000000000000000` base units. On the distributor, the relevant interface is

```solidity
function owner() external view returns (address);
function isUpdater(address updater) external view returns (bool);
function timelock() external view returns (uint256);
function pendingRoot() external view returns (bytes32 root, bytes32 ipfsHash, uint256 validAt);
function root() external view returns (bytes32);
function claimed(address account, address reward) external view returns (uint256);
function claim(address account, address reward, uint256 claimable, bytes32[] calldata proof) external returns (uint256 amount);
event Claimed(address indexed account, address indexed reward, uint256 amount);
```

`timelock()` is a duration in seconds. A pending root's `validAt` is a Unix timestamp in seconds, with zero indicating no pending update. Only `root()` identifies the active distribution. A proof for an older root can expire.

## Interpret a claim

The first argument is the recipient wallet, followed by the game token address, the **cumulative allocation in base units**, and the Merkle proof for that allocation. The contract verifies the double-hashed leaf `keccak256(bytes.concat(keccak256(abi.encode(account, reward, claimable))))` against the active root. The recipient receives the transfer even when a relayer submits the transaction.

For example, suppose the current proof covers 12 coins and `claimed(account, reward)` is already 5 coins.

| Value | Base units |
| --- | --- |
| Third argument to `claim` | `12000000000000000000` |
| Previously claimed | `5000000000000000000` |
| Transfer and `Claimed.amount` | `7000000000000000000` |
| New cumulative `claimed` | `12000000000000000000` |

Before this withdrawal, a synchronized SDK shows 7 coins as `claimable`. Passing that available balance as the cumulative argument would fail proof verification. A claim also requires an active root and an allocation strictly greater than the amount already claimed.

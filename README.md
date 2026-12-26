# 🏦 CrowdFund: all or nothing, enforced by code

A trustless crowdfunding dApp on Ethereum. Hit the goal before the deadline and the money goes to the recipient. Miss it and contributors take their ETH back. No middleman holds the funds.

Built for [Speedrun Ethereum: Crowdfunding](https://speedrunethereum.com/challenge/crowdfunding).

## 🔗 Live

| What | Where |
| --- | --- |
| App | https://challenge0-crowdfunding.vercel.app/ |
| `CrowdFund` (Sepolia) | [`0x50c80386cf33B8e02F675620EA064846eE8FAEb2`](https://sepolia.etherscan.io/address/0x50c80386cf33B8e02F675620EA064846eE8FAEb2) |
| `FundingRecipient` (Sepolia) | [`0x940Dd8A35e71A1E37D4020f38751B64458460dA2`](https://sepolia.etherscan.io/address/0x940Dd8A35e71A1E37D4020f38751B64458460dA2) |

## ⚙️ How it works

```
              contribute()
                   │
          deadline passes, execute()
                   │
        ┌──────────┴──────────┐
   balance >= 1 ETH      balance < 1 ETH
        │                     │
  funds sent to          withdraw() opens
  FundingRecipient       for contributors
```

| Function | What it does |
| --- | --- |
| `contribute()` | Sends ETH into the pool and records it against your address |
| `receive()` | Plain ETH transfers count as contributions too |
| `execute()` | Settles the round after the deadline. Callable by anyone |
| `withdraw()` | Returns your contribution if the round failed |
| `timeLeft()` | Seconds remaining, or 0 once the deadline passes |

**Goal:** 1 ETH. **Deadline:** 2 hours after deployment.

## 🛡️ Safety choices

- **Reentrancy protection:** `withdraw()` zeroes your balance before sending ETH.
- **No double settlement:** `execute()` cannot run again once refunds are open or the funding has completed.
- **No trapped funds after success:** new contributions are rejected once the recipient is funded.
- **Custom errors:** cheaper on gas than revert strings.

## 🧠 Concepts behind it

- **Payable functions:** a contract can only receive ETH through functions marked for it. `msg.sender` says who called and `msg.value` says how much they sent, in wei.
- **Mappings as a ledger:** the contract holds one pool of ETH, so `balances` records who owns which share of it.
- **Events:** logs that apps outside the chain can read. The frontend builds its contribution list from them.
- **State machine:** the round moves from collecting to either funded or refunding, and each state limits what you can do.
- **Time on-chain:** `block.timestamp` is the clock, and it is only as fresh as the current block.
- **Modifiers:** reusable checks that run before a function body.
- **Checks, effects, interactions:** check conditions, update state, and only then send ETH.
- **Contracts calling contracts:** `execute()` calls `FundingRecipient.complete()` and sends ETH along with the call.

## 📚 What I learned

- **Smart contracts don't run on their own.** Passing the deadline changes nothing until someone sends a transaction to `execute()`.
- **Order matters when money moves.** Zeroing the balance after sending would let a malicious contract withdraw repeatedly.
- **Plain transfers need handling.** An empty `receive()` accepts ETH without recording it, leaving the sender with no way to get it back.
- **"Only once" has to be enforced.** Checking for completion doesn't cover a failed round. Without a second guard, late contributions could reach the goal and send unclaimed refunds to the recipient.
- **Deployed code is fixed.** Changing the source means deploying a new contract at a new address, with fresh state.
- **Testnet is a different world from localhost.** It needs a funded deployer account, a longer deadline, and an Etherscan API key for verification.

## 🧰 Stack

Solidity 0.8.20 · Foundry · Scaffold-ETH 2 · Next.js · Vercel

## 🚀 Run it locally

You need Node 22.13+, Yarn, Git and Foundry.

```bash
yarn install
yarn chain     # terminal 1: local blockchain
yarn deploy    # terminal 2: deploy contracts
yarn start     # terminal 3: frontend at http://localhost:3000
```

The frontend is configured for Sepolia. To use your local chain, set the target network to `chains.foundry` in `packages/nextjs/scaffold.config.ts`.

## 🧪 Test

```bash
yarn test
```

The contract lives in [`packages/foundry/contracts/CrowdFund.sol`](packages/foundry/contracts/CrowdFund.sol).

> Learning project on a testnet. It has not been audited, so don't use it with real funds.

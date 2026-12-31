# 🧭 New Attack Surfaces 🧭

## 📚 Table of Contents

- [🎯 Introduction](#-introduction)
- [🧾 Account Abstraction](#-account-abstraction)
- [🧱 Layer 2s and Cross-Chain](#-layer-2s-and-cross-chain)
- [⛏️ MEV](#-mev)
- [🔗 Conclusion & Further Reading](#-conclusion--further-reading)
- [🙏 Want to Contribute?](#-want-to-contribute)

## 🎯 Introduction

When this list was written, a smart-contract reviewer could mostly assume three things: one chain, one externally owned account per user, and a transaction that meant what it said. None of those three assumptions holds now. Accounts can be contracts with their own validation logic, the same protocol lives on a dozen rollups with a dozen different trust models, and the order of transactions inside a block is an auctioned commodity. Each assumption that broke brought its own bug classes with it, and this page collects the primary material for each.

## 🧾 Account Abstraction

### ERC-4337: Account Abstraction Using Alt Mempool

- **Overview**: The standard that made smart contract wallets practical without protocol changes.
- **Why It Matters**: Validation and execution are separated and run through bundlers and paymasters, which introduces griefing, paymaster-drain and validation-rule bugs that have no equivalent in an EOA world.
- **Score**: 9/10
- [Specification](https://eips.ethereum.org/EIPS/eip-4337)

### EIP-7702: Set Code for EOAs

- **Overview**: Lets an ordinary account temporarily carry contract code.
- **Why It Matters**: It erases the "is this an EOA or a contract" distinction that a great deal of older Solidity quietly depends on — including every `tx.origin` and `extcodesize` check ever written as a guard.
- **Score**: 8.5/10
- [Specification](https://eips.ethereum.org/EIPS/eip-7702)

## 🧱 Layer 2s and Cross-Chain

### EthBeat (formerly L2BEAT)

- **Overview**: Independent research comparing layer 2s, data availability layers and interoperability solutions by their actual risk and trust assumptions.
- **Why It Matters**: It is the only widely trusted answer to "what does this rollup's security actually rest on", and it names the upgrade keys and escape hatches rather than the marketing.
- **Score**: 9/10
- [Official Website](https://ethbeat.org/)
- [Layer 2 Risk Analysis](https://ethbeat.org/layer2s/risk)
- [Interoperability](https://ethbeat.org/interop/summary)

## ⛏️ MEV

### Flashbots Documentation

- **Overview**: How block building, order flow auctions and private transaction routing actually work.
- **Why It Matters**: Front-running and sandwiching stopped being theoretical attack classes and became an industry with infrastructure, and contract design has to assume an adversarial block builder.
- **Score**: 8.5/10
- [Documentation](https://docs.flashbots.net/)
- [Research Writings](https://writings.flashbots.net/)

### Ethereum.org: Maximal Extractable Value

- **Overview**: A plain-language introduction to MEV and its mitigations.
- **Why It Matters**: It is the clearest starting point before reading anything from the people who build MEV infrastructure.
- **Score**: 7.5/10
- [Read More](https://ethereum.org/en/developers/docs/mev/)

## 🔗 Conclusion & Further Reading

None of this replaces knowing the classic bug classes — it sits on top of them. A reentrancy bug is still a reentrancy bug on a rollup, it just has a different set of actors who can trigger it. For more resources, you can refer to the [Technical Resources README](./README.md).

## 🙏 Want to Contribute?

Working on a surface that this page is missing? Feel free to open a pull request or reach out to us.

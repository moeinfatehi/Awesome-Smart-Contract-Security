# 🧨 Incidents & Post-mortems Worth Studying 🧨

## 📚 Table of Contents

- [🎯 Introduction](#-introduction)
- [🔥 Where to Read About Incidents](#-where-to-read-about-incidents)
- [🧨 Three Worth Studying](#-three-worth-studying)
- [🚑 If It Happens to You](#-if-it-happens-to-you)
- [🔗 Conclusion & Further Reading](#-conclusion--further-reading)
- [🙏 Want to Contribute?](#-want-to-contribute)

## 🎯 Introduction

The vulnerability tables elsewhere in this repo tell you what a class of bug looks like. Post-mortems tell you how one actually gets exploited: the specific assumption that held in testing and not in production, the path nobody modelled, the person who approved something they had not really read. Both are worth your time, but only one of them is a story you remember. Note as you read that since 2023 the most expensive failures in this space have mostly not been Solidity bugs at all.

## 🔥 Where to Read About Incidents

### DeFiHackLabs

- **Platform**: GitHub, Foundry
- **Overview**: Reproducible proof-of-concept exploits for real incidents, written as Foundry tests.
- **Unique Feature**: You can run the actual exploit against a forked chain and step through it, which no written post-mortem gives you.
- **Who Should Use**: Anyone who learns by executing rather than reading, and auditors building an intuition for how exploits are assembled.
- **Score**: 9.5/10
- [GitHub Repo](https://github.com/SunWeb3Sec/DeFiHackLabs)

### Rekt News

- **Platform**: Web
- **Overview**: Narrative write-ups of exploits as they happen, with a running leaderboard of the largest losses.
- **Unique Feature**: Fast, readable, and keeps the financial scale in view.
- **Who Should Use**: Everyone in the field — this is the closest thing the space has to a paper of record for incidents.
- **Score**: 9/10
- [Official Website](https://rekt.news/)
- [Leaderboard](https://rekt.news/leaderboard)

### SlowMist Hacked

- **Platform**: Web
- **Overview**: A searchable database of blockchain security incidents with amounts and attack types.
- **Unique Feature**: Coverage beyond Ethereum, and it is a database rather than a blog, so it is useful for counting things.
- **Who Should Use**: Researchers, risk teams and anyone who needs figures rather than anecdotes.
- **Score**: 8/10
- [Official Website](https://hacked.slowmist.io/)

### Reentrancy Attacks (pcaversaccio)

- **Platform**: GitHub
- **Overview**: A chronological catalogue of reentrancy attacks.
- **Unique Feature**: A single bug class followed across its entire history, which is the clearest way to see how one pattern keeps resurfacing.
- **Who Should Use**: Anyone who thinks reentrancy is a solved problem.
- **Score**: 8/10
- [GitHub Repo](https://github.com/pcaversaccio/reentrancy-attacks)

## 🧨 Three Worth Studying

### Bybit (February 2025)

The largest crypto theft to date, and not a contract bug: attackers compromised the wallet front-end used to present transactions to signers. The hardware wallets then faithfully signed something other than what the humans believed they were approving. The lesson is that an unexploitable contract is not a safe system if the signing path can lie about what it is asking you to sign.

- [Rekt: ByBit](https://rekt.news/bybit-rekt)

### Radiant Capital (October 2024)

A second compromise of the same protocol, this time through malware on signers' devices defeating a multisig. The lesson is that an *n*-of-*m* multisig assumes *m* independent machines — and in practice the signers often share tooling, habits and a Slack channel, which makes *m* a good deal smaller than the threshold suggests.

- [Rekt: Radiant Capital II](https://rekt.news/radiant-capital-rekt2)

### Cetus (May 2025)

An arithmetic flaw in a shared math library drained an AMM on a non-EVM chain. The lesson is that the bug classes catalogued in this repo are not Ethereum-specific, and that an audited protocol inherits every assumption of the libraries beneath it — including the ones nobody in the audit scope was asked to check.

- [Rekt: Cetus](https://rekt.news/cetus-rekt)

## 🚑 If It Happens to You

### Security Alliance (SEAL)

- **Platform**: Web
- **Overview**: Incident response frameworks, war-game material and a 24/7 emergency contact route for protocols under active attack.
- **Unique Feature**: The only widely used pre-written playbook for the hour after you discover you are being drained.
- **Who Should Use**: Every protocol team, read before you need it rather than during.
- **Score**: 8/10
- [Official Website](https://securityalliance.org/)
- [Frameworks](https://frameworks.securityalliance.org/)

## 🔗 Conclusion & Further Reading

Incidents are the field's only unarguable evidence about what actually breaks, and reading them is cheaper than generating your own. For more resources, you can refer to the [Learning Resources README](./README.md).

## 🙏 Want to Contribute?

Know an incident write-up or response resource that belongs here? Feel free to contribute or reach out to us!

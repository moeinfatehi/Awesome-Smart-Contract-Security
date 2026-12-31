# 🏆 Audit Contests & Bug Bounty Platforms 🏆

## 📚 Table of Contents

- [🎯 Introduction](#-introduction)
- [🔥 Major Platforms](#-major-platforms)
- [🌐 Additional Platforms](#-additional-platforms)
- [🔗 Conclusion & Further Reading](#-conclusion--further-reading)
- [🙏 Want to Contribute?](#-want-to-contribute)

## 🎯 Introduction

Competitive auditing barely existed when this list was first written. It is now where a large share of all public smart-contract findings come from: protocols put a contract in front of hundreds of reviewers at once, and the results are published. That makes these platforms two things at the same time — a place to get your own code reviewed, and the best free archive of real findings anyone has ever assembled. Both uses are worth your attention, and the second one costs nothing.

## 🔥 Major Platforms

### Code4rena

- **Model**: Competitive audit contests, with findings published after each contest
- **Overview**: Protocols fund a time-boxed contest, any number of auditors compete to find issues, and the awards are split by severity and uniqueness.
- **Unique Feature**: The public contest reports are a large, searchable body of real findings with severity judgements attached.
- **Who Should Use**: Auditors building a track record, protocols wanting broad coverage before launch, and anyone who wants to read real findings for free.
- **Score**: 9/10
- [Official Website](https://code4rena.com/)

### Sherlock

- **Model**: Contest-based audits with a judging and escalation process
- **Overview**: Contests run against a fixed scope, and submissions pass through judging with a defined route for contesting the outcome.
- **Unique Feature**: A structured dispute process for severity, which is the part most contest platforms leave vague.
- **Who Should Use**: Auditors who want their severity arguments heard, and protocols that care how disagreements get settled.
- **Score**: 8.5/10
- [Official Website](https://audits.sherlock.xyz/)

### Cantina

- **Model**: Competitions alongside a reviewer marketplace
- **Overview**: Runs open competitions and also lets protocols book named reviewers directly.
- **Unique Feature**: Competitions and booked reviews sit on one platform, so the same reviewers appear in both.
- **Who Should Use**: Protocols weighing a contest against a booked review, and auditors moving between the two.
- **Score**: 8.5/10
- [Official Website](https://www.cantina.security/)

### Immunefi

- **Model**: Bug bounty platform for live protocols
- **Overview**: The large bug bounty platform for deployed code, where researchers report vulnerabilities in protocols already holding funds.
- **Unique Feature**: Bounties run against deployed, funded contracts, which prices real exploitability rather than theoretical severity.
- **Who Should Use**: Researchers who prefer live targets, and protocols that need a standing disclosure route after launch.
- **Score**: 8.5/10
- [Official Website](https://immunefi.com/)

## 🌐 Additional Platforms

### Hats Finance

- **Model**: Decentralised, on-chain bounty vaults funded by the protocols themselves
- **Overview**: Protocols deposit into a vault that pays out valid submissions, with the whole arrangement held on-chain.
- **Unique Feature**: The bounty is escrowed on-chain, so payout does not depend on the project's goodwill.
- **Who Should Use**: Researchers who have been burned by an unpaid report, and protocols wanting to signal they will actually pay.
- **Score**: 7/10
- [Official Website](https://hats.finance/)

## 🔗 Conclusion & Further Reading

Reading other people's contest findings is, for most people, a faster way to learn than reading vulnerability taxonomies. A taxonomy tells you a bug class exists; a contest report shows you the exact line that shipped, what the reviewer noticed about it, and how hard the severity was to argue. Work through a handful of recent contest reports before your next review. For more resources, you can refer to the [Technical Resources README](./README.md).

## 🙏 Want to Contribute?

Know a contest or bounty platform that belongs here? Feel free to open a pull request or reach out to us.

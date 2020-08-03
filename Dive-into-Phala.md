# Phala and other projects
## Brief introduction of Phala
Phala is a Substrate-based confidential smart contract blockchain on which you can develop confidential-preserving and privacy-first blockchain apps. Member of Substrate Builders Program starting lineup. Recipient of Web3 Foundation Grant. Phala will be a parachain of Polkadot, freeing the privacy computing power of countless CPUs to provide a confidentiality-preserving function for all blockchains.

Phala dedicates itself to release computing powers in TEEs to serve other blockchains of Polkadot and other ecosystem products such as DeFi. We hope the value of privacy protection could be extended to “confidentiality protection”, using our tech to protect all data from leak and breach.

As we know, on all blockchains, for now, data and information are completely transparent. And Phala aims to create a confidential smart contract that could process general-purpose computing with Turing completeness.

## Most of us have heard of pLibra, but we don't know much about Phala. Can you give us a brief explanation of the relationship between pLibra and Phala?

Phala is the underlying protocol, and pLIBRA implements the first Dapp on top of it.

In fact, the Phala team was founded in the middle of 2018 when we realized that the Web3.0 ecosystem of smart contracts could be de-trusted, but at the cost of all data being open and transparent, which was obviously a huge barrier to the "decentralization" of many applications. We wanted to solve this problem, so the Phala team was formed to develop confidential smart contracts.

Over the course of more than a year, Phala gradually grew from a concept to white paper. But as I said, the protocol is a hard thing to feel directly, so we're going to create an application that gives you a real experience of our core capabilities that only Phala can do. So in the middle of 2019, we came up with pLIBRA, which takes advantage of Phala's functions to protect privacy for Libra users. We also improved Phala's infrastructure while developing pLIBRA. So far we have completed Milestone2 and most of the code was open source.

In order not to be affected by Libra's progress, we are also working on another application in parallel: **Web3 Analytics**, which also gives users an intuitive sense of the allure of privacy technology.

## What are Phala's core advantages over similar products?

At present, all TEE protocols are unable to call between confidential smart contracts. It is also called composability, which is a major prerequisite for the existence of the DeFi ecology on ETH. Through innovative design, Phala makes it possible between contracts and even across chains.

## Phala and Polkadot have some similarities in the structure design. Can you explain the design idea in detail?
Phala is a confidential smart contract for trusted hardware (currently Intel).

Bitcoin is the first and most widely known de-trusted currency, which mainly solves the double-spending problem by blockchain. But as long as blockchain is used, the data has to be public, which makes many applications that require data confidentiality untrustworthy.


Phala is not Byzantine. We de-trust with trusted hardware guarantees, but hardware alone can not solve two problems below: availability and state consistency. Hardware,  can not provide service without power, which is not satisfied with availability. When multiple trusted nodes compute and interact, the unknown sequence of code execution results in double-spending, which does not satisfy state consistency.

So we are back to the same problem as bitcoin, and we need to solve both problems with blockchain. The state data is encrypted and stored on chain so that anyone can download it without permission. With the consensus algorithm, each node can get a consistent state.



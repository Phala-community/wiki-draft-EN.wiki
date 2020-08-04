# Phala and other projects
## Brief introduction of Phala
Phala is a Substrate-based confidential smart contract blockchain on which you can develop confidential-preserving and privacy-first blockchain apps. Member of Substrate Builders Program starting lineup. Recipient of Web3 Foundation Grant. Phala will be a parachain of Polkadot, freeing the privacy computing power of countless CPUs to provide a confidentiality-preserving function for all blockchains.

Phala dedicates itself to release computing powers in TEEs to serve other blockchains of Polkadot and other ecosystem products such as DeFi. We hope the value of privacy protection could be extended to “confidentiality protection”, using our tech to protect all data from leak and breach.

As we know, on all blockchains, for now, data and information are completely transparent. And Phala aims to create a confidential smart contract that could process general-purpose computing with Turing completeness.

## Most of us have heard of pLibra, but we don't know much about Phala. Can you give us a brief explanation of the relationship between pLibra and Phala?

Phala is the underlying protocol, and pLIBRA implements the first Dapp on top of it.

In fact, the Phala team was founded in the middle of 2018 when we realized that the Web3.0 ecosystem of smart contracts could be de-trusted, but at the cost of all data being open and transparent, which was obviously a huge barrier to the "decentralization" of many applications. We wanted to solve this problem, so the Phala team was formed to develop confidential smart contracts.

Over the course of more than a year, Phala gradually grew from a concept to white paper. But as I said, the protocol is a hard thing to feel directly, so we're going to create an application that gives you a real experience of our core capabilities that only Phala have. So in the middle of 2019, we came up with pLIBRA, which takes advantage of Phala's functions to protect privacy for Libra users. We also improved Phala's infrastructure while developing pLIBRA. So far we have completed Milestone2 and most of the code was open source.

In order not to be affected by Libra's progress, we are also working on another application in parallel: **Web3 Analytics**, which also gives users an intuitive sense of the allure of privacy technology.

## What are Phala's core advantages over similar products?

At present, all TEE protocols are unable to call between confidential smart contracts. It is also called composability, which is a major prerequisite for the existence of the DeFi ecology on ETH. Through innovative design, Phala makes it possible between contracts and even across chains.

## Phala and Polkadot have some similarities in the structure design. Can you explain the design idea in detail?
Phala is a confidential smart contract for trusted hardware (currently Intel).

Bitcoin is the first and most widely known de-trusted currency, which mainly solves the double-spending problem by blockchain. But as long as blockchain is used, the data has to be public, which makes many applications that require data confidentiality untrustworthy.

Phala is not Byzantine. We de-trust with trusted hardware guarantees, but hardware alone can not solve two problems below: availability and state consistency. Hardware,  can not provide service without power, which is not satisfied with availability. When multiple trusted nodes compute and interact, the unknown sequence of code execution results in double-spending, which does not satisfy state consistency.

So we are back to the same problem as bitcoin, and we need to solve both problems with blockchain. The state data is encrypted and stored on chain so that anyone can download it without permission. With the consensus algorithm, each node is in a consistent state.

In addition to data confidentiality, we have two advantages. The first is contract-to-level parallelism, which achieves extremely high performance because, being non-Byzantine, we do not have to implement de-trust by consensus on each node. The second is the natural support for cross-chain. Phala's contracts are executed in parallel, and need to be implemented in conjunction with the interop protocol between smart contracts to call each other. This interop protocol can be used not only between contracts, but also in a variety of cross-chains (bridges in Phala, ICMP protocol for Polkadot, etc.).

So to summarize, Phala contains a main chain and a trusted hardware miner network that will strive to become a parachain of Polkadot. The contract is executed in parallel on the trusted node, and the developer deploys the bridge and Dapp in the form of a contract over the network. Among them, the main chain provides cross-contract, cross-chain calls, miners provide computing power, and the bridge communicates with the external blockchain.

Due to the characteristic of Phala, our network structure is somewhat similar to Polkadot's, but with a very different focus. First, Polkadot addresses cross-chain communication, while Phala is more concerned with interoperability between parallel contracts. For example, our main chain is responsible for inter-contract communication, while the relay chain in Polkadot is responsible for cross-chain communication. Second, the parachain of Polkadot is heterogeneous and Byzantine, while the trusted nodes of Phala are homogeneous and non-Byzantine. Therefore, Polkadot challenges cross-chain security, and we rely on the security provided by Polkadot to implement more complex business logic.

## Can you introduce the similarities and differences or innovations of Phala compared with other projects?

Phala Network is a general, cross-chain, confidential smart contract platform. We believe that the blockchain is best at providing a trusted third party and reducing the cost of establishing trust. Therefore, the smart contract platform that provides privacy, performance and greatly reduces the development threshold will bring more new DAPP applications.

In the vision of Web3.0, there are independent decentralized value networks and economic systems, decentralized storage and distribution of content. An important part of this ideal is missing: the mix of technology for complex applications. Let's look at what is needed to implement a complex application:

### Comparison of technical features
| Projects      | TEE  | If there is a state <1> | Availability <2> | Contract interoperability<3> | Cross-chain |
| :------------ | :--: | :--------------: | :--------------: | :--------------------------: | :---------: |
| Oasis Labs    |  ✓   |        ✓         |        ✓         |              ×               |      ×      |
| TEEX          |  ✓   |        ×         |        ×         |              ×               |      ×      |
| Phala Network |  ✓   |        ✓         |        ✓         |              ✓               |      ✓      |

Notes:

- If there is a state<1> : stateless contracts only apply to computing tasks that are executed once, because multiple executions cannot be correlated before and after. Typical contracts are stateful: the balance of ERC20 tokens, the DEX position data, the DID, and so on. Stateful contracts can be used commonly.

- Availability <2>: means that the execution of the contract is automatic and mandatory, and will not be prevented by the malicious actions of either party (such as not providing the data required by the contract). Availability is one of the basic security guarantees for blockchains such as Ethereum.

- Contract interoperability <3>: refers to the mutual calls and combination between contracts. As a reference, 80% of the Top10 contracts on ETH used contract calls and combinations. In the DeFi project, a combination of several ERC20 tokens is most common for the use of smart contracts.

### Comparison of product features
| Projects      | Provide smart contracts to other chains | Run confidential smart contracts | Build complex applications <1> |
| ------------- | :-------------------------------------: | :------------------------------: | :----------------------------: |
| Oasis Labs    |                    ×                    |                ✓                 |               ×                |
| TEEX          |                    ✓                    |                ×                 |               ×                |
| Phala Network |                    ✓                    |                ✓                 |               ✓                |

Notes:
- Build complex applications <1>: A complex application is one that USES more than one of the following services

  - More than one contract interoperates
  - Joint calculation of confidential data
  - Contracts interoperate across chains
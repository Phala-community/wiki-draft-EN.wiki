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

# Technology
## How does Phala work, in less technical expression?

First of all, let's talk about what the Phala protocol is trying to solve:

In 1982, Academician Qizhi Yao put forward an idea called "millionaire". Two millionaires meet on the street. Each wants to know who is richer without revealing the exact amount of their wealth. How do you know who has more money without a third party?

In the field of cryptography, the problem can be described as "a collaborative computing problem between a group of distrustful participants that protects privacy without a trusted third party." He also released a theoretical framework called "Secure Multi-party Computation" (MPC).

At present, there are two mainstream methods to solve this kind of problem: one is to use pure cryptography, which sounds the most ideal one, but in fact, the current computing power is not up to the cost of this method; The other approach is to use a hardware design that implements a Trusted Third party (TTP), which can receive private data input from multiple parties, execute the established logic honestly, and report back the results. This hardware solution is already owned by thousands of devices, and this is the CPU TEE (Trusted Execution Environment).

Sounds amazing? Actually everyone probably has this kind of trusted hardware, like the iPhone's fingerprint feature. iPhone has a chip dedicated to fingerprint verification and storage. There is absolutely no way from the outside to interfere with the entire validation process or read any validation data. The chip only tells the app developer a "yes" or "no". Developers can trust fingerprint verification results as long as they can prove that the verification environment is complete.

What does this have to do with blockchain?

As you can probably see, the smart contracts in the blockchain are open, transparent and verifiable. In many situations of trust crisis, smart contracts play a very good role. But what if I want to execute a smart contract that no one can see? Let's say we have some confidential corporate data that we want to implement on the blockchain. How do we do that? There is no mature method yet. So we want to implement smart contracts that protect privacy through trusted intermediaries!

# Privacy Protection
## Speaking of private computing, most users are insensitive. Could you introduce more from the perspective of future daily life? What is missing without privacy computing power?

Privacy protection is a progressive development process. Starting at the legislative and compliance level, if we have more advanced technology tools, they will lead to less frictionless, more efficient, and more thorough solutions towards privacy protection.

In the era of big data, we have seen the explosive growth of data, but the preservation of data is purely dependent on the credit of large companies. The reason behind this is that the data is so easily copied that users themselves cannot keep it safe.

There is a famous idea called Murphy's Law, which means that if there are two or more ways to do something, and one of them will cause a disaster, someone will definitely choose it. So it actually means: if something has the possibility of going bad, no matter how small the possibility is, it will always happen.

Therefore, we may notice the following phenomenon:

- As you register more and more accounts, we find that our ID Numbers, Phone Numbers, QQ Numbers are frequently in the harassment calls, telecom fraud.
- As artificial intelligence grows, we find that our facial images are used in many company databases for machine learning, but the data can also be used to unlock and authenticate by hackers.
- Not one of these crimes, but one that all Internet companies are doing: using your data to figure out your portrait and behavior so they know how to make more money!

This is a case from the perspective of personal privacy, and there is also a lot of business in which the confidential information of companies and enterprises is not protected due to the flow of business data, which I will not share too much here.

Some people will argue No pain, no gain. If I don't hand over the data, how can they offer me a better service?

If such technology does not exist in the world, then this is an ethical issue; If such a technology exists, then this is not a problem, but a requirement, which happens to be what the Phala protocol is best at solving, namely situations involving sensitive data exchange and computation.

## One of Alibaba's database tables was leaked, which contained 1.3 billion detailed transfer records of users, presumably due to poor custody of other partners corporated with Alibaba. How can this situation (A provides B with some confidential data for analysis and research) be avoided by means of private computing?

Good question! The problem you describe is not unusual among Internet companies: your data flows mainly in two ways:

- Offline file. Product A finds B to calculate the performance of the product within 100 days. After running in the database, B will drop the result to A. Because the data is so easy to copy, data leakage is common in any company, which will only be late but never absent.
- The second way is the interface. This sounds advanced, but it's just as dangerous: data requests can also be crawled down in the form of the script. As with the first method, the fields are usually neat: ID number, phone number, user ID, and address are the most common pieces of data.

So how do you optimize it?

As for Phala, in this situation, Ali stores the encrypted data at an address (such as an IPFS hash), and the key is only owned by Ali's data manager and TEE.

If any company, such as Didi, wants to request the data to calculate the average DAU value for all Ali pay users within 100 days, they can write this request into code and submit it to the blockchain. If there is nothing wrong with Ali's audit code, this code (confidentiality contract) will run in the TEE after the authorized signature. The data is read from IPFS hash value and compute in the TEE, and output a result in plaintext to Didi. Didi can only know "within 100 days Alipay users' DAU average value= 250 million", but can't get any confidential information of Ali.

If this security process can be popularized, it will definitely reduce the leakage problem of each company effectively!

## As a commercial company, I need to translate an important piece of text, but because it is confidential, I may not feel secure to directly send it to Baidu Translation. Then, in a trusted computing environment, how can I trust a third-party service? Am I sending an encrypted text?

Let me start with what we are doing now: let's say the one side is the Ministry of Foreign Affairs and Baidu Translate is on the other.

The Ministry of Foreign Affairs will privatize a complete set of Baidu Translation services in its IT department. Baidu may even package the servers and send them directly to the Ministry of Foreign Affairs (because Baidu is afraid of customers stealing key codes), so the Ministry of Foreign Affairs will have a privatized Baidu Translation deployed and feels secure. There are two problems:

- The first is the high cost of such a service for big business. It would be impossible to make the deal for less than millions of dollars.
- The second is to forget about smart services with high accuracy. Because once the content is on the cloud, it leaks. So the effect is compromised: try to think of the offline maps before and Google Map for now, then you can see how much the difference is.

So what do you do with the trust computation? And just almost the same example: Baidu will run the translate engine code through the TEE cluster, and training data can be encrypted and deployed in the external. Every translation requested by the Foreign Ministry is output through TEE's cluster, ensuring that Baidu does not know what the client's request contains, so that everyone is satisfied.
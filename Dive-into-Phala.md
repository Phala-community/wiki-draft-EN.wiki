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

At present, all TEE protocols are unable to invocate between confidential smart contracts. It is also called composability, which is a major prerequisite for the existence of the DeFi ecology on ETH. Through innovative design, Phala makes it possible between contracts and even across chains.

## Phala and Polkadot have some similarities in the structure design. Can you explain the design idea in detail?
Phala is a confidential smart contract for trusted hardware (currently Intel).

Bitcoin is the first and most widely known de-trusted currency, which mainly solves the double-spending problem by blockchain. But as long as blockchain is used, the data has to be public, which makes many applications that require data confidentiality untrustworthy.

Phala is not Byzantine. We de-trust with trusted hardware guarantees, but hardware alone can not solve two problems below: availability and state consistency. Hardware,  can not provide service without power, which is not satisfied with availability. When multiple trusted nodes compute and interact, the unknown sequence of code execution results in double-spending, which does not satisfy state consistency.

So we are back to the same problem as bitcoin, and we need to solve both problems with blockchain. The state data is encrypted and stored on chain so that anyone can download it without permission. With the consensus algorithm, each node is in a consistent state.

In addition to data confidentiality, we have two advantages. The first is contract-to-level parallelism, which achieves extremely high performance because, being non-Byzantine, we do not have to implement de-trust by consensus on each node. The second is the natural support for cross-chain. Phala's contracts are executed in parallel, and need to be implemented in conjunction with the interop protocol between smart contracts to invocate each other. This interop protocol can be used not only between contracts, but also in a variety of cross-chains (bridges in Phala, ICMP protocol for Polkadot, etc.).

So to summarize, Phala contains a main chain and a trusted hardware miner network that will strive to become a parachain of Polkadot. The contract is executed in parallel on the trusted node, and the developer deploys the bridge and Dapp in the form of a contract over the network. Among them, the main chain provides cross-contract, cross-chain calls, miners provide computing power, and the bridge communicates with the external blockchain.

Due to the characteristic of Phala, our network structure is somewhat similar to Polkadot's, but with a very different focus. First, Polkadot addresses cross-chain communication, while Phala is more concerned with interoperability between parallel contracts. For example, our main chain is responsible for inter-contract communication, while the relay chain in Polkadot is responsible for cross-chain communication. Second, the parachain of Polkadot is heterogeneous and Byzantine, while the trusted nodes of Phala are homogeneous and non-Byzantine. Therefore, Polkadot challenges cross-chain security, and we rely on the security provided by Polkadot to implement more complex business logic.

## Can you introduce the similarities and differences or innovations of Phala compared with other projects?

Phala Network is a general, cross-chain, confidential smart contract platform. We believe that the blockchain is best at providing a trusted third party and reducing the cost of establishing trust. Therefore, the smart contract platform that provides privacy, performance and greatly reduces the development threshold will bring more new DAPP applications.

In the vision of Web3.0, there are independent decentralized value networks and economic systems, decentralized storage and distribution of content. An important part of this ideal is missing: the mix of technology for complex applications. Let's look at what is needed to implement a complex application:

### Comparison of technical features
| Projects      | TEE  | Status <1> | Availability <2> | Cross-Contract interoperability<3> | Cross-chain |
| :------------ | :--: | :--------------: | :--------------: | :--------------------------: | :---------: |
| Oasis Labs    |  ✓   |        ✓         |        ✓         |              ×               |      ×      |
| TEEX          |  ✓   |        ×         |        ×         |              ×               |      ×      |
| Phala Network |  ✓   |        ✓         |        ✓         |              ✓               |      ✓      |

Notes:

- Status <1>：Stateless contracts are only suitable for a one-time execution of computing tasks. Since they cannot associate multiple executions before and after, they are not suitable for general-purpose smart contracts. Typical contracts are stateful: ERC20 token balance, DEX  position data, DID identity information, etc. Stateful contracts are used in various situations.
- Availability<2>：Means that the execution of the contract is automatic and mandatory, and will not be stalled by the malicious actions of any party (such as not providing the data required by the contract). Availability is one of the basic security guarantees of blockchains such as Ethereum.
- Cross-contract interoperability<3>：Refers to the invocation and combination between contracts. For reference, 80% of the top 10 contracts on  Ethereum use invocation and combinations of contracts. In DeFi projects, the combination of multiple ERC20 tokens is the most common usage of smart contracts.



#### Product Features

| Project       | Provide confidential contracts to other chains | Run confidential smart contracts | Build complex applications<1> |
| ------------- | ---------------------------------------------- | -------------------------------- | ----------------------------- |
| Oasis Labs    | ×                                              | ✓                                | ×                             |
| TEEX          | ✓                                              | ×                                | ×                             |
| Phala Network | ✓                                              | ✓                                | ✓                             |

Notes：

- Build complex applications<1>：Complex applications are applications  that use any or more than one of the following services
  - Interoperability between more than one contract
  - Joint computation of confidential data
  - Contract cross-chain interoperability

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

There is a famous idea called Murphy's Law, which means that if there are two or more ways to do something, someone will definitely choose the one that will cause a disaster. So it actually means: if something has the possibility of going bad, no matter how small the possibility is, it will always happen.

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

## How to solve the problem of using shared but confidential data between companies in three technical ways?

There are many technologies for privacy protection, and each has its scope. So I would like to propose a simple framework first, to make a classification of specific problems.

In the first and simplest case, the partners want to share their data without revealing any information to others, in which case it's just common encryption.

In the second case, the partners still share the data and they want others to know nothing except the characteristics of the data. In this case, zero-knowledge proof can solve the problem. For example, when using Zcash, the recipients and senders know the amount of the transaction, which they don't want others to know. At the same time, to make sure the transaction is legitimate, it needs to prove to the network that the money actually exists and has not been spent.

The third is more complex, with participants unwilling to share the data and less willing to let others see it, but wanting to show some of the characteristics of the data. This situation describes a classic secure multi-party computing problem that TEE and MPC can solve.

In fact, many situations suit for this. Several Internet advertising firms, for example, each have some data on their users' behavior. If they integrate the data, ads will be much more accurate, however, the business data is too sensitive to share with each other. This is where technology is needed, "the participants don't want to share data with each other," but want to be able to use data from multiple sources to compute.

To sum it up: when members can share data and do not need to disclose information, common encryption. When data can be shared among members and only data characteristics need to be disclosed, zero-knowledge proof can be used. TEE and MPC can be used when data cannot be shared among members and data characteristics need to be exposed.

Back to the question. The first problem, the joint use of data between multiple companies, is to consider whether companies are willing to share data. If so, the zero-knowledge proof is an alternative; otherwise, TEE or MPC is required.

## If we need to make the Sogou input method not gain any user privacy, and achieve the same function as now, how? Maskbook became a hit last year. What do you think of this "light mode" of privacy application?

How to use Sogou input method and protect privacy? The experience improvement of input method comes from two kinds of data: a large amount of fresh corpus and users' personal habits. In this situation, users and users, and users and Sogou are unwilling to share data with each other, and they want to use the data of all parties to improve the algorithm model. So this is a secure multi-party computation problem that can be solved by TEE and MPC.

The interesting thing about this problem, however, is that a slight concession to confidentiality can make the solution much cheaper in a clever way. The algorithm model is trained, but the process of updating the model does not necessarily require the original data. In other words, it's possible to make a series of transformations of users' data so that it no longer contains privacy, but it's still able to update the model. This algorithm is called federated learning, which is a privacy protection scheme for deep learning. Under this algorithm, model and update data can be fully exposed. Among them, the transformation step of updating data can adopt a mathematical method or TEE, MPC.

"Light mode" is amazing, with the most direct way to solve the most urgent problems, in order to attract users. I think incremental development is a universal law, not just for privacy protection, but for the entire Internet industry. Blockchain practitioners must be aware of the reality that we are still in the early stages of blockchain and Web3.0, or maybe we even didn't get there. Users who are used to the Web2.0 experience will not adapt to Web3.0 overnight. It's the same with privacy protection. We have the most advanced technology, but in order to make the most of it, we have to go back to the product. Maskbook is a good entry point to guide Web2.0 users into the Web3.0 ecosystem from the user side. Personally, I suggest starting from the company side and gradually opening up the market for privacy protection. Once users are generally on board, more radical and thorough solutions can begin to show their capabilities.

## How does private computing help users have their own data?

First of all, more than 99.999% of the current user data is not on-chain, it is off-chain. So the question becomes: How can we help Internet users around the world protect their private data?

As we all know, the reason the Internet has been able to flourish and create so many smart services is that everyone's every move is reported to Internet companies through buried points. Companies can merge, acquire, and resell their data, so giants like BAT and FLAG can make the most efficient insights and business decisions.

So how do you change that? We want to start by tracking the buried point content and make the world a better place one step at a time. We want to be able to provide access to a low cost, Google Analytics-like analysis tool, which is able to help developers and enterprise to analyze product data under the premise to protect the privacy of users. And anyone after authorized can analyze confidential data in the long tail. This product is called Web3 Analytics (the following abbreviation W3A).

We designed this product from the perspective of data rights, and finally formed the tripartite of powers:

- Data ownership: physically ensure that data ownership only belongs to the user, and the key is to protect privacy
- Data computing power: The computing power is enforced by the licensing system through blockchain security, and therefore belongs to the confidential smart contract (the purpose of Phala network is to run the confidential smart contract).
- Data usage rights: transferred by the authority system. The user authorizes the developer, and the third party can use the authorized part

Numerous blockchain projects boast that they can "break the data island", which makes me tedious. And as you can see, how do we implement that?

- First, W3A provides Web and mobile SDK: a website owner can access the W3A SDK and track buried point content through end-to-end encryption. Here's the guarantee: the private key is only owned by the user and the TEE miner device, and neither the developer nor we can decrypt the data
- Second, decentralize user data management: Users can enter the W3A console to manage data and its access rights with his private key signature. He can delete and download all his data
- Third, to the third party who wants to use the data: he can submit for Phala network confidential smart contracts through the templated W3A contract or a custom SQL. These computing contracts will check whether the user authorizes the private key signature. If completed, the analysis program can finish data analysis in the TEE, and showed the result data to the developer. In this process, no one can see the data, but the whole process and data are trusted

So one might ask, does integrating W3A require complex development?

The answer is no, just embed a few lines of code into an existing application, and our confidential contract will do the rest. It's as simple as integrating Google Analytics. We will provide a personal data management App for users and a data analysis backend for developers.

## What technical schemes do you have when it comes to the storage in the trusted computing process?

- The first is the end-to-end encryption, which is very mature and I won't mention too much.
- The second is the encrypted data, which we will implement in three ways:
  - By default, we use decentralized storage agreements, such as Filecoin, Sia and so on. Or even we choose a few strategic partnership agreements, such as Crust, a decentralized storage scheme that optimizes the proof of space and time using TEE.
  - And we also support users to choose where to store the data by themselves. Some people just want centralized storage. In this case, we will identify it so that those who use the data will also notice its specialty.

## Assume that I am a smart contract developer on ETH and want to integrate your privacy computing capacity, what do I need to do? Do I modify the codes directly or re-deploy it on another platform?

We have two ways to implement it.

If you don't want to completely migrate from Ethereum, you can invocate Phala through the bridge contract on ETH. Developers only need to deploy a confidential contract on the Phala chain to implement their core business. Through the cross-chain data, we can allow two-way invocations from ETH to Phala, which can not only realize the confidentiality of Phala, but also reuse the rich ecology on ETH.

Complete migration can perform better. Phala supports WASM smart contracts and any language that supports WASM can be used to develop Phala contracts. In particular, for the existing Solidity code, the compiler can be used to automatically migrate the code from Solidity to WASM.

## In the ideal data privacy scheme, there will be a variety of data privacy protection. From the perspective of design, how do we extend the design of the data privacy for apps?

Now there are various techniques that can implement different degrees of privacy protection. They are often divided into three generations:

- The typical representatives of the first-generation technology are Zcash and Monero. They have achieved transaction privacy protection through technologies such as zero-knowledge proof, ring signature, and confidential transaction. An outstanding feature is that their technology can protect the transaction privacy of native currencies.
- The typical representative of the second-generation technology is Aztec, a privacy protocol on Ethereum, which uses a technology similar to Zcash and can protect transaction privacy for any ERC20 token. The second-generation technology is an extension of the first-generation, but they can only protect transaction privacy. If it involves Turing-complete smart contracts, they can't do anything.
- In the third generation of technology, we hope to expand the concept of 'privacy protection' to 'confidential protection'. Privacy not only refers to the user's transaction privacy, but also protects any confidential data in the smart contract from being leaked. With the current smart contract technology, all data must be fully disclosed, and we hope that the 'Confidential Smart Contract' can be the same as Ethereum's Turing complete smart contract, which can perform general computations without exposing confidential data.

At present, confidential smart contract technology can be realized through multi-party computing (MPC) and trusted execution environment (TEE). The former is based on pure cryptographic techniques such as homomorphic encryption and zero-knowledge proof, does not rely on hardware, and can be efficiently applied in some specific fields, such as verifying random numbers, generating distributed keys, etc., but there is an average of one million times of the performance loss in general computing. The latter is based on trusted computing hardware (mainly Intel CPU), but it can already implement general-purpose computing efficiently.

Phala Network chose a trusted computing solution and is committed to implementing a universal Turing-complete smart contract that protects confidential data.

# Contracts

## Why is cross-contract communication difficult?
- All Eth miners are executing the contracts at the same time, and the consensus algorithm and safety are defined by Ethereum, so there is no problem communicating between the contracts. The problem is that the progress is too time-consuming.
- Because TEE's blockchain consensus is guaranteed by TEE, each miner runs confidential contracts separately otherwise the entire work will get into trouble if some software is hacked. Another advantage is that this supports the system for parallel computing, and improves the performance.

## Based on this question, how to implement trusted and verifiable function?
Ekiden's solution is to compute each confidential contract locally and output the results on-chain. The downside is that this method will cause the inability of the invocation between confidential contracts.

TEEX is not a computing network for running smart contracts. In smart contracts, all outputs are determined if given inputs. Therefore, the inputs are generally on-chain data. TEEX is more about separate computing tasks, where users directly provide data without a consistency guarantee. So TEEX is not available when it comes to computing the state synchronization between tasks.

We detected this requirement and problem, and our design went one step further: contracts could invocate each other before performing computations, and Contract B could refer to the on-chain results of Contract A. This implementation method is very similar to the design of Polkadot's relay chain and parachain. The difficulties lie in data synchronization, state sequence and communication protocol. After studying with the Polkadot team, we have designed a mature scheme. It is easy to achieve the same effect with TEEX on Phala, but the reverse is not possible. 

## How to ensure the authentication security of confidential contracts?
If the buyer can submit an analysis code arbitrarily and the seller approves and executes it, most sellers will not be able to audit. And it is easy to embed bugs in complex code that are hard for auditors to detect.

- We can maintain a codebase that holds the common audited modules, and if we build blocks from existing modules, there will be much less work.
- Support for a generic analysis tool that covers a wide range of requirements with low audit costs (Centralized SQL class data Market product: Google BigQuery), such as SQL. 

# TEE
## What is TEE？
In a single word, the TEE Execution Environment is "isolated". We ensure the confidentiality and non-interference of the execution process by establishing a completely enclosed environment at the hardware level.

Sounds incredible? Everyone probably has this kind of trusted hardware in their phones, such as the iPhone's fingerprint feature. The iPhone has a chip dedicated to fingerprint verification and storage. There is absolutely no way from the outside to interfere with the entire validation process or read any validation data. The chip only tells the app developer a "yes" or "no". Developers can trust fingerprint verification results as long as they can prove that the verification environment is complete.

## Is it difficult to migrate the code?
The code that runs inside the TEE needs to be developed under our SDK. But the buyer company, generally, already has a technical solution. Machine learning, for example, if performed within TEE, would require migrating a whole set of code to the SDK at a high cost.

## Deep learning generally uses GPUs for massive computing. Is TEE based on CPU?
- Currently, TEE only supports CPU. Nvidia is adding TEE support for its GPUs, so GPU computing will be possible in the future (but not now)
- Consider parallel computing with numerous CPUs. In Google's experience, less complex computing tasks can be solved with the stack machine

## What if TEE could be based on GPU? How to face the problem of TEE centralization when computing power is higher?
To begin with, the higher TEE's computing power, the better it is for Phala, without causing the centralization problem, which is a characteristic of the TEE-blockchain combination architecture. The underlying reason is a fundamental difference between Phala and today's blockchain principles.

Bitcoin and Ethereum use blockchain to solve the double-spending problem, and the price is that they need to run an expensive consensus algorithm on each node to achieve the consistent state of all nodes, thus implementing "de-trust".

Unlike these chains, Phala's de-trust not only allows the hardware to act as a third party through trusted hardware guarantees but also enables data confidentiality. Thus, Phala's nodes are technically "non-Byzantine" in nature, and the contract can be safely executed without the need for an expensive consensus algorithm.

Since Phala miners are non-Byzantine, some very practical features are available.

The first is the parallelism at the contract level. Since non-Byzantine, we do not need to de-trust by consensus on each node, so each contract only needs to run on at least one miner, and each miner is only responsible for running his own contract, with different contracts executed in parallel throughout the network. As a result, the computational performance of the network increases linearly with the increase of miners, which can accomplish very high performance.

The second is the inherent support of cross-chain. Phala's contract is executed in parallel, so we used the blockchain to complement TEE and designed a set of inter-contract interoperability protocol, which is compatible with Polkadot's XCMP, so cross-chain invocation is as simple as contract invocation.

## It seems that your current technology solution is more dependent on Intel. Most people think that Intel may less likely to do evil, but technically it would be better to be able to switch freely. So what are your plans in this respect? Are you considering more platforms? Such as AMD?

First, let's review a bit of background: TEE is a set of TEE system standards issued by Global Platform in 2010, not made by Intel alone. We have written an origin story before, you may have a look if interested.

Many commercial or open-source products generally refer to TEE standards and implement it in accordance with its defined functional interfaces. TEE standard features are approximately defined as follows:

- Security mechanism of software and hardware cooperation: Isolation is its essential attribute., which can be completed by software, hardware or more security mechanisms integrating software, hardware, IP and bus
- Computing power sharing: equivalent computing power and hardware resources that support CPU
- Openness: TEE is necessary only if there is a corresponding REE side. Only in openness can the protection of trusted execution environment be required

In addition to SGX in Intel, there are other solutions like SEV in AMD, TrustZone in ARM. But we choose Intel hardware as the first batch of TEE because the Intel platform is both open and mature. To prevent the miners (and even Intel) from doing evil, the characteristics of blockchain networks come into play: the Network is needed to verify whether the delivered CPU results are trusted. Phala Network creates an abstraction layer on the signature, not relying entirely on Intel to tell whether the signature or the result is trusted. There is a remote authentication protocol in Intel, which we just integrate it. Assuming Intel does evil, or there's a bug in the hardware, or some more mature TEE protocol comes out (like the GPU protocol for AI learning), Phala network will all integrate them well.

This can also be considered as a complementary to TEE from blockchain!
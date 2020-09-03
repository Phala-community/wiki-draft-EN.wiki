# Phala and other projects
## Brief introduction of Phala
Phala is a Substrate-based confidential smart contract blockchain on which you can develop confidential-preserving and privacy-first blockchain apps. Member of Substrate Builders Program starting lineup. Recipient of Web3 Foundation Grant. Phala will be a parachain of Polkadot, freeing the privacy computing power of countless CPUs to provide a confidentiality-preserving function for all blockchains.

Phala dedicates itself to release computing powers in TEEs to serve other blockchains of Polkadot and other ecosystem products such as DeFi. We hope the value of privacy protection could be extended to “confidentiality protection”, using our tech to protect all data from leak and breach.

As we know, on all blockchains, for now, data and information are completely transparent. And Phala aims to create a confidential smart contract that could process general-purpose computing with Turing completeness.

## Please share the latest news from your team.

Hi guys this is Marvin from Phala Network. Phala is a Substrate-based confidential smart contract blockchain on which you can develop confidentiality-preserving and privacy-first blockchain apps. Phala will be a parachain of Polkadot, freeing the privacy computing power of countless CPUs to provide a confidentiality-preserving function for all blockchains.

In the middle of 2020, Phala finally walks into the phase of decentralization — You can now set up nodes to support Phala Network, anytime at anywhere. Testnet Rorschach is featured for functions that outline Phala’s value and vision of privacy protection such as NPoS and Dark Wallet.

We named PoC-2 as Rorschach, a fictional character and an anti-hero in the acclaimed 1986 graphic novel miniseries Watchmen, published by DC Comics. You can run Gatekeepers or Full node now, Gatekeeper will be responsible for processing blocks and Keystore management, playing a crucial role to guarantee the utility and confidentiality of Phala Network. 

We have won another grant called Web3 Analytics from Web3 foundation! Web3 Analytics is a decentralized Google Analytics alternative aiming to give users full control of their data. It provides web performance measurement, customized statistics, and data visualization dashboard, with the cost of integrating only 10 lines of code. Empowered by TEE network, Phala confidential smart contract runs the computation of data analysis in TEE nodes and outputs only the results to the authorized parties, isolated and in parallel.

Phala will, in the near future, run as the parachain of Polkadot and the infrastructure of blockchain confidentiality to provide data protection service with contract-level parallel computing performance.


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

In addition to data confidentiality, we have two advantages. The first is contract-to-level parallelism, which achieves extremely high performance because, being non-Byzantine, we do not have to implement de-trust by consensus on each node. The second is the natural support for cross-chain. Phala's contracts are executed in parallel and need to be implemented in conjunction with the interop protocol between smart contracts to invocate each other. This interop protocol can be used not only between contracts but also in a variety of cross-chains (bridges in Phala, ICMP protocol for Polkadot, etc.).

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



### Product Features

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

## What are Phala's features and advantages compared to other privacy contract projects like Origo?

Origo is a privacy contract chain based on zero knowledge proof, which can implement more general confidential computations. Here's a look at a variety of existing privacy technologies:

"Ref: In an ideal data privacy scheme, there must be multiple kinds of data privacy protections. From the perspective of design, how to further devise the application  data privacy?"

In TEE based scheme, Ekiden of OasisLabs is one of the relatively complete protocols, but all such TEE protocols cannot achieve mutual invocation between contracts, which is also called composability. We all know that composability is a major prerequisite for the EXISTENCE of the DeFi ecology on Eth, and Phala achieves composability between contracts and even across chains through innovative design.

## Orchid, Phala, and Dimension are all projects dedicated to privacy protection, and one of the interested questions is, how does the project protect the privacy of the project's users themselves? In other words, how do you convince users that you won't or can't "monitor" their privacy?

The product is completely open source and each part can be verified.

There is no other way.

That is Phala team's motto: Don't Trust, Verify.

## Can you talk about each other's projects? And will there be more chances for cooperation or communication in the future?

For well-known reasons, a service like Orchid is difficult to promote publicly in mainland China. But we think it's an important service to protect privacy. We find TEE to be a good fit between privacy enhancement and performance optimization, and wonder if there is a suitable opportunity to collaborate in the execution of the Orchid distribution circuit.

As for Dimension, we are more familiar with each other. I believe that with the same version, there are many cooperation possibilties in personal data encryption, sharing and authorization.

## Has the Corona Virus affected the normal progress of Phala? Is there any progress or information on the project that can be shared with our community members?

Phala Network is relatively working well and has not been affected by the outbreak. Starting with the quarantine in Jan 2020, our team was actually in a better state of development. Over the course of a few months, we not only launched our testnet, implemented the Web3 Analytics demo development, Web3 Foundation Grant applications, economic model design, and other important work, but we also realized that working remotely is actually great.

Of course, I'm not saying we're going to the extreme of telecommuting -- there are still productivity issues that need to be addressed. But given the fact that our core teams often meet and discuss, we found that telecommuting isn't actually inefficient. For example, our excellent community manager Antonia is based in Hangzhou, while my founders and I based in Beijing. However, it does not affect Antonia to turn Phala community from a small organization into a large club with nearly 10,000 members around the world.

Not only did we determine Phala's community path through the Economic White Paper in Q1, but we also introduced a number of TEE miner facilities. On May 15, we launched a Stakedrop airdrop for Kusama chain in Polkadot, an effort to distribute a portion of the PHA tokens fairly to the Polkadot community, with over 1 million KSM participating in this event at its peak.

At the stage of POC1, we implemented simple basic functions: people can use Phala to freely coin anonymous tokens and operate private transactions. This is also the basis concept for the financial privacy protection we hope to achieve, such as pLibra, pBTC, and Dark Pool. It's nice to see that more than 200 private assets have been created by the Phala community in the POC1 phase.

Our data privacy protection product: Web3 Analytics received a grant from the Web3 Foundation, which is also the second grant (following pLibra) of Phala.

In the near future, our testnet will be upgraded to POC-2, which is the phase for decentralized governance NPOS and nomination. So far we have implemented the most critical pieces, including TEE and bidirectional validation of the blockchain, pRuntime on-chain sign up and so on. By the way, Phala in POC-2 will also bring many surprises, in which you can fully feel the capacity of Phala!

## How is the Plaha network incentive mechanism designed? What are the roles? What are the key incentives? What is the role of users?

The key resources of Phala protocol are: state data on chain, TEE computing resources off-chain, and external distributed data storage.

Thus, Phala has three core output roles:

### Gatekeeper

A Gatekeeper must be 24-7 online to manage the keys for other miners, as all the data are encrypted and stored in our condidential smart contract. Gatekeeper is more like a Validator in Polkadot, which is responsible for maintaining network consensus and security

### Trusted miner

The confidentiality of Phala's confidential smart contract is achieved by TEE, which, similar to PoW chains, requires miners running CPUs equipped with TEE to compute and execute confidential contracts. TEE miners will: Access and profit from mining client which provides computing power for the network;

### Data provider

There will be nothing without applications.

We concentrate on trusted computing, so the data (content) is necessary to get the business started. Most of the token will be used to reward developers who integrate on  W3A (as long as they have a website), as well as users on the former app or website, which is a bit like BAT's reward logic.

Paying users are mainly divided into two categories:

- Developers who need to develop and deploy confidential smart contracts. This group may find a promising product that can't be completed by a normal smart contract, so they can deploy the confidential contract through Phala to develop it
- The other part is a third party that uses a confidential smart contract. Like DAPP users, businesses, data analytics companies, etc., they need to pay Phala to get private computing results or services.

## How does Hang Yin work as the ambassador of Polkadot and what is his role in Phala?

It is a great honor to be one of the Chinese ambassadors of Polkadot. Phala's goal is to become a parachain in Polkadot ecosystem. Not only do we implement confidential smart contracts on our own chain, but we want to offer this function to other chains, and Polkadot is the perfect program to do that.

Since Phala is one of the members of Polkadot, of course we will compliment and disseminate Polkadot. As the ambassador, in addition to online AMA, we mainly hold technology sharing meetings from time to time. We have held workshops for three times in Beijing and shared a lot of experience in the ecological development of Polkadot, so as to help you avoid the pits we have ever met.

As the chief scientist of Phala Network, I am mainly responsible for the design of the protocol and solving core technical problems, so I pay more attention to the performance and security issues of the protocol compared with specific development. Of course, I also have to do programming. And it's time for a commercial break. If you are interested in Web3.0/Rust/Trusted computing, please join us!

# Polkadot

## How to achieve win-win cooperation between projects?

One of the great features of Polkadot ecology is that there is complementarity, rather than competition, between the projects.
For example, if Phala Network wants to implement its business vision of replacing better data systems in the web2.0 world, it needs:

- Phala's own privacy protocol and computing power
- Ethereum, Libra, EOS, and other public chain developers. Ethereum Bridge, Libra Bridge (we made this), EOS Bridge (Bifrost Rainbow Bridge), and native smart contract chain, i.e. Darwin, Printed, Edgeware
- Data storage. Filecoin Bridge, or other third-party data protocol (Crust)
- In order to use the third party protocol, you also need to pay money, which requires stable tokens and Defi facilities (Acala).

So you can see that any business needs the help of other businesses, which is why Polkadot can be implemented, while other chains can not. Phala always goes to great lengths to collaborate with other projects, because you can't do it on your own if you want to succeed.

## Prediction: Who will get the first slots?

A few characteristics of becoming a slots owner that I predict:

- Get a Grant
- In the Substrate Builders Program
- In the Light white Paper of Polkadot
- Community appeal/Support from Polkadot investors

Based on the above characteristics, I am more optimistic with:

Acala, Phala, Edgeware, Kilt, Chainlink, Polymath

## What changes will bring to Polkadot ecosystem after more projects join the Substrate Builders Program?

Phala joined the Substrate Builders Program when we went to Berlin last December to attend the Sub0.1 developer Meetup at Parity. Parity recommended the Substrate Builder Program in the activity.

Since we ourselves were already developing Phala parachains using Substrate, we encountered the same documentation, defects, design ideas, and other issues that developers encountered. Parity was a big company and had a lot of PR to deal with every day, so they wanted to pick some typical builders and focus on sorting out problems, solving problems, and improving the overall project efficiency.

In Substrate Builder Program, the biggest help provided by Parity included:

- Provide core engineers to answer questions almost in real time. Developers generally enjoy the same response efficiency as customers in technical communication
- Provide a specialist to follow up on the project. Including project progress, market plan and technical issues, we will communicate and propose requirements on a regular basis.
- Provide information on Polkadot, Substrate, Kusama's primary development schedule, etc
- Resource support, including activity resources, market resources, communication resources for new projects of Polkadot Ecology, etc




# W3A

## Would you please first introduce the product W3A?

I'd like to start with two questions: are Web3.0 products necessarily decentralized? Does big data have to invade users' privacy?

These are questions that haunt us as they express the disconnect between two generations of networks: we don't think there's necessarily a clear distinction between decentralized, private, and usable Internet products; We also don't think the product of blockchain world is enough web3.0. In fact, numerous blockchain DAPP and official website are using centralized Google Analytics products

Therefore, we want to be able to provide access to a low-cost analysis tool like  Google Analytics, which is able to help developers and enterprises to protect the privacy of users as well as analyze data. Under the premise of confidentiality, anyone after authorized can use long-tail data for analysis.

Web3 Analytics is a decentralized Google Analytics alternative aiming to give users full control of their data. It provides web performance measurement, customized statistics, and data visualization dashboard.  With the power of TEE, users’ personal data are kept secret and can only be used in an approved way. As a result, users literally get 100%  control of their data.

## What problem does W3A solve? And what are the functions?

We are going to build a decentralized off-chain data management and statistics tool to solve the following problems:

- Web3 developers have no choice but to trust big internet companies  and use online statistics tools like Google Analytics. (More than 70% of the  websites are using Google Analytics)
- However, in such centralized solutions, the big companies control  all the users data. Users have no way to download or delete their data,  neither decide how the data is used by others.
- Finally, users and developers cannot profit from the additional value created by their data.

Web3 Analytics is featured for:

- Automatic and customized event measurement and statistics for Web and Mobile apps
- Data visualization on the developer dashboard
- Decentralized data management: Users have 100% control over the  collected data and its access permission on a personal data console
- Data Plaza: A marketplace for data rental

## Why is this product more accessible to developers and users than Google Analytics? In addition to privacy, can it be compared with Google in terms of quantity or experience?

W3A mainly does two things: it lets users take back ownership of their data, and it breaks down the data isolations, allowing analysts to exploit the data under the users' control.

For the user, W3A not only gives the user maximum privacy control but also potentially makes profits for the user, which is similar to Brave/BAT.

For developers, the promise of privacy can reflect a sense of responsibility to users and produce additional revenue when the data generates value.

So one might ask, does integrating W3A require complex development?

The answer is no, just embed a few lines of code into an existing application, and our confidential contract will do the rest. It's as simple as integrating Google Analytics. We will provide a personal data management App for users and a data analysis backend for developers.

## How is Phala's subsequent node designed and how do developers join? Are there incentives for early developers?

In Phala network, the core roles are Gatekeeper, Trusted Miner, nominators, and Phala DAO. We adopt the NPoS mechanism, which is similar to Polkadot, to implement node election and community governance. 

The Gatekeeper is similar to the validator node, but it needs to be equipped with TEE to implement key management within TEE's network and ensure network security. 

The confidentiality of Phala's confidential smart contract is achieved by TEE, which requires miners running CPUs equipped with TEE to compute and execute confidential contracts. TEE miners will: access and profit from mining client which provides computing power for the network

Phala's governance is jointly participated by developers, Gatekeepers, investors, miners, and common users; as a DAO, they will be responsible for decisions of community governance, development, finance, and growth of the entire Phala Network.


## What is the current progress of the new product? When will it be officially launched? How to participate?

Our pivot product is W3A. We will test it in March, and it will be available to ordinary developers and users in April. At that time, Phala Network will also launch the testnet. We welcome Web2.0 and Web3.0 developers to integrate W3A into their products, as well as users to experience our personal data management App and get rewards.



# Technology
## How does Phala work, in less technical expression?

First of all, let's talk about what the Phala protocol is trying to solve:

In 1982, Academician Qizhi Yao put forward an idea called "millionaire". Two millionaires meet on the street. Each wants to know who is richer without revealing the exact amount of their wealth. How do you know who has more money without a third party?

In the field of cryptography, the problem can be described as "a collaborative computing problem between a group of distrustful participants that protects privacy without a trusted third party." He also released a theoretical framework called "Secure Multi-party Computation" (MPC).

At present, there are two mainstream methods to solve this kind of problem: one is to use pure cryptography, which sounds the most ideal one, but in fact, the current computing power is not up to the cost of this method; The other approach is to use a hardware design that implements a Trusted Third party (TTP), which can receive private data input from multiple parties, execute the established logic honestly, and report back the results. This hardware solution is already owned by thousands of devices, and this is the CPU TEE (Trusted Execution Environment).

Sounds amazing? Actually everyone probably has this kind of trusted hardware, like the iPhone's fingerprint feature. iPhone has a chip dedicated to fingerprint verification and storage. There is absolutely no way from the outside to interfere with the entire validation process or read any validation data. The chip only tells the app developer a "yes" or "no". Developers can trust fingerprint verification results as long as they can prove that the verification environment is complete.

What does this have to do with blockchain?

As you can probably see, the smart contracts in the blockchain are open, transparent, and verifiable. In many situations of trust crisis, smart contracts play a very good role. But what if I want to execute a smart contract that no one can see? Let's say we have some confidential corporate data that we want to implement on the blockchain. How do we do that? There is no mature method yet. So we want to implement smart contracts that protect privacy through trusted intermediaries!

## Why did the project choose Substrate technology? How is it going so far?

As a blockchain framework, Substrate has realized most of the common functions encountered in the blockchain development field, such as point-to-point network connection, configurable consensus algorithm, common encryption algorithm, database storage, transaction management, etc. By using Substrate, we are able to focus more on Phala's specific capabilities, which are liberated from underlying complex technologies.

Phala's goal is to become a parachain in Polkadot ecosystem. Not only do we implement confidential smart contracts on our own chain, but we want to offer this function to other chains, and Polkadot is the perfect program to do that.

Phala Network developed based on Substrate, can easily be integrated on Kusama, a cross-chain protocol on Polkadot, which has many advantages, such as cross-chain interaction and shared security -- without it, the value of cross-chain would be greatly compromised. With SPREE, Polkadot solves the security problem of cross-chain, which was the main reason we chose Polkadot. As a protocol that needs to provide privacy contract capability to other smart contract platforms, Phala Network needs to interoperate with other chains through Polkadot's cross-chain protocol. And that's the reason.

## What difficulties did Phala encounter in developing the technology?

The main difficulty is that it is hard to predict what we will meet.

One difficulty we have encountered recently is that, in order to enable TEE and the blockchain to verify each other, a Substrate light validation node needs to be implemented in TEE, and we are the first team to do so outside the Substrate. But thanks to support by Parity, we quickly implemented a prototype with their help that is already available on the current testnet.

## If it is not practical to use on-chain blockchain technology to improve Internet applications, how to understand the centralization of some privacy technology solutions?

This question can be more straightforward, in fact, it is a critical problem of the centralization of TEE, which we may question as usual, like "What hardware do you run your nodes on?" But as for today, I will just answer this question and make us less confused.

First, let's review a bit of background: TEE is a set of TEE system standards issued by Global Platform in 2010, not made by Intel alone. We have written an origin story before, you may have a look if interested.

Many commercial or open-source products generally refer to TEE standards and implement it in accordance with its defined functional  interfaces. TEE standard features are approximately defined as follows:

- Security mechanism of software and hardware cooperation: Isolation  is its essential attribute., which can be completed by software,  hardware or more security mechanisms integrating software, hardware, IP  and bus
- Computing power sharing: equivalent computing power and hardware resources that support CPU
- Openness: TEE is necessary only if there is a corresponding REE  side. Only in openness can the protection of trusted execution  environment be required

In addition to SGX in Intel, there are other solutions like SEV in  AMD, TrustZone in ARM. But we choose Intel hardware as the first batch  of TEE because the Intel platform is both open and mature. 

To prevent  the miners (and even Intel) from doing evil, the characteristics of  blockchain networks come into play: the Network is needed to verify  whether the delivered CPU results are trusted. Phala Network creates an  abstraction layer on the signature, not relying entirely on Intel to tell whether the signature or the result is trusted. 

There is a remote authentication protocol in Intel, which we just integrate it. Assuming Intel does evil, or there's a bug in the hardware, or some more mature TEE protocol comes out (like the GPU protocol for AI learning), Phala  network will all integrate them well.

Imagine if we could build a consortium on the blockchain to provide TEE with a certification infrastructure for a variety of vendors. We could further reduce the reliance on vendor trust. This is also a complementary from blockchain to TEE!

As friends from Arpa shared, using homomorphic encryption and confounding circuits to implement the MPC protocol of pure mathematics and cryptography is very powerful. However, there are both advantages and disadvantages for it and TEE. The advantage of the TEE is the capacity of general computing and the support for computations at a large amount. This is very suitable for the enterprise with enormous computing, and rapid change in demand, or for users on customer client.

Therefore, we have also implemented a Use case, namely Web3 Analytics, a decentralized data analysis platform for long-tail users and developers. You can embed the data collection SDK under a privacy and security environment into your website in one minute, and you can also enjoy the same statistical services as YouMeng and Google. This product is difficult to implement, adopting the technology of homomorphic encryption. 

To try the demo: http://w3a.phala.network/



## What parts of information security can blockchain influence? What are the basic solutions and what are the ones that tend to be customized by business needs (e.g. DID, password management, transaction privacy, confidential smart contracts, etc.)?

Thanks a lot. If Arpa and Platon are startups, then Phala will be a start-start-start-startup. I will simply share my opinions here~

Let's put privacy computing aside, blockchain alone has contributed a lot to traditional information security. For example, the blockchain consensus system basically solves the Byzantine general problem in the traditional information security problem, which is all understood here. Let me focus on the MPC problem.

In 1982, Academician Qizhi Yao put forward an idea called  "millionaire". Two millionaires meet on the street. Each wants to know  who is richer without revealing the exact amount of their wealth. How do you know who has more money without a third party?

In the field of cryptography, the problem can be described as "a  collaborative computing problem between a group of distrustful  participants that protects privacy without a trusted third party." He  also released a theoretical framework called "Secure Multi-party  Computation" (MPC).

At present, there are two mainstream methods to solve this kind of  problem: one is to use pure cryptography, which sounds the most ideal  one, but in fact, the current computing power is not up to the cost of  this method; The other approach is to use a hardware design that  implements a Trusted Third party (TTP), which can receive private data  input from multiple parties, execute the established logic honestly, and report back the results. This hardware solution is already owned by  thousands of devices, and this is the CPU TEE (Trusted Execution  Environment).

The MPC, in a broad sense, will have a great breakthrough in the application of Internet infrastructure:

### Implement data trusted interaction

It is hoped that different institutions can provide a set of unified  standards for information index, query, exchange and data tracking built in the collaborative computing network, so as to implement the trusted  connectivity of data among institutions, solve the problems of data  security and privacy, and greatly reduce the friction and transaction  cost of data information transaction

### Implement data security query

The data security query is an important application field of secure  multi-party computing. The use of secure multi-party computing  technology can ensure that the data querying party can only get the  query results, leaving the other record information of the database  unknown. At the same time, the party that owns the database does not  know the user's specific query request.

### Implement joint data analysis

With multiple data technology development, production and the  collection of data and information in social activities have increased  dramatically. Sensitive information data collection, interagency  cooperation as well as the operation of multinational companies  challenges traditional data analysis algorithm. Existing data analysis  algorithms could lead to privacy leakage. Under this situation, privacy, and security problems in data analysis gain a lot of attention.

Confidential smart contracts are infrastructure, not custom applications. In fact, it is more about finding the most suitable scene for landing in these three directions, such as finance, data banking, medical treatment, artificial intelligence and so on.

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

How to use Sogou input method and protect privacy? The experience improvement of the input method comes from two kinds of data: a large amount of fresh corpus and users' personal habits. In this situation, users and users, and users and Sogou are unwilling to share data with each other, and they want to use the data of all parties to improve the algorithm model. So this is a secure multi-party computation problem that can be solved by TEE and MPC.

The interesting thing about this problem, however, is that a slight concession to confidentiality can make the solution much cheaper in a clever way. The algorithm model is trained, but the process of updating the model does not necessarily require the original data. In other words, it's possible to make a series of transformations of users' data so that it no longer contains privacy, but it's still able to update the model. This algorithm is called federated learning, which is a privacy protection scheme for deep learning. Under this algorithm, model and update data can be fully exposed. Among them, the transformation step of updating data can adopt a mathematical method or TEE, MPC.

"Light mode" is amazing, with the most direct way to solve the most urgent problems, in order to attract users. I think incremental development is a universal law, not just for privacy protection, but for the entire Internet industry. Blockchain practitioners must be aware of the reality that we are still in the early stages of blockchain and Web3.0, or maybe we even didn't get there. Users who are used to the Web2.0 experience will not adapt to Web3.0 overnight. It's the same with privacy protection. We have the most advanced technology, but in order to make the most of it, we have to go back to the product. Maskbook is a good entry point to guide Web2.0 users into the Web3.0 ecosystem from the user side. Personally, I suggest starting from the company side and gradually opening up the market for privacy protection. Once users are generally on board, more radical and thorough solutions can begin to show their capabilities.

## Why do you choose blockchain for the privacy solution?

The main function of zero-knowledge proof is privacy transactions, and Phala Network combines the advantages of TEE and blockchain to realize a universal smart contract that can keep data confidential, and breaks the restriction that all data in smart contracts must be disclosed.

Specifically, TEE is the execution unit of the confidential contract in the CPU. The confidential contract runs in a special black box in the CPU-the security zone (Enclave). The execution of the contract is completely isolated from the operating system and even external hardware to ensure that the data is not visible to the outside world. Transaction privacy is guaranteed.

The management of the key is also a very interesting issue. The key is equivalent to the ownership of all assets on the blockchain. Therefore, on the current blockchain, the key must be properly kept by the user, otherwise the assets may be lost. Smart contracts can be used to set permissions flexibly, but due to the public nature, they cannot keep keys for users.

But with a secret smart contract, it is different. Users can save the key in the contract, and use the contract to flexibly verify the user's identity before releasing the key without worrying about the key being lost. Another benefit of being able to manage keys in the contract is that cross-chain asset management will become very simple. For example, I can save the Bitcoin private key in the contract, allowing Bitcoin to be sent and received as a contract, and another way to achieve Bitcoin’s Cross-chain smart contract.

Obviously, the privacy capabilities that the blockchain lacks can be easily implemented on TEE. But without the help of blockchain, TEE can hardly solve some inherent defects.

As mentioned earlier, Phala's detrusting is guaranteed by trusted hardware, however, hardware alone cannot solve two problems: availability and state consistency. Separate hardware can't provide the service after shutting it down. Malicious service providers can terminate the service at any time, which is not to meet the availability. Second, multiple trusted computing nodes often have interactive requirements, but the basis of parallel computing tells us that the unclear order of code execution often leads to Race Condition, which is double-spending on cryptocurrencies, which does not meet the state consistency Sex.

Therefore, Phala finally adopted TEE-blockchain hybrid architecture. We encrypt the state data on the chain and anyone can download it without permission. Using a consensus algorithm, each node can get a consistent state.

The most typical TEE-blockchain hybrid architecture is Okis Labs' Ekiden. But in our early research, we discovered that Ekiden lacked the foundation of composability-interoperability.

Composability is indispensable in actual blockchain applications and is the basis for achieving large-scale network effects. 80% of the top 10 contracts in Ethereum use the combination and interaction between contracts. Similarly, the data transaction protocol on Phala needs to be combined with on-chain applications and services, including decentralized storage, DeFi, and other infrastructure.

In order to achieve composability, Phala Network introduced a unique layering and event tracing mechanism. In simple terms, Phala separates the two types of reading and write operations of the contract, and the read operations are sorted on the chain, thereby eliminating Race Condition and achieving Shared security between TEE. Allow interoperability between contracts and even with external blockchains.

## What do you think about how people will use privacy with your project after 5 years?

I think that in the near future (in the future), people will use Phala to protect their privacy through two methods:

The first means is that Internet services provide proper data boxes to protect users' data. For example, the current app can access and use the Web3 data box (W3A) to replace the existing data upload and analysis services, and users can manage their own data requests.

So how do you make changes? We want to start reporting from the buried point and step by step from the root cause to make the world a little better. We hope to provide an analysis tool with low access cost and similar experience as Google Analytics, which can help developers and enterprises analyze product data under the premise of protecting user privacy, and even anyone under the premise of confidentiality. You can use the long tail data for analysis after user authorization. This product is Web3 Analytics (hereinafter referred to as W3A)

We designed this product from the perspective of data rights, and finally formed a separation of three powers:

- Data ownership: Physically guarantee that data ownership only belongs to the user, the key here is privacy protection
- Data computing power: computing power is enforced by the authorization system through the blockchain guarantee, so it belongs to the confidential smart contract (the purpose of the Phala network is to run the confidential smart contract)
- Data usage rights: circulated by the authority system, users authorize developers and third parties can use the authorized parts

Before countless blockchain projects brag about being able to "break the data silos", I have heard it. As everyone sees, how do we achieve it?

- First, W3A provides Web and mobile SDKs: a website owner can access the W3A SDK, and implement end-to-end encryption to report buried sites. It can be guaranteed here that the private key is owned by the user and the TEE miner equipment, and neither the developer nor us can decrypt the data.
- Second, decentralized user data management: users can sign the private key and enter the W3A console to manage data and their access rights. He can delete and download all his data
- Third, for third parties who want to use data: he can submit it as a confidential smart contract of the Phala network through a templated W3A contract or custom SQL. These calculation contracts will query whether the user has completed the authorization with the private key signature. If the authorization is completed, this analysis program will complete the data analysis in TEE and display the resulting data to the developer. In this step, no one can see the data but can see that the entire process and data are credible

APP owners only need to embed a few lines of code in the existing application. Our confidentiality contract will complete all the remaining work. It is as simple as integrating Google Analytics. We will provide a personal data management app for users. And data analysis background for developers.

The second is to develop DAPP without a server directly on the blockchain. This part is the ability of Phala as a parachain. Third-party development does not necessarily need to be based on Phala, but can develop dapps or defi on combination blockchains and use the privacy computing power they need.

For example, a developer needs to develop a dapp, and needs to use Ethereum-like smart contracts, confidential smart contracts, and decentralized storage after encryption of private data. It can be developed on any blockchain and easily invoke the Phala protocol. To complete the off-chain black box mission.

## I feel that there seems to be a new paradigm on the Internet, that is, the data is getting isolated. You may feel it directly from the less and less valuable information from Google research. Whether Facebook or Taobao or WeChat, everyone makes their data tightly closed up. What I want to ask is, is sharing the trend of data? Why is sharing getting harder? Has the way of sharing changed?

That's right, the development of big data is actually the development of data isolation, a 10-year cycle phenomenon. Ten years ago we were excited about the application situation and the increased value of the Internet, but it took ten years for the problem to emerge: there is no such thing as a free lunch.

To put blockchain aside, we just talk about technology trends, such as Serverless, edge computing, federated learning, etc., behind them is data sharing. In a more macroscopic and more generalized language, it is the spiral rise between new technology - local efficiency improvement - security & ethical legitimacy. In fact, the underlying logic of this wave of technology trend is more security and human rights thoughts, with lower local efficiency but a better global basis. Behind this wave, perhaps, is the rise of the new situation based on new digital infrastructure, but I won't go into the details of the science fiction.

Forgive me for being metaphysical.

But the data trends in this cycle are shared because the bottleneck of the old paradigm has already been reached and cannot support the next wave of technological revolution. So what we're doing is more about helping lay the groundwork for the next generation.

## How do you think of the balance between privacy and efficiency? Some people say that if data is handled by users, it can not produce the greatest commercial value, what do you think? In addition, as to the privacy capability of privacy computing, how much is the cost of the performance?

First of all, it is a kind of sophistry to say data cannot produce the greatest commercial value if in users' hands. To recognize that, it only needs to distinguish the ownership and the right of using the data.

Data ownership should belong to the user himself, that is, the data generation party, and the use of data should be the user entrusted by the property party to generate value.

This philosophy is more elaborated in Marx's thought, with more derivative points, such as relations of production, factors of production and so on. What needs to be clear is: technically, the right of property and use can accomplish separate, without influencing the usage and that's the deal! If someone holds that opinion, he is either stupid or bad. If this person is from an Internet company, then he is certainly a very bad guy.

The cost of privacy computing, of course, exists. But you can think of it as a slider with privacy Max and performance sacrifice Min on the left, and privacy Min and performance sacrifice Max on the right. Phala's TEE scheme is equivalent to the middle position, while the main cryptography means such as zero-knowledge proof and FHE are in the left position, each of which has different applications.

## In your opinion, what is the biggest obstacle to privacy protection?

Privacy protection is a progressive development process. Starting at the legislative and compliance level, if we have more advanced technology  tools, they will lead to less frictionless, more efficient, and more  thorough solutions towards privacy protection. So I think this question can be discussed from both technical and non-technical perspectives.

From the technical point of view, the early privacy protection technology focuses on zero-knowledge proof, mainly used to protect the privacy of transfer, and has great limitations in function and performance. New technologies based on the MPC and TEE are emerging to enable more complex and generic smart contracts, which we will cover in more detail later.

However, technology alone is not enough, we need to find the most reasonable landing situation, so that users can benefit from it.

In the era of big data, we have seen the explosive growth of data, but  the preservation of data is purely dependent on the credit of large  companies. The reason behind this is that the data is so easily copied  that users themselves cannot keep it safe. This problem is exactly what Phala's confidential smart contract is best at solving. So for now we think that the best direction would be in the situations that involve sensitive data exchange and computing,



## Cryptocurrency + Privacy = Troubles?

Privacy protection is a gradual development process. Starting from the legislative and compliance level, if we have more advanced technical means, these technical means will lead to less friction, more efficient and more thorough privacy protection solution.

I think there are four directions of "freedom" that need to be solved:

- Financial privacy rights
- Data privacy rights
- Expression privacy rights
- The right not to be monitored in the physical world

Orchid can solve the fourth, Dimension goals are 3 and 4, Phala goals are 1, 2. We focus on data privacy rights.

In the era of big data, we have seen explosive growth of data, but the preservation of data is purely dependent on the credit of large companies. The reason behind it is that the data is too easy to be copied, and users cannot keep it properly.

we can see the following phenomena:

- As you register more and more accounts, we find that our ID number, phone number, QQ number frequently appear in harassment calls and telecommunications fraud
- With the growth of artificial intelligence capabilities, we found that our face pictures have been incorporated into the database of many companies to do machine learning, but these data can also be used as "broilers" to unlock and verify identity
- Not belong to the above criminal behavior, all Internet companies are using: use your data to study your portrait and behavior habits, let them know how to make money better!

This is a case from the perspective of personal privacy, and there is still a big business scenario where the confidentiality of companies and enterprises is not protected because of the transfer of business data. I will not share too much here.

Some people will say: There is only a reward in return, I do not turn in the data, how can he give me better service?

If there is no such technology in the world, then this is an ethical problem; if there is such a technology in the world, then this is not a problem, but a demand: such a demand happens to be what the Phala protocol is best at solving, which involves Sensitive data exchange and computing scenarios.

In fact, the laws of various countries have begun to improve the protection of citizens’ privacy rights on a large scale, and the guarantee of detrusting can only use blockchain technology. So I don’t think it’s trouble, but an opportunity

## Please use One sentence for the future world with privacy.

I need to quote Lincoln here

> that this world, under the crisis of centralized trust, shall have a new birth of freedom and that data use of the people, by the people, for the people, shall not perish from the earth.



## Since the topic is "trusted data interaction," what would a trusted data interaction look like? What's the difference between interacting with traditional data?

Let me start with my understanding of traditional, or Web2, data exchange.

In the era of big data, we have seen the explosive growth of data,  but the preservation of data is purely dependent on the credit of large  companies. The reason behind this is that the data is so easily copied  that users themselves cannot keep it safe.

There is a famous idea called Murphy's Law, which means that if there are two or more ways to do something, someone will definitely choose  the one that will cause a disaster. So it actually means: if something  has the possibility of going bad, no matter how small the possibility  is, it will always happen.

Therefore, we may notice the following phenomenon:

- As you register more and more accounts, we find that our ID Numbers, Phone Numbers, QQ Numbers are frequently in the harassment calls,  telecom fraud.
- As artificial intelligence grows, we find that our facial images are used in many company databases for machine learning, but the data can  also be used to unlock and authenticate by hackers.
- Not one of these crimes, but one that all Internet companies are  doing: using your data to figure out your portrait and behavior so they  know how to make more money!

This is a case from the perspective of personal privacy, and there is also a lot of business in which the confidential information of  companies and enterprises is not protected due to the flow of business data. The reason is that corporate data are now "rule by man" rather than "rule by law".

What is "rule by man"?

Your data will be reported and stored in the database of APP Company. Several groups and people will maintain this data table. When the business needs, the programmer in charge of data will be asked for permission, and he will send a data result to others.

In a large company, this process must have strict security and authority management measures. But what's the problem? The problem is, as long as it's managed by people, you can prevent it for a while, but not for years or forever. Because programmers can do evil, companies can do evil or even fail, so do the people who purchase data, and you have no control over how your data is used.

So what should a trusted data interaction look like?


![](https://hackmd.io/_uploads/SkBXyerA8.png)

### Implement data trusted interaction

It is hoped that different institutions can provide a set of unified standards for information index, query, exchange and data tracking built in the collaborative computing network, so as to implement the trusted connectivity of data among institutions, solve the problems of data security and privacy, and greatly reduce the friction and transaction cost of data information transaction

### Implement data security query

The data security query is an important application field of secure multi-party computing. The use of secure multi-party computing technology can ensure that the data querying party can only get the query results, leaving the other record information of the database unknown. At the same time, the party that owns the database does not know the user's specific query request.

### Implement joint data analysis

With multiple data technology development, production and the collection of data and information in social activities have increased dramatically. Sensitive information data collection, interagency cooperation as well as the operation of multinational companies challenges traditional data analysis algorithm. Existing data analysis algorithms could lead to privacy leakage. Under this situation, privacy, and security problems in data analysis gain a lot of attention.

## In the era of big data, product iteration and enterprise development are inseparable from data. In the face of the economic downturn and uncertainty under COVID-19, companies must grasp the value of critical operational data to succeed. So how do you make it easier and more reliable for companies to access their operational data?

First of all, I'm glad we've reached a consensus on the importance of data: data is the key to the continued success of a business.

But there is an implicit condition: that this data is the "exclusive method" of the successful business, or Gollum's "my precious" in the Lord of the Rings.

It is such a valuable thing that only establishing "ownership" can help companies compete. So we can get a few key elements:

- The collection of trusted data by the enterprise should be equal to or even lower than the original collection cost
- The data collected should be encrypted to establish ownership. Fully public data does not provide a competitive advantage
- Data should be used in a "trusted" environment

As we all know, the reason the Internet has been able to flourish and create so many smart services is that everyone's every move is reported to Internet companies through buried points. Companies can merge,  acquire, and resell their data, so giants like BAT and FLAG can make the most efficient insights and business decisions.

So how do you make changes? We want to start reporting from the buried point and step by step from the root cause to make the world a little better. We hope to provide an analysis tool with low access cost and similar experience as Google Analytics, which can help developers and enterprises analyze product data under the premise of protecting user privacy, and even anyone under the premise of confidentiality. You can use the long tail data for analysis after user authorization. This product is Web3 Analytics (here in after referred to as W3A)

We designed this product from the perspective of data rights, and finally formed a separation of three powers:

- Data ownership: Physically guarantee that data ownership only belongs to the user, the key here is a privacy protection
- Data computing power: computing power is enforced by the  authorization system through the blockchain guarantee, so it belongs to  the confidential smart contract (the purpose of the Phala network is to  run the confidential smart contract)
- Data usage rights: circulated by the authority system, users authorize developers and third parties can use the authorized parts

## In the face of the epidemic, we always want to do something. Can you talk about the role of blockchain technology in epidemic prevention and control? At the same time, we know that tracing the outbreak has brought a lot of private data disclosure, and there is a delicate balance between security and privacy. How will privacy technologies play a role in epidemic prevention and control?

Interesting question. In my opinion, in the epidemic situation, blockchain plays the role of "enhanced tracking". However, this technology is a double-edged sword. If it does not cooperate with the role of "protecting privacy", it will turn into a terrible result!

What we can see from this epidemic is that blockchain has been widely used in material tracking and charity management. @Suji himself is also the leader of the donation project to North America initiated by Gitcoin, so this is a very helpful new breakthrough for the epidemic management.

There is no doubt that blockchain can help governments track and trace where everyone has been. The biggest benefit of blockchain, of course, is that no one can lie. But (luckily) so far no government has used blockchain to track the behavior of humans themselves!

Phala previously translated an article titled "The World After Coronavirus" by Yuval Noah Harari. His concern is that the epidemic will accelerate the government's intensification of surveillance technologies, which is likely to continue in the post-epidemic era. Such a deployment process is actually quite justified. This is exactly what we need to be vigilant and worried about.

In fact, there have been some leaks of surveillance records in China.

Of course, I'm not saying because of privacy concerns, we shouldn't collect everyone's data to help prevent the epidemic. According to some measures taken by Apple and Google, we believe that it is possible to track the epidemic records reasonably without revealing people's secrets.

For example, Through Phala's Web3 Analytics, users can personally manage their own travel data. The user's data is encrypted, and the decryption ability is only available with a user signature. The decryption process is performed in Phala's TEE miner machine, and no module can spy on the execution of TEE.

The epidemic prevention station only needs to request user authorization, and the requested content may be:

- Have you visited XX Supermarket in Chaoyang District, Beijing recently?

When authorized, Phala replied: No.

It would be much better to use this process to manage epidemic data.



## There are endless cases of data leakage, from Facebook before, to ZOOM,  Xiaoguo Culture, and China Citic Bank recently. From the perspective of the reasons for the leakage, it can be seen that there are technical reasons and human reasons. Then, how can privacy computing solve these problems in the future? What will the future business model of private computing look like?

There used to be a saying called, there's a society where there are people. My understanding of privacy leaks is that where there are people, there are insiders.

Many of my friends know from my previous experience that data breaches are actually an old industry that can never be completely eliminated. As long as there is a demand, someone will find a way to get hold of it. The main ways of data leakage at present are:

- The hackers always maximize the value of the personal data
- The demand side subscribes and then intermediaries go to find an insider from the data owner, and this pattern is increasing

And you might say, gee, my data isn't worth it, and you can do nothing with it. Not really: when the data list is exposed, it appears to have low value in the product, not zero value. For example, even if I only know the relationship between your mobile phone number and your pet APP account, I can analyze a lot of expansion values. So terrible, and how do we solve it?

- A path that reduces human participation, transforming from a human node to a de-trusting node
- Raise the cost of doing evil as much as possible

In fact, all of the issues presented here are based on similar ideas, which are generalized multi-party security computing to solve the problem of data exchange and the de-trust of data computing. I won't go into more details. Personally, I believe this is the future!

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
- In the third generation of technology, we hope to expand the concept of 'privacy protection' to 'confidential protection'. Privacy not only refers to the user's transaction privacy but also protects any confidential data in the smart contract from being leaked. With the current smart contract technology, all data must be fully disclosed, and we hope that the 'Confidential Smart Contract' can be the same as Ethereum's Turing complete smart contract, which can perform general computations without exposing confidential data.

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

## What is the difference between Eth smart contracts and Phala contracts?

Simply put, Phala is an Ethereum where contract data can be confidential. Many things that could not be done in Ethereum become possible in Phala.

## How do developers integrate Ethereum Smart contract to Phala contract?

We will support the WASM smart contract, and any language that supports WASM can be used to develop Phala contract. Specifically, for an existing Solidity code,  you could  migrate it with a compiler from Solidity to WASM.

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

## What is the difference between TEE and other trusted computing solutions, such as MPC?

SMPC（Secure Multi-party Computation） adopts a division + obfuscation strategy. We divide the privacy input to be processed into multiple parts and input them to multiple nodes so that no single part will cause privacy leakage. At the same time, the existing execution logic is compiled into a "circuit", which is distributed among multiple nodes for execution to ensure the privacy of the computation.  The idea of circuit construction is also involved in ZK-Snarks. Since the computation of transaction validation is relatively fixed, there is no need to construct a new one every time, which reduces the cost.

The main challenge of secure multi-party computation is its high cost: the complexity of communication between nodes, the cost of constructing circuits, and the additional burden required to guard against malicious actors.

## Can you describe the process of remote verification?

Remote verification is a function of TEE. The hardware generates a verification request inside TEE that contains a hardware signature. Intel checks the signature and issues a certificate of competency. Simply put, this is like a zero-knowledge proof, which anyone can verify,  but more powerful and flexible.

## So far, all three guests have used zero-knowledge proof in their projects. How about the combination of the three technologies? What scheme can be promoted from that in your imagination? 

From a practical point of view, both zero-knowledge proof of pure cryptography and MPC can achieve high security and theoretical completeness, so they are suitable for some of the most critical situations. However, all technologies have certain applications, at a certain price.

The cost of cryptography is high. For example, as Dr. Xie Xiang mentioned just now, MPC can support machine learning model training in two or three parties. For some more general computing problems, the cost can be a million times higher than the original (refer to the Ekiden paper).

TEE achieves universal multi-party computing power at a low cost, about 1.5-2 times the cost of native computing. Therefore, it can be regarded as a supplement to the scheme of cryptography without the pursuit of absolute theoretical completeness, which can implement 99% of the practical applications in our daily life.

One of our current directions is the collection and management of private data, in which identity and key confidentiality are completed through ZPK and MPC, while ordinary websites and mobile applications we are using can generate massive amounts of data every day. With such a large amount of data, the cost of the MPC is not realistic, so TEE carries out 99% of the functionality in our system and is the most suitable and efficient solution to execute.

## It seems that the platform to be verified must first provide a certificate. Does the entire certificate have to be an AIK certificate issued by the CA?

That's not the case with SGX. SGX is:

- The hardware proposes a quote that contains hardware information, the program loaded in enclave and all the firmware information. The quote is signed by the hardware, and the CA is not involved in this part.
- The quote is sent to the IAS server, and Intel turns back to check if the quote matches the signature because Intel has a public key database of trusted hardware.
- After Intel passes the audit, a certificate will be issued, which is RA Report. This certificate is X509 issued by IAS, and Intel is CA. The certificate contains the commit for Enclave, so a third party can validate the program executed in Enclave.

Specifically, the value MREnclave depends on the fingerprint of the program loaded into the Enclave, which is generated by the SGX compiler and the compiled code is signed by the SGX API

## What does Phala's solution supplement TEE and blockchain privacy? What's the difference between Phala and the well-known project Oasis Labs? How is Phala's distinctive feature, composability achieved?

The privacy capabilities that blockchain apparently lacks can be easily implemented on TEE. But TEE, without the help of blockchain, would leave some of its inherent flaws unsolved.

As mentioned earlier, Phala's de-trust is guaranteed by trusted hardware, but hardware alone does not solve two problems: availability and state consistency. If the hardware is unplugged, the service cannot be provided, and the malicious service provider can terminate the service at any time, which is not satisfied with the availability. Second, there is often a need for interaction between multiple trusted computing nodes. However, the basis of parallel computing tells us that the unclear sequence of code execution often leads to Race Condition, which is double-spending in cryptocurrency, which does not satisfy the state consistency.

As a result, Phala eventually adopted a TEE-blockchain mixed architecture. We encrypt the state data and store it on-chain, anyone can download it without permission. And with consensus algorithms, each node gets a consistent state.

The most typical TEE-blockchain mixed architecture is Ekiden from Oasis Labs. But in our early research, we found that Ekiden lacked the foundation for composability -- interoperability.

Composability is essential in the actual blockchain application and is the basis of implementing the scale network effect. Eighty percent of Ethereum's top 10 contracts adopt combination and interaction between contracts. Similarly, data trade protocols of Phala need to be combined with on-chain infrastructure of applications and services, including decentralized storage, DeFi, and so on.

In order to achieve composability, Phala Network introduced a unique mechanism of layered design and event sourcing. To put it simply, Phala separated the two operations (reading and writing) of the contract. And the read operations are sorted on-chain, thus eliminating Race Condition and realizing the shared security between TEE, which allows interoperability between contracts and even chains.

# DID

## Why do we need private identity authentication technology?

You might think of Bitcoin and Eth as inherently private, but the key to its privacy foundation is anonymity. When transferring money on Bitcoin or Ethereum, it uses a private key and the address generated by the private key, without the user's contact phone number, real name, email address, and other personal information. What you see is a string of passwords. But if you go to an exchange and login, it requires a personal phone number and your ID card to register, then your address is tied to your identity, which connects the public key to your personal identity.

From the security perspective of the traditional Internet, no matter which computer you use, the IP address is captured, including your account number, address, and so on. Social work analytics can also track you based on your forum behavior, personal friendships, and transactions.

As a result, we can see that the public key of the blockchain now solves only a handful of problems in the encryption world. While 99.999% of the businesses off-chain still have problems of privacy leakage and improper centralized management, which is also the advantage of DID:

DID product has at least three participants:

- The user, that is, the user of DID, creates and manages his/her DID through app or application, and stores identity-related data locally
- An authenticator (or protocol), which issues a digital certificate to the user to prove your identities, such as government agencies, schools, and other authoritative institutions
- Callers are enterprises, developers, etc. They provide users with application services based on DID, and the application verifies the user's DID and the digital certificate. For example, the Wechat mini APP would invocate Auth on Wechat.

It mainly addresses two types of issues: privacy and trust.

- Create a trust mechanism with complete privacy measures. Users can expose sensitive information as little as possible and provide identification to a third party when they have 100% control of their own data., instead of having phone numbers in every 100 apps on their phones
- Perfect authorization mechanism. When a user needs to obtain a right or authentication, authorization can be obtained through authentication, and the party with permission cannot gain the information outside the scope of the user's authorization. This is the core part of DID that is called a verifiable declaration: after the initiator verifies that the user's specific attributes (such as gender, age, and so on) are correct, the initiator initiates a verifiable declaration of the user's identity. Any trusted party (verifier) who needs to authenticate the user will receive the verifiable claim and verify its authenticity. The premise for the effective operation of the identity management system is that the trusted party must establish a trusted relationship with the declaration initiator.
- Based on the two points above, it is easier to form a strong ecology. At present, the commonly used centralized identity mechanism is no more than WeChat, Alipay, and other systems, with some third-party auth. But since DID can prove itself innocent, it is easier to remove the crisis of trust, thus increasing market acceptance. We believe that the most promising identity services of the future will be based on DID. For example, we all apply for health insurance, but it is not only dangerous but also troublesome to do it again in every city.

You may refer to a picture and a nice article as well: <br>
https://www.chaindd.com/3253805.html
![](https://hackmd.io/_uploads/r1clBqr1w.png)

## What is the current obstacle of DID? What are the solutions?

The first problem is the unclear definition. The concept of DID I just mentioned is different from DID of Web3 to some extent. The real DID can be found in the W3C definition: a globally unique identifier, which is registered through the Distributed Ledger Technology (DLT) or some other forms of decentralized network without the need for a centralized registry. DID requires that all parts of the identity system architecture must be decentralized, including data storage, verification, and trading on the blockchain or distributed ledger. From the protocol at the bottom to the application at the top, all links are decentralized.

However, for the domestic environment, the regulatory requirements are highly penetrating, and DID is too decentralized, which may not be accepted. For example, as to Health Insurance, if DID is used and users refuse to report data and services, what will the supervision do? Therefore, the future of DID service in China may be a state of high centralization + two-layer alliance. That is, government agencies issue certificates with super-private keys, and the supervised enterprises and alliances execute decentralized storage and encryption report.

Second, there are still some shortcomings in infrastructure. DID is layered: network protocol, ledger, DID protocol, app, and several layers. Currently, there are problems with private key loss, scalability, performance, and even experience. For example, if the private key is lost, the user's identity is unrecoverable at present.

The third is that DID will quickly make the data isolated, but the problem after that has not been solved, which leads to a question: which enterprises and applications will use DID? In fact, the data scattered among each user is very difficult to run effectively. There are so many projects that claim to break the data isolation, but no one can solve this problem. W3A based on Phala protocol is certainly working for this, but we need to do it quickly in great efforts.

## Is there any possibility that DID might be lost? How to recover it? What can Phala do about this?

In order to prevent the risk of disclosure of associated information, private data will not be stored on chain or distributed ledger, even in the form of encryption. Only anonymous identifiers (DID), anonymous public keys, and proxy addresses will be stored on-chain so that all private data can be exchanged outside the ledger. In addition, the encryption of private data stored on chain is easy to be attacked and can easily lead to the leakage of private keys, so important data should be converted off-chain.

The current centralized authentication uses TEE biometric (fingerprint) technology, which signs the identity through TEE. When you use Alipay, for example, you're actually invocating the TEE of a smart device to do a black-box operation on biometrics like fingerprints, which is safer. But when you change your cell phone, you need to retype it.

This problem works in a centralized service because there are other ids, such as cell phone numbers, that can be associated. But the unique identifier for DID is the private key. How to solve it?

- Some services use layered keys. That is, the user stores the private key offline, and the application layer invocates the hardware wallet or biometric feature
- Some services use the emergency contact mechanism. After off-chain authentication, a set of emergency contacts that reached the threshold can assist in the rapid replacement or the management of the lost private key (with delay). This kind of service is more common in a smart contract wallet, such as MyKey in China

The problem of lost or recovering private keys for DID is much like the problem of Phala connecting TEE to a distributed network: encrypted multi-nodes backups guarantee that data in the black box can be recovered under certain conditions. Phala protocol has two advantages in the DID direction:

- Using TEE, the throughput of threshold signatures is greatly increased on chain. For example,  every day there are hundreds of millions of WeChat identity invocations, which is very hard to supported on chain, not to mention the computation of identity recovery with complex contracts. But with trusted hardware, this threshold can be raised
- Provides a more trusted information storage environment than before. The data associated with DID, and even the key itself, can be encrypted via Phala and placed in a secure storage zone, equivalent to an extra layer of security outside a safe. "End-to-end encryption" can even be achieved through the biometric characteristics of TEE on a smart device and TEE in a trusted device on Phala, with the handshake authentication in an encrypted channel.
- The third is the cross-chain interaction. We know that most users now have assets with multiple chains, and if DID needs to authenticate and sign for multiple chains, some kind of cross-chain protocol is needed. Since Phala is based on the Substrate, it can provide the signature underlying service of multi-chain asset transfer storage for the third-party smart contract wallet
-The fourth is the next problem after DID: isolated data. With tens of thousands of power of data for joint computation, it is difficult to implement any MPC protocol, while TEE is relatively easy to do this because of its special features. So it can be said that the W3A data box based on Phala is a natural match for DID!

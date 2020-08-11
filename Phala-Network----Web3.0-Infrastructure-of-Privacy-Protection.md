Phala is a Substrate-based confidential smart contract blockchain on which you can develop confidential-preserving and privacy-first blockchain apps. Member of Substrate Builders Program starting lineup. Recipient of Web3 Foundation Grant. Phala will be a parachain of Polkadot, freeing the privacy computing power of countless CPUs to provide a confidentiality-preserving function for all blockchains.

Phala dedicates itself to release computing powers in TEEs to serve other blockchains of Polkadot and other ecosystem products such as DeFi. We hope the value of privacy protection could be extended to “confidentiality protection”, using our tech to protect all data from leak and breach.

[Tech Whitepaper](https://files.phala.network/phala-paper.pdf)

---

- [Background](#Background)
- [What is Phala?](#Solutions)
  - [Technology Inovation: TEE+Blockchain](#Technology)
  - [Product Inovation: W3A](#Product)
- [Why is Phala？](#Competitor)
  - [Different kinds of Confidential computing technologies](#Different-kinds-of-Confidential-computing-technologies)
  - [Technical solution comparison](#TEE-Blockchain-Solution)
- [Why Now](#Why-Now?)
  - [High Demand](#It’s-time-to-run-this-on-blockchain)
  - [Data privacy technology is ready](#Data-privacy-technology-is-ready)
- [Business Model](#Business-Model)
  - [Market Size](#Market-Size)
  - [Revenue: from data exchange service resources](#Revenue-from-data-exchange-service-resources)
  - [Start-up strategy: initial allocation of PHA](#Start-up-strategy-initial-allocation-of-PHA)
- [Who we are](#Team)
- [Milstone](#Milestone)
- [Source](#Source)



---

## Background
Data is the cornerstone of all business activities today. From the Internet, finance to industry and agriculture, the improvement of business efficiency, technological progress, and the improvement of product experience all come from the alchemy of data. However, the use of data by centralized institutions will inevitably bring about abuse problems: Facebook privacy leaks and financial institutions using data to make improper transactions have also made privacy protection the most important ethical issue in the technology industry.

Supporters of Web3.0 began to use blockchain and smart contracts to solve the evil problems of contracts and computations, but also because of the open and transparent nature of smart contracts, commercial secrets, personal privacy, and game strategies could not be safely entered into the blockchain. This also poses a problem for users: they must make trade between 'trustlessness' and 'secret retention'. Until 2020, we believe that this has hindered the development of blockchain penetration rate: the large-scale penetration of blockchain has not yet occurred, and it is difficult for web3.0 products to surpass web2.0  products in terms of product experience and efficiency.

Blockchain smart contracts cannot be operated under the premise of protecting privacy. This problem is exactly the same as the 'Millionaire' vision proposed by Academician Yao Qizhi in 1982. There are currently two mainstream methods to solve such problems:

- Use pure cryptographic methods, such as zero-knowledge proof and  homomorphic encryption, but the actual current computing power is still very restricted;
- Use hardware design to implement a hardware trusted third party, and honestly execute the established logic by receiving encrypted data input from multiple parties, and output correct results

Phala Network uses the TEE (Trusted Execution  Environment) of the CPU to implement the privacy technology of blockchain smart contracts that support general computing, thereby solving the problem that the blockchain cannot support highly sensitive data computing.

## Solutions

### Technology

Phala Network implements **Confidential Smart Contract** with a **TEE-Blockchain Hybrid Architecture**.

Confidential smart contracts run in a special enclave inside the CPU. Contract execution is completely isolated from the outside world, which guarantees confidentiality. At the same time, by combining blockchain, it solves the problems of functionality, security, and ease of use of TEE. It makes TEE truly usable. More specifically:

- Introduce Layered Design and Event Sourcing. Allow contracts to interoperate with other contracts and even external blockchains
- The layered design guarantees security. The miner’s downtime will not affect the network
- Anyone with an Intel CPU can become a miner. The blockchain is responsible for verifying each execution of the miner. Users can safely use  confidentiality contracts without any special hardware

![img](https://i.imgur.com/H9nNInM.png)

Moreover, Phala Network is based on Substrate. It provides cross-chain confidential contract support. Eventually, all the blockchains can share  Phala infrastructure, which dilutes computing power costs.

#### NPoS Consensus Algorithm

NPoS is a consensus algorithm designed by Polkadot based on PoS algorithm. Validators run nodes to participate in the production and confirmation validation of blocks. Nominators can stake their own tokens for votes to obtain nomination rights to nominate validators they trust to get rewards.

We expect 40% of tokens to be staked in the NPoS consensus system, and 60% to be used for re‐source expenditure and market circulation. Phala expects an annual inflation rate of 5% and the average annualized return on staking to be 12.5% at a 40% staking rate. Through the NPoS inflation adjustment mechanism, Phala's token model guides the market. For more, please refer to the [Economic Whitepaper](https://files.phala.network/phala-token-economics-en.pdf).

#### Governance: Anonymous Liquid Democracy

Phala, absorbing  and  adopting advantages  of  Polkadot,  proposes  our  own innovations:

- Anonymous voting: using confidential contracts to complete voting to guarantee democratic anonymity;
- Liquid Democratic Voting Mechanism and relevant algorithm: to fully increase the voting participation rate;
- Introduced DAO instead of Committee: to increase openness and align the interests of decision-makers and the community by staking;
- All the on-chain changes are decided by governance, instead of a few parameters;
- Introduce the concept of staking time for voting weight.

### Product

With the power of Phala Network confidential contract, we found it possible to create a purely decentralized Google Analytics alternative – Web3 Analytics – to provide web performance measurement, customized statistics, and data visualization dashboard, in a decentralized way.

Web3 Analytics is a decentralized Google Analytics alternative aiming to give users the full control of their data. It provides web performance measurement, customized statistics, and data visualization dashboard.  With the power of TEE, users’ personal data are kept secret and can only be used in an approved way. As a result, users literally get the 100% control of their data.

![img](https://i.imgur.com/ngmT4sx.jpg)



#### The Problem W3A Solves

We are going to build a decentralized off-chain data management and statistics tool to solve the following problems:

- Web3 developers have no choice but to trust big internet companies and use online statistics tools like Google Analytics. (More than 70% of the  websites are using Google Analytics)
- However, in such centralized solutions, the big companies control all the users data. Users have no way to download or delete their data, neither decide how the data is used by others.
- Finally, users and developers cannot profit from the additional value created by their data.



#### How to Protect Personal Data?

![img](https://camo.githubusercontent.com/dd856a75479469e0ad3b436f31aa90526ca6e60c/68747470733a2f2f692e696d6775722e636f6d2f6a3645376d6e492e706e67)

- In the Web3 Analytics SDK, the user data is end-to-end encrypted. The encrypted data is stored in a decentralized storage network.
- Only the user and the confidential smart contract has access to the encryption key. Therefore users can manage the data, the access permission of the data, and can also delete the data on their own. The confidential contract only analyzes the data in ways authorized by the user in a TEE enclave.
- Authorized confidential contracts can analyze the encrypted user data and output the analysis results. The results are displayed on the W3A data visualization dashboard.
- All the analysis requests are logged on the blockchain. When the analysis is a part of the data trading, the value of the deal is recorded transparently on the blockchain, and the profit of the deal can be distributed to the data owners in a transparent way. 

#### what is the business model for Web3 Analytics?

Data is hard to trade because it’s too easy to copy. Aiming at the trust issues of data exchange between Internet companies, we have designed a  universal data exchange market.

With confidential smart contracts, merchants can sell data utilization rights while retaining ownership. Participants do not have to expose the original data, but also can complete the joint computation and analysis of the data, which protects the interests of all parties to the transaction.

- Demo is ready
- Security Federation Computing Service for Enterprise Alliance
- Public Web3 Data Marketplace

#### The functions

The functional modules of Web3 Analytics include:

- Provide W3A-SDK on the web and mobile apps: implement end-to-end encrypted reporting
- Decentralized user data management: users can manage data and access permissions through the console
- Developer data dashboard: complete data analysis through templated W3A contracts and show them to developers
- Data Plaza: Marketized data trading, providing data joint analysis functions, and generating value


## Why-Now?

### It’s-time-to-run-this-on-blockchain

- In the Web 2.0 world, the market does not have a high demand to be  “trustless”. Data protection technology is mainly used in the DRM field.
- Bitcoin was born in 2009. Since then, the world has gradually lost trust in large Internet companies like Facebook. The concept of Web 3.0 has been  proposed, blockchain has been used to solve trust issues, and the market has gradually developed
- The existing blockchains cannot achieve data confidentiality, which greatly limits the application scenarios.

### Data-privacy-technology-is-ready

- Zero-knowledge proof, homomorphic encryption / multi-party computing has a long history, but not practical
- Intel SGX TEE was launched in 2016. After 3 years of development, it has gradually become popular. The hardware and ecosystem are maturing

TEE still has limited security and application scenarios when using it alone, but the blockchain and TEE are perfectly matched with each other.



## Market-Size

According to a survey report by [statista.com](https://www.statista.com/statistics/254266/global-big-data-market-forecast/), it is estimated that by 2027, the global big data market will grow to 103 billion US dollars,  more than twice of the expected market size in 2018. The data transaction market based on the application layer will share 45% of the entire data business value, which is 46.4 billion US  dollars.

As a comparison, we found that the financing scale of blockchain-based data privacy schemes is huge:

- In 2019, Google acquired Looker, a smart software and data analysis company, at a purchase price of US$2.6 billion. This is also the largest acquisition by Google’s parent company Alphabet following its US$3.2  billion acquisition of smart home furnishing company Nest in 2014.
- Oasis Labs, the MPC blockchain project based on TEE, raised US$45 million in July 2019, and the value is expected to be around US$500 million. Binance Incubator, a16z crypto, Foundation Capital, Metastable, Pantera and  Polychain were invested by well-known institutions
- Platon, the MPC blockchain scheme from China, raised US$40 million in early 2020, and its valuation is expected to be around US$400 million
- The token of Enigma, a blockchain project that provides MPC solutions for Ethereum, has a value of around US$17 million in the market in 2020



## Competitor

Phala's main competitors include blockchain protocols that use zero-knowledge proof, MPC and TEE.

### Different-kinds-of-Confidential-computing-technologies

| Technology                                     | Overview                                                     | Features                                                     | Project                 |
| ---------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------------- |
| Zero-Knowledge Proof                           | Algorithms for provers to prove to any third party that they do own specific data without revealing the private data | Can only be used in specific scenarios such as transferring privacy. Cannot be used for general purpose contracts | Zcash, Aztec            |
| Homomorphic Encryption / Multi-party computing | Compute a targeted function securely and obtain verifiable results without leaking participates' inputs and without a trusted third party | Extremely inefficient in general computing (1M times performance penalty). It can achieve 1-10 times performance penalty in some carefully designed scenarios. | ARPA                    |
| Trusted Computing                              | Combining hardware, it constructs an independent enclave inside the  CPU. It can achieve secure general-purpose computing without revealing inputs, outputs, or intermediate information. | Security and efficiency are balanced. High-performance multi-party computing can be achieved by common hardware. The industry is mature. | Oasis Labs, TEEX, Phala |



### TEE-Blockchain-Solution



#### Technical characteristics

| Project       | TEE  | Status<1> | Availability<2> | cross-contract interoperability<3> | Cross-chain |
| ------------- | ---- | --------- | --------------- | ---------------------------------- | ----------- |
| Oasis Labs    | ✓    | ✓         | ✓               | ×                                  | ×           |
| TEEX          | ✓    | ×         | ×               | ×                                  | ×           |
| Phala Network | ✓    | ✓         | ✓               | ✓                                  | ✓           |

Notes:

- Status <1>：Stateless contracts are only suitable for a one-time execution of computing tasks. Since they cannot associate multiple executions before and after, they are not suitable for general-purpose smart contracts. Typical contracts are stateful: ERC20 token balance, DEX  position data, DID identity information, etc. Stateful contracts are used in various situations.
- Availability<2>：Means that the execution of the contract is automatic and mandatory, and will not be stalled by the malicious actions of any party (such as not providing the data required by the contract). Availability is one of the basic security guarantees of blockchains such as Ethereum.
- Cross-contract interoperability<3>：Refers to the invocation and combination between contracts. For reference, 80% of the top 10 contracts on  Ethereum use invocation and combinations of contracts. In DeFi projects, the combination of multiple ERC20 tokens is the most common usage of the smart contracts.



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

## Business-Model

Phala will attract the growth of the data market through confidential smart contracts, and capture the value of the data market through the native token:

Phala’s native token is named “PHA” and the initial issuance of PHA is 1 billion.

### Revenue-from-data-exchange-service-resources
Phala captures the value of data exchange through a set of standardized contracts with data trading as its core ability. The value captured by PHA is the resources in the network and data exchange.

- By trusted computing resources: computing resources, on-chain storage, off-chain storage,etc.
- Data exchange fee: Phala provides a contract-based data exchange infrastructure for standardized data collection, analysis, and trading protocols. With Phala’s protocol, a confidential but trustful exchange ecosystem is built for both buyers and sellers.
- Security guarantee: To be a Gatekeeper one must stake a certain amount of PHA. The stake would be fined and took if he betrayed Gatekeeper rules.
- Governance: Stakeholders who owns a certain amount of PHA would be able to join PhalaDAO to further participate in community governance.
- Other payments: Settlements for other services or products such as Web3 Analytics, cross‐chain bridges for permissionless chains

Phala is developed based on Substrate, so after deploying the Polkadot parachain, Phala will have the ability to provide Layer 2 components to any blockchain developers so that they can easily use Phala’s  confidential smart contracts and capture the computational value of confidential data from other public chains, which includes:

- pLIBRA: Project of Web3 Foundation Grant. By bridging the Libra blockchain to Polkadot,  it provides Libra with secure and privacy-protected transaction capabilities. Already nearly completed.
- pETH: Provides components that integrate confidential smart contracts for Ethereum smart contract developers. Because Phala supports WASM smart contracts, any language that supports WASM can be used to develop Phala contracts. Ethereum developers can either call Phala through the transfer bridge contract on ETH, or they can fully migrate to get better performance — — For existing Solidity code, developers can use the compiler to automatically migrate from Solidity to WASM.

### Start-up-strategy-initial-allocation-of-PHA

Phala adopts an aggressive token distribution strategy  which will distribute 80% of PHA to target users, leaving only 5% to our team and 15% for fundraising. Phala will adopt a strategy to distribute tokens “according to community contribution” as much as possible to those people who make actual efforts for Phala protocol.

|        Allocation module        | Allocation ration |                     Distribution method                      |
| :-----------------------------: | :---------------: | :----------------------------------------------------------: |
|          Matrix Mining          |        70%        | Through mining participated by computation executors (such as TEE min‐ers), data owners, and data consumers. 70% of the initial mining PHA is fixed and will not be part of inflation distribution. |
|     Airdrop To Target Users     |        9%         | Through staking of  KSM,  DOT, and  FIL.  PHA  will be unlocked and released according to “usage” of developers on Phala network |
| Reward of testnet participation |        1%         |              For wide participation in testnet               |
|          Private Sale           |        15%        | To cover Phala’s development and promotion cost. We won’t conduct any public-facing fundraising. This part of the PHA will be unlocked 30% after the  mainnet is launched,  25%  every  6  months  and  20%  for the last  6months. |
|           Team reward           |        5%         | As incentives for development teams. 10% of this part will be unlocked after the mainnet is launched then 5% every month. |

PHA reward attenuation is non-aggressive. We hope the initial miners can enjoy a high reward ratio while continuously supporting future computing power and data on the Network. Phala designed a decremental release model (similar to Bitcoin halving), where the speed of reward release gradually decreases over time.  Various ecological roles compete for rewards in a certain proportion. To achieve sustainable incentive effects, it adjusts the release speed of rewards through the difficulty coefficient.

![img](https://camo.githubusercontent.com/24e41c689b79d60ca382626dc29498f7768049ed/68747470733a2f2f6861636b6d642e696f2f5f75706c6f6164732f53797075306c34454c2e706e67)

At the same time, 9% of PHA will attract extensive participation from Polkadot and the decentralized storage protocol community through LockDrop.


## Team

### Co-founder & CEO：[Marvin Tong](https://www.linkedin.com/in/marvintong/)

- Rich experience in product strategy, product operation, and management.
- Former Product Manager at Tencent, leading design of Tencent Dingdang and  Tencent Auto Intelligence, achieving cooperation with Mercedes Benz,  Guangzhou Automobile, Changan and other automotive companies.
- Former Senior Product Manager at Didi, leading million-users-level trading strategy design with profound experience in strategy design, data-driven decision and business model design.
- Co-founder of EOSnameSwap
- M.S., Data Mining, Communication University of China.



### Co-founder& Chief Scientist: Hang Yin

- Former Senior Software Engineer at Google, leading projects of Mandarin  recognition, Mandarin voice search, and Gmail intelligent semantic  assistant, with profound experience and accumulation in artificial  intelligence;
- Founder and Chief Developer of Bitcoin Gold;
- B.S., Computer Science and Technology, Fudan University (enrolled through Early Decision).



### Co-founder：Zhe Wang

- COO of Bitcoin Gold China;
- CEO of Xiaohei AI Games, raising over 10 million RMB at Angel round;
- Former CEO at Miooc;
- Former CTO of Haha AI Vending Machine, raising over 50 million RMB for 4 rounds;
- Profound experience in the structuring, design, mass production of hardware and supplier matching;
- M.S., Computer Science and Technology, Huazhong University of Science and Technology.



### Scientific research director：Shunfan Zhou

- Ph.D., System Software and Security Lab, Fudan University，whose research area covers binary vulnerability mining, blockchain security research, etc.。
- Studied with the chief scientist of the National 973 Project、Director of China Cyberspace Security Association **ProfessorYangMin**，China’s youngest group of mobile security and blockchain security experts
- Published several safety-related papers in top journals，《Identifying User-Input  Privacy in Mobile Applications at a Large Scale》Indexed by IEEE。USENIX  Security Symposium 2015 Lecturer, Published a paper on mobile security《  UIPicker: User-Input Privacy Identification in Mobile Applications》。
- Participated in the National 973 Project“Basic theory and key technologies of mobile  application malicious behavior detection and control”、National Natural  Science Foundation of China“Vulnerability analysis and countermeasures for mobile networks and terminal equipment” a number of national key issues and national issues. 9th in the BCFT2018 Global Finals, the  world’s top security competition



### Research Director：Jun Jiang

- Former CTO, Chief Developer at KnewOne;
- Former Software Architect at DJI, responsible for establishing internal risk control system and team building;
- Influential in Chinese Tech Communities as Head of Ruby China, in charge of RubyConf which has successfully held for 9 sessions with over 5,000+ people attended; holding geek events like RailGirls, Rubyists Beijing which once attracted lots of famous Chinese blockchain KOLs such as @xiaolai.



### Senior engineer：Xiaoxuan Tang

- Co-founder and CTO at Liwushuo Online Gift E-business Platform with team building and management experience on 10-million-user product; raising nearly 100 million RMB at C round.
- Chief Developer in 3 more Chinese 10-million-user games and products; one of the first generation of Cocos2d-x contributors;
- Invited Speaker at Apple SWIFT 2017 & 2018;
- B.S., Software Engineering, Zhongshan University (enrolled through Early Decision).

### 

### Community & Growth：Antonia Yang

- 3-year experience in community building and event holding;
- Former Community Operation, CryptoGeek Tech Community;
- Assistant Interpreter of Translators Association of China;
- B.A., Language and Translation, Zhejiang University (enrolled through Early Decision).



## Milestone

| Time          | Milestone                                                    |
| ------------- | ------------------------------------------------------------ |
| 2018, Q3       | Team building, focusing on research and exploration in the field of blockchain data security |
| 2019, June     | After Libra released the white paper, the team set up the LibraChina community |
| 2019, July     | The pLibra project was established. After communicating with Boca’s core development team,  Phala Network’s technical plan was determined |
| 2019, August   | Web3 Foundation announces pLIBRA project as an official partner and signs funding contract |
| 2019, August   | Phala Network releases technical white paper                 |
| 2019, October  | Phala Network completes seed round provided by Candaq        |
| 2019, December | The first TEE blockchain-based data market PoC based on Substrate |
| 2020, January  | The first phase of the  Phala Network test network is launched and the pLIBRA test prototype is completed: confidential smart contracts can be run on the Libra testnet and bridged to the Poca test network |
| 2020, February | Phala Network connects with Libra test network and releases pLIBRA beta |
| 2020, February | Complete the second round of fundraising                     |
| 2020, Q1       | Complete Gatekeeper Super Node Recruitment                   |
| 2020, Q2       | After Polkadot Mainnet launch, Phala Network Mainnet launch  |
| 2020, Q3       | After the launch of the Polkadot mainnet, Phala will participate in the Polkadot slot auction and become a parachain; W3A is used by 1000 apps and DAU exceeds 100,000 |
| 2020, Q4       | Phala becomes one of the most layer2 components on Ethereum and begins to profit |




## Source

### 

### More about us

| Product                   | Links                 | Open source address                                  |
| ------------------------- | --------------------- | ---------------------------------------------------- |
| Phala Network             | https://phala.network | https://github.com/Phala-Network                     |
| pLIBRA                    | https://plibra.io     | https://github.com/Phala-Network/phala-polka-apps    |
| Privacy Token PoC         | /                     | https://github.com/libra-china-org/sgx-token-poc     |
| Libra open-source browser | https://librablock.io | https://github.com/libra-china-org/librabock-backend |

### 

### Community

| Community |      | Links                                              |
| --------- | ---- | -------------------------------------------------- |
| Wechat    |      | Search for Wechat official account "Phala Network" |
| Telegram  |      | https://t.me/phalanetwork                          |
| Twitter   |      | https://twitter.com/PhalaNetwork                   |
| Medium    |      | https://medium.com/phala-network                   |
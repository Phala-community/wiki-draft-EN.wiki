## 常用搜索方法

1. 百度  `区块链 要查的词`
2. 百度学术或谷歌学术输入 `要查的词`
3. 找一些[网友整理的区块链术语表](http://www.pinlue.com/article/2017/12/0613/274969658843.html), `ctrl+F`后输入`要查的词` 

---

## ***\*Attestation 验证\****

In the Phala validity system, an **attestation** is a type of message that validators broadcast that says whether they think a parachain candidate block is valid or invalid.




## ***\*Block 区块\****

A collection of data, such as transactions, that together indicates a state transition of the blockchain.



## ***\*Block explorer 区块浏览器\****

An application that allows a user to explore the different blocks on a blockchain.



## ***\*BLS BLS签名\****

Boneh-Lynn-Shacham (BLS) signatures have slow signing, very slow verification, require slow and much less secure pairing friendly curves, and tend towards dangerous malleability. Yet, BLS permits a diverse array of signature aggregation options far beyond any other known signature scheme, which makes BLS a preferred scheme for voting in consensus algorithms and for threshold signatures.



## ***\*Bonding 绑定\****

A process by which tokens can be "frozen" in exchange for some other benefit. For example, staking is a form of bonding for which you receive rewards in exchange for securing the network. You can also bond tokens in exchange for a parachain slot.





## ***\*Byzantine Fault Tolerance 拜占庭容错\****

The property of a system that is tolerant of Byzantine faults; that is, a system where not only may individual subsystems fail, but it may not be clear if a particular subsystem has failed or not. That is, different observers on the system may not agree on whether or not the system has failed. Ensuring Byzantine fault tolerance is an important part of developing any distributed system.



## ***\*Consensus 共识\****

The process of a group of entities to agree on a particular data value (such as the ordering and makeup of blocks on a blockchain). There are a variety of algorithms used for determining consensus.



## ***\*Dapps Dapp(去中心化应用)\****

A generic term for a decentralized application, that is, one that runs as part of a distributed network as opposed to being run on a specific system or set of systems.



## ***\*PHAs\****



## ***\*Duty Roster \****

A lookup table that specifies the job that a particular validator is required to do (i.e. attest to the validity of a specific paracahain). The duty roster routinely shuffles the validator set into different subsets per parachain.




## ***\*Era 区块时(大部分时候也直接用era来说)\****

A (whole) number of sessions, which is the period that the validator set (and each validator's active nominator set) is recalculated and where rewards are paid out.


## ***\*Equivocation 验证器矛盾\****

Providing conflicting information to the network. BABE equivocation entails creating multiple blocks in the same slot. GRANDPA equivocation would consist of signing multiple conflicting chains.


## ***\*Extrinsic 交易\****

State changes that come from the outside world, i.e. they are not part of the system itself. Extrinsics can take two forms, "[inherents](#inherent)" and "[transactions](#transaction)".


## ***\*Finality 区块确认\****

The property of a block that cannot be reverted. Generally, created blocks are not final until some point in the future - perhaps never, in the case of "probabilistic finality". The Polkadot Relay Chain uses a deterministic finality gadget known as [GRANDPA](#GRANDPA-consensus-algorithm).


## ***\*Finality Gadget 区块确认器 \****

A mechanism that determines finality.



## ***\*Frame 框架\****

The collection of Substrate-provided pallets (Substrate Runtime Modules).



## ***\*Genesis 创世\****

The origin of a blockchain, also known as block 0. It can also be used to reference the initial state of the blockchain at origination.

Example: "In the **genesis** state Alice, Bob, and Charlie had 30 tokens each."



## ***\*Governance 治理\****

The process of determining what changes to the network are permissible, such as modifications to code or movement of funds. The governance system in Pahla is on-chain and revolves around stakeholder voting.


## ***\*Governance Council 治理议会\****

An on-chain entity that consists of several on-chain accounts (starting at 6, eventually moving to the final value of 24). The Council can act as a representative for "passive" (non-voting) stakeholders. Council members have two main tasks: proposing referenda for the overall stakeholder group to vote on and cancelling malicious referenda.



## ***\*Hard Fork 硬分叉\****

A permanent diversion of a blockchain that can occur quickly due to a high priority change in a consensus rule. Clients who follow a hard fork always need to upgrade their clients in order to continue following the upgraded chain. Hard forks are considered permanent divergences of a chain for which non-upgraded clients are following consensus rules incompatible to the ones followed by upgraded clients.


## ***\*Hard Spoon 硬分区\****

Defined by Jae Kwon of Cosmos as "a new chain that takes into account state from an existing chain; not to compete, but to provide broad access." A non-contentious blockchain that inherits the state of the underlying blockchain and creates a new branch of **the same blockchain**.


## ***\*Inherent \****

Extrinsics that are "inherently true." Inherents are not gossiped on the network and are put into blocks by the block author. They are not provably true the way that the desire to send funds is, therefore they do not carry a signature. A blockchain's [runtime](#runtime) must have rules for validating inherents. For example, timestamps are inherents. They are validated by being within some margin that each validator deems reasonable.



## 

## ***\*LIBP2P\****

An open-source library for encrypted peer-to-peer communications and other networking functionality. More information at: https://libp2p.io/

## 

## ***\*Liveness 可用性\****

The property of a distributed system that it will eventually come to some sort of consensus. A system stuck in an infinite loop would not be considered live, even if computations are taking place; a system that eventually provides a result, even if incorrect or it takes a long time, is considered to have liveness.

## 

## ***\*Message 信息\****

In Polkadot's XCMP protocol, a **message** is arbitrary data that is sent from one parachain (the egress chain) to another (the ingress chain) through a channel and ensured delivery by the vaidator set.



## ***\*Message Queue 信息列\****

In Polkadot's XCMP protocol, a **message queue** is the list of messages waiting to be process by a particular receiving parachain over a channel.


## ***\*Node Explorer 节点浏览器\****

A tool that gives you information about a node, such as the latest blocks sealed, finalized, and the current chain state as known by that node.


## ***\*Nominated Proof of Stake (NPoS) 提名权益证明\****

A Proof-of-Stake system where nominators back validators with their own stake as a show of faith in the good behavior of the validator. Nominated Proof-of-Stake differs from the more generic concept Delegated Proof-of-Stake in that nominators are subject to loss of stake if they nominate a bad validator; delegators are not subject to loss of stake based on the behavior of the validator. Note that some other blockchain technologies may use the term Delegated Proof-of-Stake, even if delegators can be slashed. Polkadot uses the Phragmen method to allocate stake to nominees.



## ***\*Nominator 提名人\****

Accounts that select a set of validators to nominate by bonding their tokens. Nominators receive some of the validators' rewards, but are also liable for slashing if their nominated validators misbehave.

## 

## ***\*On-chain Governance 链上治理\****

A governance system of a blockchain that is controlled by mechanisms on the blockchain. On-chain governance allows decisions to be made in a transparent manner. Note that there are a variety of different algorithms for making these decisions, such as simple majority voting, adaptive quorum biasing, or identity-based quadratic voting.





## ***\*Phala Runtime Environment\****

待更新


## ***\*Proof of Stake (PoS) 权益证明\****

A method of selecting participation in a consensus system, in which participants are chosen based on how many tokens they have at stake (at risk of loss due to misbehavior). Normally, Proof-of-Stake systems limit the number of participants.



## ***\*Proof of Validity \****

A proof produced by parachain collators. Based on this proof and the parachain registry, a validator can verify that a parachain has properly executed its state transition function. Proofs of Validity go into the Relay Chain blocks.



## ***\*Proof of Work (PoW) 工作量证明\****

A method of selecting participants in a consensus system, typically the longest chain rule, in which participants try to solve a puzzle like finding a partial pre-image of a hash. Normally, a Proof-of-Work system can have any number of participants.



## ***\*Proposal 提案\****

A potential function call to be voted on in a referendum. Proposals modify the behavior of the Polkadot network, from minor parameter tuning all the way up to replacing the runtime code.



## ***\*Protocol 协议\****

A system of rules that allows two or more entities of a communications system to transmit information. The protocol defines the rules, syntax, semantics and synchronization of communication and possible recovery methods.

 
## ***\*Random Seed 随机密钥\****

A random seed is pseudo-random number available on-chain. It is used in various places of the Polkadot protocol, most prominently in [BABE](#babe) the block production mechanism.



## ***\*Referendum 公投\****

A vote on whether or not a proposal should be accepted by the network. Referenda may be initiated by the Governance Council, by a member of the public, or as the result of a previous proposal. Stakeholders vote on referenda, weighted by both the size of their stake (i.e. number of DOTs held) and the amount of time they are willing to lock their tokens.

 


## ***\*Runtime 执行程序\****

The state transition function of a blockchain. It defines a valid algorithm for determining the state of the next block given the previous state.



## ***\*Runtime Module 执行程序模组\****

A module that implements specific transition functions and features one might want to have in their runtime. Each module should have domain-specific logic. For example, a Balances module has logic to deal with accounts and balances. In Substrate, modules are called "pallets".



## ***\*Safety 安全性\****

The property of a distributed system indicating that a particular state transition will not be reverted. GRANDPA provides **deterministic** safety. That is, for a state changed marked as "safe" or "final", one would require a hard fork to revert that change.

 

## ***\*Sealing 密封\****

The process of adding a block to the Relay Chain. Note that finalization is a separate process - blocks are finalized sometime after they are sealed.



## ***\*Session\****

A session is a Substrate implementation term for a period of time that has a constant set of validators. Validators can only join or exit the validator set at a session change.


## ***\*Session Certificate\****

A message containing a signature on the concatenation of all the Session keys. Signed by the Controller.



## ***\*Session Key\****

Hot keys that are used for performing network operations by validators, for example signing GRANDPA commit messages.



## ***\*Shared Security 共享安全性\****

The security model that Polkadot uses whereby all chains are equally secured. This is acheived by placing proofs of validity of parachain blocks into the Relay Chain such that, in order to revert finality of a single parachain, an attacker would need to attack the entire Polkadot system.


## ***\*Slashing 罚没\****

The removal of a percentage of an account's DOTs as a punishment for a validator acting maliciously or incompetently (e.g., equivocating or remaining offline for an extended period of time).



## ***\*Soft Fork 软分叉\****

A backwards compatible change to client code that causes upgraded clients to start mining a new chain. Requires a "vote-by-hashrate" of majority of miners in order to enact successfully. Soft forks are considered temporary divergences in a chain since non-upgraded clients do not follow the new consensus rules but upgraded clients are still compatible with old consensus rules.



## ***\*Staking 抵押\****

The act of bonding tokens (for Polkadot, DOTs) by putting them up as "collateral" for a chance to produce a valid block (and thus obtain a block reward). Validators and nominators stake their DOTs in order to secure the network.



## ***\*State transition function \****

A function that describes how the state of a blockchain can be transformed. For example, it may describe how tokens can be transferred from one account to another.



## ***\*Substrate\****

A modular framework for building blockchains. Polkadot is built using Substrate. Chains built with Substrate will be easy to connect as parachains.



## ***\*Tabling \****

In Polkadot governance, bringing a proposal to a vote via referendum. Note that this is the British meaning of "tabling", which is different than the US version, which means "to postpone" a measure.



## ***\*Transaction 交易\****

An extrinsic that is signed. Transactions are gossiped on the network and incur a transaction fee. Transactions are "provably true", unlike inherents. For example, one can prove that Alice wants to send funds to Bob by the fact that she signed a transfer-funds message with her private key.



## ***\*Validator 验证人\****

A node that secures the Relay Chain by staking DOTs, validating proofs from collators on parachains and voting on consensus along with other validators.



## ***\*Voting 投票\****

The process of stakeholders determining whether or not a referendum should pass. Votes are weighted both by the number of DOTs that the stakeholder account controls and the amount of time they are willing to lock their DOTs.



## ***\*Wallet 钱包\****

A program that allows one to store private keys and sign transactions for Polkadot or other blockchain networks.



 

## ***\*Web3 Foundation Web3 基金会\****

A Switzerland-based foundation that nurtures and stewards technologies and applications in the fields of decentralized web software protocols, particularly those that utilize modern cryptographic methods to safeguard decentralization, to the benefit and for the stability of the Web3 ecosystem.




## ***\*Witness \****

Cryptographic proof statements of data validity.

 
### 1. What is Phala Network?

Phala is the first **confidential smart contract** network built on S[**ubstrate**](https://twitter.com/substrate_io), aiming to provide confidential computation and data protection services for enterprises and users. Phala Network would serve the whole [**Polkadot**](https://twitter.com/polkadotnetwork) ecosystem as one of the Polkadot [**parachains**](https://polkadot.network/technology/#carousel-parachains)**.**

### 2. Who founded Phala?

Our core team members came from famous Internet companies such as Google,  Tencent, etc. Hang Yin, Co-founder and Chief Scientist of Phala Network, was the head developer for the new Equihash mining algorithm of [**Bitcoin Gold**](https://twitter.com/bitcoingold).

### 3. What product does Phala have?

- [**pLIBRA**:](https://plibra.io/) a confidential computation component built for Libra granted by Web3 foundation
- [**Web3 Analytics:** ](https://w3a.phala.network/)a cutting-edge data analysis tool for next-generation, able to analyze user data and output results without invading personal privacy.

As Phala Network grows, there would be more amazing applications and services based on Phala to serve people and our communities.

### 4. Does Phala have financing?

We have completed the first round of financing and private equity; in  addition, with the development of products and networks, there will be more abundant income methods.

### 5. What technology does Phala apply?

Phala applies [**TEE (Trusted Environment Execution)**](https://en.wikipedia.org/wiki/Trusted_execution_environment) which allows confidential data to run in an isolated and private environment and outputs results alone with authorization.

It ensures confidentiality by running smart contracts inside the TEE Enclaves in the CPU. Also,  such combination structure helps  TEE  technology  to  be more functional,  secure and adaptable. To be specific, Phala has:

- Layered Design and Event Sourcing was introduced to enable interoperability between contracts and even chains;
- The layered design ensures the security, and the miner downtime will not affect the network;
- Anyone with an Intel CPU can become a miner, and the blockchain verifies every operation of the miner.

Besides, Phala Network is developed based on Substrate. It offers an interoperable confidential contract. Finally, all blockchains can share the infrastructure of Phala Network, benefiting the entire Web3 ecosystem.

### 6. What is the difference between Phala and projects of the same kind?

**Contract-level parallelism and composability!** Eight of the top 10 smart contracts in Ethereum are used in combination, so confidential contracts without composability will be difficult to use. Unfortunately, there is no similar protocol that implements the same effect!

Phala's confidential contracts can call each other before computing. Contract B can refer to contract A's on-chain computation results. This implementation method is very similar to the design of Polkadot's relay chain and parachain. The difficulties are data synchronization, state sequence and communication protocol. After studying with the Polkadot team, we have designed a mature scheme. For more information, please refer to  [the Technical Whitepaper](https://files.phala.network/phala-paper.pdf) for details.

### 7. Is it complicated to integrate Phala’s technology?

**Not at all**. There are 2 options:

If you don't want to completely migrate from Ethereum, you can call  Phala through the bridge contract on ETH. Developers only need to deploy a confidential contract on the Phala chain to implement their core business. Through the cross-chain data, we can allow two-way calls from  ETH to Phala, which can not only realize the confidentiality of Phala,  but also reuse the rich ecology on ETH.

Complete migration can perform better. Phala supports WASM smart contracts and any language that supports WASM can be used to develop  Phala contracts. In particular, for the existing Solidity code, the compiler can be used to automatically migrate the code from Solidity to  WASM.

For our products such as Web3 Analytics, **it would only take a few more minutes to enable Phala’s function!**

### 8. What’s the total supply of PHA?

1 billion.

### 9. How to get PHA?

Phala's economic design is very unique: 70% of PHA (700 million) can be mined, and 9% of PHA (90 million) will be distributed to everyone through airdrops!

How to participate in trusted mining:

- Become a miner: Provide TEE and computing power support for the network, which is called TEE mining;
- Access to the network: Connect the product to our network, the larger the user scale, the more incentives will be obtained;
- Use Phala-connected software (as a user): Use Phala-connected software or apps, and you can get incentives just by opening it.

How to participate in the airdrop:

Phala airdrop will be conducted in three phases with different rules. Please note the official news for details. :)

### 10. Do I need to buy mining machines to be a miner?

Mining is available as long as you have a computer with Intel's 6th generation (or higher) chip! Whether it's a desktop or a laptop, you can mine anytime and anywhere!

However, only Linux system (neither windows nor mac) is supported at present.

### 11.  Where can I learn about Phala’s Token Economics?

Please refer to [Phala Economic Paper](https://files.phala.network/phala-token-economics-en.pdf).

### 12. When will Phala’s testnet and mainnet be ready?

- **Testnet:** [click ](https://github.com/Phala-Network/phala-docs/wiki/Phala-Testnet)to check the 4 stages of Phala testnet.
- **Mainnet:** The 3rd quarter of 2020.

**Mining** would be available as the mainnet launched.

### 13. When will Phala be on the exchange?

Approximately at the end of 2020. We will launch the mainnet first and then the exchange.

### 14. What is Phala’s community governance mechanism?

We have adopted a unique mechanism combined with 'secret voting'  and 'liquid democracy'.

If the delegated relationship could be observed by the entire network, it would be worthless to hold a secret vote because finding a bribery method through data computation or data mining can be easy. This is the reason why democratic voting is anonymous most of the time. But, as a confidential smart contract platform, Phala Network is able to make each election verifiable and trusted in system design as trust relationships could be calculated confidentially.

The advantage of liquid democracy lies in the compromise between direct democracy and indirect democracy, which not only guarantees a real and pure democracy, but also increases the turnout rate and can solve problems professionally and rationally. Liquid democracy calculation requires a large pack of data which might not fit in one block; gas fee could be expensive as well. Yet with TEE  technology, we can perform liquid democracy with efficiency and confidentiality.
## Event & Procedure
### 1. Why is it showing **insufficientblance** when I verify my account?
Set on-chain Identity would need 10 test tokens. Please try to obtain more test tokens.
### 2. Why can't I get tPHA?
Please set a username for your BiYong account first.
### 3. How to set username on BiYong?
Open BiYong - Click **Mine** - Click **Settings** - Click **Username**
### 4. Why can't I vote for a proposal or a council candidate?
Too much vote value was entered. It is recommended to enter 5.
### 5. Why it costs 125 PHA?
Please check carefully. It costs 125 micro PHA, which equals to 0.125 PHA.
### 6. How/When to get rewards?
Since there are still functions under development, we will distribute 10 PHA to your ETH wallet after the last function is launched.
### 7. Why can't I see my PHA?
Please reply "video tutorial" in Phala group → How to add PHA in your wallet
### 8. Meet this error as below

```
Error while dialing /dns/telemetry.polkadot.io/tcp/443/x-parity-wss/%2Fsubmit%2F: Custom { kind: Other, error: Other(B(A(Transport(ResolveError { domain_name: "telemetry.polkadot.io", error: Custom { kind: Other, error: "failed to lookup address information: Temporary failure in name resolution" } })))) }
2020-07-19 00:05:46   Syncing 22.0 bps, target=#14892 (1 peers), best: #10939 (0xf733…4443), finalized #10939 (0xf733…4443),  21.2kiB/s  0.4kiB/s
2020-07-19 00:05:47  Discovered new external address for our node: /ip4/112.93.255.201/tcp/30333/p2p/12D3KooWRmyyn4it51aWwD5CEh5bqN4A4Ya6aoNZ5P7YptTFVM2j
```

It could be caused by your unstable network. And It's only a warning which would not affect the node setting.

### 9. What's the difference between TEE, GK, and Node on Phala Dashboard?
* Node: Full-node
* TEE: Set Gatekeeper node up but waiting to be enrolled
* GK: successfully enrolled Gatekeepers

### 10. Do I have to upgrade to 3.0?
It is a must for Gatekeeper, but not necessary for Full-node.

## Gatekeeper
### 1. Why is everyone else GK but I am TEE on the dashboard? 
There are too many candidates for Gatekeeper. Please wait for the next round.
* Node: Full-node
* TEE: Set Gatekeeper node up but waiting to be enrolled
* GK: successfully enrolled Gatekeepers

### 2. Is there any requirement to be a Gatekeeper?
Gatekeeper requires at least one year of Linux operation and maintenance experience.

### 3. Meet this situation while registering TEE
![](https://camo.githubusercontent.com/92d98163341ee4b04fd8b099364d9a4760313e0e/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f4e72677044666b306b6435766a7278396966345f715761395f2d4d636b55454a4e7a427a656f756c6b6d6b6d76476c6751465357762d4f496d37506e325862762d3066315577696730674f76584e434741696a4c49555a3447663245623153524261426a4367646a6c39482d3242586e684a67734a727845394657414b594f527648794835613738)
![](https://camo.githubusercontent.com/a67f49ffe32323b64436b7a351f8f17829f266a6/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f58562d42397745656a457263756b6f7473476953474a7a36657746447931614b546b416d4f526578513836736f4f5a574f32344f3254716f4765425f68493866436f42633076447674394b2d544446307a304a6479442d473944566d53304573317a33524f7a3976396a7a3261424c6959706d6e3935585863367a636d56616c7564626673336444)<br>
Please check if your SGX driver is successfully installed and whether your computer is booted in UEFI mode.

### 4. Is it necessary to run a Gatekeeper node with a static IP?
Nope. But there could be a possibility of going offline if you are running with an intranet IP.

### 5. Meet `libsgx_urts.so`:
![](https://camo.githubusercontent.com/a15e9f47180b5ffad01119fd7bd3f66983a7807d/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f37575878744365725168487743625366327568452d596f332d4850377672475658707a5a6c564e44735f52436f50494c686f4b69644d7358716c656c71345466707856366a4a626151414357585657632d335954595071797a49644d4b6a6b53634854577056366d6831674e746d69665230726263327632323275344952504553615955454b556b)<br>
Please download the latest version of SGX driver at https://01.org/intel-softwareguard-extensions/downloads/intel-sgx-dcap-1.7-release

### 6. How many Gatekeeper Nodes can I run with one network cable?
You can run a lot, as long as you have the TEE device.

### 7. How do Gatekeepers get rewards?
Set on-chain identity.

## Full-node
### 1. How to set a full-node?
Please refer to [our tutorial](https://wiki.phala.network/en-us/basics/run-a-full-node/) with a VPS or Ubuntu 18.04 computer.

### 2. What's the difference between full-node and Gatekeeper Node?
* Difficulty: Full-node is easier.
* Hardware: Both need to run your computer 24/7. But full-node doesn't require an SGX-abled device, which means INTEL and AMD are all available. Gatekeeper node requires an SGX-abled device, which could be our mining machines or other devices that pass the awakening test.
* Staking: For testnet, only Gatekeepers need to stake 10 tPHA. For mainnet, still no staking for full-node. The exact staking amount for Gatekeepers will be updated officially.
* Rewards: For testnet, both can get PHA rewards. For mainnet, there's no reward for full-nodes and the Gatekeepers who don't have enough voters.

### 3. What's the difference between nodes and mining?
Node is not mining, and mining is not necessarily node. For specific distinction, please Google and learn about the difference between distributed ledger and token.

### 4. How to check my nodes?
Click https://telemetry.polkadot.io/#list/Phala%20PoC-2 <br>
How to find it on Telemetry quickly?<br>
Click this grey bar above all the names. Wait until it turns pink, then all the nodes will be alphabetically sorted by their names. <br>
![](https://camo.githubusercontent.com/ca8662eecfe6a559c856a8d42dabbc6c94949d92/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f79757175652f302f323032302f706e672f313734323237352f313539343936353338343935362d32346330396435392d303536392d346561632d396232302d6535653133656437613136642e706e673f782d6f73732d70726f636573733d696d616765253246726573697a65253243775f373436)
![](https://camo.githubusercontent.com/da1092a8415acc84b8e4a9d78f41ce514767f19a/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f79757175652f302f323032302f706e672f313734323237352f313539343936353435353936352d66626532303533322d346137312d343037622d613037632d3538346130333364393730352e706e67)<br>

### 5. How to check my rewards?
Click https://poc2-dashboard.phala.network/#/ <br>
Please note that if the node name is not set in the format of `AAA | testnet address`, it will not be included by the Phala reward computing system. <br>Please change the node name immediately.

### 6. How to change the node name?
#### 6.1 Input `./phala-node --name "name | Controller address"` in the operating terminal on Ubuntu
#### 6.2 Input `sudo. /fullnode.sh node name` and set all of your node names like this in PuTTY 
![](https://camo.githubusercontent.com/6516a97d50d205a9461a1bf7f29f3792226ce999/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f79757175652f302f323032302f706e672f313734323237352f313539353332313539343236342d31663865396236392d383566622d343231372d396437642d6134353363353139333332342e706e67)

### 7. What should I do after it shows `InvalidLestenMultiaddr`?
Please upgrade your node runtime to poc2-3.0-alpha1 using
```
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node

rm -f ./phala-node
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node
./phala-node --chain poc2 --name "h4x | Fz6if35RXq2jgYeGELBXiTBnSdE8NqDkA3iah5dG3hBaWXd"
```

### 8. What if I accidentally shut down my node?
Input `./phala-node --chain poc2 --name "node name | testname"`

### 9. How to re-run full-node when running a virtual machine?
Reenter three lines of code.

### 10. Can I install Ubuntu with VMs on Win to run full-nodes?
Yep.


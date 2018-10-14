 [![Index](https://s3.amazonaws.com/blog.theos.live/NO86_TOC_logo_color.png#1)](https://github.com/jollysean/TIMvsOthers/wiki)  [![Join the chat at https://t.me/timcommunity](https://www.talking.im/wp-content/uploads/2018/09/tim.png)](https://t.me/timcommunity)  


## Technology   
TIM Blockchain is two layer decentralized ledger with DAG based consensus mechanism called GossipTrust. In every epoch, ephemeral microblocks are created which consists of large number of transactions with very small sized snapshot using a modified hash filter. The actual blocks are formed in top layer by an aggregation of microblocks through partial GossipTrust.

## Formal verification of protocol
The true test of protocol is in scale. The proof of work based consensus mechanism is easy to verify without network interaction but any scalable attempt requires network interaction. And DAG based protocols are heavily network dependent, therefore a lot more checks and balances are required to ascertain that the threat distribution is symmetric and that too without burning a lot of resources. When put through such tests, many of the new entrants do not go beyond 20 nodes. We have tested hyperledger and other such claimants and found that quest to high bandwidth needs serious work in that direction. And so we use geolocation by GPS or other means to create a uniform distribution of network topology so that sharding doesn't get crowded.
Our TIM Blockchain architecture has been tested to work flawlessly in 36 node setup.   

### Security, Scalability & Decentralisation
**Security**: TIM protocol is completely permissionless. For removing the replay attack vectors, 50% of transaction fees are burnt and rest half goes to superblock miner(top layer). The graph miner(lower layer, microblocks) are awarded 0.01 coins. The **softhash** mechanism is post consensus mechanism to resolve network latency based forking. Latency is a significant factor in peer to peer network scalability. Blockchains like Ethereum and Bitcoin have this problem which limits them to scale. But they can't implement softhash because of proof of work (POW). In **Softhash**, any late comer superblock is disambiguated based on hashing of block data along with prioritising higher transaction block. The timestamping of transactions and a series of transaction signature in gossipTrust, ensures that network has seen the transaction in a given block epoch. Whereas, in POW, the nodes with best hash is predetermined to become a winner, and it would be against consensus to disadvantage them, latency is managed through other means. This way TIM Blockchain is at an advantage by not using POW.

**Scalability**: Having higher bandwidth is essential for enterprise applications and in next section we will all see that being decentralized is important for lowering the TCO (total cost of operations) as well as increasing the efficiency. This cannot be achieved by private or semi private blockchains, as they need same or more amount of hardware and even higher degree of security. The forking mechanism to create more parallel lower layer DAGs in TIM creates performance by allowing formation of more microblocks in same duration. The microblocks transfer the snapshot to superblocks which are byte sized verifiable signature of millions of transactions. The gas pricing of the network is based on bits in this snapshot. A unit transaction would shift or occupy 1 bit in snapshot. 

**Decentralisation**: Being decentralized is the truth test for blockchains. A blockchain which is not completely decentralized is not mature enough for production or is under development. Ideally, adding more than 15 nodes is the best test to confirm decentralization. 

# Business
## Transaction Based Processes
## Coin Agnostic Interoperable Network
## GPS based applications



| **Technology** | Rating | Remarks |
| --- | --- | --- |
| `Security` | 10/10 | Modified tx-burn based GossipTrust seems as secure as PoW. Mainnet based developments would provide more frameworks for security fixes |
| `Scalability` | 10/10 | Highly scalable |
| `Decentralisation` | 10/10 | Low energy based mining ensures no capex or opex required for mining. This ensures every and any small device can participate in mining. Also every node has same propensity of winning, irrespective of their computing power. |

| **Business** | Rating | Remarks |
| --- | --- | --- |
| `Sustainability` | 10/10 | Consensus mechanism is very cost efficient to sustain huge transaction demands without breaching economics or operational factors |
| `IT Efficiency` | 10/10 | Dapps and Apps can have variety of features due to support for many languages and  |
| `Ops Efficiency` | 10/10 | TIMs have economic efficiency as only 50 coins need to be staked |
| `Integrability` | 10/10 | Atomic swaps, offchain api and full onchain support for enterprise integration frameworks like SOA & security framework like OWASP |



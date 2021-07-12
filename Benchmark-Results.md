# Optimized contract benchmark comparison

This table compares the costs of two versions of the zkChannels contract. The first is the [current version][0] of the contract, and the second is an [optimized version][1] where the only the hash of the merchant's public keys are stored in the contract. The gas, storage, and total costs (based on testnet) for each entrypoint is listed below.


| Entrypoint     | Measure              | [Current][0] | [Optimized][1] |
| -------------- | -------------------- | -----------: | -------------: |
| originate      |                      |              |                |
|                | fee (mutez)          |       10,879 |          8,962 |
|                | gas                  |       32,078 |         25,809 |
|                | storage_bytes        |        7,549 |          6,291 |
|                | storage_cost (mutez) |    1,887,250 |      1,572,750 |
|                | total_cost (mutez)   |    1,898,129 |      1,581,712 |
| addFunding     |                      |              |                |
|                | fee (mutez)          |        3,585 |          2,953 |
|                | gas                  |       32,898 |         26,579 |
|                | storage_bytes        |            3 |              3 |
|                | storage_cost (mutez) |          750 |            750 |
|                | total_cost (mutez)   |        4,335 |          3,703 |
| reclaimFunding |                      |              |                |
|                | fee (mutez)          |        3,775 |          3,143 |
|                | gas                  |       33,354 |         27,035 |
|                | storage_bytes        |            0 |              0 |
|                | storage_cost (mutez) |            0 |              0 |
|                | total_cost (mutez)   |        3,775 |          3,143 |
| custClose      |                      |              |                |
|                | fee (mutez)          |        4,796 |          6,215 |
|                | gas                  |       41,041 |         41,158 |
|                | storage_bytes        |           35 |             35 |
|                | storage_cost (mutez) |        8,750 |          8,750 |
|                | total_cost  (mutez)  |       13,546 |         14,965 |
| custClaim      |                      |              |                |
|                | fee (mutez)          |        3,771 |          3,139 |
|                | gas                  |       33,369 |         27,050 |
|                | storage_bytes        |            0 |              0 |
|                | storage_cost (mutez) |            0 |              0 |
|                | total_cost (mutez)   |        3,771 |          3,139 |
| expiry         |                      |              |                |
|                | fee (mutez)          |        3,599 |          2,968 |
|                | gas                  |       33,109 |         26,791 |
|                | storage_bytes        |            4 |              4 |
|                | storage_cost (mutez) |        1,000 |          1,000 |
|                | total_cost (mutez)   |        4,599 |          3,968 |
| merchClaim     |                      |              |                |
|                | fee (mutez)          |        3,771 |          3,139 |
|                | gas                  |       33,362 |         27,042 |
|                | storage_bytes        |            0 |              0 |
|                | storage_cost (mutez) |            0 |              0 |
|                | total_cost (mutez)   |        3,771 |          3,139 |

### Gas and storage comparison
The optimized contract compared to the current contract uses:
- 16.7% less storage and 19.5% less gas for origination
- the same storage and 0.3% more gas for custClose


### Maximum unilateral close fees for customer and merchant
#### Current contract
Customer maximum fee (originate, addFunding, custClose, custClaim): 1,908,902 mutez <br>
Merchant maximum fee (expiry, merchClaim): 8,370 mutez
#### Optimized contract
Customer maximum fee (originate, addFunding, custClose, custClaim): 1,603,519 mutez <br>
Merchant maximum fee (expiry, merchClaim): 6,910 mutez

[0]:https://github.com/boltlabs-inc/tezos-contract/tree/main/zkchannels-contract
[1]:https://github.com/boltlabs-inc/tezos-contract/tree/optimize-merch-ps-pubkey/zkchannels-contract
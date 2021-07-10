# Optimized contract benchmark comparison

This table compares the costs of two versions of the zkChannels contract. The first is the [current version][0] of the contract, and the second is an [optimized version][1] where the only the hash of the merchant's public keys are stored in the contract. The gas, storage, and total costs (based on testnet) for each entrypoint is listed below.


| Entrypoint     | Measure              | [Current][0] | [Optimized][1] | Difference |
| -------------- | -------------------- | -----------: | -------------: | ---------: |
| originate      |                      |              |                |            |
|                | fee (mutez)          |       10,879 |          9,495 |     -1,384 |
|                | gas                  |       32,278 |         27,678 |     -4,600 |
|                | storage_bytes        |        7,549 |          6,635 |       -914 |
|                | storage_cost (mutez) |    1,887,250 |      1,658,750 |   -228,500 |
|                | total_cost (mutez)   |    1,898,129 |      1,668,245 |   -229,884 |
| addFunding     |                      |              |                |            |
|                | fee (mutez)          |        3,585 |          3,125 |       -460 |
|                | gas                  |       33,098 |         28,496 |     -4,602 |
|                | storage_bytes        |            3 |              3 |          0 |
|                | storage_cost (mutez) |          750 |            750 |          0 |
|                | total_cost (mutez)   |        4,335 |          3,875 |       -460 |
| reclaimFunding |                      |              |                |            |
|                | fee (mutez)          |        3,775 |          3,314 |      - 461 |
|                | gas                  |       34,981 |         30,379 |     -4,602 |
|                | storage_bytes        |            0 |              0 |          0 |
|                | storage_cost (mutez) |            0 |              0 |          0 |
|                | total_cost (mutez)   |        3,775 |          3,314 |       -461 |
| custClose      |                      |              |                |            |
|                | fee (mutez)          |        4,796 |          6,090 |      1,294 |
|                | gas                  |       42,668 |         43,588 |        920 |
|                | storage_bytes        |           35 |             35 |          0 |
|                | storage_cost (mutez) |        8,750 |          8,750 |          0 |
|                | total_cost  (mutez)  |       13,546 |         14,840 |      1,294 |
| custClaim      |                      |              |                |            |
|                | fee (mutez)          |        3,771 |          3,311 |       -460 |
|                | gas                  |       34,996 |         30,393 |      -4603 |
|                | storage_bytes        |            0 |              0 |          0 |
|                | storage_cost (mutez) |            0 |              0 |          0 |
|                | total_cost (mutez)   |        3,771 |          3,311 |       -460 |
| expiry         |                      |              |                |            |
|                | fee (mutez)          |        3,599 |          3,139 |       -460 |
|                | gas                  |       33,305 |         28,703 |     -4,602 |
|                | storage_bytes        |            4 |              4 |          0 |
|                | storage_cost (mutez) |        1,000 |          1,000 |          0 |
|                | total_cost (mutez)   |        4,599 |          4,139 |       -460 |
| merchClaim     |                      |              |                |            |
|                | fee (mutez)          |        3,771 |          3,311 |       -460 |
|                | gas                  |       34,985 |         30,382 |     -4,603 |
|                | storage_bytes        |            0 |              0 |          0 |
|                | storage_cost (mutez) |            0 |              0 |          0 |
|                | total_cost (mutez)   |        3,771 |          3,311 |       -460 |


[0]:https://github.com/boltlabs-inc/tezos-contract/tree/main/zkchannels-contract
[1]:https://github.com/boltlabs-inc/tezos-contract/tree/optimize-merch-ps-pubkey/zkchannels-contract
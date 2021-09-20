# Optimized contract benchmark comparison

This table compares the costs of two versions of the zkChannels contract. The first is the [current version][0] of the contract, and the second is an [optimized version][1] where the only the hash of the merchant's public keys are stored in the contract. The gas, storage, and total costs (based on testnet) for each entrypoint is listed below.

### Gas and storage comparison
The optimized contract compared to the original contract uses:
- -16.9% less storage and 22.8% less gas for origination. 
- the same storage and 0.7% more gas for custClose.

### Maximum unilateral close fees for customer and merchant
#### Current contract
Customer maximum fee (originate, addCustFunding, custClose, custClaim): 1,744,211 mutez <br>
Merchant maximum fee (expiry, merchClaim): 7,333 mutez
#### Optimized contract
Customer maximum fee (originate, addCustFunding, custClose, custClaim): 1,466,874 mutez <br>
Merchant maximum fee (expiry, merchClaim): 6,100 mutez

## Total cost of each operation
|                 | Original   | Optimized   | diff     |   Percent diff |
|:----------------|:-----------|:------------|:---------|---------------:|
| originate       | 1,711,842  | 1,432,862   | -278,980 |          -16.3 |
| addCustFunding  | 3,068      | 2,454       | -614     |          -20   |
| custClose       | 13,024     | 14,461      | 1,437    |           11   |
| custClaim       | 3,253      | 2,636       | -617     |          -19   |
| expiry          | 4,081      | 3,464       | -617     |          -15.1 |
| merchClaim      | 3,252      | 2,636       | -616     |          -18.9 |
| addMerchFunding | 3,070      | 2,455       | -615     |          -20   |


## Benchmark for each entrypoint
### originate
|                | Original   | Optimized   | diff     |   Percent diff |
|:---------------|:-----------|:------------|:---------|---------------:|
| allocation_fee | 64,250     | 64,250      | 0        |            0   |
| fee            | 9,592      | 7,862       | -1,730   |          -18   |
| gas            | 26,940     | 20,792      | -6,148   |          -22.8 |
| storage_bytes  | 6,552      | 5,443       | -1,109   |          -16.9 |
| storage_cost   | 1,638,000  | 1,360,750   | -277,250 |          -16.9 |
| total_cost     | 1,711,842  | 1,432,862   | -278,980 |          -16.3 |

### addCustFunding
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 3,068      | 2,454       | -614   |          -20   |
| gas           | 27,708     | 21,540      | -6,168 |          -22.3 |
| storage_bytes | 0          | 0           | 0      |          nan   |
| storage_cost  | 0          | 0           | 0      |          nan   |
| total_cost    | 3,068      | 2,454       | -614   |          -20   |

### custClose
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 4,274      | 5,711       | 1,437  |           33.6 |
| gas           | 35,856     | 36,117      | 261    |            0.7 |
| storage_bytes | 35         | 35          | 0      |            0   |
| storage_cost  | 8,750      | 8,750       | 0      |            0   |
| total_cost    | 13,024     | 14,461      | 1,437  |           11   |

### custClaim
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 3,253      | 2,636       | -617   |          -19   |
| gas           | 28,186     | 22,016      | -6,170 |          -21.9 |
| storage_bytes | 0          | 0           | 0      |          nan   |
| storage_cost  | 0          | 0           | 0      |          nan   |
| total_cost    | 3,253      | 2,636       | -617   |          -19   |

### expiry
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 3,081      | 2,464       | -617   |          -20   |
| gas           | 27,922     | 21,752      | -6,170 |          -22.1 |
| storage_bytes | 4          | 4           | 0      |            0   |
| storage_cost  | 1,000      | 1,000       | 0      |            0   |
| total_cost    | 4,081      | 3,464       | -617   |          -15.1 |

### merchClaim
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 3,252      | 2,636       | -616   |          -18.9 |
| gas           | 28,172     | 22,003      | -6,169 |          -21.9 |
| storage_bytes | 0          | 0           | 0      |          nan   |
| storage_cost  | 0          | 0           | 0      |          nan   |
| total_cost    | 3,252      | 2,636       | -616   |          -18.9 |

### addMerchFunding
|               | Original   | Optimized   | diff   |   Percent diff |
|:--------------|:-----------|:------------|:-------|---------------:|
| fee           | 3,070      | 2,455       | -615   |          -20   |
| gas           | 27,710     | 21,543      | -6,167 |          -22.3 |
| storage_bytes | 0          | 0           | 0      |          nan   |
| storage_cost  | 0          | 0           | 0      |          nan   |
| total_cost    | 3,070      | 2,455       | -615   |          -20   |

[0]:https://github.com/boltlabs-inc/tezos-contract/tree/main/zkchannels-contract
[1]:https://github.com/boltlabs-inc/tezos-contract/tree/optimize-merch-ps-pubkey/zkchannels-contract
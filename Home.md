## Welcome to the tezos-contract wiki!

Here we have some documentation around the design and usage of the zkChannels smart contract used on Tezos.

### Smart contract design overview
The [zkChannels smart contract design](zkChannels-smart-contract-design.md) document gives a high level overview of how the contract operates.

### Contract origination and entrypoint formatting

[Contract operations](tezos-zkchannel-operations.md) contains a detailed breakdown of how to interact with the contract, including origination and calling each entrypoint. 

### Gas and storage usage

For benchmarks on the gas and storage usage based on edo2net, [click here](zkchannel_operation_fees.md). 
The Edo2net tests can be run on testnet using the [pytezos tests](https://github.com/boltlabs-inc/tezos-contract/tree/main/pytezos-tests).

### zkChannel contract optimizations
The [zkChannel contract optimizations](https://github.com/boltlabs-inc/tezos-contract/wiki/zkChannel-contract-optimizations) document gives a description of how the contract can be optimized for future.

### Further reading

- Introducing zkChannels on Tezos [blog post](https://medium.com/boltlabs/introducing-zkchannels-on-tezos-c365830b9efd)

- zkChannels on Tezos [specification](https://github.com/boltlabs-inc/zkchannels-spec/blob/main/tezos/0-overview-and-index.md)
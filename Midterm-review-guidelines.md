The midterm will cover all topics covered in class prior to the midterm. These include:

* Bitcoin and Nakamoto consensus
* * Design of Bitcoin style consensus, design of the Bitcoin network, sybil-resistance, etc. (I.e., read the Nakamoto paper!)
* * The P2P network (see reading)
* * How do things like the heaviest chain rule work, and what happens in the event of an accidental fork
* * Basic cryptography notions, hashing and proof-of-work
* * Attacks on Bitcoin consensus (e.g., 51%, selfish mining attacks), and optimizations: ASIC-Boost

* Bitcoin transaction mechanics
* * Digital signing and Bitcoin addresses
* * The UTXO set, transaction scripts and how transactions are processed, the Merkle tree
* * Other Bitcoin details, like how scripts can implement (unidirectional) payment channels
* * Alternative PoW schemes (Litecoin, etc.)

* Ethereum and smart contracts
* * Overview of what smart contracts are at an abstract level (state machine updates)
* * Overview of the Ethereum transaction model and accounting semantics
* * * Account model of Ethereum, how contract state is stored and updated, how is security maintained
* * * What's in an Ethereum address, what's in an Ethereum transaction
* * * How do inter-contract calls work, virtual transactions, etc.
* * * Gas, limits and gas cost: how transaction fees are calculated and paid.
* * Programmer's view of Ethereum: how a Solidity smart contract works/looks
* * * Basically if you did well in A2 this should work well for you
* * * What are the footguns of Solidity (re-entrancy, etc.) and how do you avoid them
* * Ethereum applications
* * * ERC20 tokens
* * * A few basic DeFi contracts (how AMMs work, how loan platforms might work)

* Privacy
* * What are the privacy limitations of Bitcoin/Ethereum style ledgers
* * What kinds of countermeasures are used *on these ledgers* today and what are their limitations?
* * What are zero-knowledge proofs (at a conceptual level) and what kind of statements can they prove
* * How does one construct a private transaction system using zero-knowledge proofs

* Alternative consensus techniques
* * What is consensus (definitionally) and what are the known limits of classical BFT consensus
* * * At a high level, how do protocols like Tendermint work
* * What is proof-of-stake, proof-of-authority and proof-of-work, and what are the tradeoffs and limitations
* * Overview (not details) of schemes like Ethereum PoS, Avalanche, Algorand's VRF sortition scheme.

* Bridges and oracles, scaling
* * What are the various scaling techiques for Bitcoin and Ethereum
* * * Payment channels (lightning network), Layer 2 rollups (optimistic and ZK) at a high level: how does each work?
* * What are cross-chain bridges and how can they work? How do rollups communicate with a base (Layer 1) chain?
* * What are on-chain oracles (read Chainlink paper) and how can they work, what applications do they support?



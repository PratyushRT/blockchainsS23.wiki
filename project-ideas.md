# Course Project

Following are the tentative project submission milestones:

**Initial project proposal** will be due **Feb 16**. Feedback will be given on the initial proposal by Feb 17, and re-submissions, if required would be due by **Feb 20**.

**Mid-term project** progress due **Mar 28**, feedback by **Apr 5**.

**Final submission** will be due **~May 10**

The project's primary goal is to improve the state of the art in some parts of the blockchain and cryptocurrency space, and we encourage groups to follow this path.
We will also accept projects where the primary contribution is a systematization of existing knowledge, but projects of this sort will need to reach a higher bar for evaluation.
A simple synthesis, just a recreation of other survey papers, a few copy-pasted paragraphs from a collection of papers, etc., will not be accepted.
Survey projects should still contribute some new insight.

For each of the following topics, if the scope is not defined precisely, you should read the papers and systematize the progress in the topic. Any attempts to improve existing work are encouraged and would be greatly valued in general and for grading. We are also attaching resources to help you select topics. The blog posts are a nice first introduction, and the papers are what you should read and aim to improve upon for the project. The list of papers is not exhaustive by any means, you should look at and search for papers online. Feel free to discuss this with us.

Allowed team sizes are 3-4, and smaller and bigger groups are disallowed.

* Detailed analysis of shortcomings/vulnerabilities of existing **payment channels** like Lightning network. Survey of recent proposals that have strong cryptographic guarantees, their potential limitations, and new directions. 
Blogpost: https://en.bitcoin.it/wiki/Payment_channels https://academy.binance.com/en/articles/blockchain-scalability-sidechains-and-payment-channels
Research Papers: 
https://arxiv.org/abs/2002.06564
https://eprint.iacr.org/2017/820.pdf 
https://eprint.iacr.org/2016/701
https://eprint.iacr.org/2020/1613.pdf
https://www.ndss-symposium.org/ndss-paper/anonymous-multi-hop-locks-for-blockchain-scalability-and-interoperability/

* *Mixers* are an early attempt at adding anonymity on top of blockchains. However, recent work has broken older mixers and allowed for the deanonymization of their users. Look at the shortcomings of such mixers, attacks on them, and whether modern mixers are more resilient. Advanced network analysis techniques have also been used to systematically deanonymize addresses. Hence, privacy attacks on popular blockchains are also in scope. Research Papers:
https://eprint.iacr.org/2021/1088
https://petsymposium.org/popets/2022/popets-2022-0091.php
https://arxiv.org/abs/2005.03535
https://arxiv.org/abs/2007.00764

* Improving blockchain scalability through zk rollups: ZK-Rollups are one of the options being developed for layer 2 construction that increases scalability through mass transfer processing rolled into a single transaction. 
Blogpost: https://docs.ethhub.io/ethereum-roadmap/layer-2-scaling/zk-rollups/

* Verifiable random functions, verifiable delay functions, randomness beacons and their applications: Randomness is an essential requirement in blockchains for multiple purposes. Any attacks on randomness can seriously compromise blockchains. Hence, verifiable randomness is a highly desirable functionality.
Blogpost: https://medium.com/algorand/algorand-releases-first-open-source-code-of-verifiable-random-function-93c2960abd61
Research Papers:
https://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Pseudo%20Randomness/Verifiable_Random_Functions.pdf
https://tools.ietf.org/id/draft-irtf-cfrg-vrf-06.html

* An analysis of stablecoins. Possible new results: Methods of analyzing how stablecoin can be achieved, new ways to build algorithmic or collateralized stablecoins. Possible topics to include in a survey: How are stablecoins built? How have they failed? Algorithmic Stablecoins security, vulnerabilities, assumptions, and challenges. 
Blogposts: https://www.coindesk.com/what-are-stablecoins, https://vitalik.eth.limo/general/2022/05/25/stable.html
Research Papers:https://arxiv.org/abs/1910.10098
Protocols: Circle, Celo, Tether, 

* Privacy-preserving Smart-Contracts: These proposals of smart contracts provide privacy of transactions (and other actions on the blockchain) from the public view. How do we build them, and how do they fail?
Research papers: https://ieeexplore.ieee.org/document/7546538

* Secure Bridges. Bridges allow for moving funds from one blockchain to another. They have a fraught history, with many hacks and breakages. Possible new results: security analysis of previously unanalyzed bridges, new methods for constructing bridges. Possible topics to include in a survey: How do we build bridges, and how do they fail? How can we do better?
Resources:
https://eprint.iacr.org/2021/1589
https://rdi.berkeley.edu/zkp/zkBridge/uploads/paper.pdf
https://arxiv.org/pdf/2210.16209.pdf

* MEV (Maximal Extractable Value) refers to miners ordering transactions in the blocks they mine to extract value for themselves. What does the current MEV landscape look like, what risks or benefits does it produce, and how could we *stop* it? Possible new results could be better ways to achieve MEV, new ways of analyzing/modeling MEV, and methods for combatting it. 

* Sharding is a method for scaling blockchains. How does sharding work, how sound is it, and what are the barriers to deploying it?
Blogpost: https://vitalik.ca/general/2021/04/07/sharding.html

* CSR Ceremonies. Some blockchains and applications require a CSR (common reference string) to be generated honestly to preserve security. Many groups have gone about this in different ways.
How did such ceremonies go? What parameters did they use? How long did they take? Can we do them better? Exx: https://ceremony.ethereum.org/

* DeFi is filled with AMMs (Automated Market Makers). Recent work has attempted to make such smart contracts private. How do these implementations work, are they private, and can they be improved?
Research Papers:
https://eprint.iacr.org/2021/743

* The Stellar blockchain and their consensus protocol: https://stellar.org/

* A ZKVM is a virtual machine in which correct execution can be verified using ZK proofs. Dive into how a specific ZKVM implementation (such as MIDEN) works and suggest ways to improve it.
Resources:
https://github.com/0xPolygonMiden/miden-vm
https://hackmd.io/@sin7y/HkIELMUu9

* The Polygon ZKEVM main net is close to launching. Dive into how their ZKEVM works and if it is truly production ready.
Resources: 
https://polygon.technology/solutions/polygon-zkevm/
https://wiki.polygon.technology/docs/zkEVM/introduction/


* IPFS and proof of storage. Dive deep into the solutions, how they work, open problems, and how to improve existing solutions.
Resources:
https://docs.ipfs.tech/
https://golden.com/wiki/Proof-of-storage_(PoS)-MN4DJY3


* The *theoretical* TPS (transactions per second) of a blockchain and the *actual* TPS are often very different. Researchers have recently done work to analyze this gap. What is the *real* TPS of blockchains not studied in their work? https://gramoli.github.io/pubs/Eurosys23-Diablo.pdf

 **The following are crypto-heavy projects, more suitable for someone with relevant background:**

* Use of Threshold Cryptography in Blockchains: Threshold cryptography allows for actions to be taken based on the decision of a minimum threshold of members in a group. For example: in a cryptocurrency wallet controlled by a group of n people, for some threshold t, if more than t-1 people sign a transaction then the tokens can be spent successfully. Look deeper into threshold cryptography literature (as well as multi-signatures) related to blockchains for recent improvements, attacks and challenges. Systematize existing literature and work on ways to solve some of the existing challenges. One interesting project that can be the project's main focus is NuCypher.
Research Papers:
https://ieeexplore.ieee.org/document/9152696
https://eprint.iacr.org/2019/1328
https://eprint.iacr.org/2019/523.pdf
https://eprint.iacr.org/2019/514.pdf 

* Vector commitments, succinct proofs of membership: Vector commitments allow committing to a set of values while hiding them. At the same time proofs of membership can be produced for values in the committed vector. This becomes very useful for cryptocurrencies, for example, you should prove that your token is part of the unspent tokens (UTXO) set. Recent work aims to improve the efficiency of this primitive. 
Blogpost: https://alinush.github.io/2020/11/24/Catalano-Fiore-Vector-Commitments.html
Research Papers: 
https://eprint.iacr.org/2011/495.pdf
https://eprint.iacr.org/2018/1188.pdf
https://eprint.iacr.org/2020/149
https://eprint.iacr.org/2020/419.pdf 

* What sort of trust models have we used for deploying ZK-SNARKS?

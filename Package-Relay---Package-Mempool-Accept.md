# Package Relay + Package Mempool Accept Overview

## Framework / Background

The purpose of the mempool is to store the best candidates for inclusion in a block, i.e., the ones with the highest fees (including fee-bumped ones). Non-mining nodes use the mempool to make block validation faster and to aid transaction relay. If transaction relay and mempool logic are working well, all transactions paying reasonable fees should make it to miners, and all nodes with (even small) mempools should have the transactions that will be in the next blocks.

Currently, we limit the size of our mempool (default 300MB) and only validate transactions one at a time - this creates a limitation in a node's ability to determine which transactions have the highest fees, because a low fee transaction can have a high fee child. (Essentially, CPFP only makes a difference for transactions that make it into a miner's mempool). Increasing the default size is not an option.

"Package Relay" End Goal: we can use package validation to accept a group of transactions that might not all meet our minimum fee requirements with individual base fees, but are attractive as a package. When receiving/sending transactions on the P2P network, we are able to decide and communicate when package validation (rather than individual transaction validation) should be used.

Of course, we want to achieve this without creating new DoS and pinning attack vectors.

## What I'm working on

* [x] [#20833 Package validation for testmempoolaccept](https://github.com/bitcoin/bitcoin/pull/20833)
* [x] [#21800 mempool ancestor/descendant limits for arbitrary packages](https://github.com/bitcoin/bitcoin/pull/21800)
* [ ] [#22674 package mempool submission for 2 gen multi-parent-single-child](https://github.com/bitcoin/bitcoin/pull/22674)
* [ ] [(WIP) #22290 Package Mempool Accept with RBF and CPFP](https://github.com/bitcoin/bitcoin/pull/22290)


## Relevant Links

* [#14895 Package relay design questions](https://github.com/bitcoin/bitcoin/issues/14895)
* [#16401 sdaftuar PoC](https://github.com/bitcoin/bitcoin/pull/16401) + [gist](https://gist.github.com/sdaftuar/8756699bfcad4d3806ba9f3396d4e66a)
* [#19621 ariard PoC](https://github.com/bitcoin/bitcoin/pull/19621)
* [package relay meeting hosted by ariard in l2-onchain-support](https://gist.github.com/ariard/32b51ecceccc5c6f647bae86d083c442#file-l2-onchain-support-meeting2-txt-L57-L72)
* [Package Mempool Accept Description](https://brink.dev/blog/2021/01/21/fellowship-project-package-accept/)
# Defined and Proposed Package Rules

## Defined Rules

Package Rules implemented in master.

(0) Package transactions are not submitted to the mempool: the only code path is through the `testmempoolaccept` RPC. Obviously, this is supposed to be a temporary rule (#20833).

### Static Rules

(1) A package cannot exceed `MAX_PACKAGE_COUNT=25` count and `MAX_PACKAGE_SIZE=101KvB` (#20833).

Rationale: This is already enforced as mempool ancestor/descendant limits. Presumably, transactions in a package are all related (right now this means they have ancestor/descendant relationships), so exceeding this limit would mean that the package can either be split up or it wouldn't pass this mempool policy.

(2) Packages must be topologically sorted: if any dependencies exist between transactions, parents must appear somewhere before children. (#20833)

(3) A package cannot have conflicting transactions, i.e. none of them can spend the same inputs (#20833).

### Mempool Policy Rules

(4) BIP125 RBF is not allowed in packages: package transactions cannot try to replace each other or any transaction in the mempool. (#20833)

(5) When packages are evaluated against ancestor/descendant limts in a test accept, the _union_ of all of their descendants and ancestors is considered. (#21800)

Rationale:  We want to be able to validate multiple transactions on top of the mempool, and not create a DoS vector by not underestimating the transactions' ancestors/descendants, but also avoid expending an unreasonable amount of resources calculating everyone's ancestors and descendants during package validation.

(6) CPFP carve out is not applied to package transactions. It was simply not implemented; it's possible to implement in the future if needed. (#21800)

(7) A package is rejected if any of its transactions are already in the mempool or confirmed - it's considered a "conflict" or "already have." This is simply a limitation; it's lower on my priority list of things to implement. (#20833) (See #22252)

Rationale:  This should be fixed in the future. Theoretically, transactions that are already minable/acceptable on their own don't need to be in packages, but the user/node who broadcasts a package has no control over what will be mined or accepted, and we don't want package relay to require state. We should avoid the possibility of censoring transactions by partially mining/accepting a package.

## Proposed Rules

Package Rules implemented and proposed in open PRs. These would override the above rules where applicable.

### Static Rules

(1) "2 Generation, Multi Parent, 1 Child" aka `IsChildWithParents`: A package must be exactly two generations, and only one transaction is allowed to be the child of another transaction in the package. Combined with the rule of topological sorting, this means the last transaction in the package is the "child" or "sponsor." (#22674)

Rationale: Restricting what packages are allowed at the static checks level greatly helps simplify the logic. Thanks to ariard, I had the opportunity to discuss with some L2 folks on what the minimum requirements could be: t-bast, harding, ariard, and others [suggested that](https://gist.github.com/ariard/32b51ecceccc5c6f647bae86d083c442#file-l2-onchain-support-meeting2-txt-L57-L72) 2 generation, multi parent, 1 child would be a good limit. Initially, I was going to start with 1 parent 1 child, but changed my mind after an offline [discussion](https://github.com/bitcoin/bitcoin/pull/22674#issuecomment-897951289) between TheBlueMatt, sdaftuar, and ariard.

(2) Packages can be submitted to the mempool. Package submission is "atomic," either all of the transactions are accepted or there is no change to the mempool. (Not saying "all or none in mempool" because in the future I hope that we can allow packages that are already partially accepted).

### Mempool Rules

(3) When a package `IsChildWithParents`, we evaluate using each individual transaction's ancestor/descendant limits instead of the union, because we can do this in a not-too-complex way. (#22674)

#### CPFP Rules

(4) To meet the minimum fee requirements of a mempool (maximum of `minRelayTxFee` and mempool minimum fee), the total package (modified) fee is used instead of the individual fee. (#22290)

Rationale: Combined with the `IsChildWithParents` rule, this essentially applies the minimum fee rule to the child's ancestor feerate. It means the package must pay for its bandwidth. It means the parents will meet descendant feerate and not be evicted.

#### RBF Rules

(4) If a package is being submitted to the mempool (not test accept), `IsChildWithParents`, and meets fee requirements, the parents in the transaction can replace-by-fee mempool transactions. The child cannot; any overlapping inputs with mempool transactions are simply considered conflicts.

Rationale: It was determined in the [l2-onchain-support meeting](https://gist.github.com/ariard/32b51ecceccc5c6f647bae86d083c442#file-l2-onchain-support-meeting2-txt-L96-L123) that RBF in packages was necessary to avoid package pinning and proper propagation.

The following RBF rules are analogous to the BIP125 ones and implemented in #22290:

(5) Package RBF Rule #1: all original mempool transactions must signal replaceability. This is identical to BIP125 Rule #1.

(6) Package RBF Rule #2: if a package is trying to replace any mempool transaction(s), none of the parents in the package can add unconfirmed outputs (even if they are not the transactions with conflicting inputs). Note that the child has new unconfirmed outputs because it spends the outputs of its parents.

(7) Package RBF Rule #3: The package must increase the absolute fee of the mempool, i.e. it must have higher absolute fees than the mempool transactions it's replacing. Note that, combined with the [CPFP rule above](#cpfp-rules), this differs from BIP125 Rule #3 - an individual transaction in the package can have lower fees than the transaction(s) it is replacing.

(8) Package RBF Rule #4: The package must pay for its own bandwidth; the feerate must be `incrementalRelayFee` higher than the replaced transactions. Note that, combined with the [CPFP rule above](#cpfp-rules), this differs from BIP125 Rule #4 - an individual transaction in the package can have a lower feerate than the transaction(s) it is replacing.

(9) Package RBF Rule #5: The package cannot replace more than 100 mempool transactions. This is identical to BIP125 Rule #5.


## Open Questions
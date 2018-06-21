As part of our efforts to minimise long-running feature branches that diverge from `master` on `ethereum/go-ethereum` repository, we implement the following GitHub flow:

# Main Ethersphere Branches

* `ethersphere/go-ethereum/master` - tracks `ethereum/go-ethereum/master`
* `ethersphere/go-ethereum/develop` - our main development branch, tracks `ethersphere/go-ethereum/master`

# Branching Guidelines
* All feature branches **must** branch out of `develop`
* All feature branches **must** be merged into `develop`

# PR Guidelines
* All PRs **must** be submitted against the `develop` branch
* All PRs **must** be squashed

# Merging Guidelines:
* No rebasing, no force-push, no squash except for merging PRs
* Pull `ethereum/go-ethereum/master@HEAD` every 1 week and push into `master` _with a merge commit_ 
* Pull `master` into `develop` _with a merge commit_
* Open a weekly/bi-weekly PR from `ethersphere/go-ethereum/develop` into `ethereum/go-ethereum/master` repository with the relevant change-log
* Do not squash when merging into `ethereum/go-ethereum/master`, so that contributors get credited accordingly with their contributions on the main Ethereum repository (if the flow is implemented correctly, we should end up with one commit per one feature branch per contributor)

# Access Control
* `master` is a protected branch: only @gbalint, @zelig and @nonsense have access to push to `master`
* `develop` is a protected branch and cannot be force-pushed into

# Comments

* Balint: "Do not squash when merging into ethereum/go-ethereum/master, so that contributors get credited accordingly with their contributions on the main Ethereum repository (if the flow is implemented correctly, we should end up with one commit per one feature branch per contributor)" This is against the workflow in go-ethereum, PR-s are squashed and merged. But the submitter of the PR will be the author of the commit AFAIK, so in this sense contribution will be credited. >>>> (Elad) in this case the contributors won't be credited, just the person who opened the merge PR. when you merge on ethereum is the merge commit not even an option? >>>> (Balint) The policy in the go-ethereum team is to always squash and merge. This is not a problem for them, because they have separate PR-s for everything, one PR is usually the work of one person. If we will do regular merges from our codebase, those will include totally different projects, so this can be a problem for us.
* Balint: What do we do if contributors submit PR-s directly to `ethereum/master`? >>>> (Elad) No problem at all, it would show up in our repo once we do the weekly pulls from ethereum master to our master and then to our development branch
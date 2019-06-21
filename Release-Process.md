This page describes how we use branches and tags with every new [release](https://github.com/flow-thru/flowthru/releases).

Note: A `major.milestone.minor` versioning scheme is utilized; where `major` signifies a major release, `milestone` signifies the completed milestone number, and `minor` signifies patches.

1. When the milestone is started, a branch is created: milestone/**milestone_duration**.
2. Features will be continuously merged and tested in that branch during the lifespan of the milestone.
3. When the milestone is complete, a release branch is created: release/x.**x**.
4. flowthru will be thoroughly tested from that branch. Any critical issues should have fixed delivered to release/x.x. 
5. When there are no more additional critical issues, a release tag x.x.**0** is created and release/x.x is merged into master and deployed.
6. Any further additions should be from commits on the release/x.x branch and patch versions should be used: x.x.**1**, x.x.**2**, etc.
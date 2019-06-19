This page describes how we use branches and tags with every new [release](https://github.com/flow-thru/flowthru/releases).

### Example

When the milestone is completed, a release branch is created: release/1.10. flowthru will be thoroughly tested from that branch. Any critical issues should have fixed delivered to both master and release/1.10. 

When there are no more additional critical issues, a release tag 1.10.0 is created. Any further additions should be from commits on the release/1.10 branch and patch versions should be used: 1.10.1, 1.10.2, etc.
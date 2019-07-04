## Roadmap
This project has a 6 month high level [Roadmap](https://github.com/flow-thru/flow/wiki/Roadmap) which defines high level features to be addressed in this timeframe.

## Milestones
We will work in bi-monthly iterations on the items on the roadmap. We will begin a [milestone](https://github.com/flow-thru/flowthru/milestones) on a Friday and end on a Friday, meaning that each milestone can have a different duration, depending on how the weeks align.

At the end of each milestone, we want to have a version of flowthru that can be used for production. The work planned during a milestone is captured in the milestone plan (see [Milestone Plans](https://github.com/flow-thru/flowthru/wiki/Milestone-Plans)). Plans consist of prioritized features and bugs to fix.

Features are considered done if:
- The project is able to run locally with the feature
- The test(s) have been implemented for the feature
- The [server build](https://travis-ci.com/flow-thru/flowthru) passes
- Documentation (if needed) has been implemented/updated for the feature

## Inside a Milestone
Work is done in weekly segments:

- **Week 1**
    - Reduce debt introduced in the previous milestone
    - Address critical issues uncovered in the previous milestone
    - Plan the milestone
    - Create milestone branch and develop on milestone branch
- **Week 2, 3, ...**
    - Work according to the milestone plan
- **Final Week Preparation (week before)**
    - Start performing security screening on all potential merges
- **Final Week**
    - Create [release branch](https://github.com/flow-thru/flow/wiki/Release-Process/)
    - Apply finishing touches to release branch
    - Merge release branch to master
    - Update user documentation (if needed)
    - Create release

## Workflow
Our workflow consists of a cycle of creating a milestone branch, developing, testing, and deploying. Please refer to the diagram below.  
  
  
![](https://github.com/flow-thru/back-end-design/blob/master/workflows/flowthru_workflow.png)
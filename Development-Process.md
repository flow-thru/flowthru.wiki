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

## Teams
Development performed on flowthru is split up into 3 different categories: front-end, back-end, and devOps. Upon developing for these categories, it is important to keep security in mind.

In order to organize and to carry out development done in these categories, the flowthru GitHub organization has four teams that manage and oversee development:

#### Front-end
- Manages the client side development of the application
- Designs mockups and wireframes of the application

#### Back-end
- Manages the server side development of the application
- Designs and configures relational and non-relational data store models 

#### DevOps
- Manages servers, development pipelines, and deployment pipelines

#### Security
- Oversees development to ensure a secure and stable application

If you would like to have a managing role, please contact an administrator so discussion regarding the qualifications can take place. Please note that it is not required for one to be in a team in order to contribute. Anyone who has read the [code of conduct](https://github.com/flow-thru/flowthru/blob/master/CODE_OF_CONDUCT.md) and the [contributing](https://github.com/flow-thru/flowthru/blob/master/CONTRIBUTING.md) page is allowed to contribute to the codebase. The formation of these teams is solely for organizational sake.

## Workflow
Our workflow consists of a cycle of creating a milestone branch, developing, testing, and deploying. Please refer to the diagram below.  
  
  
![](https://github.com/flow-thru/back-end-design/blob/master/workflows/flowthru_workflow.png)
## Pinpoint Maps: An Open-Source Web Project
We're developing Pinpoint Maps in a non-traditional way. We're passionate about the mission and believe that the project will bring a positive impact to the world. We decided to make Pinpoint an open-source project, collaboratively built by open source software engineers. 

### How Do We Monitize Pinpoint?
While we would love to see Pinpoint turn into a profitable business, we are an "environment first" group and are focusing environmental impact at the outset. We are actively looking for investors to back the project and we have a few strategies that we believe can make Pinpoint profitable. Alas, like most web start-ups, we need to build up usage before monetization becomes possible.

### What's in it for our contributors?
If we can secure funding, we will be very happy to compensate our contributors. However, we are currently looking for developers who are passionate about the idea and are OK with volunteering their time without any guaranteed income, much like most open source projects. Pinpoint will be a great showcase item on the CV of all our contributors. They will be able to point prospective employers to the project and their direct contributions.

### Development Process
Leo and Jim act as the project team and will translate the project vision into github issues. These issues will be placed in priority order in the Github Kanban board. When a contributor is ready to take on a piece of work, they will:
* Choose the top card in the "ToDo" list
* Move it to the "In Progress" list
* Assign the related Github issue to themselves -- this way we know who took a given task and we don't double up on the work
* Collaborators can create branches right in the project repo or fork the project and create a branch there
* When the collaborator has completed and tested the work, they will submit a pull request (PR)
* The PR should describe the change and what testing was done to validate the feature
* The PR will be tested by another member of the team
* If all is good, the PR will be merged by an administrator
* The related github issue will be automatically closed based on the git commit message and the Kanban card will be moved to done.

### Other Guidelines
* We are striving to make Pinpoint as in line with the 12 Factor app principles as possible. Please read and understand the 12 Factor app (https://12factor.net/)
* PRs with multiple commits will be squash merged to make for one click rollbacks.
* Please keep your PRs as small and concise as possible. We want to test and merge one issue at a time rather than a large composite change to minimize the risk and ease of rolling back breaking changes.
* When committing a fix for a github issue, be sure to use the "fixes" syntax.
 ie. "<your message> Fixes #12" (https://help.github.com/articles/closing-issues-using-keywords/)
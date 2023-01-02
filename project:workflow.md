> **Note**
> This is for now just a proposal and should be decided by all team members

We use an adaption of [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)) with 2-week sprints. [Pair programming](https://en.wikipedia.org/wiki/Pair_programming) is encouraged.

Other methods of [extreme programming](https://en.wikipedia.org/wiki/Extreme_programming) are welcome.
> **Hint**
> Johannes recommends [this podcast about XP](https://cre.fm/cre028-extreme-programming)

The [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)) board is created from the repositories issues and can be found at the [project page](https://github.com/orgs/FormsWizard/projects/1).

The board consists of the following columns. Every issue/card should traverse all of the columns, without skipping any of them.

```mermaid
stateDiagram-v2
    Next: Next (agreed to be worked on soon)
    Todo: Todo (assigned for this sprint)
    Progress: In Progress
    Review: In Review

    Ideas --> Next : Meeting
    Next --> Todo : Sprint meeting
    Todo --> Progress
    Progress --> Review
    Review --> Done : Sprint meeting
```

## Explanation

### Ideas
* **Everyones** ideas/proposals are welcome
* Feel free to create an new Issue, it should automatically be sorted into the `ìdeas` column
* For exanations/notes/links related to the idea: When it's more complex please create a wiki page and link it in the issue.
### Next (agreed to be worked on soon)
* Please don't start working on new ideas (when expecting to get paid for it), before consulting the team
* Once you proposed and discussed your idea in a **meeting** with the other teammates, we decide together if we want implement the suggestion and how it is **prioritized**.
### Todo (assigned for this sprint)
* Every issue should be **assigned** to a (or multiple) developer(s) and it's effort in hours should be **estimated**
* **Approval** should be given with the **consent** of the whole team within a **sprint planning meeting**
* When urgent (e.g. unexpected new dependency which is blocking other planed tasks), approval can be given by the project manager. Other team members should still be informed. This case should stay an exception.
### In Progress
* During a sprint, every developer is free to work independent (when not agreed otherwise) on their assigned Todos.
* If new knowledge reveals that a task requires substantially more time than estimated, a reapproval should be requested from the project manager or the entire team. When considered helpful, other team members should be consulted for finding pragmatic solutions.
### In Review
* Once you finished a task, please move it to `In Review`.
* When you are sure about what you are doing, feel free to push directly to the main branch of the official repo. Please `Rebase and Fast forward` whenever appropriate to prevent unnecessary merge commits.
* Whenever not sure if your changes might interact with another developers code, better open a pull request and ask for a review.
* Reviewing is very welcome to:
  * learning from each other,
  * getting up to date what others are implementing
  * improving the code quality
### Done
* Tasks will be moved to `done` during **sprint meeting**, after the feature was presented to the other team members

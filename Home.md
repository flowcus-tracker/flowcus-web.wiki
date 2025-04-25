# Guidelines
Please follow for better experience.


## Changes

Pushing changes directly to main branch is disabled.

You will have to:
1. Create new branch coming from `main` (see [Branch Naming](https://github.com/flowcus-tracker/flowcus-web/wiki#branch-naming))
2. Work in that branch
3. When you are done with the changes, create a new merge request AKA pull request (main branch <-- your branch) referencing the corresponding issue by the issue number in the description. For example, `Changes for #2`. Provide additional context in case the whole issue/task wasn't resolved in the changes.


## Branch Naming

`type/issuenumber_yyyymmdd_description` 
- **type** -> Use `feature`, `bug`, or `task` depending on the nature of the work 
- **issuenumber** -> The issue you will work on in this branch 
- **yyyymmdd** -> Date of branch creation
- **description** -> A short description of the changes in a few words

Examples:
- `feature/1_20250314_new_page`
- `task/2_20250314_add_timer`
- `bug/2_20250314_bugfix`


## New Branch vs New Pull Request

When you create a branch it is like having a personal opinion.
Once you create a Pull Request you are asking to be judged and accepted.

When creating a Pull Request please give some context about the branch. What are the changes meant to do? If the changes are related to an issue please reference the issue by including `#IssueNumberHere` in description. For example, `Changes for #2`.
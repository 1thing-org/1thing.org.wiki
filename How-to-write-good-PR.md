1 Thing Volunteers work remotely on various projects hosted in GitHub. All code changes need to be created a pull request(PR) and reviewed by a team member, before it can be merged into the main repository.

The following is a list of recommendations to write good PR:
* Have a clear format in PR description:
    * Goal of the PR (problem, bug, feature, etc.). Attach bug id if there is any.
    * Major changes made (high level description)
    * Tests done (attach screen snapshot, RPC request/result, console log, etc.)
* Make PR small. Smaller PR (<200 lines of code) has the following benefits:
    * They are easier to review, therefore easier for reviewers to identify issues
    * Other team members can quickly integrate the newest code, therefore avoid merge conflict and other incompatibilities
    * Avoid breakage of existing features, and easier to troubleshoot and ping point root causes of breakage
    * Easier for developers to plan and track progress of large work
* Do not bundle multiple changes into one PR. Make the PR really focus.
* Do not comment out obsolete code. Remove them directly. They can be recovered later if needed.
* Fix Lint errors, such as unused variable, etc.
* Always format the changed code before creating PR.

## Commits
You should use one commit for every action instead of bulking different changes in one commit.
If you deleted files, added new classes and changed a piece of code, you should put each change into a single commit and provide a commit message matching the action.

## Commit Messages
Commit messages have give a short summery of what you did and have to be labeled with "ADD", "UPDATE", "REMOVE" or "WIP" (= work in progress). If you worked on an issue, reference it in your commit message (#[issue number])
A commit message should look something like this:
ADD: #09 Added new class file

## Functions
Function names start with a small letter and are camel cased. The function name describes exactly what the function does. One function is used for exactly one action. For example, a function named "getFileFromFilesystem" only reads a file from the file system, NOTHING ELSE!

## Variables
Function names start with a small letter and are camel cased. The variable name describes exactly what the variable is used for.

## Issues
Issues are used as an overview of what has to be done and what is already done.
For every "to-do" an issue should be created. If a topic needs multiple different actions to be done/problems to be solved, an issue is to be be created for every single one of them.
The person responsible for solving the issue is to be marked as the issue's assignee.
Issues that are currently being worked on are to be marked with "doing".
Issues that are done are to be marked with "review" and assigned to a different member to countercheck them. Issues marked with "review" should be reviewed and closed if they are implemented correctly or assigned back to the person responsible.
Issues should also be labeled with their type. Bugs should contain the label "bug", issues referring to documentation should contain the label "documentation". The label "enhancement" is used for general issues adressing changes/improvements in the projects workflow.
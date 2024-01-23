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

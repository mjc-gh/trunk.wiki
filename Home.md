Welcome to the trunk wiki!

## Project History

### Initial Prompt

I am building a simple CLI tool for rebasing multiple branches at once. The program will take a file argument where each line is a branch name. The last line in the file is the “base” branch for our trunk and this branch should be based on “main”. Each line above the last line are additional branches that are based upon one another. For example, suppose the file had the following contents:

```
fix/flaky-test-issues
chore/doc-updates
feat/new-thing
```

The “feat/new-thing” branch should be based on main. The “chore/doc-updates” branch is based on “feat/new-thing” and the “fix/flaky-test-issues” branch is based on “chore/doc-updates”.

When the “rebase” command is executed by the CLI  tool we’ll want to rebase each branch, starting with the last branch and file and working our way up to the first line in the file. If the file is empty the program should exit with a non-zero exit code and output a warning. 

The actual “rebase” process should shell out to git and invoke a command like:

```
git rebase --onto [previous-branch] [old-base-commit-hash] [branch]
```

It’s important that we go in order from the last line in the file to the first line and rebase each in order. The “old-base-commit-hash” can be determined using the “git merge-base” command:

```
git merge-base [branch] [previous-branch]
```

Please implement the following:

- The “rebase” command in `cmd/cli/main.go`
- The core logic for this program should exist in `trunk.go`.
  - The CLI tool should operate on a single struct that takes the input file to its New function
  - The struct should provide a Rebase function
    - This function should accept a “dry-run” parameter and only output the changes that would be made
    - Extend the CLI tool to accept a `--dry-run` flag and pass this parameter to the Rebase function
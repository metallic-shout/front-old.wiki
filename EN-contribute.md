## Branch Naming Rules

If making any modifications, prefix `feature/` to the branch name. For example, `feature/make-shout-animation` can be used as a specific example.

## Commit Messages

Keep them concise, clear, and in English. Also, commits should be broken down into the smallest meaningful units. There are no strict guidelines regarding prefix or punctuation placement.

## Pull Requests

Send pull requests to the `dev` branch. They will be reviewed and merged if possible. However, if a preceding pull request has been merged, it's advisable to tidy up the branch structure using rebase.

## Coding Style

Code should adhere to the eslint and prettier configurations of the repository. Additionally, strive for concise and readable code. Pull requests with single-letter variables or similar issues may be rejected. If readability is achieved through comments even if the code itself lacks it, it may be acceptable in some cases.

## Editor

VSCode is recommended, but other editors are acceptable. However, the environment must support eslint, prettier, and TypeScript checks.
# Mise Configuration

## Quality commands

- Check:
  - yarn prettier --check .
  - yarn typecheck
- Unit tests: yarn test

## Cleanup

- `gh pr merge --squash --delete-branch` to squash-merge the branch's pull request and delete the remote branch
- `git switch main` and `git pull --ff-only origin main` to sync main
- `git branch -D <branch>` when the local branch still exists, then `git fetch --prune`
- `claude plugin marketplace update ericvera` then `claude plugin update mise@ericvera` to install the merged version locally

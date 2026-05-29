# `git init` and HEAD

`git init` creates the minimal filesystem structure for a Git repository: the worktree (where versioned files live) and the git directory (`.git`, where Git stores its own data). The standard layout is `worktree/.git`.

## HEAD

HEAD is a file in `.git/` that identifies the current checkout target.

In normal operation, HEAD contains a branch name. That branch contains the most recent commit hash. The resolution chain is:

```
HEAD → refs/heads/main → commit hash
```

When you run `git commit`, only the branch ref changes. HEAD stays pointing to the same branch name. When you create and switch to a new branch, HEAD is updated to point to the new name; both branches may initially reference the same commit, and future commits update only the branch HEAD currently names.

In detached HEAD state, HEAD contains a commit hash directly rather than a branch name. New commits are created, but no branch ref is updated, so those commits become unreachable once you switch away unless you create a branch first.

### Why HEAD exists

HEAD gives Git a target when writing new commits. Without it, Git would not know which reference to update when `git commit` runs. It must be written by `git init` so the first commit has somewhere to land.

HEAD does not store history. It routes commit writes to the correct reference.

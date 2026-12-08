# cmdline

Cleanup local branches in git

```
git for-each-ref --merged=development --format='%(refname:short)' refs/heads | grep -vxE 'main|staging|development|benchmark-data' | xargs -r git branch -d

git worktree prune -v
```

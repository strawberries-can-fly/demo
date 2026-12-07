Setup commands used:

```powershell
git init
git add .
git commit -m "Initial commit"
gh repo create demo --public --source=. --remote=origin --push
```

Note: You can replace `demo` with any repo name you want.

CI (just working from one branch):

```powershell
git add . ; git commit -m "message" ; git push
```

See [V1.md](V1.md) for the branch workflow.

After merging `v1` with `master`, or when `master` changes, check out `master` and pull the new changes. Then repeat the cycle: work on a branch, push, create a merge request, pull again, and continue working.

```powershell
git checkout master
git pull
```
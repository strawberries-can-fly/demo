Setup commands used:

```
git init
git add .
git commit -m "Initial commit"
gh repo create demo --public --source=. --remote=origin --push
```

Note: You can replace `demo` with any repo name you want.

CI (just working from one branch):

```
git add . ; git commit -m "message" ; git push
```

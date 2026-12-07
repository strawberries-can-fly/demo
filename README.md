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



and then after mering the v1 with master , or like when master changer , you checkout to master and then just pull for new changes , and the cycle repeats , you work on branch , you push , mergre request then you pull again then rework 


``
 git checkout master
 git pull
``
**Requirements**

-Git must be installed on machine.
* Windows: https://git-scm.com/download/win
* Linux/HiveOS: ```sudo apt-get install git```

1.) Before running the next commands, it is always advised miner is closed:

```
git stash
git checkout master
git pull
```

It may be prudent to have a github account setup in git:

```
git config --global user.name [username]
git config --global user.email [email]
```

It is always advised to stash your changes prior to switching/pulling a branch, to avoid errors.

As of Next Release (2.1.6)

I am going to start including .git with the release. This will increase the release size, but it will give users the option with commands to switch to a particular development branch via a command, in case you see or I point out a fix was made, and haven't release yet, OR you want to roll back a release, in example you were using a beta version, and would like to go back to the last official version.

**Requirements**

-Git must be installed on machine.
* Windows: https://git-scm.com/download/win
* Linux/HiveOS: ```sudo apt-get install git```

**Activating Git And Updating Repository**

1.) Navigate to the directory SWARM is stored in. (with cmd.exe if using windows).
2.) Run the following commands:

```
git init
git remote update
```

There are three active branches that exist on Repository:

``master`` (the main branch, containing the latest release).
``beta_testing`` (the beta branch, containing the latest beta release).
``alpha_testing`` (my personal development branch all changes hit here first. WARNING: may not be functional at times)

That will initialize your SWARM into a git repository that you can now work with. 

3.) Before running the next commands, it is always advised miner is closed:

```
git stash
git checkout [name of branch]
git pull
```

It is always advised to stash your changes prior to switching/pulling a branch, to avoid errors.

Note: This does not update miners, if you wish miners updated: remove the .\bin folder.

Linux:

```
rm -rf bin
```

Windows:

```
del /Q bin
```

Note: All this can be done remotely in windows through ps command. You would simply add ps in front of each command:

```
ps git stash
ps git pull
```

etc.
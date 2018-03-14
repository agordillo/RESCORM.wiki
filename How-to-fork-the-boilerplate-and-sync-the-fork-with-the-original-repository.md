This guide is based on:
[https://help.github.com/articles/syncing-a-fork](https://help.github.com/articles/syncing-a-fork/) 
and 
[https://help.github.com/articles/configuring-a-remote-for-a-fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/).  
<br>

1. Go to the RESCORM repository https://github.com/agordillo/RESCORM, and fork it with your GitHub user using the web interface.

2. Open a terminal and clone the fork in your working directory.  
```bash
git clone git@github.com:username/RESCORM.git
```

3. Enter in the fork and add a remote pointing to the original RESCORM repository.  
```bash
cd RESCORM/
git remote add upstream https://github.com/agordillo/RESCORM.git
```  

<br>
From now on, the following commands can be executed in order to bring the changes from the official repository to your repository:  <br><br>
  

  
1. Fetch changes from agordillo/RESCORM:  
```bash
git fetch upstream

From https://github.com/agordillo/RESCORM  
[new branch]      master     -> upstream/master  
[new branch]      otherBranch -> upstream/otherBranch
```  
Now, you have all the updates in upstream/#{branchName}.  
The stable version is in **upstream/master**.

2. Go to your local master branch (if you are not)  
```bash
git checkout master
```

3. Finally, merge the changes from upstream/master into your local master branch. This brings your fork's master branch into sync with the upstream repository, without losing your local changes.  
```bash
git merge upstream/master
```
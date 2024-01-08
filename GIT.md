Clone a existing git repository e.g. "git-repo" in local machine:
```
git clone https://github.com/dsahu87/git-repo.git
```
To check the present branch position out of all branches:
```
git branch -a
```  
Switch branch from present branch to "master" branch
```
git checkout master 
```
Commit & Push a changed/edited file into git repo:
step-1: starting git on the current directory
```
git init 
```
step-2: Adding all files in the current directory
```
git add .
```
step-3: commit the file with a comment inside ""
```
git commit -m "updating the main.txt file" 
```
step-4: push all the files into master branch
```
git push origin master
```
To avoid any authentication issue during git push:
```
git remote set-url origin git@github.com:dsahu87/git-repo.git
```


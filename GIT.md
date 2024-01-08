Clone a existing git repository e.g. "git-repo" in local machine:
```
git clone https://github.com/dsahu87/git-repo.git
```
To check the present branch position out of all branches:
```
git branch -a
```  
# switch branch from present branch to "master" branch
```
git checkout master 
```
Commit & Push a changed/edited file into git repo:
```
git init # starting git on the current directory
```
git add . # Adding all files
git commit -m "updating the main.txt file" 
git push origin master

# If any authentication issue arise from the above command:

git remote set-url origin git@github.com:dsahu87/git-repo.git
git push origin master

# switch to other branch, e.g. develop
git checkout develop
ls # see the files in this branch
vi dev.txt # modify dev.txt file
git add .
git commit -m "change dev"
git push origin develop


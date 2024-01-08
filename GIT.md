Clone a existing git repository e.g. "git-repo" in local machine:
```
git clone https://github.com/dsahu87/git-repo.git
```
Check clone directory by the following common commands: 
ls
cd git-repo/
git branch

To check the present branch position out of all branches:
```
git branch -a
```  
# switch branch from present branch to "master" branch
```
git checkout master 
```
vi main.txt # Edit main text file in vi mode

## Now we want to send the changed file in git repo

git init # starting git on the current directory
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


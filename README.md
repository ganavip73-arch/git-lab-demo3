git config --global user.name "Ganaavi P"
git config --global user.email "ganavip73@gmail.com"
cd ..
git clone https://github.com/ganavip73-arch/git-lab-demo1.git
cd git-lab-demo1
git remote -v
git branch -a
git log --oneline
Switched to a new branch 'feature-branch'
[feature-branch xxxxxxx] Add feature.py
 1 file changed, 1 insertion(+)
Switched to branch 'main'
Updating xxxxxxx..yyyyyyy
Fast-forward
 feature.py | 1 +
 1 file changed, 1 insertion(+)
Deleted branch feature-branch (was yyyyyyy).
* yyyyyyy (HEAD -> main) Add feature.py

  

* echo "Local change" >> hello.py
git add hello.py
git commit -m "Local change before rebase"
git fetch origin
git log --oneline main
git log --oneline origin/main
git rebase origin/main
git log --oneline --graph
git push --force-with-lease origin main
Auto-merging config.py
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts and then commit the result.
[main zzzzzzz] Resolve merge conflict



  git switch main
git switch -c branch-a
echo "Version: A" > version.txt
git add version.txt
git commit -m "Set version to A on branch-a"

git switch main
git switch -c branch-b
echo "Version: B" > version.txt
git add version.txt
git commit -m "Set version to B on branch-b"

git switch main
git merge branch-a
git merge branch-b

cat version.txt
echo "Version: A+B merged" > version.txt
git add version.txt
git commit -m "Resolve merge conflict in version.txt"
git log --oneline --graph --all
Successfully rebased and updated refs/heads/rebase-branch.
Updating 94f0661..aaaaaaa
Fast-forward
 hello.py | 1 +
 1 file changed, 1 insertion(+)

 

 cd ~/git-lab-demo1
git remote -v
git log --oneline
git tag v1.0
git tag
git show v1.0
git push origin v1.0

origin  https://github.com/ganavip73-arch/git-lab-demo1.git (fetch)
origin  https://github.com/ganavip73-arch/git-lab-demo1.git (push)
94f0661 (HEAD -> main, origin/main, origin/HEAD) Local change before rebase
1d67853 Update README with remote changes
a420178 Delete dsa
a016892 Add comprehensive Git & GitHub guide
v1.0
commit 94f0661c52369d0aae50fae2f39389388b83979 (HEAD -> main, tag: v1.0, 
origin/main, origin/HEAD)
Author: bhavana <bhavanaparamashivu13@gmail.com>
Date:   Thu Dec 10 17:23:30 2026 +0530
    Local change before rebase
To https://github.com/ganavip73-arch/git-lab-demo1.git
 * [new tag]         v1.0 -> v1.0

   

cd ~/git-lab-demo1
git switch -c bugfix-branch
echo "def subtract(a, b): return a - b" >> hello.py
git add hello.py
git commit -m "Add subtract() function"
git log --oneline -1
git switch main
git cherry-pick <commit-hash>
git log --oneline

echo "temp change" >> hello.py
git add hello.py
git commit -m "Temporary commit to demonstrate reset"
git reset --soft HEAD~1
git status
git reset --mixed HEAD
git status
git reset --hard HEAD
git status

echo "faulty change" >> hello.py
git add hello.py
git commit -m "Introduce a faulty change"
git revert HEAD
git log --oneline --graph


Switched to a new branch 'bugfix-branch'
[bugfix-branch df96ef9] Add subtract() function
 1 file changed, 2 insertions(+), 1 deletion(-)
Switched to branch 'main'
[main d9e2174] Temporary commit to demonstrate reset
 1 file changed, 1 insertion(+)
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
modified:   hello.py
Unstaged changes after reset:
M hello.py
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
modified:   hello.py
HEAD is now at 94f0661 Local change before rebase
nothing to commit, working tree clean
[main 997260e] Introduce a faulty change
 1 file changed, 1 insertion(+)
[main 5b65891] Revert "Introduce a faulty change"
 1 file changed, 1 deletion(-)
* 5b65891 (HEAD -> main) Revert "Introduce a faulty change"
* 997260e Introduce a faulty change
* 94f0661 (tag: v1.0, origin/main, origin/HEAD) Local change before rebase
* 1d67853 Update README with remote changes
* a420178 Delete dsa
* a016892 Add comprehensive Git & GitHub guide


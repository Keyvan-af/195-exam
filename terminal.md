```bash

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git push -u origin --all
info: please complete authentication in your browser...
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 16 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (8/8), 882 bytes | 882.00 KiB/s, done.
Total 8 (delta 1), reused 6 (delta 1), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/Keyvan-af/195-exam
 * [new branch]      feature/loyalty -> feature/loyalty
 * [new branch]      feature/seasonal -> feature/seasonal
 * [new branch]      main -> main
branch 'feature/loyalty' set up to track 'origin/feature/loyalty'.
branch 'feature/seasonal' set up to track 'origin/feature/seasonal'.
branch 'main' set up to track 'origin/main'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git add README.md 

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   README.md


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git commit -m "s<403644195> : edit readme"
[main ccf1973] s<403644195> : edit readme
 1 file changed, 2 insertions(+), 2 deletions(-)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 371 bytes | 371.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/Keyvan-af/195-exam
   0975d8e..ccf1973  main -> main

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git switch -c feature/invoice
Switched to a new branch 'feature/invoice'

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git push 
fatal: The current branch feature/invoice has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/invoice

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git push -u origin --all
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: Create a pull request for 'feature/invoice' on GitHub by visiting:
remote:      https://github.com/Keyvan-af/195-exam/pull/new/feature/invoice
remote: 
To https://github.com/Keyvan-af/195-exam
 * [new branch]      feature/invoice -> feature/invoice
branch 'feature/loyalty' set up to track 'origin/feature/loyalty'.
branch 'feature/seasonal' set up to track 'origin/feature/seasonal'.
branch 'main' set up to track 'origin/main'.
branch 'feature/invoice' set up to track 'origin/feature/invoice'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git status
On branch feature/invoice
Your branch is up to date with 'origin/feature/invoice'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        invoice.py

nothing added to commit but untracked files present (use "git add" to track)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git add invoice.py 

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git commit -m "add invoice file"
[feature/invoice d00a231] add invoice file
 1 file changed, 3 insertions(+)
 create mode 100644 invoice.py

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 335 bytes | 335.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/Keyvan-af/195-exam
   ccf1973..d00a231  feature/invoice -> feature/invoice

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/invoice)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git pull
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 902 bytes | 902.00 KiB/s, done.
From https://github.com/Keyvan-af/195-exam
   ccf1973..b5f03eb  main       -> origin/main
Updating ccf1973..b5f03eb
Fast-forward
 invoice.py | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 invoice.py

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git switch -c feature/change-files
Switched to a new branch 'feature/change-files'

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git status
On branch feature/change-files
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   cart.py

no changes added to commit (use "git add" and/or "git commit -a")

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git add cart.py 

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git commit -m "add new func to cart"
[feature/change-files 259120f] add new func to cart
 1 file changed, 3 insertions(+)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git status
On branch feature/change-files
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   cart.py

no changes added to commit (use "git add" and/or "git commit -a")

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git add cart.py 

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git status
On branch feature/change-files
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   cart.py


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git commit -m "round cheapest price function"
[feature/change-files c8b9506] round cheapest price function
 1 file changed, 1 insertion(+), 1 deletion(-)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git push -u origin --all
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 16 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 641 bytes | 641.00 KiB/s, done.
Total 6 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 2 local objects.
remote: 
remote: Create a pull request for 'feature/change-files' on GitHub by visiting:
remote:      https://github.com/Keyvan-af/195-exam/pull/new/feature/change-files
remote: 
To https://github.com/Keyvan-af/195-exam
 * [new branch]      feature/change-files -> feature/change-files
branch 'feature/invoice' set up to track 'origin/feature/invoice'.
branch 'feature/loyalty' set up to track 'origin/feature/loyalty'.
branch 'feature/seasonal' set up to track 'origin/feature/seasonal'.
branch 'main' set up to track 'origin/main'.
branch 'feature/change-files' set up to track 'origin/feature/change-files'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/change-files)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git merge feature/change-files 
Updating b5f03eb..c8b9506
Fast-forward
 cart.py | 5 ++++-
 1 file changed, 4 insertions(+), 1 deletion(-)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git merge feature/loyalty
Already up to date.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git switch feature/loyalty 
Switched to branch 'feature/loyalty'
Your branch is up to date with 'origin/feature/loyalty'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git pull
Already up to date.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git status
On branch feature/loyalty
Your branch is up to date with 'origin/feature/loyalty'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   cart.py
        modified:   config.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        loyalty.py

no changes added to commit (use "git add" and/or "git commit -a")

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git add .

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git commit -m "update branch"
[feature/loyalty 59e8b63] update branch
 3 files changed, 8 insertions(+), 3 deletions(-)
 create mode 100644 loyalty.py

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git push 
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 16 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 558 bytes | 558.00 KiB/s, done.
Total 5 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/Keyvan-af/195-exam
   0975d8e..59e8b63  feature/loyalty -> feature/loyalty

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/loyalty)
$ git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git merge feature/loyalty 
Auto-merging cart.py
CONFLICT (content): Merge conflict in cart.py
Automatic merge failed; fix conflicts and then commit the result.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
        modified:   config.py
        new file:   loyalty.py

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   cart.py


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git add .

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git commit -m "manage conflict"
[main 69da33c] manage conflict

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git merge feature/loyalty 
Already up to date.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git switch feature/seasonal 
Switched to branch 'feature/seasonal'
Your branch is up to date with 'origin/feature/seasonal'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/seasonal)
$ git status
On branch feature/seasonal
Your branch is up to date with 'origin/feature/seasonal'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   config.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        seasonal.py

no changes added to commit (use "git add" and/or "git commit -a")

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/seasonal)
$ git add .

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/seasonal)
$ git commit -m "upadate branch"
[feature/seasonal 4bed826] upadate branch
 2 files changed, 7 insertions(+), 2 deletions(-)
 create mode 100644 seasonal.py

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (feature/seasonal)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git merge feature/seasonal 
Auto-merging config.py
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts and then commit the result.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git merge feature/seasonal 
error: Merging is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
        new file:   seasonal.py

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   config.py


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git add .

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
        modified:   config.py
        new file:   seasonal.py


S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main|MERGING)
$ git commit -m "correct discount rate"
[main d1bbaba] correct discount rate

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

S7-13@SITE7-13 UCRT64 ~/Desktop/exam-shop (main)
$ 
```
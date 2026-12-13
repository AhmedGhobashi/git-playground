## git bisect

-----------------------

** what it does **
searching about a commit that is making a bug

-----------------------

** when i would use it **
when i wanna find a commit made a bug amongst a lot of edits.. without the need to chech every commit manually

-----------------------

** what i ran to apply this **
# the command number:
 1- 
 $ git log --oneline
 
 2-
 $ git bisect start

 3-
 $ git bisect bad

 4-
 $ git bisect good 9ff9977

 5-
 $ git bisect reset



 

-----------------------

** the result **
# the result number respectfully:
1-
253d247 (HEAD -> main) three
ded569a bug
a4cb9f9 two
9ff9977 one
8c46113 (origin/main) filter repo explained done
fc4711a before using git filter repo just in case .. hehe
93a9902 a file with a deleted history sadly
6adb430 another commit for random text filee in the main branch
70cce72 git grep md file done briefly
ETC

2-
status: waiting for both good and bad commits


3-
status: waiting for good commit(s), bad commit known

4-
Bisecting: 0 revisions left to test after this (roughly 1 step)
[ded569a94bfc0b2f61135d418c5ea647a7548939] bug


5-
Previous HEAD position was ded569a bug
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 4 commits.
  (use "git push" to publish your local commits)


-----------------------
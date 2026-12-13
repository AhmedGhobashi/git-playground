## git fitler repo

-----------------------

** what it does **
rewriting the history safely

-----------------------

** when i would use it **
removing sensitive data from the history...
rewrite a commit message or author
cleanup repo structure


# why that is dangerous on a shared repo?
because it changes the commits hashes.

-----------------------

** what i ran to apply this **
# the command number:
 1- 
 $ git log --all -- folderSecret/secret.txt
 
 2-
 $ git log --all -- git-playgroud/folderSecret/secret.txt
 [note.. i used this command in the clone...]


-----------------------

** the result **
# the result number respectfully:
1-
commit 93a990251b0edf17d06ef1cda72955292a5d9e13 (HEAD -> main)
Author: AhmedGhobashi <ahmed.osamaa200000@gmail.com>
Date:   Sun Dec 13 02:34:16 2026 +0200

    a file with a deleted history sadly

2-



-----------------------
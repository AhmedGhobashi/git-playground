## git blame

-----------------------

** what it does **
a tool/command the last one touched the file and when

-----------------------

** when i would use it **
if i was confused about a specific line/lines added to the repo/file..  imma use this tool to know who and when.
 I will use also a helper command.. -L start,end to limit the files i want to know info about,, instead of printing the whole file lines

-----------------------

** what i ran to apply this **
# the command number:
 1- 
 $ git blame 02-randomTextFileToTestCommands.md

 2-
 $ git blame -L 2,4 02-randomTextFileToTestCommands.md
 


-----------------------

** the result **
# the result number respectfully:
1-
bfb8bd38 (AhmedGhobashi 2026-12-13 01:38:58 +0200 1) Ahmed 
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 2) Ahmed Osama Ghobashi
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 3) Hello, Halo, Salam, Merhaba, Ohaio, Hola, Nihai...idk
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 4) 
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 5) Imma add this file and commit the changes

2-
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 2) Ahmed Osama Ghobashi
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 3) Hello, Halo, Salam, Merhaba, Ohaio, Hola, Nihai...idk
6adb430d (AhmedGhobashi 2026-12-13 02:10:07 +0200 4) 


-----------------------
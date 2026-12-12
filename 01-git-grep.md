## git grep

-----------------------

** what it does **
- a GIT tool that searches through the ((tracked)) files in the repo.

-----------------------

** when i would use it **
- Usually for the easy searching for a word or a string in my repo, I can know the Line number of that string.. I can also know the context aroung this string by the number of lines I want... I can use regular expressions for the advanced search patterns... etc

-----------------------


** what i ran to apply this **

# the command number:
 1- 
 $ git grep "Ahmed"

 2-
 git grep -n "Ahmed"
 
 3-
 $ git grep -n "Ahmed" test/branch
 





-----------------------

** the result **
# the result number respectfully:
1-
01-random-textfile-to-test-commands.md:My name is Ahmed Osama
02-randomTextFileToTestCommands.md:Ahmed 
02-randomTextFileToTestCommands.md:Ahmed Osama 

2- 
01-git-grep.md:20: $ git grep "Ahmed"
01-git-grep.md:23: git grep -n "Ahmed"
01-git-grep.md:31:01-random-textfile-to-test-commands.md:My name is Ahmed Osama
01-git-grep.md:32:02-randomTextFileToTestCommands.md:Ahmed 
01-git-grep.md:33:02-randomTextFileToTestCommands.md:Ahmed Osama 
01-random-textfile-to-test-commands.md:3:My name is Ahmed Osama
02-randomTextFileToTestCommands.md:1:Ahmed 
02-randomTextFileToTestCommands.md:2:Ahmed Osama
(ملحوظة: ظهرت هنا نتائج أكثر لأني أضفت كلمة أحمد عدة مرات هنا في هذا الملف بعدما نفذت الأمر الأول)

3-
test/branch:was-in-the-first-test-branch/01-first-file.md:3:Ahmed
test/branch:was-in-the-first-test-branch/01-first-file.md:6:Ahmed again yeah



-----------------------
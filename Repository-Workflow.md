Follow these steps to update the code in the repository -- with sourcetree directions

* Checkout branch dev  --  sourcetree - doubleclick on branch name
* Pull -  click on pull button
* create a new working branch  -- click on branch button while dev is checked out
* checkout the new working branch  -- automatic on sourcetree
* make and test your changes to the code
* Add/remove files from working to stage  --  click the stage or discard button for each file in the working area or in bash type git add -A
* Commit with clear message -   click commit button and enter message
* checkout dev  --  doubleclick on dev
* pull dev -- click on pull button
* checkout your working branch  -  doubleclick
* rebase any new commits on dev under your commit  -  rightclick on dev branch and chose rebase...
* checkout dev  --  doubleclick
* merge your working branch into dev  -   click merge button
* push dev  -   click push button
* delete your working branch  -  rightclick and choose delete

Follow these steps to deploy the code to the production server:

After every push to dev, please upload the dev branch to the production site.
Copy all files in the app/ folder to the 371/ folder on the JC server.
Change index371.html to index.html in the 371/ folder.
Copy all files in the app/ folder to the 372/ folder on the JC server.
Change index372.html to index.html in the 372/ folder.
Current dev site:

http://student.santarosa.edu/~mathskills/

FTP information:

host: student.santarosa.edu user: mathskills pass: Pom!Bap4Bye
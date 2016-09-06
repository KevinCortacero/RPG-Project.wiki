# HOW TO INSTALL THE PROJECT 
***
### 1) INSTALL ECLIPSE JAVA DEVELOPPERS

Download link (Open it in new page) : <a href="https://eclipse.org/downloads/" target="_blank">Eclipse</a>

If your Java Version is not a nice one, an error message will appear !

Please, see below how to fix it.

***
### 2) CHECK YOUR JAVA VERSION

If you can't run Eclipse Software, you may need to update your Java Version.

Download link (Open it in new page) : <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html" target="_blank">Java</a>

Click on the download button, under "JDK". Then, check the "Accept License Agreement" (choose the newer version) and click on the link corresponding to your Operating System.

Run the binary file.

***
### 3) CREATE A NEW WORKSPACE

Create an empty folder, for example :  
`C:\Users\Twarz\Documents\projects\game-project`.

Create another empty folder inside the first one :  
`.....\game-project\workspace`.

Run Eclipse and choose this workspace. If Eclipse as already a default workspace :  
`File -> Switch Workspace -> Other`

***
### 4) CREATE A NEW GIT REPOSITORY

Create another empty folder next to the workspace :  
`.....\game-project\git-repository`

In Eclipse, right click in the Project Explorer view :  
`New -> Other -> Git -> Git Repository -> [Next >]`

Repository directory : `[Browse...] -> .....\game-project\git-repository`

Click `[Finish]`

***
### 5) FETCH THE PROJECT FROM GITHUB

In Eclipse, right click in the Project Explorer view :  
`Import -> Git -> Projects from Git -> [Next >]`

`Clone URL -> [Next >]`

URL : `https://github.com/Twarz/RPG-Project.git`  
User : your GitHub user name  
Password : your GitHub password  
Check "Store in Secure Store"  
Click `[Next >]`

ONLY CHECK "master" BRANCH, NOT "Master" IF IT EXISTS !!  
Click `[Next >]`

Directory : `[Browse...] -> .....\game-project\git-repository`  
File Name : "Game-Project" (or another if you want)  
Click `[Next >]`

...  
...  
Wait the end of loading  
...  
...  
Check "Import existing Eclipse projects"  
Click `[Next >]`

Click `[Finish]`

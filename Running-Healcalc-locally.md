## Quick guide to run HealCalc locally

1 Clone the Github repository  
2 Download Nodejs  
3 Install Nodejs  
4 Open the Command Line  
5 Run "npm install serv -g"(\*)  
6 Navigate to the repository's directory  
7 Run "npm start"(\*)  
8 Press ctrl-L to launch it in browser as npm offers to do so  
9 This opened "http://localhost:8000/" in my browser, which was the page seen at http://www.healadinne.com/HealCalc/  


#### Some things to note
(*) Npm was added to Window's environment variables during installation automatically, but if npm is not found as a command in your system, prefix the command with the location of the file. For example in Windows the command would be something like this:  
"C:\Program Files\nodejs\npm.cmd" install serv -g


/healcalc.html reflects the page you see on healadinne.com. It is based on a "build" version of the app, which requires that you do "npm run build" (if you change the base html files that is). It accesses the compressed files that reside in the "build" folder.
/index-test.html loads the js files directly, without requiring a build. It is slower to load but directly reflects any changes you have made to the code (which is in the "app" folder).
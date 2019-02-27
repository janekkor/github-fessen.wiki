GitHub Projekt einrichten
(nach YouTube Video: How to Add Eclipse Project To GitHub [https://www.youtube.com/watch?v=LPT7v69guVY])

1. Create GitHub account and SignIn (schon vorhanden)
2. Start a Projekt = Create a repository
3. Start Eclipse
4. Goto Perspective -> Git Reopsitories and click and Add Git Repo
5. Create a project in Eclipse (schon vorhanden)
6. Do a right click on Project>Team>Share>Add to git repo 
7. Commit and Push the project to the repo
8. Commit and Push every change to the repo


Or from the command line

* `git init`
* `git config --global core.excludesFile .gitignore`
* `git add --all`
* `git commit -m "initial commit before first github push"`
* `git remote add origin https://github.com/janekkor/github-fessen.git`
* `git push -u origin master`
command flow <br>
$ git init <br>
$ vim a.txt<br>
$ git add a.txt<br>
$ git commit -m "it's main version"<br>
$ git remote add origin https://github.com/parkgoon/test_gitflow.git<br>
$ git push -u origin master<br>
$ git checkout -b release<br>
$ vim b.txt<br>
$ git add b.txt<br>
$ git commit -m "it's branch version"<br>
$ git push origin release<br>
$ git branch --set-upstream-to origin/release<br>
$ git remote -v<br>
$ git branch<br>


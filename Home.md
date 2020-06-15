command flow
$ git init
$ vim a.txt
$ git add a.txt
$ git commit -m "it's main version"
$ git remote add origin https://github.com/parkgoon/test_gitflow.git
$ git push -u origin master
$ git checkout -b release
$ vim b.txt
$ git add b.txt
$ git commit -m "it's branch version"
$ git push origin release
$ git branch --set-upstream-to origin/release
$ git remote -v
$ git branch


If you followed my log your current state is detached. If you want to push it you need to do something like:

$ git branch -m master master.old
$ git checkout -b master
$ git push --set-upstream origin master:master

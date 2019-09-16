andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ echo bonjour.py
bonjour.py

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ echo 'print("Bonjour")' >> bonjour.py

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git add bonour.py
fatal: pathspec 'bonour.py' did not match any files

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git add bonjour.py
warning: LF will be replaced by CRLF in bonjour.py.
The file will have its original line endings in your working directory.

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git commit -m "first commit"
[master (root-commit) 5d64e10] first commit
 Committer: Giadas Andrés Gonzalez (HES) <andresgo.giadas@hes.adhes.hesge.ch>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

warning: LF will be replaced by CRLF in bonjour.py.
The file will have its original line endings in your working directory.
 1 file changed, 1 insertion(+)
 create mode 100644 bonjour.py

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git push
warning: push.default is unset; its implicit value has changed in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the traditional behavior, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

When push.default is set to 'matching', git will push local branches
to the remote branches that already exist with the same name.

Since Git 2.0, Git defaults to the more conservative 'simple'
behavior, which only pushes the current branch to the corresponding
remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master


andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git push -u origin master
error: unable to read askpass response from 'C:/Program Files/Git/mingw64/libexec/git-core/git-gui--askpass'
Password for 'https://Sempredepor1?@github.com':
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/andresgiadas/intro-python.git/'

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$ git push -u origin master
Counting objects: 3, done.
Writing objects: 100% (3/3), 263 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/andresgiadas/intro-python.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.

andresgo.giadas@HEG-WS-8599 MINGW64 /c/Temp/Intro-git (master)
$

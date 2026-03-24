# My project shv
Git PR turshilt

## code

216-13@216-13 MINGW64 ~ (main)
$ git clone https://github.com/Erdenetsolmon/Soril.git
Cloning into 'Soril'...
warning: You appear to have cloned an empty repository.

216-13@216-13 MINGW64 ~ (main)
$ cd Soril

216-13@216-13 MINGW64 ~/Soril (main)
$ code .

216-13@216-13 MINGW64 ~/Soril (main)
$ echo "# My project shv" > README.md

216-13@216-13 MINGW64 ~/Soril (main)
$ git add .
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it

216-13@216-13 MINGW64 ~/Soril (main)
$ git commit -m "readme add"
[main (root-commit) 76662d3] readme add
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

216-13@216-13 MINGW64 ~/Soril (main)
$ git branch feature-test

216-13@216-13 MINGW64 ~/Soril (main)
$ git checkout feature-test
Switched to branch 'feature-test'

216-13@216-13 MINGW64 ~/Soril (feature-test)
$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it

216-13@216-13 MINGW64 ~/Soril (feature-test)
$ git commit -m "shinechlew"
[feature-test 92765bd] shinechlew
 1 file changed, 1 insertion(+)

216-13@216-13 MINGW64 ~/Soril (feature-test)
$ git push origin feature-test
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (6/6), 469 bytes | 469.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Erdenetsolmon/Soril.git
 * [new branch]      feature-test -> feature-test

216-13@216-13 MINGW64 ~/Soril (feature-test)
$ git checkout main
Switched to branch 'main'
Your branch is based on 'origin/main', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)

216-13@216-13 MINGW64 ~/Soril (main)
$ git push
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'main' on GitHub by visiting:
remote:      https://github.com/Erdenetsolmon/Soril/pull/new/main
remote:
To https://github.com/Erdenetsolmon/Soril.git
 * [new branch]      main -> main

216-13@216-13 MINGW64 ~/Soril (main)
$ git pull origin main
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 904 bytes | 904.00 KiB/s, done.
From https://github.com/Erdenetsolmon/Soril
 * branch            main       -> FETCH_HEAD
   76662d3..6e93a14  main       -> origin/main
Updating 76662d3..6e93a14
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

216-13@216-13 MINGW64 ~/Soril (main)
$ git log --oneline
6e93a14 (HEAD -> main, origin/main) Merge pull request #1 from Erdenetsolmon/feature-test
92765bd (origin/feature-test, feature-test) shinechlew
76662d3 readme add

216-13@216-13 MINGW64 ~/Soril (main)
$

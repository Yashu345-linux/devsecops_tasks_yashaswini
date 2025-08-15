Cloning into 'devsecops_tasks_yashaswini'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

hp@Yashu MINGW64 ~
$ cd devsecops_tasks_yashaswini

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini (main)
$ mkdir 2025-08-04

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini (main)
$ cd 2025-08-04

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ touch task1 task2

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ./

nothing added to commit but untracked files present (use "git add" to track)

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git add .

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   task1
        new file:   task2


hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git commit -m "Intial commit with two task files"
[main c5ccced] Intial commit with two task files
 2 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 2025-08-04/task1
 create mode 100644 2025-08-04/task2

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ echo "This is task1" >>task1

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   task1

no changes added to commit (use "git add" and/or "git commit -a")

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git add .
warning: in the working copy of '2025-08-04/task1', LF will be replaced by CRLF the next time Git touches it

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git commit -m "Updated task1 with the content"
[main 4469357] Updated task1 with the content
 1 file changed, 1 insertion(+)

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git log
commit 446935799aea35641a65da6d83998312c5b3fed2 (HEAD -> main)
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:52:48 2025 +0530

    Updated task1 with the content

commit c5ccced6b187d706c3afa73e52256925fc8c31ac
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:50:40 2025 +0530

    Intial commit with two task files

commit 7640d6986ec54fbb0305fde27bc2fe505897c2da (origin/main, origin/HEAD)
Author: Yashaswini Gowda <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:43:05 2025 +0530

    Initial commit

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git show 446935799aea35641a65da6d83998312c5b3fed2
commit 446935799aea35641a65da6d83998312c5b3fed2 (HEAD -> main)
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:52:48 2025 +0530

    Updated task1 with the content

diff --git a/2025-08-04/task1 b/2025-08-04/task1
index e69de29..7bc2fdf 100644
--- a/2025-08-04/task1
+++ b/2025-08-04/task1
@@ -0,0 +1 @@
+This is task1

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push orgin main
fatal: 'orgin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push origin main
ssh: Could not resolve hostname github.com: Name or service not known
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push origin main
ssh: Could not resolve hostname github.com: Name or service not known
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push
ssh: Could not resolve hostname github.com: Name or service not known
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 2 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (8/8), 698 bytes | 139.00 KiB/s, done.
Total 8 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:Yashu345-linux/devsecops_tasks_yashaswini
   7640d69..4469357  main -> main

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ echo "This is content of the task2" >>task2

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   task2

no changes added to commit (use "git add" and/or "git commit -a")

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git add .
warning: in the working copy of '2025-08-04/task2', LF will be replaced by CRLF the next time Git touches it

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git commit -m "Updated content of task2"
[main fa276ce] Updated content of task2
 1 file changed, 1 insertion(+)

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 2 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 391 bytes | 195.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:Yashu345-linux/devsecops_tasks_yashaswini
   4469357..fa276ce  main -> main

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git log
commit fa276cec010167fdacfa35bb87169f2ac8891340 (HEAD -> main, origin/main, origin/HEAD)
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 18:01:07 2025 +0530

    Updated content of task2

commit 446935799aea35641a65da6d83998312c5b3fed2
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:52:48 2025 +0530

    Updated task1 with the content

commit c5ccced6b187d706c3afa73e52256925fc8c31ac
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:50:40 2025 +0530

    Intial commit with two task files

commit 7640d6986ec54fbb0305fde27bc2fe505897c2da
Author: Yashaswini Gowda <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 17:43:05 2025 +0530

    Initial commit

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git show ^C

hp@Yashu MINGW64 ~/devsecops_tasks_yashaswini/2025-08-04 (main)
$ git show  fa276cec010167fdacfa35bb87169f2ac8891340
commit fa276cec010167fdacfa35bb87169f2ac8891340 (HEAD -> main, origin/main, origin/HEAD)
Author: yashu <yashaswinigowda2098@gmail.com>
Date:   Fri Aug 15 18:01:07 2025 +0530

    Updated content of task2

diff --git a/2025-08-04/task2 b/2025-08-04/task2
index e69de29..fe1b55d 100644
--- a/2025-08-04/task2
+++ b/2025-08-04/task2
@@ -0,0 +1 @@
+This is content of the task2

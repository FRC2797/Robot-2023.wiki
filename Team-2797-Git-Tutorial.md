Team 2797: Knight & Nerdy

Git Tutorial

![](./media/git_tutorial_md_images/image7.png){width="4.791666666666667in"
height="4.791666666666667in"}

**[INTRODUCTION]{.underline}**:The objective of this tutorial is to
provide a short overview of basic git operations such as Committing,
Branching, Merging, and Pull Requests. It is not meant to be
comprehensive to cover all corner cases, but can be expanded to
accommodate the workflow of the team.

Prerequisites:

1.  Review of initial Git material on WPI lib site:
    > [[https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html]{.underline}](https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html)

2.  Review the Git cheat sheet to learn some additional commands. There
    > are many cheat sheets out there, below is just one example.

> [[https://about.gitlab.com/images/press/git-cheat-sheet.pdf]{.underline}](https://about.gitlab.com/images/press/git-cheat-sheet.pdf)

3.  Clone the repository you would like to modify

git clone
[[git@github.com:FRC2797/Robot-2023.git]{.underline}](https://github.com/topics/first-robotics-2023)

**[WORKFLOWS]{.underline}**: There are basically two ways to manage the
software projects in GIT: Git flow and GitHub flow. These two flows can
help you manage your project and optimize your entire workflow in the
team. For FRC, we wil focus only on the Git flow since it's the more
simplistic of the two. Once deviation, is that 'Master' will be called
'Main'. Refer to the following for more details:
[[https://www.geeksforgeeks.org/git-flow-vs-github-flow/]{.underline}](https://www.geeksforgeeks.org/git-flow-vs-github-flow/)

![](./media/git_tutorial_md_images/image3.png){width="6.5in" height="3.25in"}

Before making a code change, always ensure that you have the latest main
branch. If you just cloned you do, but if you already cloned and it's
been a while since you fetched and pulled (i.s. Synced up with main),
perform the following

**git fetch \--prune**

Below is an example using "gfp" as an alias

*acampos:\~/FRC/gitspaces/frc-test-i2c (main)\$ gfp*

*From github.com:FRC2797/frc-test-i2c*

*- \[deleted\] (none) -\> origin/feature/add_function1*

*- \[deleted\] (none) -\> origin/frc_2023/feature1/add_capability1*

*remote: Enumerating objects: 23, done.*

*remote: Counting objects: 100% (23/23), done.*

*remote: Compressing objects: 100% (6/6), done.*

*remote: Total 16 (delta 4), reused 14 (delta 4), pack-reused 0*

*Unpacking objects: 100% (16/16), 1.23 KiB \| 1.23 MiB/s, done.*

*d9d27df..9350957 main -\> origin/main*

*acampos:\~/FRC/gitspaces/frc-test-i2c (main)\$ gs*

*On branch main*

***Your branch is behind \'origin/main\' by 2 commits, and can be
fast-forwarded.***

*(use \"git pull\" to update your local branch)*

*nothing to commit, working tree clean*

As you can see your local branch is behind origin/main by 2 commits. To
pull those commits into your local branch, perform the following

**git pull**

Below is an example using "gp" as an alias

*acampos:\~/FRC/gitspaces/frc-test-i2c (main)\$ gp*

*Updating d9d27df..9350957*

*Fast-forward*

*src/main/java/frc/robot/Robot.java \| 8 +++++\-\--*

*1 file changed, 5 insertions(+), 3 deletions(-)*

To see what branches exist in the repo, both local and remote, perform
the following:

**git branch -a**

acampos:\~/FRC/gitspaces/frc-test-i2c (bugfix/corrects_i2c_address)\$
git branch -a

\* bugfix/corrects_i2c_address

feature/add_function1

frc_2023/feature/copy_over_i2c_ex_design_files

frc_2023/feature1/add_capability1

main

remotes/origin/HEAD -\> origin/main

remotes/origin/bugfix/corrects_i2c_address

remotes/origin/frc_2023/feature/copy_over_i2c_ex_design_files

remotes/origin/frc_2023/feature1/add_capability1

remotes/origin/main

To see which files are modified, perform the following:

**git status**

Below is an example using "gs" as an alias

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ gs

On branch feature/add_function1

Your branch is up to date with \'origin/feature/add_function1\'.

Changes not staged for commit:

(use \"git add \<file\>\...\" to update what will be committed)

(use \"git restore \<file\>\...\" to discard changes in working
directory)

modified: src/main/java/frc/robot/Robot.java

no changes added to commit (use \"git add\" and/or \"git commit -a\")

Dropped refs/stash@{0} (8ed7fbed24865afa754540027c94ca3e61bf7165)

To actually see differences between your local changes and the repo,
perform the following:

**git diff**

Below is an example using "gd" as an alias

![](./media/git_tutorial_md_images/image1.jpg){width="6.5in" height="3.486111111111111in"}

**Stage the commit by performing a git add**

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ ga

**Not required but you can perform a git status again to show what's
going to be committed once pushed**

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ gs

On branch feature/add_function1

**Changes to be committed:**

(use \"git restore \--staged \<file\>\...\" to unstage)

modified: src/main/java/frc/robot/Robot.java

Before pushing, create a commit message by performing the following:

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ **git
commit -m \"Sets I2C port to MXP and change address to 5\"**

\[feature/add_function1 3e8d490\] Sets I2C port to MXP and change
address to 5

1 file changed, 3 insertions(+), 2 deletions(-)

Once a commit message has been set, push the changes to the repo by
performing the following:

**git push**

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ git push

If this is a newly created branch, you will get a fatal message below,
because the local branch you created was not pushed to the remote repo
yet.

**fatal: The current branch feature/add_function1 has no upstream
branch.**

To push the current branch and set the remote as upstream, use

git push \--set-upstream origin feature/add_function1

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ **git
push \--set-upstream origin feature/add_function1**

Enumerating objects: 45, done.

Counting objects: 100% (45/45), done.

Delta compression using up to 16 threads

Compressing objects: 100% (36/36), done.

Writing objects: 100% (44/44), 66.21 KiB \| 16.55 MiB/s, done.

Total 44 (delta 6), reused 0 (delta 0)

remote: Resolving deltas: 100% (6/6), done.

remote:

remote: Create a pull request for \'feature/add_function1\' on GitHub by
visiting:

remote:
<https://github.com/FRC2797/frc-test-i2c/pull/new/feature/add_function1>

remote:

To github.com:FRC2797/frc-test-i2c.git

\* \[new branch\] feature/add_function1 -\> feature/add_function1

Branch \'feature/add_function1\' set up to track remote branch
\'feature/add_function1\' from \'origin\'.

After you push, you can see the state of your branch with respect to
where you last branched off of main by performing the following:

**git log**

Below is an example using "gl" as an alias

As you can see there are two commits that are pushed to the
feature/add_function1 branch, and the last commit it is pointing to the
HEAD of the branch.

![](./media/git_tutorial_md_images/image4.jpg){width="6.5in" height="0.7916666666666666in"}

If all changes are completed, and your branch was fully tested and/or
verified, create a Pull Request so your changes can be merged in main.
If at the time you checked out your branch, and someone else has merged
changes into master, you will be out of sync (behind) with master and
potentially have merge conflicts if you and that person modified the
same file. This is where rebasing comes into play

[[https://www.atlassian.com/git/tutorials/merging-vs-rebasing]{.underline}](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

Rebasing, as opposed to using git merge, is preferred, so that a clean,
linear history is kept. Keep in mind unless an interactive rebase
(outside the scope of this tutorial) is used, rebase will step through
every commit and compare against master. Keep this in mind because if
you made multiple commits to the same file, it will compare the commits
in chronological order.

Perform a rebase with master by performing the following:

**git rebase origin/main**

Below is an example where there have been conflicts:

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ git
rebase origin/main

First, rewinding head to replay your work on top of it\...

Applying: Sets I2C port to MXP and change address to 5

Using index info to reconstruct a base tree\...

M src/main/java/frc/robot/Robot.java

Falling back to patching base and 3-way merge\...

Auto-merging src/main/java/frc/robot/Robot.java

CONFLICT (content): Merge conflict in src/main/java/frc/robot/Robot.java

error: Failed to merge in the changes.

Patch failed at 0001 Sets I2C port to MXP and change address to 5

hint: Use \'git am \--show-current-patch\' to see the failed patch

Resolve all conflicts manually, mark them as resolved with

\"git add/rm \<conflicted_files\>\", then run \"git rebase
\--continue\".

You can instead skip this commit: run \"git rebase \--skip\".

To abort and get back to the state before \"git rebase\", run \"git
rebase \--abort\".

acampos:\~/FRC/gitspaces/frc-test-i2c ((no branch, rebasing
feature/add_function1))\$

To resolve conflicts, this can be done in VSCODE or the command line.
VSCODE seems to be the easiest for our purposes.

HEAD indicates what main currently has, and \>\>\>\>\> xxxxx (Incoming
Change) indicates what changes would overwrite the file that is on main

![](./media/git_tutorial_md_images/image6.jpg){width="6.5in" height="2.625in"}

Click on Resolve in Merge Editor. This will show, Current, and Incoming.
In the Incoming pane, there are two options: Accept Incoming and Ignore.
Click Accept Incoming

![](./media/git_tutorial_md_images/image2.jpg){width="6.5in" height="2.6527777777777777in"}

Now the Result pane, shows the results. Click on Complete Merge. This
adds the file to be staged. ![](./media/git_tutorial_md_images/image5.jpg){width="6.5in"
height="2.6944444444444446in"}

In the command line, type git rebase--continue. If there are more
conflicts, resolve them in the same manner as above, if not then you
will see something like below:

![](./media/git_tutorial_md_images/image8.png){width="3.7317705599300086in"
height="2.798827646544182in"}

After your rebase is successful, perform the following:

**git status**

You will see a message like the following:

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ gs

On branch feature/add_function1

Your branch and \'origin/feature/add_function1\' have diverged,

and have 91 and 23 different commits each, respectively.

(use \"git pull\" to merge the remote branch into yours)

**IMPORTANT_STEP!!!**

**DO NOT PERFORM A git pull, instead performing the following:**

**git push -f**

Her is an example:

acampos:\~/FRC/gitspaces/frc-test-i2c (feature/add_function1)\$ git push
-f

Counting objects: 171, done.

Delta compression using up to 20 threads.

Compressing objects: 100% (125/125), done.

Writing objects: 100% (171/171), 40.17 KiB \| 8.03 MiB/s, done.

Total 171 (delta 146), reused 47 (delta 45)

remote: Resolving deltas: 100% (146/146), completed with 31 local
objects.

To github.com:FRC2797/frc-test-i2c.git

\+ 46e1e4bbff\...abb647788c feature/add_function1-\>
feature/add_function1 (forced update)

If you would like to verify that everything went well. Browse to the
repo on github and confirm the file(s) changed and is what you expected.

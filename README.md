PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git init
Initialized empty Git repository in C:/Users/4518.SCHOOLS/Desktop/gamocda 1/.git/
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git config --global user.name "lizi jiqidze"
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status 
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--no-lazy-fetch]
           [--no-optional-locks] [--no-advice] [--bare] [--git-dir=<path>]
           [--work-tree=<path>] [--namespace=<name>] [--config-env=<name>=<envvar>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   restore    Restore working tree files
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   diff       Show changes between commits, commit and working tree, etc
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   backfill   Download missing objects in a partial clone
   branch     List, create, or delete branches
   commit     Record changes to the repository
   history    EXPERIMENTAL: Rewrite history
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   reset      Set `HEAD` or the index to a known state
   switch     Switch branches
   tag        Create, list, delete or verify tags

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
See 'git help git' for an overview of the system.
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git add .
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git commit -m "created index.html and README.md"
[master (root-commit) 6749d52] created index.html and README.md
 Committer: lizi jiqidze <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
 create mode 100644 index.html
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git breanch
git: 'breanch' is not a git command. See 'git --help'.

The most similar command is
        branch
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git branch 
* master
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git remode add origin https://github.com/ljiqidze435-tech/gamocda-1.git
git: 'remode' is not a git command. See 'git --help'.

The most similar command is
        remote
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git remote add origin https://github.com/ljiqidze435-tech/gamocda-1.git 
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git push -u origin master
fatal: User canceled device code authentication
Username for 'https://github.com': 
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git push -u origin master
info: please complete authentication in your browser...
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 246 bytes | 246.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/ljiqidze435-tech/gamocda-1.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git add .
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html

PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git stayus
git: 'stayus' is not a git command. See 'git --help'.

The most similar command is
        status
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git add .
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html

PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git push
Everything up-to-date
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git commit -m "edited index.html :)"                              
[master ee16eb2] edited index.html :)
 Committer: lizi jiqidze <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 16 insertions(+)
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 606 bytes | 606.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/ljiqidze435-tech/gamocda-1.git
   6749d52..ee16eb2  master -> master
PS C:\Users\4518.SCHOOLS\Desktop\gamocda 1> 
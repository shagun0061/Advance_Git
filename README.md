# Git Commands Reference Guide

A comprehensive reference guide to all Git commands with their functionality and usage.

## 📑 Table of Contents

- [Basic Commands](#basic-commands)
- [Branch Management](#branch-management)
- [Commit Operations](#commit-operations)
- [Remote Operations](#remote-operations)
- [File Operations](#file-operations)
- [History & Inspection](#history--inspection)
- [Merge & Rebase](#merge--rebase)
- [Stash Operations](#stash-operations)
- [Configuration & Setup](#configuration--setup)
- [Advanced Operations](#advanced-operations)
- [Utilities & Tools](#utilities--tools)
- [Server & Network](#server--network)
- [Import & Export](#import--export)
- [Maintenance & Cleanup](#maintenance--cleanup)
- [Internal Commands](#internal-commands)

---

## Basic Commands

### `git init`

**Functionality:** Initialize a new Git repository in the current directory. Creates a `.git` directory with all necessary repository files.

**Usage:**

```bash
git init
git init [directory-name]
```

---

### `git clone`

**Functionality:** Clone an existing repository from a remote location (URL, SSH, or local path) into a new directory.

**Usage:**

```bash
git clone <repository-url>
git clone <repository-url> <directory-name>
```

---

### `git add`

**Functionality:** Stage changes in the working directory for the next commit. Can add specific files, directories, or all changes.

**Usage:**

```bash
git add <file>
git add .
git add -A
git add -p  # Interactive staging
```

---

### `git commit`

**Functionality:** Record changes to the repository with a descriptive message. Creates a new commit object.

**Usage:**

```bash
git commit -m "Commit message"
git commit -a -m "Commit message"  # Stage and commit
git commit --amend  # Modify last commit
```

---

### `git status`

**Functionality:** Display the state of the working directory and staging area. Shows which files are modified, staged, or untracked.

**Usage:**

```bash
git status
git status -s  # Short format
git status -u  # Show untracked files
```

---

### `git log`

**Functionality:** Display commit history. Shows commit messages, authors, dates, and commit hashes.

**Usage:**

```bash
git log
git log --oneline
git log --graph --all
git log -p  # Show patches
```

---

### `git diff`

**Functionality:** Show changes between commits, branches, working directory, and staging area.

**Usage:**

```bash
git diff
git diff --staged
git diff <branch1> <branch2>
git diff <commit1> <commit2>
```

---

## Branch Management

### `git branch`

**Functionality:** List, create, or delete branches. Manage branch pointers in the repository.

**Usage:**

```bash
git branch  # List branches
git branch <branch-name>  # Create branch
git branch -d <branch-name>  # Delete branch
git branch -a  # List all branches
```

---

### `git checkout`

**Functionality:** Switch between branches or restore working tree files. Can also create new branches.

**Usage:**

```bash
git checkout <branch-name>
git checkout -b <new-branch>
git checkout <file>  # Restore file
```

---

### `git switch`

**Functionality:** Switch between branches. A newer, more intuitive alternative to `git checkout` for branch switching.

**Usage:**

```bash
git switch <branch-name>
git switch -c <new-branch>  # Create and switch
```

---

### `git merge`

**Functionality:** Combine changes from different branches into the current branch. Integrates commit history.

**Usage:**

```bash
git merge <branch-name>
git merge --no-ff <branch-name>  # No fast-forward
git merge --squash <branch-name>  # Squash commits
```

---

### `git rebase`

**Functionality:** Reapply commits on top of another base tip. Rewrites commit history for a linear project history.

**Usage:**

```bash
git rebase <branch-name>
git rebase -i <commit>  # Interactive rebase
git rebase --abort  # Abort rebase
```

---

### `git cherry-pick`

**Functionality:** Apply changes from specific commits to the current branch. Useful for applying specific commits from other branches.

**Usage:**

```bash
git cherry-pick <commit-hash>
git cherry-pick <commit1> <commit2>
git cherry-pick --abort
```

---

### `git worktree`

**Functionality:** Manage multiple working trees attached to the same repository. Allows working on multiple branches simultaneously.

**Usage:**

```bash
git worktree add <path> <branch>
git worktree list
git worktree remove <path>
```

---

## Commit Operations

### `git commit-tree`

**Functionality:** Create a commit object from a tree object. Low-level command for creating commits.

**Usage:**

```bash
git commit-tree <tree> -m "message"
```

---

### `git commit-graph`

**Functionality:** Write and verify Git commit-graph files. Improves performance of git log and other history queries.

**Usage:**

```bash
git commit-graph write
git commit-graph verify
```

---

### `git reset`

**Functionality:** Reset the current HEAD to a specified state. Can reset staging area and working directory.

**Usage:**

```bash
git reset --soft <commit>  # Keep changes staged
git reset --mixed <commit>  # Unstage changes
git reset --hard <commit>  # Discard all changes
```

---

### `git revert`

**Functionality:** Create a new commit that undoes changes from a previous commit. Safe way to undo changes in shared branches.

**Usage:**

```bash
git revert <commit-hash>
git revert --no-commit <commit-hash>
```

---

### `git restore`

**Functionality:** Restore working tree files or staging area. Modern way to discard changes.

**Usage:**

```bash
git restore <file>
git restore --staged <file>
git restore --source=<commit> <file>
```

---

## Remote Operations

### `git remote`

**Functionality:** Manage remote repository references. Add, remove, or modify remote repositories.

**Usage:**

```bash
git remote -v  # List remotes
git remote add <name> <url>
git remote remove <name>
git remote set-url <name> <url>
```

---

### `git fetch`

**Functionality:** Download objects and refs from a remote repository without merging changes.

**Usage:**

```bash
git fetch
git fetch <remote>
git fetch <remote> <branch>
git fetch --all
```

---

### `git pull`

**Functionality:** Fetch from and integrate with another repository or local branch. Combines `git fetch` and `git merge`.

**Usage:**

```bash
git pull
git pull <remote> <branch>
git pull --rebase  # Use rebase instead of merge
```

---

### `git push`

**Functionality:** Update remote refs along with associated objects. Upload local commits to remote repository.

**Usage:**

```bash
git push
git push <remote> <branch>
git push -u <remote> <branch>  # Set upstream
git push --force  # Force push (use with caution)
```

---

### `git ls-remote`

**Functionality:** List references in a remote repository. Shows branches and tags without cloning.

**Usage:**

```bash
git ls-remote <remote>
git ls-remote --heads <remote>
git ls-remote --tags <remote>
```

---

### `git fetch-pack`

**Functionality:** Receive objects from another repository via Git's native protocol. Low-level fetch operation.

**Usage:**

```bash
git fetch-pack <repository>
```

---

### `git send-pack`

**Functionality:** Push objects to another repository via Git's native protocol. Low-level push operation.

**Usage:**

```bash
git send-pack <repository>
```

---

### `git receive-pack`

**Functionality:** Receive what is pushed into the repository. Invoked by `git send-pack`.

---

### `git upload-pack`

**Functionality:** Send objects packed back to `git fetch-pack`. Invoked by `git fetch-pack`.

---

### `git upload-archive`

**Functionality:** Send archive back to the client. Used by `git archive --remote`.

---

### `git http-backend`

**Functionality:** Server-side implementation of Git-over-HTTP. Handles HTTP requests for Git operations.

---

### `git http-fetch`

**Functionality:** Download from a remote Git repository via HTTP.

**Usage:**

```bash
git http-fetch <url>
```

---

### `git http-push`

**Functionality:** Push objects over HTTP/DAV to another repository.

**Usage:**

```bash
git http-push <url> <ref>
```

---

## File Operations

### `git mv`

**Functionality:** Move or rename files and update the Git index. Tracks file renames.

**Usage:**

```bash
git mv <old-name> <new-name>
git mv <file> <directory>
```

---

### `git rm`

**Functionality:** Remove files from the working tree and staging area. Stages file deletion.

**Usage:**

```bash
git rm <file>
git rm --cached <file>  # Keep file, remove from index
git rm -r <directory>  # Recursive removal
```

---

### `git checkout-index`

**Functionality:** Copy files from the index to the working tree. Restore tracked files.

**Usage:**

```bash
git checkout-index -a  # Checkout all files
git checkout-index <file>
```

---

### `git update-index`

**Functionality:** Register file contents in the working tree to the index. Low-level command for staging.

**Usage:**

```bash
git update-index --add <file>
git update-index --remove <file>
```

---

### `git ls-files`

**Functionality:** Show information about files in the index and working tree.

**Usage:**

```bash
git ls-files
git ls-files --stage
git ls-files --others  # Untracked files
```

---

### `git ls-tree`

**Functionality:** List the contents of a tree object. Show files in a commit or tree.

**Usage:**

```bash
git ls-tree <tree-ish>
git ls-tree -r <tree-ish>  # Recursive
git ls-tree --name-only <tree-ish>
```

---

### `git read-tree`

**Functionality:** Read tree information into the index. Low-level command for merging trees.

**Usage:**

```bash
git read-tree <tree-ish>
git read-tree -m <tree1> <tree2> <tree3>  # Merge
```

---

### `git write-tree`

**Functionality:** Create a tree object from the current index. Low-level command for creating trees.

**Usage:**

```bash
git write-tree
```

---

### `git unpack-file`

**Functionality:** Create a temporary file with a blob's contents. Low-level plumbing command.

**Usage:**

```bash
git unpack-file <blob>
```

---

### `git clean`

**Functionality:** Remove untracked files from the working tree.

**Usage:**

```bash
git clean -f  # Force removal
git clean -fd  # Remove directories
git clean -n  # Dry run
git clean -i  # Interactive
```

---

## History & Inspection

### `git show`

**Functionality:** Show various types of objects (commits, tags, trees, blobs). Display commit details.

**Usage:**

```bash
git show <commit>
git show <tag>
git show <branch>:<file>
```

---

### `git blame`

**Functionality:** Show what revision and author last modified each line of a file. Annotate file with commit information.

**Usage:**

```bash
git blame <file>
git blame -L <start>,<end> <file>  # Line range
git blame -w  # Ignore whitespace
```

---

### `git annotate`

**Functionality:** Annotate file lines with commit information. Similar to `git blame`.

**Usage:**

```bash
git annotate <file>
```

---

### `git whatchanged`

**Functionality:** Show logs with differences each commit introduces. Legacy command similar to `git log`.

**Usage:**

```bash
git whatchanged
git whatchanged <file>
```

---

### `git describe`

**Functionality:** Give an object a human-readable name based on an available ref. Create descriptive names for commits.

**Usage:**

```bash
git describe <commit>
git describe --tags
git describe --always
```

---

### `git name-rev`

**Functionality:** Find symbolic names for given revisions. Convert commit hashes to branch/tag names.

**Usage:**

```bash
git name-rev <commit>
git name-rev --all
```

---

### `git rev-list`

**Functionality:** List commit objects in reverse chronological order. Used internally by many Git commands.

**Usage:**

```bash
git rev-list <commit>
git rev-list --all
git rev-list <branch1>..<branch2>
```

---

### `git rev-parse`

**Functionality:** Pick out and massage parameters for other Git commands. Parse revision names.

**Usage:**

```bash
git rev-parse <ref>
git rev-parse --abbrev-ref HEAD
git rev-parse --show-toplevel
```

---

### `git show-branch`

**Functionality:** Show branches and their commits. Display branch relationships.

**Usage:**

```bash
git show-branch
git show-branch --all
```

---

### `git show-ref`

**Functionality:** List references in a local repository. Show branches and tags.

**Usage:**

```bash
git show-ref
git show-ref --heads
git show-ref --tags
```

---

### `git shortlog`

**Functionality:** Summarize git log output. Group commits by author.

**Usage:**

```bash
git shortlog
git shortlog -sn  # Summary with counts
git shortlog -e  # Show email
```

---

### `git count-objects`

**Functionality:** Count unpacked number of objects and their disk consumption. Repository statistics.

**Usage:**

```bash
git count-objects
git count-objects -v  # Verbose
```

---

## Merge & Rebase

### `git merge-base`

**Functionality:** Find as good common ancestors as possible for a merge. Find common ancestor of commits.

**Usage:**

```bash
git merge-base <commit1> <commit2>
git merge-base --all <commit1> <commit2>
```

---

### `git merge-file`

**Functionality:** Run a three-way file merge. Merge three versions of a file.

**Usage:**

```bash
git merge-file <current> <base> <other>
```

---

### `git merge-index`

**Functionality:** Run a merge for files needing merging. Low-level merge helper.

**Usage:**

```bash
git merge-index <merge-program>
```

---

### `git merge-one-file`

**Functionality:** Standard helper program to use with `git merge-index`.

---

### `git merge-tree`

**Functionality:** Show three-way merge without touching the index. Preview merge results.

**Usage:**

```bash
git merge-tree <base-tree> <branch1> <branch2>
```

---

### `git mergetool`

**Functionality:** Run merge conflict resolution tools. Open configured merge tool.

**Usage:**

```bash
git mergetool
git mergetool --tool=<tool>
```

---

### `git difftool`

**Functionality:** Show changes using external diff tools. Open configured diff tool.

**Usage:**

```bash
git difftool
git difftool <commit1> <commit2>
```

---

### `git rerere`

**Functionality:** Reuse recorded resolution of conflicted merges. Remember conflict resolutions.

**Usage:**

```bash
git rerere
git rerere diff
git rerere forget <path>
```

---

### `git fmt-merge-msg`

**Functionality:** Produce a merge commit message. Generate merge message from branch names.

**Usage:**

```bash
git fmt-merge-msg
```

---

### `git range-diff`

**Functionality:** Compare two commit ranges. Show differences between versions of patch series.

**Usage:**

```bash
git range-diff <base> <rev1> <rev2>
```

---

### `git replay`

**Functionality:** Replay commits onto a new base. Experimental command for replaying commits.

**Usage:**

```bash
git replay <base> <tip>
```

---

### `git cherry`

**Functionality:** Find commits yet to be applied to upstream. Find unpushed commits.

**Usage:**

```bash
git cherry <upstream> <head>
git cherry -v  # Verbose
```

---

## Stash Operations

### `git stash`

**Functionality:** Stash changes in a dirty working directory. Temporarily save uncommitted changes.

**Usage:**

```bash
git stash
git stash save "message"
git stash list
git stash apply
git stash pop
git stash drop
```

---

## Configuration & Setup

### `git config`

**Functionality:** Get and set repository or global options. Configure Git settings.

**Usage:**

```bash
git config --global user.name "Name"
git config --global user.email "email@example.com"
git config --list
git config <key>
git config <key> <value>
```

---

### `git help`

**Functionality:** Display help information about Git commands. Show command documentation.

**Usage:**

```bash
git help <command>
git help --all
git help -a
```

---

### `git version`

**Functionality:** Display Git version information.

**Usage:**

```bash
git version
```

---

### `git var`

**Functionality:** Show a Git logical variable. Display Git internal variables.

**Usage:**

```bash
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

---

### `git credential`

**Functionality:** Retrieve and store user credentials. Manage authentication.

**Usage:**

```bash
git credential fill
git credential approve
git credential reject
```

---

### `git credential-cache`

**Functionality:** Helper to temporarily store passwords in memory. Cache credentials.

**Usage:**

```bash
git credential-cache <action>
```

---

### `git credential-store`

**Functionality:** Helper to store credentials on disk. Store credentials permanently.

---

### `git hook`

**Functionality:** Run git hooks. Execute hook scripts manually.

**Usage:**

```bash
git hook run <hook-name>
```

---

## Advanced Operations

### `git bisect`

**Functionality:** Use binary search to find the commit that introduced a bug. Systematic debugging tool.

**Usage:**

```bash
git bisect start
git bisect bad
git bisect good <commit>
git bisect reset
```

---

### `git filter-branch`

**Functionality:** Rewrite branches to filter or modify history. Rewrite Git history (use with caution).

**Usage:**

```bash
git filter-branch --tree-filter <command>
git filter-branch --env-filter <command>
```

---

### `git sparse-checkout`

**Functionality:** Initialize and modify the sparse-checkout configuration. Work with partial checkouts.

**Usage:**

```bash
git sparse-checkout init
git sparse-checkout set <path>
git sparse-checkout list
```

---

### `git submodule`

**Functionality:** Initialize, update, or inspect submodules. Manage Git submodules.

**Usage:**

```bash
git submodule add <url> <path>
git submodule update
git submodule init
git submodule status
```

---

### `git replace`

**Functionality:** Create, list, delete refs to replace objects. Replace objects without rewriting history.

**Usage:**

```bash
git replace <old-object> <new-object>
git replace --list
git replace --delete <object>
```

---

### `git notes`

**Functionality:** Add or inspect object notes. Add notes to commits.

**Usage:**

```bash
git notes add -m "note"
git notes show <commit>
git notes list
```

---

### `git tag`

**Functionality:** Create, list, delete or verify tags. Manage version tags.

**Usage:**

```bash
git tag <tagname>
git tag -a <tagname> -m "message"
git tag -l
git tag -d <tagname>
```

---

### `git reflog`

**Functionality:** Manage reflog information. Show reference log history.

**Usage:**

```bash
git reflog
git reflog show <branch>
git reflog expire
```

---

### `git refs`

**Functionality:** List references. Low-level command for listing refs.

---

## Utilities & Tools

### `git grep`

**Functionality:** Print lines matching a pattern. Search repository content.

**Usage:**

```bash
git grep <pattern>
git grep -n <pattern>  # Show line numbers
git grep -i <pattern>  # Case insensitive
```

---

### `git am`

**Functionality:** Apply a series of patches from a mailbox. Apply patches from email.

**Usage:**

```bash
git am <patch-file>
git am --abort
git am --continue
```

---

### `git apply`

**Functionality:** Apply a patch to files and/or to the index. Apply patch without committing.

**Usage:**

```bash
git apply <patch-file>
git apply --check <patch-file>  # Test apply
git apply --index <patch-file>  # Stage changes
```

---

### `git archive`

**Functionality:** Create an archive of files from a named tree. Export repository as archive.

**Usage:**

```bash
git archive --format=tar --output=archive.tar HEAD
git archive --format=zip HEAD
git archive --remote=<repo> HEAD
```

---

### `git bundle`

**Functionality:** Move objects and refs by archive. Create a bundle file.

**Usage:**

```bash
git bundle create <file> <git-rev-list-args>
git bundle verify <file>
git bundle list-heads <file>
```

---

### `git format-patch`

**Functionality:** Prepare patches for email submission. Create patch files from commits.

**Usage:**

```bash
git format-patch <commit>
git format-patch -n <commit>  # n patches
git format-patch --cover-letter
```

---

### `git send-email`

**Functionality:** Send a collection of patches as emails. Email patch series.

**Usage:**

```bash
git send-email <patch-files>
git send-email --to=<email> <patch>
```

---

### `git request-pull`

**Functionality:** Generate a summary of pending changes. Create pull request summary.

**Usage:**

```bash
git request-pull <start> <url> [<end>]
```

---

### `git patch-id`

**Functionality:** Compute unique ID for a patch. Generate patch identifier.

**Usage:**

```bash
git patch-id < <patch-file>
```

---

### `git mailinfo`

**Functionality:** Extract patch and authorship from a single email message. Parse email patches.

**Usage:**

```bash
git mailinfo <msg> <patch>
```

---

### `git mailsplit`

**Functionality:** Split mbox into a list of files. Split mailbox file.

**Usage:**

```bash
git mailsplit [options] <mbox>
```

---

### `git imap-send`

**Functionality:** Send a collection of patches from stdin to an IMAP folder. Send patches via IMAP.

---

### `git column`

**Functionality:** Display data in columns. Format output in columns.

**Usage:**

```bash
git column --mode=column
```

---

### `git citool`

**Functionality:** Graphical alternative to git-commit. Launch GUI commit tool.

**Usage:**

```bash
git citool
```

---

### `git gui`

**Functionality:** A portable graphical interface to Git. Launch Git GUI.

**Usage:**

```bash
git gui
```

---

### `git gitk`

**Functionality:** The Git repository browser. Visualize Git history.

**Usage:**

```bash
git gitk
git gitk --all
```

---

### `git gitweb`

**Functionality:** Git web interface (web frontend to Git repositories). Launch GitWeb.

**Usage:**

```bash
git instaweb --gitweb
```

---

### `git instaweb`

**Functionality:** Instant web-based repository browser. Start a web server for browsing repository.

**Usage:**

```bash
git instaweb --start
git instaweb --stop
```

---

### `git diagnose`

**Functionality:** Generate a zip archive of diagnostic information. Collect diagnostic data.

**Usage:**

```bash
git diagnose
```

---

### `git bugreport`

**Functionality:** Collect information for user to file a bug report. Generate bug report.

**Usage:**

```bash
git bugreport
```

---

## Server & Network

### `git daemon`

**Functionality:** A really simple server for Git repositories. Run Git server daemon.

**Usage:**

```bash
git daemon --reuseaddr --base-path=<path>
```

---

### `git shell`

**Functionality:** Restricted login shell for Git-only SSH access. Provide Git-only shell access.

---

## Import & Export

### `git fast-export`

**Functionality:** Git data exporter. Export Git repository data.

**Usage:**

```bash
git fast-export --all
git fast-export <rev-list-opts>
```

---

### `git fast-import`

**Functionality:** Backend for fast Git data importers. Import Git repository data.

**Usage:**

```bash
git fast-import < <fast-export-output>
```

---

### `git cvsexportcommit`

**Functionality:** Export a single commit to a CVS checkout. Export Git commit to CVS.

**Usage:**

```bash
git cvsexportcommit -w <cvs-checkout> <commit>
```

---

### `git cvsimport`

**Functionality:** Salvage your data out of a CVS repository. Import CVS repository to Git.

**Usage:**

```bash
git cvsimport -d <cvsroot> <module>
```

---

### `git cvsserver`

**Functionality:** A CVS server emulator for Git. Provide CVS server interface.

---

### `git p4`

**Functionality:** Import from and submit to Perforce repositories. Interact with Perforce.

**Usage:**

```bash
git p4 clone <p4-depot-path>
git p4 submit
```

---

### `git svn`

**Functionality:** Bidirectional operation between a Subversion repository and Git. Interact with Subversion.

**Usage:**

```bash
git svn clone <svn-url>
git svn fetch
git svn dcommit
```

---

### `git quiltimport`

**Functionality:** Applies a quilt patchset onto the current branch. Import quilt patches.

**Usage:**

```bash
git quiltimport <patches-directory>
```

---

### `git archimport`

**Functionality:** Import an Arch repository into Git. Import GNU Arch repositories.

**Usage:**

```bash
git archimport <archive>
```

---

## Maintenance & Cleanup

### `git gc`

**Functionality:** Cleanup unnecessary files and optimize the local repository. Garbage collect repository.

**Usage:**

```bash
git gc
git gc --aggressive
git gc --auto
```

---

### `git prune`

**Functionality:** Prune all unreachable objects from the object database. Remove unreachable objects.

**Usage:**

```bash
git prune
git prune --expire <time>
```

---

### `git prune-packed`

**Functionality:** Remove extra objects that are already in pack files. Clean up redundant packed objects.

**Usage:**

```bash
git prune-packed
```

---

### `git repack`

**Functionality:** Pack unpacked objects in a repository. Create pack files.

**Usage:**

```bash
git repack -a
git repack -ad  # Delete redundant packs
```

---

### `git pack-objects`

**Functionality:** Create a packed archive of objects. Low-level pack creation.

**Usage:**

```bash
git pack-objects <pack-file>
```

---

### `git unpack-objects`

**Functionality:** Unpack objects from a packed archive. Extract objects from pack.

**Usage:**

```bash
git unpack-objects < <pack-file>
```

---

### `git pack-redundant`

**Functionality:** Find redundant pack files. Identify duplicate pack files.

**Usage:**

```bash
git pack-redundant --all
```

---

### `git pack-refs`

**Functionality:** Pack heads and tags for efficient repository access. Pack reference files.

**Usage:**

```bash
git pack-refs --all
```

---

### `git multi-pack-index`

**Functionality:** Write and verify multi-pack-indexes. Manage multi-pack index files.

**Usage:**

```bash
git multi-pack-index write
git multi-pack-index verify
```

---

### `git relink`

**Functionality:** Hardlink common objects in local repositories. Share objects between repositories.

**Usage:**

```bash
git relink <dir1> <dir2>
```

---

### `git maintenance`

**Functionality:** Run tasks to optimize Git repository data. Repository maintenance tasks.

**Usage:**

```bash
git maintenance run
git maintenance start
git maintenance stop
```

---

### `git fsck`

**Functionality:** Verifies the connectivity and validity of objects in the database. File system check.

**Usage:**

```bash
git fsck
git fsck --full
git fsck --unreachable
```

---

## Internal Commands

### `git cat-file`

**Functionality:** Provide content or type and size information for repository objects. Inspect Git objects.

**Usage:**

```bash
git cat-file -t <object>  # Show type
git cat-file -s <object>  # Show size
git cat-file -p <object>  # Show content
```

---

### `git hash-object`

**Functionality:** Compute object ID and optionally creates a blob from a file. Create Git objects.

**Usage:**

```bash
git hash-object <file>
git hash-object -w <file>  # Write object
```

---

### `git mktag`

**Functionality:** Creates a tag object. Create tag object from input.

**Usage:**

```bash
git mktag < <tag-file>
```

---

### `git mktree`

**Functionality:** Build a tree-object from ls-tree formatted text. Create tree object.

**Usage:**

```bash
git mktree
```

---

### `git check-attr`

**Functionality:** Display gitattributes information. Check attribute settings.

**Usage:**

```bash
git check-attr <attr-name> <file>
git check-attr -a <file>  # All attributes
```

---

### `git check-ignore`

**Functionality:** Debug gitignore / exclude files. Check if files are ignored.

**Usage:**

```bash
git check-ignore <file>
git check-ignore -v <file>  # Verbose
```

---

### `git check-mailmap`

**Functionality:** Show canonical names and email addresses of contacts. Check mailmap entries.

**Usage:**

```bash
git check-mailmap <contact>
```

---

### `git check-ref-format`

**Functionality:** Ensures that a reference name is well formed. Validate reference name.

**Usage:**

```bash
git check-ref-format --branch <name>
```

---

### `git update-ref`

**Functionality:** Update the object name stored in a ref safely. Update reference.

**Usage:**

```bash
git update-ref refs/heads/<branch> <commit>
git update-ref -d refs/heads/<branch>  # Delete
```

---

### `git update-server-info`

**Functionality:** Update auxiliary information file to help dumb servers. Update server info.

**Usage:**

```bash
git update-server-info
```

---

### `git verify-commit`

**Functionality:** Check the GPG signature of commits. Verify commit signatures.

**Usage:**

```bash
git verify-commit <commit>
```

---

### `git verify-pack`

**Functionality:** Validate packed Git archive files. Verify pack file integrity.

**Usage:**

```bash
git verify-pack <pack-file>
git verify-pack -v <pack-file>  # Verbose
```

---

### `git verify-tag`

**Functionality:** Check the GPG signature of tags. Verify tag signatures.

**Usage:**

```bash
git verify-tag <tag>
```

---

### `git for-each-ref`

**Functionality:** Output information on each ref. Process all references.

**Usage:**

```bash
git for-each-ref
git for-each-ref --format='%(refname)'
```

---

### `git for-each-repo`

**Functionality:** Run a Git command on a list of repositories. Execute command on multiple repos.

**Usage:**

```bash
git for-each-repo --config=<config> <command>
```

---

### `git get-tar-commit-id`

**Functionality:** Extract commit ID from an archive created using git-archive. Get commit from tar.

**Usage:**

```bash
git get-tar-commit-id < <tar-file>
```

---

### `git show-index`

**Functionality:** Show the contents

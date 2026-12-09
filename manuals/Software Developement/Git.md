# Introduction

- [Homepage](https://git-scm.com/)
- [Documentation](https://git-scm.com/doc)
- [Wikipedia](https://en.wikipedia.org/wiki/Git_(software))

Git is a distributed version control system that allows multiple developers to work on a project simultaneously, track changes, and manage project history efficiently.

Git uses many subcomands for various operations. Some parameters are commonly used across different subcommands (see [reference](https://git-scm.com/docs/git#_options)), such as:

- `-C <path>`: run the command in the specified path instead of the current working directory

# Installation

## Windows
Tested stack (install in this order):

1. Git for Windows
1. KDiff3
1. GitExtensions

### Git for Windows

Git can be bundeled within other software, but it is best to install it separately ([Git for Windows](https://gitforwindows.org/)), because the installer contains a lot of important configuration options, that can have very inconvenient defaults.

Important options, that defaults to inpractical values:

- **default text editor**: defaults to vim
- **default ssh client**: defaults to bundled openssh (part of git bash)
- **context menu integration**: defaults to "Open in Git GUI" and "Open in Git Bash"


### GitExtensions
Most installation settings have good defaults. It is necessary to configure the mergetool to use KDiff3, including the path to the KDiff3 executable. Note that a full path to KDiff3 executable should be specified, instead of adding KDiff3 bin directory to the PATH variable. There are many other executables and libraries that we definitely don't want to add to the PATH variable.



# GitExtensions
GitExtensions is a GUI for Git that can make some operations easier, as diffs and branch structure are more clear when using a GUI.

The tool is intuitive it is only important to **install git first**.


## Limitations
Unfortunatelly, GitExtensions does not support wordwrap in the diff view. There is an [issue](https://github.com/gitextensions/gitextensions/issues/448#event-16669247488) for that (closed, but never resolved).



# Basics
The structure of a single git repository is displayed in the following picture:
![Git Repository Structure](Git%20Scheme.png)

Explanation of the picture:

- The **working tree** or working directory is the directory where the files are stored, typically the root directory of the project where the `.git` directory is located.
- The **index** or staging area is a cache of all changes that are marked (*staged*) for the next commit. To stage a change, we need to call `git add` command. Only files in the index are committed when we call `git commit`.
- The **HEAD** is a pointer to the last commit in the current branch. 

The following scheme shows the operations that can be performed between the working tree, index, HEAD and the remote repository (blue arrows represent the typical workflow):
![Git Operations](Git%20Operations.png)


# Configuration
[git config documentation](https://git-scm.com/docs/git-config)

For configuration, we can use the `git config` command. There are three levels of configuration:

- *system*: the configuration is applied to all users on the system. This configuration is set during the installation of git.
- *global*: the configuration is applied to all repositories of the current user. This configuration is set by the `--global` parameter.
- *local*: the configuration is applied only to the current repository. This configuration is set by the `--local` parameter.

To list the configuration, use the `-l`/`--list` parameter of the `git config` command. To list the configuration for a specific level, use the `--system`, `--global`, `--local` parameters.


To see the default value of a configuration, search in the [git config documentation](https://git-scm.com/docs/git-config#_variables).

The git **local configuration** is stored in the `.gitconfig` file in the user's home directory. It can be edited by editing the file directly, or by calling `git config` command.

To display the **active configuration** in the command line, call:
```bash
git config --list
```

We can also show whether the configuration results from the system, user or local configuration file:
```bash
git config --list --show-origin
```

## Identity
The identity in git is defined by two properties:

- `user.name`: the name of the user
- `user.email`: the email of the user


## Controlling allowed protocols
Git can operate over different protocols:

- `file`: normal file system operations
- `http` or `https`: remote operations over HTTP/HTTPS
- `ssh`: remote operations over SSH
- `git`: remote operations over the Git protocol
- `<external protocol name>:`: remote operations over a custom protocol

In git configuration, this can be controlled using the [`protocol.allow`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-protocolallow) (for all protocols) or [`protocol.<protocol>.allow`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-protocolallow) (for specific protocols) parameters. The values are:

- `always`: allow allways (default for safe protocols: `http`, `https`, `ssh`, `git`)
- `never`: do not allow (default for unsafe protocols: `ext`)
- `user`: protocol is directly usable by the user, but cannot be used by commands that has no user input (e.g., `clone`, `fetch`, `push`, `pull`) (default for `file`)

We can control this also by an environment variable: [`GIT_ALLOW_PROTOCOL=<protocol list>`](https://git-scm.com/docs/git#Documentation/git.txt-GITALLOWPROTOCOL), where `<protocol list>` is a **colon**-separated list of allowed protocols.


## Other Configuration Parameters
[Official documentation](https://git-scm.com/docs/git-config#_variables)

Important parameters:

- [`status.showUntrackedFiles`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-statusshowUntrackedFiles): This has three possible values:
    - `normal` (default): show untracked files and directories on `git status` or `git commit`
    - `no`: do not show untracked files and directories
    - `all`: like `normal`, but also show individual files under untracked directories





# Git over SSH
To use SSH for transfering data to and from the remote repository, the following must be configured:

- the repository origin must be set using the SSH URL of the repository (automatic if we use that URL when cloning)
- If we want to use a private key for authentication, the remote repository server must have the corresponding record in the `.ssh/config` file (see the [SSH manual](../Security.md#setting-up-the-private-key-to-be-used-for-ssh-connection))
- If we use `ssh-add` on Windows, we should setup Git to use the native `ssh` command instead of the bundled one:
    ```bash
    git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
    ```


# Basic commands

## `clone`
[Official documentation](https://git-scm.com/docs/git-clone)

The syntax is: `git clone <url> [<folder>]`


# Basic Tasks

## Rewrite remote with local changes without merging

```bash
git push -f
```

## Go back to branch

```bash
git revert --no-commit 0766c053..HEAD
```

## Untrack files, but not delete them locally:

```bash
git rm --cached <FILEPATH>
```

useful params:

- `-r`: recursive - deletes content of directories
- `-n` dry run


# Branches
Branches are a way to manage parallel development. Each branch has a name and its own history. Typically (but not necessarily) a local branch tracks a remote branch with the same name.

To **list the branches**, we call `git branch`.

To **switch to a branch**, we call `git checkout <branch name>`. For that, the branch must exist locally. If it does not, we need to **create** it first:

- new branch from scratch: `git branch <branch name>`
- new branch from a remote branch: `git checkout --track origin/<REMOTE_BRANCH_NAME>`
    - for this, the local repository needs to know about the remote branch. We may need to first `git fetch` to update the remote branches.

## Renaming a branch
When renaming a branch we need to:

1. rename the branch locally: `git branch -m <old name> <new name>`
1. delete the old branch on the remote and push the new branch: `git push origin :<old name> <new name>`
1. on all machines, change the remote branch to the new one
1. on any other machine, rename the branch locally

Not that if the branch is protected or default, we cannot delete it directly. In that can, we need to remove the protection first, usually using the web interface of the particular remote.


## Moving commits to a new branch
Sometimes, we make changes to the master branch, but then we realize that we should rather move them to a new branch as it is experimental stuff. To do that, 

1. stash uncommitted changes we want in the master branch, if there are any
1. checkout the master branch
1. create a new branch
1. reset hard the master branch to the last commit before the changes were made
1. force push with the `--force-with-lease` parameter to the remote


# Remote Repositories
[Git Basics manual](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

Normally, we have a single remote repository, which is typically called `origin`. In this repository, we share the code with other developers. In this case we don't have to care about the remote repository handling, because the remote is automatically set to the repository we cloned from.

However, sometimes we need to work with multiple remote repositories. In this case, we have to add remotes manually and also specify the remote repository when we push or pull.

To **add a remote**, we call:

```bash
git remote add <remote name> <URL>
```
Where the remote and `<URL>` is is the link we use to clone the repository.

To **list remotes**, we call:

```bash
git remote -v
```

Then we need to specify the remote when we want to use a command that interacts with the remote repository and we want to use a remote other than the default one. For example, to push to a remote repository, instead of just `git push`, we call:

```bash
git push <remote name> <branch name>
```



# Wildcards
Can be used in gitignore and also in some git commands. All described in the [Manual](https://git-scm.com/docs/gitignore#_pattern_format). Useful wildcards:

- `**/` in any directory
- `/**` everything in a directory



# Reverting
When we want to revert  something using git there are multiple options depending on the situation. The commands are:

- [`git checkout`](https://git-scm.com/docs/git-checkout) for overwriting local files with version from a specified tree (also for switching branches) and
- [`git reset`](https://git-scm.com/docs/git-reset) for reverting commits and effectively rewriting the history.
- [`git read-tree`](https://git-scm.com/docs/git-read-tree): similar to checkout, but does not require a cleanup before

The following table shows the differences between the commands:

| Command | revrerts commits | overwrite local changes |  delete files committed after `<commit>` |
| --- | --- | --- | --- |
| `git checkout <commit>` | no | yes | no |
| `git read-tree -m -u <commit>` | no | yes | yes |
| `git reset --soft <commit>` | yes | no | no |
| `git reset --hard <commit>` | yes | yes | yes |

To decide between the commands, the first consideration should be whether we want to preserve the history or not:

- we want to reach a specific state in the history and commit the changes as a new commit -> use `git checkout` or `git read-tree`
- we want to reach a specific state in the history and discard all changes after that point -> use `git reset`

## Keep the history
If we want to keep the history, there are still two options:

- we want to revert the whole working tree and also delete all files that were committed after the specified commit -> use `git read-tree -m -u <commit>`
- we want to revert the whole working tree, but keep all files that were committed after the specified commit -> use `git checkout <commit>`
- we want to revert only some files -> use `git checkout <commit> <filepath>`

### Using `git checkout`
To reset an individual file, call: `git checkout <commit> <filepath>`, to reset all files, call: `git checkout <commit> .`. 

If the `<commit>` parameter is ommited, the local files will be overwritten by the HEAD.  


## Drop the history
Dropping the history can be useful in many cases. For example, we may commit some changes to the master, but then we realize that they belong to a branch. A simple solution is to create a branch, and then reset the master to the previous commit.

Note that if the wrong history was already pushed to the remote, we need to fix the history on the remote as well. This is done by force pushing:

```bash
git push -f
```



# Removing specific files from history
Removing files from history can be done using multiple tools:

1. [bfg repo cleaner](https://rtyley.github.io/bfg-repo-cleaner/) is the simplest tool. It can only select files by filename or size, but that is sufficient in most cases. 
2. [git filter-repo](https://github.com/newren/git-filter-repo/) is a more sophisticated successor to BFG. It can do almost anything possible. Nevertheless, it is less intuitive to operate, and it is harder to analyze its result.
3. The [`filter-branch`](https://git-scm.com/docs/git-filter-branch) command is the original tool for filtering git history. It is slow and problematic, so it should be used only if the above two tools are not available.  

**No matter of the used tool, before you begin:**

1. commit and push from all machines,
2. backup the repository

**Similarly, at the end:**

- **It is important not to merge (branch or conflitcs) that originated before the cleanup** on other machines. Otherwise, the deleted file can be reintroduced to the history.
- Pull on other machines.
- **Add the file to gitignore** so that it wont be commited again

## BFG
With BFG, **only a file with specific filename can be deleted**. It is not possible to use exact file path. To remove file by its name:

1. remove the file locally
2. clone the whole repo again with the `--mirror` option
3. on the mirrored repo, run the cleaner: `bfg --delete-files <FILENAME>`
4. run the git commands that appears at the end of the bfg output
5. run git push


## Git filter-repo
The git filter-repo can be installed using pip: `pip install git-filter-repo`.

To remove file by its path:

1. run the command with the `--dry-run` parameter: `git filter-repo --invert-paths --force --dry-run --path <PATH TO THE FILE TO BE REMOVED>`
2. inspect the changes in `.git/filter-repo` directory:
    - Compare the files in KDiff3
    - To skip the lines starting with `original-oid`:
        1. go to the file selection dialog
        2. click Configure
        3. to the line-matching preprocessor command, add: `sed 's/original-oid .*//'`
        4. click OK
3. run the command without the `--dry-run` parameter
4. force push the comman to the remote `git push origin --force --all`
    - If the push is rejected by the remote hook, the master branch is probably protected. It has to be unprotected first in the repository config.

Appart from exact file path, we can also use:

- glob patterns: `--path-glob <GLOB PATTERN>`
- regex patterns: `--path-regex <REGEX PATTERN>`

[git filter-repo manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html)

[More information on github](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)


## filter-branch

````
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch <FILE>' --prune-empty --tag-name-filter cat -- --all
````

# Merging

Syntax:

```
git merge <params> <commit>
```

Merge can be aborted at any time by calling `git merge --abort`. This resets the state of the repository.

## Resolving Conflicts
Sometimes, the same file is changed on the same line in both branches we are merging. This is called a conflict. In this case, the conflicting content is marked with conflict markers:
```
<<<<<<< HEAD
This is the content of the file in the current branch
=======
This is the content of the file in the branch we are merging
>>>>>>> branch-a
```

We can resolve the conflict manually by editing the file, but more often, we want to use a merge tool. To do that, we can call:
```
git mergetool
```
The mergetool should be first configured, as the default one (vimdiff) is not very user friendly. To configure the mergetool, we edit the git configuration. The appropriate section is `mergetool`. It has a lot of options, but for typical mergetool, is enough to set the name, as the `mergetool` command for that specific merge tool is preconfigured in recent versions of git. Example of the `.gitconfig` file configured for KDiff3:
```
...
[mergetool "kdiff3"]
...
```

[More information on git mergetool](https://git-scm.com/docs/git-mergetool)


### Debugging mergetool
Sometimes, this error can occur after calling `git mergetool`:
```
git-mergetool--lib "command not found"
```
This means that the mergetool is misconfigured. Inspect the `mergetool` section in the `.gitconfig` file to find the error.


## Merging Moved Files

Sometimes, it's necessary to tweak the command to help it locate the moved files. What can help:

- `-X rename-threshold=25`: Changing the threshold is important for languages that changes the file content when moving it with automatic refactoring (especially important for Java files, which usually have tons of imports)
- `-X ignore-space-change`

## Revert merge

```bash
git revert -m 1
```

Note that when the merge is reverted, the changes cannot be merged again, because they predates the revert!

# Update
On windows, run: `git update-git-for-windows`

# Pull Requests
Pull requests are a way to propose changes to the repository. The principle is as follows:

1. Create a branch for the changes
2. Commit the changes to the branch and push it to the remote
3. Create a pull request on the remote, that suggest to merge the branch into the master branch

There are two possible scenarios:

- We have the permission to create a branch in the repository: in this case, we can create the branch directly on the remote
- We do not have the permission to create a branch in the repository: in this case, we have to:
	1. Fork the repository
	2. Clone the fork
	3. Create the branch locally in the fork
	4. Commit and push the changes to the fork
	5. Create a pull request from the fork to the original repository

## Update pull request
If there are changes requested by the reviewer or we just forgot to add something, we can update the pull request by pushing the updates to the PR branch. The pull request will be automatically updated.


# Showing Repository State
Mostly, we use GUI tools to show the state of the repository. However, sometimes we may need to show the state in the command line. The following commands can be useful:

- `git status`: shows the state of the repository
- `git log`: shows the history of the repository
- `git diff`: shows the changes between the working tree and the index
- [`git shortlog`](https://git-scm.com/docs/git-shortlog): shows the commit history in a compact form
- [`git ls-files`](https://git-scm.com/docs/git-ls-files): shows the files in the repository (only tracked files by default)
- [`git blame`](https://git-scm.com/docs/git-blame): shows the author for each line of a specified file

Also, there are some useful external tools that can be used to show the repository state:

- [git-fame](https://github.com/casperdcl/git-fame): shows the authors sorted by the number of lines in the current codebase

## `git log`
The `git log` shows the history of the repository. It is the analogue of the main view in GitExtensions. The most useful parameters are:

- `--oneline`: shows the history in a compact form
- `--graph`: shows the history as a graph
- `--all`: shows the history of all branches, not only the current one
- `--decorate`: shows the names of the branches and tags, not only the commit hashes


## `git shortlog`
[Reference](https://git-scm.com/docs/git-shortlog)

Summarize the git log by grouping the commits by author. Usefull for contributor reports.

Important parameters:

- `-n`, `--numbered`: sort the authors by the number of commits instead of alphabetical order
- `-s`, `--summary`: show only commit counts


## git-fame
[GitHub](https://github.com/casperdcl/git-fame)

Tool to analyze the contribution of the authors to the repository. By default, it shows the authors sorted by the number of lines of code they have authored in the HEAD. Default columns are:

- `loc`: number of lines of code
- `coms`: number of commits
- `fils`: number of files

Important parameters:

- `-e`, `--email`: show the email of the authors instead of the name. It can also help to group contributions of authors who use different names on different machines.
- `--excl <pattern>`: exclude files matching the regex pattern. For multiple exclusions, use a single regex pattern (and use the `|` operator to separate the exclusions). Example: 
    ```bash
    git-fame --excl '.*\.ipynb|SQL/Archive/.*|.*\.osm'
    ```

## Showing files to which a specific author has contributed
There is no dedicated command for this, but we can use a combination of `git ls-files` and `git blame`. In PowerShell, this can be done as follows:

```PowerShell
git ls-files | Where-Object { git blame --line-porcelain HEAD -- $_ | Select-String "^author <AUTHOR NAME>$" -Quiet  }
```



# GitHub

## Creating a GitHub Release
To create a release:

1. In the repository, under the `Releases` heading, click `Create a new release`
1. Click on the `Choose a tag` dropdown
1. Select an existing tag or create a new one by filling the text field with the tag name and clicking `Create new tag` button
1. Fill the `Release title` and `Description` fields
1. Click `Publish release`


## Comparing commits, branches, and tags
[Official documentation](https://docs.github.com/en/pull-requests/how-tos/commit-changes/comparing-commits)

Everything is done on `https://github.com/<OWNER>/<REPOSITORY>/compare`. 

For **branches and tags**, we can use the dropdowns. 

For **commits**, we need to enter the commits manually to url as `https://github.com/<OWNER>/<REPOSITORY>/compare/<COMMIT1>..<COMMIT2>`, where `<COMMIT1>` and `<COMMIT2>` are the six-digit commit hashes.


## Linking a commit or pull request to a specific issue
[Official documentation](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

I most Git cloud apps, we can link a commit or pull request to a specific issue. On Github, we can automate this by adding a speciffic keyword to the commit message. If this keyword is detected on a commit to the default branch (either directly or via a merge), the commit will be linked to the issue. 

The syntax is: `<keyword> #<issue number>`. If the keyword is one of the following, the issue will be closed automatically:

- `close`
- `closes`
- `closed`
- `fix`
- `fixes`
- `fixed`
- `resolve`
- `resolves`
- `resolved`

The case does not matter (e.g., `Closes #123` and `closes #123` are the same). Also, there can be a colon after the keyword, e.g., `closes: #123`.


## Token Authentication
Token authentication is a method to authentication suitable for automation and scripts. It is mainly used for:

- [GitHub CLI](#github-cli)
- [GitHub MCP](../LLM.md#github-mcp)

To authenticate using a token, we first need to **create a token**. The token settings are in `Profile Settings` -> `Developer settings` -> `Personal access tokens`.

Thereare two types of tokens:

- classic tokens: legacy access tokens
- fine-grained tokens: new access tokens with more granular permissions

Unless we need some specific permissions available only in the classic tokens, we should use the fine-grained tokens. This is the only option if we want to limit the scope of the token only to certain repositories.

To know what specific permissions are needed for a particular command, we can

- call the command with the `--help` parameter
- read the documentation of the command
- run the command and read the error message
- ask

Then we can **authenticate using the token**. We can either:

- suply the token to the `gh auth login` command:
    ```PowerShell
	gh auth login -h github.com -p ssh --skip-ssh-key --with-token <TOKEN>
    ```
- or set the environment variable `GH_TOKEN` to the token value and call commands without authentication.


## GitHub CLI
[Official manual](https://cli.github.com/manual/)

Github has a CLI tool that can be used to interact with the repository. The tool can be installed from the [GitHub CLI page](https://cli.github.com/). The main command is `gh`.

Typically, we need to authenticate the tool first by calling [`gh auth login`](https://cli.github.com/manual/gh_auth_login). There are two options for authentication:

- browser authentication (default)
- token authentication: suitable for automation
	- only the old token type can be used, the fine-grained tokens are not supported yet


### Changing privileges for GitHub CLI
[Official manual](https://cli.github.com/manual/gh_auth_refresh)

To change what we can do with the GitHub CLI, we use the `gh auth refresh` command. Typically, it prompts us to authenticate the change and then it updates the privileges accordingly.

Possible actions:

- **Add new privileges**: `gh auth refresh --scopes <comma-separated list of scopes>`
- **Remove privileges**: `gh auth refresh --remove-scopes <comma-separated list of scopes>`
- **Factory reset**: `gh auth refresh --reset-scopes`

### Managing realeases
Required permissions:

- `Read and Write access to code`

To **list** releases, we can call the [`gh release view`](https://cli.github.com/manual/gh_release_view) command.

To **create** a release, we can the [`gh release create`](https://cli.github.com/manual/gh_release_create) command:
```PowerShell
gh release create <TAG> --repo <REPO> --title <TITLE> --generate-notes
```
Here, the `<REPO>` is the full url of the repository, e.g. `git@github.com:F-I-D-O/Future-Config.git`

To **delete** a release, we can call the [`gh release delete`](https://cli.github.com/manual/gh_release_delete) command:
```PowerShell
gh release delete <TAG> --repo <REPO> --cleanup-tag -y
```

### Synchronizing a fork with the original repository
Required permissions:

- `Read and Write access to code`
- `Read and Write access to workflows`

To synchronize a fork with the original repository, we call:

```PowerShell
gh repo sync <repo path> -b <branch name>
```

Here, the `<repo path>` is the path on the `github.com` domain, e.g. `F-I-D-O/Future-Config`. We can skip the `-b <branch name>` parameter if we want to synchronize the default branch.

## Repository Migration

- [Gitlab to GitHub migration tool](https://github.com/piceaTech/node-gitlab-2-github)







# Newlines Handling
By default, git is set up in a way that:

- on Unix, it uses `LF` as the newline character
- on Windows, the index uses `LF`, but the working tree uses `CRLF` as the newline character

This is correct most of the time. However, in some exceptional cases, we may want to use `LF` in the working tree even on Windows. For example, if we mount the Windows repository on a Unix machine, we may want to use `LF`, as Windows handlling of `LF` is much better than Unix handling of `CRLF`.

The related **settings** are:

- `core.eol`: sets line endings for text files in the working tree. Valid values are `lf`, `crlf`, and `native` (default).
    - if `core.autocrlf` is set to `true` or `input`, this setting is ignored.
- `core.autocrlf`: `true` (default on Windows) means `CRLF` line endings in the working tree, but `LF` line endings in the index.
    - it basically set two things at once:
        - the `core.eol` setting is set to `crlf`
        - the text attribut for all files is set to `auto` (autodectect text vs binary files)

Note that if we want to change the working tree line endings, we need to do two things:

- change the `core.eol` and `core.autocrlf` settings
- convert all files' line endings in the working tree (by, e.g., Notepad++)

**Important Warning**: some guides suggest to use [`git add --renormalize .`](https://git-scm.com/docs/git-add#Documentation/git-add.txt---renormalize) after line endings conversion. Despite the name, however, this command does not normalize the line endings according to the `core.eol` setting. It is a very narrow usage for cases where

1. we already added files with wrong line endings to the index
1. after that, we convert the line endings in the working tree
1. now we want to fix the index line endings

However, in the common case, where there are no index changes, but the working tree line endings are still wrong, waiting for manual intervention, we can, by this command, introduce the incorrect line endings to the index.


# Git Large File Storage

- [Homepage](https://git-lfs.github.com/)
- [GitHub documentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)

Git Large File Storage is a system for storing and versioning large files in git repositories. One of the main use cases is to store experiment code and data in one place.

Note that **with publicaly available repository hosting services like GitHub, the git LFS has severe limitations preventing almost any practical use.** (see [limitations](#git-lfs-limitations))

First, **install Git LFS** in the system:

1. Run the installer downloaded from the [homepage](https://git-lfs.github.com/)
1. run `git lfs install` to initialize Git LFS

Then to **use it in the repository**:

1. define for which files Git LFS should be used. For example, by extension:
    - by running `git lfs track "*.png"`
    - directly in the `.gitattributes` file: add the following line: 
        ```
        *.png filter=lfs diff=lfs merge=lfs -text
        ```
1. commit all work except the large files, including the changed `.gitattributes` file where the LFS filters are defined
1. check that the LFS status of the files is correct by running `git lfs ls-files` (optional)
1. And that's it, now it should work. The only problematic part may be a slower  push/pull performance.


Note that **this simple procedure only affects new files**. To affect existing files, we have to distinguish two cases:

- files added in the incorrect (text) mode that are not in the history yet (added, but not commited). These can be fixed by running `add` with the [`--renormalize`](https://git-scm.com/docs/git-add#Documentation/git-add.txt---renormalize) parameter:
    ```bash
    git add . --renormalize
    ```
- files added before the LFS initialization (already in the history). These can be fixed by running with the `migrate` subcommand.

## The `migrate` subcommand
[documentation](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc)

The `migrate` subcommand of the `git lfs` command was introduced to modify history. It has three subcommands:

- `import`: converts files in history to the large file mode
- `export`: converts files in history to the text mode
- `info`: shows the information about the files tracked by LFS
    ```bash
    git lfs migrate import --fixup
    ```

### `migrate import`
This subcommand is used to convert files in history to the large file mode. There are two possible cases:

- we need to convert files that were committed before we start working with the LFS. We need to select such files manually, for example by specifying extensions:
    ```bash
    git lfs migrate import --include "*.png,*.jpg,*.jpeg,*.gif,*.bmp,*.tiff,*.ico,*.webp"
    ```
- we need to convert files that were committed after we start working with the LFS and the correct `.gitattributes` file was already in the history. This is much less likely, but it can happen. In this case, we can run the command with the `--fixup` parameter:
    ```bash
    git lfs migrate import --fixup
    ```



## Git LFS Limitations
When working with git LFS, we need to consider some limitations:

- it slows down the push/pull operations
    - we need to push early, not right before leaving the office
    - the speed can be affected even without any new large files added
- There are further limitations depending on the remote repository hosting service:
    - GitHub:
        - maximum file size of 2GB
        - forks cannot introduce any new large files
        - **Maximum bandwidth per month**: 10GB


# Troubleshooting

## GUI tools show no history, git log results in errors
This may be due to broken refs in `.git/refs/`. Possible errors:

- `your current branch appears to be broken` -> the checked out branch is broken
- `fatal: bad object: <ref>` -> the ref is broken


To fix the issue, we can copy the refs from the `.git/logs/refs/`:

1. find the broken file in `.git/refs/`
2. find the corresponding file in `.git/logs/refs/`
3. copy the hash from the last line, second column and write it to the broken file


## ssh key passphrase is required, despite the ssh key agent is running
This can have multiple reasons. To narrow down the issue, firtst check the ssh command separately.

If the ssh does not require a passphrase, but the git does, check whether git uses the same ssh:

1. open git bash
2. run `where ssh`

The first (and only) path should be the same as the one that you are using with the agent, most likely the OpenSSH from Windows. If the git bash bundeled OpenSSH command is first, it means an incorrect git installation.


# Kdiff3
Kdiff3 is a diff/merge tool.

After installing Kdiff3, we need to integrate it into the git. Typically, we do this:

1. configure the Kdiff3 command:
    ```bash
    git config --global mergetool.kdiff3.cmd '"<PATH TO KDIFF3.EXE>" "$BASE" "$LOCAL" "$REMOTE" -o "$MERGED"'
    ```
1. if we want to set it up as the default mergetool, we can run:
    ```bash
    git config --global merge.tool kdiff3
    ```

## Winget update specifics
The Winget update does not work correctly. Therefore, it is a good idea to update only if necessary.  Then, the procedure is:

1. `winget upgrade KDE.KDiff3 --source winget --uninstall-previous`
1. Restart the computer
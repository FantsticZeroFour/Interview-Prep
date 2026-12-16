# Part 1 --- Git foundations and architecture 

## Q1. What is Git..?

**Answer:**\
Git is a distributed version control system (DVCS). It records changes
to files over time and allows developers to collaborate, compare
versions, create branches, and recover earlier work.

Git is commonly used to version:

-   Application source code
-   Terraform and other Infrastructure as Code
-   Kubernetes manifests and Helm charts
-   Jenkinsfiles and CI/CD definitions
-   Scripts and configuration templates
-   Documentation

**Example:**

``` bash
git init 
git status
git add app.py
git commit -m "Add initial application"
```

**Senior-level explanation:**\
Git is part of the software delivery control system. A commit can be
linked to a pull request, build, test result, artifact, deployment, and
production incident. For traceability, teams should be able to identify
the exact commit and artifact deployed to each environment.

## Q2. What is the difference between Git and GitHub?

  -----------------------------------------------------------------------
  Git                                 GitHub
  ----------------------------------- -----------------------------------
  A version control tool              A platform for hosting Git
                                      repositories

  Runs locally or on servers          Provides hosted collaboration
                                      features

  Tracks commits, branches, and tags  Provides pull requests, reviews,
                                      issues, and automation

  Can work without GitHub             Uses Git repositories underneath
  -----------------------------------------------------------------------

Other hosting platforms include GitLab, Bitbucket, and Azure Repos.

## Q3. What is a distributed version control system?
**Answer:**\
In a distributed version control system, each developer normally has a
local repository containing the project's history. Developers can commit
and inspect history locally without requiring a network connection. They
exchange changes with remote repositories using commands such as
`fetch`, `pull`, and `push`.

**Why is this useful?**

-   Local commits are fast.
-   Developers can work offline.
-   There can be multiple remotes.
-   A local clone contains substantial repository history and can help
    recover work.

## Q4. Explain Git's four working areas.

1.  **Working tree:** Files currently checked out and being edited.
2.  **Staging area (index):** The proposed content for the next commit.
3.  **Local repository:** Commits and Git objects stored locally.
4.  **Remote repository:** A repository hosted elsewhere and shared with
    a team.

Typical flow:

``` text
Working tree --git add--> Staging area
Staging area --git commit--> Local repository
Local repository --git push--> Remote repository
Remote repository --git fetch--> Local remote-tracking references
```

`git add` stages content; it does not send it to GitHub. `git commit`
creates a local commit; it does not automatically push it.

## Q5. What happens internally when you run `git add`?

**Answer:**\
Git records the current content of the selected file in the index
(staging area). The staged snapshot is what the next commit will use. If
you edit the file again after staging it, the new edit is not
automatically staged.

**Demonstration:**

``` bash
echo "version 1" > app.txt
git add app.txt
echo "version 2" > app.txt
git diff
git diff --staged
```

-   `git diff` shows unstaged changes.
-   `git diff --staged` shows staged changes compared with the current
    commit.

## Q6. What is a commit?

**Answer:**\
A commit is a snapshot of the repository's tracked content, together
with metadata such as author, committer, timestamps, message, and parent
commit references.

A commit is identified by a hash (currently typically SHA-1 in many
repositories, with Git also supporting SHA-256 repositories).

``` bash
git add .
git commit -m "Add health check endpoint"
git log --oneline
```

**Good commit-message practices:**

-   Describe the intent, not just the file name.
-   Keep commits focused.
-   Avoid messages such as `changes`, `final`, or `fix`.
-   Link commits to tickets when the team requires it.


## Q7. What is the difference between `git clone` and `git init`?

-   `git init` creates a new Git repository in the current directory.
-   `git clone` copies an existing repository and normally configures
    its source remote as `origin`.

``` bash
mkdir demo && cd demo
git init
```

``` bash
git clone https://github.com/example/project.git
```

## Q8. What is a remote in Git?

**Answer:**\
A remote is a named reference to another Git repository. `origin` is
only a conventional default name; it is not a special requirement.

``` bash
git remote -v
git remote add origin https://github.com/example/project.git
git remote set-url origin git@github.com:example/project.git
```

A team may use additional remotes, for example `upstream` for the
original repository in a fork workflow.

## Q9. What is the difference between `HEAD`, a branch, and a remote-tracking branch?

-   `HEAD` identifies the current checkout, usually the current branch.
-   A local branch such as `main` is a movable reference to a commit.
-   A remote-tracking branch such as `origin/main` records the last
    fetched position of that branch on the remote.

``` bash
git status
git branch -vv
git log --oneline --decorate --all --graph
```

`origin/main` is not automatically updated every time someone pushes to
the server. Run `git fetch` to update remote-tracking references.

## Q10. What is the difference between `git fetch` and `git pull`?

**Answer:**

-   `git fetch` downloads remote objects and updates remote-tracking
    references. It does not integrate the changes into the current
    branch.
-   `git pull` fetches and then integrates the selected remote branch,
    usually by merge or rebase depending on configuration and options.

``` bash
git fetch origin
git log --oneline HEAD..origin/main
git diff HEAD..origin/main
```

After reviewing:

``` bash
git pull --ff-only origin main
```

or, when the team workflow calls for it:

``` bash
git pull --rebase origin main
```

**Senior-level answer:**\
Fetch first when you want to inspect incoming changes before integrating
them. Choose merge, rebase, or fast-forward-only based on team policy.





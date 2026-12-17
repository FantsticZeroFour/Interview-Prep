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

## Q11. What is the difference between `git diff`, `git show`, and `git log`?

-   `git diff`: compares content between working tree, index, commits,
    or branches.
-   `git show`: displays details of a commit or Git object.
-   `git log`: displays commit history.

``` bash
git diff
git diff --staged
git diff main...feature/login
git show <commit-sha>
git log --oneline --decorate --graph --all
```

## Q12. What is `.gitignore`?

**Answer:**\
`.gitignore` specifies intentionally untracked files that Git should
ignore, such as build output, local environment files, caches, and
temporary files.

Example:

``` gitignore
.env
*.log
__pycache__/
.venv/
node_modules/
dist/
```

**Important:** `.gitignore` does not stop tracking a file that is
already tracked. To stop tracking it while keeping the local file:

``` bash
git rm --cached .env
git commit -m "Stop tracking local environment file"
```

Never rely on `.gitignore` as a secret-removal mechanism after a secret
has been committed.

## Q13. What are Git objects?

Git stores repository data as objects. The key object types are:

-   **Blob:** File content.
-   **Tree:** Directory structure and references to blobs or subtrees.
-   **Commit:** A snapshot reference plus metadata and parent commit(s).
-   **Tag object:** Annotated tag metadata pointing to an object.

Useful inspection commands:

``` bash
git cat-file -t <object-sha>
git cat-file -p <object-sha>
git count-objects -v
```

## Q14. What is a fast-forward merge?

A fast-forward occurs when the target branch has not diverged from the
source branch. Git can move the target branch pointer forward without
creating a merge commit.

``` bash
git switch main
git merge --ff-only feature/login
```

`--ff-only` refuses to merge if a fast-forward is not possible.

## Q15. What is a detached HEAD state?

**Answer:**\
A detached HEAD means the checkout points directly to a commit rather
than a local branch. It is useful for inspecting or testing an older
commit. If you make commits and want to keep them, create a branch
before switching away.

``` bash
git switch --detach <commit-sha>
git switch -c investigation/fix
```

------------------------------------------------------------------------

# Part 2 --- Branching, merging, and collaboration

## Q16. What is a Git branch?

**Answer:**\
A branch is a lightweight movable reference to a commit. Branches let
developers work on features, fixes, or releases independently before
integrating changes.

``` bash
git branch
git switch -c feature/payment-api
git switch main
git branch -d feature/payment-api
```

Prefer `git switch` for branch switching and `git restore` for restoring
file content; these commands make intent clearer than the older
overloaded `git checkout`.

## Q17. Explain common branching strategies.

### GitHub Flow

-   Keep a stable main branch.
-   Create short-lived feature branches.
-   Open a pull request.
-   Run checks and review.
-   Merge and deploy.

Useful for teams practising continuous delivery.

### GitFlow

Common branch roles:

-   `main`: production-ready releases.
-   `develop`: integration for the next release.
-   `feature/*`: feature development.
-   `release/*`: release stabilization.
-   `hotfix/*`: urgent production fixes.

It can help teams with scheduled releases and multiple supported
versions, but it adds branch-management overhead.

### Trunk-Based Development

-   Developers integrate small changes frequently into a shared trunk.
-   Feature branches, if used, are short-lived.
-   Automated tests and feature flags help keep trunk releasable.

Useful for high-frequency delivery when engineering practices support
it.

**Senior-level answer:**\
There is no universally best strategy. Select one based on release
cadence, team size, compliance, supported product versions, and
deployment architecture. Avoid creating permanent environment branches
simply because there are Dev, QA, staging, and production environments.

## Q18. What is a merge conflict?

**Answer:**\
A merge conflict occurs when Git cannot automatically combine changes.
This often happens when branches modify overlapping lines, rename or
delete the same file, or make incompatible structural changes.

Conflict markers may look like:

``` text
<<<<<<< HEAD
database: mysql
=======
database: postgres
>>>>>>> feature/database-change
```

Resolve the file by deciding the correct final content, remove markers,
test, then stage and complete the merge:

``` bash
git status
# Edit the conflicted file
git add application.yaml
git merge --continue
```

For a normal merge, `git commit` may be used to complete the merge after
staging, depending on the operation and Git version. To abandon the
merge:

``` bash
git merge --abort
```

**Senior-level point:**\
Do not automatically choose "ours" or "theirs." Understand the intended
behaviour and test the combined change.

## Q19. What is the difference between merge and rebase?

**Merge:**

-   Combines histories.
-   Preserves the existing branch topology.
-   May create a merge commit.
-   Does not rewrite the commits being merged.

``` bash
git switch main
git merge feature/login
```

**Rebase:**

-   Replays commits on top of a new base.
-   Produces a more linear history.
-   Creates new commit IDs for the replayed commits.
-   Rewrites history.

``` bash
git switch feature/login
git fetch origin
git rebase origin/main
```

**Important rule:**\
Do not casually rebase commits that other people have already based work
on. Coordinate before rewriting shared history.

## Q20. What is a pull request (PR) or merge request (MR)?

**Answer:**\
A PR/MR is a collaboration workflow for proposing changes from one
branch into another. It normally provides:

-   A diff for review.
-   Reviewer approvals.
-   Automated build and test results.
-   Security and quality checks.
-   Discussion and audit history.
-   Merge controls.

A PR is not itself a Git command; it is a feature provided by platforms
such as GitHub and GitLab.

## Q21. What is cherry-pick?

**Answer:**\
`git cherry-pick` applies the change introduced by one or more existing
commits onto the current branch. It is useful when only selected fixes
need to be moved to another branch.

``` bash
git switch release/1.4
git cherry-pick <commit-sha>
```

If conflicts occur:

``` bash
# Resolve the files
git add <resolved-files>
git cherry-pick --continue
```

Abort the operation:

``` bash
git cherry-pick --abort
```

**Caution:** Cherry-picking creates a new commit with a different commit
ID. It is not the same as merging the original branch.

## Q22. What is a squash merge?

**Answer:**\
A squash merge combines the changes from multiple commits into one
commit on the target branch. It can keep the main branch history
concise.

**Trade-off:**\
The individual source commits are not preserved as separate commits on
the target branch. Keep the PR discussion and checks as the review
record.

## Q23. What is a release branch?

**Answer:**\
A release branch is created to stabilize a particular release while
ongoing development continues elsewhere. It can receive release fixes
without automatically taking all future feature work.

Example:

``` bash
git switch -c release/2.3 main
```

After release, teams may merge or cherry-pick appropriate fixes back to
the active development branch.

## Q24. How do you manage hotfixes?

**Answer:**\
A hotfix is an urgent correction for a production issue. The exact
workflow depends on the branching model.

Typical process:

1.  Identify the currently deployed release.
2.  Create a fix branch from the appropriate release or production
    baseline.
3.  Implement and test the fix.
4.  Raise a reviewed PR.
5.  Build and deploy through the controlled release process.
6.  Backport or merge the fix into active development branches.
7.  Record the incident and follow-up actions.

Do not fix only the production branch and forget the ongoing development
branch; the defect may return in the next release.

## Q25. How do you handle long-running feature branches?

**Answer:**\
Long-running branches drift from the target branch and increase conflict
risk.

Improvements:

-   Keep changes small.
-   Integrate frequently.
-   Use feature flags for incomplete functionality.
-   Rebase or merge from the target branch according to team policy.
-   Run tests before requesting review.
-   Split large work into smaller PRs.

------------------------------------------------------------------------

# Part 3 --- Undoing changes and recovering work

## Q26. Explain `git reset`, `git revert`, and `git restore`.

This is one of the most important interview topics.

### `git restore`

Restores file content in the working tree or staging area.

``` bash
# Discard unstaged changes in a file
git restore app.py

# Unstage a file but keep its working-tree changes
git restore --staged app.py
```

### `git reset`

Moves the current branch/HEAD reference and can also update the index
and working tree.

``` bash
# Move HEAD back one commit; keep changes staged
git reset --soft HEAD~1

# Default mode: keep changes in working tree, unstage them
git reset --mixed HEAD~1

# Reset index and working tree; destructive to uncommitted changes
git reset --hard HEAD~1
```

### `git revert`

Creates a new commit that reverses the effect of an earlier commit.

``` bash
git revert <commit-sha>
```

**Senior-level rule:**\
For a change already shared or deployed, `revert` is usually safer than
rewriting shared history with `reset`. Still verify the target commit,
dependencies, and deployment impact.

## Q27. A bad commit has already been pushed to main. What do you do?

**Answer:**

1.  Establish whether the commit has been deployed and assess impact.
2.  Stop or pause further rollout if required by incident procedure.
3.  Identify the bad commit and its dependent changes.
4.  Revert it through a reviewed change.
5.  Run tests and deploy the corrective artifact.
6.  Validate production health.
7.  Add preventive controls.

``` bash
git log --oneline --decorate -10
git show <bad-commit-sha>
git revert <bad-commit-sha>
git push origin main
```

A Git revert does not itself roll back a running service. The deployment
system must deploy the corrected artifact or a previous known-good
artifact.

## Q28. How do you undo the latest commit but keep the changes?

``` bash
# Keep changes staged
git reset --soft HEAD~1

# Keep changes but unstage them
git reset --mixed HEAD~1
```

If the commit was already pushed and shared, consider `git revert`
rather than resetting the shared branch.

## Q29. How do you remove a file from Git tracking but keep it locally?

``` bash
git rm --cached local-config.json
echo "local-config.json" >> .gitignore
git add .gitignore
git commit -m "Stop tracking local configuration"
```

This removes the file from future repository snapshots; it does not
erase it from earlier commits.

## Q30. How do you recover a deleted branch?

**Answer:**\
If the commit is still reachable or has not been garbage-collected, use
the reflog or another clone to locate its last commit.

``` bash
git reflog --all
git branch recovered/feature <commit-sha>
```

Then publish the recovered branch if appropriate:

``` bash
git push origin recovered/feature
```

Recovery is not guaranteed forever. Reflogs are local and expire
according to repository settings; unreachable objects may eventually be
pruned.

## Q31. What is `git reflog`?

**Answer:**\
The reflog records updates to local references such as HEAD and branch
tips. It is useful when a branch was deleted, a reset moved HEAD, or a
commit seems to have disappeared from normal branch history.

``` bash
git reflog
git reflog show main
```

It is a local recovery aid, not a permanent central backup.

## Q32. How do you recover after `git reset --hard`?

**Answer:**\
First inspect:

``` bash
git reflog
```

If the previous commit is available:

``` bash
git branch recovery <previous-commit-sha>
```

Important limitation: `reset --hard` discards uncommitted tracked-file
changes from the working tree and index. Reflog can recover commit
references, but it cannot reliably restore arbitrary uncommitted edits
that were never saved as Git objects. Check editor local history,
filesystem backups, or other recovery sources.

## Q33. How do you revert a merge commit?

**Answer:**\
A merge commit has more than one parent. You must identify the mainline
parent.

``` bash
git show --no-patch --pretty=raw <merge-commit>
git revert -m 1 <merge-commit-sha>
```

`-m 1` means treat parent 1 as the mainline. Confirm which parent
represents the branch you want to retain before running this command.
Reverting a merge can affect how later merges behave, so plan the
follow-up integration carefully.

## Q34. How do you use `git stash`?

**Answer:**\
Stash temporarily saves tracked working-tree and staged changes so you
can switch tasks without creating a commit.

``` bash
git stash push -m "WIP payment feature"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash pop
```

-   `apply` applies the stash and keeps it in the stash list.
-   `pop` applies it and removes it if successful.
-   Untracked files are not included by default. Use `git stash push -u`
    to include untracked files.
-   Ignored files require `-a`; use carefully.

## Q35. What is `git clean`?

**Answer:**\
`git clean` removes untracked files. It can be destructive, so preview
first.

``` bash
git clean -n
git clean -fd
```

-   `-n`: dry run.
-   `-f`: force.
-   `-d`: include untracked directories.

To include ignored files as well:

``` bash
git clean -ndx
```

Be especially careful with `-x`; it can remove ignored build outputs,
local dependencies, and local configuration.

------------------------------------------------------------------------

# Part 4 --- Advanced Git tools

## Q36. What is `git bisect`?

**Answer:**\
`git bisect` uses a binary-search process to identify the commit that
introduced a bug between a known-good and known-bad revision.

``` bash
git bisect start
git bisect bad
git bisect good <known-good-sha>
```

Test the checked-out revision, then tell Git:

``` bash
git bisect good
# or
git bisect bad
```

Repeat until Git identifies the first bad commit, then:

``` bash
git bisect reset
```

For repeatable tests, automate the test command:

``` bash
git bisect run ./test-regression.sh
```

The script must return exit code 0 for good, 1--127 (except 125) for
bad, and 125 when a revision cannot be tested.

## Q37. What is `git blame`?

**Answer:**\
`git blame` shows which commit last modified each line of a file. It
helps investigate when and why code changed.

``` bash
git blame src/app.py
git blame -L 20,50 src/app.py
```

It identifies the last commit touching a line; it does not prove who is
responsible for a defect. Follow the commit and PR history for context.

## Q38. What is interactive rebase?

**Answer:**\
Interactive rebase lets you edit, reorder, squash, reword, or drop
commits before sharing or merging a branch.

``` bash
git rebase -i HEAD~4
```

Common actions:

-   `pick`: keep the commit.
-   `reword`: change its message.
-   `edit`: pause to amend it.
-   `squash`: combine with the previous commit and edit the message.
-   `fixup`: combine and discard the current commit message.
-   `drop`: remove the commit.

Do not rewrite shared history without coordination.

## Q39. What are Git tags?

**Answer:**\
Tags identify specific repository objects, commonly release commits.

Lightweight tag:

``` bash
git tag v1.0.0
```

Annotated tag:

``` bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Push one tag:

``` bash
git push origin v1.0.0
```

Push all tags:

``` bash
git push origin --tags
```

Annotated tags are generally preferable for formal releases because they
contain tag metadata and can be signed.

## Q40. What is the difference between lightweight and annotated tags?

  Lightweight                         Annotated
  ----------------------------------- ------------------------------------
  Simple reference to an object       Separate tag object with metadata
  No tagger/message metadata          Includes tagger, date, and message
  Useful for temporary/local labels   Better for formal releases

## Q41. What is Git LFS?

**Answer:**\
Git Large File Storage (LFS) stores pointers in the Git repository while
large file content is stored through an LFS server. It is useful for
large binaries such as media, datasets, and certain design assets.

``` bash
git lfs install
git lfs track "*.psd"
git add .gitattributes
git add design.psd
git commit -m "Track design asset with Git LFS"
```

LFS has hosting, bandwidth, and storage considerations. It does not
automatically solve every large-repository performance problem.

## Q42. What is a Git submodule?

**Answer:**\
A submodule records a reference to a specific commit in another
repository.

``` bash
git submodule add https://github.com/example/shared-lib.git libs/shared-lib
git submodule update --init --recursive
```

Submodules are useful when a project deliberately pins an external
repository version. They add workflow complexity because developers must
initialize and update them explicitly.

## Q43. What is `git worktree`?

**Answer:**\
`git worktree` lets you check out multiple branches into separate
working directories that share the same underlying repository data.

``` bash
git worktree add ../hotfix-worktree hotfix/urgent
git worktree list
git worktree remove ../hotfix-worktree
```

Useful when you need to inspect or fix another branch without stashing
or disturbing your current working directory.

## Q44. What is a shallow clone?

**Answer:**\
A shallow clone downloads limited history, often to speed up CI
checkout.

``` bash
git clone --depth 1 https://github.com/example/project.git
```

Trade-offs include incomplete history, limitations for some
history-based operations, and the need to deepen or unshallow the clone
for certain tasks.

## Q45. What are `git archive` and `git gc`?

-   `git archive` creates an archive of tracked files from a tree or
    commit.
-   `git gc` performs repository housekeeping such as packing objects
    and pruning eligible unreachable objects.

``` bash
git archive --format=zip --output=source.zip HEAD
git gc
```

Do not run maintenance commands casually on a live shared server without
understanding the hosting platform's maintenance model.

------------------------------------------------------------------------

# Part 5 --- Security and enterprise Git governance

## Q46. A developer committed AWS credentials to a public repository. What do you do?

**Answer:**\
Treat this as a security incident. Removing the text from the latest
commit is not enough.

Priority order:

1.  **Contain:** Revoke or disable the exposed credential immediately.
2.  **Rotate:** Issue replacement credentials and update authorized
    consumers.
3.  **Investigate:** Review CloudTrail, IAM activity, and relevant logs
    for suspicious use.
4.  **Scope:** Identify the repositories, branches, tags, forks,
    artifacts, logs, and clones that may contain the secret.
5.  **Clean:** Coordinate history rewriting when required, for example
    with `git-filter-repo`.
6.  **Communicate:** Notify security and incident stakeholders and
    follow incident procedures.
7.  **Prevent:** Enable secret scanning, push protection, least
    privilege, and secret-management services.

Example history cleanup for a file:

``` bash
git filter-repo --path config/secrets.env --invert-paths
```

This is an example only. History rewriting must be planned and
coordinated because it changes commit IDs and requires collaborators to
resynchronize. A secret embedded in a file or commit message may require
content replacement rather than path removal.

## Q47. How do you prevent secrets from entering Git?

-   Do not hard-code credentials.
-   Use a secret manager, such as AWS Secrets Manager or HashiCorp
    Vault.
-   Keep local secret files out of source control.
-   Enable platform secret scanning and push protection.
-   Run tools such as Gitleaks or TruffleHog in CI.
-   Use least-privilege credentials.
-   Rotate credentials regularly and after suspected exposure.
-   Avoid printing secrets in CI logs.

Example CI check:

``` bash
gitleaks detect --source . --redact
```

Check the tool's current CLI and CI integration documentation before
standardizing the command.

## Q48. How do you protect the main branch?

Typical controls:

-   Require pull requests.
-   Require one or more approvals.
-   Require successful status checks.
-   Require conversation resolution.
-   Restrict direct pushes.
-   Restrict force pushes and branch deletion.
-   Require signed commits where policy demands it.
-   Apply CODEOWNERS review for sensitive paths.
-   Use least-privilege repository permissions.

The exact controls depend on the Git hosting platform and organization
policy.

## Q49. What is a signed commit or signed tag?

**Answer:**\
Signing uses a cryptographic identity, commonly GPG or SSH signing, to
help verify that a commit or tag was signed by a trusted key.

Example configuration and signing:

``` bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git commit -S -m "Implement deployment validation"
```

Signing helps establish authenticity, but teams must manage trusted keys
and verification policy. A signed commit does not prove the code is
safe.

## Q50. What is CODEOWNERS?

**Answer:**\
A CODEOWNERS file identifies people or teams responsible for reviewing
changes to particular paths. Hosting platforms can use it to request or
require reviews from those owners.

Example:

``` text
# .github/CODEOWNERS
/terraform/       @platform-team
/kubernetes/prod/ @sre-team
/Jenkinsfile      @devops-team
```

Syntax and enforcement depend on the hosting platform.

## Q51. How should a company manage repository permissions?

**Answer:**\
Apply least privilege:

-   Give developers only the access required for their role.
-   Restrict repository administration.
-   Use teams and groups instead of ad hoc individual grants.
-   Review access periodically.
-   Remove access promptly when roles change or people leave.
-   Use protected branches and audited deployment identities.
-   Separate human and automation credentials.

------------------------------------------------------------------------

# Part 6 --- Git with Jenkins and CI/CD

## Q52. Explain the Git-to-Jenkins CI/CD workflow.

Typical workflow:

``` text
Developer
   |
   v
Git push / Pull Request
   |
   v
Git hosting webhook
   |
   v
Jenkins pipeline
   |
   v
Checkout exact revision
   |
   v
Build and unit tests
   |
   v
Quality and security scans
   |
   v
Build immutable artifact / image
   |
   v
Publish to artifact or container registry
   |
   v
Deploy through approval and promotion
   |
   v
Production validation
```

A strong pipeline records the repository URL, branch, commit SHA, build
number, artifact digest, test results, and deployment environment.

## Q53. How does a webhook trigger Jenkins?

**Answer:**\
A webhook is an HTTP request sent by the Git hosting platform when an
event occurs, such as a push or pull request. Jenkins receives the event
through a configured endpoint or integration and schedules the relevant
job.

Troubleshooting checklist:

-   Is the webhook URL correct and reachable?
-   Is the event type enabled?
-   Is the webhook secret configured and validated?
-   What HTTP response did the sender receive?
-   Does Jenkins show the event or job trigger?
-   Are branch and PR filters correct?
-   Are credentials and repository permissions valid?

Do not assume a webhook succeeded just because a developer pushed code.

## Q54. How do you check out a specific branch in a Jenkinsfile?

Example using the Jenkins Git step:

``` groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/example/app.git',
                    credentialsId: 'github-credentials'
            }
        }
    }
}
```

For multibranch pipelines, use the SCM configuration and appropriate
checkout behaviour so the job builds the intended branch or pull request
revision.

## Q55. Jenkins is building the wrong branch. How do you troubleshoot?

Check:

1.  Job type: Pipeline, Multibranch Pipeline, or another job type.
2.  Branch specifier and refspec.
3.  PR source and target branch configuration.
4.  Webhook payload and event filters.
5.  Repository URL and credentials.
6.  Checkout stage and any later checkout that overwrites the workspace.
7.  Actual checked-out SHA.

Useful commands in the workspace:

``` bash
git remote -v
git status --short --branch
git branch -a
git rev-parse HEAD
git log -1 --oneline
```

Record the SHA in the build metadata so the result is auditable.

## Q56. How should Jenkins credentials be managed?

**Answer:**

-   Store credentials in Jenkins Credentials or an approved secret
    manager integration.
-   Reference credentials by ID.
-   Never hard-code tokens or passwords in a Jenkinsfile.
-   Use scoped, least-privilege tokens or deploy keys.
-   Rotate credentials and audit usage.
-   Avoid printing secrets.
-   Prefer short-lived workload identity where supported.

## Q57. How do you ensure only approved code reaches production?

**Answer:**

1.  Protect the target branch.
2.  Require PR review and status checks.
3.  Run tests, quality checks, and security scans.
4.  Build an artifact once.
5.  Store it in a controlled registry.
6.  Require production approval where appropriate.
7.  Promote the same artifact digest across environments.
8.  Record who approved and deployed it.

The artifact should be promoted, not rebuilt independently for each
environment if reproducibility is required.

------------------------------------------------------------------------

# Part 7 --- GitOps, Kubernetes, and Argo CD

## Q58. What is GitOps?

**Answer:**\
GitOps is an operational model in which Git stores the desired
configuration for applications or infrastructure, and an
automation/controller reconciles the live environment toward that
desired state.

For Kubernetes, a Git repository may contain:

-   Deployments and Services
-   ConfigMaps (not secret values)
-   Helm values
-   Kustomize overlays
-   Argo CD Application definitions
-   Policy and platform configuration

## Q59. How does Argo CD use Git?

**Answer:**\
Argo CD watches or periodically checks the configured source repository
and compares the desired manifests with the live Kubernetes resources.
It reports differences and can synchronize the cluster according to the
configured sync policy.

Conceptually:

``` text
Git repository = desired state
Kubernetes API = live state
Argo CD = compare and reconcile
```

Example commands:

``` bash
argocd app get my-app
argocd app diff my-app
argocd app sync my-app
```

## Q60. Git says replicas are 3, but someone manually scales Kubernetes to 5. What happens?

**Answer:**\
There is drift: the live cluster has 5 replicas while Git declares 3.

Argo CD detects the difference. Depending on sync policy and self-heal
settings, it may report the application as OutOfSync or automatically
reconcile the live resource back to 3.

Senior-level response:

-   Identify why the manual change was made.
-   Determine whether it was an incident response or unauthorized
    change.
-   Restore the approved desired state or commit the intended change to
    Git.
-   Review RBAC and production change controls.
-   Keep an audit trail.

Do not blindly overwrite a deliberate emergency change without
understanding it.

## Q61. An Argo CD application is OutOfSync. How do you troubleshoot?

1.  Inspect application health and sync status.
2.  Run a diff between Git and live resources.
3.  Identify the exact resource and field that differ.
4.  Check recent commits and Kubernetes audit events if available.
5.  Check ignored-difference rules and admission-controller mutations.
6.  Validate the manifest and desired configuration.
7.  Synchronize only after understanding the change.

``` bash
argocd app get my-app
argocd app diff my-app
```

## Q62. Should Dev, QA, staging, and production each have a separate Git branch?

**Answer:**\
Not necessarily. Separate environment branches can create drift and make
promotion difficult.

A common approach is:

-   Keep application source and deployment definitions
    version-controlled.
-   Use environment-specific overlays or values files.
-   Build one immutable artifact.
-   Promote the same artifact digest through environments.
-   Record approvals and deployment history.
-   Let GitOps reconcile each environment from its approved
    configuration.

Example structure:

``` text
repo/
├── app/
├── helm/
│   ├── Chart.yaml
│   └── templates/
└── environments/
    ├── dev/
    │   └── values.yaml
    ├── qa/
    │   └── values.yaml
    ├── staging/
    │   └── values.yaml
    └── production/
        └── values.yaml
```

## Q63. How should Terraform code and state be managed with Git?

**Answer:**

-   Commit Terraform configuration (`.tf`) and reviewed variable
    examples.
-   Do not commit real secrets or sensitive `.tfvars` files.
-   Normally keep Terraform state in a remote backend with access
    controls, encryption, versioning, and locking appropriate to the
    backend.
-   Protect changes to production infrastructure with review and
    plan/apply controls.
-   Record the code commit and plan/apply identity.
-   Avoid multiple concurrent applies against the same state.

Example `.gitignore`:

``` gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
!example.tfvars
crash.log
```

The ignore rules should be adapted to the team's workflow; do not ignore
files that the team intentionally versions.

------------------------------------------------------------------------

# Part 8 --- Real-world senior DevOps scenario questions

For each scenario, explain both the immediate response and long-term
prevention.

## Scenario 1. A developer pushed bad code directly to main.

**Interviewer:** A developer bypassed the normal review process and
pushed a faulty commit to `main`. The production pipeline has started.
What do you do?

**Expected answer:**

1.  Check whether the deployment has started or completed.
2.  Stop or pause rollout if the risk justifies it and the pipeline
    supports safe cancellation.
3.  Assess impact and coordinate with the incident owner.
4.  Identify the faulty commit.
5.  Revert it or create a corrective fix through the approved process.
6.  Deploy the corrected or previous known-good artifact.
7.  Verify service health.
8.  Add branch protection, review requirements, and deployment controls.

``` bash
git log --oneline --decorate -10
git show <bad-commit-sha>
git revert <bad-commit-sha>
```

**What makes the answer senior-level?**\
The candidate distinguishes Git history correction from rolling back a
running production deployment.

## Scenario 2. Two developers changed the same file and a conflict occurred.

**Interviewer:** Developer A merged first. Developer B now has a
conflict in `application.yaml`. How do you resolve it?

**Expected answer:**

``` bash
git switch feature/developer-b
git fetch origin
git merge origin/main
git status
```

Open the conflicted file and understand both changes. Agree on the
correct application behaviour, edit the final content, remove conflict
markers, run validation, and complete the merge:

``` bash
git add application.yaml
git merge --continue
```

If the merge should be abandoned:

``` bash
git merge --abort
```

Then push the updated branch and rerun CI.

## Scenario 3. AWS credentials were committed to a public repository.

**Interviewer:** The developer deleted the file immediately. Is the
incident resolved?

**Expected answer:** No. Assume the credentials are compromised.

-   Revoke/disable and rotate them immediately.
-   Investigate use through CloudTrail and relevant security logs.
-   Identify all affected resources and repositories.
-   Clean history if needed, with coordinated force updates.
-   Check forks, clones, caches, and build logs where practical.
-   Add secret scanning and push protection.
-   Review IAM permissions and reduce blast radius.

Deleting the latest file does not invalidate an exposed key.

## Scenario 4. A developer deleted an important feature branch.

**Interviewer:** Can you recover it?

**Expected answer:**

Search reflog and other clones for the last commit:

``` bash
git reflog --all
git branch recovered/feature <commit-sha>
git push origin recovered/feature
```

Then verify the branch contents and coordinate restoration. Recovery
depends on whether the commit objects still exist.

## Scenario 5. Only two of five feature commits should go to a release.

**Interviewer:** How do you move only the approved commits?

**Expected answer:**

``` bash
git switch release/2.1
git cherry-pick <approved-sha-1>
git cherry-pick <approved-sha-2>
```

Resolve conflicts and run tests. Record the selected commits in the
release PR. Consider whether the selected changes depend on commits that
were not cherry-picked.

## Scenario 6. Push rejected because remote contains new commits.

**Interviewer:** Your push is rejected as non-fast-forward. What do you
do?

**Expected answer:**

``` bash
git fetch origin
git log --oneline --graph --decorate --all
git diff HEAD..origin/main
```

Understand the remote changes. Integrate them using the team's chosen
method:

``` bash
git pull --rebase origin main
```

or merge the remote branch. Resolve conflicts, run tests, then push. Do
not immediately force-push.

## Scenario 7. Someone force-pushed to main and commits disappeared.

**Expected answer:**

1.  Pause further writes to the branch.
2.  Identify the previous branch tip from reflogs, CI records, another
    clone, or repository audit information.
3.  Compare the old and current histories.
4.  Preserve the recovered commit in a recovery branch.
5.  Coordinate a controlled restoration.
6.  Validate the branch and notify collaborators.
7.  Restrict force pushes and improve branch protection.

``` bash
git branch recovery/main <old-tip-sha>
git push origin recovery/main
```

Do not force-push a guessed SHA to main. Confirm the correct history and
restoration plan first.

## Scenario 8. A production issue appeared after one of 50 commits.

**Expected answer:**

Use `git bisect` between a known-good and known-bad commit. Test each
selected revision, or automate the regression test with
`git bisect run`. Inspect the identified commit, fix the issue, and add
a regression test.

## Scenario 9. A 2 GB file was committed to the repository.

**Expected answer:**

-   Determine whether it has been pushed and whether others have fetched
    it.
-   Stop adding large binaries to normal Git history.
-   Use Git LFS or appropriate artifact/object storage for large assets.
-   If the file must be removed from history, plan a coordinated history
    rewrite.
-   Notify collaborators because commit IDs will change.
-   Add size checks or pre-commit/CI policy.

Deleting the file in a later commit does not remove its size from
earlier history.

## Scenario 10. Jenkins built a different branch from the one expected.

**Expected answer:**

Inspect the job configuration, multibranch discovery, webhook event,
branch specifier, PR refspec, credentials, and all checkout stages.
Confirm the actual SHA:

``` bash
git status --short --branch
git rev-parse HEAD
git log -1 --oneline
```

Record branch and SHA in the build metadata.

## Scenario 11. The same application must be deployed to QA, staging, and production.

**Expected answer:**

Build once and promote the same immutable artifact through environments.
Keep environment-specific configuration separate and controlled. Use
approvals and record the artifact digest, Git SHA, and deployment
metadata. Do not rebuild separately in each environment if
reproducibility is required.

## Scenario 12. Git and Kubernetes show different desired states.

**Expected answer:**

Identify the drift, determine whether the live change was intentional,
review the GitOps diff and audit records, then update Git or reconcile
the cluster according to the approved change. Improve RBAC and
emergency-change procedures.

## Scenario 13. A reset was performed on the wrong branch.

**Expected answer:**

Stop making further changes. Inspect:

``` bash
git reflog --all
```

Find the prior branch tip and preserve it:

``` bash
git branch recovery/branch <previous-sha>
```

Inspect the recovery branch before restoring the original branch. If
uncommitted work was lost, reflog may not recover it; check editor
history and backups.

## Scenario 14. A merge commit needs to be reverted.

**Expected answer:**

Inspect its parents:

``` bash
git show --no-patch --pretty=raw <merge-sha>
```

Determine the mainline parent, then:

``` bash
git revert -m 1 <merge-sha>
```

Run tests and review the consequences for future merges. Never guess the
mainline parent.

## Scenario 15. A repository has hundreds of developers and direct pushes are common.

**Expected answer:**

Introduce repository governance:

-   Branch protection and required PRs.
-   CODEOWNERS for sensitive paths.
-   Required status checks.
-   Least-privilege access.
-   Secret scanning and dependency scanning.
-   Consistent branch naming and commit conventions.
-   Release tags and artifact traceability.
-   Audited production deployment approvals.
-   Documented emergency hotfix procedures.

------------------------------------------------------------------------

# Part 9 --- Senior-level rapid-fire questions

  -----------------------------------------------------------------------
  \#                      Question                Short answer
  ----------------------- ----------------------- -----------------------
  1                       Can Git work offline?   Yes. Local commits and
                                                  many operations work
                                                  offline.

  2                       Does `git add` push     No. It stages content
                          code?                   locally.

  3                       Does `git commit`       No. Use `git push`.
                          update GitHub?          

  4                       Is `origin` mandatory?  No. It is a
                                                  conventional remote
                                                  name.

  5                       Does `.gitignore`       No. Use
                          untrack an existing     `git rm --cached`.
                          file?                   

  6                       Does `git fetch` change Normally no; it updates
                          the working tree?       remote-tracking data.

  7                       Can a branch point to   Yes.
                          an old commit?          

  8                       Does rebase change      Replayed commits
                          commit IDs?             receive new IDs.

  9                       Is merge always better  No. It depends on
                          than rebase?            workflow and history
                                                  policy.

  10                      Is `reset --hard` safe? It can discard
                                                  uncommitted changes;
                                                  use with care.

  11                      Does revert rewrite     No. It creates a new
                          history?                commit.

  12                      Can reflog recover a    Often, if the commit
                          deleted branch?         remains available.

  13                      Does deleting a secret  No. Revoke/rotate it.
                          in a new commit secure  
                          it?                     

  14                      What does cherry-pick   Applies selected commit
                          do?                     changes to the current
                                                  branch.

  15                      What does bisect do?    Finds a bad commit
                                                  using binary search.

  16                      What is a tag used for? Marking a specific
                                                  release or commit.

  17                      What is Git LFS?        Stores large file
                                                  content outside normal
                                                  Git object history
                                                  using pointers.

  18                      What is a shallow       A clone with limited
                          clone?                  history.

  19                      What is a detached      HEAD points directly to
                          HEAD?                   a commit, not a branch.

  20                      What is GitOps?         Git-driven
                                                  desired-state
                                                  management and
                                                  reconciliation.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 10 --- Hands-on lab exercises for students

Use a practice repository. Students should perform each task and explain
what happened.

## Lab 1: Create a repository and make commits

``` bash
mkdir git-interview-lab
cd git-interview-lab
git init

echo "# Git Lab" > README.md
git status
git add README.md
git commit -m "Add README"

git log --oneline
```

**Student should explain:** Working tree, staging area, commit, and
history.

## Lab 2: Create and merge a feature branch

``` bash
git switch -c feature/login
echo "Login feature" > login.txt
git add login.txt
git commit -m "Add login feature"

git switch main
git merge feature/login
git log --oneline --graph --all
```

If the initial branch is named `master`, use that name or rename it
according to your lab setup.

## Lab 3: Create a merge conflict

1.  Create a file on `main`.
2.  Create two branches from the same base.
3.  Change the same line differently in both branches.
4.  Merge one branch.
5.  Merge the second branch and inspect the conflict.
6.  Resolve, stage, complete the merge, and test.

Useful commands:

``` bash
git status
git diff
git add <file>
git merge --continue
```

## Lab 4: Practise reset and revert

Create at least three commits.

``` bash
git log --oneline
git reset --soft HEAD~1
git status
```

Then create another commit and practise:

``` bash
git revert <commit-sha>
```

**Student should explain:** Which operation moves a branch reference,
which creates a new commit, and which is safer for shared history.

## Lab 5: Practise stash

``` bash
echo "unfinished feature" > feature.txt
git stash push -m "WIP feature"
git stash list
git stash pop
```

## Lab 6: Practise reflog recovery

Create a branch and commit a file. Record the commit SHA. Delete the
branch, inspect the reflog, and recreate the branch from the commit.

``` bash
git reflog --all
git branch recovered <commit-sha>
```

## Lab 7: Practise cherry-pick

Create a feature branch with two commits. Switch to another branch and
cherry-pick only one commit.

``` bash
git switch target
git cherry-pick <commit-sha>
```

## Lab 8: Practise bisect

Create a series of commits where one commit introduces a test failure.
Mark a known-good and known-bad revision and use `git bisect` to
identify the change.

## Lab 9: Create a release tag

``` bash
git tag -a v1.0.0 -m "First release"
git show v1.0.0
```

If a remote is configured:

``` bash
git push origin v1.0.0
```

## Lab 10: Integrate Git with a CI pipeline

Create a Jenkins pipeline that:

1.  Checks out the intended branch/revision.
2.  Prints the commit SHA.
3.  Runs a build.
4.  Runs tests.
5.  Builds an artifact.
6.  Publishes the artifact.
7.  Deploys only after the required approval.

Students should explain how the pipeline proves which commit produced
the artifact.

------------------------------------------------------------------------

# Part 11 --- Interview answer framework for senior engineers

When asked a scenario question, structure your answer like this:

### 1. Understand the impact

-   Is this local, shared, or production?
-   Has the change been pushed?
-   Has it been deployed?
-   Is there a security or data-integrity risk?

### 2. Preserve evidence and recovery options

-   Capture the commit SHA and current branch state.
-   Inspect `git status`, `git log`, and `git reflog` as appropriate.
-   Avoid destructive commands until the recovery plan is clear.

### 3. Choose the correct Git operation

-   `revert` for a shared commit that needs reversing.
-   `reset` for moving local branch history when appropriate.
-   `restore` for file content.
-   `merge` to combine histories.
-   `rebase` to replay commits onto a new base.
-   `cherry-pick` to apply selected commits.
-   `bisect` to locate a regression.

### 4. Validate

-   Resolve conflicts carefully.
-   Run unit and integration tests.
-   Review the final diff.
-   Confirm the intended branch and commit.

### 5. Prevent recurrence

-   Branch protection.
-   Pull request reviews.
-   CI status checks.
-   Secret scanning.
-   Release governance.
-   Least-privilege access.
-   Auditability and documentation.

------------------------------------------------------------------------

# Part 12 --- Common Git command cheat sheet

  Requirement              Command
  ------------------------ -----------------------------------
  Initialize repository    `git init`
  Clone repository         `git clone <url>`
  Check status             `git status`
  Stage a file             `git add <file>`
  Stage all changes        `git add .`
  Commit                   `git commit -m "message"`
  View history             `git log --oneline --graph --all`
  Show remotes             `git remote -v`
  Create branch            `git switch -c <branch>`
  Switch branch            `git switch <branch>`
  List branches            `git branch -a`
  Fetch remote changes     `git fetch origin`
  Pull changes             `git pull`
  Push branch              `git push -u origin <branch>`
  Merge branch             `git merge <branch>`
  Rebase branch            `git rebase <branch>`
  Abort rebase             `git rebase --abort`
  Abort merge              `git merge --abort`
  Revert commit            `git revert <sha>`
  Soft reset               `git reset --soft HEAD~1`
  Mixed reset              `git reset --mixed HEAD~1`
  Hard reset               `git reset --hard HEAD~1`
  Unstage file             `git restore --staged <file>`
  Discard file edits       `git restore <file>`
  Stash changes            `git stash push -m "message"`
  List stashes             `git stash list`
  Apply stash              `git stash apply`
  Pop stash                `git stash pop`
  Cherry-pick              `git cherry-pick <sha>`
  Reflog                   `git reflog`
  Blame                    `git blame <file>`
  Bisect                   `git bisect start`
  Create annotated tag     `git tag -a v1.0 -m "Release"`
  Push tag                 `git push origin v1.0`
  Preview clean            `git clean -n`
  Remove untracked files   `git clean -fd`
  Compare changes          `git diff`
  Show commit              `git show <sha>`
  Check current commit     `git rev-parse HEAD`

------------------------------------------------------------------------

# Part 13 --- Final preparation checklist

Before attending a Senior DevOps Git interview, make sure you can:

-   [ ] Explain Git architecture and the staging lifecycle.
-   [ ] Explain branches, remotes, HEAD, and commits.
-   [ ] Compare fetch, pull, merge, and rebase.
-   [ ] Resolve merge conflicts independently.
-   [ ] Explain reset, revert, and restore with examples.
-   [ ] Recover work using reflog where possible.
-   [ ] Use cherry-pick, stash, bisect, and interactive rebase.
-   [ ] Explain tags, release branches, and hotfixes.
-   [ ] Explain GitHub/GitLab PR controls and branch protection.
-   [ ] Handle a leaked credential as a security incident.
-   [ ] Explain Git integration with Jenkins.
-   [ ] Explain GitOps and Argo CD drift reconciliation.
-   [ ] Explain how to promote the same artifact through environments.
-   [ ] Demonstrate the commands in a practice repository.
-   [ ] Explain the risks and prevention measures for each production
    scenario.



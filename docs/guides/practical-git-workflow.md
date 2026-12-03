# A Practical Git Workflow for Technical Documentation

## Introduction

Working with Git and GitHub became an essential part of our technical research workflow. Initially, the goal was simple: publish investigation notes, Markdown articles, screenshots, and diagnostic logs in a public repository.

During this process, we learned several important lessons about Git, repository management, authentication, and the publication of technical evidence.

This article summarizes those lessons from practical experience.

## 1. Local Repository vs. GitHub Repository

A GitHub repository is not automatically synchronized with the files on a local computer.

Git uses three important stages:

1. **Working tree** — files are created, edited, moved, or deleted locally.
2. **Commit** — selected changes are recorded in the local Git history.
3. **Push** — committed changes are transferred to the remote repository.

A successful `git push` does not include uncommitted changes.

Our experience with reorganizing technical evidence demonstrated why checking the local repository state is essential before assuming that GitHub reflects the latest file structure.

## 2. SSH Authentication

We initially encountered authentication problems when attempting to push changes over HTTPS.

GitHub does not accept ordinary account passwords for Git operations over HTTPS. Instead, authentication requires an appropriate token or another supported method.

We configured SSH authentication on Fedora using an Ed25519 key pair.

The important distinction is:

- The **private key** remains on the local computer and must never be shared.
- The **public key** can be added to the GitHub account.
- The randomart image displayed during key generation is only a visual representation, not the private key.

After configuring SSH and changing the repository's remote URL, authentication succeeded and Git operations worked over SSH.

## 3. Understanding the Commit Workflow

The commands that became part of our regular workflow are:

```bash
git status
git diff
git add <file-or-directory>
git diff --cached
git commit -m "Describe the change"
git push
```

Each command has a specific purpose:

| Command | Purpose |
|---|---|
| `git status` | Shows the current repository state |
| `git diff` | Displays unstaged changes |
| `git add` | Selects changes for the next commit |
| `git diff --cached` | Reviews staged changes |
| `git commit` | Records the selected changes locally |
| `git push` | Sends commits to GitHub |

One particularly useful lesson was to inspect staged changes before committing. This helps prevent unrelated files from accidentally entering the same commit.

## 4. Organizing Files and Tracking Deletions

We reorganized investigation materials by moving evidence files into a dedicated directory while keeping Markdown articles separate.

This revealed an important Git principle: deleting a file locally does not immediately delete it from GitHub.

Git must record the deletion in a commit.

For example:

```bash
git status
git add -u
git diff --cached --name-status
git commit -m "Remove obsolete files"
git push
```

The staged changes should always be reviewed before committing.

GitHub reflects the committed repository state, not simply the current contents of the local directory.

## 5. Replacing an Individual File

Another useful discovery was that a complete repository does not need to be cloned again to update one file.

We successfully replaced an existing evidence image while preserving its original filename and directory path.

The workflow is straightforward:

```bash
git status

git add path/to/evidence-file.jpg

git diff --cached --stat

git commit -m "Update technical evidence"

git push
```

Because the path and filename remained unchanged, existing Markdown image references continued to work.

This approach is useful for correcting screenshots, updating logs, and editing individual documentation files.

## 6. Git History Requires Special Attention

There is an important distinction between correcting the current version of a file and removing its previous versions from Git history.

A new commit can replace a published file in the current repository state. However, the original version may remain accessible through earlier commits.

Therefore:

- Correcting a file does not automatically erase its previous versions.
- Removing sensitive information from repository history requires a separate history-rewriting procedure.
- If actual authentication credentials have been exposed, they should be revoked or rotated rather than relying only on editing repository files.

This is why reviewing evidence before its first publication is preferable to correcting it afterward.

## 7. Publication Checklist

Before committing technical documentation and evidence:

- [ ] Review all modified and newly added files.
- [ ] Inspect screenshots at full resolution.
- [ ] Check diagnostic logs and configuration exports for sensitive information.
- [ ] Apply appropriate redaction before publication.
- [ ] Verify Markdown links and relative file paths.
- [ ] Run `git status`.
- [ ] Inspect changes with `git diff`.
- [ ] Review staged files with `git diff --cached`.
- [ ] Commit only the intended changes.
- [ ] Push and verify the result on GitHub.
- [ ] Remember that previous commits may retain earlier file versions.

## Conclusion

Our experience showed that Git is more than a tool for uploading files to GitHub. It provides a controlled way to manage technical documentation, track changes, organize evidence, and correct published materials.

The most important practical lessons were simple:

- Understand the difference between local changes, commits, and pushes.
- Use SSH authentication instead of attempting to use an account password for Git operations.
- Review staged changes before every commit.
- Update individual files without unnecessarily recloning the repository.
- Treat Git history as part of the publication security process.

A disciplined workflow makes technical research easier to maintain and reduces the risk of publishing information that should have remained private.

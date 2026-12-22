# Local setup

This repository does not include an automated account-setup script. Keep the protected account record, private keys, passphrases, and recovery material outside this repository. Configure Git identity and signing per checkout; do not put account-specific values in documentation or global Git configuration.

## Current checkout

The current checkout has repository-local author and OpenPGP signing settings. They are stored in `.git/config`, not in tracked files. The initial commit is signed and was locally validated with `git verify-commit HEAD`. A new clone does not inherit these local settings.

The local initial commit has not been published. `origin/main` now exists as a separate root commit with no common ancestor to local `main`; GitHub's branch does not yet contain this checkout's workspace files. Do not force-push or overwrite the remote commit. Fetch and reconcile both histories before publishing.

## Setting up another checkout

Run `scripts\verify-environment.ps1` to check for Git, SSH, and GPG. Verify the account's display name and GitHub-generated noreply address, and check the account's key settings before registering an SSH public key for authentication or an OpenPGP public key for commit signing. Do not guess identity values or copy secret values into commands, files, or chat.

Complete any developer-program enrollment required for this account through that program's official portal before enabling account-dependent integrations. Confirm the program name and membership with the account owner; this repository cannot verify or enroll the account. A personal access token is not required for Git operations over SSH; create one only when an API or HTTPS workflow requires it, and keep it outside the repository.

Set the verified values in that repository only:

```powershell
git config --local user.name "<verified display name>"
git config --local user.email "<GitHub-generated noreply address>"
git config --local user.signingkey "<full OpenPGP key fingerprint>"
git config --local commit.gpgsign true
```

After creating a signed commit, check its signature and identity locally:

```powershell
git verify-commit HEAD
git show -s --format="author: %an <%ae>%ncommitter: %cn <%ce>%nsignature: %G? (%GK)" HEAD
```

The `git show` output lets you compare the author and committer with the verified account values. After pushing, confirm GitHub also marks the commit as verified.

For an empty remote repository only, publish the initial branch and check that it is tracking the remote:

```powershell
git push --set-upstream origin main
git ls-remote --heads origin main
git rev-list --left-right --count 'HEAD...@{u}'
```

If `origin/main` already exists, fetch and review its history before publishing:

```powershell
git fetch origin
git log --graph --oneline --decorate --all
git rev-list --left-right --count HEAD...origin/main
```

Preserve remote commits and resolve diverged or unrelated histories with a reviewed, signed integration commit. Never force-push to replace an existing branch.

```mermaid
sequenceDiagram
    participant Owner
    participant LocalGit
    participant Secrets
    participant SSH
    participant GitHub
    Owner->>GitHub: Verify profile and register public keys
    Owner->>LocalGit: Apply verified local identity
    LocalGit->>Secrets: Read locally
    LocalGit->>SSH: Use encrypted authentication key
    SSH->>GitHub: Verify account authentication
    LocalGit->>LocalGit: Sign and verify commit
    LocalGit->>GitHub: Push signed commit
    GitHub->>Owner: Display signature status
```

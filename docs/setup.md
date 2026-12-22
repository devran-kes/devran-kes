# Local setup

This repository does not include an automated account-setup script. Keep the protected account record and key files outside this repository. Before configuring Git identity, verify the GitHub-generated noreply address and register the SSH key for both authentication and commit signing in the dedicated account.

Run `scripts\verify-environment.ps1` to check the local Git, SSH, and GPG tools. Configure the repository's Git identity only with the verified noreply address, then create and verify a signed test commit. Do not guess email addresses or copy secret values into commands, files, or chat.

```mermaid
sequenceDiagram
    participant Owner
    participant LocalGit
    participant Secrets
    participant SSH
    participant GitHub
    Owner->>GitHub: Verify account and noreply address
    Owner->>LocalGit: Apply verified identity
    LocalGit->>Secrets: Read locally
    LocalGit->>SSH: Use encrypted authentication key
    SSH->>GitHub: Verify account authentication
    LocalGit->>GitHub: Verify signed commit
```

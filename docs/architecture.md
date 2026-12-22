# Architecture

```mermaid
flowchart TD
    A[Developer workspace] --> B[Encrypted credentials]
    B --> C[SSH authentication]
    B --> D[GPG signing]
    C --> E[Private repository]
    D --> E
    E --> F[Tests and verification]
```

The repository contains only public workspace structure. Credentials, account names, key files, fingerprints, and passphrases remain outside this repository.

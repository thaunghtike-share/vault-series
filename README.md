# HashiCorp Vault Series

This folder contains lesson notes and hands-on labs for the HashiCorp Vault video series. The lessons cover Vault fundamentals, setting up a local server, managing KV v2 secrets, controlling access with Vault policies, managing tokens, authenticating with Userpass and AppRole, and delivering credentials with response wrapping.

> Keep the HTTP configuration, root token, and sample credentials in these notes confined to the local training lab.

## Series Contents

| Video | Topic | Notes |
| --- | --- | --- |
| Day 1 | Introduction to Vault and secret management fundamentals | [Notes](./day-1.md) — coming soon |
| Day 2 | Install, configure, initialize, seal, and unseal Vault with Raft storage | [Notes](./day-2.md) |
| Day 3 | Enable and use the KV v2 secrets engine | [Notes](./day-3.md) — coming soon |
| Day 4 | Manage versioned KV v2 secrets with the Vault CLI | [Notes](./day-4.md) |
| Day 5 | Enable Userpass authentication and log in as a local user | [Notes](./day-5.md) |
| Day 6 | Create and test Vault policies that grant development access and deny production access | [Notes](./day-6.md) |
| Day 7 | Create, inspect, renew, and revoke Vault tokens, and test token expiration | [Notes](./day-7.md) |
| Day 8 | Authenticate an application with AppRole and test the issued token's access | [Notes](./day-8.md) |
| Day 9 | Deliver an AppRole Secret ID with a single-use wrapping token | [Notes](./day-9.md) |
| Day 10 | AppRole response wrapping (same lab as Day 9) | [Notes](./day-10.md) |

## What You Will Learn

- Why applications need centralized secret management
- How Vault protects secrets and controls access
- How to install Vault on macOS with Homebrew
- How to run a local Vault server using Integrated Storage (Raft)
- The difference between initialization, sealing, unsealing, and login
- How to create, read, update, version, delete, and restore KV v2 secrets
- How to enable the Userpass authentication method and create a user
- How to assign a policy to a Userpass account, verify its token capabilities, and remove delete access
- How to issue short-lived tokens, check their remaining lifetime, and test access after expiration
- How to configure an AppRole, authenticate with a Role ID and a Secret ID, and verify the issued token's permissions
- How to unwrap an AppRole Secret ID, verify that the wrapping token cannot be reused, and sign in with the recovered Secret ID
- Why production workloads should use scoped policies and authentication instead of the Root Token

## Prerequisites

- macOS with [Homebrew](https://brew.sh/) installed
- A terminal and basic command-line knowledge
- A text editor
- A modern web browser for the Vault UI

Vault itself is installed during Day 2.

## Recommended Learning Order

Read and complete the lessons in numerical order because later labs reuse the Vault server and data created earlier:

```text
Day 1: Concepts
   ↓
Day 2: Local Vault server with Raft
   ↓
Day 3: KV v2 secrets engine
   ↓
Day 4: KV v2 CLI operations and versioning
   ↓
Day 5: Userpass authentication
   ↓
Day 6: Vault policies and access control
   ↓
Day 7: Vault token management
   ↓
Day 8: AppRole authentication
   ↓
Day 9: Response wrapping
   ↓
Day 10: Response wrapping (same lab as Day 9)
```

For each lesson:

1. Read the complete note before running commands.
2. Keep the Vault server running in one terminal.
3. Run Vault CLI commands from a second terminal.
4. Check `vault status` before continuing a lab.
5. Keep all real keys, tokens, and passwords out of Git, screenshots, and recordings.

## Local Lab Overview

The labs use a local Vault server with this general setup:

| Setting | Value |
| --- | --- |
| Vault API | `http://127.0.0.1:8200` |
| Vault UI | `http://127.0.0.1:8200/ui/` |
| Configuration | `~/vault-lab/vault.hcl` |
| Storage | Integrated Storage (Raft) |
| Raft data | `~/vault-lab/vault-data/` |
| KV v2 mount | `kv/` |

Before using the CLI in a new terminal session, set the Vault address:

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
vault status
```

## Important Lab Notes

### Unseal key count

Day 2 initializes Vault with one key share and a threshold of one:

```bash
vault operator init -key-shares=1 -key-threshold=1
```

With that setup, run `vault operator unseal` once and enter the single Unseal Key. If you initialized Vault with the common five-share, three-key threshold instead, enter three different key shares as described in Day 4. Always follow the threshold shown by `vault status` for your own Vault instance.

### KV mount path

The KV v2 labs use the `kv/` mount. Verify it before starting the labs in Days 4–6:

```bash
vault secrets list -detailed
```

The example secret used by the CLI lab is:

```text
kv/myapp/cli-demo
```

### Authentication versus authorization

Day 5 creates a `developer` user with Userpass. Day 6 assigns a policy to that account, verifies access to development secrets and denial of access to production secrets, then removes the delete capability and tests the updated permissions.

Day 7 reuses the `developer` account, `developer-policy`, and the development database secret from Day 6 to test access with short-lived tokens.

Day 8 applies the Day 6 `developer-policy` to the `dev-app` AppRole. The lab verifies that its token can read the development database secret and is denied access to the production database secret.

Day 9 builds on the AppRole lab by wrapping the Secret ID response. After unwrapping it and testing that a second unwrap fails, the lab uses the recovered Secret ID to authenticate and read the development database secret.

## Security Warnings

- Never commit an Unseal Key, Root Token, application token, or real password.
- Do not pass sensitive values directly on the command line when Vault can prompt for them.
- Use the Initial Root Token only for this isolated training lab.
- Do not expose port `8200` to the internet.
- The lab disables TLS and listens on localhost; this is not a production configuration.
- Use TLS, scoped policies, appropriate authentication, auditing, and a planned seal/unseal strategy in production.

## Notes Structure

```text
vault/
├── README.md
├── day-1.md
├── day-2.md
├── day-3.md
├── day-4.md
├── day-5.md
├── day-6.md
├── day-7.md
├── day-8.md
├── day-9.md
└── day-10.md
```

## Official References

- [Vault documentation](https://developer.hashicorp.com/vault/docs)
- [Install Vault](https://developer.hashicorp.com/vault/install)
- [Vault server configuration](https://developer.hashicorp.com/vault/docs/configuration)
- [Integrated Storage (Raft)](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [KV secrets engine](https://developer.hashicorp.com/vault/docs/secrets/kv)
- [Userpass authentication](https://developer.hashicorp.com/vault/docs/auth/userpass)


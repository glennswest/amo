# AMO - Associate Manager Operator

> # ⚠️ OBSOLETE — DO NOT USE
>
> **This project is obsolete and is not maintained.** Identity management for
> the platform is [**irondirectory**](https://github.com/glennswest/irondirectory)
> — an AD-compatible identity provider in Rust: LDAP v3 with AD schema, a
> Kerberos V KDC, DNS SRV autodiscovery, SID/RID and security descriptors, PAC,
> DCE/RPC, and a FIPS OAuth2/OIDC authorization server, on a dedicated fastetcd
> cluster.
>
> Certificate issuance, renewal and trust distribution — including the
> credential vault role AMO described — belong to
> [**stormcert**](https://github.com/glennswest/stormcert).
>
> **Anything depending on AMO should be repointed at irondirectory.** Known
> dependant: [`cloudid`](https://github.com/glennswest/cloudid), which resolves
> users, groups and SSH keys through AMO over NATS.
>
> Everything below this notice describes the abandoned design and is retained
> for reference only.

---

Multi-cluster, multi-org user identity and access management with native LDAP server.

## Overview

AMO is a Kubernetes-compatible identity management service that replaces Active Directory and OpenLDAP. It manages users, organizations (hierarchical with sub-orgs), groups, roles, SSH keys, and host access policies across multiple clusters and sites.

### What AMO Does

- **User Management** -- create, update, disable users with SSH keys, passwords, group memberships
- **Organization Hierarchy** -- nested orgs with permission inheritance (parent admins manage sub-orgs)
- **Native LDAP Server** -- full RFC 4511 implementation on ports 389/636, compatible with Linux PAM/SSSD and Windows LDAP clients
- **RBAC** -- roles, role bindings, host access policies with org-scoped permissions
- **Credential Vault** -- encrypted secret storage with seal/unseal workflow
- **Multi-Cluster Federation** -- active-active replication via NATS JetStream across sites
- **Kubernetes-Compatible API** -- resources follow K8s conventions, syncs to mkube as CRDs
- **Zero-Trust Encryption** -- encrypted at rest (XChaCha20-Poly1305), signed resources (Ed25519), encrypted NATS payloads (X25519), TLS everywhere
- **Offline-First** -- fully functional without network, syncs when connectivity returns

### What AMO Does NOT Do

- AMO does not manage containers, pods, or workloads (that's mkube)
- AMO does not serve boot files or PXE configurations (that's pxemanager)
- AMO does not directly provision SSH keys to hosts (that's CloudIdOperator)

## Architecture

```
┌─────────────────────────────────────────┐
│                AMO                       │
│                                         │
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │ REST API │  │   LDAP   │  │  NATS  ││
│  │  :8080   │  │ :389/636 │  │ Sync   ││
│  └────┬─────┘  └────┬─────┘  └───┬────┘│
│       │              │            │     │
│  ┌────▼──────────────▼────────────▼────┐│
│  │          RBAC Engine                ││
│  │    (org hierarchy + permissions)    ││
│  └────────────────┬────────────────────┘│
│                   │                     │
│  ┌────────────────▼────────────────────┐│
│  │     Encrypted Store (redb)          ││
│  │  XChaCha20-Poly1305 at rest         ││
│  │  Ed25519 resource signatures        ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

## Resource Model

All resources use API group `identity.amo.io/v1` and follow Kubernetes conventions.

### Organization

Hierarchical via dot-separated names. `acme` -> `acme.engineering` -> `acme.engineering.platform`.

```json
{
  "apiVersion": "identity.amo.io/v1",
  "kind": "Organization",
  "metadata": { "name": "acme.engineering" },
  "spec": {
    "displayName": "Engineering",
    "parentOrg": "acme",
    "settings": { "defaultShell": "/bin/bash", "sshKeyRequired": true }
  }
}
```

Permission inheritance: parent org admins automatically have access to all descendant orgs. RoleBindings with `includeSubOrgs: true` cascade permissions down the tree.

### User

```json
{
  "kind": "User",
  "metadata": { "name": "gwest" },
  "spec": {
    "displayName": "Glenn West",
    "email": "gwest@acme.lo",
    "org": "acme",
    "uid": 1000, "gid": 1000,
    "shell": "/bin/bash",
    "sshPublicKeys": [{ "name": "macbook", "key": "ssh-rsa AAAA..." }],
    "passwordHash": "$argon2id$...",
    "groups": ["engineering"],
    "ldapDN": "uid=gwest,ou=people,o=acme",
    "userPrincipalName": "gwest@acme.lo"
  }
}
```

### Group

Collection of users with a GID. Maps to LDAP `groupOfNames` + `posixGroup`.

### Role

Permission rules: resources + verbs. Built-in roles: `org-admin`, `org-member`, `host-admin`, `user-admin`, `viewer`, `ssh-only`.

### RoleBinding

Binds users/groups to roles within an org scope. `includeSubOrgs` controls inheritance.

### HostAccess

Maps users/groups to hosts they can access. Drives both CloudIdOperator metadata and LDAP host-based access control.

```json
{
  "kind": "HostAccess",
  "spec": {
    "subjects": [{ "kind": "Group", "name": "acme.engineering" }],
    "targets": { "hosts": ["server1", "server2"], "hostGroups": ["compute-nodes"] },
    "sshUsers": ["root", "core"],
    "sudo": true
  }
}
```

### HostGroup

Named set of hosts, optionally matched by label selectors.

### Cluster

Federation peer representing a site/mkube instance.

## LDAP Server

AMO implements a full native LDAP server (RFC 4511). It is not a proxy -- it serves directly from the local redb database.

### Directory Information Tree (DIT)

```
dc=amo,dc=lo
├── o=acme                           (organization)
│   ├── ou=people                    (users)
│   │   ├── uid=gwest
│   │   └── uid=jsmith
│   ├── ou=groups                    (groups)
│   │   └── cn=engineering
│   ├── o=engineering                (sub-org)
│   │   ├── ou=people
│   │   └── ou=groups
│   └── o=sales                      (sub-org)
└── cn=config
```

### Supported Operations

| Operation | Notes |
|-----------|-------|
| Bind (simple) | Password auth via Argon2 verification |
| Bind (SASL PLAIN, EXTERNAL) | EXTERNAL uses mTLS client certs |
| Search | Base, one-level, subtree scopes with full filter support |
| Compare | Attribute comparison |
| Add / Modify / Delete | Full CRUD, maps to internal store |
| ModifyDN | Rename/move entries between orgs |
| Extended (StartTLS) | Upgrade plaintext to TLS |

### Object Classes

Users: `inetOrgPerson`, `posixAccount`, `shadowAccount`, `ldapPublicKey`
Groups: `groupOfNames`, `posixGroup`

### Linux Integration

```ini
# /etc/sssd/sssd.conf
[domain/acme.lo]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://amo.g10.lo:636
ldap_search_base = o=acme,dc=amo,dc=lo
ldap_user_ssh_public_key = sshPublicKey
```

```
# /etc/ssh/sshd_config
AuthorizedKeysCommand /usr/bin/sss_ssh_authorizedkeys
AuthorizedKeysCommandUser nobody
```

### Windows Integration

- Bind with UPN (`gwest@acme.lo`) or SAM (`ACME\gwest`)
- `memberOf` attribute for group enumeration
- Password changes via Extended Password Modify (RFC 3062)
- LDAPS on port 636

## REST API

### Management API (port 8080)

```
# Discovery
GET  /api/v1, /version, /healthz

# Resources (all follow this pattern)
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/organizations[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/users[/{name}]
GET/POST/DELETE     /api/v1/namespaces/{ns}/users/{name}/sshkeys[/{keyname}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/groups[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/roles[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/rolebindings[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/hostaccesses[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/hostgroups[/{name}]
GET/POST/PUT/DELETE /api/v1/namespaces/{ns}/clusters[/{name}]

# Watch (newline-delimited JSON, K8s-compatible)
GET /api/v1/namespaces/{ns}/{resource}?watch=true

# Vault
GET/POST/PUT/DELETE /api/v1/vault/secrets[/{name}]
POST /api/v1/vault/{seal,unseal}

# Convenience
GET /api/v1/resolve/host/{hostname}
GET /api/v1/resolve/ip/{ip}
GET /api/v1/audit

# LDAP management
GET /api/v1/ldap/status
```

### Authentication

- Bearer token (JWT, signed with per-instance secret or Ed25519)
- mTLS for inter-service communication

## Encryption

### At Rest

All sensitive data encrypted with XChaCha20-Poly1305 before writing to redb. Master key derived from passphrase (Argon2id) or loaded from keyfile.

### In Transit

- REST API: TLS 1.3 (rustls)
- LDAP: LDAPS (636) + StartTLS (389)
- NATS: mTLS + payload-level encryption (X25519 key exchange)

### Resource Signing

Every resource signed with the cluster's Ed25519 key. Cross-cluster sync verifies signatures against known cluster public keys.

### Key Hierarchy

```
Master Key (passphrase/keyfile/env var)
├── Data Encryption Key (redb values)
├── Vault Key (credential vault)
├── NATS Payload Key (X25519 derived)
├── Ed25519 Signing Key (resource signatures)
└── TLS Private Key (rustls identity)
```

## Multi-Cluster Federation

Active-active via NATS JetStream. Any instance accepts reads and writes.

```
AMO (gt) ◄──── NATS JetStream ────► AMO (g10)
    ▲                                    ▲
    └────── NATS JetStream ──────────────┘
                   │
            AMO (gw)
```

- Writes publish to local NATS KV, mirror to remote clusters
- Reads served from local redb (zero-latency, offline-capable)
- Conflict resolution: higher `resource_version` wins, primary cluster breaks ties
- LDAP served independently per instance from local data

## Redundancy

- Each site runs its own AMO instance with local redb
- All instances serve LDAP and REST independently
- DNS round-robin or MicroDNS health-checked failover
- Fully functional offline -- syncs catch up when NATS reconnects
- Deploy controller (mkube) manages lifecycle, health, and restart

## CLI

```bash
amo serve                              # Start server
amo init                               # Initialize DB + generate keys

# User management
amo org create acme --display-name "Acme Corp"
amo org create acme.engineering --parent acme
amo user create gwest --org acme --uid 1000
amo sshkey add gwest --name macbook --file ~/.ssh/id_rsa.pub
amo group create acme.engineers --org acme
amo group add-member acme.engineers gwest

# Host access
amo access create eng-servers --org acme \
  --subjects "group:acme.engineers" \
  --hosts "server1,server2" \
  --ssh-users "root,core" --sudo

# Diagnostics
amo resolve host server1               # Show who can access this host
amo resolve ip 192.168.10.10           # Same, by IP
amo ldap test-bind gwest               # Test LDAP bind
amo audit --user gwest --limit 20      # View audit log

# Federation
amo cluster add g10 --nats-url nats://nats.g10.lo:4222
amo cluster status                     # Show sync status

# Vault
amo vault unseal                       # Unlock with passphrase
amo vault set api-token --value "..."  # Store a secret

# Import/Export
amo export ldif > backup.ldif
amo import json < users.json
```

## Tech Stack

- **Language**: Rust (edition 2021)
- **Web**: axum 0.8, tokio
- **Database**: redb 2 (pure Rust, ACID, no C dependencies)
- **LDAP**: Custom implementation using asn1-rs for BER/DER codec
- **Crypto**: chacha20poly1305, ed25519-dalek, x25519-dalek, argon2 (all pure Rust)
- **TLS**: rustls (no OpenSSL)
- **NATS**: async-nats
- **CLI**: clap 4
- **Container**: `FROM scratch` (fully static musl binary)

## Build

```bash
# x86_64 Linux (musl static)
cargo build --release --target x86_64-unknown-linux-musl

# ARM64 Linux (MikroTik, Storebase)
cargo build --release --target aarch64-unknown-linux-musl

# Container (scratch)
podman build --platform linux/arm64 -t registry.gt.lo:5000/amo:edge .
podman push --tls-verify=false registry.gt.lo:5000/amo:edge

# macOS development
cargo build
cargo test
```

## Deploy

AMO runs as a container managed by mkube's deploy controller.

```bash
# Push to registry -- mkube auto-updates the pod
podman push --tls-verify=false registry.gt.lo:5000/amo:edge
```

### Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 8080 | HTTPS | REST management API |
| 389 | LDAP | LDAP (with StartTLS) |
| 636 | LDAPS | LDAP over TLS |

## Configuration

```toml
# amo.toml
[server]
listen_addr = "0.0.0.0:8080"
db_path = "/var/lib/amo/amo.redb"

[cluster]
name = "gt"
primary = true

[nats]
url = "nats://nats.gt.lo:4222"

[mkube]
url = "http://192.168.200.2:8082"
namespace = "amo"

[ldap]
listen_addr = "0.0.0.0:389"
tls_listen_addr = "0.0.0.0:636"
base_dn = "dc=amo,dc=lo"

[tls]
cert_file = "/etc/amo/tls.crt"
key_file = "/etc/amo/tls.key"
```

## Relationship to CloudIdOperator

AMO is the identity source of truth. CloudIdOperator reads from AMO (via NATS watch) and serves SSH keys and user metadata to machines on boot via an Afterburn-compatible EC2 metadata endpoint. See the [CloudIdOperator README](../cloudid/README.md) for details.

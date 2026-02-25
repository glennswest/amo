# CLAUDE.md -- AMO (Associate Manager Operator)

## Core Rules

1. **All changes are approved.** Do not ask for confirmation before making changes. Execute the work.
2. **Every change must be committed to GitHub.** Commit early, commit often.
3. **Push after every logical unit of work.**
4. **Commit first, test after.** If tests fail, fix and commit the fix separately.
5. **CHANGELOG.md must be maintained.** Every change logged with date, description, and category.
6. **Documentation must stay current.** Code and docs ship together.
7. **This file is the work plan.** Update task lists as you progress.
8. **No sensitive information in commits.** Scan every change for secrets.
9. **Preserve context at all times.** Commit and push frequently.
10. **Follow semantic versioning.**

---

## Engineering Principles

### Self-Healing and Consistency

**This is the most critical principle.** When any error or inconsistency is discovered:

1. **Always add automated detection** -- if you find a bug, add code that detects the condition at startup and during operation
2. **Always add automated correction** -- if the condition is fixable, fix it automatically rather than requiring manual intervention
3. **Add consistency checks at every boundary** -- startup, sync, API response, LDAP response
4. **Log what was detected and how it was fixed** -- never silently fix things
5. **Never leave a known failure mode without a self-healing path** -- if something can go wrong, add code to detect and recover

Examples:
- If a user's group membership is inconsistent between the groups table and the user's groups field, fix it automatically on detection
- If redb indexes are stale, rebuild them on startup
- If NATS sync falls behind, detect the gap and request a full resync
- If an LDAP entry doesn't match the redb record, update the LDAP response to match redb (source of truth)
- If a cluster's Ed25519 public key is missing but we have signed resources from it, log a warning and queue for resolution

### Defensive Coding

- Validate all inputs at API boundaries (REST, LDAP, NATS messages)
- Use `Result<T>` everywhere, never `unwrap()` in production paths
- Every `match` on an enum must handle all variants (no `_ =>` in production code)
- Timeouts on all network operations (NATS, mkube HTTP, LDAP connections)
- Graceful degradation: if NATS is down, serve from local redb; if mkube is down, use cached BMH data
- Never panic on bad data from external sources (NATS messages, mkube API, LDAP clients)

### Testing

- Every bug fix must include a test that would have caught it
- Integration tests for all API endpoints
- LDAP protocol tests with real BER-encoded messages
- Crypto tests with known test vectors
- Sync tests with simulated NATS delays and failures

---

## Build Instructions

### Development (macOS)

```bash
cargo build
cargo test
cargo clippy
```

### Release Builds

```bash
# x86_64 Linux (standard Linux servers)
cargo build --release --target x86_64-unknown-linux-musl

# ARM64 Linux (MikroTik RouterOS, Storebase, ARM servers)
cargo build --release --target aarch64-unknown-linux-musl
```

Both produce fully static binaries (no libc dependency) suitable for `scratch` containers.

### Container Build

```bash
# Build binary for target platform
CGO_ENABLED=0 cargo build --release --target aarch64-unknown-linux-musl

# Build container
podman build --platform linux/arm64 -t registry.gt.lo:5000/amo:edge .

# Push to registry (mkube auto-updates)
podman push --tls-verify=false registry.gt.lo:5000/amo:edge
```

### Cross-Compile Targets

| Target | Platform | Use Case |
|--------|----------|----------|
| `x86_64-unknown-linux-musl` | x86_64 Linux | Standard servers, VMs |
| `aarch64-unknown-linux-musl` | ARM64 Linux | MikroTik RouterOS containers, Storebase, ARM servers |

Both targets use musl libc for fully static binaries. No OpenSSL -- rustls for TLS. No SQLite -- redb for storage. Pure Rust, zero C dependencies.

### Dockerfile

```dockerfile
FROM scratch
COPY amo /amo
COPY config.toml /etc/amo/config.toml
EXPOSE 8080 389 636
ENTRYPOINT ["/amo", "serve", "--config", "/etc/amo/config.toml"]
```

### Deploy

AMO is deployed as a container via mkube's deploy controller. Push to registry and mkube handles the rest:

```bash
podman push --tls-verify=false registry.gt.lo:5000/amo:edge
```

The deploy controller monitors the registry for new images, pulls updates, and restarts the container.

---

## Version Management

Follow [Semantic Versioning 2.0.0](https://semver.org/).

### Version Locations
```
Cargo.toml  -> version = "X.Y.Z"
VERSION     -> X.Y.Z
```

### Version Bump Workflow
1. Determine bump type (major/minor/patch)
2. Update version in all locations
3. Update CHANGELOG.md
4. Commit: `chore(release): vX.Y.Z`
5. Tag: `git tag vX.Y.Z`
6. Push tag: `git push origin vX.Y.Z`

---

## Architecture

### Key Directories
```
src/store/      -- redb storage backend + encrypted wrapper
src/models/     -- K8s-compatible resource types (Organization, User, Group, Role, etc.)
src/api/        -- axum REST handlers, auth middleware, watch endpoint
src/ldap/       -- Native LDAP server (RFC 4511, BER codec, filter engine)
src/sync/       -- NATS JetStream federation, mkube sync, BMH watcher
src/crypto/     -- Ed25519 signing, X25519 exchange, XChaCha20 encryption, Argon2 passwords
src/rbac/       -- Permission resolver, org hierarchy traversal, built-in roles
src/cache/      -- In-memory metadata cache
src/cli/        -- CLI subcommands
tests/          -- Integration + unit tests
```

### Tech Stack
- **Language**: Rust (edition 2021)
- **Web**: axum 0.8, tokio
- **Database**: redb 2 (pure Rust, ACID, no C deps)
- **LDAP**: Custom ASN.1/BER codec (asn1-rs)
- **Crypto**: chacha20poly1305, ed25519-dalek, x25519-dalek, argon2
- **TLS**: rustls
- **NATS**: async-nats
- **CLI**: clap 4
- **Build**: musl static, `FROM scratch` container

### Key Commands
```bash
cargo build                                    # Dev build
cargo test                                     # Run tests
cargo clippy                                   # Lint
cargo build --release --target x86_64-unknown-linux-musl    # x86_64 release
cargo build --release --target aarch64-unknown-linux-musl   # ARM64 release
```

---

## Work Plan

### Current Version: `v0.0.0` (not started)

### Phase 1: Scaffolding
- [ ] Initialize Cargo project with feature flags
- [ ] Define all model types (Organization, User, Group, Role, RoleBinding, HostAccess, HostGroup, Cluster)
- [ ] Implement K8s-compatible TypeMeta + ObjectMeta + Spec + Status wrappers
- [ ] redb Store trait + implementation with table definitions
- [ ] TOML config parsing
- [ ] axum server skeleton with health check endpoint
- [ ] Ed25519 + X25519 keypair generation (`amo init`, `amo keygen`)
- [ ] Startup consistency checks: verify redb integrity, rebuild indexes if stale
- [ ] Tracing/logging setup

### Phase 2: Core CRUD API
- [ ] Generic K8s-style REST handler (list, get, create, update, delete)
- [ ] Input validation for all resource types
- [ ] Audit log (who changed what, when)
- [ ] Watch endpoint (newline-delimited JSON, `?watch=true`)
- [ ] API discovery endpoints (`/api/v1`, `/version`, `/healthz`)
- [ ] Consistency: validate org references exist on user/group create
- [ ] Consistency: cascade-check on org delete (warn if users exist)
- [ ] Self-healing: orphaned resources detected and logged at startup

### Phase 3: Encryption
- [ ] XChaCha20-Poly1305 encrypted wrapper for redb
- [ ] Master key management (passphrase, keyfile, env var)
- [ ] Vault API (seal/unseal, secret CRUD)
- [ ] Ed25519 resource signing on write
- [ ] Signature verification on read
- [ ] Key hierarchy derivation
- [ ] Consistency: verify all encrypted values are decryptable at startup
- [ ] Self-healing: if a resource signature fails verification, log and quarantine

### Phase 4: RBAC Engine
- [ ] Org hierarchy traversal (dot-separated name prefix scanning)
- [ ] Built-in role definitions (org-admin, org-member, host-admin, user-admin, viewer, ssh-only)
- [ ] Role binding evaluation with sub-org inheritance
- [ ] Permission resolver (walk up org tree)
- [ ] JWT auth middleware for REST API
- [ ] Self-healing: if a role binding references a deleted role, log and mark inactive

### Phase 5: LDAP Server
- [ ] ASN.1/BER codec for LDAP protocol messages (RFC 4511)
- [ ] TCP listener with TLS (LDAPS port 636, StartTLS port 389)
- [ ] Bind operation (simple + SASL PLAIN/EXTERNAL)
- [ ] Search operation (base, one-level, subtree scopes)
- [ ] LDAP filter parser and evaluator (and, or, not, eq, substring, present)
- [ ] Add, Modify, Delete, ModifyDN operations
- [ ] DIT mapping (org tree -> LDAP tree)
- [ ] Object class support (inetOrgPerson, posixAccount, groupOfNames, posixGroup, ldapPublicKey)
- [ ] LDAP access control (maps to AMO RBAC)
- [ ] AMO-specific schema extensions (amoOrg, amoHostAccess attributes)
- [ ] Connection tracking and status endpoint
- [ ] Consistency: LDAP responses always reflect current redb state (no stale cache)
- [ ] Self-healing: close stale LDAP connections after timeout

### Phase 6: CLI
- [ ] All subcommands: org, user, sshkey, group, role, rolebinding, access, hostgroup, cluster, token, vault, resolve, audit, ldap, export, import, keygen
- [ ] Table/JSON/YAML output formatters
- [ ] `amo resolve host/ip` diagnostics
- [ ] `amo ldap test-bind` for LDAP testing
- [ ] Bulk import/export (LDIF, JSON, YAML)
- [ ] Interactive password input for `amo user passwd`

### Phase 7: NATS Federation
- [ ] NATS JetStream KV bucket initialization per resource type
- [ ] Local write -> sign -> encrypt -> NATS KV publish
- [ ] NATS KV watch -> verify signature -> decrypt -> update local redb
- [ ] Mirror/source stream setup for cross-cluster replication
- [ ] Conflict resolution (resource_version + cluster_origin)
- [ ] Encrypted NATS payloads (X25519 key exchange + XChaCha20-Poly1305)
- [ ] Cluster registration and public key exchange
- [ ] Self-healing: detect sync gaps, request full resync when needed
- [ ] Self-healing: if NATS disconnects, queue writes locally, replay on reconnect
- [ ] Consistency: compare resource counts across clusters, alert on divergence

### Phase 8: mkube Sync
- [ ] Outbound sync: AMO resources -> mkube namespace as ConfigMaps
- [ ] Reconciliation loop with error recovery
- [ ] Self-healing: if mkube is unreachable, retry with exponential backoff

### Phase 9: Integration & Hardening
- [ ] Unit tests for all modules
- [ ] Integration tests (REST API, LDAP bind+search, crypto, sync)
- [ ] Cross-cluster federation test (two instances + NATS)
- [ ] Offline operation test (disconnect NATS, verify local ops, reconnect)
- [ ] Security tests (encrypted values, signatures, NATS payloads)
- [ ] Container image (scratch, multi-arch)
- [ ] Deploy scripts + mkube pod manifest
- [ ] Performance testing (LDAP search latency, API throughput)

### In Progress
<!-- - [ ] (started YYYY-MM-DD) Task description -->

### Completed
<!-- - [x] Task description -->

---

## Lessons Learned

- **Self-healing is not optional.** Every known failure mode must have automated detection and correction. A bug that requires manual intervention will waste days. A bug that self-heals wastes minutes.
- **Consistency checks at startup.** Verify database integrity, rebuild indexes, detect orphaned resources, validate encrypted data is decryptable.
- **Consistency checks at sync boundaries.** When receiving data from NATS or mkube, validate before applying. Never trust external data blindly.
- **Log everything fixable.** When self-healing kicks in, log what was wrong and what was done. This builds a trail for understanding systemic issues.
- **Test the failure paths.** Unit tests for happy paths are necessary but insufficient. Test what happens when NATS is down, when redb is corrupted, when an LDAP client sends malformed data.

---

## Reminders

- Never leave work uncommitted
- Never skip the changelog
- Never let docs drift from code
- Never commit secrets
- Always add self-healing code when fixing bugs
- Always add consistency checks at boundaries
- Every bug fix needs a test
- Update this work plan before, during, and after tasks
- Commit the work plan itself -- it IS the recovery mechanism

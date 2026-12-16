# orca-memory-openviking

Connect a bot in [the Orca fork](https://github.com/scccy/orca) to OpenViking.
Each bot uses its own OpenViking USER identity. Project trees can be shared
read-only after an operator configures their permissions.

This plugin uses the fork's Manifest v2 `contributes.memoryProviders` API.
The host must support that extension. A matching version number alone does
not establish compatibility. The ID is `memory-openviking` and the provider
ID is `openviking`.

Install the repository root directly. The ESM worker uses Node's built-in
`fetch`, `node:crypto` and a JSON import. No build or dependency installation
is needed.

## Repository layout

```
orca-memory-openviking/
├── orca-plugin.json   # manifest: provider descriptor, admin/bot config schema
├── worker.mjs         # the whole provider implementation (pure ESM, no deps)
├── verify.mjs         # node:test contract suite against a fake local OpenViking
├── package.json       # metadata only: zero dependencies, "type": "module"
├── README.md
├── LICENSE            # MIT
└── .gitignore
```

Everything the plugin needs at runtime is `orca-plugin.json` + `worker.mjs`.
`verify.mjs` and `package.json` exist for testing and metadata and
are not loaded by Orca.

## Install and run

Use the CLI belonging to the fork and connect to the host that will run the
bot. Choose a single installation source to avoid duplicate providers.

- Git repository (the host must have read access)

  ```sh
  orca plugin install scccy/orca-memory-openviking
  ```

- Local checkout, from the directory containing `orca-plugin.json`

  ```sh
  orca plugin validate .
  orca plugin inspect .
  orca plugin install .
  ```

The worker runs with the host user's permissions. The first install returns
`approval_required` with the requested access and a fingerprint. Check the
source and permissions before running the exact command printed with
`--approve <fingerprint>`. If validation reports an unknown
`memoryProviders` contribution, switch to the fork's CLI and a host with the
same extension.

For development, use `orca plugin dev load .` instead of installing a copy.
Review the grants and approve the development folder when prompted.
Use `orca plugin dev reload .` after edits.

### First connection

1. Open **Settings → Memory → Installed memory plugins**, enable OpenViking
   and save the API origin and account. Use a distinct OpenViking account
   per installation if bot IDs can repeat. Loopback refers to the machine
   running the plugin.
2. Choose one way to authenticate. With an account ADMIN key, save it and
   select **Diagnose** to check the administrator identity. Without an ADMIN
   key, skip this step and supply an existing dedicated USER key per bot.
3. In the bot's **External memory** page, enable external memory and choose
   **OpenViking**. Save the matching USER key or use **Auto-provision bot
   key** once for a new bot. Existing OpenViking users need the exact user
   ID described under [Backend contract](#backend-contract).
4. Run **Test recall** on that page using a distinctive phrase indexed for
   this bot. Empty results alone do not establish connectivity. For a fresh
   account, complete a turn with a synthetic note and wait for indexing.
   Repeat with a second bot to check isolation. Keep shared trees off until
   their permissions have been verified.

## Configuration

Orca stores credentials in the host's secret store. Keep keys out of
the manifest, shell history, source files and logs.

**Per installation**

| Key          | Type    | Required | Meaning                                                                |
| ------------ | ------- | -------- | ---------------------------------------------------------------------- |
| `endpoint`   | url     | yes      | API origin. HTTPS, or HTTP only on `localhost`/`127.0.0.1`/`[::1]`.    |
| `account`    | string  | yes      | OpenViking account ID checked against `/health`.                      |
| `adminToken` | secret  | no       | Account **ADMIN** key, used only for provisioning and admin status.    |
| `sharedTree` | boolean | no       | Opt in to reading operator-managed `viking://resources/orca/...` trees. |

**Per bot**

| Key      | Type   | Required | Meaning                                |
| -------- | ------ | -------- | -------------------------------------- |
| `botKey` | secret | yes      | Dedicated **USER** key, entered manually or provisioned. |

`autoProvisionBotKey` is declared `true`, so the provider can create the bot's
dedicated USER and return its key. The `provisionBotKey` method calls
`POST /api/v1/admin/accounts/<account>/users` with the ADMIN key, verifies the
returned `account_id`/`user_id`, and reports `{ botSecrets: { botKey } }` for
Orca to store. Provisioning **registers a new USER and never rotates an existing
key**. Even if the host labels the button **Rotate bot key** for an existing
user, rotate the key on the server and save the replacement in Orca.
[Some server configurations](https://github.com/volcengine/OpenViking/blob/435740bffe4c27b4a76979998ab3002d1047f475/openviking/server/routers/admin.py#L969-L1003)
can register the user without returning a key. In that case, supply the USER
key manually. With only a USER key configured, installation-wide diagnostics
will show `unconfigured` because the ADMIN key is absent. Use the bot's
**Test recall** instead.

Root keys, admin keys and mismatched users are rejected for bot data. Each
connection re-reads `/health` and requires `auth_mode: api_key`, the configured
`account_id`, and `role: user` with `user_id` equal to the derived identity.

## Verification

```sh
node --test verify.mjs    # contract suite, no build step, no install step
npm test                  # identical: runs node --test verify.mjs
orca plugin validate .    # offline manifest/content check
```

The suite boots a fake OpenViking on loopback and asserts the identity, scoping,
write/recall/forget and provisioning behaviour. It needs Node 20.10+ (the worker
uses JSON import attributes, `with { type: 'json' }`). These tests use a
loopback fixture. A real deployment still needs a separate connectivity and
permissions check.

Before release, provision A/B on a disposable server, write one item as A, and
verify direct B reads of A's item return HTTP 403. Grant A read on one project
tree only, verify B gets 403 and A cannot modify it, then wait for indexing and
check a deep recall of a known document against L0, L1 and L2. Confirm A can
forget its own item. Revoke A's share and check access after the server updates
its ACL index.

## Backend contract

Targets [OpenViking 435740bf](https://github.com/volcengine/OpenViking/tree/435740bffe4c27b4a76979998ab3002d1047f475/docs/en/api).
Requires API-key authentication and authenticated **/health** identity fields
([server implementation](https://github.com/volcengine/OpenViking/blob/435740bffe4c27b4a76979998ab3002d1047f475/openviking/server/routers/system.py#L51-L97)).
Requests time out after four seconds and reject redirects.

Let H(s) be the first 32 lowercase hex characters of SHA-256 of UTF-8 s.
Each bot owns `viking://user/orca-H(botId)/resources/orca/` with subdirectories
`private` and `projects/H(projectKey)`. Project keys come from Core.
Writes use Markdown. Forget takes an exact item URI and corresponding scope.
Automatic retention writes the user and assistant messages per turn, to the
bot's project if present or otherwise to private storage. No session-scratch
uploads. Search uses `search/find` on each authorized root, L0 abstracts,
L1 overviews and, in deep mode, L2 text. Files are indexed asynchronously.

Every returned hit is re-checked against its root before its text is read
(`uriGuard`), so a search result can never widen the caller's scope.

**Shared resources are opt-in.** Before enabling, an operator must set
`acl.enabled=true` (default false), prepare each
`viking://resources/orca/H(projectKey)` tree on case-sensitive storage,
and set restricted ACLs granting only read to the selected users. See
[resource ACLs](https://github.com/volcengine/OpenViking/blob/435740bffe4c27b4a76979998ab3002d1047f475/docs/en/api/12-acl.md).
Do not inherit the public root grants. The plugin checks effective read access
on the tree and returned hits, never writes to shared resources and never
retries as ADMIN. Missing, inaccessible or overprivileged trees can prevent
recall. The scope description reports potential bindings. Actual read access
requires opt-in and backend authorization. The plugin does not implement Orca's
admin KB sync/link API, so `sharedKnowledgeBase` is false. Manage ingestion and
grants on the server. No direct MCP server or administrative credentials are
forwarded to agents.

## Source and compatibility

This repository is maintained independently. The original
[provider source](https://github.com/scccy/orca/tree/125b6401da229c0650792d1216552b6e6b905062/src/packages/orca-memory-openviking)
came from [scccy/orca#12](https://github.com/scccy/orca/pull/12).
The worker implements the fork's `memoryProviders` contract for status,
scopes, key provisioning, recall, turn hooks, write, forget and browse.
The manifest requires `manifestVersion: 2`, `pluginApi: 1`,
`execution: trusted-worker` and `engines.orca: >=1.4.307`.

[MIT license](LICENSE).

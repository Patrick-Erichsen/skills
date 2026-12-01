# Seed Model Configuration into an Isolated Gateway

## 1. Establish the transfer boundary

Resolve source and target config files, state roots, agent directories, gateway
addresses, and service owners. Require distinct canonical paths. Preserve the
target gateway auth, port, bind address, public URL, paired devices, workspace,
and agent entries. Record protected-field hashes without logging their values.

Default new test gateways to scoped seeding. Choose one mode before copying:

- Use scoped seeding for a new test gateway. Copy only model/provider settings,
  the selected model and aliases, and the credentials required for them.
- Use a full copy only when the user explicitly requests comprehensive testing
  with existing state. Import a plain home with `ocm adopt import` or `ocm migrate`;
  clone it with `ocm env clone` when the source is already managed by OCM.

Do not import channels, cron jobs, hooks, sessions, memory, browser profiles,
MCP authorization, or unrelated integrations in scoped mode. Keep the source
read-only. Done when the allowed fields and protected state are explicit.

## 2. Read configuration and credential ownership

Inspect `models`, `auth.profiles`, `auth.order`, `agents.defaults.models`,
`agents.defaults.model`, and the selected source agent's model override. Prefer
the effective selected agent model over the global default. Copy neither the
source agent roster nor its workspace paths.

On the target, inspect the effective primary, fallbacks, existing session pin,
provider plugin, runtime and credential owner for the agent that will do the
work. Inspect its effective override policy separately. On current builds,
`agents.defaults.models` stores aliases and per-model settings, not permissions;
`agents.defaults.modelPolicy.allow` restricts explicit overrides, and an
agent-specific policy replaces that default. On legacy builds, check the
installed version's migration rules before touching a model map. Preserve
policy and plugin restrictions; do not copy, clear or widen them to pass a test.

Resolve credential ownership using the installed build's code or supported
export API. Do not assume every build stores credentials in the same database.
For builds with SQLite auth cells, inspect the source read-only:

- Agent-local: `auth_profile_store.store_json`, row `store_key = primary`.
- Shared state: `config_machine_state.value_json`, key `authProfiles.store`.
- Shared owner metadata: key `auth.sharedStore` in `config_machine_state`.

Read only named profiles required by the selected configuration. Do not copy
an entire agent database: it can contain conversation history and memory.
Keep secret values in process memory, not reports, shell arguments, or logs.
Copy static API keys only when authorized and not marked nonportable. Use
supported login or clone behavior for OAuth; do not transplant refresh tokens.

For SecretRefs, resolve their actual owner and copy only the referenced names.
Preserve their scope, kind, and host restrictions. Inline source keys must be
treated as secrets and moved to a protected target store when supported.
Done when each required provider has a portable credential or a named blocker.

## 3. Prepare the target using its existing owner

Verify that the intended provider plugin is installed and permitted. Use its
supported setup only within the target's existing authorization; a policy
mismatch is not permission to enable a blocked plugin. Inspect the installed
CLI help and Gateway RPC schemas before writes because ownership rules vary.

Prefer the running target's authenticated management API. When a CLI requires
exclusive offline ownership, stop only the target through its service owner.
If the CLI rejects a mismatch with another installed Gateway service, do not
uninstall that service, bypass the guard, or write auth tables directly. Use
the target's supported online API instead. Restart only the stopped target.

For protected named secrets, the supported CLI pattern is:

```sh
openclaw secrets store set SECRET_NAME --kind secret
```

Supply the value on stdin using an in-memory subprocess input, with explicit
target state/config environment. Preserve host restrictions with the installed
command's supported flags. Do not print the value to construct a shell command.
Done when required plugins and named secrets exist in the target.

## 4. Import API keys through the online model API

Authenticate an official Gateway client to the explicit target URL with the
target's token read into memory. Use the intended target agent and the required
operator scope. For a source checkout, its `src/gateway/call.ts` client is a
supported internal transport; inspect that build's API before using it.

The verified request shape is:

```js
await callGateway({
  url: targetUrl,
  expectUrl: targetUrl,
  token: targetTokenReadInMemory,
  config: targetConfig,
  method: "models.authSetApiKey",
  params: { provider, apiKey: sourceKeyReadInMemory, agentId: targetAgentId },
  scopes: ["operator.admin"],
  timeoutMs: 90000,
});
```

Import sequentially and retain each returned `profileId`. The online API may
choose a new ID such as `provider:manual`; remap auth order and profile-based
references instead of assuming source IDs survive. Do not pass a forced
`profileId` unless the installed API explicitly supports it.

Avoid `gateway call --params` for secret payloads: command-line arguments are
observable. Use an official client with in-memory values or a documented
protected stdin/file mechanism. Sanitize failures before printing them.
Done when the target API confirms every selected credential write.

## 5. Apply the model configuration

Read `config.get` from the target and retain its current hash. Send
`config.patch` with `baseHash`, a JSON `raw` patch, and only the allowed fields:

- `models`, including provider connection settings and target SecretRefs.
- Only the required aliases and per-model settings in `agents.defaults.models`.
- The effective source agent model as the target default.
- Auth ordering and credential references remapped to returned target IDs.

Merge selected metadata without deleting unrelated entries. Never replace the
whole target config or overwrite target policy with a source or fixture default.
Account for a possible target reload or restart, then reconnect to the same
endpoint. Fail on concurrent modification rather than overwriting a newer config.

Done when the saved patch is valid, required SecretRefs resolve, and protected
settings and browser pairing match their pre-transfer values.

## 6. Prove readiness

Check target `health`, `models.authStatus`, and `models.list` using the intended
agent. Compare the runnable provider catalog with the intended model; a picker
entry, alias or auth profile is not proof the model can answer. Report unknown
model (discovery), override refused (selection policy), and provider rejected
credentials (authentication) separately. Do not infer one from another.

First test the route the user will use. For a chat demo, send a short, fresh
challenge in the intended agent's chat without selecting a model explicitly.
Verify a new reply to that input, the effective provider/model from the run,
and any fallback. An installation greeting is not a user turn. If a specific
provider is required, a fallback to a different provider is not a pass.

If the task also needs explicit model selection, verify that the override is
permitted and run a separate bounded probe on a build supporting this command:

```sh
openclaw infer model run --gateway --agent TARGET_AGENT \
  --model PROVIDER/MODEL --prompt "Reply with exactly: PROVIDER-PROOF-OK" --json
```

Execute with explicit target state/config/port or the OCM environment wrapper.
Require a successful response, the intended provider/model, and the expected
text. A populated model selector alone does not prove working authentication.

Open an authenticated dashboard and wait for the main application to render.
Check visible model selection, Connected state, and page errors. Do not let a
wait for `Connect` match `Connected` before the app loads. Keep one-time links
and bearer URLs private.

Recheck protected target state and the read-only source. Report only sanitized
proof: target agent, input marker, reply, observed provider/model, and any route
not tested. Do not read back secret values to prove readiness. Start recording
only after the needed route passes; otherwise state the failed layer and its
owner. Leave the preview running for its agreed lifetime.

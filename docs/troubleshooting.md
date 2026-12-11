# Troubleshooting

## CLI starts, but LCU is missing

Run `lcu-auto doctor --json` and inspect `lcu-auto config paths`. Install upstream LCU first, or pass `--lcu-dir` to its installation prefix/release directory. `--lcu-command` changes the executable only; the compatible shared adapter must still be available.

CLI portability does not imply an installed desktop backend. Follow the [platform boundary](compatibility.md), especially on Windows, Intel Mac, Wayland or headless hosts.

## Computer Use is not active

Observe the target through the documented `cua.getApp(...)` or `app.getAXState()` before input after a cancellation/reset. Do not search for an extra `get_app_state` MCP tool: that is an upstream internal name.

A normal successful call within the _same execution context_ should not invalidate the next call's app binding. However, a new MCP transport with no stable conversation identifier gets its own runtime. If `finder is not defined` (or another lost JavaScript variable) appears in a scheduled/background task, first distinguish a new context from a broken upstream Runtime; do not assume the previous binding exists. Follow upstream first-call setup, then reacquire the app in each subsequent `js` call, observe the current UI and batch related actions when safe. If the last action might have happened, observe before retrying. Report the client type and sanitized lifecycle metadata if bindings vanish **within a confirmed reused context**. Do not attach private window text or screenshots to a public issue.

## Common JavaScript REPL errors

Upstream `cua_repl` evaluates `js` snippets as top-level REPL statements inside a sandboxed runtime so lexical bindings can persist across calls in the same context. LCU Auto forwards upstream syntax and runtime errors unchanged:

- `Illegal return statement`: do not write top-level `return`; emit text or structured values with `nodeRepl.write(value)`.
- `require is not defined` or `EPERM` when opening `/tmp/...`: CommonJS `require` and arbitrary `/tmp` file writes are unavailable inside the REPL sandbox. Emit captured images with `await nodeRepl.emitImage(image)` instead of saving temporary screenshot files.
- `keyNotFound(...)`, `get_app_state` warnings, or missing methods such as `app.getState` / `cua.listBrowsers`: use only the exact key names and surface methods documented by the `await cua.getState()` or `await cua.getApp(...)` tool output; re-read an app's accessibility state after a `get_app_state` warning with `await app.getAXState()` (there is no `app.getState()` method or `get_app_state` MCP tool).
- `Ambiguous app identifier`: when multiple bundles share a `CFBundleIdentifier` (for example, an installed app alongside a mounted installer volume), pass the exact application bundle path such as `/Applications/Example.app` to `cua.getApp(...)`.

## Upstream denies the current browser URL

An error such as `Computer Use is not allowed on the current browser URL` is an upstream desktop-policy refusal. LCU Auto forwards the upstream tool result; it does not maintain a URL denylist for native browser control. Follow any instruction in that result to stop operating the target.

The message alone does not identify the deciding module, the matched rule, or whether the browser is on the original URL or a redirect. It does not establish that the website is unavailable or that its entire domain is blocked. A generic `INVALID_ARGUMENT` error code also does not identify the policy owner.

Keep these independent layers separate:

| Layer                              | What it controls                                                                                                                                                            |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Broker bearer/OAuth authentication | Whether a client may invoke this MCP server. Authentication failures are diagnosed separately from a returned desktop tool error.                                           |
| Native-app consent and `--scope`   | Whether a recognized request may grant control of an application, and how long that grant persists.                                                                         |
| Operating-system permissions       | Screen Recording, Accessibility and other permissions required by the desktop runtime.                                                                                      |
| `--chrome` and `--allow-origin`    | The opt-in upstream browser-extension path and its exact-origin approval requests. These flags do not override policy for a native browser selected with `cua.getApp(...)`. |
| Upstream page policy               | Whether the runtime permits Computer Use on the current browser page. LCU Auto preserves this decision.                                                                     |

Reauthorizing the MCP client or granting app consent again does not override a page-policy refusal. `js_reset` replaces execution state; it does not grant access to a prohibited page. Do not automatically retry, reset, switch control paths or weaken guards in response to an explicit refusal.

For diagnosis, record the LCU Auto version, installed LCU/desktop-app version and whether the call used native-app or browser-extension control. Use `lcu-auto --version`, `lcu-auto doctor --json` and the installed runtime's version information. These checks identify software and adapter availability; they do not prove desktop access.

The broker's `operation_finished` event reports `error` and `interrupted`. An error without interruption means the upstream call returned an error result; it is not proof of a particular URL rule. Production logs intentionally omit tool bodies, full URLs and screenshots. Keep any original result needed for a private investigation separate from public reports, and redact user data. Use a synthetic upstream fixture to test result preservation and absence of automatic retries without accessing a restricted page.

The adapter boundary is in [`src/lcu.ts`](https://github.com/yoyooyooo/lcu-auto/blob/5c4f9092d5abf80f5c5e238f9d24fde231659be5/src/lcu.ts), and execution/return handling is in [`src/session.ts`](https://github.com/yoyooyooo/lcu-auto/blob/5c4f9092d5abf80f5c5e238f9d24fde231659be5/src/session.ts). Follow the installed upstream runtime's source or supported diagnostics to locate its policy decision. If that evidence is unavailable, report the decision layer as unresolved instead of assigning it to a guessed domain rule.

## Too many contexts or lost bindings

Discovery and HTTP transports have different limits from execution contexts. Repeated ChatGPT connections in one conversation should share one context. If a client sends inconsistent conversation IDs, the broker rejects the mismatch instead of mixing state.

Idle contexts are reclaimed after ten minutes. Local stdio bridges keep their broker connection alive. When the execution-context limit is reached, the HTTP broker first retires the oldest idle, previously used _transport-owned_ context for the same authenticated owner, together with its MCP transport. In-flight requests and contexts associated with an explicit conversation identifier are never evicted for capacity. A retired transport may return an expired-session error if reused; reconnect and observe the desktop before another action, since its JavaScript bindings are gone. If all slots belong to active calls or protected conversations, capacity is still rejected. Raising limits without understanding ownership can hide a leak.

## Session is closed, even after reconnecting or reinstalling the desktop app

An HTTP reconnect preserves the logical conversation; it does not restart the broker or repair a broken execution context. Reinstalling ChatGPT.app also does not restart an already-running LCU server. A health response of `ok: true` only confirms that the broker is reachable, not that its desktop worker or system permissions are ready.

On 0.4.1 or later, explicitly call the MCP `js_reset` tool. It closes and replaces that context's owned LCU runtime without replaying any previous action. JavaScript bindings are discarded; select and observe the target again before input. If old-process teardown cannot be confirmed, reset remains fail-closed and reports the error rather than overlapping runtimes.

For a pre-0.4.1 broker, rebuild/update first and restart the user service. `lcu-auto service restart --force-disconnect` disconnects all contexts on that broker; use it only when accepting that interruption. There is no need to recreate OAuth credentials just to repair an execution context.

Reset and restart do not grant Accessibility or Screen Recording permissions. When intentionally reauthorizing a reinstalled app, make one harmless observation request, finish the native permission flow locally, then explicitly reset and observe again if the earlier call timed out. Do not keep replaying UI actions while permission readiness is unknown.

## Token file rejected

Use `lcu-auto token` to create a new file; it refuses overwrite. Unix files must be owned by your user and not accessible to group/others. Symlinks are rejected. On Windows, restrict the file's ACL to your account. Do not print the token to diagnose it.

## OAuth 401 versus service 503

401 means credentials are missing/invalid or the edge rejects authentication. 503 can mean the signing-key service is temporarily unreachable. A temporary 503 is not a reason to reauthorize or loosen the policy. Check Access configuration, audience, preserved Host and network reachability without logging JWTs.

## Input succeeded but text is wrong

The current live macOS baseline showed `typeText` dropping some non-ASCII text in one test app. Prefer the upstream native `app.paste` for Unicode/multiline content and verify the resulting UI or saved file. The adapter does not rewrite user code or retry inputs automatically.

## Service cannot start or stop

Use `service status`, then the native manager logs. Ensure the port is free and the installed Node/CLI/config paths still exist. A GUI login may not inherit your shell environment. Stop/restart refuses active or unreadable sessions unless `--force-disconnect` is explicit.

Do not start a second standalone runtime as a workaround while another agent is controlling the same window. Observe the desktop after a crash or timeout before replaying any possible side effect.

[Private security reports](../SECURITY.md) · [Bug reports](https://github.com/yoyooyooo/lcu-auto/issues)

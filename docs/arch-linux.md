# Arch-based Linux: the working OpenCode Infinite stack

This is the tested method for running the OpenCode Infinite plugin on Arch-based distributions
(Arch, CachyOS, EndeavourOS). It uses the Cloudflare WARP app as the exit tunnel, the plugin's
Rust sidecar as the recovery engine, and `oc` as the Linux control panel and troubleshooter.

The stack is:

```text
OpenCode (CLI/TUI/server)
  └─ plugin: ~/.config/opencode/plugins/opencode-infinite
       └─ infinite-sidecar
            ├─ control API  http://127.0.0.1:18130  (Bearer token: control.token)
            ├─ gate proxy   http://127.0.0.1:18120
            └─ WARP lane    warp-cli → http://127.0.0.1:40000
```

Every sidecar control route requires `Authorization: Bearer <token>`. The token is 64 hex chars
in `~/.config/opencode-infinite-plugin/control.token`, written by the sidecar on first start
(mode `0600`) and read automatically by the plugin and by `oc`. Manual `curl` calls need the
header too.

Tested on CachyOS x86_64 with OpenCode `v2.6.7`, plugin `0.6.1`, Rust `1.100.1`,
`cloudflare-warp-bin 2026.9.3927-1`, Node `26.15.0`, npm `12.2.3`, `jq 1.8.2`, `iproute2 7.3.0`.

## 1. Packages

Install the base toolchain from the Arch repositories:

```bash
sudo pacman -S --needed base-devel git curl jq iproute2 nodejs npm rustup
```

Set up Rust (once):

```bash
rustup default stable
```

Install the Cloudflare WARP client:

```bash
# CachyOS repository:
sudo pacman -S --needed cloudflare-warp-bin

# Arch / EndeavourOS (AUR helper):
paru -S cloudflare-warp-bin
```

Do not install `cloudflare-warp` alongside `cloudflare-warp-bin`; they conflict.

This method deliberately uses the WARP app's `warp-cli` proxy on port `40000`. **Do not install
`wireproxy`**: when it is on `PATH`, the sidecar prefers its daemon-free `WARP_DIRECT` tunnel on
port `40001`, and the system-WARP checks below no longer describe the live lane. Verify:

```bash
command -v warp-cli   # must print /usr/bin/warp-cli
command -v wireproxy  # must print nothing
```

`tor` is optional and only needed if you choose the `TOR` mode. It is not required for this
WARP setup.

OpenCode itself is installed separately with its official installer and must be on `PATH`
(`command -v opencode`).

## 2. Configure WARP

Start the daemon, register the device if needed, and force the MASQUE proxy settings the sidecar
expects:

```bash
sudo systemctl enable --now warp-svc

# only register when no device is present
warp-cli registration show 2>/dev/null | grep -q 'Device ID:' || warp-cli --accept-tos registration new

warp-cli --accept-tos tunnel protocol set MASQUE
warp-cli --accept-tos mode proxy
warp-cli --accept-tos proxy port 40000
warp-cli --accept-tos connect
```

Wait until it reports `Connected`, then verify the settings and the real exit:

```bash
warp-cli status
warp-cli settings | grep -E 'Mode:|tunnel protocol:'
curl --proxy http://127.0.0.1:40000 -fsS https://www.cloudflare.com/cdn-cgi/trace \
  | grep -E '^(warp|ip|colo)='
```

The output must contain these values:

```text
Status update: Connected
Mode: WarpProxy on port 40000
WARP tunnel protocol: MASQUE
warp=on
```

If registration returns HTTP `429`, wait 15 minutes before trying again. Re-registering in a loop
only extends the rate limit. `oc repair warp-reg` performs the guarded re-register + reconnect
sequence.

`enable` makes `warp-svc` survive reboots. If you prefer starting the stack by hand after each
boot, use `sudo systemctl start warp-svc` (or `oc on all`) instead and omit `enable`.

## 3. Install the plugin and build the sidecar

From a checkout of this repository:

```bash
PLUGIN_DIR="$HOME/.config/opencode/plugins/opencode-infinite"

mkdir -p "$PLUGIN_DIR"
git archive HEAD plugin | tar -x --strip-components=1 -C "$PLUGIN_DIR"

cd "$PLUGIN_DIR"
npm install --omit=dev --no-audit --no-fund

cd "$PLUGIN_DIR/sidecar"
cargo build --release --locked
```

OpenCode auto-discovers plugins placed in `~/.config/opencode/plugins/`; no entry in
`~/.config/opencode/opencode.jsonc` is needed. Leave your other OpenCode settings untouched.

The built binary is expected at:

```text
~/.config/opencode/plugins/opencode-infinite/sidecar/target/release/infinite-sidecar
```

The plugin looks for the sidecar in `sidecar/bin/` first and then `sidecar/target/release/`, so
the Cargo output above is found without copying it.

Plugin state lives outside the plugin directory, so updating the plugin does not remove it:

```text
~/.config/opencode-infinite-plugin/state.json
~/.config/opencode-infinite-plugin/control.token      # bearer token for the 18130 control API (0600)
~/.config/opencode-infinite-plugin/warp-direct.json   # only when WARP_DIRECT/wireproxy is used
```

## 4. Install `oc` and start the stack

```bash
install -Dm755 plugin/linux/oc "$HOME/.local/bin/oc"
command -v oc
```

Start the three components in dependency order, then pin the lane to WARP:

```bash
oc on all
oc repair lane
oc doctor
```

- `oc on all` starts `warp-svc` (via `sudo`), brings up the WARP proxy on `40000`, starts
  `infinite-sidecar` on `18130`/`18120`, and enables recovery.
- `oc repair lane` forces `mode=WARP`; without it the sidecar may stay in `AUTO` and pick public
  proxies on a later rotation.
- `oc doctor` is read-only. Exit code `0` means no warnings, `1` warnings, `2` critical findings,
  `3` usage error.

Then launch OpenCode normally (quit any already-running OpenCode server first so it reloads the
plugin and its sidecar):

```bash
opencode
```

Inside a chat, `/infinite status` and `/infinite new-ip` should now work through the plugin.

## 5. `oc` command reference

```text
oc                          interactive single-screen panel
oc status                   full ON/OFF card with details
oc doctor [--json]          read-only health check (exit 0 ok, 1 warn, 2 crit, 3 usage)
oc check-update             read-only drift check (exit 0 up to date, 2 update available, 1 error)
oc update [--force] [--plugin-only | --oc-only]
                            fetch+merge origin/main, sync plugin, npm+cargo build, install oc,
                            restart stack, repair lane, doctor; refuses dirty repo without --force
oc on  <component|all>      start one component or the whole stack
oc off <component|all>      stop one component or the whole stack
oc toggle <component>       flip one component
oc repair lane              force mode=WARP
oc repair warp-conn         disconnect → MASQUE → proxy :40000 → connect
oc repair warp-reg          guarded WARP re-register + reconnect
oc repair sidecar           restart the sidecar; refuses to respawn if 18130/18120 stay bound
oc repair rotate            one guarded rotation, only when rotating=false and lane=WARP
oc repair session           stop `opencode serve --service` so the UI can restart cleanly
oc list                     list components
```

Components are `warp-svc`, `warp`, and `infinite`.

Panel keys: `↑/↓` or `j/k` select, `Enter` run, `q` quit with confirmation, `y` confirm an action,
`r` jump to the recommended doctor fix, `Esc` back from doctor, `Ctrl+C` quit immediately. Without
a TTY the numeric fallback menu is used. The panel menu also exposes `Check update` (read-only,
same as `oc check-update`), `Update` (full `oc update`, asks for confirmation), `Pause auto`
(`POST /options {"auto":false}`, asks for confirmation) and `Resume auto` (`POST /options
{"auto":true}`, asks for confirmation). Pause/Resume send the full current options object with only
`auto` changed, then re-read `/status` and print the resulting `options.auto`; on sidecar/auth
failure they print the error and change nothing else.

Environment overrides:

```text
OC_SIDECAR_BIN            sidecar binary path
OC_PLUGIN_DIR             installed plugin dir (default ~/.config/opencode/plugins/opencode-infinite)
OC_REPO                   fork repo dir (default ~/opencode-infinite)
OC_BIN                    installed oc path (default ~/.local/bin/oc)
OC_MIN_SIDECAR_BYTES      stale-binary size floor for check-update/update-drift (default 5000000)
OC_CONTROL_BASE           default http://127.0.0.1:18130
OC_PROXY_PORT             default 40000
OC_WARP_SVC_UNIT          default warp-svc
OC_DOCTOR_BURNED_WARN     default 40
OC_DOCTOR_LOG_WINDOW_MIN  default 15
OC_DOCTOR_LIMIT_WINDOW_MIN default 60 (pending-limit-log scan window)
```

`oc` never reads or stores the sudo password: root actions call `sudo` directly, and sudo prompts
in the terminal as usual. The interactive panel pauses key reading while sudo asks for input.

## 6. Troubleshooting

Run `oc doctor` first. It checks, read-only:

- `warp-svc` systemd state and `warp-cli` registration/status;
- that `127.0.0.1:40000` listens and a live trace through it reports `warp=on`;
- sidecar `/status` JSON (with the `control.token` bearer header), single process, and ports `18130`/`18120`;
- lane (`WARP` preferred; `AUTO/PROXY` flagged), `rotating`, `burned` count, and IP consistency
  between `/status` and the live trace;
- recent `ERR_PROXY_TUNNEL`, `Free usage limit reached`, rotation, registration, and
  WARP-no-answer entries in `~/.local/share/opencode/log/opencode.log`;
- auto-resume state from `/status` and the log: `auto-recovery` (`options.auto`; warn when `true`
  while a limit/429 or cooldown is live), `rate-limited` (`rateLimited=true` or message containing
  `429`), `recovering` (`recovering=true` or `attempt`/`budget` > 0), and `pending-limit-log`
  (`Free usage limit reached` / `You've used today's free messages` in a wider 60-minute window;
  override with `OC_DOCTOR_LIMIT_WINDOW_MIN`). When auto is on and one of these fires, the doctor
  recommends `Esc 2x`, sending no prompt, waiting for `rotating=false` + `rateLimited` gone, or
  using the panel's `Pause auto`.

| Symptom / doctor check | What it means | Safe action |
|---|---|---|
| `warp-svc` crit (`inactive`) | System service is down | `oc on warp-svc` or `oc on all`; check `systemctl status warp-svc` |
| `warp-reg` crit (`Registration Missing`, `Does not exist`) | Device registration was removed or invalidated | `oc repair warp-reg`; if HTTP 429, wait 15 minutes |
| `warp-status` crit (`Unable`, no response) | WARP daemon is up but the device/connection is not usable | `oc repair warp-conn`; if Unable persists, `oc repair warp-reg` |
| `proxy-port` crit (`:40000 not listening`) or `warp-answer` crit | WARP proxy is down or does not pass traffic | `oc repair warp-conn` |
| `sidecar-api` crit / ports down | Control API or gate is not reachable (or token missing/mismatched) | Check `ss -ltnp \| grep -E ':(18130\|18120)\b'`; verify `~/.config/opencode-infinite-plugin/control.token` exists; then `oc repair sidecar` |
| `sidecar-proc` crit (duplicate PIDs) | More than one sidecar; port 18130 is already bound | Identify the owner with `ss -ltnp`; `oc repair sidecar` |
| `lane` crit/warn (`AUTO` + `PROXY`, or not `WARP`) | Public proxy lane is active; 502 risk | `oc repair lane` |
| `rotation` crit/warn (`rotating=true`) | Rotation is still running or stuck | Do **not** call `/rotate`; wait. If WARP trace is healthy and it stays stuck >90 s, `oc repair sidecar`; if WARP does not answer, `oc repair warp-conn` |
| `burned-count` warn (`>=40`) | Many exits already spent | Stop manual rotations (max 2–3); wait for UTC 00:00 reset or switch free model |
| `stale-state` warn (status IP differs from live trace) | Sidecar status lags the real WARP exit | Wait for it to settle; if persistent and WARP is healthy, `oc repair sidecar` |
| OpenCode log warnings / retry loop | Repeated 502/limit errors in the last 15 minutes | Press `Esc` twice in the TUI to stop retries; verify `warp=on` with `oc repair warp-conn`; check lane/limit; then `oc repair session` if the server is stuck |
| `auto-recovery` warn (`options.auto=true` + limit/429/cooldown) | Auto-recovery is armed while a limit or 429 cooldown is active; queued prompts can auto-resume when it clears | Do not send a prompt; `Esc` 2x; wait for `rotating=false` and `rateLimited` gone; or use panel `Pause auto` (`POST /options {"auto":false}`) |
| `rate-limited` warn (`rateLimited=true` or `message` has `429`) | Sidecar is in registration/HTTP 429 cooldown | Do not send a prompt; wait out the cooldown; confirm `rotating=false` and `rateLimited` cleared; use `Pause auto` if needed |
| `recovering` warn (`recovering=true` or `attempt`/`budget`) | Retry / auto-resume loop is currently running | Do not send a prompt; `Esc` 2x; wait for it to finish or `Pause auto` |
| `pending-limit-log` warn (limit line in last 60 min) | A recent free-limit hit; pending prompts may auto-execute | Do not send a prompt; `Esc` 2x; wait for recovery to settle or `Pause auto` |

Guarded rules:

- Never spawn a second sidecar while `18130` is bound. `oc on infinite` refuses to start when the
  component is already ON.
- `oc repair rotate` refuses when `rotating=true`, when the lane is not `WARP`, or when the live
  trace is not `warp=on`. It rotates once and waits for `rotating=false`.
- `oc repair session` stops `opencode serve --service`; it is the last resort for a stuck
  OpenCode UI, not a step to run while a request is actively running.
- After a plugin update, stop the old OpenCode server before relaunching; otherwise the already
  running server keeps the previous plugin in memory.

Useful raw checks:

```bash
oc status
curl -fsS -H "Authorization: Bearer $(cat ~/.config/opencode-infinite-plugin/control.token)" \
  http://127.0.0.1:18130/status | jq .
curl --proxy http://127.0.0.1:40000 -fsS https://www.cloudflare.com/cdn-cgi/trace | grep -E '^(warp|ip)='
ss -ltnp | grep -E ':(40000|18130|18120)\b'
warp-cli status
journalctl -u warp-svc -n 100 --no-pager
```

## 7. Why this method

- **System WARP on `40000`, not `wireproxy`**: the app's own `warp-svc` is a normal systemd
  service, survives reboots, and the plugin already knows how to drive `warp-cli` at port `40000`.
  Not installing `wireproxy` keeps the lane deterministic and matchable by `oc`.
- **MASQUE + proxy mode**: `warp-cli tunnel protocol set MASQUE` avoids the legacy protocol and
  `warp-cli mode proxy` opens the local proxy used by the plugin gate. `proxy port 40000` matches
  the engine's fixed WARP port.
- **Plugin in `~/.config/opencode/plugins/`**: OpenCode auto-discovers it, so OpenCode updates do
  not overwrite it and `opencode.jsonc` stays clean.
- **Sidecar on `18130`/`18120`**: `18130` is control/status (bearer token from
  `~/.config/opencode-infinite-plugin/control.token`) and `18120` is the forward-proxy gate
  OpenCode points at. Keep those ports free for one sidecar only.
- **PATH lookup for `warp-cli`**: the sidecar resolves `warp-cli` through `PATH` on Linux (and
  macOS/Windows fallbacks), so the Arch package in `/usr/bin` is found regardless of the current
  working directory.
- **`oc doctor` before repairs**: the panel refuses invalid transitions and only rotates when the
  lane and WARP trace are actually healthy, which avoids burning exits while the tunnel is down.

There are no changes to OpenCode's `opencode.jsonc`, no systemd unit written by this repository,
and no network/firewall reconfiguration beyond the WARP client settings above.

# Node operations

Bringing up, configuring, and recovering fleet nodes. The protocol detail lives in the repo's `docs/node-daemon.md`; this page is the operator view.

## Before enrolling: check what already exists

`underwright node status` prints the stored credential's node_id and expiry. If it shows a live credential, do **not** re-enroll — `underwright node run` is all that is needed. Re-enrolling creates a duplicate node row on the board; stray enrollments get rejected or left to expire.

## Bring a node up

```bash
underwright node enroll --url http://<tailnet-ip>:8741 --name <name> --allow-insecure
# compare code printed → administrator approves within 10 minutes
underwright node config init --force --workspace=home=$HOME --workspace=underwright=$HOME/code/underwright
underwright node config set concurrency <N>
underwright node config set-auth <harness> ready            # per harness
underwright node config set-auth <h> ready --quota exhausted --resets "<ISO>"  # quota-capped seats
underwright node config validate
underwright node run --config ~/.config/underwright/node-executors.json
```

Prefer **tailnet addresses over LAN IPs** for `--url`: tailnet reachability survives subnet changes, WSL2 NAT quirks, and network moves. For always-on, install the user unit once the manual run is healthy (`underwright service install`).

## Approving / rejecting enrollments

From any machine with the admin bearer (`UNDERWRIGHT_TOKEN`) pointed at the board:

```bash
underwright node approve enroll-<id> <compare-code> [--url http://<board>:8741]
```

Rejection has no CLI wrapper — it's the `reject_node_enrollment` MCP tool (gh-70's dashboard UI will cover both).

## Recovery

| Symptom | Cause | Action |
|---|---|---|
| `node daemon already running` | Daemon healthy | Nothing — it is working |
| Offline for a while, comes back | Session expired | Nothing — the daemon re-authenticates in place; heartbeats resume |
| `state: revoked` on the board | Credential invalidated | Revocation is terminal — re-enroll from scratch |
| Inactive/dead systemd unit | Restart limit hit or stopped | `systemctl --user reset-failed underwright-node && systemctl --user restart underwright-node` |
| `fetch failed` on enroll | Wrong/unreachable URL | Use the tailnet IP of the board host |

## Verify on the board

Node row shows `approved`, a live `session_expires_at`, fresh `capabilities_observed_at`, `current_slots` vs `max_concurrency`, and the expected harness list with `auth_status`/`quota` per seat.

## Harness auth + quota

`set-auth` stamps the node's own executor config, which the next heartbeat publishes — server-side patches are overwritten by attestation, so always set quota on the node itself.

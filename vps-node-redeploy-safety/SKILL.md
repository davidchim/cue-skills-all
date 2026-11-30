---
name: vps-node-redeploy-safety
description: Copy the running server config, every UUID, every Reality private key,
  every certificate, every port and every domain into a local credential file before
  you run any installer or redeploy command.
---
# Proxy Node Redeploy Safety

## Back up before you touch a running node

- Copy the running server config, every UUID, every Reality private key, every certificate, every port and every domain into a local credential file before you run any installer or redeploy command.

- Read the backup back and check that each value is present before you start the install, because a missing Reality private key cannot be rebuilt after the old config is gone.

- Keep the backup on the local machine only and never paste a UUID, a private key or a password into chat or a public page.

## Install without deleting the live protocols

- Treat v2ray-agent as allowed, because the user confirmed on 2026-11-29 that it is fine to use, and use it only after the backup in the previous section is verified.

- Expect a multi-protocol installer to remove the service it replaces, so list every protocol that is currently live and plan how each one comes back before you run the installer.

- Stop only the service you mean to replace, and check which sing-box processes are running first, because stopping sing-box by process group can kill an unrelated live sing-box and drop its nodes for minutes.

- Check the committed effects after a failed install before you retry, and clear any residual process that interrupted the stop step, because a blind retry can repeat the same failure.

## Fix the client config before you blame the network

- Write client-fingerprint with the value chrome for a Reality node in mihomo, and do not write the fingerprint field for that node, because mihomo treats that field as certificate pinning and the node fails before it dials.

- Remove the fingerprint field entirely from a Cloudflare tunnel node and use the client default handshake instead, because the tunnel node does not need a pinned fingerprint.

- Change no port, domain or fingerprint value until the field name is correct, because those changes cannot fix a node that fails on the wrong field.

## Pin the tunnel path and retest after a restart

- Pin the WebSocket path to a fixed value in the server code, and do not let an initializer derive it from a UUID file, because a restart can rewrite the path to a UUID path and the tunnel node then returns 404.

- Restart the container only after you have read the current server file back, and check the WebSocket path value in the file you actually deployed.

- Retest every protocol from a neutral machine with a real client after a restart, and ask the user to retest on the phone as the final check, because a server-side pass does not prove the phone path works.

- Check the single-port limit before you add a protocol, because one port holds one TCP protocol and one UDP protocol, so a third protocol that needs the same transport cannot fit on that port.

## Available connectors

- [Nodaroo](~/workspace/custom-connectors/custom.nodaroo/CONNECTOR.md) for reading and writing server files, restarting the server and checking its running state.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Rebuild a node with a direct sing-box install when the installer script is the risk, and keep the same protocols, ports and domain so the client config does not change.

- Keep a working-only client file that lists only the nodes that passed the last real-client test, so a broken redeploy does not pollute the file the user imports.


---

## Inlined file: `.write-lock`

```

```


---

## Inlined file: `skill.yaml`

```yaml
name: vps_node_redeploy_safety
title: Proxy Node Redeploy Safety
description: Keep a running proxy node alive while you reinstall, redeploy or reconfigure it, and fix the client and tunnel settings that break nodes after a restart.
category: Work and knowledge
include_in_prompt: false
skill_improvement:
  managed: true
  status: active
  evidence_handles:
  - message:assistant-msg-680b057b
  - message:assistant-msg-d6c26ac8
  - message:assistant-msg-a993c51b
  measurement:
    proxy_metric_id: objective_success_rate
    success_criterion: No node redeploy in the window deletes a live protocol, loses a Reality private key, or breaks a working node without a verified pre-install backup on file, and every mihomo Reality config in the window uses client-fingerprint rather than fingerprint
    window_days: 14
  needs_review: false
  rationale: The corpus shows the same redeploy shape breaking live nodes repeatedly in the 2026-11-29 window. A v2ray-agent install deleted Xray entirely, deleted other protocols without backup and lost the Reality private key (assistant-msg-680b057b), and stopping sing-box killed the existing sing-box by process group and interrupted the original six CloudCone nodes for minutes (assistant-msg-d6c26ac8). The install also failed twice before a third success. Separately, a mihomo Reality node failed before dialing because the fingerprint field was used instead of client-fingerprint (assistant-msg-a993c51b), and a Nodaroo restart rewrote the WebSocket path to a UUID path and made the Cloudflare node return 404. The existing scene file on node deployment does not cover any of these three mechanisms, and the closest custom skills (cloud-exit-node-deploy and cf-edge-node) are not managed by this loop and do not cover VPS redeploy safety, so a new managed skill is the right fix. It preserves the user's 2026-11-29 confirmation that v2ray-agent is fine to use, and adds the backup, process, client-field and pinned-path checks that would have prevented each failure.
  review_after: 2026-12-13T12:23:37.112746+00:00
  reviewed_at: 2026-11-29T12:23:37.112746+00:00
  run_id: sirun_210e1dcd07a44e338f31c1d69628b47a
```

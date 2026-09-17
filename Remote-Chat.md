# Remote Chat

Use Camelid from a phone or another computer while inference stays on the engine host. The restricted `--lan-chat-only` listener provides authenticated Chat and switching among permitted local GGUF files. The [remote guide](https://github.com/timtoole02/Camelid/blob/main/docs/REMOTE_CHAT.md) and [configuration reference](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md) define the current boundary.

## Create the credential

On the engine host:

```bash
camelid lan-key
```

This creates a 256-bit key or displays the existing one and its file path. Use the printed file path below and share the key privately with the person using the other device. `camelid lan-key --rotate` intentionally invalidates existing browser credentials.

## Trusted private LAN

Replace the placeholders with the host's specific LAN IP and the key-file path printed above:

```bash
camelid serve \
  --addr <HOST-LAN-IP>:8181 \
  --model models/Llama-3.2-3B-Instruct-Q8_0.gguf \
  --api-key-file <PATH-PRINTED-BY-LAN-KEY> \
  --lan-chat-only \
  --allow-cleartext-remote \
  --no-open
```

Open `http://<HOST-LAN-IP>:8181` on the other device and enter the key in Settings. The embedded UI is same-origin, so no CORS flag is needed. Permit the port only on the operating system's private-network firewall profile.

The key authenticates access. Plain HTTP does **not** encrypt the key, prompts, or replies; `--allow-cleartext-remote` explicitly acknowledges that limitation. Use this shape only on a trusted private LAN, or use the HTTPS workflow below.

## Across networks with Tailscale

Install Tailscale 1.52 or newer on both devices, sign in, and allow access to the host in the tailnet policy. Keep Camelid on loopback with an authenticated restricted listener:

```bash
camelid serve \
  --addr 127.0.0.1:8181 \
  --model models/Llama-3.2-3B-Instruct-Q8_0.gguf \
  --api-key-file <PATH-PRINTED-BY-LAN-KEY> \
  --lan-chat-only \
  --no-open
```

In a second terminal:

```bash
camelid remote-chat start
```

The command verifies the listener and prints a private tailnet HTTPS URL. Open it on the other device and enter the same Camelid key. The first start may take up to two minutes while HTTPS is provisioned. Camelid uses Tailscale Serve and never enables Funnel or replaces another service already on port 443.

```bash
camelid remote-chat status
camelid remote-chat stop
```

The mapping can survive Tailscale restarts, but the Camelid engine must remain running. Both tailnet access and the Camelid key are required.

## Available features and limits

The remote device runs the browser interface; the host performs inference. Ordinary Chat history and project context remain in each browser's storage and do not synchronize between devices.

The restricted selector switches only among permitted direct regular GGUF files in the configured models directory. Downloading, deleting, arbitrary-path loading, unload-only operations, runtime controls, Workspace, Code, Changes, MCP management, Responses/Conversations, metrics, and unknown protected routes are refused.

Authenticated speech status and transcription are available after installing the speech model on the host's full interface. The microphone needs HTTPS or localhost, so the plain HTTP LAN example does not provide browser microphone access. Output previews and downloads remain available. See [[Chat Features]].

For a full remote API deployment, configure a key plus TLS using [[Configuration & Deployment]].

---

Next: [[Quick Start]] · [[Configuration & Deployment]] · [[Chat Features]]

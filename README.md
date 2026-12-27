# Project 3 – Mini Secure Relay for Remote Device Access (WSS)

A small, vendor-neutral relay that lets a technician reach a (simulated) medical device over Secure WebSockets, with authentication and an audit log.

```
technician (client.py)  --wss-->  RELAY (relay.py)  <--wss--  device simulator (device.py)
```

## Why a relay?
Medical devices usually sit behind a hospital firewall/NAT and cannot accept incoming connections. In this design **both sides connect outward** to the relay, which pairs them and forwards messages in both directions.

## Features
- **TLS (wss://)** on every connection, TLS 1.2 minimum
- **Token authentication** for devices and clients (rejected logins are closed with code 4001)
- **Hello timeout:** a connection that does not send a valid hello message within 5 seconds is closed (4000)
- **Session pairing:** one client per device; offline (4004) and busy (4009) devices are refused
- **Bidirectional forwarding:** device readings flow to the client; commands flow to the device
- **Audit log** (`audit.log`, JSON Lines): logins, failed logins, sessions, and every forwarded message with direction and size. Message content is **not** logged, so patient data does not end up in log files
- **Latency measurement:** `ping` measures round-trip time client → relay → device → relay → client

## Run
```bash
pip install websockets

# Create a self-signed certificate for localhost
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"

python3 relay.py        # terminal 1
python3 device.py       # terminal 2
python3 client.py       # terminal 3, then type: ping | get_status | set_interval 5 | quit
```
Add `--no-tls` to all three to compare plain `ws://` traffic in Wireshark.

![Normal session: device, client and relay](screenshots/01-normal-session.png)

## Security tests

| Test | Command | Expected result |
|---|---|---|
| Wrong token | `python3 client.py --token wrong` | closed with 4001 |
| Unknown user, no token | `python3 client.py --id nobody --no-token` | closed with 4001 |
| No hello message | `python3 -m websockets ws://localhost:9000` (relay started with `--no-tls`) | closed with 4000 after 5 s |

In the first two tests, type any command and press Enter to see the close message.

**Wrong token**

![Wrong token is refused](screenshots/02-wrong-token.png)

**No hello message**

![Connection closed after the hello timeout](screenshots/03-hello-timeout.png)

### Authentication bypass found and fixed
The first version checked the token with `table.get(ident) != token`. For an unknown ID, `table.get()` returns `None`, and a JSON `null` token is also `None` in Python, so the check passed and an unknown user could read the device data. TLS does not prevent this, because an attacker can open an encrypted connection too.

The check is now `ident not in table or table[ident] != token`. The screenshot shows the same login refused by the fixed code (first attempt) and accepted by the old code (second attempt).

![Bypass refused by the fixed code and accepted by the old code](screenshots/04-auth-bypass.png)

## Wireshark: ws and wss
Without TLS, the device token can be read in the first WebSocket message:

![Token readable over ws](screenshots/06-wireshark-ws.png)

With TLS 1.3, only encrypted application data is visible. IP addresses, ports, packet sizes and timing can still be seen:

![Encrypted data over wss](screenshots/07-wireshark-wss.png)

## Results
- Ping RTT through the relay: 3.5 to 5.5 ms in four single pings (localhost, over TLS)
- Audit log example:

```json
{"ts": "2026-12-27T12:01:32.580+00:00", "event": "auth_failed", "role": "client", "id": "tech-ali", "ip": "127.0.0.1"}
```

![Audit log events](screenshots/05-audit-log.png)

## Limitations and next steps
- Tokens are hard-coded for the demo; a real system would use per-device secrets, client certificates (mutual TLS) or OAuth
- One relay process, kept in memory; no horizontal scaling
- Possible extensions: mutual TLS for devices, Docker Compose deployment, a reverse proxy (Nginx) for TLS termination, load testing of latency

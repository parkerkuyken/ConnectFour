# ConnectFour

Two-player Connect Four over TCP for CS 457. The server keeps the board and checks every move. The clients just send a column and print what the server sends back. If a player's connection drops mid-game, the server holds their seat for 60 seconds so they can reconnect and keep playing.

## Requirements

- Python 3.8 or newer
- No extra packages (standard library only)
- `client.py`, `server.py` and `protocol.py` need to be in the same folder

## How to run

Start the server first:

```bash
python3 server.py -p 8080
```

Then start a client in each of two other terminals:

```bash
python3 client.py -i localhost -p 8080 -n PowderDay
python3 client.py -i localhost -p 8080 -n BassDrop
```

In the CML network from Sprint 4, use the server's hostname instead of `localhost`:

```bash
python3 client.py -i server.kuykendall.edu -p 8080 -n PowderDay
```

| Flag | Program | Meaning |
|---|---|---|
| `-h` | both | Show help |
| `-p PORT` | both | Port, 1024-65535 (required). The server binds to `0.0.0.0` |
| `-i HOST` | client | Server hostname (looked up with DNS) or IP (required) |
| `-n NAME` | client | Player name, 1-16 letters, digits or `_` (optional, it asks if you leave it out) |

If the hostname can't be looked up, the client says to check the router DNS setup and exits with code 1.

## Playing

- Type a column `0`-`6` when it says `Your Turn`.
- After a round ends, the next one starts automatically and the score carries over.
- Type `q` to leave. Leaving during a game counts as a forfeit.
- Ctrl+C on the server stops it.

## Disconnect and reconnect

If a client's connection drops during a game (Ctrl+C, closing the terminal, or a network problem), the server:

1. marks that player `TEMPORARILY_DISCONNECTED` and tells the other player,
2. pauses the game and keeps the board, scores and turn for 60 seconds,
3. reserves the seat, so nobody else can join in the meantime.

To rejoin, run the client again with the **same name**:

```bash
python3 client.py -i server.kuykendall.edu -p 8080 -n PowderDay
```

Both players get `STATE_RESUME` with the current board, scores and whose turn it is, and the game continues. If nobody comes back within 60 seconds, the player who stayed wins by forfeit.

## Repository layout

| File | What it is |
|---|---|
| `server.py` | Game server: one handler thread per client, shared state behind one lock, reconnect handling |
| `client.py` | Command line client: DNS lookup, board display, turn status, scores, rejoin |
| `protocol.py` | Framing (newline-delimited JSON) and message helpers both programs use |
| `sprint_0_sow.md` | Statement of work (Sprint 0) |
| `sprint_1_protocol.md` | Application protocol blueprint (Sprint 1) |
| `sprint_1_fsm.md` | Server state machine (Sprint 1) |
| `sprint_2_concurrency.md` | Concurrency design (Sprint 2) |
| `execution.log` | Sample game from Sprint 3 |
| `sprint_4_topology.yaml` | CML topology export (Sprint 4) |
| `sprint_4_network_report.md`, `sprint_4_dns_lookup.pcap`, `sprint_4_r1_config.txt` | Sprint 4 network setup and verification |
| `sprint_5_report.md` | Link impairment testing, reconnect testing, architecture and retrospective (Sprint 5) |
| `sprint_5_degraded_network.pcap` | Capture of gameplay under packet loss and latency (Sprint 5) |
| `sprint_5_video_walkthrough.mp4` | Video walkthrough (Sprint 5) |
| `screenshots/` | Screenshots used in the reports |
| `ai_usage.md` | AI usage disclosure and prompt log |

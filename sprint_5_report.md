# Sprint 5 Report: Link Impairment, Stateful Reconnection and Retrospective

**Name:** Parker Kuykendall
**Repo:** https://github.com/parkerkuyken/ConnectFour
**Video:** [`sprint_5_video_walkthrough.mp4`](sprint_5_video_walkthrough.mp4) <!-- or paste a YouTube/Drive link here if the file is too big for GitHub -->

<!-- Replace every PASTE with your own output or screenshot, then delete these comments. -->

---

# Part A: Impairment and Stateful Reconnection Testing

## A1. CML link condition

I applied the impairment to the link between pk-R1 Gi0/3 and pk-Server eth0. All game traffic between the clients and the server crosses that link, so both players feel the delay and loss.

| Setting | Value |
|---|---|
| Link | pk-R1 Gi0/3 <-> pk-Server eth0 (Subnet C) |
| Latency | PASTE ms (100-250) |
| Jitter | 20 ms |
| Packet loss | PASTE % (5-10) |

![CML link condition](screenshots/sprint_5_link_condition.png)

## A2. Wireshark analysis of the degraded link

The capture is in [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap). I captured on the same impaired link while playing a full game. The game uses TCP port 8080, so `tcp.port == 8080` shows only game traffic.

| What I filtered | Packets found |
|---|---|
| `tcp.analysis.retransmission` | PASTE |
| `tcp.analysis.duplicate_ack` | PASTE |
| `tcp.analysis.out_of_order` | PASTE |
| `tcp.analysis.ack_rtt > 0.1` | PASTE |

### TCP retransmissions

![TCP retransmissions](screenshots/sprint_5_retransmissions.png)

When CML drops a segment, the sender never gets an ACK for it. After the retransmission timeout runs out, TCP sends the same bytes again, and Wireshark marks that copy as a retransmission because its sequence number was already sent. To the game, this just looks like a slow move. TCP delivers the bytes eventually, in order, so `LineReader` still gets complete messages and nothing gets corrupted.

### Duplicate ACKs and out-of-order segments

![Duplicate ACKs](screenshots/sprint_5_dup_acks.png)

When a segment is lost but a later one gets through, the receiver has a gap in the sequence numbers. It keeps ACKing the last byte it got in order, so the same ACK number shows up more than once, and those are the duplicate ACKs. The 20 ms jitter can also make segments arrive in the wrong order, which Wireshark marks as out-of-order. Turning on `TCP_NODELAY` sends every game message as its own segment, so there's more than one segment in flight and these patterns actually show up.

### Delay and timeouts

![RTT and delay](screenshots/sprint_5_rtt_delay.png)

With the delay added, the time between a `MOVE` going out and the server's `STATE_UPDATE` coming back is around PASTE ms, versus a few ms on the clean network in Sprint 4. Retransmitted segments add even more on top of that, because TCP waits for its retransmission timeout first. Nothing in the game times out, because the client doesn't wait on a reply with a deadline. It just shows the update whenever it arrives.

## A3. Stateful disconnect and reconnect

### How it works

| Event | What the server does |
|---|---|
| Client drops mid-game (EOF, `ConnectionResetError`, `BrokenPipeError`) | Marks the player `TEMPORARILY_DISCONNECTED`, pauses the game, keeps the board, scores and turn, starts a 60 s timer, and sends `PLAYER_DISCONNECTED` to the other player |
| Other player tries to move while paused | Rejected with `ERROR` `OPPONENT_AWAY`. The board doesn't change |
| Someone new tries to join while paused | Rejected with `ERROR` `SEAT_RESERVED`, so they can't take the empty seat |
| Dropped player runs the client again with the same name | Re-attaches the new socket to the old seat and sends `STATE_RESUME` to both players with the board, scores, turn, move number and round |
| 60 s pass with no reconnect | The player who stayed wins by forfeit and goes back to the lobby |
| Player types `q` (`DISCONNECT`) | Counts as quitting on purpose, so it's still an immediate forfeit |

In the client, Ctrl+C closes the socket without sending `DISCONNECT`, which is the same thing the server sees when a client crashes. The server logs that as `ConnectionResetError`. Closing the terminal window gives EOF instead, which goes down the same path.

These are additions to the Sprint 1 protocol:

| New | Type | Payload |
|---|---|---|
| `PLAYER_DISCONNECTED` | server → client | `role`, `alias`, `grace_seconds` |
| `STATE_RESUME` | server → client | `your_role`, `your_disc`, `opponent`, `board`, `turn`, `move_number`, `scores`, `round`, `rejoined`, `waiting_on` |
| `OPPONENT_AWAY` | error code | game is paused |
| `SEAT_RESERVED` | error code | someone else's seat is being held |

There are three new FSM transitions: T17 (`PLAYER_TURN` → paused when a player drops), T18 (paused → `PLAYER_TURN` when they reconnect) and T19 (grace period over → forfeit).

### Server console

<!-- Paste the server output from Ctrl+C on Client 1 through the rejoin. -->

```text
PASTE server output
```

### Client 1 (dropped and rejoined)

```text
PASTE client 1 output
```

### Client 2 (stayed connected)

```text
PASTE client 2 output
```

The server caught the `ConnectionResetError`, kept the board, scores and turn while Client 1 was gone, and sent `STATE_RESUME` when Client 1 came back. The board, score and turn after the resume match exactly what they were before the drop.

### Other cases I tested

| Test | Result |
|---|---|
| Drop and rejoin within 60 s | Same board, turn, move number and scores on both clients; game played on to a win |
| Drop in round 2 after a win | Score from round 1 and the round number were kept |
| Both players drop, then both rejoin | First one back is told it's still waiting on the other; play continues once both are back |
| Nobody comes back within the grace period | Player who stayed wins by forfeit |
| Both drop and nobody comes back | Server clears the game and goes back to an empty lobby |
| Third client tries to join while paused | `SEAT_RESERVED` |
| Move while paused | `OPPONENT_AWAY` |
| Typing `q` mid-game | Still an immediate forfeit (`OPPONENT_QUIT`) |
| Sprint 3 checks (bad JSON, taken name, out of turn, bad column, full column, third connection) | Still pass |

---

# Part B: Architectural Choices and Retrospective

## B1. Concurrency model: threads vs. selectors

I used one thread per client with one lock around all the shared game state (see [`sprint_2_concurrency.md`](sprint_2_concurrency.md)). The main thread only accepts connections. Each client's handler thread does the blocking `recv()` calls for its own socket, so a slow or silent player only blocks their own thread.

| | Threads (what I used) | `selectors` event loop |
|---|---|---|
| Code style | Each client's loop reads top to bottom: connect, read frames, disconnect | Callbacks that have to handle half a message at a time |
| Shared state | Needs a lock | No lock, everything runs on one thread |
| Resource overhead | One thread (stack + OS thread) per client | One thread total |
| Context switching | The OS switches between handler threads | None, but one slow callback blocks everyone |
| Scalability | Fine for 2-3 clients, poor for thousands | Scales to many connections |
| Fit for this project | Matches my blocking `LineReader` and `try/except` per connection | Would have meant rewriting framing as a state machine |

**Why threads:** the game has two players, so the overhead of a few threads doesn't matter, and blocking code was much easier for me to get right. I'd used thread-per-connection in CS455, so I knew where the risks were: shared state and lock ordering.

**Synchronization:** a single `threading.Lock` guards the board, turn, status, players, scores and the reconnect seats. With only one lock, there's no lock ordering to get wrong, so deadlock isn't possible. Each move (validate, place the disc, check for a win, switch turns, broadcast) happens in one critical section. That means both players always see the same updates in the same order. I use a plain `Lock` instead of `RLock` on purpose, so if I ever nest it by mistake, it hangs right away in testing instead of hiding the bug.

**Reconnect timers:** each held seat gets a `threading.Timer`. When it fires, it takes the same lock before touching anything. Each hold also gets a unique token, so a timer from an old disconnect can't forfeit a player who already came back.

**State isolation:** each socket is only ever read by its own handler thread, so reads never need the lock. JSON parsing and the basic field checks run before taking the lock, so the critical section only covers the actual game logic.

**Trade-off I accepted:** the server sends to clients while holding the lock. A client that stops reading could stall the game, so I set a 5 second send timeout. If a send fails, that client is marked dead and goes through the normal disconnect path.

## B2. Libraries

Everything is from the Python standard library, so there's nothing to install on the CML Alpine nodes besides Python itself.

| Library | Used in | Why |
|---|---|---|
| `socket` | client, server, protocol | TCP sockets (`AF_INET`, `SOCK_STREAM`), DNS lookup with `gethostbyname()`, timeouts, `TCP_NODELAY`, `SO_REUSEADDR`, `SO_LINGER` |
| `threading` | client, server | Handler thread per client, the keyboard thread in the client, the game state `Lock`, and the reconnect `Timer` |
| `json` | protocol | Turns messages into one line of JSON and back. Escaped newlines inside strings keep the `\n` framing safe |
| `argparse` | client, server | `-h`, `-i`, `-p`, `-n` flags with usage messages, plus port range checking through a custom type |
| `logging` | server | Timestamped log lines with the thread name, so I can see which handler did what |
| `time` | protocol, server | Message timestamps, and how long a player was gone before reconnecting |
| `re` | protocol | Checking that an alias is 1-16 letters, digits or `_` |
| `struct` | client | Packing the `SO_LINGER` option for the abrupt close on Ctrl+C |
| `os` | client | `os._exit()` so the client exits even if the keyboard thread is stuck in `input()` |
| `sys` | client, server | Exit codes, like exit code 1 when DNS fails |

`selectors` and `queue` aren't used: `selectors` because I chose threads, and `queue` because sends happen directly under the lock instead of going through a writer thread.

## B3. Retrospective

<!-- This part is your own reflection, so edit it so it sounds like you and says what you actually think. -->

### What went right

- **Protocol design paid off.** Newline-delimited JSON with a fixed envelope was easy to debug, because I could read every message in Wireshark and in the logs. Adding `STATE_RESUME` and `PLAYER_DISCONNECTED` in Sprint 5 didn't require changing the framing at all.
- **Server-authoritative state.** The clients never change the board, they only show what the server sends. That made reconnecting simple, since the server already has everything a returning player needs.
- **The single lock held up.** Concurrent-move stress tests showed both clients always got identical updates, and adding reconnect timers just meant one more thing taking the same lock.
- **Network deployment.** One router doing routing, DHCP and DNS worked on the first try once the config was in, and the client found the server by name through DNS.

### What could be improved

- **Reconnecting has no authentication.** Anyone who knows a player's alias can take their seat while it's held. A random session token sent in `GAME_START` and required on reconnect would fix that.
- **Silent network drops aren't detected quickly.** If the network disappears without a FIN or RST, the server only notices on its next send. Until then, the returning player gets `NAME_TAKEN`. Heartbeat messages or TCP keepalive would catch this faster.
- **Sending under the lock.** It's simple and keeps updates in order, but one slow client can still hold up the game for up to the send timeout. A writer thread with a queue per client would remove that.
- **Roadblocks I hit.** Getting the files onto my machine correctly (my `client.py` once ended up holding `protocol.py`'s code), Alpine's `ping`/`nslookup` sending IPv6 lookups that IOS can't answer, and a client that wouldn't exit after Ctrl+C because the keyboard thread was stuck in `input()`.
- **Future features.** More than one game room at a time, spectators, and a GUI instead of the text board.

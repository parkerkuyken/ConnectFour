# Sprint 5 Report: Link Impairment, Stateful Reconnection and Retrospective

**Name:** Parker Kuykendall
**Repo:** https://github.com/parkerkuyken/ConnectFour
**Video:** [`sprint_5_video_walkthrough.mp4`](sprint_5_video_walkthrough.mp4) <!-- or paste a YouTube/Drive link here if the file is too big for GitHub -->

---

# Part A: Impairment and Stateful Reconnection Testing

## A1. CML link condition

I applied the impairment to the link between pk-R1 Gi0/3 and pk-Server eth0. All game traffic between the clients and the server crosses that link, so both players feel the delay and loss.

| Setting | Value |
|---|---|
| Link | pk-R1 Gi0/3 <-> pk-Server eth0 (Subnet C) |
| Latency | 150 ms |
| Jitter | 20 ms |
| Packet loss | 8 % |

![CML link condition](screenshots/sprint_5_link_condition.png)

## A2. Wireshark analysis of the degraded link

The capture is in [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap). I captured on the same impaired link while playing a full game. The game uses TCP port 8080, so `tcp.port == 8080` shows only game traffic.

| What I filtered | Packets found |
|---|---|
| `tcp.analysis.retransmission` | 6 (frames 94, 117, 118, 144, 146, 154) |
| `tcp.analysis.duplicate_ack` | 1 (frame 147) |
| `tcp.analysis.out_of_order` | 0 |
| `tcp.analysis.ack_rtt > 0.1` | 55 of 55 game ACKs |

The capture has 206 frames, and 103 of them are game traffic on port 8080. The rest are CDP from R1 and DHCP traffic from the server node. The figures below come from my capture, laid out with `tshark` (Wireshark's command-line version) with the TCP analysis columns lined up next to the game message in each segment. The `.pcap` opens in Wireshark with the same filters.

### TCP retransmissions

![TCP retransmissions](screenshots/sprint_5_retransmissions.png)

When CML drops a segment, the sender never gets an ACK for it. After the retransmission timeout runs out, TCP sends the same bytes again, and Wireshark marks that copy as a retransmission because its sequence number was already sent. In frames 115-119, the server's `ERROR OUT_OF_TURN` to Client 2 (Seq 641, 132 bytes) went out three times, about 760 ms apart, before Client 2's ACK for byte 773 finally got back. That ACK's D-SACK block shows Client 2 had received at least one extra copy. To the game, this just looks like a slow move. TCP delivers the bytes eventually, in order, so `LineReader` still gets complete messages and nothing gets corrupted.

### Duplicate ACKs and out-of-order segments

![Duplicate ACKs](screenshots/sprint_5_dup_acks.png)

A duplicate ACK is the receiver repeating an ACK number it already sent. In frame 142, Client 1 sent `MOVE col=3` (Seq 345). The server's reply was delayed, so Client 1's TCP resent the move in frame 144. Frame 145, the server's `STATE_UPDATE`, already acknowledged those bytes (Ack 432). When the extra copy from 144 arrived, the server ACKed 432 again in frame 147. Wireshark marks that as `Dup ACK 145#1`, and its SACK block (345-432) points at the duplicate data. TCP throws the extra copy away, so the move only counted once on the server.

The capture has no out-of-order segments. The game is turn-based, so usually only one message is in flight per connection, and the 20 ms of jitter didn't get two segments to swap places. That's also why there's only one duplicate ACK. Duplicate ACKs need several segments in flight with a gap between them, and that rarely happens with one move at a time.

### Delay and timeouts

![RTT and delay](screenshots/sprint_5_rtt_delay.png)

With the delay added, the time between a `MOVE` going out and the server's `STATE_UPDATE` coming back is around 160 ms (frames 100 → 102: 165 ms; 105 → 106: 158 ms), versus a few ms on the clean network in Sprint 4. Across all 55 game ACKs, Wireshark's `ack_rtt` was at least 136 ms, with a median of 158 ms, a mean of 233 ms and a maximum of 1692 ms. The 1692 ms one is frame 119, which waited through two retransmissions. Retransmitted segments add even more on top of that, because TCP waits for its retransmission timeout first. Nothing in the game times out, because the client doesn't wait on a reply with a deadline. It just shows the update whenever it arrives.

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

```text
pk-Server:~/ConnectFour$ python3 server.py -p 8080
19:41:13 [MainThread] T1  [*] -> INIT
19:41:13 [MainThread] T2  INIT -> WAITING_FOR_PLAYERS, listening on 0.0.0.0:8080
19:43:54 [Handler-1 ] Connection from 192.168.10.2:53798
19:43:54 [Handler-1 ] RECV 192.168.10.2:53798 CONNECT 
19:43:54 [Handler-1 ] Registered PowderDay as PLAYER_1 (R)
19:43:54 [Handler-1 ] T3  WAITING_FOR_PLAYERS, 1 player waiting
19:46:14 [Handler-2 ] Connection from 192.168.11.2:42596
19:46:14 [Handler-2 ] RECV 192.168.11.2:42596 CONNECT 
19:46:14 [Handler-2 ] Registered BassDrop as PLAYER_2 (Y)
19:46:14 [Handler-2 ] T6  WAITING_FOR_PLAYERS -> GAME_START
19:46:14 [Handler-2 ] T7  GAME_START -> PLAYER_TURN, round 1: PowderDay vs BassDrop
19:46:27 [Handler-1 ] RECV PowderDay        MOVE {'col': 1}
19:46:27 [Handler-1 ] T9  PowderDay (PLAYER_1) col 1 -> row 5, move 1
19:46:27 [Handler-1 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
19:46:30 [Handler-2 ] RECV BassDrop         MOVE {'col': 2}
19:46:30 [Handler-2 ] T9  BassDrop (PLAYER_2) col 2 -> row 5, move 2
19:46:30 [Handler-2 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_1's turn
19:46:41 [Handler-2 ] RECV BassDrop         MOVE {'col': 2}
19:46:41 [Handler-2 ] T8  rejected BassDrop's move: OUT_OF_TURN
19:46:47 [Handler-1 ] RECV PowderDay        MOVE {'col': 3}
19:46:47 [Handler-1 ] T9  PowderDay (PLAYER_1) col 3 -> row 5, move 3
19:46:47 [Handler-1 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
19:46:51 [Handler-2 ] RECV BassDrop         MOVE {'col': 1}
19:46:51 [Handler-2 ] T9  BassDrop (PLAYER_2) col 1 -> row 4, move 4
19:46:51 [Handler-2 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_1's turn
19:46:56 [Handler-1 ] RECV PowderDay        MOVE {'col': 3}
19:46:56 [Handler-1 ] T9  PowderDay (PLAYER_1) col 3 -> row 4, move 5
19:46:56 [Handler-1 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
19:46:58 [Handler-2 ] RECV BassDrop         MOVE {'col': 1}
19:46:58 [Handler-2 ] T9  BassDrop (PLAYER_2) col 1 -> row 3, move 6
19:46:58 [Handler-2 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_1's turn
19:47:00 [Handler-1 ] RECV PowderDay        MOVE {'col': 3}
19:47:00 [Handler-1 ] T9  PowderDay (PLAYER_1) col 3 -> row 3, move 7
19:47:00 [Handler-1 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
19:47:03 [Handler-2 ] RECV BassDrop         MOVE {'col': 2}
19:47:03 [Handler-2 ] T9  BassDrop (PLAYER_2) col 2 -> row 4, move 8
19:47:03 [Handler-2 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_1's turn
19:47:05 [Handler-1 ] RECV PowderDay        MOVE {'col': 3}
19:47:05 [Handler-1 ] T9  PowderDay (PLAYER_1) col 3 -> row 2, move 9
19:47:05 [Handler-1 ] T12 EVALUATE_MOVE -> GAME_OVER, PLAYER_1 wins
19:47:05 [Handler-1 ] T14 GAME_OVER -> CLEANUP, scores {'PLAYER_1': 1, 'PLAYER_2': 0}
19:47:05 [Handler-1 ] T15 CLEANUP -> WAITING_FOR_PLAYERS
19:47:05 [Handler-1 ] T6  WAITING_FOR_PLAYERS -> GAME_START (rematch)
19:47:05 [Handler-1 ] T7  GAME_START -> PLAYER_TURN, round 2: PowderDay vs BassDrop
19:47:18 [Handler-1 ] Lost connection to PowderDay: ConnectionResetError: [Errno 104] Connection reset by peer
19:47:18 [Handler-1 ] T17 PowderDay (PLAYER_1) TEMPORARILY_DISCONNECTED, game paused. Holding board, scores {'PLAYER_1': 1, 'PLAYER_2': 0} and turn PLAYER_1 for 60s
19:47:18 [Handler-1 ] Closed connection to PowderDay
19:47:28 [Handler-3 ] Connection from 192.168.10.2:34706
19:47:28 [Handler-3 ] RECV 192.168.10.2:34706 CONNECT 
19:47:28 [Handler-3 ] T18 PowderDay reconnected as PLAYER_1 after 10.1s, sending STATE_RESUME (move 0, turn PLAYER_1, scores {'PLAYER_1': 1, 'PLAYER_2': 0})
19:47:42 [Handler-3 ] RECV PowderDay        MOVE {'col': 3}
19:47:42 [Handler-3 ] T9  PowderDay (PLAYER_1) col 3 -> row 5, move 1
19:47:42 [Handler-3 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
19:47:50 [Handler-2 ] RECV BassDrop         MOVE {'col': 4}
19:47:50 [Handler-2 ] T9  BassDrop (PLAYER_2) col 4 -> row 5, move 2
19:47:50 [Handler-2 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_1's turn
19:47:52 [Handler-3 ] RECV PowderDay        MOVE {'col': 3}
19:47:52 [Handler-3 ] T9  PowderDay (PLAYER_1) col 3 -> row 4, move 3
19:47:52 [Handler-3 ] T11 EVALUATE_MOVE -> PLAYER_TURN, PLAYER_2's turn
```

### Client 1 (dropped and rejoined)

```text
pk-Client1:~/ConnectFour$ python3 client.py -i server.kuykendall.edu -p 8080 -n PowderDay
Resolved server.kuykendall.edu -> 192.168.20.100
Connected to 192.168.20.100:8080

Connected as PowderDay. Waiting for opponent to drop in...
Waiting for Player 2... (type q to quit)

   ... round 1 (9 moves, PowderDay wins 1-0) ...

----------------------------------------
  SCORE  PowderDay: 1  |  BassDrop: 0
----------------------------------------

========================================
  ROUND 2: PowderDay vs BassDrop
  You are PLAYER_1 (R). PLAYER_1 goes first.
========================================
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  +---------------+
>>> Your Turn! Choose a column (0-6), or q to quit: ^C
Connection dropped. Run the client again with the same name within 60 seconds to rejoin.
Goodbye!
pk-Client1:~/ConnectFour$ python3 client.py -i server.kuykendall.edu -p 8080 -n PowderDay
Resolved server.kuykendall.edu -> 192.168.20.100
Connected to 192.168.20.100:8080

========================================
  GAME RESUMED: You rejoined (round 2, move 0)
  You are PLAYER_1 (R) vs BassDrop
========================================
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  +---------------+
----------------------------------------
  SCORE  PowderDay: 1  |  BassDrop: 0
----------------------------------------
>>> Your Turn! Choose a column (0-6), or q to quit: 3

Move 1: You dropped R in column 3.
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . R . . . |
  +---------------+
Waiting for Player 2 (BassDrop)...
```

### Client 2 (stayed connected)

```text
pk-Client2:~/ConnectFour$ python3 client.py -i server.kuykendall.edu -p 8080 -n BassDrop
Resolved server.kuykendall.edu -> 192.168.20.100
Connected to 192.168.20.100:8080

   ... round 1 ...

  +---------------+
Waiting for Player 1 (PowderDay)...
2
[server] OUT_OF_TURN: It is PLAYER_1's turn

   ... rest of round 1 (PowderDay wins) ...

*** PowderDay wins (WIN: four in a row). ***
Winning cells (row,col): (2,3) (3,3) (4,3) (5,3)
----------------------------------------
  SCORE  BassDrop: 0  |  PowderDay: 1
----------------------------------------

========================================
  ROUND 2: BassDrop vs PowderDay
  You are PLAYER_2 (Y). PLAYER_1 goes first.
========================================
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  +---------------+
Waiting for Player 1 (PowderDay)...

*** PowderDay lost their connection. Game paused, holding their spot for 60 seconds... ***

========================================
  GAME RESUMED: PowderDay rejoined (round 2, move 0)
  You are PLAYER_2 (Y) vs PowderDay
========================================
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  +---------------+
----------------------------------------
  SCORE  BassDrop: 0  |  PowderDay: 1
----------------------------------------
Waiting for Player 1 (PowderDay)...

Move 1: PowderDay dropped R in column 3.
    0 1 2 3 4 5 6
  +---------------+
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . . . . . |
  | . . . R . . . |
  +---------------+
>>> Your Turn! Choose a column (0-6), or q to quit: 4
```

At 19:47:18, the server caught `ConnectionResetError` from PowderDay's handler thread and marked the seat `TEMPORARILY_DISCONNECTED` (T17), holding scores `{PLAYER_1: 1, PLAYER_2: 0}` and turn `PLAYER_1`. Client 2 was told right away. PowderDay reran the client 10.1 s later, and the new connection (Handler-3) was put back into the PLAYER_1 seat (T18). Both clients got `STATE_RESUME` showing round 2, the 1-0 score and PowderDay's turn, which matches the state before the drop. Play then continued in round 2, with Handler-3 serving PowderDay's new connection.

I pressed Ctrl+C right after round 2 started, so the board was still empty when the connection dropped. The same `STATE_RESUME` path restores a board that has discs on it. In my local tests (table below), a drop after 3 moves came back with the same 3 discs, the same move number and the same turn on both clients. In CML, the capture shows the `PLAYER_DISCONNECTED` (frame 172) and both `STATE_RESUME` messages (frames 181-182) crossing the impaired link.

### Other cases I tested

| Test (run locally with the same code) | Result |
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

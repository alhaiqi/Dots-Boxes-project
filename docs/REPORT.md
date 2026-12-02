# Dots and Boxes in C: Final Report (Sprints 1, 2 and 3)

**Course:** CMPS 241, Systems Programming. **Group:** Faqih Group.
**Team members:** Mohammed Alhaiqi, Hasan Balfaqih

## 1. Introduction

Dots and Boxes is a two-player pen-and-paper game. Players take turns drawing a line between
two neighbouring dots. A player who draws the 4th side of a box wins that box, writes their
letter in it, and must play again. When all boxes are taken, the player with more boxes wins.

We wrote a console version in C for a 4 x 5 grid of boxes (5 x 6 dots, 49 lines, 20 boxes).
It runs on Alpine Linux in a virtual machine and starts automatically when the VM boots,
without a login prompt.

- **Sprint 1:** two human players (A and B).
- **Sprint 2:** a human against a hard-level bot.
- **Sprint 3 (bonus):** two players on two machines over the network, with a receiver
  thread and a mutex.

## 2. Program design

The program is split into modules, each with a header (`include/`) and a source file (`src/`):

| Module | Responsibility |
|--------|----------------|
| `board.h/.c` | Board data, drawing a line, detecting completed boxes, printing the board and scores |
| `input.h/.c` | Safe console input with `fgets` + `sscanf`: bad text, EOF and long lines are handled |
| `game.h/.c` | The game loop: turns, extra turn after a box, bot turns, winner |
| `bot.h/.c` | The hard-level bot |
| `net.h/.c` | Network play: TCP host/join, message protocol, receiver thread and its lock |
| `main.c` | Main menu: two players, play against the bot, network game, rules, exit |

A `Makefile` builds everything with `-Wall -Wextra -Wpedantic -g -O0`, so there are no
warnings and the binary has debug symbols for GDB. `make test` runs the unit tests, and
`make valgrind` runs the tests and two scripted games under Valgrind.

### Board representation

Every line has a number from 0 to 48 (25 horizontal, 24 vertical). The drawn lines are stored
in **one 64-bit integer** used as a bit mask: bit *e* is 1 when line *e* is drawn. Two tables
are computed once at start-up: the 4 lines around each box (as a mask) and the 1 or 2 boxes
next to each line. With these:

- checking whether a line is drawn is one shift and one AND,
- checking whether a move completes a box only looks at the ≤ 2 boxes next to the new line,
  and each check is `(lines & box_mask) == box_mask`. This is **O(1)**,
- the whole position is a single number, so the bot can copy it and use it as a key cheaply.

## 3. Sprint 1: two-player game

- The board is printed after every move with the scores, and the letters A/B inside the
  boxes that are taken.
- A move is typed as `row1 col1 row2 col2`. The program rejects text, dots off the board,
  dots that are not neighbours (including diagonals) and lines already drawn, and asks the
  same player again.
- A player who completes a box (or 2 boxes with one line) plays again.
- When all 20 boxes are claimed, the program announces the winner or a draw, then returns
  to the menu.

## 4. Sprint 2: the hard-level bot

The menu has a new option, **2) Play against the bot (hard)**. The human chooses who moves
first. The bot's moves are printed in the same format as a human's (for example
`Player B (bot) plays: 0 1 0 2`), and the board and both scores are shown after every move.

### 4.1 Why the endgame matters

In Dots and Boxes the start of the game is quiet: most lines are **safe**, which means they
don't draw the 3rd side of a box, so they give nothing away. Once the safe lines run out,
every move hands boxes to the opponent, usually a whole **chain** of boxes that can be taken
one after another. The player who controls the order in which the chains are opened usually
wins. The key trick is the **double-cross**: when taking a chain, you leave its last two boxes
on purpose. The opponent takes those two but must then open the next, longer chain for you.

### 4.2 Strategy

The bot (`bot_choose_move` in `src/bot.c`) works in two phases.

**Phase 1: heuristic (more than 22 lines left).**
1. If a line completes a box, take it (a line that completes two boxes is chosen first).
2. Otherwise play a safe line. Among safe lines, prefer those next to boxes with fewer drawn
   sides, which keeps more safe lines for later.
3. If no safe line is left, sacrifice: for every line, simulate the opponent taking every box
   it can, and play the line that gives away the fewest boxes.

**Phase 2: exact search (22 lines or fewer left).** The bot solves the rest of the game
perfectly with negamax (minimax where my score is minus my opponent's) and a memo table:

```
value(P) = 0                                if no line is left
value(P) = max over free lines e of:
             c + value(P + e)               if e completes c > 0 boxes (I play again)
               - value(P + e)               if e completes nothing (opponent's turn)
```

Every later position is "the current position plus a subset of the free lines", so it can be
numbered by an f-bit integer and its value stored in one byte. Each position is solved once.
The bot then plays a line with the best value (picking at random among equal ones). Because
this search is exact, it automatically finds double-crosses, sacrifices and the right
chain-opening order. We did not have to code each trick by hand.

The memo is kept between the bot's turns: the positions that come later in the same endgame
are already solved, so only the first endgame move takes real time (about 1 second at most).

### 4.3 Valid moves only

The bot only chooses from lines whose bit is 0 in the mask, so it can never return a line
that is already drawn or off the board. `game.c` checks this again before each bot move.
In the tests, 200+ full games were played and every bot move was valid and new.

## 5. Sprint 3: network play and multithreading

### 5.1 Network play

Menu option **3) Network game** asks whether to **host** or **join**:

- The **host** opens a TCP socket on a port (default 5555), waits with `accept()` for one
  opponent, and plays **A** (moves first).
- The **client** types the host's IP address and port, connects with `connect()`, and
  plays **B**.

Both sides exchange a handshake (`HELLO DOTS 1`) so that the program refuses to talk to
something that is not our game. Then every move is sent as one line of text, `MOVE <line>`,
where `<line>` is the 0..48 line number of Sprint 1. Both programs keep their own copy of
the board and apply the moves in the same order, so they always agree. A move that arrives
is checked again (range and "already drawn") before it is drawn, because a program must
never trust data from the network. If a player types `q`, the program sends `QUIT`. If the
connection breaks, the other side notices and goes back to the menu. Sending uses
`MSG_NOSIGNAL`, so a closed connection gives an error instead of killing the program with
`SIGPIPE`.

The same game loop is used as in Sprints 1 and 2. Each player is now one of three kinds:
the human at this keyboard, the bot, or a remote player whose moves come from the network.

### 5.2 Multithreading with a lock

As soon as the connection is ready, a **receiver thread** (`pthread_create`) starts. It
reads the socket line by line and puts each incoming move into a small circular queue. The
main thread runs the game. When it is the opponent's turn it calls `net_wait_move()`, which
takes the next move from that queue.

The queue (and a `closed` flag for "opponent left") is used by both threads, so it is
protected by a `pthread_mutex_t`:

- The receiver locks the mutex, adds the move, signals the condition variable
  `arrived`, and unlocks.
- The main thread locks the mutex and, while the queue is empty, calls
  `pthread_cond_wait`. That call releases the lock while sleeping and takes it back
  when it wakes up. It then removes the move and unlocks.

This means the main thread uses no CPU while waiting (no busy loop), and no move can be lost
or read half-written. At the end of the game `shutdown()` makes the receiver's `recv()`
return, the main thread joins the thread with `pthread_join`, and all memory is freed.

We checked the locking with two Valgrind thread checkers:

- **DRD**, on the Alpine VM: a full network game with both players, 0 errors on each side.
- **Helgrind**, on our Linux build machine (Ubuntu 24.04): the same network game, 0 errors on
  each side. On the Alpine VM, Helgrind itself stopped with an internal assertion
  (`hg_main.c:5411 ... Assertion 'found' failed`) when our program called `pthread_join` in
  `net_close`. This is a failure inside the tool, not an error report about our program, so on
  the VM we used DRD instead.

As an experiment we removed the lock around the queue in the receiver thread. Helgrind then
reported over 100 errors on each side (108 and 137), including "Possible data race during
write of size 4" at `net.c:93`, the line that increments the queue counter. So the lock really
is needed.

## 6. Complexity analysis

E = 49 lines, B = 20 boxes, f = number of free lines. (Full details: `docs/COMPLEXITY.md`.)

| Operation | Time | Memory |
|-----------|------|--------|
| Convert two dots to a line, check a line, draw a line | O(1) | – |
| Check if a move completes a box | O(1) (≤ 2 boxes, one AND each) | – |
| Check if the game is over | O(1) (`lines == ALL_EDGES`) | – |
| Print the board | O(R·C) | – |
| Bot phase 1: capture or safe line | O(E) | O(E) |
| Bot phase 1: smallest sacrifice | O(E² · B) ≈ 48 000 steps | O(E) |
| **Bot phase 2: exact search** | **O(f · 2^f)** | **O(2^f) bytes** |
| Send / receive / check a network move | O(1) each, 49 messages per game | O(1) (64-entry queue) |

With f ≤ 22: at most 2^22 ≈ 4.2 million positions, about 92 million line checks and 4 MB.
Without the memo, minimax would try every order of the remaining moves, which is O(f!):
22! ≈ 10^21, impossible. The memo works because the result only depends on *which* lines
are drawn, not on the order they were drawn in. The cost doubles with each extra line, which
is why the exact search starts at 22 lines. That is about when the safe lines run out and
the game is decided.

## 7. Testing and results

`make test` runs two test programs:

- `test_board`: line numbering for every line, one box, two boxes with one line, a full board.
- `test_bot`:
  - safe-line and capture detection,
  - the memo search agrees with a slow brute-force search on 30 random positions,
  - in real endgames the bot's move is always optimal and never worse than a greedy move,
  - full games against two simple opponents (results of `./test_bot`):

| Opponent | Games | Bot won | Draw | Bot lost | Average margin |
|----------|-------|---------|------|----------|----------------|
| Random lines | 40 | 40 | 0 | 0 | +19.6 boxes |
| Greedy (takes boxes, avoids 3rd sides) | 40 | 37 | 2 | 1 | +10.8 boxes |

`make netgame` plays a full game between two copies of the program over `127.0.0.1`: both
sides draw all 49 lines and report the same final result. We also tested a player quitting
in the middle (the other side is told) and joining when no host is waiting (a clear error).

In endgame positions where the bot's move differed from the greedy move, the bot gained
on average 10 boxes more by the end of the game. The double-cross is where most of that
gain comes from.

## 8. Debugging with GDB and Valgrind

- **Valgrind:** `make valgrind` (run on the Alpine VM) runs both test programs, a scripted
  two-player game (with invalid inputs), a full game against the bot and a full network game.
  Each one reports
  `All heap blocks were freed -- no leaks are possible` and `ERROR SUMMARY: 0 errors`.
  The only heap memory is the bot's memo, freed with `atexit(bot_free)`.
- **Thread checking:** DRD on the Alpine VM and Helgrind on the build machine both report
  0 errors for a full network game (see section 5.2).
- **GDB:** we used a breakpoint on `board_play` and printed the drawn lines
  (`print/x b->lines`) before and after a move, a conditional breakpoint that stops only when
  a move completes a box (`break ... if completed > 0`), a breakpoint on `bot_choose_move` with
  `bt` to see the call path of a bot move, and a breakpoint on the network receiver thread
  (`receiver_main`) with `info threads` to see both threads. More GDB commands are in
  `docs/DEBUGGING.md`.
- Bugs we found and fixed are listed in `docs/DEBUGGING.md`. For example, the first version
  of the endgame search was too slow (3 s per game), and we fixed it with local lookup tables
  and by reusing the memo between turns.

Screenshots of all of this are in section 12.

## 9. Running on Alpine Linux

`setup.sh` installs `build-base`, `gdb` and `valgrind`, builds and tests the game, copies it
to `/usr/local/bin/dots_and_boxes`, and replaces the login prompt on `tty1` in
`/etc/inittab` with `tty1::respawn:/usr/local/bin/dots_and_boxes`. After a reboot the VM
opens directly into the game with no username or password. If the game exits, `init`
restarts it. A normal login is still available on tty2 (Alt+F2) for maintenance.

For a network game between two VMs, both VMs need a network adapter on the same network
(VirtualBox "Bridged Adapter", or the same "Internal Network"). `ip addr` shows each VM's IP
address.

## 10. Conclusion

We built a complete console Dots and Boxes game in modular C, with a two-player mode, a
hard bot, and a network mode with a receiver thread protected by a mutex. The bot plays a fast heuristic early and switches to a perfect search at the end,
where the game is decided. Using a bit mask for the board made both the box-completion check
O(1) and the exact search practical.

**Possible improvements:** use the "long chain rule" to steer the middle game, and start the
exact search earlier with alpha-beta pruning.

## 11. Team contributions

Both team members know every part of the project and can explain all of it in the demo.

| Member | Main work |
|--------|-----------|
| Mohammed Alhaiqi | Sprint 1: board representation and O(1) box check, safe input, two-player game loop and menu, Makefile, board tests and scripted game, Alpine boot-to-game setup (`setup.sh`), complexity analysis and GDB/Valgrind guide, final report and slides |
| Hasan Balfaqih | Sprint 2: hard bot (heuristic phase and exact endgame search) and bot tests; Sprint 3: network game (host/join, protocol), receiver thread with mutex and condition variable, network test, Sprint 2/3 documentation |

## 12. Screenshots

Sections 12.1 to 12.6 are screenshots taken on our Alpine Linux VM in VirtualBox. Section 12.7
was captured on our Linux build machine (Ubuntu 24.04): Helgrind does not run on the VM (see
section 5.2).

### 12.1 Setting up the Alpine VM

Booting the Alpine 3.24 ISO in VirtualBox:

![Alpine live boot](screenshots/vm_00a_alpine_live_boot.png)

`setup-alpine`: timezone, NTP client and choosing the fastest APK mirror:

![setup-alpine](screenshots/vm_00b_setup_alpine.png)

After installation: `eth0` is up (10.0.2.15), the community repository is enabled in
`/etc/apk/repositories`, `apk update` works and `git` is installed:

![Network and repositories](screenshots/vm_01_network_and_repos.png)

Installing the compiler and `make` with `apk add git build-base`:

![apk add build-base](screenshots/vm_02_apk_build_base.png)

Cloning our repository on the VM:

![git clone](screenshots/vm_03_git_clone.png)

`setup.sh` on the VM: the game builds with `-Wall -Wextra -Wpedantic` and no warnings, the board
tests pass, the binary is installed in `/usr/local/bin`, and `tty1` now runs the game:

![setup.sh](screenshots/vm_04_setup_script.png)

After `reboot`, the VM opens straight into the game menu with no username or password
(the Sprint 1 version of the menu):

![VM boots into the game](screenshots/vm_05_boots_into_game.png)

### 12.2 Sprint 1: two-player game on the VM

Invalid input (a single number, a symbol) is rejected and the same player is asked again:

![Invalid input](screenshots/s1_01_invalid_input.png)

A valid move (`0 0 0 1`): the line is drawn, the scores are printed and the turn passes to B:

![Valid move](screenshots/s1_02_valid_move.png)

Player B completes a box and plays again. A line that is already drawn (`0 0 0 1`) and two
dots that are not neighbours (`0 0 2 2`) are both rejected:

![Extra turn and invalid moves](screenshots/s1_03_extra_turn_invalid_moves.png)

A full scripted game (`tests/full_game.txt`): every box is claimed and the result is declared,
here a 10 to 10 draw:

![Game over](screenshots/s1_04_game_over.png)

### 12.3 Sprint 1: Valgrind and GDB on the VM

`make valgrind` (Valgrind 3.25.1): the board tests and the full scripted game both report
`All heap blocks were freed -- no leaks are possible` and `ERROR SUMMARY: 0 errors`:

![Valgrind on the VM](screenshots/s1_05_valgrind.png)

GDB, breakpoint on `board_play`: before the move `b->lines` is `0x0`, after `next` it is `0x1`,
so bit 0 (line 0) has been set:

![GDB breakpoint](screenshots/s1_06_gdb_breakpoint.png)

`bt` shows the call stack `main` → `game_play_two_players` → `board_play`:

![GDB backtrace](screenshots/s1_07_gdb_backtrace.png)

A conditional breakpoint, `break game.c:59 if completed > 0` (line 59 in the Sprint 1 version of
`game.c`), lets the game run normally:

![Conditional breakpoint set](screenshots/s1_08_gdb_conditional_set.png)

It stops only when a move completes a box: `completed = 1`, `board.score = {0, 1}` and
`board.owner[0] = 'B'`:

![Conditional breakpoint hit](screenshots/s1_09_gdb_conditional_hit.png)

### 12.4 Sprints 2 and 3: final version on the VM

The final menu on the Alpine VM, with the bot and the network game:

![Final menu](screenshots/final_01_menu_on_vm.png)

Network game, host side. The host chooses option 3, then Host. An IP address typed at the port
prompt by mistake is rejected, and the default port 5555 is used. Player B connects from another
machine, and the host plays A:

![Network game: host connected](screenshots/s3_01_network_host_connected.png)

Moves arrive over the network (`Player B plays: 1 0 2 0`). Player A completes a box with
`1 1 2 1`, plays again, then waits for Player B's move:

![Network game: moves](screenshots/s3_02_network_moves.png)

### 12.5 Version control

Sprint 1 commit history on GitHub:

![Commit history](screenshots/git_01_commit_history.png)

Sprint 2 and 3 work done on a separate branch (`sprint2-bounus`) and merged with a pull request:

![Sprint 2 branch](screenshots/git_02_sprint2_branch.png)

### 12.6 Sprints 2 and 3: Valgrind, DRD and GDB on the VM

The final version's menu on the VM console:

![Final menu on the VM console](screenshots/final_02_menu_vm_console.png)

`make valgrind` on the VM, part 1: the board tests report 0 errors and no leaks, and the bot
tests start:

![make valgrind, part 1](screenshots/s23_01_valgrind_part1.png)

`make valgrind`, part 2: the bot tests pass; the scripted two-player game, the full game
against the bot (one 4,194,304-byte allocation, the bot's memo, freed) and both sides of the
network game all report `ERROR SUMMARY: 0 errors`:

![make valgrind, part 2](screenshots/s23_02_valgrind_part2.png)

Helgrind on the VM stops with an internal assertion inside Helgrind (`hg_main.c:5411`) when the
program calls `pthread_join` in `net_close` (`net.c:247`). It is a failure of the tool, not a
report about our program:

![Helgrind assertion on Alpine](screenshots/s23_03_helgrind_crash_on_alpine.png)

DRD, Valgrind's other thread checker, runs the full network game on the VM: 0 errors on both
sides, and both players see the same result:

![DRD 0 errors](screenshots/s23_04_drd_0_errors.png)

GDB on a game against the bot: the breakpoint on `bot_choose_move` (`bot.c:294`) is hit right
after the human's first move, and `bt` shows `main` → `game_play_vs_bot` → `play` →
`bot_choose_move`:

![GDB bot_choose_move](screenshots/s23_05_gdb_bot_choose_move.png)

GDB on the network game (joining a host on 127.0.0.1:5555): after connecting, a second thread
starts and hits the breakpoint in `receiver_main` (`net.c:82`). `info threads` shows the main
thread and the receiver thread:

![GDB receiver thread](screenshots/s23_06_gdb_receiver_thread.png)

### 12.7 Build machine: Helgrind with and without the lock

`make helgrind`: a full network game with both players under Helgrind, 0 errors:

![Helgrind](screenshots/build_helgrind_network_game.png)

The experiment from section 5.2: with the lock removed in `receiver_main`, Helgrind reports
over 100 errors on each side, including a data race on the queue counter at `net.c:93`:

![Helgrind without the lock](screenshots/build_helgrind_without_lock.png)

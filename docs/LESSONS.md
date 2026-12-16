# Lessons from real integrations

What we learned putting Current into Acid's own games: a football manager sim, a football match game and
a ski racing game. It is for anyone using Current in a game or working on Current itself. Dates are when
the lesson was learned.

Current is the networking member of the Harbor family: Current (networking), [Ripple](https://acidgorgon.github.io/Ripple/)
(state sync), [Anchor](https://acidgorgon.github.io/Anchor/) (saving), [Tide](https://acidgorgon.github.io/Tide/)
(motion) and [Lighthouse](https://acidgorgon.github.io/Lighthouse/) (profiling).

## 1. Design rules for the library

- **Easy first.** A game must be able to switch from Blink by changing one line in `rokit.toml`. Existing
  `.blink` schema files keep working. Anything new is an opt-in option, never a new default that changes
  behaviour (Acid 2026-11-16).
- **Beat stock, measured.** Every speed claim comes from the [benchmark harness](./guide/performance.md)
  against stock Blink and the other libraries, median of several interleaved runs. Do not claim a gain you
  did not measure.
- **Coexist with Blink.** Current uses its own remote names (`CURRENT_RELIABLE_REMOTE` and so on), its own
  `_G._CURRENT` and `[Current]:` warnings, so one place can run a stock Blink schema and a Current schema
  side by side. Keep it that way: games migrate one schema at a time.
- **Secure by default, honest about limits.** "Properly secure too" (Acid 2026-11-16). The server receive
  never throws, bad packets go to a handler, and limits are on by default (see [Security](./guide/security.md)).
  Decided **not** to add payload encryption, sequence counters or a per-server runtime shuffle: the key would
  live in the client, so it is obscurity that costs CPU for no real protection.
- **Made with Claude notice.** README and docs home keep the short notice: "**Made with Claude.** Most of
  Current was written with [Claude](https://claude.ai), Anthropic's AI, to speed up my own Roblox workflow. Issues and pull
  requests are welcome." README: a `> [!NOTE]` alert after the intro. Docs home: a `::: tip Made with Claude`
  block right after the frontmatter. Every Harbor library and every docs rebuild keeps it (Acid 2026-11-16).

## 2. Integration lessons

### Current only speeds what goes through it

In the football manager sim, Current carried the ball snapshot stream and the schema events, but player
and bot bodies moved by engine physics and a separate possession system. So the match got a small gain
and the hub (data-heavy UI traffic) a bigger one. Before you promise a gain, list what really goes
through your schema. Big costs outside it (engine character replication, whole-table `FireClient`
calls, a motion library) stay the same until you move them too (2026-11-16).

### Turn it on behind a switch

All three games put each Harbor library behind a switch module (for example `LibsConfig.Current = false`)
with a Studio override attribute on `ReplicatedStorage`. Rules that held up:

- All switches off must equal today's live game, exactly. Test that path too, not only the new one.
- Undo = set the switch back to false. The old path stays in the code until the new one has shipped and
  survived real players.
- Migrate in a test place first, never straight in the live place.

### Schema changes ship client and server together

Removing an event from a schema shifts the event ids of every event after it. With `ShuffleEventIds`
the ids are seeded by the schema hash, so **any** schema edit changes them. Always regenerate and publish
server and client code together. A client built from an older schema will send events the server reads as
something else (or rejects as invalid).

### Keep a second schema on stock Blink if you need to

The football match game moved its match schema to Current but left its menu schema on stock Blink for the
first pass. That is fine: the remote names do not clash. Move the second schema later, on its own test.

### Rate limits need numbers from play

The default per-second limits are a starting point. The football match game added its own per-event
`Rate` values, but those numbers were not checked in real play when they shipped. Watch the invalid
packet handler in a real session (a busy player near the ball sends the most) before you tighten them,
or honest players get dropped events.

### Lighthouse hooks reach a game only through a release

Current's Lighthouse hooks live in the generated code. A game only gets them after a new Current
release and a regenerate. They add about 19 KB of native code per generated module (2026-11-17).

### Tooling

- Forge looks for the `current` tool first, then `blink`. If Forge says `Unknown option "Both"`, it is
  still running stock Blink (see [Using with RBX Forge](./guide/rbx-forge.md)).
- In cloud containers `rokit install` can fail on the GitHub API. Download the release asset
  (`current-linux-x86_64.tar.xz`) directly instead.
- Released by `workflow_dispatch` (Actions > Release), because cloud sessions cannot push tags.
- After the repo rename, use the new remote URL; the old one can fail auth for pushes.

## 3. Studio gotchas (any Harbor game)

- `require()` from a Studio command or plugin (for example an `execute_luau` tool) gets a **separate copy**
  of a module. Its state shows defaults, not the running game. Read live state through instances,
  attributes or a debug module the game exposes.
- The Rojo panel can say Connected after a Play stop and still not push a disk edit. Check the script's
  source length or hash in Studio after a sync you depend on.
- Studio Play with several clients: tool calls to the server and client windows run one after another,
  not in parallel.

## 4. Benchmarking notes

- The harness compresses time, so set the per-second limits to `0` in benchmark builds, or they throttle
  the run.
- Plain RemoteEvents look cheap in the mock only because the mock hides Roblox's C++ serialization; their
  wire size is 3 to 4 times bigger. Real Studio timing of a 300-entry table through `FireClient` was about
  0.3 ms against about 3 us for a buffer.
- The mock copies buffers at Fire time, like Roblox. That exposed a buffer-reuse bug in another library;
  keep it on.

## 5. Open issues

Still to check in a real Roblox server (not the mock):

- `option ReuseSendBuffers` relies on Roblox copying the buffer at Fire time. Not yet verified in Studio,
  so it stays off by default.
- `os.clock` behaviour of the per-second rate buckets and weak-table cleanup of players who leave.

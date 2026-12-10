# Quorum

A shared room where a group holds one conversation with Claude — and each person's questions run on their own Claude account, not on a key anybody has to pay for.

Built by Aanchal Routela and Deepak, December 2026.

---

## The problem

A group chat can't have Claude in it. Shared conversations are read-only, so anyone who wants Claude's read on a decision has to leave the chat, ask alone, and paste the answer back. Four people end up with four Claudes and four halves of the same argument.

Quorum is that conversation in one room, with Claude in it as a facilitator rather than a participant.

## What it does

- **One room, one conversation.** Everyone reads everything. No private replies, no side threads.
- **Each person asks on their own Claude.** Every answer is tagged with whose account ran it. Running out is a soft state — you keep reading and talking, and other people can still ask.
- **An argument map, not a transcript.** A live panel showing who holds which position, what the room has settled, the one thing it's genuinely split on, and what nobody has checked yet.
- **A decision memo** at the end, for whoever wasn't there.

## How it works

### No server

Quorum is a single published Claude artifact — one HTML file. Everything it needs comes from capabilities the artifact declares:

| Capability | Used for |
|---|---|
| `db` | The shared record: messages, argument map, rolling summary, the room's question |
| `room` | Live presence and streaming. Nothing persists here by design |
| `user` | Who is viewing, and the names beside messages |
| `sample` | Asking Claude, on the viewer's own account |
| `downloads` | Saving the decision memo |

No backend, no database to host, no API key in the page.

### Flat context

`sample` is memoryless — every call carries its own context. The naive approach re-sends the whole transcript and gets linearly more expensive with every message. Quorum never does that. A question carries:

1. the **argument map** — compact JSON of positions, agreements, the live disagreement, open questions
2. a **rolling summary** — older turns folded into prose, extended incrementally rather than regenerated
3. the **last ten turns**, whole
4. the asker's **private note**, if they wrote one

All four are bounded, so cost per question stays roughly constant. A room on its 200th message costs about what it did on its 5th, and someone who joins late isn't paying for everything said before they arrived. The *What Claude sees* panel shows the real numbers live.

The map is maintained by a cheap `quick`-tier call after each answer, returning strict JSON that the app validates and clamps before storing. The same object is both the context Claude receives and the panel the room reads — the thing that makes the product different is the thing that makes it affordable.

### Fairness as a permission, not a convention

```
msgs          read: view    write: owner
msgs/{self}                 write: interact
shared        read: view    write: interact
```

Each person owns exactly one document, `msgs/<their id>`, holding their own messages. Everyone reads every document; nobody can write to anyone else's. So "you cannot cancel, edit or delete someone else's turn" isn't enforced by the interface — the permission doesn't exist. The stop button aborts a local `AbortController` that only the asker holds.

Honest limits: `self` rules are not encryption, so the artifact's owner could publish looser rules later; and a public artifact's shared data is readable by anyone signed in with the link.

### Running out is not an error

`sample` rejects with `rate_limited` when the viewer has no room left. Quorum moves that person to a soft state: `@claude` pauses with its return time on the button, and everything else keeps working. `not_granted` hides the feature rather than failing.

The principle under both the quota model and the write rules is the same: no person's limits should become anyone else's problem.

## Running it

**Live, with everything working:** open the published artifact. That is the only place `db`, `room`, `sample` and `downloads` exist.

**This repo:** `index.html` is the whole application. Open it locally or serve it anywhere — it detects that the capabilities are absent and drops into demo mode on a recorded conversation, with an on-screen notice saying so. The interface, argument map, per-person permissions, quota states and side-by-side view all work. Live Claude answers, shared history and presence do not.

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Demo mode

Four simulated identities with different plan states, seeded with a real scenario. It exists because multiplayer software is impossible to test or present alone.

**Side by side** splits the screen into two people's views of the same room — same messages, different quota states and different permissions. That's the quickest way to see what the write rules actually do.

In the published artifact, questions asked in demo mode still run on the presenter's own Claude. Identity is simulated; billing is not. The demo bar says so on screen.

## What this is not

Not the first shared-Claude room — [RClaude](https://devpost.com/software/rclaude) and [clawgether](https://github.com/ofershap/clawgether) got there first, and RClaude leads with the same per-sender billing idea. Both are developer tools: terminals, coding sessions, a server you install. Quorum is a link, and it is built around a group disagreeing rather than a team coding.

Not yet tested with a live group.

It cannot detect anyone's Claude plan. The plan labels in demo mode are scenario settings; the real app only learns someone is out of room when a question is refused.

## Licence

MIT

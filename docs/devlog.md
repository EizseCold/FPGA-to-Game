# Devlog

## Quick Reference

### Checkpoint tracker

| Checkpoint | Goal | Status | Started | Finished | Hours (logged) | Git tag |
|---|---|---|---|---|---|---|
| Pre-A | Research and decisions | In progress | 2026-12-07 | | | |
| A | CPU plus tile display, Pong/Snake-class game | Not started | | | | `checkpoint-a` |
| B | Sprites, scrolling, interrupts, main game | Not started | | | | `checkpoint-b` |
| C | Color and sound (stretch) | Not started | | | | `checkpoint-c` |

### Moments to capture 

### Open questions

## Log

### 2026-12-07: Project kickoff and repo setup

**Tags:** `#planning` `#decision`
**Checkpoint:** Pre-A

**Goal for the session:** Turn the idea into a plan I can actually follow.

**What I did:**
- Scoped the project as an 8-bit-console-class system: custom ISA, CPU, tile and sprite video chip, assembler, and one game, on an FPGA and playing on a TV.
- Defined three checkpoints (A: CPU and tile display, B: sprites, scrolling and interrupts, C: color and sound)
- Drafted the `README.md` and `decisions.md`.
- Created the GitHub repo, `fpga-to-game`.

**Problems / confusions:** None yet.

**Next steps:**
- [ ] Start the research phase (see Research Tasks in the tracker)
- [ ] Look into DVI vs HDMI

**Sources used:** None yet.

---

## Template for new entries

Copy this to the **top** of the Log section.

```markdown
### YYYY-MM-DD: Short title of what happened

**Tags:** `#tag` `#tag`
**Checkpoint:** Pre-A | A | B | C

**Goal for the session:** One sentence.

**What I did:**
- ...

**What worked:**
- ...

**What broke / what I got stuck on:**
- Symptom:
- What I tried:
- Cause (if found):
- Fix (if found):

**What I learned:**
- ...

**Video moment?** Yes / No. If yes: what was recorded, where the file is stored.

**Next steps:**
- [ ] ...

**Sources used:** (link to entries in sources.md)
- ...

**Commits / images:** (hashes or links)
- ...
```

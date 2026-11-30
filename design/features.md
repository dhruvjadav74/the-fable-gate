# Claude Game: Features

> Working title: **Workspace City**
> Status: design draft, 2026-11-30
> V1 hook: **"A villain that remembers how you beat it."**

---

## 1. Vision

A 2D top-down open-world game where **Claude** (the orange sunburst) is the playable hero.
Players explore Workspace City, fight the villain **The Overload**, and learn real Claude
features by using them as gameplay. It's built for both non-tech and tech players.

**Learning promise:** after playing, a player can explain what Claude is, how to ask it
well, how its models differ, what agents like Cowork do, and why you stay in control.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Perspective | 2D top-down open city (no 3D) |
| Format | A single Claude artifact, playable in the browser, installable as an app |
| V1 hook | Learning villain (memory + upgrades its brain when hurt) |
| Combat | Real-time action |
| Delegate-mode failure | Funny, never punishing: silly result + a hint, no health loss |
| Villain Diary | Shown after every fight |
| Weapons | Earn, then choose (unlock by progress, switch freely once unlocked) |

---

## 3. Controls: two ways to play Claude

### 🎮 Hands mode
- WASD / arrows to move, mouse or keys to attack, `E` to interact
- Full control, every step manual

### 💬 Delegate mode
- Press `Tab`, type an instruction (e.g. "collect the lost emails and sort them")
- **Claude** controls the character via in-game tools only:
  `walk_to`, `pick_up`, `drop`, `use_tool`, `ask_permission`, `say`
- Lazy prompt → funny clumsy result + hint. Clear prompt → impressive result.
- Risky actions trigger **Permission prompts** the player approves or denies
- **The weapon you hold decides which real model runs Delegate mode**

---

## 4. Model Armory (models = weapons)

| Weapon | Model | Strength | Weakness | Energy cost |
|---|---|---|---|---|
| 🗡️ Twin Daggers | Haiku | Very fast, clears swarms | Weak vs armor | 1 |
| ⚔️ Balanced Blade | Sonnet | Reliable all-rounder | Best at nothing | 5 |
| 🔨 Deep Hammer | Opus | Shatters armor / hard problems | Slow, charge time | 15 |
| ✨ Fable Blade | Fable | Slows time; plan a 3–5 move combo that auto-executes | Huge cost, long cooldown, overkill on small foes | 40 |

- **Energy = tokens.** Every swing costs token coins. Choose the right model, not the biggest.
- **Charge = effort.** Short hold = low effort quick slash; long hold = high effort strike.
- **Stats are directional, not benchmarks.** Faster/cheaper vs deeper/slower is true;
  exact damage numbers are game balance, not claims about the models.

---

## 5. Gear (other Claude features)

| Slot | Item | Feature | Effect |
|---|---|---|---|
| Off-hand | 🛡️ Cowork Shield | Cowork | Blocks busywork, converts it into energy |
| Off-hand | 🏮 Search Lantern | Web search | Reveals fake (hallucination) enemies |
| Off-hand | 🔗 Connector Hook | Connectors (MCP) | Grapple to other islands/tools |
| Off-hand | 🔨 Artifact Builder | Artifacts | Build turrets/bridges from a description |
| Rune | 📜 Skill Runes | Skills | Socket into weapon for special abilities |
| Backpack | 🎒 Context Pack | Context window | Limited slots; choose what to carry |

---

## 6. The Learning Villain (V1 core)

### Two-brain architecture
```
⚡ Reflex brain  (local code, 60fps)   → moves, dodges, fires attacks instantly
🧠 Strategy brain (Claude, at each brain upgrade)   → reads battle report, picks next strategy
📊 Battle report                        → weapon, HP, energy, dodge habits, spam, damage taken
```

Strategy response (JSON):
```json
{
  "read": "Player spams Daggers at long range",
  "next_attack": "armored_charge",
  "intensity": 0.7,
  "taunt": "Tiny knives? I have 400 unread emails of ARMOR.",
  "weakness_window": 3
}
```

### Gets smarter as it gets hurt (in-fight)
| Villain HP | Brain | Behavior |
|---|---|---|
| 100–75% | Haiku, low effort | Reacts to the last thing you did |
| 75–50% | Sonnet | Spots patterns ("you always dodge left") |
| 50–25% | Opus, high effort | Sets traps, baits your favorite move |
| < 25% | Fable (one plan) | Plans its full final phase around your loadout |

On-screen banner: *"This villain is now powered by Opus."*

### Remembers how you beat it (across fights): the Diary
- After every fight Claude writes short diary notes about what happened
- Next fight, the diary is fed back in, so the villain counters your favorite trick
- Diary is **shown to the player** after every fight (funny and transparent)

### Fairness rules
1. **Picks from a known attack library**: it can't invent impossible moves
2. **The game clamps all numbers**: no unbeatable configs
3. **Every attack has a tell**: glowing eyes while it "thinks" (also hides API latency)
4. **Every strategy leaves a weakness window**
5. **Every counter opens a new weakness**: forces players to try new weapons/tools
6. **Hubris**: 3 player losses in a row → the villain gets overconfident and takes risks
7. **Diary holds ~5 lessons**: old tricks can work again (teaches the context window)
8. **Claude slow/unavailable** → reflex brain keeps fighting with a built-in fallback pattern

### Honest lesson
> "Claude doesn't learn by changing its brain. It remembers by keeping notes,
> just like the villain's diary."

---

## 7. The Director (live level generation)

- Runs **between** levels, not during fights
- Builds layouts from **pre-made map chunks** (always playable)
- Picks quests, enemy mix, ambush points based on the player's history
- Generates NPC side quests ("Baker Bob has 300 unread orders")
- Fallback: handcrafted levels if Claude is unavailable

---

## 8. How it runs

The whole game is one Claude **artifact** (`artifacts/workspace-city.html` + `sprites/`):
- Plays in the browser or the Claude app; **Install as app** from the Claude desktop app gives it its own window and dock icon.
- **Live villain brain (opt-in):** uses the player's own Claude account through the artifact. No API key, no server.
  About 5 quick requests per fight: opening taunt, a plan at each brain upgrade, and the Diary.
- If the live brain is off, declined or slow, the built-in simulated brain keeps the game running.

### Guardrails
- The villain only picks moves from a fixed list (`bats`, `lead`, `rain`); anything else is ignored
- Claude's text is shown as plain text only
- Live brain is off unless the player ticks it

---

## 9. Tone & humor
- Office-life jokes work for everyone (meetings, inbox, "FINAL_v3")
- Dev jokes live mainly in Code Canyon (tech path)
- The Overload is the running gag and gets more desperate every district

---

## 10. Open questions
- [ ] Internal tool vs public release? (Claude logo/branding is Anthropic's; public may need an original character)
- [ ] Who keeps lesson text accurate as Claude's features change?
- [ ] Optional later: local 2-player co-op (Human + Claude)

---

## 11. Current playable (the artifact)
**Desktop Downtown** as a side-scrolling platformer across a computer desktop:
- Window title bars are platforms, the dock is the floor, Trash cans are pits
- Twin Sparks (Haiku) and Deep Blast (Opus, unlocked by the Opus chip)
- Claude grows through 6 forms as you collect model upgrades
- Cowork Shield turns emails into tokens
- Boss: **The Overload**, with a simulated or live Claude brain and the Villain's Diary

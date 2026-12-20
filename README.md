# ss_autoplay — Sound Space autoplay for Matcha

One file, one chunk, no dependencies. Host `ss_autoplay.lua` on a raw URL and
load it:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/<you>/<repo>/main/ss_autoplay.lua"))()
```

The Matcha docs disagree with themselves on `game:HttpGet` — the Classes page
documents `DataModel:HttpGet(url, headers)`, the VM-limitations page says
engine HTTP is not hooked and to use `httpget(url)`. If the first form comes
back empty, use the second:

```lua
loadstring(httpget("https://raw.githubusercontent.com/<you>/<repo>/main/ss_autoplay.lua"))()
```

Everything lands in a menu tab named **Autoplay**.

## written against Matcha, not against an executor

Matcha is an external LuaVM that emulates the Roblox API instead of hooking
it, and that changes three things that would otherwise be reflexes:

| reflex | what Matcha needs |
|---|---|
| `Instance.new()` for a menu | not available at all — `UI.AddTab` is the menu |
| `return API` at the end of the chunk | top-level returns are dropped by `loadstring` — the API is on `_G.SSA` |
| convert mouse coords through the GUI inset | `mousemoveabs` already takes viewport pixels, the same space `WorldToScreen` returns — no conversion |

## how notes are found

Sound Space's internals were not supplied — no dump, no symbols — so nothing
here looks for a note by name, path, attribute or chart table. A note is
identified by what it does:

1. Every `BasePart` in Workspace is collected, depth-limited, every two
   seconds.
2. Each sweep, each part's **world-space velocity** is measured from its own
   two most recent positions.
3. A part is a note while its own speed exceeds `min_speed`, the component
   of that velocity aimed at the camera exceeds half of it, it is nearer
   than `max_dist`, and it lands within `max_eta`. Arrival time is
   `(distance − hit_distance) / closing_speed`.
4. The note with the smallest positive arrival time is the target, held
   sticky until it lands or something arrives 60 ms sooner.

Measuring the part's own velocity rather than its distance to the camera is
what makes this camera-independent. Distance-to-camera changes when the
*camera* moves, so turning with the mouse made every wall and floor look
like it was closing in and the cursor chased scenery. A static part has zero
world velocity no matter where the camera points.

Once notes are seen, their parent container is remembered and later sweeps
cover only that container.

Detection thresholds are sliders on the right of the tab. Widen them if notes
are being missed; the Status section shows how many parts are tracked and how
many are currently classed as approaching.

## cost

Every `Position` read crosses the emulator boundary, so the number of reads
per second is the thing that decides whether the game stutters:

| | parts | rate | reads/sec |
|---|---|---|---|
| first build | up to 2000 | every rendered frame | ~480,000 at 240 fps |
| now, searching | up to 600 | 30 Hz | 18,000 |
| now, narrowed to the note container | container children | 90 Hz (`Sweep rate`) | a few thousand |
| now, autoplay off | up to 600 | 2 Hz | 1,200 |

Between sweeps the target is carried forward on the velocity already
measured, which costs nothing, so dropping the sweep rate costs far less
accuracy than it looks like it should. **Lower `Sweep rate` first if the
game still stutters.**

## prediction

The cursor is not sent to where a note is. It is sent to where the note will
be when it lands:

```
arrival_point = position + velocity * time_to_arrival
screen_target = WorldToScreen(arrival_point)
```

Early in its flight a note is nowhere near the pixel it will land on, so
projecting the current position chases it and arrives late. Projecting the
arrival point means the cursor is already settling as the note gets there.
The sample is held 40 ms short of the camera plane because the projection
degenerates at zero depth; if it still comes back off-screen, the current
position is used instead.

`latency` is the one value nothing here can measure — it is your whole
input-to-hit path. Start at 0. Hitting late means raise it, early means lower
it.

## modes

| | Legit | Semi | Blatant |
|---|---|---|---|
| travel lead | 340 ms | 160 ms | snaps 35 ms out |
| timing jitter | σ 22 ms, −12 ms bias | σ 8 ms, −4 ms bias | none |
| position error | σ 9 px, capped 26 | σ 2.6 px, capped 8 | none |
| hand tremor | 2.4 px @ 1.7 Hz | 0.9 px @ 2.4 Hz | none |
| speed cap | 2600 px/s | 7000 px/s | unlimited |
| target accuracy | 96.5% | 100% | 100% |
| between notes | drifts 3.5 px | drifts 1.2 px | still |
| easing | smootherstep + overshoot | smoothstep | step |

Legit misses on purpose to hold its accuracy target, and drifts around the
last landing point rather than parking dead still. Every per-note value is
derived from the part's `Instance.Address`, so a given note always gets the
same error — the movement reads as a hand instead of a filter, and the same
run twice behaves the same way.

Each row is a slider on the Humanize section, which is paged per mode.

## when you move the mouse

"Hands off while you move the mouse" is on by default. The cursor's real
position is read from `Player:GetMouse()` every frame rather than assumed
from the last command, so the script always knows where the pointer actually
is; if it is more than `yield_px` from where the script last put it, that was
you, and aiming stops for `yield_time` seconds. The Status section shows
`your mouse has it - hands off` while that is in effect.

## controls

The Keybind sits under the Enabled toggle and is unbound by default —
left-click it in the menu to bind, right-click for hold/toggle/always/click.
Matcha drives the toggle from it, so nothing else is needed.

"Only while Roblox is focused" uses `isrbxactive()` and is on by default, so
the cursor is never yanked while you are in another window.

```lua
_G.SSA.status()              -- parts, approaching, eta_ms, output, misses
_G.SSA.set("enabled", true)
_G.SSA.set("latency", 0.02)
_G.SSA.mode("blatant")       -- legit | semi | blatant
_G.SSA.rescan()
_G.SSA.unload()              -- removes the tab, disconnects the loop
```

Re-running the loader unloads the previous copy first.

## if something is missing

Every capability is probed at load and each failure prints exactly one line
and disables exactly that feature:

- no `WorldToScreen` → cannot aim, everything else still reports
- no `mousemoveabs` → falls back to `mousemoverel`, then to nothing
- no `UI` global → no tab; drive it from `_G.SSA`
- a part destroyed mid-sweep → that frame is dropped and a rescan queued

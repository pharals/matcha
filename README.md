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

1. Every `BasePart` in Workspace is collected, depth-limited, once a second.
2. Each frame, each part's distance to the camera is compared with last
   frame's. Closing speed and the velocity vector come out of that
   difference — measured, not assumed.
3. A part is a note while it is closing faster than `min_speed`, is nearer
   than `max_dist`, and lands within `max_eta`. Arrival time is
   `(distance − hit_distance) / closing_speed`.
4. The note with the smallest positive arrival time is the target.

This survives any note representation — parts, models, pooled and recycled
objects — because it only reads `Position`, and it needs no calibration.

The one assumption it makes is that **the camera is static**, which is what
makes "distance is closing" mean "a note is coming". If the camera sweeps,
the whole room closes at once; the script detects that case (more than 60
parts approaching) and says so in one line rather than aiming at scenery.

Detection thresholds are sliders on the right of the tab. Widen them if notes
are being missed; the Status section shows how many parts are tracked and how
many are currently classed as approaching.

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

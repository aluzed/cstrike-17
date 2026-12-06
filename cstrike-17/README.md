# Counter-Strike 1.7

**Counter-Strike 1.7** is a new Counter-Strike built on Counter-Strike 1.6: the
same maps, weapons and movement, with the utility, the economy and the match
format of Counter-Strike 2, a Vulkan renderer with ray tracing and a 64-bit
engine.

It is an unofficial game made by fans, not by Valve. It needs your own copy of
[Counter-Strike on Steam](https://store.steampowered.com/app/10/CounterStrike/):
the maps, models and sounds are read from it.

This folder is the game's client (`client.dll`, the HUD, the effects, the
weapon prediction) and its menus. The repository,
[aluzed/cstrike-17](https://github.com/aluzed/cstrike-17), holds the whole game: the
engine (Xash3D FWGS), this client, the server's game library (ReGameDLL_CS),
the bots (YaPB), Half-Life 1.5 and the Windows installer.

> **Counter-Strike 1.7 does not play with Counter-Strike 1.6.** Client and
> server both have to be 1.7: the game has its own game protocol (`cs17-1`).
> The server browser lists only 1.7 servers, and a 1.6 client or server is
> refused at connection with a message saying which version is needed.

## What's new

| | Counter-Strike 1.6 | Counter-Strike 1.7 |
|---|---|---|
| Fire grenades | none | molotov (T, $400), incendiary grenade (CT, $500) |
| Smoke | 20 flat sprites, 15 s | a volume that fills the place, 17 s, blown open by an HE grenade |
| Ammo | bought in the buy menu (6 and 7) | none to buy: every weapon comes with all its ammo |
| Buy menu | equipment on 8 | equipment on 6, the grenades together, molotov/incendiary on 6 |
| Knife | slash and stab | also thrown (E + fire) or lobbed (E + secondary fire) |
| Scoreboard | sorted by frags | sorted by damage dealt, with a DMG column |
| Match | by hand, with plugins | built in: MR12, first to 13, side switch, overtime |
| Game modes | plugins | `sv_mode match`, `ffa`, `csdm ffa`, `csdm team` |
| Crosshair | a few settings | full options page, presets, share codes |
| Rendering | OpenGL | Vulkan, from Classic to Ultra with ray tracing |
| Console | the old curtain | a window: selection, copy, suggestions, filter |

## Molotov and incendiary grenade

![The molotov's fire on de_dust2](docs/images/molotov-fire.jpg)

The terrorists' **molotov** and the counter-terrorists' **incendiary grenade**
work as in Counter-Strike 2.

- **Buying**: equipment menu (6), item 6 for both teams, after the smoke
  grenade. $400 for the molotov, $500 for the incendiary, one at a time.
  Console: `molotov`, `incgrenade`.
- **Throwing**: it flies like a flashbang and bounces off walls.
  - **On the ground** it bursts into a pool of fire: flames laid out to
    100 units around the burst, stopped by walls and drops, with an orange
    light on the ground as far as it burns.
  - **In the air**, if its fuse runs out first (2 seconds), it bursts without
    fire.
- **The fire** burns 7 seconds (the incendiary 5.5) and hurts about 40 HP a
  second whoever stands in it. Armour counts. A burn slows to 85% of the speed
  and never pushes, so you can always run out of it.
- **A smoke grenade puts it out.**
- **Kill feed**: the thrower and the molotov's icon.

Each team has its own model: a bottle with its rag for the terrorists, an
AN-M14 canister for the counter-terrorists. The models are made for this game.
The weapon list uses Valve's MOLOTOV icon from Condition Zero, and an
INCENDIARY icon drawn for the game.

![The molotov and the incendiary grenade in hand](docs/images/molotov-incendiary-view.jpg)

## Smoke: a volume that an HE grenade blows open

![A smoke, then the same smoke blown open by an HE grenade](docs/images/smoke-blast.jpg)

In 1.6 a smoke is 20 large sprites drifting in the air. In 1.7 it is a
**volume**, as in Counter-Strike 2:

- **It fills the place.** The smoke spreads from the grenade cell by cell,
  stopped by walls: it takes the shape of a corridor, a door or a room. It
  reaches about 145 units, and is drawn as hundreds of small puffs lit from
  above.
- **It lasts 17 seconds**, as in CS2. From 13 seconds it thins from its
  edges inwards, then it is gone.
- **An HE grenade blows it open.** The blast empties an oval in the smoke,
  long along the line of the throw: for a moment you see through the middle,
  while the sides keep some smoke. 1.5 seconds later the smoke flows back
  from the outside in, over 2.5 seconds.
- **A blast never makes a smoke last longer.** It ends when it would have
  ended.
- **Everyone sees the same smoke**: the volume is built from the map and a
  seed sent with the grenade, not from each client's random numbers.
- **The bots see through the hole** (ReGameDLL_CS's bots).

`cl_smoke_volume 0` brings back Valve's 20 sprites.

## Economy and buy menu

**Ammo isn't bought any more.** As in Counter-Strike 2, a weapon comes with
all its ammo: the magazine and a full reserve. A player who survives the round
gets their reserve refilled at the next spawn. In deathmatch (`csdm`) the
reserve never runs out.

**The buy menu is laid out again around that:**

| Key | Main menu |
|---|---|
| 1 to 5 | Pistols, Shotguns, SMGs, Rifles, Machine guns (unchanged) |
| **6** | **Equipment** (was 8; 6 and 7 used to sell ammo) |
| A, R | Autobuy, Rebuy |
| 0 | Cancel |

| Key | Equipment, terrorists | Equipment, counter-terrorists |
|---|---|---|
| 1 | Kevlar | Kevlar |
| 2 | Kevlar + helmet | Kevlar + helmet |
| 3 | Flashbang | Flashbang |
| 4 | HE grenade | HE grenade |
| 5 | Smoke grenade | Smoke grenade |
| **6** | **Molotov** | **Incendiary grenade** |
| 7 | Night vision | Defuse kit |
| 8 | | Tactical shield |
| 9 | | Night vision |

The grenades sit together, as in CS2. The molotov and the incendiary have
their own pictures in the menu, rendered from their models. The text menus
(`_vgui_menus 0`) follow the same layout, and the key bindings no longer offer
the ammo actions.

## Throwing the knife

![The knife, before the throw](docs/images/knife-throw.jpg)

With the knife in hand, hold **E**:

- **E + fire: a straight throw.** The knife flies fast and flat, then drops
  after a short while: about 600 units on flat ground, with enough flight time
  to be seen and dodged. 100 damage in the head, 90 in the body, 70 in the
  arms and legs. Armour doesn't reduce it.
- **E + secondary fire: a lob.** It is slower, with full gravity, and you aim
  it like a grenade. Rising it barely hurts (45). Coming down it kills: 100 in
  the head and body, 90 in the arms and legs.

The knife then lies where it fell. Anyone without a knife picks it up by
walking over it, and a survivor without one gets one at the next round.
Without E, the knife slashes and stabs as in 1.6.

## Match, game modes and scoreboard

The server switches between modes with one command, and the map restarts:

| Command | Mode |
|---|---|
| `sv_mode match` | A competitive match, run from start to end on its own |
| `sv_mode ffa` | Rounds, everyone against everyone: the last player alive wins |
| `sv_mode csdm ffa` | Deathmatch with respawn, everyone against everyone |
| `sv_mode csdm team` | Deathmatch with respawn, terrorists against counter-terrorists |

**Match**:
- warmup until 10 players are on the server, then one more minute;
- the first team to 13 rounds wins, and the sides switch after 12;
- at 12-12, overtime: the first team to 16 wins, and the sides switch after 3
  overtime rounds;
- a short interlude at the start, at half time and at overtime: a camera
  travels slowly past the two teams standing in their spawns, with each
  player's name. At the end, only the winners are shown.

**Deathmatch**: random spawn points away from the other players, and a kill
gives health back and reloads the weapon.

**Scoreboard**: each team is sorted by the damage dealt to enemies during the
match, in a DMG column, with the team's total. Frags keep their meaning: a
defuse still gives 3, and the kill feed still counts frags.

## Maps

de_dust2 has a small crate behind the big one at mid, on the terrorists' side.
You can climb from the floor to the catwalk with crouched jumps: floor, small
crate, big crate, catwalk.

## Crosshair

- **An options page** with a pixel-exact preview of the enhanced crosshair
  (`xhair_*`).
- **Presets.**
- **Share codes**: `crosshair_export` copies a code, and `crosshair_import`
  pastes it on another client.

## Rendering and engine

- **Vulkan renderer** in the video options: a preset (Classic, Low, Medium,
  High, Ultra with ray tracing), and ray-traced shadows, ambient occlusion,
  reflections and lighting, applied at once. A status line says what is
  missing: the Vulkan renderer, or a GPU and driver that can trace rays. See
  [`Documentation/ref-vk.md`](../Documentation/ref-vk.md).
- **64-bit engine and game on Windows.** Ray tracing on AMD needs it, since
  AMD's 32-bit Vulkan driver has none.
- **A new console**: a window over the game and the menu, with a TrueType font
  sized for the screen. You can select text with the mouse and copy it with
  Ctrl+C, get suggestions for commands and cvars, use the history, and filter
  the log. Same key (²).

## Installation

**Windows**: the installer is built from
this repository (`scripts/installer/windows`,
see its README). It installs Half-Life 1.5 and
Counter-Strike 1.7 together, and asks for your Steam folder: the game data is
read from your Steam install (`-rodir`), and nothing of Valve's is copied or
shipped.

## Configuration (CVars)

### Client

| CVar | Default | Description |
|---|---|---|
| `cl_smoke_volume` | 1 | `1` the volumetric smoke, `0` Valve's 20 sprites |
| `cl_smoke_debug` | 0 | Prints the smokes' stats and enables `smoke_test`, `smoke_blast_test`, `smoke_stats` |
| `hud_color` | "255 160 0" | HUD color in RGB |
| `cl_quakeguns` | 0 | Draw centered weapons |
| `cl_weaponlag` | 0 | Weapon lag/sway |
| `xhair_enable` | 0 | Enhanced crosshair |
| `xhair_color` | "0 255 0 255" | Crosshair's color (RGBA) |
| `xhair_size` | 4 | Crosshair size |
| `xhair_gap` | 0 | Space between the crosshair's lines (0 to 15) |
| `xhair_thick` | 0 | Crosshair thickness |
| `xhair_pad` | 0 | Border around the crosshair |
| `xhair_dot` | 0 | Crosshair dot |
| `xhair_t` | 0 | T-shaped crosshair |
| `xhair_additive` | 0 | Additive crosshair |
| `xhair_dynamic_move` | 1 | Jumping, crouching and moving affect the dynamic crosshair |
| `xhair_dynamic_scale` | 0 | Scale of the dynamic crosshair's movement |
| `xhair_gap_useweaponvalue` | 0 | The gap depends on the active weapon |

### Server (ReGameDLL_CS)

| CVar | Default | Description |
|---|---|---|
| `mp_buy_ammo` | 0 | `1` lets ammo be bought again |
| `mp_refill_bpammo_weapons` | 2 | Full reserve on purchase and at spawn (`3` in csdm: it never runs out) |
| `mp_molotov_duration` | 7.0 | Seconds the molotov's fire burns |
| `mp_incendiary_duration` | 5.5 | Seconds the incendiary's fire burns |
| `mp_molotov_damage` | 40 | Fire damage per second |
| `mp_molotov_radius` | 100 | Reach of the fire around the burst |
| `mp_molotov_detonate_time` | 2.0 | Fuse: bursts in the air without fire after it |
| `mp_molotov_gravity` | 0.55 | The bottle's gravity |
| `mp_molotov_throw_scale` | 1.0 | Throw speed scale |
| `mp_molotov_debug` | 0 | Shows the burning ground (sv_cheats: `molotov_here`, `molotov_at x y z`) |
| `mp_smoke_blast_radius` | 200 | Reach of an HE grenade's blast in a smoke |
| `mp_knife_throw` | 1 | Throwing and lobbing the knife |
| `mp_knife_throw_speed` | 1000 | Speed of a thrown knife (units/s) |
| `mp_knife_throw_flat` | 0.25 | Seconds of flat flight before it drops |
| `mp_knife_throw_gravity` | 1.2 | Gravity once it drops |
| `mp_knife_throw_dmg_head` / `_body` / `_limb` | 100 / 90 / 70 | Damage of a thrown knife |
| `mp_knife_lob_dmg_head` / `_body` / `_limb` | 100 / 100 / 90 | Damage of a lobbed knife, coming down |
| `mp_knife_lob_dmg_rise` | 45 | Damage of a lobbed knife, rising |
| `mp_knife_throw_debug` | 0 | Tells the thrower where the knife hit and lies |

The game modes and the match have their own page, with their settings:
[`Documentation/game-modes.md`](../Documentation/game-modes.md).

## Building

The client is built from its folder:

```shell
git clone https://github.com/aluzed/cstrike-17
cd cstrike-17/cstrike-17
```

### Windows (64-bit)
```shell
cmake -A x64 -S . -B build
cmake --build build --config Release
cmake --install build --prefix <path-to-your-installation>
```
With Visual Studio 2026, add `-G "Visual Studio 18 2026" -DENABLE_YY_THUNKS=OFF`.
The libraries are named `*_amd64.dll`. For a 32-bit build, use `-A Win32`.

### Linux and macOS
```shell
cmake -S . -B build
cmake --build build --config Release
cmake --install build --prefix <path-to-your-installation>
```

### Using CMakePresets.json
```shell
cmake --preset <preset-name>
cmake --build build
cmake --install build --prefix <path-to-your-installation>
```

## Credits

Counter-Strike 1.7 is built on [CS16Client](https://github.com/Velaron/cs16-client)
by [Velaron](https://github.com/Velaron), a reverse-engineered Counter-Strike 1.6
client. You can [support Velaron's work](https://boosty.to/velaron) on Boosty.to.

CS16Client's important contributors:
* [a1batross](https://github.com/a1batross), initial project creator and maintainer.
* [jeefo](https://github.com/jeefo), the creator of [YaPB](https://github.com/yapb/yapb).
* The people behind [ReGameDLL_CS](https://github.com/rehlds/ReGameDLL_CS) project.
* [Vladislav4KZ](https://github.com/Vladislav4KZ), bug-tester and maintainer.
* [SNMetamorph](https://github.com/SNMetamorph), author of the PSVita port.
* [Alprnn357](https://github.com/Alprnn357), touch menus maintainer.
* [wh1tesh1t](https://github.com/wh1tesh1t), [pwd491](https://github.com/pwd491), [Elinsrc](https://github.com/Elinsrc), [xiaodo1337](https://github.com/xiaodo1337), [nekonomicon](https://github.com/nekonomicon), [lewa-j](https://github.com/lewa-j) and others for minor contributions.

The engine is [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs). Counter-Strike
is a trademark of Valve Corporation. This project is not affiliated with Valve.

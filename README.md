# Rift Squadron • Singularity

Welcome to **Rift Squadron**, a fast-paced 3D synthwave arcade shooter played right in your web browser — no downloads, installs, or build steps required.

Ride a curved neon maglev rail through alien canyons under a glowing black-hole eclipse, weave through plasma fire, reflect enemy shots back at them, deploy miniature gravity wells, and face towering dreadnought bosses.

---

## Quick Start

1. Open **`rift-squadron-singularity.html`** in any modern browser (Chrome, Edge, Firefox, or Safari).
2. Click one of the **3 Rift Fighters** (or press `1`, `2`, or `3`) to preview your ship on the rail.
3. Press **`Enter`**, **`Space`**, or click **Launch** to start playing!

> **Audio Tip:** Sound and the procedural synthwave soundtrack start automatically on your first key press or click. Press **`M`** anytime to mute or unmute.

### Editions in This Folder

This repository preserves the evolution of the game across four standalone HTML files:

| File | Edition | Highlights |
| :--- | :--- | :--- |
| **`rift-squadron-singularity.html`** | **Singularity *(Recommended)*** | Full experience: 3 playable fighters, Gravity Singularity Well, Storm/Sniper Parries, Style Rank (`D`–`SSS`), Rift Mod Bay roguelite upgrades, 5 enemy types, Rift Meteors, 4 sector themes, 2 mega-bosses, 6-voice synthwave score, and Gamepad support. |
| `rift-squadron-eclipse.html` | Eclipse | Adds the live black-hole eclipse skybox, Dash-Reflect homing parries, and Overdrive energy wings. |
| `rift-squadron-overdrive.html` | Overdrive | Adds multi-wave sectors, Barrel-Roll Dash, Graze & Overdrive surge, power-ups, Wingman Drones, dive-bombers, *The Rift Leviathan* boss, and WebAudio synthwave music. |
| `index.html` | Neon Canyon *(Original)* | The original single-wave Neon Canyon arcade prototype. |

*The rest of this guide focuses on **Rift Squadron • Singularity** (and most core controls apply across earlier editions too).*

---

## Controls

### Keyboard & Mouse

| Action | Keys / Mouse |
| :--- | :--- |
| **Move Left / Right** | `A` / `D` or `←` / `→` |
| **Fire Cannons** | `Space` (hold for continuous fire) |
| **Barrel-Roll Dash / Reflect** | `Shift` or double-tap `A`/`D` (`←`/`→`) |
| **Gravity Singularity Well** | `Q`, `F`, or `Right-Click` |
| **Rift Overdrive** *(at 100%)* | `E`, `W`, `X`, or `↑` |
| **Select Fighter / Mod Upgrade** | `1`, `2`, `3` or `Left-Click` |
| **Pause / Resume** | `P` or `Esc` |
| **Toggle Audio** | `M` |
| **Relaunch After Game Over** | `Enter` or `Left-Click` |

### Controller (Gamepad API)

| Action | Controller Input |
| :--- | :--- |
| **Move** | Left Stick or D-Pad |
| **Fire** | `A` / Cross or `RT` / R2 |
| **Dash-Reflect** | `B` / Circle or `LB` / L1 |
| **Gravity Singularity Well** | `X` / Square or `RB` / R1 |
| **Rift Overdrive** | `Y` / Triangle or `LT` / L2 |
| **Start / Pause** | `Start` / Options |

---

## Choose Your Fighter

Pick your playstyle in the launch hangar before takeoff:

1. **Vanguard MK-IV *(Balanced Assault)***
   * **3 Hull Lives** • Balanced speed, dash cooldown, and twin pulse cannons.
   * **Overdrive:** Rapid hyper tri-cannons with a piercing golden center lance.
   * *Best for learning the ropes.*

2. **Phantom Vortex *(Reflect Specialist)***
   * **3 Hull Lives** • Fastest rail speed, ultra-short `0.85s` dash cooldown, and a huge parry window.
   * **Primary:** Fast triple needle volley.
   * **Overdrive:** Fires **Homing Eclipse Lances** that curve into enemies automatically.
   * *Best for aggressive dashing, chain-parries, and high Style Ranks.*

3. **Titan Rail-Cruiser *(Heavy Firepower)***
   * **4 Hull Lives** • Slower top speed, but hits like a truck with heavy twin autocannons.
   * **Overdrive:** Fires **Twin Piercing Singularity Beams** straight through entire columns.
   * *Best for survivability and shredding armored waves and bosses.*

---

## Core Mechanics

### 1. Dash-Reflect & Storm Parries (`Shift`)
Dashing performs a 360° barrel roll along the rail with brief invulnerability — **and turns incoming enemy shots against them**:
* **Reflect:** Dashing through an enemy projectile converts it into a high-damage **homing emerald bolt** that splashes kinetic damage on impact and charges your Overdrive (`+16%`).
* **Cooldown Reset:** Reflecting 1 shot cuts your Dash cooldown in half. Reflecting **2 or more shots in a single dash** triggers a **`STORM PARRY`** and **instantly resets your Dash**, letting you chain-parry right through dense bullet patterns!
* **Sniper Parry:** Reflecting a white Prism Sniper bolt triggers **`SNIPER PARRY!!`**, turning it into a massive piercing golden lance (`8.5` damage).

### 2. Gravity Singularity Well (`Q` / `F` / `Right-Click`)
Launch a miniature black hole up the canyon (`9.5s` cooldown). When it anchors near enemies or mid-canyon, it:
* Pulls in and **devours enemy bullets** (turning danger into fuel).
* Drags nearby enemies inward while dealing continuous gravity damage.
* Collapses in a **Supernova** whose damage scales with every bullet it swallowed.

### 3. Graze & Rift Overdrive (`E` / `W` / `↑`)
* **Graze:** Dodging close to enemy fire without getting hit sparks a **`GRAZE +60`** bonus and charges your Overdrive meter.
* **Overdrive:** Once your bottom-center gauge hits **100%**, trigger Overdrive to blast away every enemy bullet on screen for bonus points, deploy golden energy wings, gain `1.5x` score, and unleash supercharged cannons.

### 4. Combo Chain & Style Rank (`D` → `SSS`)
* Destroying enemies quickly builds a **Combo Chain** (up to `x8` multiplier).
* Combining kills, grazes, and parries raises your **Style Rank** (`D` *Drift* → `C` *Cruise* → `B` *Blitz* → `A` *Apex* → `S` *Supernova* → `SS` *Stellar* → `SSS` *Singularity*), multiplying your score up to **`3.2x`** and unlocking extra synthwave lead melodies! Taking hull damage drops your Style Rank.

### 5. Canyon Shields
Three segmented cyan energy barriers sit in front of your rail. They absorb enemy fire (and recharge partially between sectors), but enemy ships descending all the way down—or a Boss Ion Beam—will shred them.

---

## Power-Ups & The Rift Mod Bay

### In-Combat Power-Up Cores
Destroyed enemies, Rift Meteors, and Mystery UFOs drop spinning 3D cores that slide toward your rail — strafe into them to collect:
* **Triple Plasma *(Cyan)*** — Wide 3-way plasma fan volley.
* **Piercing Rail *(Gold)*** — High-velocity lance that punches through shields and entire columns of enemies.
* **Wingman Drone *(Violet)*** — Deploys an orbiting mini-fighter (up to 3) that fires synchronized bolts and sacrifices itself to block 1 incoming hit.
* **Aegis Repair *(Green)*** — Restores `+4` HP to all canyon shields.

### Rift Mod Bay (Permanent Run Upgrades)
After clearing every **2nd wave** and every **Boss**, combat pauses and the **Rift Mod Bay** opens. Pick 1 of 3 permanent upgrades for the rest of your run:
* **Chrono Thrusters** — `-25%` Dash cooldown & `+20%` Parry radius.
* **Plasma Overclock** — `+20%` fire rate & `+15%` bolt damage.
* **Aegis Capacitor** — Full shield repair & `+3` max shield HP.
* **Event Horizon Core** — `-30%` Singularity Well cooldown & `+35%` blast radius.
* **Wingman Protocol** — Immediately deploy `+1` Wingman Drone & gain `+1` life.
* **Quantum Harvest** — Magnetizes nearby power-ups toward your ship & `+30%` Overdrive charge rate.
* **Solar Overdrive** — Overdrive lasts `+2.2s` longer & grants `+50%` instant charge.

---

## Enemies, Hazards & Bosses

| Threat | Color | Behavior & Counterplay |
| :--- | :--- | :--- |
| **Scout** | Pink | Fast standard formation fighter (`1` HP). |
| **Interceptor** | Violet | Occasionally breaks formation with a glowing lock-on ring and **dive-bombs** down the canyon firing twin bolts. |
| **Vanguard** | Gold | Heavy armored bomber firing 3-shot spreads; high power-up drop chance. |
| **Aegis Weaver** | Green | Projects a front energy shield. Break it quickly with Piercing Rail, Singularity Wells, or Reflected shots (`SHIELD BREAK!`). |
| **Prism Sniper** | White/Pink | Paints a pulsing crimson laser sightline before firing a hyper-fast bolt. **Dash-Reflect it** for a devastating `SNIPER PARRY!!`. |
| **Mystery UFO** | Emerald | Streaks across the far horizon — destroy it for big points and a **guaranteed power-up**. |
| **Rift Meteors** | Molten Gold | Tumble down the canyon. Shoot them—or **dash straight through them**—to shatter them for bonus Overdrive and drops! |

### Boss Encounters (Every 3rd Sector)
* **The Rift Leviathan *(Sector 03, 09, …)*** — Twin destructible Wing Turrets (destroying them drops power-ups and weakens its salvos), escort deployment at 50% HP, and a tracked canyon-length **Ion Beam** — watch the pulsing lane warning and dash out before it fires!
* **The Eclipse Sovereign *(Sector 06, 12, …)*** — A celestial orbital dreadnought ringed by **4 rotating shield petals** and swirling spiral bullet curtains designed for chaining **Storm Parries**.

Defeating a Boss awards **`+5,000`** bonus points, restores all shields, grants **`+1` extra life**, and opens the **Rift Mod Bay**.

---

## 5 Quick Tips for New Pilots

1. **Watch the glow under your ship:** Two subtle arcs beneath your fighter show when **Dash** *(cyan)* and **Singularity Well** *(violet)* are ready so you never have to look away from incoming fire.
2. **Don't just dodge — reflect!** Dashing *into* an enemy volley instead of away from it deals huge homing damage, clears bullets, resets your dash on multi-parries, and skyrockets your Style Rank.
3. **Throw Gravity Wells at big threats:** Dropping a Singularity Well in front of Vanguards, Aegis Weavers, or a Boss Spiral Curtain deletes incoming bullets and charges a huge supernova blast.
4. **Save Overdrive as an emergency button:** Triggering Overdrive (`E` / `W`) instantly vaporizes every enemy projectile on screen and gives you brief invulnerability — perfect when cornered.
5. **Break Boss wings/petals first:** Boss cores take reduced damage while their wing turrets or orbital petals are intact, and breaking them drops fresh power-ups mid-fight.

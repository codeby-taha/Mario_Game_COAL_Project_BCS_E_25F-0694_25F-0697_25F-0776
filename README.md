# Super Mario Engine

A single-player platform game for the **EL2003 Computer Organization and Assembly Language (COAL)** semester project at **FAST National University**. The game uses 8086-compatible instructions in 16-bit real mode, NASM assembly, and VGA graphics in DOSBox.

The project contains one level, **World 1-1**, with a 60 × 12 tile map. The player moves through pipes, pits, blocks, enemies, and stairs to reach the flag pole before time runs out.

## Team and responsibilities

| Roll number | Name | Modules designed |
|---|---|---|
| 25F-0694 | Muhammad Taha Hayyat | Modules 1–5: Program skeleton, video mode, level map, sprites and frame buffer |
| 25F-0697 | Abulrehman Rizwan | Modules 6–10: Camera, keyboard interrupts, timer, player physics and collision detection |
| 25F-0776 | Ahmad Ismat | Modules 11–15: Enemies, blocks, power-ups, scoring, HUD, game states and win/lose/restart |

Record actual individual contributions before submission; module ownership has not been confirmed.

Integration testing is shared. Constants, macros, and data are stored in `mario.asm`; changes to these shared definitions should be coordinated between members.

## Project files

```text
mario.asm       Main source, graphics routines, shared constants/macros/data
player.asm      Input, interrupts, physics, collision helpers, and scrolling
gameplay.asm    Enemies, game rules, HUD, menus, and state transitions
build.bat       Optional build helper (calls NASM)
README.md       Project documentation
MARIO.COM       Generated executable after a successful build
```

`mario.asm` includes the other two assembly files with `%include`. Assemble only `mario.asm`; all three sources become one `.COM` executable. Keep the three source files in the same folder.

## Requirements

- DOSBox 0.74-3 or later, with VGA support.
- NASM; use a trusted DOS assembler from the local tools folder or an installed host assembler. AFD is optional for local debugging.
- All three assembly source files.

The source declares `CPU 8086`, `BITS 16`, and `ORG 100h`. VGA and DOS/BIOS services are platform requirements in addition to CPU instruction compatibility.

## Build and run

Open DOSBox. If the project is stored in `C:\mario`, enter:

```dos
mount c C:\mario
c:
nasm -f bin mario.asm -o MARIO.COM
MARIO.COM
```

Replace the host folder path in the `mount` command if your project is elsewhere. Assemble inside DOSBox when using the included DOS version of `nasm.exe`.

`MARIO.COM` is created by the assembly command. Rebuild it after editing any of the three source files. You may use `build` instead of the NASM command. No separate linker is required.

## Controls

| Key | Action |
|---|---|
| Left / Right arrow | Move; accelerate in the selected direction |
| Left Shift + direction | Run |
| Space | Jump; hold for a higher jump, release for a shorter jump |
| P | Pause or resume |
| Up / Down arrow | Change the title-menu selection |
| Enter | Select a menu option or continue from an end screen |
| Esc | Return to the title while playing/paused; exit from the title |
| Hold T on the title screen | Show the colour-test screen |

## Gameplay

- Start with **3 lives**, **300 seconds**, and Small Mario with **1 HP**.
- Collect coins and mushrooms, hit question blocks, and stomp enemies for points.
- A mushroom gives **1,000 points** and changes Small Mario into Super Mario with **2 HP**. Collecting another mushroom while Super gives points without increasing health further.
- Super Mario can break bricks. Enemy damage changes him back to Small Mario and grants about two seconds of invulnerability.
- Small Mario dies from enemy damage. Pits and time expiry kill either form.
- Goombas flatten when stomped. Koopas become stationary shells; kicking a shell sends it sliding into enemies.
- Collecting **100 coins** grants an extra life and resets the coin counter. Lives are capped at **99**, and score at **999,999**.
- The camera scrolls right after Mario passes the screen midpoint and never scrolls backward.
- Touching the flag starts the win sequence. Remaining time gives **50 points per second** as a completion bonus.
- After losing a life, the level resets while score and coins are retained. A new game resets score, coins, lives, and the level.

## Implementation

### Display and memory

VGA mode 13h provides a **320 × 200**, 256-colour display at segment `A000h`. Tiles and sprites are drawn into a separate **64,000-byte framebuffer**, then copied to video memory with string instructions.

The program uses DOS `INT 21h`, functions `4Ah` and `48h`, to resize its memory block and allocate the framebuffer segment. Code, game data, and stack share the main `.COM` segment. The working map is restored from the original map when a life restarts.

Text is drawn using a copy of the BIOS 8 × 8 font. Sprite and tile artwork is stored as bitmap data in the source.

### Input, timing, and movement

Custom `INT 09h` and `INT 08h` handlers maintain keyboard state and timer ticks. The PIT is programmed for approximately **30 ticks per second**, with the original timer handler chained at the appropriate accumulated interval.

Simulation consumes pending ticks individually; rendering happens after catching up. Movement includes acceleration, friction, braking, gravity, jump-height control, and tile collisions. The original interrupt vectors and timer rate are restored when exiting normally.

Velocities use signed **8.8 fixed point**. Positions use a whole-pixel word plus a fractional byte, an extended **16.8 representation**, so coordinates can span the 960-pixel level.

### Procedures and scoring

Ordinary procedures receive their parameters through the stack, with the context segment pushed last. Callees remove their arguments and preserve registers that are not return values. Interrupt handlers use the interrupt calling convention instead.

The score is stored in two 16-bit words and updated using `ADD`/`ADC`. This supports a 32-bit number without requiring 32-bit CPU registers. NASM macros expand into assembly instructions; for example, `PUSHI` supplies an 8086-compatible way to push immediate arguments.

## Game states

| State | Behavior |
|---|---|
| Title | Start/exit menu and optional colour-test display |
| Playing | Update input, physics, enemies, collisions, score, time, and camera |
| Paused | Keep the game scene visible with a pause overlay; freeze gameplay |
| Dying | Play the death movement before removing a life |
| Life-lost | Briefly show remaining lives, then reset the level |
| Win sequence | Slide down the flag pole and move toward the castle |
| Level complete | Display completion results and the time bonus |
| Game over | Display the final result after all lives are lost |
| Exit | Restore hardware state, return to text mode, and exit to DOS |

## Adjustments and limitations

- Position storage extends the suggested 8.8 format to cover the full level width.
- If a mushroom is collected beneath a low ceiling, Super Mario keeps a short hitbox and sprite until there is room to expand. His feet stay fixed and HP becomes 2 immediately.
- Death movement finishes only after both the minimum animation duration and Mario leaving the screen.
- Only one level is implemented. Walking animation is included; sound, a second level, saved high scores, fireballs, score pop-ups, and a low-time blink are not implemented.
- 8086 instruction compatibility does not establish a guaranteed frame rate on a physical original-speed 8086 system.

## Verification

The team reported successful compilation and all 20 entries in its gameplay/technical checklist after local testing of Version 2. The name/roll-number update has not been independently rebuilt or retested. Rebuild MARIO.COM, verify the title and capture evidence for the report. Record the actual test setup, results, and any remaining deviations. Earlier claims of 22 automated regression cases are not independently evidenced by the supplied archive.

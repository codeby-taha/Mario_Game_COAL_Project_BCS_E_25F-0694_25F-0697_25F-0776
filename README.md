# Super Mario Engine

## Project Overview

Super Mario Engine is a single-player platform game developed as a semester project for **EL2003 – Computer Organization and Assembly Language (COAL)** at FAST National University, Chiniot-Faisalabad Campus.

The game is written in 8086-compatible assembly language using NASM and runs in 16-bit real mode through DOSBox. It demonstrates the practical application of assembly language programming, hardware interrupts, memory management, graphics rendering, collision detection, and game development.

The game features World 1-1, a scrolling level based on a 60 × 12 tile map. The objective is to guide Mario through obstacles, pipes, enemies, blocks, and pits while collecting coins and power-ups before reaching the flagpole within the given time.

## Project Information

| Field | Details |
|---|---|
| Course | EL2003 – Computer Organization and Assembly Language |
| University | FAST National University |
| Campus | Chiniot-Faisalabad |
| Section | BCS 3E |
| Semester | Fall 2026 |
| Lab Instructor | Shahzad Tanveer |
| Programming Language | 8086 Assembly Language |
| Assembler | NASM |
| Execution Environment | DOSBox |

## Team Members and Responsibilities

| Roll Number | Name | Assigned Modules |
|---|---|---|
| 25F-0694 | Muhammad Taha Hayyat | Modules 1–5: Program skeleton, video mode, level map, sprites, and frame buffer |
| 25F-0697 | Abulrehman Rizwan | Modules 6–10: Camera scrolling, keyboard interrupts, timer, player physics, and collision detection |
| 25F-0776 | Ahmad Ismat | Modules 11–15: Enemies, blocks, power-ups, scoring, HUD, game states, and win/lose/restart mechanics |

The project is organized into three main assembly source files according to the assigned responsibilities. Integration and overall gameplay testing are shared team responsibilities.

## Key Features

- VGA graphics using Mode 13h with a resolution of 320 × 200 pixels.
- Smooth horizontal camera scrolling.
- Mario movement with acceleration, friction, gravity, and variable jump height.
- Small Mario and Super Mario forms.
- Goomba and Koopa enemy interactions.
- Collectible coins and mushroom power-ups.
- Interactive question blocks and breakable bricks.
- Score, health, lives, coin counter, and countdown timer.
- Custom keyboard and timer interrupt handlers.
- Double-buffered graphics rendering.
- Walking animation and temporary invulnerability effects.
- Title menu, pause menu, death sequence, level completion, and game-over screens.
- Flagpole interaction and time-based completion bonus.
- Restoration of the original interrupt handlers upon normal exit.

## Project Structure

| File | Description |
|---|---|
| `mario.asm` | Main program, graphics routines, sprite rendering, level map, shared constants, macros, and data |
| `player.asm` | Keyboard input, interrupt handling, timer, player movement, physics, collision detection, and camera scrolling |
| `gameplay.asm` | Enemy behavior, blocks, power-ups, scoring, HUD, menus, and game state management |
| `build.bat` | Batch script for assembling the project |
| `MARIO.COM` | Compiled and playable game executable |
| `README.md` | Project documentation |

The main source file, `mario.asm`, includes `player.asm` and `gameplay.asm` using NASM's `%include` directive. Therefore, only `mario.asm` needs to be assembled to generate the complete executable.

All three assembly files must remain in the same directory.

## System Requirements

- DOSBox 0.74-3 or later with VGA support.
- NASM assembler.
- All three assembly source files.
- AFD debugger (optional, for debugging).

The project uses the following assembly directives:

- `CPU 8086`
- `BITS 16`
- `ORG 100h`

These directives ensure that the program uses 8086-compatible instructions and follows the DOS `.COM` executable format.

## Build and Execution

### Running the Game

Open DOSBox and mount the project directory.

For example, if the project is located at `C:\nasm\Mario`, enter:

    mount c C:\nasm\Mario
    c:
    MARIO.COM

The game will start using the compiled executable.

### Compiling the Source Code

To compile the project, execute the following command inside DOSBox when using a DOS-compatible NASM assembler:

    nasm -f bin mario.asm -o MARIO.COM

Alternatively, use the provided build script:

    build.bat

After successful compilation, launch the game:

    MARIO.COM

NASM must be available in the mounted directory or accessible through the environment's executable path. The executable should be rebuilt whenever changes are made to any assembly source file.

No separate linker is required.

## Game Controls

| Key | Action |
|---|---|
| Left Arrow | Move left |
| Right Arrow | Move right |
| Left Shift + Direction | Run |
| Spacebar | Jump |
| Hold Spacebar | Perform a higher jump |
| P | Pause or resume the game |
| Up / Down Arrow | Navigate the title menu |
| Enter | Select a menu option or continue |
| Esc | Return to the title menu or exit the game |
| Hold T on Title Screen | Display the colour-test screen |

## Gameplay Mechanics

### Player Health and Lives

The player begins with three lives, 300 seconds, and Small Mario with one health point.

Collecting a mushroom transforms Small Mario into Super Mario, increases his health to two points, and awards 1,000 points.

When Super Mario takes enemy damage, he returns to Small Mario and receives approximately two seconds of temporary invulnerability. Small Mario loses a life upon taking enemy damage.

Falling into a pit or running out of time causes death regardless of Mario's current form.

### Coins and Power-Ups

Coins can be collected throughout the level or obtained by hitting question blocks.

Collecting 100 coins awards an additional life and resets the coin counter. The maximum number of lives is 99, and the maximum score is 999,999.

Super Mario can break brick blocks, while Small Mario can only bump them.

### Enemy Interactions

The game includes two main enemy types:

- **Goomba:** Can be defeated by jumping on it.
- **Koopa:** Retracts into a stationary shell when stomped. The shell can then be kicked to defeat other enemies.

Enemy interactions contribute to the player's score and introduce additional challenges throughout the level.

### Camera Scrolling

The camera moves horizontally when Mario passes the screen midpoint. It follows the player's forward progress while remaining within the level boundaries.

The camera does not scroll backward.

### Level Completion

The level is completed when Mario reaches the flagpole. After contact, Mario slides down the pole and moves toward the castle.

The remaining time is converted into bonus points at a rate of 50 points per second.

After losing a life, the level is restored while the accumulated score and coins are retained. Starting a new game resets the level, score, coins, and lives.

## Technical Implementation

### Graphics and Video Memory

The game uses VGA Mode 13h, which provides a resolution of 320 × 200 pixels with 256 available colours.

Video memory is accessed through segment `A000h`. A separate 64,000-byte frame buffer is used to render the complete scene before transferring it to video memory.

This approach reduces visible flickering and provides smoother rendering.

DOS interrupt `INT 21h`, functions `4Ah` and `48h`, is used to resize the program's memory block and allocate additional memory for the frame buffer.

Sprites and tiles are stored as bitmap data, while text rendering uses a copy of the BIOS 8 × 8 font.

### Level Map and Sprite Rendering

The level is represented using a 60 × 12 tile map containing terrain, pipes, platforms, blocks, and other environmental elements.

The rendering system displays the visible portion of the map according to the camera position.

Sprite rendering supports transparency, horizontal mirroring, and screen clipping, allowing Mario and other game objects to be displayed correctly.

The original level map is preserved separately so that the working map can be restored whenever a life restarts.

### Keyboard and Timer Interrupts

Custom interrupt handlers are implemented using:

- `INT 09h` for keyboard input.
- `INT 08h` for timer-based updates.

The Programmable Interval Timer (PIT) is configured to generate approximately 30 ticks per second.

The game processes pending simulation ticks individually and renders the updated scene after catching up. The original BIOS timer handler is chained at the appropriate accumulated interval to maintain system timing.

The original interrupt vectors and timer configuration are restored when the game exits normally.

### Player Physics and Collision Detection

Player movement incorporates acceleration, friction, braking, gravity, and variable jump height.

Velocities are represented using signed 8.8 fixed-point arithmetic. Positions use a whole-pixel word and a fractional byte, forming an extended 16.8 representation.

This allows Mario and other game objects to move smoothly across the complete 960-pixel level without using floating-point instructions.

Collision detection handles interactions between the player, solid tiles, enemies, blocks, and collectible items.

### Procedures and Stack Management

The program is divided into procedures to improve organization and maintainability.

Ordinary procedures receive parameters through the stack, with the context segment passed as the final argument. Callees remove their arguments and preserve registers that are not used for returning values.

Interrupt service routines follow the interrupt calling convention.

NASM macros are used to simplify repeated operations while maintaining compatibility with the 8086 instruction set.

### Scoring and HUD

The score is represented using two 16-bit words. Arithmetic instructions such as `ADD` and `ADC` allow the program to maintain a 32-bit score without requiring 32-bit processor registers.

The heads-up display presents the player's score, coins, remaining lives, health, world number, and remaining time.

## Game States

| State | Description |
|---|---|
| Title Screen | Displays the main menu and colour-test option |
| Playing | Processes movement, enemies, collisions, scoring, and time |
| Paused | Temporarily freezes gameplay and displays the pause overlay |
| Dying | Executes the player death animation |
| Life Lost | Displays remaining lives before restarting the level |
| Win Sequence | Handles flagpole interaction and movement toward the castle |
| Level Complete | Displays completion results and time bonus |
| Game Over | Displays the final result after all lives are lost |
| Exit | Restores hardware settings and returns control to DOS |

## Testing and Verification

The team tested the game in DOSBox and reported successful compilation, execution, and completion of all 20 entries in its gameplay and technical testing checklist.

Testing covered the following areas:

- Game initialization and title menu.
- Player movement, running, and jumping.
- Camera scrolling and collision detection.
- Coin collection and mushroom power-ups.
- Question blocks and breakable bricks.
- Goomba and Koopa interactions.
- Health, damage, and temporary invulnerability.
- Death, life reduction, and level restart.
- Score calculation and countdown timer.
- Flagpole interaction and level completion.
- Pause, game over, and normal program termination.

Detailed implementation explanations and gameplay screenshots are included in the semester project report.

## Learning Outcomes

This project demonstrates the practical application of several important Computer Organization and Assembly Language concepts:

- 8086 instruction set and register management.
- Stack operations and parameter passing.
- Procedures, macros, and modular programming.
- Memory segmentation and dynamic memory allocation.
- Direct video memory access and graphics programming.
- Hardware interrupts and interrupt service routines.
- Fixed-point arithmetic and movement calculations.
- Collision detection and game state management.
- Program debugging, integration, and testing.
- Collaborative development and Git-based version control.

## Design Considerations and Limitations

- The project contains one playable level, World 1-1.
- Position storage uses an extended fixed-point representation to support the complete level width.
- When Mario collects a mushroom beneath a low ceiling, his health increases immediately, while the larger sprite and hitbox are applied when sufficient space becomes available.
- The death sequence completes after the minimum animation duration and after Mario moves outside the visible screen.
- Walking animation is implemented, but sound effects, additional levels, fireballs, persistent high scores, score pop-ups, and low-time blinking are not included.
- Although the program uses 8086-compatible instructions, performance on original physical 8086 hardware may differ from DOSBox performance.

These limitations provide opportunities for future improvements without affecting the core gameplay mechanics.

## Development Tools

| Tool | Purpose |
|---|---|
| NASM | Assembly and executable generation |
| DOSBox | DOS execution and gameplay testing |
| AFD | Assembly-level debugging |
| Visual Studio Code | Source code editing |
| Git and GitHub | Version control and project collaboration |

## Conclusion

Super Mario Engine brings together low-level programming, computer architecture, graphics, hardware interrupts, and game logic in a single assembly language project.

The project demonstrates how a complete interactive platform game can be developed using 8086-compatible instructions without relying on high-level programming languages or external game engines.

---

**EL2003 – Computer Organization and Assembly Language**

**FAST National University, Chiniot-Faisalabad Campus**

**BCS 3E | Fall 2026**
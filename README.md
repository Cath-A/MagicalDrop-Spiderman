# Magical Drop: Gwen vs. Green Goblin

A real-time puzzle game written in MIPS assembly for the MARS bitmap display, based on *Magical Drop*. You play as Gwen (Ghost-Spider) and have to blow up Green Goblin's incoming bombs before they reach the city.

![Gameplay screenshot](gameplay.png)

## How to Play

- Gwen shoots a web up her column to pick up the nearest bomb, and she can hold several bombs of the same colour.
- Throw them back into a column. **Three or more of the same colour stacked vertically explode**, along with any adjacent bombs of that colour.
- Gravity then pulls bombs up, which can set off chain reactions.
- Every few seconds Green Goblin throws in a new row. It stays hidden until halfway through the countdown, then is revealed before it shifts down.

### Controls

| Key | Action |
|-----|--------|
| `A` / `D` | Move left / right |
| `S` | Shoot web and pick up bombs |
| `W` | Throw held bombs |
| `Q` | Quit |

## Running the Game

1. Open the main file in [MARS](https://dpetersanderson.github.io/) with `macros.asm`, `draw.asm`, `logic.asm`, and `keyboard.asm` in the same folder.
2. Open **Tools → Bitmap Display** and set:
   - Unit width / height: **4**
   - Display width / height: **512 x 384**
   - Base address: **0x10008000 ($gp)**
3. Click **Connect to MIPS**, then do the same for **Tools → Keyboard and Display MMIO Simulator**.
4. Assemble and run.

## Project Structure

| File | Purpose |
|------|---------|
| Main file | Constants, game state, and the main game loop |
| `draw.asm` | Sprites, palettes, and rectangle and sprite drawing |
| `logic.asm` | Grid, matching, flood fill, gravity, and animations |
| `keyboard.asm` | Key input handling |
| `macros.asm` | `push` / `pop` macros |

## Features

- Palette-based sprites, where index 0 is transparent
- Bomb grid stored in row-major memory (7 columns x 10 rows)
- Match-3 detection with stack-based flood fill
- Gravity and chain reactions
- Animated Green Goblin and web
- Timed row shifts with hidden and revealed incoming bombs
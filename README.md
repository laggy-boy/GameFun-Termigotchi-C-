# Shadow the Cat — Termigotchi 🐾

A Windows console virtual pet built in C++. Care for Shadow, an animated ASCII cat, while keeping track of your tasks and earning food money through minigames.

## Features

- Animated cat expressions and quotes that change with hunger.
- Hourly hunger increases and a live countdown.
- Food shop with kibble, tuna, and fancy feast.
- Premium food bonuses and feeding cooldowns.
- Sleep mode with a 24-hour grace period when hunger reaches 150.
- To-do list with up to 10 tasks.
- Snake, Guess the Number, Rock Paper Scissors, and a casino using in-game points.
- AFK mode that awards 10 points every minute while hunger keeps running.
- A two-hour tax timer that resets your point balance.
- Reset Shadow after death while keeping your current tasks and food; points remain subject to tax.

## Build and run

Requires Windows and a C++ compiler with Windows console support, such as MinGW/GCC in Dev-C++.

### Dev-C++

1. Open `Shadow_the_Cat.cpp`.
2. Compile and run it (usually **F11**).

### MinGW terminal

```sh
g++ -std=c++98 Shadow_the_Cat.cpp -o Shadow_the_Cat.exe
```

Run `Shadow_the_Cat.exe` on Windows.

## Main controls

| Key | Action |
| --- | --- |
| F | Feed Shadow |
| S | Open the food shop |
| M | Open minigames |
| A | Add a task |
| D | Delete a task |
| P | Sleep or wake up |
| Q | Quit |
| R | Reset after death |

While sleeping, only P and Q are available. Follow the controls shown inside each minigame.

## Caring for Shadow

Hunger rises by 50 each hour. Reaching 150 while awake causes death. During sleep, reaching 150 starts a 24-hour grace period. Waking during that period gives you one hour to feed Shadow. Ordinary sleep and wake toggles preserve the current hunger countdown.

| Food | Cost | Hunger reduction | Extra time until next hunger | Cooldown |
| --- | --- | --- | --- | --- |
| Kibble | 50 | 50 | None | None |
| Tuna | 200 | 50 | 1 hour | 2 hours |
| Fancy feast | 300 | 100 | 2 hours | 3 hours |

Shadow starts with two servings of kibble. Shop, feeding, minigame selection, and active minigames pause the hunger timer; AFK mode keeps it running. The tax timer continues during menus and games.

## Session data

Progress is stored in memory only. Tasks, food, points, and pet state reset when you close and reopen the program. Resetting the pet after death preserves the current session’s tasks and food, and does not itself reset points.

> “Productivity is temporary. Cat is forever.” — Shadow

# Four-Player Leduc Hold'em

Java version of Leduc Hold'em adapted for up to 4 players, with AI bots and a Godot GUI.

## Getting started

Requirements: JDK 17+ and Godot 4.7.

1. Copy `launcher.properties.example` to `launcher.properties` and set `godot=` to your Godot `.exe` path.
2. Open the `godot` folder once in the Godot editor so it imports the assets.
3. Run `leduc.Launcher` from IntelliJ / VS Code.
   Or from a terminal: `build.bat` (or `build.sh`), then `java -jar godot/engine/leduc-holdem.jar`.
4. In the menu, choose Human or a bot for each seat.

Console version without GUI: run `game.Main`.

## Bots

| Bot | File |
|---|---|
| Random | `src/main/java/game/RandomAgent.java` |
| Greedy | `src/main/java/game/GreedyAgent.java` |
| Human-like | `src/main/java/bots/HumanLikeAgent.java` |
| Q-learning | `src/main/java/bots/QLearningAgent.java` + `QLearningTrainer.java` |
| ISMCTS | `src/main/java/bots/IsmctsAgent.java` |

All bots are listed in `src/main/java/bots/BotRegistry.java`.

## Test the bots

```
test-bots.bat --bots random,greedy,humanlike,qlearning,ismcts --suite --games 500
```

Plays every bot against the human-like bot in 6 settings and prints the results (`test-bots.sh` on macOS/Linux, `--help` for all options).

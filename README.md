# Four-Player Leduc Hold'em

Java version of Leduc Hold'em adapted for up to 4 players, with a Godot GUI.

## Getting started

Requirements: JDK 17+ and Godot 4.7.

1. Copy `launcher.properties.example` to `launcher.properties` and set `godot=` to your Godot `.exe` path.
2. Open the `godot` folder once in the Godot editor so it imports the assets.
3. Run `leduc.Launcher` from IntelliJ / VS Code.
   Or from a terminal: `build.bat` (or `build.sh`), then `java -jar godot/engine/leduc-holdem.jar`.

Console version without GUI: run `game.Main`.

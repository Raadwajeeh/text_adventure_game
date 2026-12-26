# Zuul Tower

A text adventure for the console, written in C#. You are trapped in a five-floor building: find items, survive the traps and unlock the way to the roof.

It is based on the *World of Zuul* assignment, a school project about object-oriented programming.

## Features

- Rooms connected in six directions: north, south, east, west, up and down
- Backpack with a weight limit
- Health that drops when you move or get attacked, and a medkit to heal
- Enemies, traps and a locked door
- Option to play again after the game ends

## Getting started

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/Raadwajeeh/text_adventure_game.git
cd text_adventure_game
dotnet run --project Zuul.csproj
```

## Commands

| Command | Description |
|---|---|
| `go <direction>` | Move to another room |
| `look` | Describe the current room |
| `take <item>` | Pick up an item |
| `drop <item>` | Drop an item |
| `use <item>` | Use an item, for example `use medkit` |
| `use key up` | Unlock the roof door from the control room |
| `status` | Show health and backpack |
| `help` | Show the instructions |
| `quit` | End the game |

## Project structure

```text
text_adventure_game/
├── Program.cs               Entry point
├── Zuul.csproj
└── src/
    ├── Game.cs              Game loop, rooms and events
    ├── Player.cs            Health, backpack and item use
    ├── Room.cs              Description, exits and items
    ├── Inventory.cs         Item storage with a weight limit
    ├── Item.cs
    ├── Parser.cs            Reads the player input
    ├── Command.cs
    └── CommandLibrary.cs    List of valid commands
```

# Warcraft III Custom Maps & Data

A personal collection of **Warcraft III: Reforged** custom maps and gameplay modifications.

This repository contains several modified multiplayer maps, customized hero data, and reusable trigger configurations for improving games against computer-controlled players.

## Features

* 🗺️ **Custom Warcraft III Maps**

  * Several modified `.w3x` maps for Warcraft III: Reforged
  * Includes maps designed for different player counts and team configurations
  * Some maps include randomized starting locations

* ⚔️ **Customized Heroes**

  * Custom hero/object data stored in:

    ```
    Reforged/Data/Customized Hero.w3o
    ```
  * Can be imported into Warcraft III World Editor projects for further customization

* 💰 **Automatic Gold & Lumber for Computer Players**

  * Custom trigger setup that periodically provides additional **Gold** and **Lumber** to computer-controlled players
  * Intended to make AI opponents more competitive and reduce resource limitations during longer games
  * Related files:

    ```
    AutoAdd_Gold_Lumber.wct
    AutoAdd_Gold_Lumber.wtg
    ```

## Included Maps

Current maps include:

```text
(8)RoseHip_random_start.w3x
(10)RoseHip_random_start.w3x
(12)DrimScaep_random_start.w3x
(12)Legions Mana Temple_random_start.w3x
(12)Entrance to the City 3v3v3v3_random_start.w3x
(12)WonderWorld 3v3v3v3_random_start.w3x
```

## Repository Structure

```text
WarCraft3Map/
└── Reforged/
    ├── Data/
    │   ├── AutoAdd_Gold_Lumber.wct
    │   ├── AutoAdd_Gold_Lumber.wtg
    │   └── Customized Hero.w3o
    │
    └── Maps/
        ├── (8)RoseHip_random_start.w3x
        ├── (10)RoseHip_random_start.w3x
        ├── (12)DrimScaep_random_start.w3x
        ├── (12) Legions Mana Temple_random_start.w3x
        ├── (12)Entrance to the City 3v3v3v3_random_start.w3x
        └── (12)WonderWorld 3v3v3v3_random_start.w3x
```

## Usage

The maps can be opened using the **Warcraft III: Reforged World Editor**.

The files under `Reforged/Data` contain reusable customized object and trigger data that can be imported into compatible Warcraft III map projects.

## Purpose

This repository is mainly used to archive and maintain my personal Warcraft III map modifications.

The modifications focus on:

* experimenting with different multiplayer maps,
* creating customized heroes,
* modifying AI gameplay,
* providing computer players with additional Gold and Lumber,
* and making custom games more flexible and enjoyable.

## Disclaimer

Warcraft III and Warcraft III: Reforged are properties of Blizzard Entertainment.

This repository is an unofficial personal modding project and is not affiliated with or endorsed by Blizzard Entertainment.

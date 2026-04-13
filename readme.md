# Cash Bundle Breaker 3D

A chaotic 3D arcade prototype built with **Three.js**.

Drive a cash-powered tank, blast through obstacles, dodge invoice attacks from ATMs, survive vending machine counterfire, and push through all 10 stages to reach the wedding hall.

## Play the Game

Use the live demo here:

[**Play on GitHub Pages**](https://www.thai-square.com/earthlings.land.metaverse-nft-game-worlds/my-first-game-development-project-using-generative-ai/)

## Overview

**Cash Bundle Breaker 3D** is a fast arcade-style action game where the player controls a tank that fires bundles of cash as explosive projectiles.

The goal is simple:

* survive incoming attacks
* collect more cash
* break walls
* push through randomly generated stages
* reach the goal in every stage

The final stage ends with a wedding-themed finish.

This project is currently a **prototype**, focused on gameplay feel, visual style, and stage variety.

## Features

* **3D tank action** with arcade-style movement
* **Normal shot** using cash bundles as bombs
* **Charge Shot Lv1 / Lv2**
* **Lv2 recoil**, which throws the tank backward after firing
* **Random stage generation**
* **10-stage progression**
* Multiple stage themes:

  * Grassland
  * Dirt Yard
  * Poison Swamp
  * Mixed Field
* **Breakable dirt walls**
* **Unbreakable iron walls**
* **ATM enemies** with different attack types
* **Vending machines** that counterattack with drink shots
* **Cash pickups** for ammo economy
* **Mini-map UI**
* **Keyboard and mobile controls**
* **Synthesized audio and sound effects**
* Final goal sequence with a wedding ending

## How to Play

You start each stage with a limited amount of cash and HP.

### Main objective

Reach the goal marker at the end of the stage.

### While playing

* Pick up cash bundles to keep attacking
* Destroy walls to open routes
* Avoid enemy projectiles
* Watch out for vending machine splash attacks
* Use charge shots when you need more power

## Controls

### PC

* **Arrow Keys / WASD**: Move
* **Space (tap)**: Normal bomb shot
* **Space (hold)**: Charge Shot

  * Hold briefly: **Charge Shot Lv1**
  * Hold longer: **Charge Shot Lv2**
* **Mouse click**: Fire normal shot
* **Pause button**: Pause / Resume

### Mobile

* **D-pad buttons**: Move
* **Fire button tap/hold**: Shoot / charge
* **Pause button**: Pause / Resume

## Combat Rules

### Normal Shot

A quick and cheap attack that consumes cash.

### Charge Shot Lv1

A stronger attack that costs more cash and deals heavier damage.

### Charge Shot Lv2

The most powerful shot in the prototype.

However:

* it costs more cash
* it creates a stronger impact
* it pushes the tank backward with recoil

That recoil is part of the gameplay.

## Enemies

### ATMs

ATMs fire invoice-based attacks at the player.

Enemy variants include:

* **Rapid**
* **Sniper**
* **Heavy**

Some ATMs are standard durable machines, while others are **jackpot-type** units that can be destroyed more easily and reward the player with extra cash drops.

### Vending Machines

Vending machines do not behave like standard turret enemies.

Instead, when hit, they can fire drink projectiles back at the player and apply a wet status effect.

## Stage Objects

### Breakable Dirt Walls

These can be destroyed to open shortcuts or new routes.

### Iron Walls

These cannot be destroyed and must be navigated around.

### Trees and Decorative Obstacles

The prototype also includes environmental props and themed stage decoration.

## UI

The game includes:

* stage counter
* theme display
* cash counter
* HP counter
* walls broken
* score
* player state display
* charge state display
* mini-map

## Tech Stack

* **HTML**
* **JavaScript**
* **Three.js**
* **Web Audio API**


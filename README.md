# La Route

A 3D co-op road-trip game in development, made with Godot 4.8 (C#).

2 to 4 players (solo works too) share **one car**, seen in first person, on an **endless road generated procedurally**. The world is dying behind them, so they keep driving toward hope: repairing and upgrading the car with parts found on the way, and stopping at places worth exploring.

![The road, a sign announcing a gas station](images/road.jpg)

## What this repository is

**This repository only presents the project.** The game itself (code, models, textures) stays private for now: some of its textures come from packs that may not be redistributed.

## How it is built

- **Everything comes from one seed.** Every player computes the exact same world on their own machine, so nothing about the world needs to be sent over the network.
- **North-American valleys**, in a painted style: forests, lakes, mountain roads with retaining walls and cut rock, power lines through cleared corridors, Canadian road signs.
- **Places to explore** along the road (a gas station, a hunting cabin, a railcar diner, an abandoned mine…), each one placed where it makes sense and built for searching.
- **Car parts you can take off and put back on**, shared in co-op.

![The gas station, placed in the world](images/gas-station.jpg)

## Made with Claude Code

I'm a beginner and a solo developer. I build the game almost entirely with Claude Code: several Claude sessions work in parallel as a small "studio" (the world, the cars, the places), coordinated by one lead session, with a review step before any big system is coded.

![The gas station in its valley](images/valley.jpg)

## Status

Early development, not playable publicly yet. If some parts become useful to others (Godot tools, procedural road and terrain generation, deterministic co-op helpers), I'd like to open-source them here.

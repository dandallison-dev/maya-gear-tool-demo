

# maya-gear-tool-demo
Maya art tools for gear and art implementation.

# Maya Production Tools

Bullet and Gearset demos showing asset validation and workflow automation.

# Sub Patrol

Sub Patrol began as an underwater simulation where ocean health drove changes in lighting, wildlife, and visual effects. I kept the environmental restoration theme but pivoted to an arcade challenge: launch sea stars to clear urchins from the kelp while keeping otters from stealing your ammo.

- [Kelp Restoration](https://youtu.be/qrkbaf7bkfo) — **Current gameplay.** A full run of the arcade challenge, from aiming sea stars and clearing urchins to the “Kelp Restored!” payoff.
- [Ocean Health](https://youtu.be/bKujpD6k7yo) — **Early technical breakdown.** How I used Unity and C# to turn changes in ocean health into visible changes in lighting, wildlife, and effects.

## Gearset entry generator

Artists enter an asset name, gear-piece types, and armor status. The tool validates the inputs, then generates the entry and copies it to the clipboard.

![Gearset tool demo](Gearset_Tool_Demo_Public.gif)

[Watch the MP4 version](MayaPython_GearsetGenerator.mp4)

## Bullet tool

The Bullet tool takes the art source filename without its extension, automatically updates the relevant repository files, and exports game-ready assets for in-game testing and QA.

![Bullet tool demo](Bullet_Tool_Demo_Public.gif)

[Watch the MP4 version](MayaPython_BulletGenerator.mp4)

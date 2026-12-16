---
sidebar_position: 38
title: vScriptValPointParticles
description: "Simulate a small particle system and output the current particle positions, with emission shapes and force controls."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValPointParticles

Simulate a small particle system and output the current particle positions, with emission shapes and force controls.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValPointParticles.png" alt="vScriptValPointParticles node" />
</div>

vScriptValPointParticles has no input and outputs an array of XYZ points, one for each particle at the current time. Emission Type picks the start layout, and the movement, force and flocking controls drive the particles as the frames advance.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Restart System | Float | `—` | Button that restarts the particle system. |
| Time | Float | `0` | Multiplier on the frame time that gives the simulation time. 0 stops time, default 0. |
| Start Time | Float | `0` | Simulation time at or before which the system is rebuilt. Minimum 0, default 0. |
| Particles Count | Integer | `24` | Number of particles. Minimum 0, default 24. |
| Global Scale | Float | `1` | Multiplier applied to the output positions. Default 1. |

<details>
<summary>+39 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Emission Type | Dropdown | `Fibonacci Sphere` | Layout of the start positions, Random, Noise Field, Fibonacci Sphere, Fibonacci Spiral or Fibonacci Disc. Default Fibonacci Sphere. |
| Size X | Float | `1` | Size of the emission box in X, and scale of the Fibonacci layouts in X. Default 1. |
| Size Y | Float | `1` | Size of the emission box in Y, and scale of the Fibonacci layouts in Y. Default 1. |
| Size Z | Float | `1` | Size of the emission box in Z, and scale of the Fibonacci layouts in Z. Default 1. |
| Center X | Integer | `0` | When on, the emission box is centered on X, from -Size/2 to Size/2. When off it runs from 0 to Size. Default off. |
| Center Y | Integer | `0` | When on, the emission box is centered on Y, from -Size/2 to Size/2. When off it runs from 0 to Size. Default off. |
| Center Z | Integer | `0` | When on, the emission box is centered on Z, from -Size/2 to Size/2. When off it runs from 0 to Size. Default off. |
| Noise Scale | Float | `0.1` | Scale of the noise field used by Noise Field emission. Default 0.1. |
| Noise Strength | Float | `0.5` | Size of the noise shift applied to Noise Field positions. Default 0.5. |
| Noise Seed | Integer | `42` | Seed of the noise for Noise Field emission and turbulence. Default 42. |
| Fibonacci Radius | Float | `0.3` | Radius of the Fibonacci layouts. Default 0.3. |
| Fibonacci Height | Float | `2` | Height of the Fibonacci Spiral. Default 2. |
| Movement X | Float | `0.1` | Largest random start speed in X, in both directions. Default 0.1. |
| Movement Y | Float | `0.1` | Largest random start speed in Y, in both directions. Default 0.1. |
| Movement Z | Float | `0.1` | Largest random start speed in Z, in both directions. Default 0.1. |
| Enable Gravity | Integer | `1` | Hidden control. Turns gravity on or off. Default on. |
| Gravity Strength | Float | `0` | Force added along Y. Positive values push up. Default 0. |
| Enable Wind | Integer | `1` | Hidden control. Turns wind on or off. Default on. |
| Wind X | Float | `0` | Wind force along X. Default 0. |
| Wind Y | Float | `0` | Wind force along Y. Default 0. |
| Wind Z | Float | `0` | Wind force along Z. Default 0. |
| Enable Turbulence | Integer | `1` | Hidden control. Turns turbulence on or off. Default on. |
| Turbulence Strength | Float | `0.2` | Strength of the noise force. Default 0.2. |
| Enable Attractor | Integer | `1` | Hidden control. Turns the attractor on or off. Default on. |
| Attractor X | Float | `0` | X position of the attractor. Default 0. |
| Attractor Y | Float | `0` | Y position of the attractor. Default 0. |
| Attractor Z | Float | `0` | Z position of the attractor. Default 0. |
| Attractor Strength | Float | `0.0` | Strength of the pull. Negative values push away. Default 0. |
| Attractor Falloff | Float | `1` | Exponent of the distance in the attractor force. Default 1. |
| Enable Flocking | Integer | `1` | Hidden control. Turns flocking on or off. Default on. |
| Separation Radius | Float | `0.5` | Distance within which neighbors push a particle away. Default 0.5. |
| Separation Strength | Float | `0.3` | Strength of the push away from neighbors. Default 0.3. |
| Alignment Radius | Float | `1` | Distance within which a particle matches the velocity of neighbors. Default 1. |
| Alignment Strength | Float | `0.1` | Strength of the velocity matching. Default 0.1. |
| Cohesion Radius | Float | `1` | Distance within which a particle moves toward the center of its neighbors. Default 1. |
| Cohesion Strength | Float | `0.1` | Strength of the pull toward the center of the neighbors. Default 0.1. |
| Lifetime | Float | `2` | Longest lifetime of a particle, in simulation time. Minimum 0, default 2. |
| Lifetime Minimum | Float | `1` | Shortest lifetime of a particle. It is limited to Lifetime. Minimum 0, default 1. |
| Flocking Optimization | Integer | `1` | When on, flocking forces are calculated for a third of the particles per frame. When off, for every particle. Default on. |

</details>

<details>
<summary>Read the full description</summary>

Time multiplies the frame time to give the simulation time. Its default is 0, so the particles stay at their emission positions. Set it above 0 to run the simulation. The system is rebuilt when the time is at or before Start Time, when Particles Count changes and when Restart System is pressed. The state lives in the node, so frames must be rendered in order.

Emission Type sets the start positions: a random point in a box of Size X, Y and Z, a noise filtered version of it, or one of three Fibonacci layouts. With Center X, Y or Z on, the box is centered on the origin on that axis, otherwise it runs from 0 to Size.

Each step adds gravity, wind, turbulence, an attractor and flocking forces, each only when its hidden Enable box is on (default on). Flocking Optimization updates a third of the particles per frame. Particles live between Lifetime Minimum and Lifetime, then are emitted again.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-particles" label="Draw the particles" default>

```
vScriptValPointParticles.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-particles-before-drawing" label="Offset the particles before drawing">

```
vScriptValPointParticles.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValNoise">vScriptValNoise</a>
  <a className="node-chip" href="./vScriptValPointsOnSphere">vScriptValPointsOnSphere</a>
  <a className="node-chip" href="./vScriptValAttractorPoints">vScriptValAttractorPoints</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}

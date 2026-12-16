---
sidebar_position: 9
title: vScriptValReducePoints
description: "Thins a point list by grid cell, at random, or by curvature."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValReducePoints

Thins a point list by grid cell, at random, or by curvature.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValReducePoints.png" alt="vScriptValReducePoints node" />
</div>

Reduces the number of points with one of three methods: Grid-Based (default), Random Sampling or Curvature-Based.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Decimation Method | Dropdown | `Grid-Based` | Grid-Based (default), Random Sampling or Curvature-Based (SLOW). |
| Grid Size | Float | `0.01` | Cell size for Grid-Based and the first step of Curvature-Based. Minimum 0.001, default 0.01. |
| Target Count | Float | `3.0` | Points kept by Random Sampling and Curvature-Based. Default 3. |
| Seed | Integer | `0` | Seed of Random Sampling. Default 0. |
| Neighborhood Size | Float | `0.2` | Radius used to measure curvature. Default 0.2. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Show Input | Integer | `0.0` | Shows or hides the connection points of the controls. Default off. |
| Input | ScriptVal | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

Grid-Based keeps the first point in every grid cell of Grid Size (default 0.01). Random Sampling keeps Target Count points chosen at random, controlled by Seed. Curvature-Based first reduces on the grid and then keeps the Target Count points with the highest curvature, measured within Neighborhood Size (default 0.2).

Target Count defaults to 3 and is a whole count of points to keep. Seed (default 0) makes the random choice repeatable.

Curvature-Based is slow on large lists. Points are kept as they are and not moved. Show Input makes the numeric controls connectable. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="thin-a-mesh-before-use" label="Thin a mesh before use" default>

```
vScriptValFromOBJ.Points -> vScriptValReducePoints.ArrayA
vScriptValReducePoints.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
<TabItem value="random-sample" label="Random sample">

```
vScriptValPointsOnGrid.Output -> vScriptValReducePoints.ArrayA
vScriptValReducePoints.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValMergeTrim">vScriptValMergeTrim</a>
  <a className="node-chip" href="./vScriptValSlicer">vScriptValSlicer</a>
  <a className="node-chip" href="../Create/vScriptValFromOBJ">vScriptValFromOBJ</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}

---
sidebar_position: 5
title: vFileSystemExtendedAttributes
description: "Removes the macOS quarantine flag from a file or folder."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vFileSystemExtendedAttributes

Removes the macOS quarantine flag from a file or folder.

<div className="node-badge-row">
  <span className="node-badge">Core / FileSystem</span>
  <span className="node-badge">FileSystem</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/filesystem/vFileSystemExtendedAttributes.png" alt="vFileSystemExtendedAttributes node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| File | Text | `—` | Path to the file or folder. On macOS the node runs `xattr -dr com.apple.quarantine` on it, recursively. On other systems it does nothing. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vFileSystemChmod">vFileSystemChmod</a>
  <a className="node-chip" href="./vFileSystemColorTags">vFileSystemColorTags</a>
  <a className="node-chip" href="./vFileSystemCreateDir">vFileSystemCreateDir</a>
  <a className="node-chip" href="./vFileSystemDirExists">vFileSystemDirExists</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}

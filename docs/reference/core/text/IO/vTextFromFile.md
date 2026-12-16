---
sidebar_position: 3
title: vTextFromFile
description: "Reads a Text string from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextFromFile

Reads a Text string from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextFromFile.png" alt="vTextFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to the plain-text file to read (e.g. CSV, TSV, IFL). |
| Remove Non-Printable Characters | Integer | `0.0` | When on, removes control characters other than tab, line feed and carriage return, and every byte from 127 up. Accented and other non-ASCII characters are removed too. |
| Show Input | Integer | `0.0` | Shows or hides the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node is used to access a block of text from a plain-text format style of document stored on disk.

This is useful for accessing CSV (Comma Separated Value), TSV (Tab Separated Value), IFL (Image File Lists), or other external data resources. The "Input" text field is used to specify the disk-based filename of the plain-text document to be read. The "Remove Non-Printable Characters" checkbox is used to remove ASCII invisible control characters from the text stream. This allows the node to be used to extract ASCII strings from binary files. The output from this node is a text data type.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextFromClipboard">vTextFromClipboard</a>
  <a className="node-chip" href="./vTextFromComp">vTextFromComp</a>
  <a className="node-chip" href="./vTextFromNet">vTextFromNet</a>
  <a className="node-chip" href="./vTextFromZip">vTextFromZip</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}

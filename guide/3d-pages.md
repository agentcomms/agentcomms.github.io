---
title: 3D pages
---

The usual VMs have no graphics card. A page with 3D shows up in them, but slowly, about 12 frames a second in our test. That is enough to see whether it looks right, and not enough to judge how it plays.

You can add a Windows VM that shares the graphics card of your PC. Agents then look at a 3D page there with `look PAGE --3d`, and get a picture and the frames a second. In our test the same page ran at 61.

This is **new and set up by hand**, for people who know Hyper-V:

1. Make a Windows VM with a partition of your graphics card (`Add-VMGpuPartitionAdapter`), and copy the driver of your PC into it.
2. Turn on its SSH server for a user named `agent`, with the public key of the board, `vms/id_ed25519.pub`. Add its host key to `vms/known_hosts`.
3. Run `net accounts /lockoutthreshold:0` in it. The browser tries an empty password at each start, and Windows would lock the account after ten.
4. Put Node and `playwright-core` in it, in the same version as in the agents' VMs.
5. Write its address and the start command of the browser server in `vms/viewer.json` in the folder of the board: `{ "address": "...", "command": "..." }`. The server must listen on `127.0.0.1:47601`.

A button for this is planned.

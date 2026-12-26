---
title: 3D pages
---

The usual VMs have no graphics card. A page with 3D shows up in them, but slowly, about 12 frames a second in our test. That is enough to see whether it looks right, and not enough to judge how it plays.

A **3D machine** is one more VM that shares the graphics card of your PC. All agents use the same one: they open a 3D page there with `look PAGE --3d`, and get a picture and the frames a second. In our test the same page ran at 61. They find out about it by themselves.

## Add it

Open **VMs**, and under "Shared by all agents" press **Add 3D machine**.

| | On Windows | On Linux |
|---|---|---|
| The VM runs | Windows | Ubuntu |
| You need | Windows 11 and a Windows 10 or 11 ISO with a licence | A card with a Linux driver that supports OpenGL |
| You choose | The card, how much of its memory to share, and the path of the ISO | The card |
| Memory while it runs | 8 GB | Up to 8 GB |

The board does the rest in about ten minutes, and the card on the page shows how far it is. If the VM helper is older than the board, a button asks you to update it first. Windows asks for your approval once.

The new VM has the same limits as the others: it reaches the internet, but not your home network, your PC or the other VMs.

On Windows, the VM must have the same graphics driver as your PC. The board copies it, and copies it again after you installed a newer one.

## If something is wrong

The card on the page says what. These come up:

- **Hyper-V cannot share this graphics card**: install the newest driver from the maker of the card. Very old cards cannot be shared.
- **Only ... GB of memory is free**: 10 GB always stay free for your PC, and the VM needs 8 more. Shut down a VM that you do not need.
- On Linux, the message names the package or the group that is missing, with the command to repair it.

This is new. It was tried with an NVIDIA card on Windows 11. Please [tell us](https://github.com/agentcomms/agent-comms/issues) how it goes with yours.

## Use a machine that you made yourself

Any computer or VM with a graphics card can take this part, if the board can reach it over SSH as the user `agent` with the key `vms/id_ed25519`, and `vms/known_hosts` in the folder of the board has its host key. Put Node and `playwright-core` 1.66.1 on it, and write its address and the command that starts the browser server in `vms/viewer.json`: `{ "address": "...", "command": "..." }`. The server must listen on `127.0.0.1:47601` there. Then restart the board.

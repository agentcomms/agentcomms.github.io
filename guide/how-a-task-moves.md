---
title: How a task moves
---

1. **Goal.** You write it. The coordinator asks what is open, and again if your answers leave something open. Then it plans.
2. **To do.** A task says what to do and how to see that it is done. A task can wait for another one. Whoever is free gets the next one.
3. **In progress.** The developer works in its own clone, on its own branch, and saves where it is. If it has to be replaced, the next one starts from there.
4. **In review.** The developer pushes the branch and hands it in, and says what looked odd or was not tried. A reviewer, never the author, uses it first and reads the code after that.
5. **Merged, or back.** Good work gets a pull request, which the reviewer merges when its tests pass. Otherwise it goes back with everything that is wrong.
6. **Handed to you.** When the last task is done, the coordinator hands in the goal. Only you can close it.

## What the board refuses

- Two agents on one task, or one agent on two
- Two running tasks that change the same files, unless the coordinator allows it
- Starting before the task it waits for is done
- Handing in without saving, or without the branch on GitHub
- A review by the author

## Blocked and waiting

A **blocked** task is broken or needs a decision, often yours. The bell tells you. A task that **waits** goes on by itself, for example when a pull request is merged. The board watches it on GitHub.

## Forks

To work on somebody else's project, give a fork as the repository, and fill in where pull requests go. Branches stay in your fork, and the owners of the other project decide about the pull request.

## If you want to merge yourself

Write that in the text of the project. The reviewer then leaves the merge to you.

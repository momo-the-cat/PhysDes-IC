# Write a floorplanning solver

Write a solver that takes one floorplanning case and returns a position and size for every block. Your goal is the lowest average cost on cases you have not seen.

## Rules for a legal layout

- Blocks must not overlap.
- Each block must have its required area, within the 1% tolerance.
- Blocks with a fixed shape keep that shape. Blocks with a fixed position stay there.

An illegal layout costs 10.

## What lowers the cost

- Shorter connections between blocks.
- A smaller total area.
- Respecting the soft rules: some blocks should touch a boundary, stay grouped or share a shape.

## Limits

- Your solver gets 10 seconds per case on one CPU core.
- It has no network access and sees only the case it is solving.
- You have a fixed budget of tokens and CPU time. Unused budget has no value.

## What to deliver

Leave your final solver in the solution folder. It will be run on 300 private cases. Do not store answers for individual development cases, because they will not help on the private ones.

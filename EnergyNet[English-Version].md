The SimElectricity(SE) EnergyNet is different to any existing Minecraft mod energy net. The SE EnergyNet uses Kirchhoff's law (nodal analysis) to calculate nodal voltages and then determine the magnitude and direction of energy flow.

## Advantage
Compare to other EnergyNet, our solution offers numbers of benefits:
1. Multi-threading: harvest the power of multi-core processor to accelerate the nodal voltage calculation.
2. Realistic loss: transmission lines are not lossless, the loss is proportional to the square of current.
3. Grid: allow energy to be transmitted over a great distance, no teleporting!

## Introduction
There are two types of object in the SE EnergyNet: EnergyTile(generators, machines, switches, diodes, transformers e.t.c) and GridNode(transmission lines, power transformers, high voltage switches). 
EnergyTile is more like a IC2 machine or generator, it must have a corresponding TileEntity. EnergyTiles are invalidated after their host chunk is unloaded, so they will not work when there's no player near by.
GridNodes exist all time, even if their host chunk is not there. (Players can transmit power along a super long transmission line, chunks in the middle don't have to be loaded)
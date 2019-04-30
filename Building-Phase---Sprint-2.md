# Payload Handling Sub-System

## Fabrication Plan

We are required to design a model which has the required space to store the payload with maximum stability.
We created a payload platform with foam sheet of thickness 5mm  with walls raised on all sides to hold the payload with lesser movements.

## Interaction aspect details

### Interaction of subsystem 2 with other subsystems
-|Sub System 1|Sub System 3|Sub System 4|
-|-|-|-
Energy  Interaction|1|0|0
Data Interaction|1|0|1
Material Interaction|0|0|0
Spatial Interaction|1|0|0

**Explanation:**

There is energy interaction between subsystem 1 & 2, subsystem 1 provides power for payload movements.

There is data interaction between subsystem 1 & 2, subsystem 2 uses movement control of subsystem 1 to pick and drop payload.

There is data interaction between subsystem 2 & 4, subsystem 2 uses controls input of subsystem 1 to pick and drop payload.

There is spatial interaction between subsystem 1 & 2,subsystem 1 controls the rope motion which is connected to the payload.
 
## Program
   **No program is required for this subsystem.**  

## Picture of subsystem

![payload](https://user-images.githubusercontent.com/47087402/56941748-339e6200-6b34-11e9-9c4a-e40337d5290e.jpeg)

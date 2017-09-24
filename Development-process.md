# Cuttlefish Simulator Development Process

The development process is a light weight version of OMG Unified process. 

There are 4 phases to the development process:
* Inception, describe the project and set bounds
* Elaboration, describe the architecture and the main technical risks. Evaluate and mitigate the risk 
* Construction, write the code
* Transition, deliver to customer

Each phase will consist of several small iterations and a goal that describes when it is done. 

## Inception of the Cuttlefish Simulator version 1.0
The project will be to construct an aquarium with a few rocks, coral, and plants. The aquarium will stand on a table and there will be a skybox (surrounding environment normally at infinity). There will be one fish that swims a predefined route around the aquarium, collides with a rock or coral, backs up and swims around the artifact returning to the start position. The cuttlefish will swim this route forever. 

The cuttlefish will be an accurate model of the physical cuttlefish, i.e. it will have 8 arms, 2 tentacles, a head, 2 eyes,a siphon, fins, mantle, and a tail. The arms and tentacles can move and the eye can blink, the siphon can squirt ink, and the fins move. Movement does not need to be realistic, just programmable. 

## Elaboration of Cuttlefish Simulator
The highest technical risk is creating a model. The model needs to reflect the physical aspects of a cuttlefish, a skeleton and mussel with skin.
Second highest risk is making the model move.

## Construction of Cuttlefish Simulator
Construction will be with Unity3D and MS Visual Studio C#. Modeling software is TBD.

## Transition of Cuttlefish Simulator 
Delivery of software will be on Windows 10, Virtual Reality goggles (TBD) and Android phone/tablet.

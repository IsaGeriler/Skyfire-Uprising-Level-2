# Skyfire Uprising

**Level 2 graphics and technical art** · Unreal Engine 5.4 · HLSL · Niagara · Blueprints

Skyfire Uprising is a first-person shooter we built as a group of 42 students at the University of Warwick. I led the team of six responsible for Level 2, set at the docks. I coordinated tasks and milestone reviews and built the water, weather, lighting and player effects shown here.

## How the dock changes in the rain

| Dry surface | Wetness enabled |
| --- | --- |
| ![The dry dock surface viewed from beside the warehouse](images/dry.png) | ![The same view with reflections from the lights on the wet ground](images/wet.png) |

I wanted the ground to change as the rain started and stopped. I built a reusable material function that darkens the base colour and reduces roughness. A switch on each material let us enable wetness on the dock and leave indoor surfaces dry.

A weather Blueprint starts and stops the Niagara rain, fades the sound in and out and controls the transition between wet and dry surfaces.

**Why I switched from ripples to splashes.** My first shader drew expanding rings in the mesh’s UV space. When I scaled the plane up to cover the dock, the rings grew with it. I switched to CPU-simulated Niagara rain so I could spawn splashes where drops hit the level geometry.

[Original ripple prototype](images/ripple-prototype.png) · [Niagara rain](images/rain.png) · [Puddle mask](images/puddle-mask.png) · [Wetness function](images/wetness-graph.png) · [Weather Blueprint, part 1](images/rain-start-stop.png) · [Part 2](images/rain-fades.png)

## Water at the dock

I combined four Gerstner waves in a custom HLSL node. The same wave equations drive the vertex offsets and surface normals, so the lighting follows the moving water. I subdivided the plane into a 256 by 256 grid to give the waves enough vertices to displace.

| Water material in isolation | HLSL node and material inputs |
| --- | --- |
| ![The displaced water surface in the Unreal material preview](images/water.png) | [![Four wave inputs connected to my custom HLSL node](images/waves-graph.png)](images/waves-graph.png) |

I based the wave equations on chapter 1 of *GPU Gems*, “Effective Water Simulation from Physical Models”.

## Player feedback

I used a Material Parameter Collection to let gameplay events control three HLSL post-process effects. For the shield, I concentrated the pulsing grid around the edges so the player could still see the centre of the screen.

| Player activates the shield | Protection after respawning |
| --- | --- |
| ![Blue shield grid around the edges of the view](images/shield.png) | ![Orange grid indicating protection after respawn](images/respawn.png) |
| **Taking damage** | **Player death** |
| ![Red damage flash that gets stronger with the size of the hit](images/damage.png) | ![EMP effect with displaced horizontal bands and separated colour channels](images/emp.png) |

The red flash gets stronger with the amount of damage taken. For the EMP effect on death, I offset horizontal bands of the image and sampled the red, green and blue channels at slightly different coordinates.

## Lighting the interiors

I used rectangular lights in the warehouse and spotlights in the terminal. I wrote a light function in HLSL that combines slow changes in brightness with brief, irregular blackouts. I applied it to interior lights and the player’s torch.

| Warehouse | Terminal |
| --- | --- |
| ![Warehouse lighting with overhead beams visible in the fog](images/warehouse.png) | ![Terminal corridor lit with overhead spotlights](images/terminal.png) |

*These development screenshots show our team’s level. The graphics and technical art described here are my own contributions.*

[Isa Geriler](https://github.com/IsaGeriler) · [Portfolio](https://isageriler.github.io/)

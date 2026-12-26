# Skyfire Uprising

**Level 2 team lead · Graphics and technical art**  
Unreal Engine 5.4 · HLSL · Niagara · Blueprints · University of Warwick, 2026

I led the team of six responsible for the docks in *Skyfire Uprising*, a first-person shooter built by 42 students. Level 2 connects the crash site to the gunboat. I coordinated tasks and milestone reviews, and built the water, weather, lighting and player effects shown here.

**The rain can stop while the dock stays wet.** I gave the rain and the ground separate timelines, then used a world-space mask to control where puddles form. Look at the reflections across the centre of the courtyard in these two captures.

| Wetness off | Wetness on |
| --- | --- |
| [![Dry, rough ground in the dock courtyard](images/dry.png)](images/dry.png) | [![The same view with brighter reflections in patches of wet ground](images/wet.png)](images/wet.png) |

[Weather](#weather) · [Wet surfaces](#wet-surfaces) · [Water](#water) · [Player effects](#player-effects) · [Lighting](#lighting) · [What I would change](#what-i-would-change)

## Weather

I attached the Niagara rain system to the player’s root component, 600 Unreal units above it. That lets the rain follow the player through the level. The weather Blueprint chooses a delay and a duration from configurable ranges, then schedules the next shower.

| Event | What happens |
| --- | --- |
| Rain starts | One timeline drives Niagara’s `Rain Amount`. A second drives `Wetness` in the `MPC_Weather` Material Parameter Collection. |
| Rain reaches the audio threshold | A `Do Once` node triggers the fade so each timeline update doesn’t restart the sound. The fade duration is 2.5 seconds divided by the transition speed. |
| Rain ends | The rain timeline reverses. The material timeline waits for `Material Wetness Duration` before reversing, so the surface dries later. |
| The ground dries | The Blueprint picks the delay and duration for the next shower. |

<details>
<summary>Inspect the four Blueprint graphs</summary>

**Attaching the emitter to the player**

[![Begin Play gets the controlled pawn and attaches the rain system to its root](images/rain-attachment.png)](images/rain-attachment.png)

**Scheduling a shower**

[![Random start delay and duration feed the timer for Begin Rain](images/rain-timer.png)](images/rain-timer.png)

**Controlling rain intensity and delaying the dry transition**

[![Two timelines control particle intensity and material wetness](images/rain-start-stop.png)](images/rain-start-stop.png)

**Fading the audio**

[![Separate gates for fading in and out, with duration driven by transition speed](images/rain-fades.png)](images/rain-fades.png)

</details>

### Why I switched from ripples to splashes

My first HLSL prototype drew expanding rings in the mesh’s UV coordinates. It looked convincing on a small test plane. When I scaled the plane up to cover the dock, the rings expanded with it.

I replaced the rings with CPU-simulated Niagara rain. Each drop could now trigger a splash where it hit the level’s collision geometry. The size of a splash no longer depended on the scale of the ground mesh. The trade-off was the CPU cost of collision tests.

| Early ripple shader | Niagara rain and splashes |
| --- | --- |
| ![Procedural rings on the original test plane](images/ripple-prototype.png) | ![Rain particles and impact splashes in the Niagara preview](images/rain.png) |

## Wet surfaces

The weather system knows **how wet** the level is. Each surface material decides **where the water shows up**. I wrote a reusable Material Function that reads the existing base colour and roughness, changes those two attributes and passes the rest through.

I sampled the puddle texture using world-space XY coordinates. This gives neighbouring meshes a common scale without depending on their UV layouts. The `Use Puddles` switch lets a material darken uniformly or pick up the puddle pattern.

[![Puddle mask graph with world-position sampling, bias, contrast and saturation](images/puddle-mask.png)](images/puddle-mask.png)

<details>
<summary>How the mask changes colour and roughness</summary>

I subtract the bias from the red channel of the mask, multiply by contrast and clamp the result to the range from 0 to 1. The mask blends between two sets of multipliers. The shared wetness value then blends the result with the original material.

| At full wetness, using the defaults shown below | Base colour multiplier | Roughness multiplier |
| --- | ---: | ---: |
| Wet ground outside a puddle | 0.75 | 0.40 |
| Centre of a puddle at full mask strength | 0.50 | 0.05 |

For example, a dry roughness of 0.8 becomes 0.32 on wet ground and 0.04 inside a puddle. That difference produces sharper reflections in patches while preserving the original variation across the surface.

[![Material Attributes graph blending base colour and roughness with the Wetness parameter](images/wetness-graph.png)](images/wetness-graph.png)

</details>

## Water

I wanted the water to bunch up at the crests. A simple vertical sine wave only moves the vertices up and down. Gerstner waves also move them sideways, which gave me a way to control the shape of the crests directly.

I subdivided a 2000 by 2000 unit plane into a 256 by 256 grid in Unreal. A custom HLSL node combines **four Gerstner waves** and outputs both the vertex displacement and the surface normal.

| Water in the material preview | Custom HLSL node and wave inputs |
| --- | --- |
| [![Displaced water surface on a subdivided plane](images/water.png)](images/water.png) | [![Four sets of wave parameters wired into the water material](images/waves-graph.png)](images/waves-graph.png) |

<details>
<summary>How I calculated displacement and normals</summary>

Each wave uses a four-component vector. The first two components specify direction, the third sets wavelength and the fourth sets amplitude. I normalise the direction before projecting the vertex’s world position onto it.

For each wave, I calculate the phase from that projection and elapsed time. The sine term gives the vertical offset. The cosine term moves vertices along the wave direction, with a shared steepness control. I reuse those terms to accumulate the normal and normalise it after the fourth wave.

This kept shape and lighting tied to the same inputs and let me work without a separate height texture for the normals.

I adapted the equations from Mark Finch’s [Effective Water Simulation from Physical Models](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models) in *GPU Gems*.

</details>

## Player effects

I exposed the controls for three HLSL post-process materials through `CustomMPC_PlayerFX`. Gameplay events update the parameters, so the same shield shader can communicate two different states.

| Shield activated by the player | Protection after respawning |
| --- | --- |
| ![A blue grid pulses at the edges of the player’s view](images/shield.png) | ![The same grid turns orange for respawn protection](images/respawn.png) |
| **Taking damage** | **EMP effect on death** |
| ![Red flash around the edge of the screen](images/damage.png) | ![Horizontal tears and separated colour channels across the scene](images/emp.png) |

- **Shield.** I gave each grid cell a different pulse phase by hashing its coordinates. The grid fades towards the centre to keep the player’s aim clear. Blue signals activation and orange signals respawn protection.
- **Damage.** I corrected the radial mask for the screen’s aspect ratio and scaled the flash by the damage taken. A harder hit produces a stronger flash.
- **Death.** I broke the view into 20 broad bands and 120 finer scan lines, updating their offsets at different rates. I sampled red and blue on opposite sides of green to separate the colours along each tear.

## Lighting

I used volumetric fog and colour grading to balance visibility across the open dock and the interiors. Rectangular lights spread light through the warehouse, while spotlights pick out sections of the terminal corridor.

| Warehouse | Terminal |
| --- | --- |
| ![Overhead lights illuminating the warehouse through volumetric fog](images/warehouse.png) | ![Pools of light along the terminal corridor](images/terminal.png) |

I wrote an HLSL Light Function for the interior lights and the player’s torch. Three slow oscillations vary the brightness. I divide each second into 15 intervals and hash the interval number to trigger brief dips and rarer blackouts. This breaks up the rhythm so the flicker is harder to anticipate.

I also set up a [Cull Distance Volume across the docks](images/fog-culling.png) to control how far meshes of different sizes remain visible.

## What I would change

**Indoor rain.** The ground materials can stay dry indoors, but a separate [camera droplet effect](images/camera-droplets.png) could still appear inside the warehouse. I would override that effect with higher-priority indoor post-process volumes and test the transition at the doors.

**Rain simulation cost.** I used GPU simulation for a [separate Niagara fire study](images/fire-study.png) with smoke, debris and heat distortion. For the rain, I would compare CPU and GPU simulation along the same camera route with the same particle count. I would measure frame time and check whether splashes still land on the right surfaces.

---

*These are development captures from our team’s game. The breakdown covers my own contributions to Level 2.*

[Isa Geriler](https://github.com/IsaGeriler) · [Portfolio](https://isageriler.github.io/)

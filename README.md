# Incus Fortunae

**A first-person voxel sandbox RPG about shaping a world and seeing how it responds.**

Incus Fortunae uses half-meter blocks for finer building. The aim is a world where a few systems interact in interesting ways. Trees can grow back, water flows, the weather changes visibility, and the same tools that make the base game are available to modders.

![Autumn woodland in Incus Fortunae](Screenshots/AutumnForest.png)

## How it plays

Explore procedurally generated terrain, gather materials, and build by breaking and placing blocks. Craft equipment and supplies, set up workbenches and chests, and plant trees where you want them to grow. The day and night cycle and changing weather affect how the same landscape feels.

Combat uses melee timing, guard, deflection, dodging, and bows. Play alone, host for friends, or use a dedicated server. A flat world and the in-game editor give builders a place to try ideas.

## Make a world of your own

The base game is itself a mod. JSON defines blocks, items, creatures, recipes, and biomes. Sandboxed Luau scripts add gameplay rules and reactions. Creators can supply models, textures, animations, sounds, and translations. The editor provides a live view for trying changes in a world.

## Under the hood

| Area | Technology |
| --- | --- |
| Engine and gameplay mechanics | Custom C++23 voxel engine and authoritative server |
| Graphics | Vulkan 1.3, Vulkan Memory Allocator, and Slang shaders compiled to SPIR-V |
| Client and editor | SDL3 and Dear ImGui |
| Mods and content | JSON definitions and sandboxed Luau |
| Build and tests | CMake and Catch2 |

## From the overworld

| Desert | Snowy forest |
| --- | --- |
| ![Terraced sand hills under a bright sky](Screenshots/Desert.png) | ![Snow-covered terrain with dark green conifers](Screenshots/SnowyForest.png) |

## Base texture pass

![Pixel-textured savanna terrain under acacia trees](Screenshots/TexturedSavanna.png)

Terraced grass and exposed red soil show the new 8 by 8 pixel block textures. The combat frame below shows the textured Bandit Archer in motion.

## Day and night

| Warm afternoon | Clear midnight |
| --- | --- |
| ![Warm yellow sunlight on the savanna](Screenshots/WarmDay.png) | ![Stars above the same savanna under a deep-blue sky](Screenshots/ClearNight.png) |

The same hillside under warm daylight and a clear, starry night.

## Combat and building

| Combat | Building in the world editor |
| --- | --- |
| ![An enemy archer draws a bow in a grassy field](Screenshots/Combat.png) | ![A newly built tower in the editor's live world view](Screenshots/EditorBuilding.png) |
| An enemy archer prepares a shot. | A tower built from blocks, with the editor's block palette and live view open. |

*Screenshots captured from the game and its renderer test scenes. Visuals and gameplay are still in development.*

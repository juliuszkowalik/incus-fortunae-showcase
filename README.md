# Incus Fortunae

**A first person voxel sandbox RPG about shaping a world and seeing how it responds.**

![An archer and a swordsman face a demon, a minotaur and Cerberus under a red sky](Screenshots/HellBattle.png)

Incus Fortunae is built on its own engine. Its blocks are half a metre wide, for finer building. The aim is a small set of systems that interact in interesting ways, in a world drawn from folklore, and tools good enough that players can make their own creatures, lands and rules.

The game is in development. Everything described here is in the current build unless it is listed under [Not in the game yet](#not-in-the-game-yet).

## Lands to explore

Each world is endless and grows from a seed. Meadows, autumn woods, deserts, savannas, snow and swamps follow the climate. Magic has regions of its own: dryad forests, fairy groves and burning lands under a red sky. Rivers and lakes flow as real, finite water, the sun and moon cross the sky, and the weather brings rain, mist, thunder and golden haze.

![Deer stand by a river in the dryad forest while a dryad looks on](Screenshots/DryadForest.png)

| Fairy grove | Snowy river |
| --- | --- |
| ![Unicorns by a lake under pink trees](Screenshots/FairyGrove.png) | ![A moose and wolves on the banks of a clear river in the snow](Screenshots/SnowyRiver.png) |

| Savanna | Desert |
| --- | --- |
| ![Elephants and giraffes near the water](Screenshots/SavannaHerd.png) | ![Oryx on terraced dunes in the morning](Screenshots/DesertDunes.png) |

![Storks fly over a river valley as the sun sets behind the trees](Screenshots/SunsetFlock.png)

## Fights that ask for timing

Chain light strikes or commit to a heavy one. Guard, deflect a blow at the right moment, dodge, and break your opponent's posture. Arrows fly in an arc, and drawing the bow costs stamina. Bandits keep camps in the wilds, and creatures such as the leshy, the rock troll, the gorgon and the minotaur each have moves of their own.

| Leshy | Rock troll |
| --- | --- |
| ![A swordsman guards against a leshy at sunset](Screenshots/LeshyDuel.png) | ![A rock troll raises its fists among bandits in their camp at night](Screenshots/CampRaid.png) |

## A place to live

Gather, craft and build block by block. Put up fences and gates, a workbench, chests and a cauldron, and furnish a house with beds, tables, shelves, and chairs and benches to sit on. Chopped trees grow again from saplings. Cows, pigs, goats and horses come in different coats. Feed a wild horse until it trusts you, then ride it.

![A rider passes a fenced pasture with cows, sheep, pigs and goats in front of a house](Screenshots/Homestead.png)

| A furnished house | Riding by an autumn river |
| --- | --- |
| ![Two people sit at a table by lamplight at dusk](Screenshots/FurnishedHouse.png) | ![A rider on a pale horse on a grassy bank under golden trees](Screenshots/AutumnRide.png) |

Play alone, host for friends, or run a dedicated server.

## Make it your own

The base game is itself a set of mods and uses only what any mod can use. JSON describes blocks, items, creatures, recipes and biomes. Sandboxed Luau scripts decide what they do. Models, textures, animations, sounds and translations are files too. The editor in the game has a live view of the world for building and trying changes, and a timeline for animations.

![The editor with an animation timeline on the left and a live view of a farm on the right](Screenshots/Editor.png)

## Under the hood

| Area | Technology |
| --- | --- |
| Engine and game mechanics | Custom C++23 voxel engine with an authoritative server |
| Graphics | Vulkan 1.3, Vulkan Memory Allocator, and Slang shaders compiled to SPIR-V |
| Client and editor | SDL3 and Dear ImGui |
| Mods and content | JSON definitions and sandboxed Luau |
| Build and tests | CMake and Catch2 |

## Not in the game yet

Villages, smelting and forging, growing crops and final bosses are planned or only ideas. Fishing has a first version. Models, textures and sounds are still changing.

*All pictures were rendered by the game's own engine with its current content. The scenes were staged for the camera: creatures and people were placed and posed, and the house, the farm and the arena of the first picture were built for it. None of them is retouched.*

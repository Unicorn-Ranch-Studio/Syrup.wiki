![SyrupMap_Full](https://user-images.githubusercontent.com/56327428/176984519-578cb8af-9c16-402c-980c-cc75b8a12a1e.png)

## Terrain Features

### Safe Zone
This is the player's starting area. This area will start with no trash inside and be completely covered by protection areas created by [shrubs](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/Plants/). Riley, the starting [NPC](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/NPCs/) will also be in this area. This area is not immune to trash spreading and the game will be lost if this area is completely contaminated. 

### NPC Locations
These are all of the locations where [NPCs](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/NPCs/) can be found [NPCs](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/NPCs/) will not wander from these locations.

### Water
These are areas where aquatic trash may spawn and no plants can be planted. The [player](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/Player-Character) can swim across these areas although at a slower pace than walking, and, in rivers, currents may push the player.

### Impassable Terrain
These are areas where the player cannot walk, plants can not be planted, and trash can not spawn. These areas may be anything from canyons to mountains, to collapsed skyscrapers.

| | |
|-|-|
| [Safe Zone](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/The-World#safe-zone)      | [NPC Locations](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/The-World#npc-locations) |
| ![SyrupMap_SafeZone](https://user-images.githubusercontent.com/56327428/176984530-ab7cc4c7-37d4-4346-b683-67d4074674f5.png)                            | ![SyrupMap_NPCLocations](https://user-images.githubusercontent.com/56327428/176984741-bc57bf6d-1112-4788-afc8-163f41bc9775.png) |
| [Water](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/The-World#water) | [Impassable Terrain](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/The-World#impassable-terrain) |
| ![SyrupMap_Water](https://user-images.githubusercontent.com/56327428/177021825-5811676b-d713-4e86-b3d2-80d1ecdafeed.png)                               | ![SyrupMap_ImpassableTerrain](https://user-images.githubusercontent.com/56327428/176984745-aed83db7-b0be-4949-bccb-e17aceeb125c.png) |

### Trash Zones
These are the areas where different kinds of trash will be at the start of the game. Trash will not be limited to these zones and may spread out of them over the course of the game.

| | | |
|--------|--------|--------------|
| Litter | Rubble | Rotting Pile |
| ![SyrupMap_LitterZone](https://user-images.githubusercontent.com/56327428/176984552-c1705bb9-6c2b-499a-a0ec-664439cb6e00.png)                          | ![SyrupMap_RubbleZone](https://user-images.githubusercontent.com/56327428/176984568-bb904c98-2f98-4c86-b1ce-aa8125e92ff4.png)                          | ![SyrupMap_RottingPileZone](https://user-images.githubusercontent.com/56327428/176984576-a703dca9-326c-46c8-b318-2f60dd2b47b5.png) |
| Pesticides | Sewage | Rusting Machinery |
| ![SyrupMap_PesticidesZone](https://user-images.githubusercontent.com/56327428/176984591-21aaa426-f1de-4176-9119-4f6e4b429589.png)                      | ![SyrupMap_SewageZone](https://user-images.githubusercontent.com/56327428/176984609-2836a9d6-6894-4f03-aa26-5ded50eef5f7.png)                          | ![SyrupMap_RustingMachineryZone](https://user-images.githubusercontent.com/56327428/176984617-9bb0eeab-1a4c-49ac-9a02-7939ffd311f0.png) |
| Biohazard | Radioactive Waste | Toxic Chemicals |
| ![SyrupMap_BiohazardZone](https://user-images.githubusercontent.com/56327428/176984634-16c4ca90-f0cc-4688-816a-460a845ce3a5.png)                       | ![SyrupMap_RadioactiveWasteZone](https://user-images.githubusercontent.com/56327428/176984643-419d9ce6-5119-45bf-b8b8-258e6950c22b.png)                | ![SyrupMap_ToxicChemicalsZone](https://user-images.githubusercontent.com/56327428/176984649-886c8902-cc25-40d3-ae7c-7394fb989f2a.png) |

## Fog of War
There will be a fog of war preventing the player from seeing anything or walking outside of a `30`*m radius of a fully grown [plant](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/Plants). Any [trash](https://github.com/Unicorn-Ranch-Studio/Planting-Syrup/wiki/Trash) outside of the fog of war will not spread or activate its effect unless it has recently been outside of the fog of war. 

## The Player's Map
The player will have a map that they may open at any time. This map will show the general layout of the terrain, the locations of themselves, NPCs, any plants that will take damage during the night and the fog of war. The map will fill itself out as the fog of war is cleared, but information will not be removed from the map when the fog of war expands.
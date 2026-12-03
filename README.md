# Minecraft

Minecraft is a first-person voxel sandbox prototype built with Unreal Engine 5.7 using C++ and Blueprints. Generate and preview a heightmap from the main menu, then explore a finite world made of snow, grass, and rock blocks. Mine blocks to collect them and place them back into the world using the inventory.

![First-person view of a generated voxel hillside with snow, grass, and rock, with inventory counts and tool slots visible](Showcase/Screenshot.png)

## Getting started

On Windows, use Unreal Engine 5.7 and the Visual Studio C++ toolchain. The repository includes a [.vsconfig](.vsconfig) with the Visual Studio components for the project.

1. Open [Minecraft.uproject](Minecraft.uproject) in Unreal Editor and build the C++ module if prompted.
2. Open `LVL_MainMenu` in `Content/Maps` if it is not already open, then start Play In Editor.
3. Choose a sample size and roughness, select **Generate**, then select **Play** to enter the generated world.

To build the `MinecraftEditor` target from PowerShell, run this from the repository root with `$UnrealEngineRoot` set to your Unreal Engine 5.7 installation directory.

```powershell
& "$UnrealEngineRoot\Engine\Build\BatchFiles\Build.bat" MinecraftEditor Win64 Development "$PWD\Minecraft.uproject"
```

Use **Generate Visual Studio project files** on `Minecraft.uproject` to regenerate the IDE solution.

## Controls

| Input | Action |
| --- | --- |
| W, A, S, D | Move |
| Mouse | Look and aim |
| Space | Jump |
| 1 | Select the mining tool |
| 2 | Select the block placement tool |
| Left mouse button | Use the selected tool |
| Mouse wheel | Cycle through block types |

## Architecture

Unreal Build Tool defines two targets, `Minecraft` for the game and `MinecraftEditor` for the editor. Both use the `Minecraft` runtime module. C++ implements terrain generation, voxel storage and rendering, editing, and inventory. Blueprints configure the world and player actors, bind Enhanced Input actions, and implement the menu and HUD.

| System | Responsibility |
| --- | --- |
| Heightmap generation | `UWorldGeneratorSubsystem` runs the diamond-square algorithm on a background thread, keeps the normalized heightmap in the game instance across the level transition, and exposes a grayscale preview texture to the menu. |
| Voxel world | `AVoxelWorld` reads the heightmap in `LVL_GameWorld`, builds a grid of `AVoxelChunk` actors, and signals when the terrain is ready. `AVoxelGameMode` then spawns the player above the surface near the center. |
| Chunk data and rendering | Each chunk stores voxel types in a flat array indexed by 3D coordinates. Terrain height comes from the average of four adjacent heightmap samples. Altitude and depth determine block types. The chunk renders exposed blocks using instanced static meshes grouped by material. |
| Editing and inventory | `UVoxelToolComponent` dispatches the active tool using the player's aim trace. The tools edit the world through `IVoxelEditingInterface` on `AVoxelGameMode`. Successful mining adds a block to `UVoxelInventorySubsystem`, and successful placement spends one block of the selected type. |
| Local world and HUD updates | On each edit, `AVoxelWorld` refreshes the edited block and its six face neighbors, including across chunk boundaries. Blueprint HUD widgets listen to tool and inventory events to update the selected tool, selected block type, and counts. |

### Terrain screenshots

![Aerial editor view of a generated voxel world with snow-capped ridges](Showcase/Editor.png)

![Wide aerial editor view of a generated voxel world with grassy slopes and exposed rock](Showcase/Editor2.png)

## Repository layout

| Path | Contents |
| --- | --- |
| [Source/Minecraft/](Source/Minecraft/) | Runtime module with headers in `Public/` and implementations in `Private/`, grouped by feature |
| [Content/Maps/](Content/Maps/) | Main menu and gameplay levels |
| [Content/Core/](Content/Core/) | Blueprint game modes, controllers, player character, world, and chunks |
| [Content/Input/](Content/Input/) | Enhanced Input actions and mapping contexts |
| [Content/UI/](Content/UI/) | Main menu and gameplay HUD widgets |
| [Content/Materials/](Content/Materials/) | Voxel materials and material instances |
| [Config/](Config/) | Project defaults, including the startup map in `DefaultEngine.ini` and voxel mesh and materials in `DefaultGame.ini` |

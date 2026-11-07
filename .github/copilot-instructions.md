# GitHub Copilot Instructions for RimWorld Modding

## Mod Overview and Purpose
The "Ivory and Jade Carving (Continued)" mod is an update to Sunlace's original mod. It adds new carvings for horn/antler/tusk animals and placeable skulls and chandeliers, enhancing the aesthetic and functionality of the game. The mod integrates with various other RimWorld mods, expanding the carving options for colonists.

## Key Features and Systems
- **Carvings for Horn/Antler/Tusk Animals**: Players can now engrave and carve tusks, horns, and antlers into various art pieces.
- **Placeable Skulls and Chandeliers**: Decorative items that add beauty and functionality to the colonists' rooms.
- **Ivory Figures**: Three ivory figures that can be carved from elephant tusks, providing an alternative to engraved tusks.
- **Jade Carving**: Jade urns and jade bands, offering valuable items and special bonuses.
- **Compatibility with Multiple Mods**: Works with various RimWorld mods, expanding the range of animals available for carving.

## Coding Patterns and Conventions
- **Mod Structure**: The mod is structured with a clear separation between C# files and XML files.
- **C# Files**: Contain custom components and properties, such as `CompCustomLights` and `CompProperties_CustomLights`.
- **XML Files**: Define various game objects, recipes, and patches, including `RecipeDef`, `ThingDef`, and `unfinishedThingDef`.
- **Harmony Patches**: Used to modify existing game behavior without altering the original codebase.

## XML Integration
XML files are crucial for defining new game objects and integrating them with the RimWorld game engine. Key XML files include:
- `Recipes_Carving.xml`: Defines new recipes for carving.
- `Items_IvoryJade.xml`: Defines new items related to ivory and jade carving.
- Various patch files (e.g., `ACPteam_ACPVanillaStyle.xml`, `Erin_Mountain.xml`) that modify existing game objects to include new carvings.

## Harmony Patching
Harmony patching is used to modify existing game behavior without altering the original codebase. Key patches include:
- Adding new recipes to existing mods.
- Modifying existing game objects to include new carvings.

## Suggestions for Copilot
- **C# Code Generation**: Use Copilot to generate new C# components and properties, such as custom lights or custom recipes.
- **XML Defs Generation**: Use Copilot to generate new XML definitions for recipes, items, and patches.
- **Harmony Patching**: Use Copilot to generate Harmony patches for modifying existing game behavior.
- **Mod Integration**: Use Copilot to generate code for integrating the mod with other RimWorld mods, ensuring compatibility and functionality.

## Example Usage
To get started with Copilot for this mod, you can use the following prompts:
- **Generate a new C# component**: "Generate a new C# component for custom lights."
- **Generate an XML definition**: "Generate an XML definition for a new jade carving recipe."
- **Generate a Harmony patch**: "Generate a Harmony patch to add a new carving to an existing mod."

By following these guidelines and using Copilot effectively, you can enhance the functionality and aesthetic of the "Ivory and Jade Carving (Continued)" mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.


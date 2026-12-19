# Install and test ElonCity Final Ultimate

Target: Minecraft Bedrock 1.19.50

## Get the package

The GitHub Actions workflow creates an installable `.mcpack` artifact for each relevant push to the feature branch.

1. Open the branch Actions page:
   https://github.com/MrSixson/ElonCity_Final/actions/workflows/package-resource-pack.yml
2. Open the newest successful run.
3. Download the `ElonCity_Final_Ultimate_mcpack` artifact.
4. Extract the downloaded artifact ZIP. Inside it is `ElonCity_Final_Ultimate.mcpack`.
5. Open the `.mcpack` file with Minecraft to import it.
6. In Settings → Global Resources, activate the pack, or activate it on a test world.
7. Test the main menu, pause menu, inventory, crafting table, chest, furnace, hotbar, and HUD.

## Important

- Use a backup/test world. Do not test a development pack on a valuable survival world first.
- This build is a visual Resource Pack. It does not add custom gameplay mechanics, new inventory logic, custom achievement tracking, or scripted settings.
- A successful JSON validation/package build does not prove that every UI override renders correctly in the game. Runtime testing on Bedrock 1.19.50 is still required.
- If the target client is a different Bedrock version, report the exact version before judging compatibility.

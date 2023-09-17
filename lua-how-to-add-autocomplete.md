# How to add autocomplete

1. Download [ZeroBrane Studio IDE](https://studio.zerobrane.com).
1. Copy the reference file from `\mtanksl.OpenTibia.GameData\data\openTibiaFunctionsReference.lua`
1. Paste the reference file into `\ZeroBraneStudio\api\lua\`
1. Launch the IDE.
1. Click `Menu > Edit > Preferences > Settings: User`.
1. Add a line with `table.insert(api, "openTibiaFunctionsReference")`.
1. Relaunch the IDE.
1. Type `command.` in any script and the autocomplete will appear.
1. Now go have some fun!
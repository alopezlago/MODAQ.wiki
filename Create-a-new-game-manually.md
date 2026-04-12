# Creating a New Game Manually

1. Click `New Game` in the menu bar at the top of the page.
   - The New Game dialog will appear with "Manual" selected by default.
2. For each team:
   - Enter a unique team name.
   - Add players by entering their names. Player names must be unique within the team.
   - Check the "Starter" box if the player should start the game; uncheck for substitutes.
   - To add more players, click the `+` button at the bottom of the team section.
   - To remove a player, click the `X` next to their entry.
   - You can move between players by pressing the up and down arrow keys.
3. Load a packet:
   - Click the `Load...` button to select a file.
   - Supported formats: Microsoft Word documents (.docx) or JSON files (.json).
     - Word documents are parsed using an online service. If parsing fails, an error message will indicate the issue.
     - JSON files should be generated from [Yet Another Packet Parser](https://github.com/alopezlago/YetAnotherPacketParser).
4. Click `Start` to begin the game. The dialog will remain open if there are issues (e.g., duplicate names or no packet loaded).
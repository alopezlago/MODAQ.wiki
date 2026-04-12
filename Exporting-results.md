# Exporting Results

Export options are available under `Export`.

## Export to Sheets

1. Go to `Export` > `Export to Sheets...`
2. In the dialog box, paste the URL of your scoresheet and select the correct round number.
   - Ensure the round number is accurate to avoid overwriting existing games.
3. Click `Export`.
   - Sign in to Google and approve the application if prompted.
4. Monitor progress in the dialog.

> [!NOTE]
> Supports TJ Sheets and UCSD Sheets.

## Export to JSON

1. Go to `Export` > `Export to JSON...`
2. Select the round number.
3. Choose an export type:
   - `Export QBJ`: Exports a QBJ file conforming to the QB Schema Match schema. QBJ files can be edited in a text editor.
     - This file can also be used as a backup but requires the packet file too to restore the game.
   - `Export game`: Exports a JSON file with packet, players, and events.
     - This should be exported if a backup of the game is needed and you won't have access to the packet later.
     - This file should not be published since it contains the questions in the packet.
   - `Export events`: Exports a JSON file with game events only.
# Changing the Game Format

When creating a new game, you can select from the predefined formats below. However, if your tournament's format doesn't match these exactly, you can customize the selected format to fit your needs. For example, you can adjust point values for powers and negs, or change the number of tossups in regulation.

## Game Formats

| Format           | Regulation Tossups     | Correct Base Points | Power Marker             | Power Points | Neg Value | Bouncebacks | Timeouts |
| ---------------- | ---------------------- | ------------------- | ------------------------ | ------------ | --------- | ----------- | -------- |
| ACF              | 20                     | 10                  | None                     | N/A          | -5        | No          | 1        |
| mACF with powers | 20                     | 10                  | `(*)`                    | 15           | -5        | No          | 1        |
| Freeform format  | User-Set (Default 999) | 10                  | User-Set (Default `(*)`) | 15           | -5        | No          | 999      |

**Notes:**

- Base points for correct answers are 10 when no power marker has been reached
- Power points apply only to correct answers buzzed in at or before the power marker
- Bonus point values are determined by the packet and can be customized
- Freeform format supports unlimited tossups and timeouts for flexibility (e.g. adding `(+)` as 20-point superpower marker)

## How to Customize the Format

1. Go to `Options` > `Change Format...`
2. Select a base format from the dropdown if needed.
3. Use the tabs to modify settings:
   - **Game Length**: Adjust the number of tossups in regulation and minimum questions in overtime.
   - **Scoring**: Set point values and markers for negs and powers (and superpowers if desired).
   - **Bonuses**: Configure bouncebacks, overtime bonuses, and/or paired tossup-bonuses.
4. Click `Save` to apply the changes.

The application will use the new format immediately. If you've changed scoring values, existing scores will update automatically.

> [!NOTE]
> Changes to the format affect the current game. For future games, you'll need to customize again or save a custom format if supported.
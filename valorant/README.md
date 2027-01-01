# NightLab · VALORANT lighting preview

**Product review prototype** · Windows · Cosmetic device lighting

NightLab is a desktop app for synchronizing RGB lights. This demo shows how a completed play could look on a keyboard. The animation uses NightLab’s renderer with synthetic events. It contains no footage, match history, usernames, game assets or live data. Open the animation to replay it.

[![Simulated NightLab lighting for a triple kill, a four-kill clutch and victory](lighting.gif)](lighting.gif)

## What players can do today

1. Open **Games**, select **VALORANT**, then **Game effects**.
2. Select **Triple kill**, **4K clutch** or **Victory** to preview the lighting. The label **Preview only** means NightLab cannot trigger that effect automatically from a VALORANT match.
3. Choose **Change look**, try an animation, then save the choice or go back. **Stop** ends the preview immediately. **Lighting off** on the game page disables automatic game lighting.

The optional arrival effect follows the game window. Screen colors and speaker levels are separate, optional ambience inputs. Neither identifies a play. No key press or clip creation is treated as proof of a VALORANT event.

<details>
<summary>See the Windows interface captured with simulated devices</summary>

![NightLab game effects with preview-only labels and optional ambience controls](game-effects.png)

</details>

## Proposed player flow for review

**Off by default → consent → approved result → lights → return to the chosen scene**

- The player chooses whether to enable result celebrations. The consent screen would explain which events are available, what information the source shares, and how to disconnect. Declining leaves manual previews available.
- If Riot requires account linking, the proposed flow uses Riot Sign On, with the required notice about player data becoming public before linking. The player could cancel before authorizing. No Riot sign-in or player data collection is active here.
- Only a permitted source confirming a completed event for the opted-in player could trigger the effect. A more significant result would take priority over an earlier celebration. Unconfirmed or stale events would be ignored. If Riot permits only completed-match data, the design would be limited to post-match results.
- The player could turn off the integration and disconnect. Any account linkage would be revoked and associated access removed. Unlinked players would remain outside the feature.

## Data and use

This page is a free, view-only demonstration on GitHub. It has no sign-in, form, tracker, game connection or download of the application. [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) covers hosting. The prototype sends no gameplay or account data to NightLab. Preview selections in the Windows app are saved locally. No Riot API credentials are distributed.

The proposed feature is cosmetic. It offers no overlays, tactical alerts, opponent information, rankings, automated inputs, memory reads or injected code. This preview does not claim approval or access to a live event service. Any player-data integration would require a separate review and the necessary permissions before launch.

NightLab isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

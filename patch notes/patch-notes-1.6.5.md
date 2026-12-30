Welcome to 1.6.5

A HUD for everyone. Every player can now have a HUD of their own, with their own look, size and spot on screen. This post covers everything new since 1.4.3, including 1.5.1, which was only released on GitHub.

### Fixed: the giant "+ Add Token" button (#110, #126)
If you loaded a save and a huge blue **+ Add Token** button covered your screen, with none of the buttons working, this one's for you.

- **The cause:** a token in your history with a special character in its **name** (like Aura 6") or its **image link** (Discord and Dropbox links often have an "&"). That one character stopped the whole UI from building.
- **The fix:** links were fixed in 1.4.4, and names are fixed now, on both the HUD and the object. Call your tokens whatever you like.
- **Still seeing it in an old save?** Tabletop Simulator keeps a copy of the mod inside each save, so an old save still runs the old version. Delete the Token Applier in that save, add a fresh one from the Workshop, then right-click it and choose **Find Tokens** to pick up the tokens already on your models. You'll need to set up your token history again.

**A big thank you to HotWaffles!** for reporting this, with a screenshot and the error message. You're the reason this update is out now. Waffles are owed. 🧇

### New: your own HUD (#58)
- Every seated player gets their own copy of the HUD. Spectators (Grey) don't get one.
- **Shared HUD: ON / OFF** is at the top of the HUD's Customise panel:
  - **ON (the default):** you share one HUD with everyone else who has it on, like before.
  - **OFF:** the HUD is yours alone. Your changes don't affect anyone else, and theirs don't affect you.
- **Yours to set:** selection colour, Opaque, background, token button layout, HUD scale and position.
- **Your settings follow you** by Steam account, so they're kept if you change seat or reload the save.
- **Token buttons only for you:** with your own HUD, they appear only for the model **you** selected. The Shared HUD and the object still show them for anyone's selection.
- **Still shared by the table:** the token history, the tokens and the current template.
- Customise tells you whose HUD you're changing, and a one-time chat message, which only you see, tells you about the option.

### New: HUD scale (#40)
- Resize the whole HUD from **50% to 200%** in the HUD's Customise panel. Click the **%** to go back to 100%.

### Customise
- **Selection colour** (#119): pick any colour with TTS's own colour picker. This replaces the 12 swatches and the hex box.
- **Reset all** (#120): puts your look back to how the mod ships. Click twice to confirm.
- The HUD's Customise panel now opens over the settings instead of stacking above them, so it fits at the top of the screen too.
- The object's Customise panel now only styles the object. HUD background is set on the HUD.

### Other improvements
- The **‹ / ›** history arrows light up when your selected token is on another page.
- Your HUD's position is now saved.
- Drag, Place and Set Template I/O no longer rebuild the whole HUD (#108).

### Other bug fixes
- Token buttons now work for players who sit down or change colour after Token Applier has loaded (#114).
- A white and a tinted version of the same token no longer replace each other in history (#78).
- Renaming a history token now works on the HUD as well as on the object.

### Known limits
- **Tabletop Simulator 2.0:** some of the HUD's newer buttons and backgrounds look wrong in 2.0 (#122).
- If your HUD gets too big to use, open its Customise panel and click the **%** to go back to 100%.
- With many players seated, a full HUD rebuild takes a little longer than before.

Tell us what you think of having your own HUD: does it help, get in the way, or need to work differently? Leave a comment on the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3691670393) or [open an issue](https://github.com/MrAltF4/Token-Applier/issues).

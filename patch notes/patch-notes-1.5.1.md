Welcome to 1.5.1

A make-the-HUD-yours release: resize the whole HUD, pick any selection colour with TTS's own colour picker, and a tidier Customise panel. It also includes the 1.4.4 and 1.4.5 fixes, which came out as smaller updates since 1.4.3.

### New: HUD scale (#40)
- Resize the whole HUD from **50% to 200%**, in 10% steps, from the Customise panel.
- Click the **%** to go back to 100%. Your size is saved with the object.
- It's also in the object's own Customise panel, so a HUD that has become too big or too small to use can always be fixed from the table.
- The HUD resizes just after your last click, so the – / + buttons don't slide away while you're clicking them.
- A scaled HUD stays on screen at every Place spot. Top spots keep their top edge in place.

### Customise panel
- **Selection colour** (#119): one button showing your current colour. Click it to open TTS's own colour picker and choose any colour. This replaces the 12 swatches and the hex box. Reset still brings back the default cyan.
- **The HUD Customise panel now opens over the settings column** instead of stacking above it. The HUD no longer grows upwards when you open it, so it fits at the top Place spots too.
- Clear sections: **Selection colour**, **Background** and **HUD scale**.
- **Reset all** (#120): puts the selection colour, background, token button layout (including your Custom arrangement) and HUD scale back to how the mod ships. Click twice to confirm, like Clear All History.
- The token button layout switch now has a **"Token button layout"** title (#117), so it's clear what it does without reading the tooltip.
- Opening Customise ends Delete History and Move History.

### Bug fixes
- **Tinted tokens in history** (#78): a white and a coloured version of the same token (same name) no longer replace each other in history. Each keeps its own slot. Setting the same token again still doesn't add a duplicate.
- **Players who sit down later** (#114, 1.4.5): the token buttons now work for players who sit down or change colour after Token Applier has loaded. Before, they could be stuck until the table was reloaded.
- The selection check carries on after an error instead of stopping until a reload (1.4.5).
- **"&" in image links** (1.4.4): the HUD and the object UI no longer fail to build when a token's image link contains "&" (for example Discord or Dropbox links). Template names with & < > " are safe too.
- The object's Customise button now sits level with the panels around it.

### Known limits
- The Place HUD spot isn't saved yet, so the HUD goes back to its default spot after a reload.
- The Token Applier object's own buttons still have the older look. We're waiting for TTS 2.0 to fully release before updating them.
- **TTS 2.0 public beta:** some of the HUD's newer button styles (rounded backgrounds, see-through buttons, token pictures next to names) look wrong in the 2.0 beta. Everything works; it's only visual. We'll fix this once 2.0 fully releases (#122).

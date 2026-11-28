# Ironhide | Pathfinder 1e Character Sheet

A personal project in active development: a browser-based character sheet for Pathfinder First Edition. This is a **Windows playtest**, not an installer. The sheet runs offline; links to external rules references need internet.

## Download and open on Windows 10 or 11

1. **[Download Ironhide-Windows-Playtest.zip](https://github.com/Lunasmuun/Pathfinder-pub/raw/refs/heads/main/Ironhide-Windows-Playtest.zip)**. Find it in your Downloads folder.
2. **Unzip the whole file.** Pick one:
   - **Windows:** Right-click the ZIP → **Extract All…** → **Extract**.
   - **7-Zip:** Right-click the ZIP → **7-Zip** → **Extract to “Ironhide-Windows-Playtest”**. On Windows 11, click **Show more options** first if needed.
   - **WinRAR:** Open the ZIP → **Extract To** → choose a new folder → **OK**.
3. **Open the extracted folder** and double-click **index.html**. Windows may show it as just **index**. If needed, right-click it → **Open with** → **Microsoft Edge** or **Google Chrome**.

Don't run the sheet from inside the ZIP or move `index.html` out by itself. Keep all extracted folders together. There's also a **START HERE.txt** in the ZIP.

## Your character and backups

- The sheet starts with an example named Ironhide. This ZIP does not include anybody's live character save.
- Use the same extracted folder, browser, and browser profile each time. Changes save to that browser. They don't sync between devices.
- **Already have a sheet?** In the old copy, click **Export Character** and keep the JSON. In the new copy, click **Import Character** and select that JSON. Import replaces the active sheet after confirmation, so back that up first. Keep the old folder until you've checked the new copy.
- Some custom items, spells, and situational rules still need manual tracking. Keep your existing sheet as a backup for the playtest. Tablet use is not covered by this download.

The ZIP includes the applicable Open Game License and source notices. Keep them with the app if you pass it along. Pathfinder rules are credited to their source publishers; this is not an official Paizo app.

**ZIP SHA-256:** `03338abfefcb2ee3982aee6d02298c62049e4e742e3ff044fddbc70f46d3a2ca`

## Changelog

Newest first. The November 27 entry is the first public Windows download (November 27 Central time). Earlier entries describe development builds, not separate public downloads. Dates are listed where the records confirm them.

### November 27, 2026 | Public Windows playtest
- Packaged the offline sheet and its rules references in one ZIP, with a quick-start guide for Windows 10 and 11.
- Verified extraction and ran 19 character-reference checks from the extracted files. No personal character saves are bundled.

### November 21, 2026 | Temporary Strength fix
- Fixed how the sheet handles an entered temporary Strength score when a belt or custom enhancement is configured. Entering or clearing Temp now leaves the normal score intact and switches the active modifier correctly.

### November 4, 2026 | Advancement cleanup
- Made class and level selection explicit before loading advancement choices. Confirmed history now opens as a short summary with an Edit button.
- Moved bulk history tools out of the way. Ability increases remain reminders, so the sheet doesn't add them twice.

### November 3, 2026 | Custom items and advancement review
- Expanded custom numeric item effects to abilities, saves, and individual skills, with bonus types and optional conditions. Unsupported effects are still manual.
- Separated confirming and editing recorded advancement, and kept history within the levels actually on the sheet.

### Library review versions 3, 2, and 1
- **v3:** Made ability cards more compact, clarified the Cloak of Resistance bonus, and added equipment property tags, coin conversion, and searchable languages. Spell levels got distinct colors.
- **v2:** Fixed class-skill checkboxes to reflect class membership, sped up advancement confirmation, cleaned up feat selection, and added optional weapon autofill.
- **v1:** Sorted race and class pickers A–Z without changing saved choices or multiclass order.

### r26 to r19 | Spell and gear reference updates
- **r26:** Filled in missing casting details across the spell catalog, including components, casting time, range, duration, and saves where listed.
- **r25:** Filled 108 missing casting-reference fields for Core Cleric spells at levels 4–6.
- **r24:** Completed the captured ordinary spell-list references for 13 supported caster classes, bringing the catalog to 2,915 spells. Added seven food and drink entries. List coverage doesn't automate spell effects.
- **r23:** Added the remaining Core Sorcerer/Wizard spell-list reference tiers, levels 4–9.
- **r22 · October 26:** Filled the Core Sorcerer/Wizard reference lists for levels 0–3.
- **r21 · October 26:** Completed Core Bard spell-list references for levels 0–6.
- **r20 · October 26:** Expanded Cleric, Ranger, and Paladin spell references and added 20 tack, feed, and transport entries.
- **r19 · October 24:** Expanded Druid references through spell level 9, added early Cleric and Ranger references, and added 26 feats and 88 mundane gear entries.

### r18 to r11 | Magic items and fixes
- **r18:** Added custom magic-item entries, selected Wisdom bonuses, and a separate manual tracker for a stored spell.
- **r17:** Simplified applying a supported magic-item effect to one explicit Apply action without overwriting manual values.
- **r16 · October 24:** Made Configure and Remove easier to find. Removing an item affects only that item and can be undone.
- **r15 · October 24:** Added optional Belt of Giant Strength support with safeguards against double-counting enhancement bonuses.
- **r14 · October 24:** Added Ring of Protection and Dusty Rose Prism effects, plus separate trackers for Druid’s Vestment and Pearl of Power.
- **r13 · October 24:** Added a searchable catalog of 214 magic-item families, with automation and reference-only labels.
- **r12 · October 24:** Fixed magic-item entry so typing a partial name brings up suggestions instead of requiring an exact name.
- **r11 · October 24:** Added opt-in effects for Eyes of the Eagle, Cloak of Resistance, and Amulet of Mighty Fists.

### r10 to r2 | Early sheet updates
- **r10 · October 23:** Added searchable feat entry, custom feats, racial bonus grants, and GM-granted feat tracking.
- **r9:** Compact inventory rows made quantities, notes, and common gear easier to enter.
- **r8:** Rearranged class abilities, racial abilities, and feats for easier browsing without changing calculations.
- **r7 · October 23:** Expanded Druid spell-list references through spell level 5.
- **r6:** Added Dwarf racial-trait setup with standard and alternate choices.
- **r5 · October 23:** Added resource pools with Use, Undo, and Reset, including Druid Wild Shape and Iron Within presets.
- **r4 · October 23:** Moved Add Spell below the level groups and made entry help visible.
- **r3 · October 23:** Put played spells and daily uses ahead of the reference catalog; added explicit trained-skill overrides.
- **r2 · October 23:** Made the health, armor, and movement layout more compact.

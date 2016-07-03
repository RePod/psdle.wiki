These are bits of leftover code in PSDLE that have been implemented but not made normally available for execution (excluding debug commands). They're intended to eventually be finished (especially based on demand), but a decent way of making them available to the user has not been determined yet.

The content of this page is recent with the repository version of *psdle.js*.

----

To try these out, enter the provided `commands` in the browser console:

- **Firefox:** `Ctrl + Shift + K`
- **Chrome:** `Ctrl + Shift + J`
- ...

Due to sandboxing, these cannot be used with the Userscript version.

----

 - Open the download window for a random item based on current view:
   - `repod.psdle.table_utils.random()`
 - Enhanced Catalog category precision:
   - `repod.psdle.config.specific_categories = true`
   - Categories like *Add-on* become *Level*, *Character*, *Music Track*, etc.
 - Grid view.
   - Unfortunately the only code for it is generating the actual cell, and thus won't do much alone.
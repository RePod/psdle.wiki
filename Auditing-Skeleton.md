The purpose of this page is to briefly and sometimes specifically outline what each portion of PSDLE code does. It's intended to help people audit the code themselves and get around it without being blind.

This page will not cover out of the way Greasemonkey and Chrome extension additions/differences since they otherwise use the same base code. This also does not account for certain liberties the "minifying"/"compression" process takes.

This page is based off commit [4fe6019d5c0e551ae31339a65b219050d1ee3abb](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js) (September 18th, 2016). [(Compare changes since)](//github.com/RePod/psdle/compare/4fe6019d5c0e551ae31339a65b219050d1ee3abb...master)

----

**[Line 3](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L3)** `var repod = {};`

Sets up a `repod` variable with an object, this is where all of PSDLE's code will be stored in the global [namespace](https://wikipedia.org/wiki/Namespace) to reduce cluttering/pollution. PSDLE stores itself into `repod.psdle`. There's no specific reason why `psdle` isn't in the global namespace, other than personal attribution.

**[Lines 5-14](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L5-L14)**

 - `autocomplete_cache` contains entries for guessing the autocomplete for text searching, based on `gamelist_cur`.
 - `gamelist` holds all download list entries and their information.
 - `gamelist_cur` is a copy for all visible entries from `gamelist`. Used for displaying the list and exporting.
 - `e_inject_cache` used for injecting entitlements for debugging, makes another user's exported entitlements look like your own.
 - `id_cache` holds content IDs (which is vague and may be shared). 
 - `lang` a clone of a specified language cache (detailed below) for easier access: `repod.psdle.lang.etc`
 - `pid_cache` holds unique product IDs (which is unique to each item).
 - `sys_cache` holds what systems you have content for (PS3, PS4, Vita, more if Catalog enabled).
 - `type_cache` holds what content types you have (Game, DLC, theme, etc.) if Catalog enabled.
 - `prop_cache` holds known properties to be used for exporting the list.

**[Lines 15-44](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L15-L44)** `lang_cache`

Holds all the translations/languages. Never used directly, copied to `repod.psdle.lang`.

**[Lines 45-60](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L45-L60)** `determineLanguage()`

Determines the language to use by either being supplied a language code, like **en-us**, or determining it based on the store URL's language code. Copies the most relevant language from `lang_cache` to `repod.psdle.lang`.

**[Lines 61-65](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L61-L65)** `sanitizeLanguage()`

Converts portions of the language strings to something that won't make browsers complain and break.

**[Lines 66-69](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L66-L79)** `generateLangBox()`

Generates the language selector box that appears on PSDLE's startup screen.

**[Lines 80-137](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L80-L137)** `init()`

Where PSDLE actually starts functioning. Sets up the initial config (which may be modified at a later point, specifically by the startup options). It then calls `determineLanguage()` (to translate) and `injectCSS()` to apply its style settings.

`SonyChi_SessionManagerSingleton.getUserDevices()` refreshes store-cache of device-activated consoles for use with the download queue.

`genStartup()` is finally called, which begins accepting user interaction.

**[Lines 138-152](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L138-L152)** `genStartup()`

Generates the PSDLE logo and text element in the bottom-left corner and binds a click handler to it to call `genDisplay()`.

**[Lines 153-221](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L153-L221)** `genDisplay()`

Generates the startup screen for users to select and apply languages, options, and start the process.

Once *Start* is clicked, `generateList()` is called. If *Generate Fake List* is clicked `debug.fake_list()` is called instead.

**[Lines 222-301](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L222-L301)** `generateList()`

Too much to go in detail that isn't already written out in human-readable code.

The gist is it combs through the entitlements (what the webstore considers your download list, among other things like PS+ redemptions) and pulls out the information it needs to achieve parity with the download list. 

For more information see the dedicated [[Generating the List]] wiki page.

**[Lines 302-310](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L302-L310)** `determineSystem()`

See the [[Determining Platforms]] wiki page.

**[Lines 311-317](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L311-L317)** `postList()`

Controls flow of what to do after the PSDLE's generated list (`generateList()`) completes. If PS TV was enabled, it will now match the list's items against the store's provided list of supported content. If Catalog is enabled, it will now fetch those entries, process those, then store the new information back.

After all that completes `table.gen()` is called.

**[Lines 318-326](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L318-L326)** `isValidContent()`

Used by `generateList()` to determine if an item is acceptable for PSDLE. Basic checks include if it's a video, if it's expired, or if it has entitlement data. If it passes these checks, it returns true and `generateList()` pulls the information from it otherwise it is skipped.

**[Lines 327-336](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L327-L336)** `genSysCache()`

Scans the entire `gamelist` to pull out valid and active used systems for the content. As opposed to being hard-coded and having to be updated in the future. Stores results in `sys_cache`.

**[Lines 337-357](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L337-L357)** `genPropCache()`

Scans the entire `gamelist` to pull out their property names, used in exporting, to know where to look when exporting is actually used. Also has ability for custom exportable properties that aren't actually stored on individual items. Stores results in `prop_cache`.

**[Lines 358-498](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L358-L498)** `table`

Everything related to generating the table view. Includes search/filtering options, icon lazy loading, and sorting. Most if not all of these will call `determineGames()` when interacted with.

**[Lines 499-598](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L499-L598)** `determineGames()`

Acknowledges the currently selected filtering and search options, empties `gamelist_cur`, and validates and copies over suitable entries from `gamelist` to `gamelist_cur`.

**[Lines 599-951](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L599-L651)** `genSearchOptions()`

Generates the HTML for the search options above the table. Utilizes `sys_cache` and `type_cache` (if Catalog enabled) to smartly only show filters for content you actually have and can filter. The text search box is also here as well as the element to holding the table stats.

**[Lines 652-689](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L652-L689)** `sortGamelist()`

Sorts `gamelist_cur` based on the column specified (name, size, date) then regenerates the displayed table.

**[Lines 690-694](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L690-L694)** `safeSystemCheck()`

Used by `determineGames()` to determine which system filters are enabled and disabled.

**[Lines 695-707](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L695-L707)** `safeGuessSystem()`

Attempts to determine the intended platform for content, with either one or more intended platforms. For instance, a game with intent for "PS3" and "Vita" is assumed to be a "Vita" game. This is only for human-readable display.

**[Lines 708-726](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L708-L726)** `injectCSS()`

Injects almost all CSS used by PSDLE for formatting and styling. Excludes inline CSS usage and night mode (see below).

**[Lines 727-735](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L727-L735)** `injectNightCSS()`

Injects the dark-/night-themed CSS.

**[Lines 736-912](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L736-L912)** `exportList`

Contains the functions required to permute across `gamelist_cur`, extract user-specified properties, and format them in either CSV format or inline with a custom specified separator. The built-in CSV format generates the entire file in browser memory then provides a native browser download.

**[Lines 913-1059](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L913-L1059)** `game_api`

Otherwise known as the **Catalog**. Not used if disabled during startup.

Contains the functions required to permute across `gamelist` while fetching Catalog responses, processing them, and then storing the information it receives back into `gamelist`.

**[Lines 1060-1225](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1060-L1225)** `dlQueue`

Contains the functions to read from and write to the download queue for all supported and activated systems on the account.

For a detailed explanation see the dedicated [[Download Queue]] wiki page.

**[Lines 1226-1265](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1226-L1265)** `table_utils`

Contains various helper functions for the displayed table, including generating the rows and totals as well as a random item function.

**[Lines 1266-1364](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1266-L1364)** `newbox`

Contains functions for the Newbox, or the window that appears when an item is clicked on the list. Additional functionality and information is provided based on options chose during startup.

**[Lines 1365-1382](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1365-L1382)** `autocomplete`

Functions to handle processing the text search autocomplete.

**[Lines 1383-1433](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1383-L1433)** `tv`

Contains functions for retrieving the PS TV compatibility list from the store and cross-referencing items on the list to determine what content is marked as supported.

**[Lines 1434-1592](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1434-L1592)** `debug`

Contains functions for debugging PSDLE in various ways.

For more information see the dedicated [[Debugging PSDLE]] wiki page.

**[Lines 1593-1609](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1593-L1609)** `grid`

Contains functions for a potential, but unfinished, grid layout.

**[Lines 1612-1614](https://github.com/RePod/psdle/blob/4fe6019d5c0e551ae31339a65b219050d1ee3abb/psdle.js#L1612-L1614)**

Checks every half second for the store say it's ready (`chihiro.appReady`) and if so calls `init()`.
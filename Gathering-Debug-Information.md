
**The Userscript version of PSDLE is not available for debugging as it is sandboxed.  
If the problem is occurring with the Userscript version, verify it happens in other versions.  
If the problem is specific to the Userscript version it will be handled accordingly.**

----

Please ensure all logging options are enabled (usually located above the console's output area).

Opening the browser console:
----
- **Firefox:** `Ctrl + Shift + K`
- **Chrome:** `Ctrl + Shift + J`
- ...

Using a debug command:
----
- [Open the browser console.](#opening-the-browser-console)
- Access the text input area at the bottom of the console.
- Type in the desired command name.
 - All of it, such as `repod.psdle.debug.findBad()`.
- Press **Enter** to execute it.
- Some commands may have a line of "undefined" following them, followed by their actual results. This is fine.

Common problems: (and how to debug)
----

- The reported number of items shown is not equal to the reported number of total items.
 - `repod.psdle.debug.difference(true)` will force those items to be displayed.
 - `repod.psdle.debug.findBad()` will attempt to detect these entries manually and a return a list of numbers (which is important).
- An item has the wrong information. (PS+, platform, date, name, etc.)
 - `repod.psdle.debug.entitlement()` will ask for an item's name and log matches.
 - `repod.psdle.debug.entitlement("123456-123456789_12-1234567891234567","id")` will search for the ID (**not product ID**) given and log matches. Can be partial.
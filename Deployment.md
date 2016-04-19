The single most useful thing to come to PSDLE that isn't actually PSDLE... Or the Chrome extension...

PSDLE offers several versions across two websites: the [main site](//repod.github.io/psdle/) and the [Chrome webstore](https://chrome.google.com/webstore/detail/psdle/jdjhhapoddhnimgdemnpbfagndcnmhii).

However, no matter what the starting point of all of them is this repository. While it is not difficult to get them elsewhere, it *is* time consuming. ***[UNTIL NOW! (and several following revisions)](//github.com/RePod/psdle/commit/b1566d8410432e0e91033b8a948181bdd69910ca)***

- ***deploy.bat***
 - The central hub, which calls all the specific parts of the process.
- ***deploy-sync.bat***
 - Copies *psdle.js*, *psdle.user.js*, and *psdle.min.js* to the main site (*gh-pages* branch).
 - The true hero to come out of all of this.
- ***chrome/7-zip.bat***
 - Zips up the chrome extension with the proper file structure and automatically includes the latest *psdle.min.js*.
 - Also utilizes the best compression the Chrome webstore allows to further reduce size.

Basically, this will haunt me if needing to deploy on something other than Windows. I'll write shell/bash alternatives then.
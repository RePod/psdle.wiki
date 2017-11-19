As of [5807341f7fe5e64a71e3b3cc6cf6878138365e68](https://github.com/RePod/psdle/commit/5807341f7fe5e64a71e3b3cc6cf6878138365e68) the repository uses Grunt (via Node+NPM) to compile the main version of PSDLE and all other versions (minified, userscript, chrome extension, firefox add-on).

 - Versioning is done from `package.json` and uses a version number supported by all releases.
   - Most Grunt tasks will also banner comment the files with the version number.
 - `grunt compile`
   - Generates the main version of PSDLE by minifying and injecting the CSS and language JSON and versioning the output to `_src/psdle.includes.js`.
 - `grunt release`
   - Generates all the release versions (base, min, user, chrome, firefox) into the root (except chrome).
   - The Firefox XPI is self-signed (through AMO) and secret.
     - Should probably update the tasks to not do FF related stuff if the secret is not available.
 - `grunt deploy`
   - **Does not run** **`grunt release`**! Expects it to already have been run.
     - Due to an issue with the Firefox signing procedure exit code/exiting.
   - Opens Chrome webstore for updating the official extension.
   - `exec:deploy` task calls `deploy-sync.bat` to checkout main, mini, userscript, and firefox versions to *gh-pages* branch.
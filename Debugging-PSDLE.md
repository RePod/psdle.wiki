Debug options are only visually available while selecting startup options. Stability when used elsewhere is not guaranteed.

Most debugging tools are located at _repod.psdle.debug{}_, however most functions outside of this accept an index of _repod.psdle.gamelist[]_.

### Language Injection
>repod.psdle.debug.inject_lang()

This method displays a prompt requesting a JSON formatted string.

If valid, overwrites a copy of the [[English language template|Submit a Bug or Translation#translation-submission-template]].

### Fake List Generation
>repod.psdle.debug.fake_list()

Generates a fake list based on the current page view. If it cannot find the required content on the page, it will fail.

At the time of writing this does not completely emulate _repod.psdle.generateList()_, which uses Entitlement data.

Generally any page containing game panels (including the icon, title, system, cost, etc) that link to the actual product pages will work.
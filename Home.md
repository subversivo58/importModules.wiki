Welcome to the importModules wiki!


## Brief history:

The specification for importing ES6 modules is really laborious and the method as different browsers implement it is an ingenious job that is beyond the reach of the front end.

ES6 modules are a widely supported reality for the main browsers (desktop/mobile) in their most recent versions.

Modules for Web Workers are on their way and Service Workers are sure to have gained import support as well 😀

The `importScripts()` function is useful but the developer is unable to use his modular scripts and end up having to load specific versions to work on his Service Worker.

What if the modular libraries used on the front end are needed in Service Worker? The only method will be to duplicate them and for each duplicate, supplant the logic of exports and imports.

But what if these libraries are "large", and if this "duplication" costs performance 🤔

In the end the user will have to upload two practically identical files and the developer will have to maintain consistency when updating his code base ... every second counts, for the developer and his users.


**Well, it is this gap that this library tries to resolve until imports are supported by Service Workers**.
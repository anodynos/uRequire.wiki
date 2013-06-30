The hasty coder intro

### Why ?

The main drive behind uRequire is to enable you to author **boilerplate-free** *modular javascript code* once, and seamlessly execute & test it everywhere (currently **browser** & **nodejs**).

With a simple build step, uRequire converts your modules to UMD (& more) using static code analysis, a code generation template system and build/runtime dependency path resolution along with other build & runtime goodies.

### How ?

Your source can be written either in the 'strict' AMD format `define([], function(){})` or the nodejs/commonjs `require('dep')`.

But, you can also use a *relaxed* or *hybrid* [Universal Module Format](Universal-Module-Format), for example using asynchronous `require([], fn)`s everywhere) and extra kinky features.

uRequire converts it to suitable UMD format that can be deployed everywhere.

### Extras ? Kinky ?

 * You don't need to surround you code with any UMD-like boilerplate.

 * Universal [path translations](flexible-path-conventions), eg from `../../../PersonModel` to `data/PersonModel`.

 * Freely use [synchronous `require('mylib')`](synchronous-require) **on AMD** and asynchronous calls [`require(['...'], function(){...})`](asynchronous-require) **on nodejs**.

 * Never miss a `require('')` declaration on `define([],...)` that [halts your app](synchronous-require#never-miss-a-dependency).

 * You can use [RequireJS loader plugins](requirejs-loader-plugins).

 * Forget hand-coding boring module features like exporting modules to [`root`/`global`/`window`](exporting-modules#simplified-rootexports), or implementing [`noConflict()`](exporting-modules#generated-noconflict-functionality) etc.

 * Build to a single `.js` file via the [`combined` template](combined-template), and have it run everywhere (even a browser *without* AMD loader).

**`{"uDeclare": "uRequire does all this magic for you."}`**
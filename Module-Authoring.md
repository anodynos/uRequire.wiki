With uRequire, your modules can be either written in AMD:

```js
// standard anonymous module format
define(['dep1', 'dep2'], function(dep1, dep2) {
   // do stuff with dep1, dep2
   return {my:'module'}
});

// or a named module
define('moduleName', ['dep1', 'dep2'], function(dep1, dep2) {...});

// or a module without *array* dependencies
define(function() {...})
```

or in the CommonJs/nodejs format:

```js
var dep1 = require('dep1');
var dep2 = require('dep2');
// do stuff with dep1, dep2
module.exports = {my: 'module'}
```

```coffeescript
var dep1 = require 'dep1'
var dep2 = require 'dep2'

module.exports = {my: 'module'}
```

or a *relaxed** combination of both:

```js
// uRequire relaxed notation
define(['dep1', 'dep2'], function(dep1, dep2) {
   var dep3 = require('dep3');
   // do stuff with dep1, dep2, dep3
   return {my:'module'}
});
```
 * *relaxed means you dont need to be strict to either standard, but also it would NOT work as a plain AMD/nodejs module without uRequire conversion.*

uRequire strives to guarantee that your modules are correctly translated and execute on both target environments, even though the easier, less verbose *relaxed* format is used.

The idiosyncrasies and limitations of module formats are waived, so you can focus on what is important: you modular code that can be expresed in the easiest sensible way possible.

For instance you can use both the syntax of sync & asych require, mix absolute/bundleRelative with fileRelative paths, forget about requiring `require` or `module`/`exports` and just be sure that your code will execute on both runtimes in a consistent way.


### *bundleRelative* VS *fileRelative* paths

You can use *bundleRelative* (i.e. absolute 'depdir/dep') or *fileRelative* (i.e relative '../../dep') paths interchangeably.

* On node, dependencies are relative ONLY to requiring file (aka *fileRelative*), which I feel is a source of misconceptions on modularization it self, in regards to development: what happens if you move a file ? what does that dotted path mean ?

* Vanilla AMD/RequireJS on browser works with `fileRelative`, but also allows an absolute *bundleRelative* path like `models\PersonModel`, relative to some 'bundle', i.e. `baseUrl`.

uRequire allows you to use both semantics, no matter what you write in (nodejs/AMD), as it converts them (at build and execution time on node) to work on both runtimes.

There are cases that [both are usefull](https://github.com/anodynos/uRequire#mix-them-up), so mix 'em up!

### Synchronous require

U can use the simple `require('depdir/dep')` anywhere you like (nodejs or AMD), without any worries: there is automation.

#### No more require, module, exports

You dont need to define 'require' as an AMD dependency, or use a param 'module', 'exports' when you use the nodejs `require('')` notation. Its done for you:

* Just write your module using AMD structure `define(['dep1'],fn(dep1){})`, and use `require('dep2')` as you would normally do on nodejs - no need to add 'require' as the first dependency on [].

* or use the plain nodejs notation with `var m = require('m')`, having a `module.exports = myModule;` somewhere.

Your modules will convert and work in UMD (or AMD or nodejs!).

#### Never miss a dependency

In RequireJS/AMD runtime, if you have a `require('myDep')` in your main module (factory) code, there are two cases:

   * You are using the [*simplified define wrapper*](http://requirejs.org/docs/api.html#cjsmodule), i.e you have NO dependencies array and have passed require (& company) as parameter(s). RequireJS actually 'scans' your module code at runtime, prefetching all deps in `require('dep')` calls. This works fine, **if you stick to it** (although it might cost on speed).

   * You do have array dependencies - they are preloaded. If you have even one array dep [(even 'require')](https://github.com/jrburke/requirejs/issues/467)), RequireJS doesn't scan for `require` calls to preload at runtime. So, if 'myDep' is missing from [], [**your module/app will halt**](http://www.requirejs.org/docs/errors.html#notloaded).

uRequire automatically fills missing `require('')` dependencies from [] declarations, naturally after having resolved their paths.

### Asynchronous require

U can use the *asynchronous* (array) version of require `require(['...'], function(){...})`, anywhere you like, web or nodejs.

Keep in mind that the asynchronous require is essentially the only way to *conditionally* load 'myHugeButOptionalModule' on the web/AMD side. For instance,

```js

if (true) {// perhaps some code here,
        // to conditionally call asynch 'require' bellow
  require(['depdir/dep1', 'depdir/dep2'], function(dep1, dep2) {
    // module factory function
    // called asynchronously & after dep1 & dep2 are loaded
    // module returned here
  });
}
// code here is executed immediatelly after calling `require`,
// BEFORE calling the factory function, since its asynchronous.
```
The asynch require always runs asynchronously on nodejs, just like it does on Web RequireJS/AMD.

*Note: versions of RequireJS < 2.1.x were not consistent on the asynchronous call of require(['dep1', 'dep2'], fn): if all your dependencies ['dep1', 'dep2'] had already been loaded/cached before, the call to fn was actually synchronous. uRequire now matches the behaviour of the latest RequireJS (always asynch).*

### Exporting root (global) variables with noConflict() (WEB/AMD)

#### Simplified `rootExports`

You can declaratively export one (or more) global variables from your UMD module on the web side: just include an object literal **on the top** of your (source) module file like this:

```js
({urequire: { rootExports: 'uBerscore' } });
```

Or use an array :

```js
({urequire: { rootExports: ['uBerscore', '_B']}});
```

in case you want many global vars.

These globals be created as keys on 'root' (eg `window` on browsers), with the module as the value (possibly overwriting existing keys).

#### No worries, `noConflict`
If you want to save existing root keys and return to their original value at some point, you can use `noConflict`, with similar behaviour to [jQuery's](api.jquery.com/jQuery.noConflict/).

Again, you do this declaratively:
```js
({
  urequire: {
    rootExports: ['_B', 'uBerscore'],
    noConflict: true
  }
});
```

At some point in your code, you can call `var myB = _B.noConflict();` which will revert *all* rootExports variables to their original values, returing the module which you can store elsewhere.
In future uRequire versions you'll be able to pass an 'exclude' array param & do a `rootExports()` to re-export root vars.

More declarative options will follow :-)

### Mappings

* You can map webRootMap `/` to a directory of your nodejs environment (--webRootMap option). The directory can be relative to bundle (paths starting with a `.`) or an absolute file system path (eg `/dev/jslibs`). Just make sure your Web Server has the right content mapped to `/` and you're set!

* You can use the requirejs config `baseUrl` and `paths` on nodejs (only those for now) - just place a file named `requirejs.config.json` in your bundle root directory, with content like {"paths": {"myLib" : "../../myLib"}}. Very usefull for 'importing' bundles, eg running specs against 'myLib' bundle using mocha, jasmine-node etc. Again, use the same config items on RequireJS/Web for transparent cross platform module usage.

### RequireJS loader plugins

You can use *native* [loader plugins](http://requirejs.org/docs/api.html#plugins) (those that make sense in node?) just like any other module.

For example:

`var myText = require('text!myTextFile.txt')`

or

`define(['json!myjson.json'], function(theJson){...})`

uRequire uses *RequireJS for node* to actually load the plugin and let it do the actual loading work.

You can just put them on your `bundleRoot` and use them right away. For example to use `"text!myText.txt"` you 'll need to copy [`text.js`](https://github.com/requirejs/text/blob/master/text.js) on your bundleRoot, or put it in a folder relative to bundleRoot and note it on `requirejs.config.json` - see `examples/abc`.

Only 2 plugins have been tried so far (text, [json](https://github.com/millermedeiros/requirejs-plugins/blob/master/src/json.js)), but most that dont rely on browser features should work...


### Authoring Notes

* Your `require`s must use a string, eg `require('myModule')`. Requires that evaluate at runtime, eg `require(myVar + 'module')` can't be possibly be evaluated at parse time, and thus are *unsafe*.

* Your module `define(..)` must be a top level in your .js (not nested inside some other code).

* Everything outside `define` is simply ignored.

* Only one module per file is expected - i.e only the first `define` per file is parsed.

* You can use the `.js` extension (but why?), as it is allowed by nodejs. Because of the [different semantics in RequireJS](http://requirejs.org/docs/api.html#jsfiles), its fixed(i.e stripped) for you if needed (i.e it exists on your bundle dir).

* There are some limitations due to the parser/code generator used ([uglifyjs](https://github.com/mishoo/UglifyJS)) : a) Comments are ignored and b) some [unsafe transformations](https://github.com/mishoo/UglifyJS#unsafe-transformations). This will change sometime, when the parser changes to [UglifyJS2](https://github.com/mishoo/UglifyJS2) or [esprima](esprima.org).

### Authoring modules finale

Should you choose to adhere to the 100% [standard syntax of AMD](https://github.com/amdjs) or [nodejs](http://nodejs.org/api/modules.html), so that your pre-build *source* code is also valid/executable too, that's fine.

uRequire will at least be as good as:

a) converting them to the 'other' runnable version, should you require it

and

b) perform sanity and dependency checks on your source before deploying (and get a report {-v --verbose}) while fixing common AMD errors like [missing a dep](https://github.com/anodynos/uRequire#never-miss-a-dependency).

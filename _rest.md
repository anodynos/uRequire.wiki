# uRequire v0.4.0

**Write *modular Javascript code* once, run everywhere** using [UMD](https://github.com/umdjs/umd) based module translation/conversion that targets Web [(AMD/RequireJS)](http://requirejs.org/) & nodejs/commonjs module systems.

___________________________________________________________________________
## Breaking news for v0.3.0 beta

This documentation is from older versions v0.1.x / 0.2.x.

_Skip below, if you're after general information._

Everything mentioned here works the same, but current version 0.3 (currently in beta) brings many great features, NOT yet documented :

### Universal **Combined** Module optimization for Web, AMD & nodejs!

The most important feature, a new `combined` template, that builds (optimizes with `r.js` & `almond`) and outputs a single .js file, thats a 3-fold build: Web/Script, Web/AMD & nodejs.

In all cases, globals/externals dont have to be inlined, but can be used either from `window`, the *AMD config* or *nodejs `require`* respectively.
The `combined` script automagically *detects at runtime where it is excuting* and chooses appropriatelly.

In more detail:

#### Web/Script </script>

Works in browser, as a simple `<script/>`, independently of AMD/RequireJS.
The script can register some global (`window`) variables when it loads, for example `$2` or `_B`, via the `rootExports` declaration.
It accesses all other (non-included) global dependencies through the global space (`window`), like all plain `<script/>` do.
So for example, you load your 'jquery.js', 'lodash.js', 'Backbone.js' and then you load your 'MyApp.js' and you're done!

#### Web/AMD

Works as an AMD dependency, loading all other (non-included) dependencies through AMD's mechanism.
In other words its using `rjs.baseUrl`, `rjs.paths`, `rjs.shim` etc.

#### nodejs

Works in nodejs, as is. Its loading all (non-included) dependencies through nodejs's 'require'.
It has no other dependencies, i.e you dont need to have *uRequire* or *RequireJs* installed locally at all.

Are you still concatenating files ? uRequire your project now!

###  **exports.bundle**, a dependencies-injection mechanism:

A sexy new feature, `dependencies.exports.bundle` allows you to declare bundle-wide *global* dependencies. These are implicitely available in all your modules, without repeating the `require`s.

For example, if you use ['lodash', 'backbone', 'myLib', ...] in all your bundle modules, just use a `dependencies.exports.bundle: ['lodash', 'backbone', 'myLib']` and its saving you from having to require 'em in **every module of your bundle**.

If you want to have precise control over the variables that hold you modules, use this format:

    dependencies.exports.bundle: {
        'lodash': '_',
        'backbone': 'Backbone',
        'myLib': ['myLib', 'myLibOtherName']
       }

Most times, uRequire can discover the variable names, if its 'define'd even once in an AMD module!

### **uRequire config** A completely new 'bundle' & 'build' hierarchical configuration scheme.

The 'derive' feature ('config' action in urequireCMD), where a hierarchical/inheritance chain of *uRequire config* files is used to allow a fine-grained definition of the bundle & build information.

It is extremelly versatile:
  - it understands keys both in the 'root' of your config or in 'bundle'/'build' hashes
  - it provides shortcuts, to convert simple declarations to more complex ones.

### Other features
- `.coffee` files are valid source modules (.iced, .coco, .ls & .ts are coming). All modules are compiled and parsed only as javascript; module generation is again just javascript (currently - see #14).
- Improved debugging / warning / informational handling and output.
- Huge code revamp, can easily be used by other libraries (check `urequireCMD.coffee` & [grunt-urequire](https://github.com/aearly/grunt-urequire)).

### Documentation/development is still WIP

For details/glimpse check [github.com/anodynos/uBerscore](https://github.com/anodynos/uBerscore) project :

* Just have a glance at the code structure 'uberscore.coffee', u dont have know what each sub-module does.
* See `examples/uBerscoreExample_XXX.html` and `spec/specRunnerXXX.html` for how each build is used.
* Check `source/code/uRequireConfig.coffee` & `source/code/uRequireConfig_UMDBuild.json` to see how easilt you can define `bundle`s and `build`s.
* In `Gruntfile.coffee` check the `urequire:xxx` tasks to see some documented examples
* For more config documentation (still not-stable & incomplete!) check `source/code/config/uRequireConfigMasterDefaults.coffee`.

___________________________________________________________________________

# Back to v1.x/v2.9 docs

## The hasty coder intro :

### Why ?

The main drive behind uRequire is to enable you to author **boilerplate-free** *modular javascript code* once, and seamlessly execute & test it everywhere (for now **browser** & **nodejs**).

With a simple build step, uRequire converts your modules to UMD (& more) using static code analysis, a code generation template system and build/runtime path resolution along with other runtime goodies.

### How ?

Your source can be written either in the 'strict' AMD format `define([], function(){})` or the nodejs/commonjs `require('dep')`.

But, you can also use a *relaxed* or *hybrid* version, (eg. use asynch `require([], fn)`s everywhere) and extra kinky features.

uRequire converts it to suitable UMD format that can be deployed everywhere.

### Extras ? Kinky ?

 * You don't need to surround you code with any UMD-like boilerplate

 * Universal [path translations](https://github.com/anodynos/uRequire#bundleRelative-vs-fileRelative-paths), eg from `../../../PersonModel` to `data/PersonModel`

 * Never miss a `require('')` declaration on `define([],...)` that [halts your app](https://github.com/anodynos/uRequire#never-miss-a-dependency)

 * You can use **RequireJS [loader plugins](https://github.com/anodynos/uRequire#requirejs-loader-plugins)**

 * Forget hand-coding boring module features like exporting to [`root`/`global`/`window`](https://github.com/anodynos/uRequire#simplified-rootexports), or implementing [`noConflict()`](https://github.com/anodynos/uRequire#no-worries-noconflict) etc.

**`{"uDeclare": "uRequire does all this magic for you."}`**

### Moto

**if you have sensibly `define`d it, u`Require` will find it**

*if you're in hurry to code, jump to [features](https://github.com/anodynos/uRequire#features-at-a-glance) and if you wanna hit 'build' goto [Module authoring](https://github.com/anodynos/uRequire/#module-authoring).*

## The cautious Architect's intro: *Ultimate Aims*

### A Universal Module Converter

Right now uRequire converts only from *AMD and/or nodejs* **to UMD**  and **to pure AMD/nodejs**.

The aim is to provide conversion TO and FROM *ANY* JavaScript module systems. Many are obvious (eg Harmony) but it should also convert (and/or provide transparent runtimes) for plain old html `<script/>` (eg. to help authors of generic .js libs).

uRequire is using a [flexible template](https://github.com/anodynos/uRequire/tree/master/source/code/templates/ModuleGeneratorTemplates.coffee) written in pure Coffeescript, that can do wonders, albeit simple. An average CS coder would need <30 minutes for a 10 liner template like ['nodejs'](https://github.com/anodynos/uRequire/tree/6d04decd63e/source/code/templates/ModuleGeneratorTemplates.coffee#L146-161).

### Boilerplate no more!

uRequire removes the *mud* from **UMD**, which is currently the *only true option* for cross-platform modular javascript development, but its *ugly*.

U will no longer add UMD around your **non-modular code** to AMDdify the *deployment*.
U are empowered to use modules to **better structure your code** during *development*.

Keep it DRY!

### Fix pains, Relax, 'Just do it'

The aim is to cater for (m)any format intricacies and fix (m)any common pains, problems and omissions from module definition formats.

uRequire provides the *simplest possible* authoring of **modular javascript code** with a *relaxed* dependencies structure for modules, using the 'good parts' from AMD and nodejs. It brings browser-side best practices (that appear to be [AMD/requirejs](http://requirejs.org/)) closer to nodejs. And vise versa.

It helps you have natural & flexible structuring and refactoring of javascript code.

### Unlock and 'Do it just'

uRequire empowers code reuse & modularity without one-side locking.

The lost **Java** dream of cross-platform execution (that flopped on browser) is becoming true with JavaScript *(the [10day toy language](http://en.wikipedia.org/wiki/Brendan_Eich)!, that won the browser and now nodejs takes Jobol to the server race. And then you have WinJS, appcelerator/mobile and who knows what in a few years!)*

The aim is that when no browser/DOM or nodejs specifics are present, the same source code runs & tests on both *browser* and *nodejs* (and go on for WinJS, Titanium and whatever:-).

### Functionality injection

uRequire can generate code and inject it on modules. With flexible templates (& parsers), it can also convert *code structure*.

Hence popular *standardized* functionalities and structures (like [`noConflict()`](https://github.com/anodynos/uRequire/tree/6d04decd63e/source/code/templates/ModuleGeneratorTemplates.coffee#L74-92)), no longer have to be *hand-crafted*. The less code u write, the less errors and barriers!

uRequire empowers a form of *declarative feature injection* for modules.

## Features at a glance

* Based on a 'familiar' standardized [*UMD template*](https://github.com/umdjs/umd/blob/master/returnExports.js) with optional global exports based on [returnExportsGlobal.js](https://github.com/umdjs/umd/blob/master/returnExportsGlobal.js). Also it converts to [native nodejs or AMD](https://github.com/anodynos/uRequire#convert-to-pure-amd-or-pure-node) - the latter usefull for r.js optimization & bundling.

* **Accomodates both `define()` and `require()` to work the same way in both browser & node.**

    * Specifically, the browser AMD-style `require([..], function(..){})` works on nodejs, just as it does on the browser: [asynchronously](https://github.com/anodynos/uRequire#asynchronous-require).

    * And vise versa, the node-style `var a = require('a')` also works on browser (at least seemingly) [synchronously](https://github.com/anodynos/uRequire#synchronous-require).

    * Finally, `define` is 'worked' inside UMD to behave as expected on both web & nodejs.


* Automatically fills missing `require('')` dependencies from [], that would otherwise [halt your app @ runtime, since *requirejs scan* is off](https://github.com/anodynos/uRequire#never-miss-a-dependency).

* Resolves paths dependencies between formats, allowing modules to transparently have a *bundle-root* as a reference point (eg `models\PersonModel`) that [works in both Web/AMD and nodejs](https://github.com/anodynos/uRequire#bundleRelative-vs-fileRelative-paths).

* Declaratively generates the boilerplate for [`rootExports`](https://github.com/anodynos/uRequire#simplified-rootExports) (global variables to export, eg '_', '$' etc), from a simple declarative setting, on any module. Additionally [`noConflict()`](https://github.com/anodynos/uRequire#no-worries-noconflict) boilerplate code can be produced on any module, again declarativelly.

* Checks your dependencies are valid at build time. It identifies dependencies within bundle boundaries and whether those exist.
It also identifies and works with 'globals', 'externals', ['webRootMap',  'requireJS baseUrl/paths'](https://github.com/anodynos/uRequire#mappings) etc. In future versions uRequire will check their validity, before deploying.

* Use [loader plugins](https://github.com/anodynos/uRequire#requirejs-loader-plugins) everywhere, web or nodejs.

* Requires no additional dependency on Web AMD/RequireJs. On nodejs you 'll need `npm install urequire` to execute UMD modules, which gives you extra [deployment functionality](https://github.com/anodynos/uRequire#deployment-options).

##Module authoring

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

## Deployment options

### Web

 * There is no additional dependency when UMDs are running on Web (AMD/RequireJS) - use them as you would use strict AMD modules. Naturally your UMDs can work seamlessly with other 'native' AMD modules.

 * If you want to optimize your modules and bundle them using r.js or almond etc, you can [convert your modules to AMD](https://github.com/anodynos/uRequire#convert-to-pure-amd-or-pure-node) instead of UMD, and pass them through r.js as you would normally do. uRequire will do this in one step in future versions (>=0.3).

### nodejs

 * On nodejs, as long as 'urequire' package is installed via npm, your UMD generated modules can be used as-is by any UMD or native nodejs module via the bare `require('')` call. Although your source modules were written in AMD and perhaps use asynchronous require calls, plugins etc they work seamlessly on nodejs.

 * Additionally your ex-AMD, now UMDfied modules, can `require('module')` any *node-native module* installed via npm or residing on your file system. Its *MAD*, but RequireJS AMD modules wont let you do that (@version 2.1.1). * **Note: you have to conditionally make sure the node-natives aren't called/executing on browser; or better replace them with some client counterpart lib!** If you want to `require('')` a node-only module, that shouldn't be [added to the deps array](https://github.com/anodynos/uRequire#never-miss-a-dependency), use the `node!moduleName` pseudo-plugin, that signals node-only execution. *

 * You can use *native RequireJS loader plugins* (eg `text!mytext.txt`), through RequireJS it self. Your nodejs-looking modules can actually use RequireJS plugins.

 * Finally you can run *native AMD modules* on node (ones that aren't converted to UMD, i.e start with `define()`). If uRequire fails to load a module,
 it passes it to RequireJS/node it self - this needs more testing, but it does the trick for now.

### Convert to pure AMD or pure node:

You can issue a `urequire AMD ...` or `urequire nodejs` instead of the standard/recommended UMD (Universal Module Definition) format.

Do note:

  * *AMD*-only is safe & 100% equivalent for web execution with its UMD counterpart. Its also what you need to [r.js optimize](http://requirejs.org/docs/optimization.html).

  * *nodejs*-only is not recommended. It converts modules with a *pure* **nodejs** template, without uRequire's special [`require`](https://github.com/anodynos/uRequire/blob/master/source/code/NodeRequirer.coffee), thus loosing a lot of functionality:

      * Runtime translation of paths like `models/PersonModel` to `../../models/PersonModel`, depending on where it was called from.
      * Can't use the asynchronous version of `require(['dep'], function(dep){...})`
      * Can't runn of loader plugins, like `text!...` or `json!...`
      * There's no mapping of `/`, ie webRootMap etc or using the requirejs.config's `{baseUrl:"...."} or {paths:"lib":"../../lib"}`

    You 'll still get build-time translated bundleRelative paths, to their nodejs fileRelative equivalent.

    Converted modules dont have a dependency on `npm install uRequire` to run, but the whole thing is too restrictive.
    Neverthelss, if you're not using any of the above features, uRequire is a fine AMD-to-nodejs converter (but misses comments:-(, for now :-).
    For a similar even simpler conversion (no path translation), see ['nodefy'](https://github.com/millermedeiros/nodefy).


##Acknoweledgments.
**Buidling on the shoulders of giants is always better.**
uRequire would not have been possible without :

  * [RequireJS](https://github.com/jrburke/requirejs), the most popular web-side module system to date, by [JR Burke](https://gist.github.com/jrburke)

  * [UMDjs](https://github.com/umdjs/umd), provide boilerplates that bridge gaps, by [JR Burke](https://gist.github.com/jrburke) and [others](https://github.com/umdjs/umd#umd-universal-module-definition)

  * [UglifyJS](https://github.com/mishoo/UglifyJS), easily parses/re-generates JavaScript, by [Mihai Bazon](https://github.com/mishoo/)

  * [CoffeeScript](http://coffeescript.org/), makes javascript authoring a true joy, by [Jeremy Ashkenas](https://github.com/jashkenas) et [all](http://github.com/jashkenas/coffee-script/contributors)

  * [Grunt](https://github.com/gruntjs), the best declarative javascript build system, by [Ben Alman](https://github.com/cowboy)

  * [Commander](https://github.com/visionmedia/commander.js), easily parses cmd arguments, by [TJ Holowaychuk](https://github.com/visionmedia)

  * [Codo](https://github.com/netzpirat/codo), for documenting Coffeescript code, by [Michael Kessler](https://github.com/netzpirat)

and all others - see package.json dependencies.

### Further information & articles

* [Writing Modular JavaScript With AMD, CommonJS & ES Harmony](http://addyosmani.com/writing-modular-js/) by [Addy Osmani](http://twitter.com/addyosmani)
* [Patterns For Large-Scale JavaScript Application Architecture](http://addyosmani.com/largescalejavascript/) by [Addy Osmani](http://twitter.com/addyosmani)



*PS: Excuse my typo errors, I need to get a solid dictionary for ** WebStorm ** (which otherwise rocks!)*

# License
The MIT License

Copyright (c) 2012 Agelos Pikoulas (agelos.pikoulas@gmail.com)

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

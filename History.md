# 0.4.2 - Latest release

Just bug fixing

* `bundle.copy` where it belongs, working with arrayizePusher.

* dependencies bindings (eg `dependencies.exports.bundle`) derivation is much more robust.

# 0.4.1

* `bundle.resources` converters now have an `isAfterTemplate` field - allows you to run code transformations either BEFORE (default) or after template has been applied to each Module.

* Bug fixing & improved documentation.

# 0.4.0

`Watch`ing of builds is now an option:

* builds only changed files

* cache bundle & module info

* quickest possible (re)conversion

* suports partial builds & forces full build if needed (eg. 'combined' template)


Config format matures a lot (but still supports v0.3 fields as DEPRACATED):

  * `bundle.filez` works with minimatch (like grunt's `files`) & RegExps.

  * derivation is working properly & is documented better

More refactoring:

* Better handling of resources: BundleFile <- UResource <- UModule

* Improved error handling (UError, allowing nested errors & props) & debuging information.

* config blending (derive) is cleaner

# 0.3.0

v0.3.0 was never released, only got to beta2 (but gave way to 0.4 :-)

Huge code revamp, can easily be used by other libraries (check `urequireCMD.coffee` & [grunt-urequire](https://github.com/aearly/grunt-urequire)).

Improved debugging / warning / informational handling and output.

[combined template](combined-template) employing *r.js* & *almond* optimization

Configuration file with derivation appears.

# 0.2

Refactoring, code documentation, more spec tests, plan for incorporating future functionality.

[AMD](amd-template) & [nodejs](nodejs-template) only module tranlation, through respective (buildin) templates.

[`rootExports`](exporting-modules#simplified-rootexports) & [`noConflict()`](exporting-modules#generated-noconflict-functionality) is declaratively offered.

Mimics the behaviour of RequireJS's `require(['dep1', 'dep2'], function(){})` where if dependencies 'dep1' & 'dep2' are already loaded (i.e cached), the factory function is called synchronously (immediatelly). **UPDATE: this feature is muted, to match RequireJS 2.1.x behaviour that fixed this.**


# v0.1.5 - v0.1.9

Working towards refactoring & loaderPlugins - node!, text! & json! are worked out (preliminary).

Support for native [RequireJS loader plugins](requirejs-loader-plugins) (like text! and json!).

# v0.1.0 - Alpha/preview release

A preview of what uRequire aims to become. Quite usefull as it is, but still a non-stable/Alpha.

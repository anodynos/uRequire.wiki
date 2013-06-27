_Using @todo: UEG scheme - check [`todo-notes.md`](https://github.com/anodynos/uRequire/blob/master/source/docs/todo-notes.md)_

## uRequire.config

- (4 5 6) requirejs config 'blend' - Smootly integrate it!

- (4 4 8) Check / cowork / integrate / piggyback with others :
  bower, brunch.io, yeoman.io, jam, package.json, requirejs.packages etc

## build

- (6 4 5) Allow global deps to be included in a `combined` build.

- (4 7 6) Use sourcemaps for build code

- (6 4 3) Build / Final report should include all automatically made decisions like chosen/binded 'globals', along with their bindings
     (eg. inform user they have to bind dep 'utils' with variable 'utils'  then they'll realize they are writting against nodejs and their script wont run as is on Web)

- (5 8 2) 'Simple' UMD conversion, without urequire dependency on nodejs

- (5 5 4) Sanity checks of existence of external libraries, webRootMap, baseUrl, paths etc.


## Module manipulation
- (2 3 7) Use Esprima/uglify2 instead of uglify1

- (2 2 8) Read/write Harmony modules

- (2 2 6) Read/write Coffescript modules - use coffeescript redux - rewrite Templates for Coffeescript

#### (5 4 3) 'combined' script 'external/global' deps blues :

In bundles like 'uBerscore/spec', that have some global dependency (eg `require 'uberscore'`), where does this global come from when running on nodejs ?

When running as UMD, through NodeRequirer, everything is looked up using `rjs.paths` in `requirejs.config.json`.

But the 'combined' build doesnt know about `requirejs.config.json`.

Hence it loads from available modules, installed locally.
If there is none, like in uBerscore's case, it loads 'em from its own uRequire installation ? This should not happen!

## Various / unsorted

- Allow *some* functions of both AMD and Require to be used on the other side, eg nodejs's `require.resolve()`

- Output in JSON only

- More tests

- More docs / codedocs


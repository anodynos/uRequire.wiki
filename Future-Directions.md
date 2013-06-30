## Dynamic Code Serving

__If I can build a hotel (static), why can't I serve tourists (dynamic) ?__

*Building* is such an outdated & static concept.

Certainly for most browser apps, having a `combined` file (with a one-size-fits-all), might be better than having to load all individual AMD dependencies from the client, where a separate http call is needed for each module. Download size matters less than latency, especially for high bandwidth clients (but not so much for Mobile clients).

But with dynamic environments & languages like javascript, you should be able to serve your running app with only the exact code it will  require and nothing more. All non-always-needed code can be retrieved dynamically via asynchronous style requires.

Out of your whole code base, you application server should be able to dynamically determine what dependencies 'MyLib.js' requires, bundle them all up and send it to the client. Caching would make this really scalable; only when the code base changes there would be a need for one build of each requested dependency.

In same way, you can still do this with current version: just set `template:'combined'` and `main:'someModule'` and only 'someModule' and its dependencies will be bundled by requirejs.

uRequire is currently a *build system by accident*, but since its aware of modules & dependencies, it could evolve into something like a dynamic code serving system.

## Dynamic Resource Loaders

__Are all resources equal? Required dependencies are resources that are more equal than others.__

Imagine having `require('mytextfile.txt')` or `require('mytextfile.json')` as a valid way to load resources, much like [RequireJS Loader Plugins](RequireJS-Loader-Plugins), but having a default plugin (& settings) for each extension (eg `'json': 'requirejs-plugins/json'`)

Now imagine declaring the 'require'ment of all you app's resources, either an `.md`, an `.xml`, a template like `coffeekup` or `jade` etc. And voila you have your resource available & converted, either at build or even at run time.

Many considerations are needed here, but it'll be an excellent way to unify how static resources are referenced as dependencies with one unified way.

## In Memory Resource Conversion Pipelines

__Who needs plugins ? All resources just need some conversion, dont they?__

Although at its infancy, [`bundle.resources`](uRequireConfigMasterDefaults.coffee#bundle.resources) aims to power a streamlined light-weight conversion process. With its in memory conversion pipeline and its simplistic declaration, you can easily define :

* new types of modules source languages (eg. `Typescript`, `coco` etc). For example check how trivial the `LiveScript` module converter from [uRequireConfigMasterDefaults](uRequireConfigMasterDefaults.coffee#bundle.resources) is (coffee):

         [ '*LiveScript', [ '**/*.ls']
          (source)-> (require 'LiveScript').compile source, bare:true
          '.js']

Not much of a plugin eh? It works in the most minimal way; the only thing required is `npm install LiveScript`

* concat type tasks are also trivial - check this concat task (coffee) from [uBerscore](https://github.com/anodynos/uBerscore/blob/9112b5dfd/Gruntfile.coffee#L43-L48):

        [ '*inject VERSION to uberscore.js',
          ['uberscore.js']
          (source)-> "var VERSION = '#{ pkg.version }'; \n #{source}"]

In summary, with `bundle.resources` as they are in 0.4.1, you can devise any short of *'plugin'*:

  * Code compilation of modules written in any languge that produces pure commonjs/AMD javascript (typescript, coco etc).

  * Code transformations (eg remove debug code - i.e starting with `if (debug) ...`)

  * Concatanations, code injections, banners, adding build time bumbed version numbers, etc.

  * Convert non-javascript code from one format to the other (eg `.less` -> `.css`) etc

  * any other conversion/check you can think of, like `linting` etc .

More functionality is needed towards this aim :

* In memory pipelines need more thought and should be more sound; having some information about where to go next would be good.

* handling of non-textual resources (gifs etc)

* Currently when the same `dstFilename` is encountered in two or more resources/modules, an error is raised. But this could perhaps mean *pre-* or *post-* conversion concatenation:

  * either all **source texts** are concatenated & then passed to `convert`, which ends up to `dstFilename`.

  * or each resource is `convert`ed alone & their **converted texts** are concatenated onto `dstFilename`.

## Various todos / additions

_Using @todo: UEG scheme - check [`todo-notes.md`](https://github.com/anodynos/uRequire/blob/master/source/docs/todo-notes.md)_

### uRequire.config

- (4 5 6) blend requirejs config & smootly integrate it! uRequire can use but also generate the requirejs config needed at run time.

- (4 4 8) Check / cowork / integrate / piggyback with others :
          bower, brunch.io, yeoman.io, jam, package.json, requirejs.packages etc

### build

- (6 4 5) Allow global deps to be included in a `combined` build.

- (4 7 6) Use sourcemaps for build code

- (6 4 3) Build / Final report should include all automatically made decisions like chosen/binded 'globals', along with their bindings
     (eg. inform user they have to bind dep 'utils' with variable 'utils'  then they'll realize they are writting against nodejs and their script wont run as is on Web)

- (5 8 2) 'Simple' UMD conversion, without urequire dependency on nodejs

- (5 5 4) Sanity checks of existence of external libraries, webRootMap, baseUrl, paths etc.


### Module manipulation
- (2 3 7) Use Esprima/uglify2 instead of uglify1 - read nodejs `dependencies` **AND their variable bindings**

- (2 2 8) Read/write Harmony modules

- (2 2 6) Read/write Coffescript modules - use coffeescript redux - rewrite Templates for Coffeescript

#### (5 4 3) 'combined' script 'external/global' deps blues :

In bundles like 'uBerscore/spec', that have some global dependency (eg `require 'uberscore'`), where does this global come from when running on nodejs ?

When running as UMD, through NodeRequirer, everything is looked up using `rjs.paths` in `requirejs.config.json`.

But the 'combined' build doesnt know about `requirejs.config.json`.

Hence it loads from available modules, installed locally.
If there is none, like in uBerscore's case, it loads 'em from its own uRequire installation ? This should not happen!

### Various / unsorted

- Allow *some* functions of both AMD and Require to be used on the other side, eg nodejs's `require.resolve()`

- Output in JSON only

- More tests

- More docs / codedocs
### Converting to pure AMD module format

You can issue a `urequire AMD ...` or `urequire nodejs` instead of the standard/recommended UMD (Universal Module Definition) format.

Do note:

  * *AMD*-only is safe & 100% equivalent for web execution with its UMD counterpart. Its also what you need to [r.js optimize](http://requirejs.org/docs/optimization.html).
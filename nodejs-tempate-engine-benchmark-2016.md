https://github.com/baryshev/template-benchmark

```
ECT
  Escaped   : 1746ms
  Unescaped : 128ms
  Total     : 1874ms

Dust
  Escaped   : 3512ms
  Unescaped : 1393ms
  Total     : 4905ms

doT
  Escaped   : 2819ms
  Unescaped : 69ms
  Total     : 2888ms

Underscore
  Escaped   : 3218ms
  Unescaped : 2325ms
  Total     : 5543ms

EJS
  Escaped   : 8194ms
  Unescaped : 4764ms
  Total     : 12958ms

Handlebars.js
  Escaped   : 3149ms
  Unescaped : 798ms
  Total     : 3947ms

Jade
  Escaped   : 7601ms
  Unescaped : 4203ms
  Total     : 11804ms

```

```
├── dot@1.0.3 
├─┬ dustjs-linkedin@2.7.2 
│ ├─┬ chokidar@1.0.6 
│ │ ├─┬ anymatch@1.3.0 
│ │ │ └─┬ micromatch@2.3.10 
│ │ │   ├─┬ arr-diff@2.0.0 
│ │ │   │ └── arr-flatten@1.0.1 
│ │ │   ├── array-unique@0.2.1 
│ │ │   ├─┬ braces@1.8.5 
│ │ │   │ ├─┬ expand-range@1.8.2 
│ │ │   │ │ └─┬ fill-range@2.2.3 
│ │ │   │ │   ├── is-number@2.1.0 
│ │ │   │ │   ├─┬ isobject@2.1.0 
│ │ │   │ │   │ └── isarray@1.0.0 
│ │ │   │ │   └── randomatic@1.1.5 
│ │ │   │ ├── preserve@0.2.0 
│ │ │   │ └── repeat-element@1.1.2 
│ │ │   ├─┬ expand-brackets@0.1.5 
│ │ │   │ └── is-posix-bracket@0.1.1 
│ │ │   ├── extglob@0.3.2 
│ │ │   ├── filename-regex@2.0.0 
│ │ │   ├── is-extglob@1.0.0 
│ │ │   ├── is-glob@2.0.1 
│ │ │   ├─┬ kind-of@3.0.3 
│ │ │   │ └── is-buffer@1.1.3 
│ │ │   ├── normalize-path@2.0.1 
│ │ │   ├─┬ object.omit@2.0.0 
│ │ │   │ ├─┬ for-own@0.1.4 
│ │ │   │ │ └── for-in@0.1.5 
│ │ │   │ └── is-extendable@0.1.1 
│ │ │   ├─┬ parse-glob@3.0.4 
│ │ │   │ ├─┬ glob-base@0.3.0 
│ │ │   │ │ ├── glob-parent@2.0.0 
│ │ │   │ │ └── is-glob@2.0.1 
│ │ │   │ ├── is-dotfile@1.0.2 
│ │ │   │ └── is-glob@2.0.1 
│ │ │   └─┬ regex-cache@0.4.3 
│ │ │     ├── is-equal-shallow@0.1.3 
│ │ │     └── is-primitive@2.0.0 
│ │ ├── arrify@1.0.1 
│ │ ├── async-each@0.1.6 
│ │ ├─┬ glob-parent@1.3.0 
│ │ │ └── is-glob@2.0.1 
│ │ ├─┬ is-binary-path@1.0.1 
│ │ │ └── binary-extensions@1.5.0 
│ │ ├── is-glob@1.1.3 
│ │ ├── path-is-absolute@1.0.0 
│ │ └─┬ readdirp@1.4.0 
│ │   ├── graceful-fs@4.1.4 
│ │   ├─┬ minimatch@0.2.14 
│ │   │ ├── lru-cache@2.7.3 
│ │   │ └── sigmund@1.0.1 
│ │   └─┬ readable-stream@1.0.34 
│ │     ├── core-util-is@1.0.2 
│ │     ├── isarray@0.0.1 
│ │     └── string_decoder@0.10.31 
│ └─┬ cli@0.6.6 
│   ├── exit@0.1.2 
│   └─┬ glob@3.2.11 
│     ├── inherits@2.0.1 
│     └── minimatch@0.3.0 
├─┬ ect@0.5.9 
│ ├── coffee-script@1.10.0 
│ └─┬ optimist@0.4.0 
│   └── wordwrap@0.0.3 
├── ejs@2.4.2 
├─┬ handlebars@4.0.5 
│ ├── async@1.5.2 
│ ├─┬ optimist@0.6.1 
│ │ └── minimist@0.0.10 
│ ├─┬ source-map@0.4.4 
│ │ └── amdefine@1.0.0 
│ └─┬ uglify-js@2.7.0 
│   ├── async@0.2.10 
│   ├── source-map@0.5.6 
│   ├── uglify-to-browserify@1.0.2 
│   └─┬ yargs@3.10.0 
│     ├── camelcase@1.2.1 
│     ├─┬ cliui@2.1.0 
│     │ ├─┬ center-align@0.1.3 
│     │ │ ├─┬ align-text@0.1.4 
│     │ │ │ ├── longest@1.0.1 
│     │ │ │ └── repeat-string@1.5.4 
│     │ │ └── lazy-cache@1.0.4 
│     │ ├── right-align@0.1.3 
│     │ └── wordwrap@0.0.2 
│     ├── decamelize@1.2.0 
│     └── window-size@0.1.0 
├─┬ jade@1.11.0 
│ ├── character-parser@1.2.1 
│ ├─┬ clean-css@3.4.18 
│ │ └─┬ commander@2.8.1 
│ │   └── graceful-readlink@1.0.1 
│ ├── commander@2.6.0 
│ ├─┬ constantinople@3.0.2 
│ │ └── acorn@2.7.0 
│ ├─┬ jstransformer@0.0.2 
│ │ ├── is-promise@2.1.0 
│ │ └─┬ promise@6.1.0 
│ │   └── asap@1.0.0 
│ ├─┬ mkdirp@0.5.1 
│ │ └── minimist@0.0.8 
│ ├─┬ transformers@2.1.0 
│ │ ├─┬ css@1.0.8 
│ │ │ ├── css-parse@1.0.4 
│ │ │ └── css-stringify@1.0.5 
│ │ ├─┬ promise@2.0.0 
│ │ │ └── is-promise@1.0.1 
│ │ └─┬ uglify-js@2.2.5 
│ │   ├── optimist@0.3.7 
│ │   └── source-map@0.1.43 
│ ├── void-elements@2.0.1 
│ └─┬ with@4.0.3 
│   ├── acorn@1.2.2 
│   └── acorn-globals@1.0.9 
└── underscore@1.8.3 
```
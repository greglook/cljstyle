Configuration
=============

The `cljstyle` tool reads configuration from `.cljstyle` files which may be
placed in any directories to control cljstyle's behavior on files in those
subtrees. These files are regular Clojure files which should contain a map of
settings to use:

```clojure
;; cljstyle configuration
{:files {:ignore #{"checkouts" "target"}}
 :rules {:blank-lines {:max-consecutive 3}}}
```

You can also use `.cljstyle.clj` or `.cljstyle.edn` as the configuration
filename if the extension is helpful for your editor. Don't mix multiple
extensions in the same directory! Only one will be loaded.


## Configuration Layout

When `cljstyle` is run, it searches upwards in the filesystem to find parent
configuration, and as it searches in directories it will merge in local config
files. For example, in a tree like the following:

```
a
├── .cljstyle
└── b
    ├── c
    │   ├── .cljstyle
    │   └── foo.clj
    └── d
        ├── .cljstyle
        └── e
            └── bar.clj
```

Running `cljstyle` in directory `c` would use `a/.cljstyle` as the base
configuration and would combine in the `a/b/c/.cljstyle` configuration to check
`foo.clj`. Running it directly from directory `e` would look upwards and use the
combination of `a/.cljstyle` and `a/b/d/.cljstyle` for `bar.clj`.

Configuration maps are merged together in depth-order, so that more local
settings take precedence. As with Leiningen profiles, you can add metadata
hints. If you want to override all existing indents, instead of just supplying
new indents that are merged with the defaults, you can use the `:replace` hint:

```clojure
{:rules {:indentation {:indents ^:replace {#".*" [[:inner 0]]}}}}
```


## File Settings

You can configure the way `cljstyle` looks for source files with the following
settings under the `:files` key:

* `:extensions`

  Set of string extensions (omitting the `.`) of files to consider. A value of
  `"clj"` would match `foo.clj`, `bar.clj`, etc. Includes all Clojure,
  ClojureScript, and cross-compiled files by default.

* `:pattern`

  Pattern to match against filenames to determine which files to check.

* `:ignore`

  Set of strings or patterns of files to ignore. Strings are matched against
  file and directory names exactly; patterns are matched against the entire
  (relative) file path. Ignored files will not be checked and ignored
  directories will not be recursed into.


## Format Rules

`cljstyle` has many formatting rules, and these can be selectively enabled or
disabled. The rule configuration is a map under the `:rules` key, with one
entry per formatting rule. The key is a rule keyword, and values are maps of
options for that rule. All rules support an `:enabled?` option, which can be
used to completely enable or disable that rule from running.

### `:indentation`

This rule corrects the indentation of code forms by rewriting the number of
leading spaces on each line.

* `:list-indent`

  Control indent size of lists. The default is 2 spaces. If this setting is 1,
  lists are formatted as follows.

  ```clojure
  (foo
   bar
   baz)
  ```

* `:indents`

  A map of indentation patterns to vectors of rules to apply to the matching
  forms. See the [indentation doc](indentation.md) for details.

### `:align`

To align columns, set `{:rules {:align {:enabled? true}}}`. Cljstyle aligns
each group of rows after indentation. A blank line starts a new group.

```clojure
{:a      1
 :longer 2

 :b  3
 :cc 4}
```

Default configuration:

```clojure
{:rules
 {:align
  {:enabled? false
   :targets #{:maps :bindings :clauses :reader-conditionals}
   :extra-binding-forms []
   :extra-clause-forms {}
   :exclude-forms #{}
   :indent-comments? true}}}
```

Use `:targets` to select which forms to align. For example, `#{:maps}` limits
alignment to maps. The other targets are binding vectors in forms like `let`,
clauses in forms like `cond` and `case`, and reader conditionals (`#?` and `#?@`).

Form names match exactly, including any namespace qualifier.

* `:extra-binding-forms` adds forms whose first argument is a binding vector,
  such as `["with-resources" "my.app/with-resources"]`.
* `:extra-clause-forms` maps each form name to the number of arguments to skip.
  For example, `{"switcher" 1}` skips `subject` in
  `(switcher subject test result ...)`. Indentation rules do not affect this count.
* `:exclude-forms` removes names from both built-in and custom forms.

By default, standalone comments line up with the next form in the same group.
Set `:indent-comments?` to `false` to disable this step. Inline comments do not
count as columns.


### `:whitespace`

This rule corrects whitespace between and around forms.

* `:remove-surrounding?`

  Whether to remove whitespace surrounding inner forms. This will convert
  `(  foo  )` to `(foo)`.

* `:remove-trailing?`

  Whether to remove trailing whitespace in lines. This will convert
  `(foo)   \n` to `(foo)\n`.

* `:insert-missing?`

  Whether to insert whitespace missing from between elements. This will convert
  `(foo(bar))` to `(foo (bar))`.

### `:blank-lines`

This rule corrects the number of blank lines between top-level forms.

* `:trim-consecutive?`

  Whether to collapse consecutive blank lines. Any runs of empty lines longer
  than the limit will be truncated. This will convert `(foo)\n\n\n\n(bar)` to
  `(foo)\n\n\n(bar)` with the default setting of 2.

* `:max-consecutive`

  The maximum number of consecutive blank lines to allow between top-level
  forms.

* `:insert-padding?`

  Whether to insert blank lines between certain top-level forms. Any multi-line
  form will be padded with at least the configured number of empty lines
  between it and other non-comment forms.

* `:padding-lines`

  The minimum number of blank lines to include between top-level multiline
  forms.

### `:eof-newline`

This rule corrects the number of newline characters at the end of a file.

* `enabled?`

  Whether a file must end in at least one newline character. One will be added
  if it is not present.

* `trailing-blanks?`

  Whether more newline characters besides the one covered by `enabled?` are
  permitted. If `enabled?` is false, `trailing-blanks?` has no effect. If
  `enabled?` is true and `trailing-blanks?` is false, only one newline
  character is permitted at the end of files.

### `:comments`

This rule standardizes comment formatting by requiring that inline and leading
comments have regular prefixes.

* `:inline-prefix`

  Prefix to use after the semicolon for inline comments. An inline comment
  begins on the same line following another form.

* `:leading-prefix`

  Prefix to use after the semicolon for leading comments. A leading comment is
  generally the first thing on its line.

### `:vars`

This rule corrects formatting of var definition forms like `def`. There is no
configuration for this rule beyond the `:enabled?` state.

### `:functions`

This rule corrects the formatting of function forms like `fn`, `defn`, and
`letfn`. There is no configuration for this rule beyond the `:enabled?` state.

### `:types`

This rule corrects the formatting of type definitions.

* `:types?`

  Whether to format type definition forms like `deftype` and `defrecord`.

* `:protocols?`

  Whether to format protocol definition forms like `defprotocol`.

* `:reifies?`

  Whether to format reified type forms like `reify`.

* `:proxies?`

  Whether to format proxied type forms like `proxy`.

### `:namespaces`

This rule corrects and standardizes the formatting of `ns` definitions.

* `:indent-size`

  Number of spaces to indent in ns forms.

* `:break-libs?`

  Whether to break required and imported libs onto a new line following the
  list keyword.

* `:import-break-width`

  Threshold for breaking a single class import into a package import group. If
  the combined package and class name would be longer than this limit, it is
  represented as a singleton group. Classes under this threshold may be either
  fully qualified or grouped.

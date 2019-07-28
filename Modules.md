Since version 1.5 jq has a [library module system](https://stedolan.github.io/jq/manual/#Modules). Modules can be used with directive `import` or `include` from a search path. By now there is no common repository of jq modules and no official package manager to install jq modules. Both are discussed in the following issues:

* [*List of publicly released modules?*](https://github.com/stedolan/jq/issues/535)
* [*Enhancement request: integrated package manager*](https://github.com/stedolan/jq/issues/491)

## List of modules

This is a non-exhaustive list of publicly available jq modules. Feel free to extend!

* https://github.com/joelpurra/jq-fallbacks
* https://github.com/joelpurra/jq-object-sorting
* https://github.com/joelpurra/jq-key-counter
* https://github.com/joelpurra/jq-zeros
* https://github.com/joelpurra/jq-stress
* https://github.com/joelpurra/jq-dry
* https://github.com/joelpurra/jq-disarray
* https://github.com/joelpurra/jq-counter-buckets
* https://github.com/joelpurra/jq-ratio-buckets
* https://github.com/nichtich/jq-jsonpointer#readme
* https://github.com/nichtich/jq-wikidata
* https://github.com/stanch/jq-modules
* https://github.com/fadado/JBOL

### Schema-related
JSON Schema:
* https://github.com/fadado/JBOL#jgen - schema inference
* https://github.com/fadado/JBOL#jval - verifier

JESS (JSON Extended Structural Schemas)
* https://gist.github.com/pkoppstein/a5abb4ebef3b0f72a6ed - schema inference
* https://bitbucket.org/pkoppstein/jess - verifier

### Snippets
* https://github.com/joelpurra/jq-hopkok (no actual modules but useful snippets)

## Package managers

* https://github.com/joelpurra/jqnpm (based on a fork of jq)

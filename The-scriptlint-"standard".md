We're using the word "standard" in quotes, because it is a rather big word for something so simple: there are two stages of rules: a default, minimum one and a strict one. If you chose to use [[the scriptlint CLI]] package, this is reflected in the `strict`/`--strict` option. The default rules should be relatively easy to satisfy and don't require a lot of changes to get your project up to standard.

Additionally we have a set of best practices, documented here, but not enforced in the CLI package.

## Minimum rules

They represent the bare minimum of what we expect from any `"scripts"` section:

### [mandatory-start](Minimum-rules#mandatory-start), [mandatory-dev](Minimum-rules#mandatory-dev) and [mandatory-test](Minimum-rules#mandatory-test)
Every package.json has to have at least these 3 scripts:

```json
{
    "scripts": {
        "start": "...",
        "test": "...",
        "dev": "...",
    }
}
```
**Note:** if you have a project, where having for example a `start` script doesn't make sense, feel free to alias it to something else like `dev` or you keep it as a stub, for example `"start": "echo \"start what?\""`.

### [no-default-test](Minimum-rules#no-default-test)

This is the default test from `npm init`:

```json
{
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
    }
}
```
You should not leave that in your scripts. Usually, any project has at least one method of quick code verification. When in doubt, try to alias it to your build script,  that's better than nothing.


## Strict rules

1. [uses-allowed-namespace](Strict-rules#uses-allowed-namespace)
1. [alphabetic-order](Strict-rules#alphabetic-order)
1. [natural-order](Strict-rules#natural-order)
1. [correct-casing](Strict-rules#correct-casing)
1. [no-aliases](Strict-rules#no-aliases)
1. [prepost-trigger-defined](Strict-rules#prepost-trigger-defined)
1. [no-unix-double-ampersand](Strict-rules#no-unix-double-ampersand)
1. [no-unix-single-ampersand](Strict-rules#no-unix-single-ampersand)

## [[Best practices]]
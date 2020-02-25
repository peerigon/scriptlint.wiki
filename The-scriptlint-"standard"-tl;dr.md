Here's the tl;dr of all the best practices we consider the "`scriptlint` standard"

Your `package.json`'s `"scripts"` section should…
- _have a `test` script that is not the default script from `npm init`_
- _have a `dev` script and a `start` script_
- abstract script names from their implementation (`test`, not `jest`)
- use namespaces to categorize scripts (`"test:unit": "jest"`)
- use `:` as a namespace separator
- be in alphabetic or natural order
- have a trigger script for all hooks (if you have `preFoo`, there must be a `foo`)
- use `camelCase` for all script names
- not alias `devDependencies` (`"jest": "jest"`)
- not use `&&` or `&` for sequential or parallel script execution (doesn't work on all operating systems)

(_italic = default rule_, regular = "strict" rule)
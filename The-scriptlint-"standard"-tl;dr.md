Here's the tl;dr of all the best practices we consider the "`scriptlint` standard"

Your `package.json`'s `"scripts"` section should…

- have a `test` script that is not the default script from `npm init`
- have a `dev` script and a `start` script
- _abstract script names from their implementation (`test`, not `jest`)_
- _use namespaces to categorize scripts (`"test:unit": "jest"`)_
- _use `:` as a namespace separator_
- _be in alphabetic or natural order_
- _have a trigger script for all hooks (if you have `preFoo`, there must be a `foo`)_
- _use `camelCase` for all script names_
- _not alias `devDependencies` (`"jest": "jest"`)_
- _not use `&&` or `&` for sequential or parallel script execution (doesn't work on all operating systems)_

(regular = default rule, _italic = "strict" rule_)
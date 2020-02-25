# Documentation


***

1. [Motivation](#motivation)
1. [The scriptlint "standard" tl;dr](#tldr)
1. [[The scriptlint "standard"]]
    1. [[Rules enforceable via the scriptlint CLI]]
       1. [[Minimum rules]]
             1. [[mandatory-start]]
             1. [[mandatory-dev]]
             1. [[mandatory-test]]
             1. [[no-default-test]]
        1. [[Strict rules]]
            1. [[uses-allowed-namespace]]
            1. [[alphabetic-order]]
            1. [[natural-order]]
            1. [[correct-casing]]
            1. [[no-aliases]]
            1. [[prepost-trigger-defined]]
            1. [[no-unix-double-ampersand]]
            1. [[no-unix-single-ampersand]]
    1. [[Best practices]]
1. [The scriptlint CLI](#scriptlint-cli)
    1. [[Installation]]
        1. [[As a devDependency]]
        1. [[Global usage]]
        1. [[Updating]]
    1. [[Usage]]
    1. [[Configuration]]
    1. [[Extending]]
    1. [[Use as a JavaScript module]]
        1. [[installation]]
        1. [[Usage]]
1. [[Contributing to scriptlint]]
    1. [[Issues]]
    1. [[Releases]]

***

## Motivation

`package.json` scripts are an integral part of the JavaScript dev experience: we use them to start our projects, run our dev environments and for all kinds of formatting, linting and tooling in general. They are just as important as our code. Yet we don't treat them with the same meticulous attention to detail. **Scripts need :heart: too!**

One of the main goals for scriptlint, was to enable people to use memorable and consistent script names across their projects. Tools like [nps](https://github.com/sezna/nps) are great when you have to organize scripts with a certain level of complexity, but they don't help you with the structure and naming of your scripts.

This is where the `scriptlint` CLI shines: it makes best practices outlined in this documentation enforceable throughout your project(s). Think of it as eslint for your `"scripts"` section.

## "standard" TL;DR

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

## `scriptlint` CLI

`scriptlint` helps you to maintain a good structure in your `package.json`'s `"scripts"` section using linting rules. These rules reflect best practices


# Documentation


***

1. [Motivation](#motivation)
1. ["standard" tl;dr](#tldr)
1. [The "standard"](#todo)
    1. [enforceable via the `scriptlint` CLI](#todo)	
       1. [minimum rules](#todo)
		     1. [`mandatory-start`](#todo)
		     1. [`mandatory-dev`](#todo)
		     1. [`mandatory-test`](#todo)
		     1. [`no-default-test`](#todo)
	    1. [strict rules](#todo)
	        1. [`uses-allowed-namespace`](#todo)
	        1. [`alphabetic-order`](#todo)
	        1. [`natural-order`](#todo)
	        1. [`correct-casing`](#todo)
	        1. [`no-aliases`](#todo)
	        1. [`prepost-trigger-defined`](#todo)
	        1. [`no-unix-double-ampersand`](#todo)
	        1. [`no-unix-single-ampersand`](#todo)
    1. [best practices](#todo)
1. [`scriptlint` CLI](#`scriptlint`-cli)
    1. [installation](#todo)
        1. [as a `devDependency`](#todo)
        1. [global use](#todo)
        1. [updates](#todo)
    1. [usage](#todo)
    1. [configuration](#todo)
    1. [extending](#todo)
1. [`scriptlint` JavaScript module](#todo)
    1. [installation](#todo)
    1. [usage](#todo)
1. [contributing to scriptlint](#todo)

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


## Preface

Remember, names of `package.json` scripts …
- are case sensitive
- use `pre` and `post` as a trigger prefix

## What is a namespace

Namespace means, that scripts that belong together should be prefixed with a common name. We use `:` as a namespace seperator, like this:

`test:lint`  
`test:unit:watch`  
`test:unit:coverage`  

Such names can be arbitrarily long, but it is rare to see more than 3 levels.

Of course you can use hooks triggered by such scripts:

```
{
    "build:css": "...",
    "prebuild:css": "...",
}
```

## Categories

To better signify, what category a script belongs to, prefix it with one of these categories:

- `build`
- `dev`
- `format`
- `other`
- `report`
- `setup`
- `start`
- `test`

So for example if you want to name a script that runs your unit tests: `test:unit`. `eslint` would be called from `format:lint`.

**Of course category names themselves can (sometimes must) be script names!** For example `build` or `test`. In those cases they often serve as a sequence of subscripts, like here:


```
"scripts": {
    ...
    "test": "npm run test:unit && npm run test:lint",
    "test:unit": "...",
    "test:lint": "...",
    ...
  },
```
This is great practice!

You can also use more then one cateogry and/or subcategory. This is rare, but sometimes something like `test:unit:watch:all` comes in handy.

Anything that doesn't fit in these categories can go in `other`.

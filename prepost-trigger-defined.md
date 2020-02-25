# <name>

This rule is not fixable ✖︎

## Why?

`package.json` script hooks are scripts, that are automatically triggered before or after other scripts. Here, the project is built before publishing it on npm, yet before that, the build directory is cleared:

```json
{
    "prepublish": "npm run build",
    "build": "...",
    "prebuild": "rimraf dist/"
}
```

## How?/Examples

If these scripts are defined, there should also be a trigger script:

```
"scripts": {
    "pretest:lint": "npm run build" 🚨
    "test:eslint": "eslint ./src"
}
```

yields `some custom hooks (pretest:lint) are missing their trigger script(s) (prepost-trigger-defined)`
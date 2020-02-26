We maintain an active list of [issues](https://github.com/peerigon/scriptlint/issues) and welcome discussion, contributions and PRs! If you have any questions, don't hesitate to write an issue!

scriptlint on npm is released automatically using [semantic-release](https://github.com/semantic-release/semantic-release), so we are quick to release any improvements, patches etc.

## local dev

- `yarn install`
- `yarn build`
- `yarn link`
- `yarn dev`
- in another project `yarn link "scriptlint"`
- in that project's `package.json`:

```
"scripts": {
    …
    "test:lint:scripts": "scriptlint",
    …
  },
```

Then run with `yarn test:lint:scripts` to see the problems in that project's package scripts.

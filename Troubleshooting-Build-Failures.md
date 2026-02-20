## Failures from `prettier`

You can auto-fix most problems reported by `prettier` by using the lint tool itself:
`yarn eslint --max-warnings=0 --fix`

If that doesn't work, go to the files themselves and address the concerns manually.

Note: During testing it's possible to temporarily ignore lint issues. I can't remember how though. Maybe ask in `#terra-ui` channel and fill in the answer here!

## Module not found

Example: `Module not found: Error: Can't resolve '/Users/username/repos/terra-ui/.yarn/cache/@babel-runtime-npm-...`

Assuming the branch builds in CI this is likely a caching issue. Here are a few things to try (in order of drastic-ness):

- `yarn install` and `yarn dedupe`
- `yarn cache clear`
- `rm -rf node_modules/.cache`

## Failed to build packages

If you are failing to `yarn start` it could be because your node version is incompatible with what terra-ui needs.

example failure:
```
yarn start
Building packages...
Failed to build packages
➤ YN0000: vite v5.4.19 building for production...
➤ YN0000: transforming...
➤ YN0000: ✓ 2 modules transformed.
➤ YN0000: x Build failed in 516ms
➤ YN0000: error during build:
➤ YN0000: The "list[2]" argument must be an instance of Buffer or Uint8Array. Received type string ('baseViteConfig.cjs')
➤ YN0000: TypeError [ERR_INVALID_ARG_TYPE]: The "list[2]" argument must be an instance of Buffer or Uint8Array. Received type string ('baseViteConfig.cjs')
➤ YN0000:     at Function.concat (node:buffer:601:13)
➤ YN0000:     at node:internal/fs/rimraf:253:34
➤ YN0000:     at Array.forEach (<anonymous>)
➤ YN0000:     at _rmdirSync (node:internal/fs/rimraf:252:7)
➤ YN0000:     at rimrafSync (node:internal/fs/rimraf:195:7)
➤ YN0000:     at Object.rmSync (node:fs:1264:10)
➤ YN0000: The command failed for workspaces that are depended upon by other workspaces; can't satisfy the dependency graph
➤ YN0000: Failed with errors in 2s 961ms
```

You can use `nvm list` to see what versions you have available and then `nvm use v11.x.x` to force your environment to use a v11 node version
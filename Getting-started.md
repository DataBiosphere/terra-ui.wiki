## Initial setup

Configure git to ignore some commits (containing large formatting changes) in `git blame`.

```
git config blame.ignoreRevsFile /path/to/terra-ui/.git-blame-ignore-revs
```

## Running Terra UI

1. Install Node.js 18 and Yarn. See https://nodejs.org/en/download/ for options for installing Node.js.
2. Install "unplugged" dependencies.
   ```sh
   yarn install
   ```
   
   Terra UI uses yarn's ["Plug'n'Play"](https://yarnpkg.com/features/pnp), so most dependencies are checked into git in `.yarn/cache`. "Unplugged" dependencies are those with native components.

3. Start development server.

   ```sh
   yarn start
   ```

4. Open http://localhost:3000 in a browser.

## Testing

Run unit tests with:

```sh
yarn test
```

By default, tests that write console logs will fail. To avoid this while debugging, use `ALLOW_LOGS=true yarn test`.

[More information on unit tests](https://github.com/DataBiosphere/terra-ui/wiki/Unit-tests)

## Code style and linting

- [ESLint](https://eslint.org/) is automatically run on commits via a [pre-commit hook](https://github.com/DataBiosphere/terra-ui/blob/dev/.husky/pre-commit). To skip the pre-commit hook, use `git commit --no-verify`.
- ESLint runs [Prettier](https://prettier.io/) to format code.
- To attempt to automatically resolve lint issues, run `yarn lint` from the repo's root directory. ESLint will fix whatever issues it can and report any that must be manually resolved.
- In an IDE other than IntelliJ (VS Code, etc): install the eslint plugin from your package manager, and there should be a command to fix issues at any time.
- In IntelliJ:
  - Styles should be automatically applied by [.editorconfig](.editorconfig); make sure you've also [turned on eslint](https://www.jetbrains.com/help/idea/eslint.html#ws_js_eslint_automatic_configuration).
  - In order to correctly format a file at any time, run the IntelliJ `Reformat Code` action, and then right-click in a window and click `Fix ESLint Problems`. You could also create an IntelliJ macro to do this for you as explained [here](https://www.jetbrains.com/help/idea/using-macros-in-the-editor.html#reformat_on_save), and map running of the macro to a keyboard shortcut for convenience.
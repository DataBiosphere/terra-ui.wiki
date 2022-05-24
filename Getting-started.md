1. We use Node 16 (the current LTS) and Yarn. On Darwin with Homebrew:

```sh
brew install node@16 yarn; brew link node@16 --force --overwrite
```

2. Start development server, which will report any lint violations as well:

```sh
yarn start
```

## Testing

Run unit tests with:

```sh
yarn test
```

## Code style and linting

- On command line within the repo's root dir: `yarn lint`
  - Eslint will fix as many violations as possible. It will report any that it can't fix itself.
- In an IDE other than IntelliJ (VS Code, etc): install the eslint plugin from your package manager, and there should be a command to fix issues at any time.
- In IntelliJ:
  - Styles should be automatically applied by [.editorconfig](.editorconfig); make sure you've also [turned on eslint](https://www.jetbrains.com/help/idea/eslint.html#ws_js_eslint_automatic_configuration).
  - In order to correctly format a file at any time, run the IntelliJ `Reformat Code` action, and then right-click in a window and click `Fix ESLint Problems`. You could also create an IntelliJ macro to do this for you as explained [here](https://www.jetbrains.com/help/idea/using-macros-in-the-editor.html#reformat_on_save), and map running of the macro to a keyboard shortcut for convenience.
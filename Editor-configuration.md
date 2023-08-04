## Table of Contents

- [IntelliJ Ultimate](#intellij-ultimate)
- [Visual Studio Code](#visual-studio-code)

## Intellij Ultimate

### Code Style and Linting
Right-click [.eslintrc.js](https://github.com/DataBiosphere/terra-ui/blob/dev/.eslintrc.js),
click `Apply Eslint Code Style Rules`, and select `Automatic ESLint Configuration`; then
go to `File -> Settings -> Editor -> Code Style -> Javascript`, click the gear next to
`Scheme` -> `Import Scheme` -> `Intellij IDEA code style XML`, then select 
[js-style.xml](https://github.com/DataBiosphere/terra-ui/blob/dev/js-style.xml).

In order to correctly format a file at any time, run the IntelliJ `Reformat Code` action, and then
right-click in a window and click `Fix ESLint Problems`. You could also
[create a macro](https://www.jetbrains.com/help/idea/using-macros-in-the-editor.html#reformat_on_save) to do this
for you, and map running of the macro to a keyboard shortcut for convenience.

### Debugging
Ensure that you've started a local development server (see [README.md](https://github.com/DataBiosphere/terra-ui/blob/dev/README.md)
for details).

In Intellij, go to `Run -> Edit Configuations...`; click `+` and select `JavaScript Debug`. Paste
`http://localhost:3000` (or the URL of the development server you wish to attach to) into the URL
field. Ensure that you've selected the appropriate browser for your platform in the `Browser` 
dropdown and click `OK` to save the configuration. 

Click the `Debug` symbol to open a new window to the URL configured earlier. You can set breakpoints
and explore the page in the interactive debugger.

Note that breakpoints may not be hit the first time the browser loads as Intellij needs to download
the source map form the browser. See [known limitations](https://www.jetbrains.com/help/idea/react.html#react_debugging_known_limitations)
in the Intellij React help for more information.

## Visual Studio Code

### Code Style and Linting
Install the [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) plugin.

### Debugging
Install the [JavaScript Debugger](https://marketplace.visualstudio.com/items?itemName=ms-vscode.js-debug) plugin.

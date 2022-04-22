We use [LinguiJS](https://lingui.js.org/) to manage translations.

## Translation folders

Translation files and hooks are located in the `src/locales/` folder. Each locale has its own folder with:

* `messages.po`: file automatically updated with `npm run i18n:extract`. It follows the `gettext` format and can be used in [POEDIT](https://poedit.net/), a cross-platform translation tool
* `messages.ts`: file automatically compiled with `npm run i18n:compile`. It contains all translated strings in a plain object
* `messages.d.ts`: types for Typescript automatically generated with `npm run i18n:compile`
* `Locales.ts`: enum used in the application to define the available locales. it must be manually updated if you add a locale.

## CLI tools

The CLI tools will help you automatically get translations from your components, if they are wrapped up in a `<Trans>` macro (see [react macros](#react-macros)). There are 3 scripts you can use:

* `npm run i18n:extract`: extract all text from the `<Trans>` macros in your code, and updates the `messages.po`
* `npm run i18n:compile`: compile messages from `messages.po` to a `messages.ts` and its `messages.d.ts` types that will be used in the application code
* `npm run i18n`: run first `npm run i18n:extract` then `npm run i18n:compile`

## React macros

LinguiJS uses Babel [macros](https://lingui.js.org/ref/macro.html) to manage translations. You can find more information on their [documentation](https://lingui.js.org/).

You can basically use it by putting the text to translate inside a `<Trans>` macro. You can put an optional `id` parameter in the macro if you do not want the full string to be used as the message ID.

```jsx
<Button>
  <Trans id="home.button">
    This string will be extracted in the messages.po
  </Trans>
</Button>
```

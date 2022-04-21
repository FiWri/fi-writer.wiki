# Folder architecture

All code related files are present in the `src` folder. Files present at the root are either configuration files for the project, icons for the PWA, or documentation.

The `src` folder and all `feature` folders follow roughly the same pattern, with some exceptions.

### Architecture:

* `[components]` <= global components, shared between features
  * `[ComponentOne]`             <= sub-components for the component 1
    * **ComponentOne.tsx**         <= the main file exporting the component 1
    * **SmallComponentTwo.tsx**    <= the main file exporting the component 2 (no need for sub-components if it's a small one)
* `[hooks]` <= global hooks shared between features
  * **useHook.ts** <= the main file for the hook
* `[features]` <= contain all application features in their own folder, following the common pattern
  * `[feature-one]`
    * `[components]` <= specific feature components
    * `[hooks]` <= specific feature hooks
    * `[interfaces]`<= specific feature interfaces/types
    * **FeatureOne.tsx** <= the main file for the feature. should mainly be a layout and global feature logic
  * _other features_
* `[interfaces]`<= interfaces/types shared between features
  * **MyInterface.ts** <= the main file for the hook
* `[locales]` <= contain internationalization files. See [internationalization](#internationalization)
* `[themes]` <= contain themes and global styles. See [theming and styling](#theming-and-styling)
* **App.tsx**  <= wrap the `Router` in the global context providers, such as i18n, theme and the modal provider
* **main.tsx**  <= render the `App` and the `BrowserRouter` from `react-router-dom` in the `root` div
* **Router.tsx**  <= export the `Router` component and the `routes`


Theming and styling are accomplished with the [Theme UI](https://theme-ui.com/) library.

The main concepts are:

* There is a `ThemeProvider` wrapping the application, providing a `theme` that can be used in React components
* Each theme can provide multiple [color modes](https://theme-ui.com/color-modes) if you only need to alter the color palette (i.e. light/dark mode)
* Theme UI provides a JSX pragma that provides a `sx` prop that can be used to call variables defined in the theme: see [`sx` use](#sx-use)
* Theme UI provides a bunch of basic [React components](https://theme-ui.com/components) that will be styled automatically, and for which you can provide [variants](https://theme-ui.com/components#variants)

## `sx` use

You first need to import the JSX pragma at the top of your component's file: `/** @jsxImportSource theme-ui */ // we need to import the JSX pragma`. You can then use the `sx` prop in your component. This props works similarly to the `css` prop in emotion but can use theme variables. See the [documenation](https://theme-ui.com/sx-prop) to learn more about it.

```tsx
/** @jsxImportSource theme-ui */ // we need to import the JSX pragma

<Component 
  sx={{
    color: 'primary', // this variable is provided through the theme
    bg: '#CCC',
    margin: '0.5em',
    width: ['100%', '50%', '25%'], // you can use responsive array which will set the value depending on the media query underneath, index 0 is default, index 1 is the first breakpoint, etc.
    height: '100%', // or you can use standard media queries
    '@media screen and (min-height: 40em)': {
      height: '50%',
    },
  }}
/>
```

## Global hooks

The application provides two hooks in the `src/themes` folder:

* `useTheme`: this hooks provides a `theme` variable which is the `theme` currently used, and a `switchTheme` function to iterate through all themes. _This should be refactored to provide an array of all available themes, and a function to select the chosen theme_
* `useColors`: this hook provides a `switchColorMode` function that allows to switch between light and dark color modes. _It might be refactored one day to provide a list of all modes available for each themes if necessary_

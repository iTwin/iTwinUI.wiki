> [!WARNING]  
> This WIKI is still work in progress.

We released and will continue to release `alpha` versions for iTwinUI v5. That way, users can take advantage of those new components and APIs in existing iTwinUI v3 apps themselves even before iTwinUI v5 is fully released.

Since iTwinUI v5 has a different visual language than iTwinUI v3, we will be releasing a theme bridge to make existing iTwinUI v3 components looks similar to iTwinUI v5 component with minimal effort. That way, existing iTwinUI v3 apps can add iTwinUI v5 components without any visual disharmony because iTwinUI v3 components quite closely match the iTwinUI v5 visual language.

This theme bridge is available in our latest dev release (TODO: Add link) and will soon be released in our next minor.

iTwinUI v5 can be used in an existing app that uses iTwinUI v3 or even in an app that has not used iTwinUI until now. Below are instructions for both such cases.

## Installation

### No existing iTwinUI usage

You can create directly install and use iTwinUI v5:

```json
"dependencies": {
  "@itwin/itwinui-react": "^5.0.0-alpha.1",
}
```

### Existing iTwinUI v3 app

You can install iTwinUI v5's alpha versions using aliases:

```json
"dependencies": {
  "@itwin/itwinui-react": "^3",
  "@itwin/itwinui-react-v5": "npm:@itwin/itwinui-react@^5.0.0-alpha.1",
}
```

## Usage

To load the design tokens for v3 and v5, you would need the `<ThemeProvider>` and `<Root>` wrappers respectively.

Thus, you could wrap portions of your app, or your entire app, within these wrappers depending on which versions you are using.

### No existing iTwinUI usage

```tsx
import { Root } from '@itwin/itwinui-react';

const App = () => (
  <Root>
    {/* Your app */}
  </Root>
);
```

You can control the theme using the `colorDensity` prop:

```diff
+ const [colorScheme, setColorScheme] = useState<'light' | 'dark' | 'undefined'>('light');

<Root
+ colorScheme={colorScheme}
  density='dense'
>
  {/* … */}
</Root>
```

### Existing iTwinUI v3 app

Make sure to wrap v3's `<ThemeProvider>` with v5's `<Root>` component, and not the other way around.

```tsx
import { ThemeProvider } from '@itwin/itwinui-react';
import "@itwin/itwinui-react/styles.css";
import { Root } from '@itwin/itwinui-react-v5';

const App = () => (
  <Root>
    {/* Any iTwinUI v5 components */}
    
    <ThemeProvider>
      {/* Any iTwinUI v3 or v5 components */}
    </ThemeProvider>
  </Root>
);
```

To actually activate the bridge theme to make v3 components look like v5 components, you would need to pass `true` to `themeOptions.bridgeToFutureVersions` in the `<ThemeProvider>` component.

```diff
<ThemeProvider
  themeOptions={{
+     bridgeToFutureVersions: true
  }}
>
  {/* … */}
</ThemeProvider>
```

To control the theme, you will need to pass the `colorScheme` prop to the `<Root>` and the `theme` prop to the `<ThemeProvider>`.

```diff
+ const [theme, setTheme] = useState<'light' | 'dark' | 'undefined'>('light');

<Root
+ colorScheme={theme}
  density='dense'
>
  <ThemeProvider
+   theme={theme}
    themeOptions={{
      bridgeToFutureVersions: true
    }}
  >
    {/* … */}
  </ThemeProvider>
</Root>
```

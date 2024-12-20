> [!WARNING]  
> This WIKI is still work in progress.

We released and will continue to release `alpha` versions for iTwinUI v5. That way, users can take advantage of those new components and APIs in existing iTwinUI v3 apps themselves. Since iTwinUI v5 has a different visual language than iTwinUI v3, we will be releasing a bridge theme to make existing iTwinUI v3 components looks similar to iTwinUI v5 component with minimal effort.

## Installation

### Not existing iTwinUI v3 app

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

### Not existing iTwinUI v3 app

```tsx
import { Root } from '@itwin/itwinui-react';

const App = () => (
  <Root>
    {/* Your app */}
  </Root>
);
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

_<sub>Don't see your problem listed here? You can create a [discussion](https://github.com/iTwin/iTwinUI/discussions) or [issue](https://github.com/iTwin/iTwinUI/issues).</sub>_

## General

### iTwinUI packages

<details>
<summary><strong>What is the difference between iTwinUI-css, iTwinUI-variables and iTwinUI-react?</strong> Which one should I install?</summary>
<br />

The base [`@itwin/itwinui-css`](https://github.com/iTwin/iTwinUI/blob/main/packages/itwinui-css) package is meant to offer framework-agnostic component styling and a few global styles. It uses CSS variables defined in [`@itwin/itwinui-variables`](https://github.com/iTwin/iTwinUI/blob/main/packages/itwinui-variables). The [`@itwin/itwinui-react`](https://github.com/iTwin/iTwinUI/blob/main/packages/itwinui-react) package offers easy-to-use React components, based on the CSS and variables from `@itwin/itwinui-css` and `@itwin/itwinui-variables`.

In almost all cases, you probably want to install only `@itwin/itwinui-react`. Generally, there is no need to install `@itwin/itwinui-variables` or `@itwin/itwinui-css` unless you are using them standalone (without `@itwin/itwinui-react`). For more details about the relation between these packages, see the [Styling documentation](https://github.com/iTwin/iTwinUI/wiki/Styling).

If your application has multiple dependencies which require different versions of iTwinUI-react, then you might need to do some extra work to make sure they are synced to the same version. This might involve force resolving versions if they are incompatible. See [the section on version conflicts](https://github.com/iTwin/iTwinUI-react/wiki/version-conflicts) for more details.
</details>

<details>
<summary><strong>I'm using an old version of iTwinUI. How do I migrate to the latest version?</summary>

Check out the following guides for detailed instructions. We also provide a semi-automated migration tool to make the process easier.
 - [v2 to v3 migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-react-v3-migration-guide)
 - [v1 to v2 migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-react-v2-migration-guide)

</details>

### Fonts

<details>
<summary><strong>My project is not using the recommended font by default.</strong></summary>
<br />

Webfont loading is a complex issue, so iTwinUI doesn't automatically load the recommended webfont (Noto Sans in v2, Open Sans in v1). There are many performance optimizations you might want to make, such as self-hosting, preloading, two-stage rendering, etc.

If you just need a quick way to get started (e.g. for prototyping), you can use [Google Fonts](https://fonts.google.com/specimen/Noto+Sans). Add this to your entry-point:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@300;400;600;700&display=swap" rel="stylesheet">
```

If you know the url where the font is hosted, you can load it using [`<link rel="preload">`](https://web.dev/codelab-preload-web-fonts/). Combining this with the [`font-display`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display) property in your `font-face` will usually give you great performance.

Alternatively, you can also install the font as a dependency using [Fontsource](https://fontsource.org/docs/getting-started) and import the necessary weights/styles in your entry point. Fontsource will declare the font-face for you, with `font-display: swap` and optimized unicode ranges.
```js
import '@fontsource/noto-sans/300.css';
import '@fontsource/noto-sans/400.css';
import '@fontsource/noto-sans/600.css';
import '@fontsource/noto-sans/700.css';
```

Note that you will also need "Noto Sans Mono" if any of your components display monospace text.

Further reading:
- [Optimize WebFont loading and rendering](https://web.dev/optimize-webfont-loading/) by Ilya Grigorik
- [FontSource](https://github.com/fontsource/fontsource) on Github
- [A comprehensive guide to font loading strategies](https://www.zachleat.com/web/comprehensive-webfonts/) by Zach Leatherman
- [The acceptable FOIT](https://www.malthemilthers.com/font-loading-strategy-acceptable-flash-of-invisible-text/) by Malthe Milthers

</details>

<details>
<summary><strong>Which font styles/weights do I need?</strong></summary>

iTwinUI components only use these font weights: Light (300), Normal (400), Semi-Bold (600), Bold (700), and in some cases, _Normal (400) italic_.
If you know the subset your application needs, you can customize it on your end (e.g. with [Google Fonts](https://fonts.google.com/share?selection.family=Noto%20Sans:ital,wght@0,300;0,400;0,600;0,700;1,400) or [FontSource](https://github.com/fontsource/fontsource/tree/main/packages/open-sans#readme)).
</details>

<details>
<summary><strong>Why does my app font look different on different devices?</strong></summary>

If you are not loading the Noto Sans or Open Sans webfont on your end, iTwinUI will fallback to the system fonts of the user's platform (e.g. _Segoe UI_ in Windows and _San Francisco_ in macOS).
</details>

---

## Components

### ThemeProvider / useTheme

<details>

<summary><strong>How do I get access to the current theme?</strong></summary>

You should already have this information somewhere, because you are expected to maintain your own state for the theme.

Your usage should look something like this:
```tsx
const [theme, setTheme] = React.useState('dark'); // or store this in global state
<ThemeProvider theme={theme}>
  <App />
</ThemeProvider>
```

</details>

### Popover (tooltips, dropdowns, etc)

⚠️ Note: This section was written before the v3 release, so it may no longer be applicable.

_<sup>Our popover components wrap an external library called [tippy.js](https://atomiks.github.io/tippyjs/). We recommend going through their documentation if you have trouble using them.</sup>_

<details>
<summary><strong>My tooltip does not show up on hover.</strong></summary>

This can happen if the child component does not forward its ref ([see docs](https://github.com/atomiks/tippyjs-react#component-children)). It can also happen if the child component is disabled. One workaround is to **wrap your content** in a `div` or `span`.
</details>

<details>
<summary><strong>My tooltip/dropdown appears cut off or beneath other elements.</strong></summary>

From 1.32.0 onwards, our popover gets appended to the document `body`, so this issue usually happens when it's nested inside another popover. The workaround is to **use `appendTo='parent'`** on the nested popover.

Prior to 1.32.0, our popover is appended to the parent container. This can cause issues if the parent container using CSS `overflow` or `position: absolute` or `z-index` stacking contexts. The workaround is to **use `appendTo={() => document.body}`**. 
</details>

<details>
<summary><strong>Closing a nested dropdown closes the parent popover</strong></summary>

This could be because the popovers are nested in the react tree but siblings in the DOM. Try adding `appendTo='parent'` to the nested dropdown.
</details>

<details>
<summary><strong>My popover is hidden when used in a right panel or custom modal</strong></summary>

This is a tricky one depending on how your panel/modal is positioned. Try placing your panel or modal in a [react portal](https://beta.reactjs.org/reference/react-dom/createPortal). See more details in [iTwin/iTwinUI-react#947](https://github.com/iTwin/iTwinUI-react/issues/947). If that doesn't fix it, please open a new [issue](https://github.com/iTwin/iTwinUI/issues?q=is%3Aissue+is%3Aopen).
</details>

<details>
<summary><strong>I want to show my tooltip on a different element.</strong></summary>

If you want your popover to be triggered on an element that is not a direct child, you can use the [`reference`](https://github.com/atomiks/tippyjs-react/#reference-reactrefobject--element) prop.
</details>

### Table

_<sup>Our table is a styled wrapper around [react-table](https://react-table.tanstack.com/). We recommend going through their documentation and issues before opening new issues in iTwinUI-react.</sup>_

<details>
<summary><strong>Conflicts with react-table v6</strong></summary>

iTwinUI-react uses react-table v7, which can cause problems if your project is also using react-table v6. It can help to use custom aliases in package.json for both react-table v6 and its types:

```
...
"react-table-v6": "npm:react-table@^6.11.5"
...
"@types/react-table-v6: "npm:@types/react-table@^6.8.8"
...
```
</details>
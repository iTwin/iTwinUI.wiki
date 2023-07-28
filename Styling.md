This guide is designed to help you understand iTwinUI's styling approach and how you can make best use of it as a consumer of iTwinUI.

As of the August 2023, iTwinUI makes use of [cascade layers](https://css-tricks.com/css-cascade-layers/) in all three major versions. Layers are a powerful, well-supported browser feature that help control the order in which CSS is applied (regardless of order of imports or [selector specificity](https://web.dev/learn/css/specificity/#visualizing-specificity)). In practice, here's what it means for you:

If you're not using cascade layers elsewhere, then all your styles are considered "unlayered" and will win over any layered styles from iTwinUI. While we do _not_ recommend heavily overriding iTwinUI styles all over your application, we do recognize that there are legitimate reasons to do this. Using layers in iTwinUI gives you the final say and avoids specificity battles. Hacks like `!important` are no longer necessary.

If you have a global style "reset" or "normalizer", then you might see some unexpected results, as your global styles would always win over any iTwinUI styles. We recommend placing such global styles in your own layer and placing this layer *before* the `itwinui` layer. For example, the first few lines in your stylesheet might look like this:
```scss
/* defining layer order upfront */
@layer my-reset, itwinui;

/* defining global styles inside the first layer */
@layer my-reset {
  * {
    margin: 0;
    padding: 0;
  }
  ul {
    list-style: none;
  }
}
```

The `itwinui` layer name is considered to be a "public" API and is ok to reference in your application code. You may use this knowledge to define a more complex layer order. An important thing to remember is that your layer order must be defined at the very top, before any other layer is even encountered. If your bundler makes it difficult to control the order of CSS imports, then you can manually insert your layer statement into the `<head>` before any other `<style>` tags. For example:
```html
<head>
  ...
  <style>@layer reset, theme, itwinui, page, overrides;</style>
  ...
</head>
```

For more details about the styling approach used in different major versions of iTwinUI, keep reading.

## v3

TODO

## v2

As of [`@itwin/itwinui-react@2.12.0`](https://github.com/iTwin/iTwinUI/releases/tag/%40itwin%2Fitwinui-react%402.12.0), all styles are wrapped in the `itwinui` layer (specifically the `itwinui.v2` nested layer). These styles are inlined in javascript and injected at runtime. The `@itwin/itwinui-variables` and `@itwin/itwinui-css` packages are only used as development dependencies by `@itwin/itwinui-react` to produce the inline stylesheet contents. These packages should *not* be installed directly as the styles included through them are not layered.

iTwinUI v2 shares some classes from v1, so it could lead to some unexpected clashes. To get around this, iTwinUI v2 will revert any styles that it encounters from iTwinUI v1 inside the "v2 boundary". This is done through the use of `all: revert-layer`. For more details, please read ["iTwinUI v1 and v2 coexisting"](https://github.com/iTwin/iTwinUI/wiki/Version-conflicts#itwinui-1x-and-2x-coexisting-incremental-migration).

## v1

As of `@itwin/itwinui-react@1.48.3`, all styles are wrapped in the `itwinui` layer (specifically the `itwinui.v1` nested layer). These styles come from the `@itwin/itwinui-css@0.63.3` dependency, and are individually imported inside components. The `@itwin/itwinui-variables` package is not used.
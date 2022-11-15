# Variables
SASS variables (in the format `$iui-variable-name`) have been replaced with CSS variables (in the format `--iui-variable-name`). Many of the variable names have been changed to better communicate their use. Additionally, some variables have been removed entirely, some new variables have been added, and some variables have significantly changed their usage and don't have one-to-one counterparts. Variables not mentioned have not changed names and only need to be converted from SASS to CSS.

You can see the changes made to iTwinUI (CSS) recently for CSS v1 at the [iTwinUI v1 migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-v1-migration-guide). You can see the changes made to iTwinUI React recently for v2 at the [iTwinUI react v2 migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-react-v2-migration-guide).

Notes for migrating:
- If SASS variables were being mathematically manipulated, their CSS counterparts will need to be surrounded by `calc(...)` to operate correctly.
- CSS variables need to be surrounded by `var(...)` to work.

## Theming
- Background Color Variables
  - `$iui-color-background-1`   > `--iui-color-background`
  - `$iui-color-background-2`   > `--iui-color-background-backdrop`
  - `$iui-color-background-3`   > No direct counterpart - if you're using these as backgrounds, you should consider changing to use `--iui-color-background`.
  - `$iui-color-background-4`   > No direct counterpart - if you're using this as a background, you should consider changing to use `--iui-color-background`.
  - `$iui-color-background-5`   > No direct counterpart - if you're using these as backgrounds, you should consider changing to use `--iui-color-background`.
  - If using `$iui-color-background-4` or `$iui-color-background-5` as a border:
    - `$iui-color-background-4` > `--iui-color-border-subtle`
    - `$iui-color-background-5` > `--iui-color-border`
    - NEW Border Color Variable:  `--iui-color-border-disabled`
  - Use `--iui-color-background-zebra` for zebra striping.
  - Use `--iui-color-background-hover` for the hover state for `$iui-color-background`.
  - Use `--iui-color-background-backdrop-hover` for the hover state for `$iui-color-background-backdrop`.
  - `$iui-color-background-1-overlay`  > `--iui-color-background-hover`
  - `$iui-color-background-disabled`   > `--iui-color-background-disabled`
  - `$iui-color-background-primary`    > `--iui-color-background-informational` or `--iui-color-background-accent`
    - * Currently the default for 'accent' is the same as 'informational', but branding colors can be introduced by replacing `--iui-color-background-accent`
  - `$iui-color-background-primary-overlay`   > `--iui-color-background-accent-hover` or `--iui-color-background-informational-hover`
    - * Currently the default for 'accent' is the same as 'informational', but branding colors can be introduced by replacing `--iui-color-background-accent`
  - `$iui-color-background-positive-overlay`  > `--iui-color-background-positive-hover`
  - `$iui-color-background-warning-overlay`   > `--iui-color-background-warning-hover`
  - `$iui-color-background-negative-overlay`  > `--iui-color-background-negative-hover`
  - NEW Background Color Variables
    - `--iui-color-background-accent-muted`
    - `--iui-color-background-informational-muted`
    - `--iui-color-background-positive-muted`
    - `--iui-color-background-warning-muted`
    - `--iui-color-background-negative-muted`
  - `--iui-color-background-transparent-hover` (used by borderless buttons for hover)
- Text Color Variables
  - `$iui-text-color`              > `--iui-color-text`
  - `$iui-text-color-muted`        > `--iui-color-text-muted`
  - `$iui-text-color-placeholder`  > --iui-color-text-disabled` (confusing, clarify???)
  - NEW Text Color Variables
    - `--iui-color-text-hover`
    - `--iui-color-text-accent`
    - `--iui-color-text-accent-hover`
    - `--iui-color-text-informational`
    - `--iui-color-text-informational-hover`
    - `--iui-color-text-positive`
    - `--iui-color-text-positive-hover`
    - `--iui-color-text-warning`
    - `--iui-color-text-warning-hover`
    - `--iui-color-text-negative`
    - `--iui-color-text-negative-hover`
- Icons Color Variables
  - `$iui-icons-color`                       > `--iui-color-icon-muted`
  - `$iui-icons-color-actionable`            > `--iui-color-icon`
  - `$iui-icons-color-actionable-hover`      > `--iui-color-icon-hover`
  - `$iui-icons-color-actionable-disabled`   > `--iui-color-icon-disabled`
  - `$iui-icons-color-primary`               > `--iui-color-icon-accent` or `--iui-color-icon-informational`
  - `$iui-icons-color-positive`              > `--iui-color-icon-positive`
  - `$iui-icons-color-warning`               > `--iui-color-icon-warning`
  - `$iui-icons-color-negative`              > `--iui-color-icon-negative`
  - NEW Icons Color Variables
    - `--iui-color-icon-muted-hover`
- Foreground Color Variables
  - `$iui-color-foreground-accessory`  > `--iui-color-white`
  - `$iui-color-foreground-primary`    > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-accent` or `--iui-color-text-informational`
    - * Use relevant variable.
  - `$iui-color-foreground-positive`   > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-positive`
    - * Use relevant variable.
  - `$iui-color-foreground-warning`    > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-warning`
    - * Use relevant variable.
  - `$iui-color-foreground-negative`   > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-negative`
    - * Use relevant variable.
  - `--iui-color-foreground-body-rgb`      > `--iui-color-foreground-hsl`
  - NEW Foreground Color Variable:           `--iui-color-background-hsl`
  - `--iui-color-foreground-primary-rgb`   > `--iui-color-accent-hsl` or `--iui-color-informational-hsl`
  - `--iui-color-foreground-positive-rgb`  > `--iui-color-positive-hsl`
  - `--iui-color-foreground-warning-rgb`   > `--iui-color-warning-hsl`
  - `--iui-color-foreground-negative-rgb`  > `--iui-color-negative-hsl`
  - RGBA usage should be converted to HSL.
    - rgba( var(--iui-color-foreground-body-rgb), var(--iui-opacity-6) ) > hsl( var(--iui-color-foreground-hsl) / var(--iui-opacity-6) )
  - For inputs:
    - `$iui-color-foreground-body-x` > `--iui-color-border-foreground` and `--iui-color-border-foreground-hover`
    - `$iui-color-foreground-body-invert` has been removed. No direct counterpart.

## Other

- `$iui-color-dataviz-*` have been removed as iTwinUI is not using these variables. To continue using the colors
- `$iui-color-system-*` have been removed as iTwinUI is not using these variables. To continue using the colors, 
- `$iui-baseline` has been removed. The closest variable is `--iui-size-s` (12px). Line height was also changed from 22px to 24px, so 12px would be half of line height.

### Elevation / Shadow
  - `$iui-elevation-0`   > `--iui-shadow-0`
  - `$iui-elevation-2`   > `--iui-shadow-1`
  - `$iui-elevation-4`   > `--iui-shadow-2`
  - `$iui-elevation-8`   > `--iui-shadow-3`
  - `$iui-elevation-16`  > `--iui-shadow-4`
  - `$iui-elevation-24`  > `--iui-shadow-5`

### Speed / Duration
  - `$iui-speed-instant`   > `--iui-duration-0`
  - `$iui-speed-fast`      > `--iui-duration-1`
  - `$iui-speed`           > `--iui-duration-2`
  - `$iui-speed-slow`      > `--iui-duration-3`

### Sizes
  - `$iui-xxs`   > `--iui-size-3xs`
  - `$iui-xs`    > `--iui-size-2xs`
  - `$iui-s`     > `--iui-size-xs`
  - `$iui-sm`    > `--iui-size-s`
  - `$iui-m`     > `--iui-size-m`
  - `$iui-l`     > `--iui-size-l`
  - `$iui-xl`    > `--iui-size-xl`
  - `$iui-xxl`   > `--iui-size-2xl`
  - `$iui-3xl`   > `--iui-size-3xl`

### Border radius
- `$iui-border-radius` > `--iui-border-radius-1`
- `$iui-border-radius-round` > `--iui-border-radius-round`

### Components
- `$iui-component-offset` has been removed. No direct counterpart.
- `$iui-component-padding-vertical-small` has been removed. No direct counterpart.
- `$iui-component-padding-vertical-large` has been removed. No direct counterpart.

### Blur
- `$iui-blur-filter` has been removed. No direct counterpart.

### Font families
- `$iui-sans`        > `--iui-font-sans`
- `$iui-monospace`   > `--iui-font-mono`
- `$iui-sans-fallback` has been removed. No direct counterpart.
- `$iui-font-family` has been removed. No direct counterpart.
- `$iui-font-loaded-class` has been removed. No direct counterpart.

### Font sizes
- `$iui-font-size-small`       > `--iui-font-size-0`
- `$iui-font-size`             > `--iui-font-size-1`
- `$iui-font-size-leading`     > `--iui-font-size-2`
- `$iui-font-size-subheading`  > `--iui-font-size-3`
- `$iui-font-size-title`       > `--iui-font-size-4`
- `$iui-font-size-headline`    > `--iui-font-size-5`

### Font cap sizes
- `$iui-cap-size` has been removed. No direct counterpart.
- `$iui-cap-size-small` has been removed. No direct counterpart.
- `$iui-cap-size-leading` has been removed. No direct counterpart.
- `$iui-cap-size-subheading` has been removed. No direct counterpart.
- `$iui-cap-size-title` has been removed. No direct counterpart.
- `$iui-cap-size-headline` has been removed. No direct counterpart.
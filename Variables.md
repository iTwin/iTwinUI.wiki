Background, foreground, overlay, opacity, text, and icon variables are theme-able and can change for each theme available.  Currently we support light, dark, high contrast light (AAA), and high contrast dark (AAA).

## Colors

### Background colors

The backdrop to the GUI, [tested with paired foreground elements](https://itwin.github.io/iTwinUI/backstop/minified/color.html) to ensure passing accessibility.

* `$iui-color-background-1`:  Any surface element that is placed above the body background color.
* `$iui-color-background-2`:  The body background color.
* `$iui-color-background-3`:   Disabled components and headers of surfaces.
* `$iui-color-background-4`:  Used sparingly as some borders.
* `$iui-color-background-5`:  Used as borders.
* `$iui-color-background-primary`:  Status color used for backgrounds.
* `$iui-color-background-positive`:  Status color used for backgrounds.
* `$iui-color-background-warning`:  Status color used for backgrounds.
* `$iui-color-background-negative`:  Status color used for backgrounds.
* `$iui-color-background-border`:  Used as borders, with special treatment within high contrast themes.
* `$iui-color-background-disabled`:  Used for disabled elements background, same as background 3.

### Foreground colors

Text, icons, thin lines (diving lines, borders around input elements, etc.), [tested with paired backgrounds](https://itwin.github.io/iTwinUI/backstop/minified/color.html) to ensure passing accessibility.

* `$iui-color-foreground-body`:  Default foreground elements (text, icons, thin lines) color.
* `$iui-color-foreground-primary`: Status color used for foreground elements.
* `$iui-color-foreground-positive`: Status color used for foreground elements.
* `$iui-color-foreground-warning`: Status color used for foreground elements.
* `$iui-color-foreground-negative`: Status color used for foreground elements.
* `$iui-color-foreground-body-invert`: The invert of `$iui-color-foreground-body`.
* `$iui-color-foreground-accessory`:  Is only used by foreground elements when placed above a background status color.

### Overlay colors

A lightening / darkening of a color, typically used by hover states.

* `$iui-color-background-1-overlay`
* `$iui-color-background-primary-overlay`
* `$iui-color-background-positive-overlay`
* `$iui-color-foreground-primary-overlay`
* `$iui-color-foreground-positive-overlay`
* `$iui-color-foreground-warning-overlay`
* `$iui-color-foreground-negative-overlay`

### Data visualization colors

Colors used to uniquely identify something (avatar background color, map pins that associate with an item in a list, charts).  Foreground elements above these colors may not pass accessibility.

* `$iui-color-dataviz-skyblue`
* `$iui-color-dataviz-celery`
* `$iui-color-dataviz-froly`
* `$iui-color-dataviz-steelblue`
* `$iui-color-dataviz-sunglow`
* `$iui-color-dataviz-seabuckthorn`
* `$iui-color-dataviz-montecarlo`
* `$iui-color-dataviz-poloblue`
* `$iui-color-dataviz-bouquet`
* `$iui-color-dataviz-ash`
* `$iui-color-dataviz-oak`

### Soft data visualization colors

Colors used to uniquely identify something (avatar background color, map pins that associate with an item in a list, charts).  Foreground elements above these colors will pass accessibility.

* `$iui-color-background-skyblue`
* `$iui-color-background-celery`
* `$iui-color-background-froly`
* `$iui-color-background-steelblue`
* `$iui-color-background-sunglow`
* `$iui-color-background-seabuckthorn`
* `$iui-color-background-montecarlo`
* `$iui-color-background-poloblue`
* `$iui-color-background-bouquet`
* `$iui-color-background-ash`
* `$iui-color-background-oak`

### System provided colors

A saturated color palette for use over complex and busy 3D models.​

* `$iui-color-system-red`
* `$iui-color-system-burgundi`
* `$iui-color-system-orange`
* `$iui-color-system-yellow`
* `$iui-color-system-green`
* `$iui-color-system-cyan`
* `$iui-color-system-blue`
* `$iui-color-system-magenta`
* `$iui-color-system-turquoise`
* `$iui-color-system-gray`

### Text colors

* `$iui-text-color`: The default text color, guaranteed to pass accessibility scores.
* `$iui-text-color-muted`: Subdued / muted text color, guaranteed to pass accessibility scores.
* `$iui-text-color-placeholder`: Placeholder / disabled text color.

### Icon colors

* `$iui-icons-color`:  The non-actionable icon color.
* `$iui-icons-color-actionable`:  The actionable icon color.
* `$iui-icons-color-actionable-hover`:  The actionable icon color when hovered.
* `$iui-icons-color-actionable-disabled`:  The actionable and disabled icon color.
* `$iui-icons-color-primary`:  Status color used for icons.
* `$iui-icons-color-positive`:  Status color used for icons.
* `$iui-icons-color-negative`:  Status color used for icons.
* `$iui-icons-color-warning`:  Status color used for icons.
* `$iui-icons-color-multicolor-disabled`: Turns a multicolored icon gray for disabled state.

## Opacities

* `$iui-opacity-1`: Completely opaque.
* `$iui-opacity-2`
* `$iui-opacity-3`
* `$iui-opacity-4`
* `$iui-opacity-5`
* `$iui-opacity-6`: Least opaque.

## Speeds

The speed at which elements transition on the screen.

* `$iui-speed-instant`: Instant.
* `$iui-speed-fast`: Fastest.
* `$iui-speed`
* `$iui-speed-slow`: Slowest.

## Elevations

The box shadow applied to elements to give the impression of Z axis depth.

* `$iui-elevation-0`: No box shadow.
* `$iui-elevation-2`: The tightest box shadow / least height on the Z axis.
* `$iui-elevation-4`
* `$iui-elevation-8`
* `$iui-elevation-16`
* `$iui-elevation-24`: The most expansive box shadow / most height on the Z axis.

## Spacings

### Horizontal spacing

The spacing used to create horizontal gaps.

* `$iui-xxs`: The least amount of space.
* `$iui-xs`
* `$iui-s`
* `$iui-sm`: Often used on containers that may contain a scrollbar, this padding gives enough space for a y-axis scrollbar.
* `$iui-m`
* `$iui-l`
* `$iui-xl`
* `$iui-xxl`
* `$iui-3xl`: The most amount of space.

### Vertical spacing

The spacing used to create vertical gaps and to set text height & spacing.

* `$iui-baseline`: The spacing used between lines of text.
* `$iui-line-height`: Double the baseline.

## Typography

### Font families

* `$iui-font-family`: The default font family stack.
* `$iui-sans`: The default font, [Open Sans](https://fonts.google.com/specimen/Open+Sans), with no fallbacks.
* `$iui-sans-fallback`: The fallback fonts incase the default font fails to load.
* `$iui-monospace`: The default mono-spaced fonts with fallbacks.

### Font sizes

* `$iui-font-size-small`: The smallest font size.
* `$iui-font-size`: The default font size.
* `$iui-font-size-leading`
* `$iui-font-size-subheading`
* `$iui-font-size-title`
* `$iui-font-size-headline`: The largest font size.

### Font weights

* `$iui-font-weight-light`: The lightest font weight.
* `$iui-font-weight-normal`: The default font weight.
* `$iui-font-weight-semibold`
* `$iui-font-weight-bold`: The heaviest font weight.

### Text colors

See the [Colors > Text colors](#text-colors) section above.

## Icons

### Icon sizes

* `$iui-icons-small`: The smallest icon size.
* `$iui-icons-default`: The default icon size.
* `$iui-icons-large`
* `$iui-icons-xl`
* `$iui-icons-xxl`
* `$iui-icons-3xl`: The largest icon size.

### Icon colors

See the [Colors > Icon colors](#icon-colors) section above.

## Miscellaneous variables

* `$iui-border-radius`: Used to give an element a slightly rounded corner.
* `$iui-border-radius-round`: Used to make an element completely rounded.
* `$iui-blur-filter`: Used to create a “frosted glass” background effect.
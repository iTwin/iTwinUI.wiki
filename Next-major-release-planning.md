List of _planned_ breaking changes/features for the v3 release of iTwinUI-react:

- Replace react-table-v7 with tanstack-table v8.
- Replace tippy.js with floating-ui.

- **Native element props**.
Currently our components use a mix of extending native html attributes and providing individual props for them. Instead, we might want to expose a single prop for handling native attributes (similar to mui [`inputProps`](https://material-ui.com/api/text-field/#advanced-configuration)). This will also help in cases where we need to expose props for multiple elements in the same component.

- **`Tabs`**.
  - split into separate components: `TabsWrapper`, `TabPanel`
  - rename `labels` or even accept as `children`

- **`HeaderButton`** properties `name` and `description` should be renamed as `name` property is existing in native `button` which we reuse types from. Can be `label` or `sublabel`. Up for discussion.

- **`SelectOption`** takes all the passed props and applies on the DOM element. This gives issues, as before people were passing custom objects (because SelectOption was defined with generic). As this is something we cannot really check, we might want to either update generic type or actually move all the rest props to a separate property and ask for those there. Need to review other components with similar approach.

- **`DropdownMenu`** requires `children` to be a function that accepts `close` parameter. It is really annoying, maybe we need a flag prop to either close on click or we could also accept both function and simple elements.

- **`Input`** has custom size prop and native input has size prop, which we drop out. Need to rename our prop and return the native prop.

- **`Tile`** - instead of props for everything, we should have composition like `Carousel` is done. Also,

- **`Table`** - `onSelect` and `onExpand` should have currently selected/expanded row like in multi select `onChange?: (value: T, event: SelectValueChangeEvent) => void;`

---

Components/props to rename (discussable):

- **`MenuItem`** props: `badge` → `endIcon` and `icon` → `startIcon`.

- **`MenuItem`, `Tab` and other similar sub-components.** Many UI libs are placing sub-components under the main one e.g. `<Menu.Item .../>`.

- We have `translated-**` and `localization` props in different components, need to choose one of these.

- **`RadioTile`** props: `description` → `sublabel`.

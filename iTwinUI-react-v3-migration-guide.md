This page documents all breaking changes in `@itwin/itwinui-react@3.0.0`.

Also see [`@itwin/itwinui-css@2.0.0` migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-css-v2-migration-guide).

## General

- [#1298](https://github.com/iTwin/iTwinUI/pull/1298): Most components are now polymorphic (support `as` prop), spread their rest props, and forward their refs.
- [#1302](https://github.com/iTwin/iTwinUI/pull/1302): The dependencies on `@itwin/itwinui-css` and `@itwin/itwinui-variables` have been removed. This means `@itwin/itwinui-react` will bring its own stylesheet.
- [#1400](https://github.com/iTwin/iTwinUI/pull/1400): The dependency on `@itwin/itwinui-illustrations-react` has been removed. It will need to be manually installed if it is being used anywhere in your application. Also see: [`ErrorPage` section](#errorpage--nonidealstate).
- [#1389](https://github.com/iTwin/iTwinUI/pull/1389): iTwinUI is now ESM-first and correctly supports both ESM and CJS environments.
- [#1412](https://github.com/iTwin/iTwinUI/pull/1412): All styles have been wrapped inside a cascade layer named `itwinui`. See the [styling documentation](https://github.com/iTwin/iTwinUI/wiki/Styling) for more.

### Breaking changes

- [#1265](https://github.com/iTwin/iTwinUI/pull/1265): Removed the deprecated `useTheme` hook. `<ThemeProvider>` is now always required to be wrapped around every tree within which iTwinUI components are used.
  ```diff
  + <ThemeProvider>
     <App />
  + </ThemeProvider>
  ```
- [#1322](https://github.com/iTwin/iTwinUI/pull/1322): All css imports within components have been removed. `@itwin/itwinui-react/styles.css` must now be manually imported at the entrypoint.
  ```diff
  + import '@itwin/itwinui-react/styles.css';
  ```
  This should only be done for applications. When building a package, the consumer of your package should be responsible for importing iTwinUI styles.
- [#1302](https://github.com/iTwin/iTwinUI/pull/1302): All elements have had their class names changed to prevent conflict with older versions. These classes are considered a private implementation detail, so if you were relying on them in your code, it is strongly recommended to instead use your own classes or data attributes. Most iTwinUI components support passing a custom `className` prop.
  ```diff
  - .iui-button {
  + .my-button {
    /* ... */
  } 
  ```
  ```diff
   <Button
    onClick={() => {}}
  + className='my-button'
   >
  ```
  If you find a component where it is not possible to add a custom class, then please [open an issue](https://github.com/iTwin/iTwinUI/issues/new/choose).
- [#1298](https://github.com/iTwin/iTwinUI/pull/1298): `Props` types will no longer be exported for any component. Use `React.ComponentProps` or `React.ComponentPropsWithoutRef` instead.
  ```diff
  - import { Avatar, type AvatarProps } from '@itwin/itwinui-react';
  + import { Avatar } from '@itwin/itwinui-react';
  + type AvatarProps = React.ComponentPropsWithoutRef<typeof Avatar>;
  ```
- [#1346](https://github.com/iTwin/iTwinUI/pull/1346): The build now targets `es2020` instead of `es2018`. As a result, you might need to update some of your build tools (e.g. babel).
- [#1478](https://github.com/iTwin/iTwinUI/pull/1478): ThemeProvider now defaults the `theme` value to `"inherit"` (previously `"light"`), while still using `"light"` as fallback if there is no parent theme found. Also the inherit behavior has been made more resilient for cases where react context fails.

## Components

### Breaking changes

#### Alert

- [#1247](https://github.com/iTwin/iTwinUI/pull/1247): Alert composition has been updated such that it is now made up of customizable subcomponents, thus removing the `onClose`, `clickableText`, and `clickableTextProps` props from `Alert`.
  ```diff
  - <Alert
  -   type='informational'
  -   clickableText='More Info.'
  -   onClose={() => {}}
  -   clickableTextProps={{ onClick: () => {} }}
  - >
  -   This is an alert
  - </Alert>
  + <Alert type='informational'>
  +   <Alert.Icon />
  +   <Alert.Message>
  +     This is an alert.
  +     <Alert.Action onClick={() => {}}>
  +       More Info.
  +     </Alert.Action>
  +   </Alert.Message>
  +   <Alert.CloseButton onClick={() => {}} />
  + </Alert>
  ```

#### Breadcrumbs

- [#1369](https://github.com/iTwin/iTwinUI/pull/1369): Added a new `Breadcrumbs.Item` subcomponent to use for custom `a` and `button` elements within `Breadcrumbs`.

```diff
-  <Breadcrumbs>
-    <Button onClick={() => {}}>
-      Button
-    </Button>
-    <a href='/'>
-      Anchor
-    </a>
-    <span>
-      Span
-    </span>      
-  </Breadcrumbs>
+  <Breadcrumbs>
+    <Breadcrumbs.Item onClick={() => {}}>
+      Button
+    </Button>
+    <Breadcrumbs.Item href='/'>
+      Anchor
+    </Breadcrumbs.Item>
+    <Breadcrumbs.Item>
+      Span
+    </Breadcrumbs.Item>      
+  </Breadcrumbs>
```

#### Button

- [#1461](https://github.com/iTwin/iTwinUI/pull/1461): The behavior of disabled buttons has been changed to make them focusable and use `aria-disabled` instead of `disabled` attribute. While this is technically a breaking change, it shouldn't affect most uses. If you run into any issues, you can restore the old behavior using the new `htmlDisabled` prop.
- [#1435](https://github.com/iTwin/iTwinUI/pull/1435): ClassName now passed to the button instead of the component wrapper. Use `wrapperProps` if the old behavior is desired.

#### Checkbox

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Checkbox can be focused by using `ref`.
- [#1371](https://github.com/iTwin/iTwinUI/pull/1371): `className` and `style` will now always be applied on the checkbox input element (instead of conditionally being applied on the wrapper in some cases). Added new `wrapperProps` and `labelProps` to allow for styling of wrapping label and label text.
```diff
  <Checkbox
    label = 'Checkbox label'
-   className={wrapperClassname}
-   style={wrapperStyle}
+   wrapperProps={{ className: wrapperClassName, style: wrapperStyle }}
  />

```

#### ColorPicker

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. ColorPicker can be focused by using `ref`.

#### ComboBox

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. ComboBox can be focused by using `ref`.

#### Dialog / Modal

- [#1269](https://github.com/iTwin/iTwinUI/pull/1269): All dialog variants have `flex` applied by default. This means the content should be wrapped with `Dialog.Content` or `ModalContent` for optimal layout.
  ```diff
   <Modal>
  -  my content
  +  <ModalContent>my content</ModalContent>
   </Modal>
  ```
- [#1300](https://github.com/iTwin/iTwinUI/pull/1300): `modalRootId` and `ownerDocument` props have been removed from `Modal`, in favor of the new `portal` prop (also available in `Dialog`). This new prop can accept any HTMLElement, with no opinion on how it gets created.
  ```diff
  - <Modal modalRootId='my-custom-root'>
  + <Modal portal={{ to: myCustomRootElement }}>
  ```

#### DropdownMenu

- [#1403](https://github.com/iTwin/iTwinUI/pull/1403): Accept additional type of `JSX.Element[]` and `JSX.Element` for `menuItems` prop

#### ErrorPage / NonIdealState

- [#1400](https://github.com/iTwin/iTwinUI/pull/1400): The deprecated `ErrorPage` component will now dynamically import illustrations (previously it was statically importing the entire illustrations package, bloating the bundle). Because this component is deprecated (replaced by `NonIdealState`), the direct dependency on `@itwin/itwinui-illustrations-react` has been made into an optional peer dependency which will need to be manually installed if using `ErrorPage`.

#### Expandable Block
- [#1354](https://github.com/iTwin/iTwinUI/pull/1354): Expandable Block has been refactored to be composition of customizable subcomponents. The following props have been removed: `title`, `caption`, `endIcon`.
  ```diff
  - <ExpandableBlock
  -  title='Block title'
  -  caption='Block caption'
  -  endIcon={<SvgPlaceholder />} >
  -    Block content
  - </ExpandableBlock>
  + <ExpandableBlock
  +   size='small'
  +   styleType='borderless'
  +   status='positive'
  +   isExpanded='false'
  +   disabled='false'
  +   onToggle={()=>{}}>
  +   <ExpandableBlock.Header>
  +     <ExpandableBlock.ExpandIcon/>
  +     <ExpandableBlock.LabelArea>
  +       <ExpandableBlock.Title/>
  +       <ExpandableBlock.Caption/>
  +     </ExpandableBlock.LabelArea>
  +     <ExpandableBlock.EndIcon/>
  +   </ExpandableBlock.Header>
  +   <ExpandableBlock.Content/>
  + </ExpandableBlock>
  ```

#### Input

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Input can be focused by using `ref`.

#### LabeledInput

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. LabeledInput can be focused by using `ref`.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Removed `inputStyle` and `inputClassName` props; style and className props are being passed down to input. Added `wrapperProps`, `labelProps`, `messageProps`, `messageIconProps`, `inputWrapperProps` to pass props to sub elements.

#### LabeledTextarea

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. LabeledTextarea can be focused by using `ref`.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Removed `textareaStyle` and `textareaClassName` props; style and className props are being passed down to textarea. Added `wrapperProps`, `labelProps`, `messageProps`, `messageIconProps` to pass props to sub elements.

#### LabeledSelect

- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Removed `selectStyle` and `selectClassName` props; style and className props are being passed down to textarea. Added `wrapperProps`, `labelProps`, `messageProps`, `messageIconProps` to pass props to sub elements.

#### Radio

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Radio can be focused by using `ref`.
- [#1409](https://github.com/iTwin/iTwinUI/pull/1409): `RadioTile`'s `className` and `style` props will now always be applied on the `<input>` element instead of conditionally being applied on the wrapper when label is passed. Added `wrapperProps`, `iconProps`, `labelProps`, `subLabelProps` to individually customize each part of the component.
  ```diff
    <Radio
      label = 'Radio label'
  -   className={wrapperClassname}
  -   style={wrapperStyle}
  +   wrapperProps={{ className: wrapperClassName, style: wrapperStyle }}
    />
  ```

#### RadioTile

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. RadioTile can be focused by using `ref`.

#### Select

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Select can be focused by using `ref`.

#### SideNavigation

- [#1458](https://github.com/iTwin/iTwinUI/pull/1458): Top-level props (className, style, etc) now passed to the main inner div instead of to the wrapper. Use `wrapperProps` to restore old behavior.

#### Slider

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Slider can be focused by using `ref`.

#### Textarea

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. Textarea can be focused by using `ref`.

#### Tile

- [#1255](https://github.com/iTwin/iTwinUI/pull/1255): Tile component has been refactored to be composition of customizable subcomponents. The following props have been removed from `Tile` component: `name`, `description`, `metadata`, `thumbnail`, `badge`, `leftIcon`, `rightIcon`, `button`, and `moreOptions`.
  ```diff
  - <Tile
  -  name='Tile name'
  -  description='Tile description that takes upto 3 lines'
  -  metadata={<TagContainer><Tag variant='basic'>Tag 1</Tag></TagContainer>}
  -  thumbnail='/url/to/image.jpg'
  -  badge={<Badge backgroundColor='blue'>Badge label</Badge>}
  -  buttons={[<Button>Button 1</Button>, <Button>Button 2</Button>]}
  -  moreOptions={[<MenuItem>Item 1</MenuItem>, <MenuItem>Item 2</MenuItem>]}
  -  leftIcon={<IconButton><SvgInfo /></IconButton>}
  -  rightIcon={<IconButton><SvgStar /></IconButton>}
  -  isSelected={true}
  -  isNew={false}
  - />
  + <Tile variant='default' isSelected={true} isNew={false} isLoading={false} isDisabled={false}>
  +    <Tile.ThumbnailArea>
  +      <Tile.BadgeContainer>
  +        <Badge backgroundColor='skyblue'>Badge</Badge>
  +      </Tile.BadgeContainer>
  +      <Tile.ThumbnailPicture url='https://itwinplatformcdn.azureedge.net/iTwinUI/stadium.png' />
  +      <Tile.TypeIndicator>
  +        <Tile.IconButton>
  +          <SvgStar />
  +        </Tile.IconButton>
  +      </Tile.TypeIndicator>
  +      <Tile.QuickAction>
  +        <Tile.IconButton>
  +          <SvgInfo />
  +        </Tile.IconButton>
  +      </Tile.QuickAction>
  +    </Tile.ThumbnailArea>
  +    <Tile.Name>
  +     <Tile.NameIcon />
  +     <Tile.NameLabel>Tile Name</Tile.NameLabel>
  +    <Tile.Name/>
  +    <Tile.ContentArea>
  +      <Tile.Description>
  +        Tile description
  +      </Tile.Description>
  +      <Tile.MoreOptions>
  +        <MenuItem key={1} onClick={()=>{}}>
  +          Item 1
  +        </MenuItem>
  +        <MenuItem key={2} onClick={()=>{}}>
  +          Item 2
  +        </MenuItem>
  +      </Tile.MoreOptions>
  +      <Tile.Metadata>
  +        <SvgTag />
  +        <TagContainer>
  +          <Tag variant='basic'>tag 1</Tag>
  +          <Tag variant='basic'>tag 2</Tag>
  +        </TagContainer>
  +      </Tile.Metadata>
  +    </Tile.ContentArea>
  +    <Tile.Buttons>
  +      <Button key={1} onClick={()=>{}}>
  +        Button 1
  +      </Button>
  +      <Button key={2} onClick={()=>{}}>
  +        Button 2
  +      </Button>
  +    </Tile.Buttons>
  + </Tile>
   ```

#### Toaster

- [#1351](https://github.com/iTwin/iTwinUI/pull/1351): `toaster` import has been removed and replaced with `useToaster` which returns a toaster object with the same public methods as before.
  ```diff
  - import { toaster } from '@itwin/itwinui-react';
  + import { useToaster } from '@itwin/itwinui-react';
  
    export default () => {
  +   const toaster = useToaster();
  
      return <button onClick={() => toaster.positive('hello')}>show</button>
    };
  ```

#### ToggleSwitch

- [#1406](https://github.com/iTwin/iTwinUI/pull/1406): Removed `setFocus` prop. ToggleSwitch can be focused by using `ref`.

#### Tooltip

- [#1331](https://github.com/iTwin/iTwinUI/pull/1311): Migrated Tooltip from tippy.js to [floating-ui](https://floating-ui.com/). While the basic component usage is unchanged, all advanced props that were inherited from tippy.js have been removed. New props available: `autoUpdateOptions`, `middleware` and `portal`.

    _Note:_ Since floating-ui uses `ResizeObserver`, you might need to add a mock in your tests.

#### Typography

- [#1296](https://github.com/iTwin/iTwinUI/pull/1296): Removed previously-deprecated typography components (`Body`, `Headline`, `Leading`, `Small`, `Subheading`, `Title`) which have been replaced by `Text`.

#### Tabs

- [#1388](https://github.com/iTwin/iTwinUI/pull/1388): Removed previously-deprecated `HorizontalTabs` and `VerticalTabs`. Instead use `Tabs` with `orientation` prop.

#### UserIcon / UserIconGroup
- [#1383](https://github.com/iTwin/iTwinUI/pull/1383): Removed previously-deprecated `UserIcon` and `UserIconGroup` components (replaced with `Avatar` and `AvatarGroup` respectively). Also removed `userIcon` prop from `Header` (now part of `actions` prop).

#### Wizard
- [#1384](https://github.com/iTwin/iTwinUI/pull/1384): Removed previously-deprecated `Wizard` component. Use `Stepper` for interactive wizards, or use `WorkflowDiagram` for displaying non-interactive flowcharts.

#### ButtonGroup

- [#1278](https://github.com/iTwin/iTwinUI/pull/1278): Adjusted calculations in ButtonGroup's `overflowButton` callback, so that it respects `overflowPlacement` and considers the presence of the overflowButton itself.

#### ProgressRadial / ProgressLinear

- [#1356](https://github.com/iTwin/iTwinUI/pull/1356): ProgressRadial has been refactored to be a single `<div>` instead of using a nested svg. Also it is recommended to explicitly set `size` when using in other components. For example, if you were previously relying on some iTwinUI component to automatically set the progress indicator to small size, you must now use `<ProgressRadial size='small'>`.

### New features

- [#1477](https://github.com/iTwin/iTwinUI/pull/1477): Added a new `portalContainer` prop to `ThemeProvider`. When specified, all floating elements (tooltips, toats, dialogs) under the ThemeProvider will read this prop from context and portal into it.
- [#1328](https://github.com/iTwin/iTwinUI/pull/1328): Added new `Overlay` component with customizable subcomponents: `Overlay.Wrapper`, `Overlay.HiddenContent`, `Overlay.Overlay`
- [#1073](https://github.com/iTwin/iTwinUI/pull/1073): Added new `TransferList` component which is used to move one or more items between lists. 
-   [#1457](https://github.com/iTwin/iTwinUI/pull/1457): Added `htmlName` prop to the `HeaderButton` subcomponent which handles the native `name` attribute in `<button>`.
-   [#1419](https://github.com/iTwin/iTwinUI/pull/1419): Added `htmlSize` prop to the `Input` component which handles the native `size` attribute in `<input>`.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Added `InputGrid` and `InputWithDecorations` components.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Added `padded` prop to Icon to render icons with padding.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Exporting `StatusMessage` component.
- [#1355](https://github.com/iTwin/iTwinUI/pull/1355): Added `status` prop to Input, Textarea and Select.

### New deprecations

#### MenuItem
- [#1295](https://github.com/iTwin/iTwinUI/pull/1295): Deprecated `icon` and `badge` props in favor of new `startIcon` and `endIcon` props. Also affects Select and ComboBox options.

#### FileUploadTemplate
- [#1330](https://github.com/iTwin/iTwinUI/pull/1330): Deprecated `FileUploadTemplate`. Should be replaced with `FileUploadCard`. 
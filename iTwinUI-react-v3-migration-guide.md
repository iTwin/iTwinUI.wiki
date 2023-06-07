This page documents all breaking changes in `@itwin/itwinui-react@3.0.0`.

Also see [`@itwin/itwinui-css@2.0.0` migration guide](https://github.com/iTwin/iTwinUI/wiki/iTwinUI-css-v2-migration-guide).

## General

- [#1298](https://github.com/iTwin/iTwinUI/pull/1298): Most components are now polymorphic (support `as` prop) and forward their rest props and ref.

### Breaking changes

- [#1265](https://github.com/iTwin/iTwinUI/pull/1265): Removed the deprecated `useTheme` hook. `<ThemeProvider>` is now always required to be wrapped around every tree within which iTwinUI components are used.
  ```diff
  + <ThemeProvider>
     <App />
  + </ThemeProvider>
  ```
- [#1298](https://github.com/iTwin/iTwinUI/pull/1298): `Props` types will no longer be exported for any component. Use `React.ComponentProps` or `React.ComponentPropsWithoutRef` instead.
  ```diff
  - import { Avatar, type AvatarProps } from '@itwin/itwinui-react';
  + import { Avatar } from '@itwin/itwinui-react';
  + type AvatarProps = React.ComponentProps<typeof Avatar>;
  ```

## Components

### Breaking changes

#### Dialog / Modal

- [#1269](https://github.com/iTwin/iTwinUI/pull/1269): All dialog variants have `flex` applied by default. This means the content should be wrapped with `Dialog.Content` or `ModalContent` for optimal layout.
  ```diff
   <Modal>
  -  my content
  +  <ModalContent>my content</ModalContent>
   </Modal>
  ```

#### Typography

- [#1296](https://github.com/iTwin/iTwinUI/pull/1296): Removed previously-deprecated typography components (`Body`, `Headline`, `Leading`, `Small`, `Subheading`, `Title`) which have been replaced by `Text`.

#### ButtonGroup

- [#1278](https://github.com/iTwin/iTwinUI/pull/1278): Adjusted calculations in ButtonGroup's `overflowButton` callback, so that it respects `overflowPlacement` and considers the presence of the overflowButton itself.

### Deprecations

#### MenuItem
- [#1295](https://github.com/iTwin/iTwinUI/pull/1295): Deprecated icon and badge props in favor of new `startIcon` and `endIcon` props. Also affects Select and ComboBox options.
#### FileUploadTemplate
- [#1330](https://github.com/iTwin/iTwinUI/pull/1330): Deprecated `FileUploadTemplate`. Should be replaced with `FileUploadCard`. 
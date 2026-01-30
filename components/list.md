# List

## When To Use

A list can be used to display content related to a single subject. The content can consist of multiple elements of varying type and size.

## API

### nz-list

| Property         | Description                                                                                                           | Type                              | Default        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------- | -------------- |
| `[nzBordered]`   | Toggles rendering of the border around the list                                                                       | `boolean`                         | `false`        |
| `[nzFooter]`     | List footer renderer                                                                                                  | `string \| TemplateRef<void>`     | -              |
| `[nzHeader]`     | List header renderer                                                                                                  | `string \| TemplateRef<void>`     | -              |
| `[nzItemLayout]` | The layout of list, default is `horizontal`, If a vertical list is desired, set the itemLayout property to `vertical` | `'vertical' \| 'horizontal'`      | `'horizontal'` |
| `[nzLoading]`    | Shows a loading indicator while the contents of the list are being fetched                                            | `boolean`                         | `false`        |
| `[nzSize]`       | Size of list                                                                                                          | `'large' \| 'small' \| 'default'` | `'default'`    |
| `[nzSplit]`      | Toggles rendering of the split under the list item                                                                    | `boolean`                         | `true`         |

### nz-list-empty

Empty content component for the list.

| Property       | Description   | Type                          | Default |
| -------------- | ------------- | ----------------------------- | ------- |
| `[nzNoResult]` | Empty content | `string \| TemplateRef<void>` | -       |

### nz-list[nzGrid]

Use grid layout for the list.

### nz-list-header

Header component for the list.

### nz-list-footer

Footer component for the list.

### nz-list-pagination

Pagination component for the list.

### nz-list-load-more

Load more component for the list.

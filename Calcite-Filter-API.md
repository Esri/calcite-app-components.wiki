# Current Filter API

```ts
interface CalciteFilterInput {
  @Prop() heading: string;

  @Prop() data: Array<Object>;

  @Event() calciteFilterChange: EventEmitter;
}
```

```html
<calcite-filter-input heading="search" onCalciteFilterChange=""></calcite-filter-input>
```

## Pros

- Accepts JSON as input

## Cons

- Inconsistent with HTMLElement API
- Data can only be defined by setting the `data` property. So if you want to change one item, you would have to set the whole `data` property again with updated JSON.
- Users would not have access to the elements created by the JSON without going through the shadow DOM.
- Would not render efficiently because any modifications to data would cause a full re-render
- DOM apis already exist for defining content, things like `appendChild()`, `removeChild()`, `innerHTML`. Why define something custom and be inconsistent?
- Filtering requires an input to be displayed and only certain parts of the input can be customized. Why is an input a mandatory part of this?
- Heading is required but doesn't seem like it should be a necessary part of the UI.

# Proposed Filter API

I'm thinking we want to move away from the data approach. How about something like this???

```ts
interface CalciteFilter {
  @Prop() filter: string; // could also be named `where`, `query` or `value`

  @Event() calciteFilterChange: EventEmitter;
}

interface CalciteFilterItem {
  @Prop() keywords: string; // comma separated values. Could have other props for `categories` or whatnot.

  @Prop() matched: boolean; // if matches current filter
}
```

```html
<calcite-filter filter="test">
  <calcite-filter-item keywords="test, abc, 123" matched>
    <! -- ...anything in here -->
  </calcite-filter-item>
  <calcite-filter-item keywords="no match" hidden>
    <! -- ...anything in here -->
  </calcite-filter-item>
</calcite-filter>
```

## Pros

- Consistent with HTML element API.
- No need to set JSON on a property each time a change is required. Individual filter items can be modified, removed and added without affecting the other items.
- The `input` element is not constructed by the filter component, allowing the user to style and configure the input separately. Currently, the input is internal and cannot be accessed so changing properties like the input type or adding a class to the input is not possible.
- Filter would be simpler. It just sets filter items `hidden` or `matched`.
- The user would set the "filter" attribute on the `calcite-filter` and the matched items would be filtered. An event could still be fired when filter changes or a user could check the property.
- User can wire-up the input themselves or use the filter without an input at all.
- textLabel and textPlaceholder are no longer necessary.

## Cons

- 
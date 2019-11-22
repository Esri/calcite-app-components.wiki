This is a two step process. 
1. building accessible components (<-- that's us!) 
2. considering the accessibility of the component when used in an app. <br>

We own step one and act as consultants for step two [for Adelheid and Kevin for MVB].

### Helpful guidelines that Tao left with us:
[Our Testing Process](https://arcgis.github.io/interactive-design/a11y/#/Accessibility-testing-process) <br>
[Top Five Accessibility Requirements](https://arcgis.github.io/interactive-design/a11y/#/Accessibility-top-requirements)

## Aria Cheat Sheets

- [WAI-ARIA 1.1 Cheat Sheet](https://www.digitala11y.com/wai-aria-1-1-cheat-sheet/)
- [Index of ARIA Design Pattern Examples](https://www.w3.org/TR/wai-aria-practices/examples/)
- [Practical ARIA examples](https://heydonworks.com/practical_aria_examples/)
- [Accessibility guidelines for the main rich interface components](https://www.accede-web.com/en/guidelines/rich-interface-components/)

## Component Info

| component | aria role | notes |
|---------------|----|----|
| [calcite-action](/src/components/calcite-action/readme.md) | [command](https://www.digitala11y.com/command-role/) or button | when in ActionBar, [menuitem](https://www.digitala11y.com/menuitem-role/)
| [calcite-action-bar](/src/components/calcite-action-bar/readme.md) | [menu](https://www.digitala11y.com/menu-role/) |
| calcite-action-group | article, or [composite](https://www.digitala11y.com/composite-role/) |
| [calcite-action-pad](/src/components/calcite-action-pad/readme.md) |  article, or [composite](https://www.digitala11y.com/composite-role/) |
| [calcite-block](/src/components/calcite-block/readme.md) | article or [composite](https://www.digitala11y.com/composite-role/) |
| calcite-block-section | article |
| Filter | input  |
| [calcite-flow](/src/components/calcite-flow/readme.md) | |
| calcite-flow-item | |
| [calcite-panel](/src/components/calcite-panel/readme.md) | [landmark](https://www.digitala11y.com/landmark-role/) |
| [calcite-pick-list](/src/components/calcite-pick-list/readme.md) | [search](https://www.digitala11y.com/search-role/) when includes Filter |
| calcite-pick-list-group | |
| calcite-pick-list-item | |
| [calcite-shell](/src/components/calcite-shell/readme.md) | [application](https://www.digitala11y.com/application-role/) |
| [calcite-shell-panel](/src/components/calcite-shell-panel/readme.md) | [landmark](https://www.digitala11y.com/landmark-role/) |
| [calcite-tip](/src/components/calcite-tip/readme.md) | article |
| calcite-tip-group | [list](https://www.digitala11y.com/list-role/), [group](https://www.digitala11y.com/group-role/) |
| [calcite-tip-manager](/src/components/calcite-tip-manager/readme.md) | [list](https://www.digitala11y.com/list-role/) |
| [calcite-value-list](/src/components/calcite-value-list/readme.md) | |
| calcite-value-list-item | |

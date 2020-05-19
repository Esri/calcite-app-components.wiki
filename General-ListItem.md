## Proposal
Create a general use ListItem with a structure similar to the header our Panel. PickListItem and ValueListItem can wrap the ListItem, and ListItem can be used for cases like what we need for stuff like [978](https://github.com/Esri/calcite-app-components/issues/978) until we see that become a repeated usage, at which point we consider another wrapper.

### Structure
[ start | main | end ]

main: { textLabel, textDescription }

### Reasoning
PickListItem is being used as a base that ValueListItem wraps. As a result PickListItem currently has properties and functions that are not relevant to it but that are relevant to ValueListItem.

* removable
* disableDeselect
* renderRemoveAction()

Also, the way that icons are set in PickListItem seems convoluted.
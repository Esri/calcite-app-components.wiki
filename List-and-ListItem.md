## List
This component enables finding and selecting one or many items as part of a workflow. The ListItems in the list should update based on the type of selection to be done (direct, single, multiple) without requiring the developer to tell the item to use e.g. a radio or checkbox.

### Has
* ListHeader
  - Heading
  - [ Filter input | null ]
* Content
  - New ListItem action
  - Edit mode toggle
  - ListGroup
    - heading
    - ListItems

### Options
* list style: [ card | compact ]
  - _handled at ListItem level?_
* selectionMode: [ direct | single | multiple ]
* dragAndDropEnabled: BOOL
* editEnabled: BOOL

### States
* isEditing
  - updates ListItems to be in edit mode
* isDragging

## ListItem
The whole thing is a button that results in the primary action. Generally this would be to select and possibly input the thing into some other part of the interface, e.g. selecting fields to show in the Popup.
### Has
* Heading
* Description
* [ Action | graphic | HTML ] Secondary (because Primary is the item itself)

### Options
* item style [ card | compact ]
* dragAndDropEnabled: BOOL
  - when enabled, item shows dnd handle
  - _maybe offer option to override the default handle later?_

### States
* idle
* hover
* current
* selected
  - multi
  - single
* editing
  - disable actions
  - replace end side action with trashcan to allow removing item
* dragging


---
[[/images/List-and-ListItem/List-UI.png]]
[[/images/List-and-ListItem/List-skeleton.png]]
[[/images/List-and-ListItem/ListItem-skeleton.png]]

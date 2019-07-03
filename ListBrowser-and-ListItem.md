## ListBrowser
This component enables finding and selecting one or many items as part of a workflow. The ListItems in the list should update based on the type of selection to be done (direct, single, multiple) without requiring the developer to tell the item to use e.g. a radio or checkbox.

Long term goal would be to build the ItemBrowser and similar workflows using this component.

## ListBrowser Requirements
- show list of things
- single and multiple selection
- reordering (drag and drop)
  - possibly action to send to a specific spot, e.g. move to top/bottom
- enable text filtering (search like)
- enable deleting things from the list?

## ListItem Requirements
- indicate selection
  - allow explicit indicator (check/radio)
  - allow implicit indicator (border)
- display title
- display description (optional)
- secondary affordance
  - action | graphic | HTML
- indicate delete action
- indicate drag functionality

## Not a select
[calcite-components super-select](https://github.com/ArcGIS/calcite-components/issues/61)<br/>
This component would not be tied to a `select` input. While it might update the value of a select, its main goal is to provide a rich but compact browsing experience for adding elements to another list. For instance, adding popup elements during popup configuration or when selecting a field.

Also, unlike a `select`, this component will provide an area for additional information per list item in the form of a description. Developers will also be provided with an area for one of these: icon, graphic, or action. In addition, this list will provide drag-and-drop reordering.

Design hopes include offering more designed list views such as 2-up cards and the like.

### Related example
Here is an example from YouTube Studio beta: [⬇️ DOWNLOAD](/ArcGIS/calcite-app-components/wiki/video/ListBrowser-YouTube-Studio.mp4)

<figure class="video_container">
  <video controls="true" allowfullscreen="true" >
    <source src="/ArcGIS/calcite-app-components/wiki/video/ListBrowser-YouTube-Studio.mp4" type="video/mp4">
  </video>
</figure>


### Has
* Header
  - Heading
  - [ Filter input | null ]
* Content
  - ~New ListItem action~
  - Edit mode toggle
  - ListGroup or multiple Lists
    - heading
    - ListItems

### Options
* list style: [ card | compact ]
* selectionMode: [ single | multiple | toggle ]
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
* selection: [ single | multiple | toggle ]
* dragAndDropEnabled: BOOL
  - when enabled, item shows dnd handle
  - offer option to override the default handle graphic

### States
* idle
* hover
* current
* selected | toggled
* editing
  - disable actions
  - replace end side action with trashcan to allow removing item
* dragging


---
[[/images/List-and-ListItem/List-UI.png]]
[[/images/List-and-ListItem/List-skeleton.png]]
[[/images/List-and-ListItem/ListItem-selection-skeleton.png]]
[[/images/List-and-ListItem/ListItem-config-skeleton.png]]

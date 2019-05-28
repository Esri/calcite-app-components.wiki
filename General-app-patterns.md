## General app pattern and layout

### App framework
Each area of the framework should be used consistently for a certain type of thing.
E.g. app-level actions like “save” or “import” should live in a certain area whereas controls for toggling “widgets” would live elsewhere.
[[/images/00-init.png|alt=main pattern]]


### General to specific
Broadly, the interface is arranged from general to specific.
[[/images/02-general-to-specific.png|alt=general to specific]]

### app ActionBar
This area is for higher-level controls and functions.
Things that are closer to the app or the visualization (map, scene, chart).
[[/images/05-areas.png|alt=areas]]

### content area
This area will normally display the contents of the webmap as well as workflows related to adding or arranging that content. E.g. ordering layers, adding new layers, grouping layers, etc.

The content of this area is driven by the app ActionBar
[[/images/06-content-area.png|alt=content area]]

### contextual area
This area is directly tied to the active thing. The user can access controls like a things settings or related workflow such as filtering.

The content of this area is driven by the contextual ActionBar.
[[/images/07-contextual-area.png|alt=contextual area]]

### contextual ActionBar
Most controls here are related to the “active” thing. In many cases, the thing will be a layer or perhaps a feature. When nothing is active, these controls relate to the map/scene/chart/etc.
[[/images/08-contextual-controls.png|alt=contextual controls]]

### project / webmap controls
Related to actions the user will do on the “project”.
Save, import, open, etc.
[[/images/10-app-controls.png|alt=app controls]]

### content controls
Related to the content of the webmap / project.
Generally, these controls drive the content area.
[[/images/12-content-controls.png|alt=content controls]]

### export / share / “send it out”
Related to taking the project and making a shareable version of it.
[[/images/15-content-controls.png|alt=content controls]]

### active menu
Driven by the “active” thing. By default, this would show attributes, settings, etc. for the webmap / project. When a thing (e.g. a layer) is active, this would show relevant controls for that thing.

Generally, these controls drive the contextual area. Ideally, the same controls would always show and become enabled/disable as is appropriate.
[[/images/20-context-controls.png|alt=contextual controls]]

### widget toggles
User can toggle widgets that show up on top of the view, e.g. Legend, FeatureTable, etc.
[[/images/25-widget-toggles.png|alt=widget toggles]]

### contextual controls
Controls similar to the app controls but closely tied to the “active” thing and/or the current workflow. E.g. undo/redo within Smart Mapping or “save to layer”.
[[/images/30-contextual-controls.png|alt=contextual controls]]

### view controls
Ways to affect the view.
This may include Zoom, “split view”, “chart view”…?
[[/images/35-view-controls.png|alt=view controls]]

### onboarding / help
Access to app-level help. This would activate the TipManager which houses all available Tips for the app.
[[/images/40-onboarding.png|alt=onboarding]]

### preview toggle
Removes most of the interface and allows user an unobstructed view of the vizualization.
[[/images/45-preview-mode.png|alt=preview]]

### App
[[/images/99-AppFrame.png|alt=app]]
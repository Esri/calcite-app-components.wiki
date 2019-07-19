## Stencil Bugs
This page tracks the progress on bug issues this team has opened against Ionic's Stencil.js repository. It also tracks any existing bugs that have an impact on us.

1. Edge WC Polyfill not working - https://github.com/ionic-team/stencil/issues/1686
In Edge, updates to the light dom via JS doesn't properly trigger a new flattened dom rendering.
1. Unit Tests fail with imported Depdendencies - https://github.com/ionic-team/stencil/issues/1669
If a component .tsx file imports a dependency from node_modules, the unit test fails during pre-compilation.
1. Overriding default state in the constructor fails - https://github.com/ionic-team/stencil/issues/1664
If an @State() prop is defined with a default value, any attempt to overwrite that property via assignment operator in the constructor function does not change the value.
1. Jest Setup Script causing test errors. - https://github.com/ionic-team/stencil/issues/1634

| Summary | Link | Description | Status
| --- | ----------- | ---- | --- |
| Edge WC Polyfill not working | https://github.com/ionic-team/stencil/issues/1686 | In Edge, updates to the light dom via JS doesn't properly trigger a new flattened dom rendering. | Open
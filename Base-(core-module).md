This module defines the component framework, with the base common API and implementation. Any application that uses Cardinal Components depends on this module. Its main APIs are:

- `Component`, the base interface that every component must implement ([More Information](Implementing-the-Component-interface))
- `ComponentKey`, the class through which components are retrieved
- `ComponentRegistry`, the interface through which you register `ComponentKey`s ([More Information](Registering-and-using-a-component))
- `SyncedComponent`, the utility interface for synchronizing components ([More Information](Synchronizing-components))
- `ComponentProvider` and `ComponentContainer`, interfaces that can be used to attach components to your own objects, or to interact with components generically

module ref: **cardinal-components-base**
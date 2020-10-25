This module has two purposes, allowing mods to attach components to `BlockEntity` objects and to expose them dynamically through blocks.

## V1/V2 API (legacy)
Blocks implement the `BlockComponentProvider` interface instead of the regular `ComponentProvider`. Custom blocks may re-implement that interface themselves to provide components independently of the presence of a BlockEntity. Usually the block simply proxies its Block Entity, however the Block Entity does not need to implement `BlockComponentProvider` if the block already has a custom implementation. The module also includes [several utility classes](https://github.com/OnyxStudios/Cardinal-Components-API/tree/master/cardinal-components-block/src/main/java/nerdhub/cardinal/components/api/util/sided) to help with providing block components.

Components are entirely compatible with [LibBlockAttributes](https://github.com/AlexIIL/LibBlockAttributes)' attributes.
Since `Component` is an interface, any attribute instance can easily implement it. Conversely, making an `Attribute`
for an existing `Component` should be as simple as calling `Attributes.create(MyComponent.class)`.

*This version of the API does not allow attaching components to existing (eg. vanilla) blocks.*

## V3 API
*This API was added in version 2.5.0 of Cardinal Components (MC 1.16.2).*

### 1. `BlockEntity` Components
Mods can attach components to `BlockEntity` objects like with any other module. However, due to the peculiarities of block components, it is recommended to access those components using one of the `BlockComponents#get` methods instead of the usual `ComponentKey#get(Object)` (see [section 2 below](#2-block-component-access)).

#### Synchronization
BlockEntity components can be automatically synchronized by implementing [`AutoSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/sync/AutoSyncedComponent.java) - more information is available on [the component synchronization page](Synchronizing-components).

#### Ticking
BlockEntity components also support both [server](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/tick/ServerTickingComponent.java) and [client](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/tick/ClientTickingComponent.java) ticking. Components get ticked right after the block entity they are attached to, provided the latter gets ticked through `World#tickBlockEntities`. **This means that only block entities that implement `Tickable` are currently supported.**

### 2. Block Component Access
Despite most blocks not having a corresponding Block Entity, it is often useful to let them provide components (*see cauldrons, composters, multiblocks, etc.*).
However, blocks are different from any other component provider in that they are not **context-free**. Because Block instances are [flyweights](https://en.wikipedia.org/wiki/Flyweight_pattern), they require some additional information such as the world and position at which the block is placed. Additionally, some interfaces (eg. inventories) behave differently based on the side being accessed. This means that the traditional injection and access mechanisms do not translate well to arbitrary blocks.

Querying block components is thus preferably done through the methods in the [`BlockComponents`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/1.16/cardinal-components-block/src/main/java/dev/onyxstudios/cca/api/v3/block/BlockComponents.java) class.
The default behaviour of those methods is to query components on the Block Entity at the block's position, if any is present.

Mods can also register a [`BlockComponentProvider`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/1.16/cardinal-components-block/src/main/java/dev/onyxstudios/cca/api/v3/block/BlockComponentProvider.java) to dynamically provide a component based on the context. When a component is queried through one of the methods linked above, it will pass the context to the relevant provider, which can then return an appropriate component instance. Block components can be based notably on (but not limited to):
- Block States (similarly to the vanilla composter's inventory implementation)
- World data (eg. chunk or world components storing regions)
- Block Entities at other positions (eg. multiblocks where all the data is stored in a single entity)
- The queried side (returning a different component based on the side)

## General Advice
**It is strongly advised to actively invalidate component instances rather than to just stop providing them.** Block lookups are expensive, so some systems may prefer caching components (eg. a pipe could store references to adjacent inventories). If a block stops providing a component for any internal reason (eg. a machine being reconfigured to shut down one side), it should ensure existing component instances cannot have further visible effects.
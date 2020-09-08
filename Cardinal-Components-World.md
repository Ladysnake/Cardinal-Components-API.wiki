This module allows mods to attach components to `World` objects. World components can be automatically synchronized by implementing `SyncedComponent`, most commonly through the `WorldSyncedComponent` helper interface.

## Usage
### Registration
World components are registered by a [`WorldComponentInitializer`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-world/src/main/java/dev/onyxstudios/cca/api/v3/world/WorldComponentInitializer.java), exposed as `cardinal-components-world` in the mod json (more information on the [component registration page](https://github.com/OnyxStudios/Cardinal-Components-API/wiki/Attaching-components#static-registration)). Once a component factory is registered, its associated component will be available on every `World` instance, on both clients and servers.

### Synchronization
World components can be automatically synchronized from the server to the client by implementing [`WorldSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-world/src/main/java/nerdhub/cardinal/components/api/util/sync/WorldSyncedComponent.java) (legacy), or [`AutoSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/AutoSyncedComponent.java) (V3) - more information is available on [the component synchronization page](Synchronizing-components).

### Ticking
World components support both [server](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/ServerTickingComponent.java) and [client](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/ClientTickingComponent.java) ticking. Components get ticked right after everything else in `World#tick`.

## Vanilla Alternative: `PersistentState`
```diff
+ No dependency required
+ Slightly easier to setup (no registration)
- Only exists on `ServerWorld` - cannot be synchronized, requires casting to use
- Must extend the `PersistentState` abstract class
```
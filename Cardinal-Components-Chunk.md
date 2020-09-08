This module allows mods to attach components to Chunk objects. Chunk components can be automatically synchronized by implementing `SyncedComponent`, most commonly through the `ChunkSyncedComponent` helper interface.

## Usage
### Registration
Chunk components are registered by a [`ChunkComponentInitializer`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-chunk/src/main/java/dev/onyxstudios/cca/api/v3/chunk/ChunkComponentInitializer.java), exposed as `cardinal-components-chunk` in the mod json (more information on the [component registration page](https://github.com/OnyxStudios/Cardinal-Components-API/wiki/Attaching-components#static-registration)). Once a component factory is registered, its associated component will be available on every `Chunk` instance, on both clients and servers.

### Synchronization
Chunk components can be automatically synchronized from the server to the client by implementing [`ChunkSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-chunk/src/main/java/nerdhub/cardinal/components/api/util/sync/ChunkSyncedComponent.java) (legacy), or [`AutoSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/AutoSyncedComponent.java) (V3) - more information is available on [the component synchronization page](Synchronizing-components).

### Ticking
Chunk components support [server](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/ServerTickingComponent.java) (not client) ticking. Components get ticked right after the chunk they are attached to.

### `EmptyChunk` guarantees
Empty chunks never expose any components, no matter what was originally attached to them. As such, when chunk components are queried on the client, one should make sure the chunk is loaded, or use `ComponentType#maybeGet` to retrieve a component.

## Vanilla Alternative: Customized `PersistentState`
Instead of components attached to chunks, one can use a `PersistentState` storing a data structure parallel to the actual `Chunk` map (eg. `Map<ChunkPos, MyData>`).

```diff
+ No dependency required
± Does not get unloaded automatically - more memory usage but potentially easier access
- Requires some boilerplate
- Only exists on ServerWorld - cannot be synchronized, requires casting to use, not available from other chunk views
```
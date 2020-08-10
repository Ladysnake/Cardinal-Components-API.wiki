This module allows mods to attach components to Chunk objects. Chunk components can be automatically synchronized by implementing `SyncedComponent`, most commonly through the `ChunkSyncedComponent` helper interface.

## Vanilla Alternative: Customized `PersistentState`
Instead of components attached to chunks, one can use a `PersistentState` storing a data structure parallel to the actual `Chunk` map (eg. `Map<ChunkPos, MyData>`).

```diff
+ No dependency required
± Does not get unloaded automatically - more memory usage but potentially easier access
- Requires some boilerplate
- Only exists on ServerWorld - cannot be synchronized, requires casting to use, not available from other chunk views
```
This module allows mods to attach components to `World` objects. World components can be automatically synchronized by implementing `SyncedComponent`, most commonly through the `WorldSyncedComponent` helper interface.

## Vanilla Alternative: `PersistentState`
```diff
+ No dependency required
- Only exists on `ServerWorld` - cannot be synchronized, requires casting to use
- Must extend the `PersistentState` abstract class
```
This module allows mods to attach components to Entity objects. Entity components can be automatically synchronized by implementing `SyncedComponent`, most commonly through the `EntitySyncedComponent` helper interface. Components can also implement the `PlayerComponent` interface to control how data is copied when a player respawns.

## Vanilla Alternative: Mixins
Instead of components attached to entities, one can use Mixin to implement an interface on the desired entity class and inject into its serialization methods.

```diff
+ No dependency required
- Requires at least as much setup as components
- Less maintainable
- Needs more mixins to handle player respawns
- Needs a lot more mixins to handle synchronization
```
Storing data is all well and good, but sometimes you need clients to be aware of what you put there. Most often it will be for visual effects, although it can be required for various clientside behaviour like player movement.

## Synchronizing a Component

The first step to have your component synchronized, is to implement the [`AutoSyncedComponent`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/AutoSyncedComponent.java) interface.

For example:
```java
// Here, IntComponent is a custom Component specialization
public class SyncedIntComponent implements IntComponent, AutoSyncedComponent {
    private int value;

    // getters, setters, and serialization methods omitted for brevity
}
```
With that, all the data that you save through your serialization methods gets automatically synchronized whenever a player starts tracking the provider to which your component is attached. If your component has its value set during initialization and never changes, this would *technically* be enough. However, most components store *dynamic* values, which means you need to notify players of your changes. For that, all you need to do is call [`ComponentKey#sync`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-base/src/main/java/dev/onyxstudios/cca/api/v3/component/ComponentKey.java#L110) whenever you update your component.

If your component is updated atomically, through a single method, you can add the call to `sync()` in that method (this is the most common strategy):
```java
    private final Object provider;

    public IntComponent(Object provider) {
        this.provider = provider;
    }

    public void setValue(int value) {
        this.value = value;
        MyComponents.MAGIK.sync(this.provider); // assuming MAGIK is the right key for this component
    }
```
However, if your component gets updated *several times per tick*, you should synchronize externally to avoid spamming packets:
```java
FluidComponent component = BikeshedComponents.FLUID.get(provider);
component.setPressure(5);
component.drain(dest, 2);
component.setPressure(0);
BikeshedComponents.FLUID.sync(provider);
```

## Optimizing network usage
Often, only a subset of the full data needs to be synchronized. To avoid unnecessarily bloated packets, you should override the `writeToPacket` and `readFromPacket` methods:
```java
    @Override
    public void writeToPacket(PacketByteBuf buf) {
        buf.writeVarInt(this.value); // only synchronize the information you need!
    }

    @Override
    public void readFromPacket(PacketByteBuf buf) {
        this.value = buf.readVarInt();
    }
```

Let's say your `IntComponent` stores how many spells a player can cast. If you broadcast that information to everyone on a PvP server (without an intended way of visualizing it), not only are you sending lots of unnecessary packets, but someone with a cheat mod could get an unfair advantage. This problem can be solved by overriding the `shouldSyncWith` method:
```java
    @Override
    public void shouldSyncWith(ServerPlayerEntity player) {
        return player == this.provider; // only sync with the provider itself
    }
```

**Remember: any unnecessary information is both a burden on the network, and an opportunity for players to cheat!**
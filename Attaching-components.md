**Previous page:** [Registering and using a component](Registering-and-using-a-component)

## Dynamic Registration
Before version 2.4 of Cardinal Components, the only way of attaching components was using events. When a `ComponentProvider` is constructed, an event is fired with a `ComponentContainer` passed in. Registered callbacks can then add the components they want to the container.

A callback is typically registered as follows:
```java
XComponentCallback.EVENT.register((provider, components) -> components.put(MyComponents.MAGIK, new RandomIntComponent()));
```


## Static Registration
**To use this, your component must first be [adequately registered](https://github.com/OnyxStudios/Cardinal-Components-API/wiki/Registering-and-using-a-component#static-registration).**

Instead of callbacks, static components use component factories that will be used to initialize generated `ComponentContainer` fields.

Those factories are registered through dedicated entrypoints, which are typically implemented as follows:
```java
public final class MyComponents implements XComponentInitializer[, YComponentInitializer...] {
    public static final ComponentKey<IntComponent> MAGIK = ...;

    @Override
    public void registerXComponentFactories(XComponentFactoryRegistry registry) {
        registry.register(MAGIK, XIntComponent::new);
    }
}
```
Where `X` is one of the possible component providers (eg. [`EntityComponentInitializer`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-entity/src/main/java/dev/onyxstudios/cca/api/v3/component/entity/EntityComponentFactoryRegistry.java), [`ItemComponentInitializer`](https://github.com/OnyxStudios/Cardinal-Components-API/blob/master/cardinal-components-item/src/main/java/dev/onyxstudios/cca/api/v3/component/item/ItemComponentFactoryRegistry.java)).

The component registrar should then be added as an [entrypoint](https://fabricmc.net/wiki/documentation:entrypoint) to the `fabric.mod.json` file, with the component module's name as a key. For example:
```json
{
    "schemaVersion": 1,
    "id": "mymod",

    "entrypoints": {
        "cardinal-components-entity": [
            "a.b.c.MyComponents"
        ]
    },

    "custom": {
        "cardinal-components": [
            "mymod:magik"
        ]
    }
}
```

### Component ordering
Components are added to a provider in the order they were registered. This ordering is reflected in (de)serialization, synchronization, and ticking. Currently, **components are initialized all at once**, which means a component cannot reference another component in its constructor (unless the latter is attached to another provider).
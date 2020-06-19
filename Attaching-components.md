## Dynamic Registration
Before version 2.4 of Cardinal Components, the only way of attaching components was using events. When a `ComponentProvider` is constructed, an event is fired with a `ComponentContainer` passed in. Registered callbacks can then add the components they want to the container.

A callback is typically registered as follows:
```java
XComponentCallback.EVENT.register((provider, components) -> components.put(myComponentType, new MyComponent()));
```


## Static Registration
Since 2.4, components can be declared and attached statically through a `StaticComponentInitializer`.
These components will have runtime-generated dedicated fields in the relevant component containers, guaranteeing a `ComponentType#get` performance comparable to direct field access. Instead of callbacks, entrypoints register component factories that will be used to initialize said fields.

Those entrypoints are typically implemented as follows:
```java
public final class MyComponents implements XComponentInitializer[, YComponentInitializer...] {
    public static final ComponentType<MyComponent> MY_COMPONENT = ...;

    @Override
    public void registerXComponentFactories(XComponentFactoryRegistry registry) {
        registry.register(MY_COMPONENT, MyComponent::new);
    }
}
```
Where `X` is one of the possible component providers (eg. `EntityComponentInitializer`, `ItemComponentInitializer`...).

The component registrar should then be added as an entrypoint to the `fabric.mod.json` file, with the component module's name as a key. For example:
```json
{
  "entrypoints": {
    "cardinal-components-entity": [
      "a.b.c.MyComponents"
    ]
  }
}
```
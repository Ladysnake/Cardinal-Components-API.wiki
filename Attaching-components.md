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
public final class TestStaticComponentInitializer implements StaticXComponentInitializer {
    
    @Override
    public Collection<Identifier> getSupportedComponentTypes() {
        return Arrays.asList(new Identifier("mymod:my_component_type"), ...);
    }

    @Override
    public void registerXComponentFactories(XComponentFactoryRegistry registry) {
        registry.register(MyComponent.TYPE, MyComponent::new);
    }
}
```
where `MyComponent.TYPE` is a `ComponentType` initialized with `ComponentRegistry.registerIfAbsent`. The `ComponentType` initialization is purposefully segregated from the initializer class, to avoid registering it before `getSupportedComponentTypes` is called (this would cause a crash due to circular loading).
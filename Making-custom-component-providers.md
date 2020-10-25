Barebones implementation:
```java
public class MyCustomProvider implements ComponentProvider {
  private static final ComponentContainer.Factory<MyCustomProvider> CONTAINER_FACTORY = ComponentContainer.Factory.builder(MyCustomProvider.class)
      .component(KEY1, MyComponent1::new)
      .component(KEY2, MyComponent2::new)
      .build();

  private final ComponentContainer components = CONTAINER_FACTORY.createContainer(this);

  @Override
  public ComponentContainer getComponentContainer() {
    return this.components;
  }
}
```
The argument class passed to `ComponentContainer.Factory` can be anything; in most modules it is the provider itself.
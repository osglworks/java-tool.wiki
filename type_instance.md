### Why tools for Class and instance?

In simple words: I don't like checked exception and I view it as a liability to Java programming. The utilities for Class/Instance creation are built to remove the barrier

### Sample code

Old way

```java
Class<MyClass> clazz;
try {
    clazz = (Class<MyClass>)Class.forName(cname);
} catch (ClassNotFoundException e) {
    // now what?
    throw new RuntimeException(e);
}
// do whatever you want on clazz
```

New way

```java
Class<?> clazz = _.classForName(cname);
```
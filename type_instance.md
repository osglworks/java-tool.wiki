### Why tools for Class and instance?

In simple words: __I don't like checked exception and I see it as a liability to Java programming__. The utilities for Class/Instance creation are built to remove the barrier

### Loading class and creating instances

Old way

```java
Class<MyInterface> clazz;
try {
    clazz = (Class<MyInterface>)Class.forName(cname);
} catch (ClassNotFoundException e) {
    // now what to do except throwing it out?
    throw new RuntimeException(e);
}
MyInterface impl;
try {
    impl = clazz.newInstance();
} catch (InstantiationException e) {
    throw new RuntimeException(e);
} catch (IllegalAccessException e) {
    throw new RuntimeException(e);
}
```

New way

```java
Class<MyInterface> clazz = _.classForName(cname);
MyInterface impl = _.newInstance(clazz);
```


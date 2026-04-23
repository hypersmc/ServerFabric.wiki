# SFabricAPI

`SFabricAPI` is the public integration layer for plugins that want to work with ServerFabric.

It is intended to prevent plugins from depending on:

- raw host HTTP
- proxy internals
- private message formats

## Main entry point

```java
SFabric.isAvailable()
SFabric.get()
```

## Basic usage

```java
import dev.jumpwatch.serverfabric.api.SFabric;
import dev.jumpwatch.serverfabric.api.SFabricAPI;

if (SFabric.isAvailable()) {
    SFabricAPI api = SFabric.get();
}
```

## Current capabilities

- get instances
- get hosts
- get templates
- get instance stats
- create instances
- start / stop / restart / kill instances
- send commands

## Runtime model

- `serverfabricapi` is the compile-time dependency
- `ServerFabricProxy` provides the runtime implementation

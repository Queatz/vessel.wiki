# Scope in Vessel

Vessel supports two types of scopes: dynamic `[]` and static `{}`.  Dynamic scopes can be instantiated (objects, classes) while static scopes are singletons (functions, interfaces).

By default, files represent static scopes in Vessel, however you can load them dynamically.

App.v
```
# Static scope

{
    # Anonymous static scope
}

App {
    # Named Static scope

    :Config # Static variable, same as Config: Config

    run {
        # Scope: App.run
    }
}


```

# Scope Waterfall

App.v
```
system
```

This will trigger a name looking in the following order:

1. File or folder called `system` in the same folder
2. File or folder called `system` in the system vessel include path
3. Package from the Vessel CDN called `system` (which would then be cached locally)
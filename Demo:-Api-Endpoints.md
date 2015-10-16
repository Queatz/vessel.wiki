# The Full Ordeal

App.v
```
MyApi[] start
```

This is the entry point for your web server.  MyApi is resolved via the [Scope Waterfall](Scope Waterfall).

MyApi.v
```
MyApi {
    start {
        # Use reflection to find all Path classes in this folder
    }
}
```

WelcomeController.v
```
# Importing

:vessel.common.web.api.Path

# Classes

WelcomeController Path['/'] {
    get {
        'Welcome!'
    }
}

```
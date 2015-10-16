## Injection Context

Vessel supports two types of injections: Runtime (dynamic) and Compiletime (static).


It's usually useful to set up an injection context first, which can simply be a file.

**ProdContext.v**
```
service: MyService[]
```

## Runtime (Dynamic)

```
Controller [
    service Service
] {
    run {
        service do 'something'
    }
}

Controller[ProdContext.service] run

```

## Compiletime (Static)

```
Controller {
    :service Service

    run {
        service do 'something'
    }
}

Controller{ProdContext.service} run
```
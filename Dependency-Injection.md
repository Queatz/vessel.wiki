## Injection Context

Vessel supports two types of injections: Object injections (dynamic runtime) and Scope injections (static compiletime).

It's usually useful to set up an injection context first, which can simply be a file.

**ProdContext.v**
```
service: MyService[]
```

## Object Injection (Dynamic)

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

## Scope Injection (Static)

```
Controller {
    :service Service

    run {
        service do 'something'
    }
}

Controller{ProdContext.service} run
```
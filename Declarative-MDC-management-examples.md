MDC - Mapped Diagnostic Context

Key/value pair defined by annotation automatically cleared after exit from the method.<br>
`global` MDC is available within [`ThreadLocal`](https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html) scope.<br>
`value` attribute can contain SpEL expression and invoke static methods or beans by id from the application context.<br>
> Note: MDC is level-insensitive and printed every time.<br>
> Note: MDC does not guarantee order of elements when printing.

### Content

* [Common usage](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#common-usage)
* [MDC defined by argument](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#mdc-defined-by-argument)
* [MDC defined by default](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#mdc-defined-by-default)

### Common usage
Before method execution beginning, [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) annotations will be processed first and after ending cleared last.<br>
So annotations [`@Log`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) / [`@Log.in`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) / [`@Log.out`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) of the same method will be processed *inside* [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) processing.
```java
@Log
void outer() {
    self.mdc();
}

@Mdc(key = "static", value = "string")
@Mdc(key = "sum", value = "1 + 1", global = true)
@Mdc(key = "beanReference", value = "@jacksonPrinter.print(new ru.tinkoff.eclair.example.Dto())")
@Mdc(key = "staticMethod", value = "T(java.util.UUID).randomUUID()")
@Log
void mdc() {
    self.inner();
}

@Log.in
void inner() {
}
```
#### Log sample
```
DEBUG [] r.t.eclair.example.Example.outer >
DEBUG [beanReference={"i":0,"s":null}, sum=2, static=string, staticMethod=01234567-89ab-cdef-ghij-klmnopqrstuv] r.t.eclair.example.Example.mdc >
DEBUG [beanReference={"i":0,"s":null}, sum=2, static=string, staticMethod=01234567-89ab-cdef-ghij-klmnopqrstuv] r.t.eclair.example.Example.inner >
DEBUG [beanReference={"i":0,"s":null}, sum=2, static=string, staticMethod=01234567-89ab-cdef-ghij-klmnopqrstuv] r.t.eclair.example.Example.mdc <
DEBUG [sum=2] r.t.eclair.example.Example.outer <
```

### MDC defined by argument
MDC can get access to annotated parameter value with SpEL as root object of evaluation context.
```java
@Log.in
void mdcByArgument(@Mdc(key = "dto", value = "#this")
                   @Mdc(key = "length", value = "s.length()") Dto dto) {
}
```
#### Log sample
```
DEBUG [length=8, dto=Dto{i=12, s='password'}] r.t.e.example.Example.mdcByArgument > dto=Dto{i=12, s='password'}
```

### MDC defined by default
If `key` or `value` of [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) annotation is empty, it will be synthesized by code meta-data:<br>
* if [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) defined above the method with empty `value`, each method's parameter will be saved as MDC entry
* if [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) defined above the parameter:
    * empty `key` will be replaced by annotated parameter name
    * empty `value` will be replaced by annotated parameter value
```java
@Mdc
@Log.in
void mdcByDefault(String first, Double second) {
}
```
#### Log sample
```
DEBUG [first=content, second=3.141592653589793] r.t.e.example.Example.mdcByDefault > first="content", second=3.141592653589793
```
> It is not always possible to obtain information about parameter names at runtime.<br>
In that case, MDC keys will contain method name and parameter index.
```
DEBUG [mdcByDefault[0]=content, mdcByDefault[1]=3.141592653589793] r.t.e.example.Example.mdcByDefault > first="content", second=3.141592653589793
```
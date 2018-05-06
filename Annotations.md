Eclair logs annotated [`Method`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)s and [`Parameter`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Parameter.html)s only.<br>
Implementation is based on standard Spring proxying with all its consequences and limitations.

## [`@Log`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java)

Annotated [`Method`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) is able to log beginning and ending (except the emergency ending) of execution.<br>
Works the same as both [`@Log.in`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) and [`@Log.out`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) annotations with all matching attribute values.<br>
*Note: emergency ending of the method execution should be specified separately by [`@Log.error`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) annotation.*

Can be defined on [`Parameter`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Parameter.html) and specify logging settings for it.

Should have unique `logger` value per annotated element.<br>
[`Parameter`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Parameter.html)-level annotation has higher priority settings than [`Method`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)-level with same `logger` value.

 Attribute  | Description
:-----------|:------------
`level`     | Expected level to log beginning and ending of method execution.
`ifEnabled` | Enables logging with `level` only if specified here level is enabled for the current `logger` too.<br> Ignored by default.
`verbose`   | If specified log-level is enabled for the current `logger` activates detailed logging.<br> For annotated [`Method`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html) verbose log includes argument/return values.<br>For annotated [`Parameter`](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Parameter.html) verbose log includes argument name.<br> *Note: it is assumed that `OFF` deactivates verbose logging of annotated element for any level.*
`printer`   | Determines [`Printer`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/printer/Printer.java) implementation by specified bean name (or alias).<br> The printer will be used to convert argument/return values from raw type to [`String`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html).<br> *Note: if not specified highest priority compatible printer or [`PrinterResolver#defaultPrinter`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/printer/resolver/PrinterResolver.java) will be used.*
`logger`    | Determines [`EclairLogger`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/logger/EclairLogger.java) implementation by specified bean name (or alias) which should process this annotation.<br> *Note: if not specified single candidate or `Primary` bean will be used for processing.*

> See also [`@Log.in`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java), [`@Log.out`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) and [`@Log.error`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) annotations and their specific attributes

## [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java)

Defines MDC (Mapped Diagnostic Context) entry. MDC is level-insensitive.<br>
Before method execution beginning, [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) will be processed first and after ending cleared last.<br>
So annotations [`@Log`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) / [`@Log.in`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) / [`@Log.out`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) of the same method will be processed *inside* [`@Mdc`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Mdc.java) processing.

 Attribute | Description
:----------|:------------
`key`      | Key of the MDC entry.<br> If empty, it will be synthesized by code meta-data: annotated method or parameter name.<br> *Note: It is not always possible to obtain information about parameter names at runtime.<br> In that case, MDC keys will contain method name and parameter index.*
`value`    | Value of the MDC entry.<br> Can contain SpEL (Spring Expression Language) and invoke static methods or beans by id from the `ApplicationContext`.<br> If empty, it will be synthesized by code meta-data: annotated parameter value (or each parameter of annotated method).
`global`   | Key/value pair defined by this annotation automatically cleared after exit from the method by default.<br> `global` MDC is available within [`ThreadLocal`](https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html) scope.
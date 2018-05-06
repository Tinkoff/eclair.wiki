Inject [`ManualLogger`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/logger/ManualLogger.java) implementation for manual logging.<br>
> If execution time is important to you, manual logging with [`ManualLogger`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/logger/ManualLogger.java) is not recommended.

### Content

* [Manual](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples#manual)
* [Manual level control](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples#manual-level-control)

### Manual
Expensive calculations may be wrapped into [`Supplier`](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html) for lazy initialization.
```java
@Autowired
private ManualLogger logger;

@Log
void manual() {
    logger.info("Eager logging: {}", Math.PI);
    logger.debug("Lazy logging: {}", (Supplier) () -> Math.PI);
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.eclair.example.Example.manual >`<br>`INFO  [] r.t.eclair.example.Example.manual - Eager logging: 3.141592653589793`<br>`DEBUG [] r.t.eclair.example.Example.manual - Lazy logging: 3.141592653589793`<br>`DEBUG [] r.t.eclair.example.Example.manual <`
 `INFO`             | `INFO  [] r.t.eclair.example.Example.manual - Eager logging: 3.141592653589793`
 `WARN` .. `OFF`    | -

### Manual level control
Complete example of manual logging with different level settings.
```java
@Autowired
private ManualLogger logger;

@Log
void manualLevel() {
    // log ERROR
    logger.error("ERROR");
    logger.errorIfWarnEnabled("ERROR if WARN enabled");
    logger.errorIfInfoEnabled("ERROR if INFO enabled");
    logger.errorIfDebugEnabled("ERROR if DEBUG enabled");
    logger.errorIfTraceEnabled("ERROR if TRACE enabled");
    // log WARN
    logger.warn("WARN");
    logger.warnIfInfoEnabled("WARN if INFO enabled");
    logger.warnIfDebugEnabled("WARN if DEBUG enabled");
    logger.warnIfTraceEnabled("WARN if TRACE enabled");
    // log INFO
    logger.info("INFO");
    logger.infoIfDebugEnabled("INFO if DEBUG enabled");
    logger.infoIfTraceEnabled("INFO if TRACE enabled");
    // log DEBUG
    logger.debug("DEBUG");
    logger.debugIfTraceEnabled("DEBUG if TRACE enabled");
    // log TRACE
    logger.trace("TRACE");
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE`            | `DEBUG [] r.t.e.example.Example.manualLevel >`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if WARN enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if INFO enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if DEBUG enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if TRACE enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if INFO enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if DEBUG enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if TRACE enabled`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO if DEBUG enabled`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO if TRACE enabled`<br>`DEBUG [] r.t.e.example.Example.manualLevel - DEBUG`<br>`DEBUG [] r.t.e.example.Example.manualLevel - DEBUG if TRACE enabled`<br>`TRACE [] r.t.e.example.Example.manualLevel - TRACE`<br>`DEBUG [] r.t.e.example.Example.manualLevel <`
 `DEBUG`            | `DEBUG [] r.t.e.example.Example.manualLevel >`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if WARN enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if INFO enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if DEBUG enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if INFO enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if DEBUG enabled`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO if DEBUG enabled`<br>`DEBUG [] r.t.e.example.Example.manualLevel - DEBUG`<br>`DEBUG [] r.t.e.example.Example.manualLevel <`
 `INFO`             | `ERROR [] r.t.e.example.Example.manualLevel - ERROR`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if WARN enabled`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if INFO enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN if INFO enabled`<br>`INFO  [] r.t.e.example.Example.manualLevel - INFO`
 `WARN`             | `ERROR [] r.t.e.example.Example.manualLevel - ERROR`<br>`ERROR [] r.t.e.example.Example.manualLevel - ERROR if WARN enabled`<br>`WARN  [] r.t.e.example.Example.manualLevel - WARN`
 `ERROR` `FATAL`    | `ERROR [] r.t.e.example.Example.manualLevel - ERROR`
 `OFF`              | -
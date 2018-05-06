The left table column shows the configured available logging level for the current method.<br>
The right column shows a log sample or the specified level.

### Content

* [Simplest](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#simplest)
* [With thrown exception](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#with-thrown-exception)
* [Explicit `INFO` level](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#explicit-info-level)
* [Log as `INFO` if enabled `DEBUG` level](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#log-as-info-if-enabled-debug-level)
* [Influence of configured level to verbosity](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#influence-of-configured-level-to-verbosity)
* [Verbosity disabled](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#verbosity-disabled)
* [Try to print arguments by `JacksonPrinter` as `JSON`](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#try-to-print-arguments-by-jacksonprinter-as-json)
* [Try to print arguments by `Jaxb2Printer` as `XML`](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#try-to-print-arguments-by-jaxb2printer-as-xml)
* [Separate `in` and `out` events](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#separate-in-and-out-events)
* [Error](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#error)
* [Warning on `DEBUG`](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#warning-on-debug)
* [Filter errors by type](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#filter-errors-by-type)
* [The most specific error type](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#the-most-specific-error-type)
* [Log annotated argument only](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#log-annotated-argument-only)
* [Specific printer for each argument](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#specific-printer-for-each-argument)
* [Configured parameter levels](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#configured-parameter-levels)
* [Mix](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#mix)
* [Meta-annotation possibilities](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#meta-annotation-possibilities)
* [Multiple loggers in application](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples#multiple-loggers-in-application)

### Simplest
`DEBUG` level by default.
```java
@Log
void simple() {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.eclair.example.Example.simple >`<br>`DEBUG [] r.t.eclair.example.Example.simple <`
 `INFO` .. `OFF`    | -

### With thrown exception
```java
@Log
void simpleError() {
    throw new RuntimeException();
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.e.example.Example.simpleError >`<br>`DEBUG [] r.t.e.example.Example.simpleError !`
 `INFO` .. `OFF`    | -

### Explicit `INFO` level
```java
@Log(INFO)
void level() {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` .. `INFO`  | `INFO  [] r.t.eclair.example.Example.level >`<br>`INFO  [] r.t.eclair.example.Example.level <`
 `WARN` .. `OFF`    | -

### Log as `INFO` if enabled `DEBUG` level
```java
@Log(level = INFO, ifEnabled = DEBUG)
void ifEnabled() {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `INFO  [] r.t.e.example.Example.ifEnabled >`<br>`INFO  [] r.t.e.example.Example.ifEnabled <`
 `INFO` .. `OFF`    | -

### Influence of configured level to verbosity
```java
@Log(INFO)
boolean verbose(String s, Integer i, Double d) {
    return false;
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `INFO  [] r.t.eclair.example.Example.verbose > s="s", i=4, d=5.6`<br>`INFO  [] r.t.eclair.example.Example.verbose < false`
 `INFO`             | `INFO  [] r.t.eclair.example.Example.verbose >`<br>`INFO  [] r.t.eclair.example.Example.verbose <`
 `WARN` .. `OFF`    | -

### Verbosity disabled
Arguments and return value are not printed for any level.
```java
@Log(verbose = OFF)
boolean verboseDisabled(String s, Integer i, Double d) {
    return false;
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.e.e.Example.verboseDisabled >`<br>`DEBUG [] r.t.e.e.Example.verboseDisabled <`
 `INFO` .. `OFF`    | -

### Try to print arguments by [`JacksonPrinter`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/printer/JacksonPrinter.java) as `JSON`
You can specify printer's bean name or alias. Arguments and return values will be serialized with `#toString()` invocation by default. 
```java
@Log(printer = "jacksonPrinter")
void json(Dto dto, Integer i) {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.eclair.example.Example.json > dto={"i":2,"s":"r"}, i=8`<br>`DEBUG [] r.t.eclair.example.Example.json <`
 `INFO` .. `OFF`    | -

### Try to print arguments by [`Jaxb2Printer`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/printer/Jaxb2Printer.java) as `XML`
You can specify printer's bean name or alias.
```java
@Log(printer = "jaxb2Printer")
void verboseXml(Dto dto, Integer i) {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.eclair.example.Example.xml > dto=<dto><i>4</i><s>k</s></dto>, i=7`<br>`DEBUG [] r.t.eclair.example.Example.xml <`
 `INFO` .. `OFF`    | -

### Separate `in` and `out` events 
Logging of `in` and `out` events can be declared separately with own settings.
```java
@Log.in(INFO)
@Log.out(TRACE)
void inOut(Dto dto, String s, Integer i) {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE`            | `INFO  [] r.t.eclair.example.Example.inOut > dto=Dto{i=3, s='m'}, s="s", i=3`<br>`TRACE [] r.t.eclair.example.Example.inOut <`
 `DEBUG`            | `INFO  [] r.t.eclair.example.Example.inOut > dto=Dto{i=3, s='m'}, s="s", i=3`
 `INFO`             | `INFO  [] r.t.eclair.example.Example.inOut >`
 `WARN` .. `OFF`    | -

### Error
Errors logged on `ERROR` level by default. So it is visible for all levels except `OFF`. 
```java
@Log.error
void error() {
    throw new RuntimeException("Something strange happened");
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` .. `FATAL` | `ERROR [] r.t.eclair.example.Example.error ! java.lang.RuntimeException: Something strange happened`<br>`java.lang.RuntimeException: Something strange happened`<br>`	at ru.tinkoff.eclair.example.Example.error(Example.java:0)`<br>..
 `OFF`              | -

### Warning on `DEBUG`
You may want to log minor error, if `DEBUG` level enabled. 
```java
@Log.error(level = WARN, ifEnabled = DEBUG)
void warningOnDebug() {
    throw new RuntimeException("Something strange happened, but it doesn't matter");
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `WARN  [] r.t.e.e.Example.warningOnDebug ! java.lang.RuntimeException: Something strange happened, but it doesn't matter`<br>`java.lang.RuntimeException: Something strange happened, but it doesn't matter`<br>`	at ru.tinkoff.eclair.example.Example.warningOnDebug(Example.java:0)`<br>..
 `INFO` .. `OFF`    | -

### Filter errors by type
Errors can be filtered multiple times by `ofType` and `exclude` attributes.<br>
By default `ofType` contains [`Throwable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html) and includes all subtypes.<br>
If the thrown exception matches any of [`@Log.error`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/annotation/Log.java) filters it will be logged according to the settings of the corresponding annotation.
#### Annotated method
```java
@Log.error(level = WARN, ofType = {NullPointerException.class, IndexOutOfBoundsException.class})
@Log.error(exclude = Error.class)
void filterErrors(Throwable throwable) throws Throwable {
    throw throwable;
}
```
#### Invocation statement
```java
filterErrors(new NullPointerException());
filterErrors(new Exception());
filterErrors(new Error());
```
#### Result log
 Enabled level      | Log sample
--------------------|------------
 `TRACE` .. `WARN`  | `WARN  [] r.t.e.example.Example.filterErrors ! java.lang.NullPointerException`<br>`java.lang.NullPointerException: null`<br>`	at ru.tinkoff.eclair.example.ExampleTest.filterErrors(ExampleTest.java:0)`<br>..<br>`ERROR [] r.t.e.example.Example.filterErrors ! java.lang.Exception`<br>`java.lang.Exception: null`<br>`	at ru.tinkoff.eclair.example.ExampleTest.filterErrors(ExampleTest.java:0)`<br>..
 `ERROR` `FATAL`    | `ERROR [] r.t.e.example.Example.filterErrors ! java.lang.Exception`<br>`java.lang.Exception: null`<br>`	at ru.tinkoff.eclair.example.ExampleTest.filterErrors(ExampleTest.java:0)`<br>..
 `OFF`              | -

### The most specific error type
If thrown exception matches to several filters, the most specific parent type will be used.<br>
[`IllegalArgumentException`](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) is child of [`Exception`](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html) and [`RuntimeException`](https://docs.oracle.com/javase/8/docs/api/java/lang/RuntimeException.html) too, but [`RuntimeException`](https://docs.oracle.com/javase/8/docs/api/java/lang/RuntimeException.html) is more specific, so [`IllegalArgumentException`](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) logged with `WARN` level. 
```java
@Log.error(level = ERROR, ofType = Exception.class)
@Log.error(level = WARN, ofType = RuntimeException.class)
void mostSpecific() {
    throw new IllegalArgumentException();
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` .. `WARN`  | `WARN  [] r.t.e.example.Example.mostSpecific ! java.lang.IllegalArgumentException`<br>`java.lang.IllegalArgumentException: null`<br>`	at ru.tinkoff.eclair.example.Example.mostSpecific(Example.java:0)`<br>..
 `ERROR` .. `OFF`   | -

### Log annotated argument only
> Note: If method is not annotated, log string will have the highest level among annotated parameters.<br>
> Note: Parameter name printed for `TRACE` and `DEBUG` levels by default.
```java
void parameter(@Log(INFO) Dto dto, String s, Integer i) {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `INFO  [] r.t.e.example.Example.parameter > dto=Dto{i=0, s='u'}`
 `INFO`             | `INFO  [] r.t.e.example.Example.parameter > Dto{i=0, s='u'}`
 `WARN` .. `OFF`    | -

### Specific printer for each argument
Printer can has pre- and post-processors for manipulating with data before / after serialization.<br>
For example `maskJaxb2Printer` is configured with [`XPathMasker`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/printer/processor/XPathMasker.java) post-processor, so all elements matched `//s` expression masked by `********`.
```java
@Log.out(printer = "maskJaxb2Printer")
Dto printers(@Log(printer = "maskJaxb2Printer") Dto xml,
             @Log(printer = "jacksonPrinter") Dto json,
             Integer i) {
    return xml;
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE` `DEBUG`    | `DEBUG [] r.t.eclair.example.Example.printers > xml=<dto><i>5</i><s>********</s></dto>, json={"i":5,"s":"password"}`<br>`DEBUG [] r.t.eclair.example.Example.printers < <dto><i>5</i><s>********</s></dto>`
 `INFO` .. `OFF`    | -

### Configured parameter levels
```java
@Log.in(INFO)
void parameterLevels(@Log(INFO) Double d,
                     @Log(DEBUG) String s,
                     @Log(TRACE) Integer i) {
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE`            | `INFO  [] r.t.e.e.Example.parameterLevels > d=9.4, s="v", i=7`
 `DEBUG`            | `INFO  [] r.t.e.e.Example.parameterLevels > d=9.4, s="v"`
 `INFO`             | `INFO  [] r.t.e.e.Example.parameterLevels > 9.4`
 `WARN` .. `OFF`    | -

### Mix
```java
@Log.in(INFO)
@Log.out(level = TRACE, verbose = TRACE)
@Log.error(level = WARN, ofType = RuntimeException.class, exclude = NullPointerException.class)
@Log.error(level = ERROR, ofType = {Error.class, Exception.class})
Dto mix(@Log(printer = "jaxb2Printer") Dto xml,
        @Log(ifEnabled = TRACE, printer = "jacksonPrinter") Dto json,
        Integer i) {
    throw new IllegalArgumentException("Something strange happened");
}
```
 Enabled level      | Log sample
--------------------|------------
 `TRACE`            | `INFO  [] r.t.eclair.example.Example.mix > xml=<dto><i>5</i><s>a</s></dto>, json={"i":7,"s":"b"}, i=1`<br>`WARN  [] r.t.eclair.example.Example.mix ! java.lang.IllegalArgumentException: Something strange happened`<br>`java.lang.IllegalArgumentException: Something strange happened`<br>`	at ru.tinkoff.eclair.example.Example.mix(Example.java:0)`<br>..
 `DEBUG`            | `INFO  [] r.t.eclair.example.Example.mix > xml=<dto><i>5</i><s>a</s></dto>, i=1`<br>`WARN  [] r.t.eclair.example.Example.mix ! java.lang.IllegalArgumentException: Something strange happened`<br>`java.lang.IllegalArgumentException: Something strange happened`<br>`	at ru.tinkoff.eclair.example.Example.mix(Example.java:0)`<br>..
 `INFO`             | `INFO  [] r.t.eclair.example.Example.mix >`<br>`WARN  [] r.t.eclair.example.Example.mix ! java.lang.IllegalArgumentException: Something strange happened`<br>`java.lang.IllegalArgumentException: Something strange happened`<br>`	at ru.tinkoff.eclair.example.Example.mix(Example.java:0)`<br>..
 `WARN`             | `WARN  [] r.t.eclair.example.Example.mix ! java.lang.IllegalArgumentException: Something strange happened`<br>`java.lang.IllegalArgumentException: Something strange happened`<br>`	at ru.tinkoff.eclair.example.Example.mix(Example.java:0)`<br>..
 `ERROR` .. `OFF`   | -

### Meta-annotation possibilities
You can define your own custom annotation to combine several Eclair annotations to one.
```java
@Target({ElementType.METHOD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Log(level = INFO, printer = "jaxb2Printer")
@Log.error(ofType = RuntimeException.class)
@interface Audit {
}
```
So, if annotation above defined the following examples work absolutely identical.
```java
@Log(level = INFO, printer = "jaxb2Printer")
@Log.error(ofType = RuntimeException.class)
void listing() {
}

@Audit
void meta() {
}
```

### Multiple loggers in application
You can have several [`EclairLogger`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/logger/EclairLogger.java) implementations in your application context.<br>
This can be useful for logging various slices of information to different targets.
> If `logger` attribute not defined, single candidate or `@Primary` bean will be used.
```java
@Log
@Log(logger = "auditLogger")
void twoLoggers() {
}
```
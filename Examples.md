The examples assume that you are using a standard [`SimpleLogger`](https://github.com/TinkoffCreditSystems/eclair/blob/master/eclair-core/src/main/java/ru/tinkoff/eclair/logger/SimpleLogger.java) and that you have the following configuration property:
```yaml
logging.pattern.console: %d{yyyy-MM-dd HH:mm:ss.SSS UTC} [%thread] %-5level [%X] %logger{35} %msg%n
```
All available log levels in order from the most common `TRACE` to the rarest `OFF`:
 * `OFF` deactivates logging completely
 * `ERROR` and `FATAL` are identical (`ERROR` is used everywhere)
```
TRACE > DEBUG > INFO > WARN > ERROR = FATAL > OFF
```
> Used Spring Boot log levels enum: `org.springframework.boot.logging.LogLevel`

### Content

* [Declarative logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples)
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
* [Declarative MDC management](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples)
  * [Common usage](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#common-usage)
  * [MDC defined by argument](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#mdc-defined-by-argument)
  * [MDC defined by default](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples#mdc-defined-by-default)
* [Manual logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples)
  * [Manual](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples#manual)
  * [Manual level control](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples#manual-level-control)
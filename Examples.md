## Usage examples
The examples assume that you are using a standard `SimpleLogger` and that you have the following configuration property:
```yaml
logging.pattern.console: '%-5level [%X] %logger{35} %msg%n'
```
All available log levels in order from the most common `TRACE` to the rarest `OFF`:
 * `OFF` deactivates logging completely
 * `ERROR` and `FATAL` are identical (`ERROR` is used everywhere)
```
TRACE > DEBUG > INFO > WARN > ERROR = FATAL > OFF
```

## Content

* [Declarative logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples)
* [Declarative MDC management](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples)
* [Manual logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples)
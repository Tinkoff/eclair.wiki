Eclair - Java Spring library for AOP logging.

Provides annotations for declarative logging of annotated method execution.
Includes abstractions for annotations processing, simple implementation and Spring Boot starter with auto-configuration.

## Content

* [Features](https://github.com/TinkoffCreditSystems/eclair/wiki/Features)
* [Annotations](https://github.com/TinkoffCreditSystems/eclair/wiki/Annotations)
* [Examples](https://github.com/TinkoffCreditSystems/eclair/wiki/Examples)
  * [Declarative logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples)
  * [Declarative MDC management](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples)
  * [Manual logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples)

## Getting started

> Eclair compatible with Java 8, Spring Boot 1.5.0+.

Add this to your POM:
```xml
<dependency>
    <groupId>ru.tinkoff</groupId>
    <artifactId>eclair-spring-boot-starter</artifactId>
    <version>0.8.3</version>
</dependency>
```

## Release History

07.05.2018 - `0.8.3` Corrected optional classes usage in auto-configuration<br>
06.05.2018 - `0.8.2` Published on Maven Central Repository<br>
25.04.2018 - `0.8.1` Removed Lombok dependency<br>
24.04.2018 - `0.8.0` Basic features
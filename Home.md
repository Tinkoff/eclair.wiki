Eclair - Java Spring library for AOP logging.

Provides annotations for declarative logging of annotated method execution.
Includes abstractions for annotations processing, simple implementation and Spring Boot starter with auto-configuration.

## Content

* [Examples](https://github.com/TinkoffCreditSystems/eclair/wiki/Examples)
  * [Declarative logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-logging-examples)
  * [Declarative MDC management](https://github.com/TinkoffCreditSystems/eclair/wiki/Declarative-MDC-management-examples)
  * [Manual logging](https://github.com/TinkoffCreditSystems/eclair/wiki/Manual-logging-examples)

## Features

* events logging detected by Spring AOP: *beginning*, *ending* or *emergency ending* of method execution
* flexible filtering `Throwable` types for logging
* configurable verbosity based on the enabled log level
* pre-defined printers to log arguments or method return value in different formats:
    * `JSON` (by Jackson)
    * `XML` (by JAXB)
* declarative defining (with *SpEL*) and erasing of *Mapped Diagnostic Context* (MDC) based on scopes
* multiple logger definition
* annotations validation during application context start
* ability to use meta-annotations (applied to other annotations) and annotated method overriding
* manual logging with invoker class detection is also available

## Getting started
Add this to your POM.
```xml
<dependency>
    <groupId>ru.tinkoff</groupId>
    <artifactId>eclair-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```
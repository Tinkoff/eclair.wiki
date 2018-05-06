* events logging detected by Spring AOP: *beginning*, *ending* or *emergency ending* of method execution
* flexible filtering [`Throwable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html) types for logging
* configurable verbosity based on the enabled log level
* pre-defined printers to log arguments or method return value in different formats:
    * `JSON` (by Jackson)
    * `XML` (by JAXB)
* declarative defining (with *SpEL*) and erasing of *Mapped Diagnostic Context* (MDC) based on scopes
* multiple logger definition
* annotations validation during application context start
* ability to use meta-annotations (applied to other annotations) and annotated method overriding
* manual logging with invoker class detection is also available
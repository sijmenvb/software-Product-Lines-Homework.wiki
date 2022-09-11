# Setup

## Dependency

Add Log4j dependency to _pom.xml_. Dependency _log4j_ is logger dependency, and _commons_ is used for getting the stack trace of the errors to log it.
```XML
<dependency>
    <groupId>log4j</groupId>
    <artifactId>log4j</artifactId>
    <version>1.2.17</version>
</dependency>
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.12.0</version>
</dependency>
```

## Properties/configuration file

Add new directory _resource_ to _src_ directory, and in the _resource_ directory create the file with the file name _log4j.properties_. This file is used to configure the logger. The level of the messages logged is specified and _log4j_ uses the following levels: ALL < DEBUG < INFO < WARN < ERROR < FATAL < OFF. The logger in the example below is set to create a new log file every day (current day - _server.log_, previous log files contain date). The log appears in the specified _log4j_ directory that is located in application directory. 

```XML
# Define the layout for file appender. Code example: https://examples.javacodegeeks.com/enterprise-java/log4j/log4j-rolling-daily-file-example/
log4j.rootLogger=DEBUG, RollingAppender
log4j.appender.RollingAppender=org.apache.log4j.DailyRollingFileAppender
log4j.appender.RollingAppender.File=log4j/server.log
log4j.appender.RollingAppender.DatePattern='.'yyyy-MM-dd
log4j.appender.RollingAppender.layout=org.apache.log4j.PatternLayout
log4j.appender.RollingAppender.layout.ConversionPattern=[%p] %d %c %M - %m%n
```

# Usage

The file where logger is used should contain the following import and the static logger. Then the logger is called as shown.

```JAVA
import org.apache.log4j.Logger;
...
public class Main {	
    static Logger log = Logger.getLogger(Main.class.getName()); 
    public static void main(String args[]) {
        ...
        log.debug("Here comes the logger message of debug level!");
        log.error("Here comes the logger message of error level!");
```


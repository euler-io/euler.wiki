Dependency
==========
Add the euler-config dependency to your project. It is available at the maven central: [![Maven Central](https://img.shields.io/maven-central/v/com.github.euler-io/euler-core.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22com.github.euler-io%22%20AND%20a:%22euler-core%22).

Maven example:
```xml
<dependency>
    <groupId>com.github.euler-io</groupId>
    <artifactId>euler-config</artifactId>
    <version>${euler.version}</version>
</dependency>
```

Implementation
==============

Task Converter
--------------

```java
...
import com.github.euler.configuration.AbstractTaskConfigConverter;
...

public class ObjectOrientedStyleSampleTaskConfigConverter extends AbstractTaskConfigConverter {

    @Override
    public String type() {
        return "oo-style-sample-task";
    }

    @Override
    public Task convert(Config config, ConfigContext ctx, TypesConfigConverter typeConfigConverter, TasksConfigConverter tasksConfigConverter) {
        String taskName = config.getString("name");
        return new OOTask(taskName);
    }

}

```
A useful example is [MimeTypeDetectTaskConfigConverter](https://github.com/euler-io/euler/blob/master/euler-tika/src/main/java/com/github/euler/tika/MimeTypeDetectTaskConfigConverter.java).

Type Converter
--------------

```java
public class ObjectOrientedStyleSampleTypeConfigConverter implements TypeConfigConverter<Object> {

    @Override
    public String type() {
        return "source";
    }

    @Override
    public String configType() {
        return "sample-source";
    }

    @Override
    public Object convert(Config config, ConfigContext configContext, TypesConfigConverter typeConfigConverter) {
        return "some-configurable-object";
    }

}
```

A useful example is [FileStreamFactoryConfigConverter](https://github.com/euler-io/euler/blob/master/euler-file/src/main/java/com/github/euler/file/FileStreamFactoryConfigConverter.java).

Path Converter
--------------

```java
public class ObjectOrientedStyleContextConfigConverter implements ContextConfigConverter {

    @Override
    public String path() {
        return "sample-path";
    }

    @Override
    public ConfigContext convert(ConfigValue value, ConfigContext configContext, TypesConfigConverter typesConfigConverter) {
        Builder builder = ConfigContext.builder();
        builder.put("some", "context");
        return builder.build();
    }

}
```

A useful example [SourceConfigConverter](https://github.com/euler-io/euler/blob/master/euler-config/src/main/java/com/github/euler/configuration/SourceConfigConverter.java).

Extension
---------

```java
public class EulerSampleExtension implements EulerExtension {

    @Override
    public String getDescription() {
        return "Sample Euler Extension";
    }

    @Override
    public List<TaskConfigConverter> taskConverters() {
        return Arrays.asList(new ObjectOrientedStyleSampleTaskConfigConverter());
    }

    @Override
    public List<TypeConfigConverter<?>> typeConverters() {
        return Arrays.asList(new ObjectOrientedStyleSampleTypeConfigConverter());
    }

    @Override
    public List<ContextConfigConverter> pathConverters() {
        return Arrays.asList(new ObjectOrientedStyleContextConfigConverter());
    }

}
```
A useful example is [FileExtension](https://github.com/euler-io/euler/blob/master/euler-file/src/main/java/com/github/euler/file/FileExtension.java).

This class must be registered as a [service provider](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html).

Samples
=======
All code here is extracted from [the samples module](https://github.com/euler-io/euler/blob/master/euler-sample/src/main/java/com/github/euler/sample/).
Dependency
==========
Add the euler-core dependency to your project. It is available at the maven central: [![Maven Central](https://img.shields.io/maven-central/v/com.github.euler-io/euler-core.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22com.github.euler-io%22%20AND%20a:%22euler-core%22).

Maven example:
```xml
<dependency>
    <groupId>com.github.euler-io</groupId>
    <artifactId>euler-core</artifactId>
    <version>${euler.version}</version>
</dependency>
```

Implementation
==============

Object Oriented Style
---------------------

```java
public class OOTask extends AbstractTask {

    public OOTask(String name) {
        super(name);
    }

    @Override
    protected ItemProcessor itemProcessor() {
        return new OOSampleProcessor();
    }

}
```

```java
public class OOSampleProcessor implements ItemProcessor {

    @Override
    public ProcessingContext process(Item item) {
        ProcessingContext.Builder builder = ProcessingContext.builder();
        builder.metadata("oo-sample", "metadata for " + item.itemURI);
        builder.context("oo-sample", "context for " + item.itemURI);
        return builder.build();
    }

}
```
A simple and useful sample is [MimeTypeDetectTask](https://github.com/euler-io/euler/blob/0dfa7412a58b291f5ec82d808a185b674d8999bd/euler-tika/src/main/java/com/github/euler/tika/MimeTypeDetectTask.java) and [MimeTypeItemProcessor](https://github.com/euler-io/euler/blob/master/euler-tika/src/main/java/com/github/euler/tika/MimeTypeItemProcessor.java).

Functional Style
----------------
```java
Task functionalTask = new AbstractTask("functional-task") {

    @Override
    protected ItemProcessor itemProcessor() {
        return (item) -> {
            return ProcessingContext.builder()
                .metadata("functional-sample", "metadata for " + item.itemURI)
                .context("functional-sample", "context for " + item.itemURI)
                .build();
        };
    }
};
```


Samples
=======
All code here is extracted from [the samples module](https://github.com/euler-io/euler/tree/master/euler-sample/src/main/java/com/github/euler/sample).
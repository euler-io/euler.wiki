Dependency
==========
For this example, add the dependencies below to your project. They are available at the maven central: [![Maven Central](https://img.shields.io/maven-central/v/com.github.euler-io/euler-core.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22com.github.euler-io%22%20AND%20a:%22euler-core%22).

Maven example:
```xml
<dependency>
    <groupId>com.github.euler-io</groupId>
    <artifactId>euler-config</artifactId>
    <version>${euler.version}</version>
</dependency>
<dependency>
    <groupId>com.github.euler-io</groupId>
    <artifactId>euler-file</artifactId>
    <version>${euler.version}</version>
</dependency>
<dependency>
    <groupId>com.github.euler-io</groupId>
    <artifactId>euler-elasticsearch</artifactId>
    <version>${euler.version}</version>
</dependency>
```

Implementation
==============

```java
...
Euler euler = null;
try {
    euler = Euler.builder()
            .source(SourceExecution.create(new FileSource()))
            .task(Tasks.pipeline("main-pipeline",
                    new BasicFilePropertiesTask("basic-file-properties"),
                    new MimeTypeDetectTask("mime-type-detect", sf, detector),
                    ParseTask.builder("parse", sf, parsedContentStrategy, embeddedContentStrategy).build(),
                    ElasticsearchContentTask.builder("elasticsearch-content-sink", sf, client).setIndex("euler-index").build()))
            .build();

    URI uri = new URI("file:///path/to/file.txt");
    CompletableFuture<JobProcessed> future = euler.process(uri, Duration.ofSeconds(10));
    JobProcessed jobProcessed = future.get();
    System.out.println("Finished processing " + jobProcessed.uri);
} finally {
    if (euler != null) {
        euler.close();
    }
    client.close();
}
```

Samples
=======
All code here is extracted from [the samples module](https://github.com/euler-io/euler/blob/master/euler-sample/src/main/java/com/github/euler/sample/EulerSample.java).
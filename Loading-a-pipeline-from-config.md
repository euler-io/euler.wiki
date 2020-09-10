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

Usage
==============
Euler uses [HOCON](https://github.com/lightbend/config/blob/master/HOCON.md#hocon-human-optimized-config-object-notation) as configuration format.

Example Config File
-----------
```hocon
{
	source: empty
	tasks: [
		empty,
		{
			type: empty
		}
	]
}
```

Example Snippet
----
```java
Config config = ConfigFactory.parseResources("sample-euler.conf");

EulerConfigConverter converter = new EulerConfigConverter();
try (Euler euler = converter.createEuler(config)) {
    URI uri = new URI("file:///some/path");
    CompletableFuture<JobProcessed> future = euler.process(uri, Duration.ofSeconds(10));
    JobProcessed jobProcessed = future.get();
    System.out.println("Finished processing " + jobProcessed.uri);
}
```


Samples
=======
All code here is extracted from [the samples module](https://github.com/euler-io/euler/blob/master/euler-sample/src/main/java/com/github/euler/sample/).
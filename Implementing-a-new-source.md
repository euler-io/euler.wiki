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
public class OOSource implements Source {

    @Override
    public void scan(URI uri, SourceListener listener) throws IOException {
        try {

            URI itemURI = new URI("file:///newly/found/item");
            listener.notifyItemFound(uri, itemURI, ProcessingContext.EMPTY);

        } catch (URISyntaxException e) {
                throw new RuntimeException(e);
        }
    }
}
```

```java
public class OOPausableSource extends AbstractPausableSource implements PausableSource, Source {

    private URI uri;

    @Override
    public void prepareScan(URI uri) {
        this.uri = uri;
    }

    @Override
    public boolean doScan(SourceListener listener) throws IOException {
        try {

            URI itemURI = new URI("file:///newly/found/item");
            listener.notifyItemFound(uri, itemURI, ProcessingContext.EMPTY);

            boolean finished = true;
            return finished;
        } catch (URISyntaxException e) {
            throw new RuntimeException(e);
        }
    }

}
```
A useful example is [FileSource](https://github.com/euler-io/euler/blob/master/euler-file/src/main/java/com/github/euler/file/FileSource.java).

Functional Style
----------------
```java
Behavior<SourceCommand> source = SourceExecution.create((uri, listener) -> {
    try {

        URI itemURI = new URI("file:///newly/found/item");
        listener.notifyItemFound(uri, itemURI, ProcessingContext.EMPTY);

    } catch (URISyntaxException e) {
        throw new RuntimeException(e);
    }
});
```

Samples
=======
All code here is extracted from [the samples module](https://github.com/euler-io/euler/tree/master/euler-sample/src/main/java/com/github/euler/sample).
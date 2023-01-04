## Installation ![Release](https://img.shields.io/github/v/release/llgava/neelix?logo=github&logoColor=959da5&labelColor=353c43&color=0091c2&Current&label=Release)

> This page is in development!

### With Maven
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.llgava</groupId>
  <artifactId>neelix</artifactId>
  <version>VERSION</version>
</dependency>
```

### With Gradle
```groovy
repositories {
  ...
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.llgava:neelix:VERSION'
}
```

## Setup

```java
public final class MyPlugin extends JavaPlugin {
  @Override
  public void onEnable() {
    Neelix.init(this); // or Neelix.initialize(this)
  }
}
```
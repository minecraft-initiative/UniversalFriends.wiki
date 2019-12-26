# Including UniversalFriends
To start using UniversalFriends, you'll have to add it as a library to your current project.

## Using gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.minecraft-initiative.UniversalFriends:UniversalFriends-core:-SNAPSHOT'
}
```

## Using maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

```xml
<dependency>
    <groupId>com.github.minecraft-initiative.UniversalFriends</groupId>
    <artifactId>UniversalFriends-core</artifactId>
    <version>-SNAPSHOT</version>
</dependency>
```
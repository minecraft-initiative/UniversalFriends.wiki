# Usage in minecraft mods
## Including
To start using UniversalFriends in a utility mod, include `UniversalFriends-minecraft` **and** `UniversalFriends-core`:

With gradle:
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.minecraft-initiative.UniversalFriends:UniversalFriends-core:-SNAPSHOT'
    implementation 'com.github.minecraft-initiative.UniversalFriends:UniversalFriends-minecraft:-SNAPSHOT'
}
```

## Universal instance
To be able to run multiple mods alongside one another, and retain the same friend list, UniversalFriends provides you with a central instance of `Configuration` (read more about configurations [[here|Configurations]]).

Access it using the `UniversalFriends` class:

```java
UniversalFriends central = UniversalFriends.INSTANCE;
```

This instance extends `Configuration`, so you'll be able to perform selections and operations on it just like you would with any other configuration.

### Helper methods

Instead of accessing the friend list directly, consider using the following methods first:

* `UniversalFriends#addPerson(GameProfilePerson person)` adds a person to the friend list
* `UniversalFriends#addPerson(GameProfile profile)` adds a person by their `GameProfile`
* `UniversalFriends#removePerson(GameProfilePerson person)` removes a person from the friend list
* `UniversalFriends#removePerson(GameProfile profile)` removes a person by their `GameProfile`

### Callbacks

If you'd like to be notified when a person is added or removed from the friend list, you must install a callback.
Doing so is easy:

If you'd like to be notified when persons are added:
```java
UniversalFriends.installAddCallback(profilePerson -> {
    System.out.println(profilePerson.getName() + " was just added to the friend list!");
});
```

or, to be notified when a person is removed:
```java
UniversalFriends.installRemoveCallback(profilePerson -> {
    System.out.println(profilePerson.getName() + " was just removed from the friend list!");
});
```
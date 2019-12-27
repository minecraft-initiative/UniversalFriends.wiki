# Configurations

> If you haven't yet, you should read about what persons are [[here|Persons]]. 

Configurations are the heart of your friend/enemy system. They hold information about the boundaries of [friendliness values](https://github.com/minecraft-initiative/UniversalFriends/blob/master/STANDARD.md#friendliness-values), and keep around a set of people you've saved.

A configuration can be created like this:
```java
Bounds bounds = new Bounds(-2, 2);
Set<Person> mySet = new HashSet<>();
Configuration<Person> myConfiguration = new Configuration<>(myBounds, mySet);
```

The bounds and friend list of a configuration can always be accessed using the `getBounds` and `getFriendList` methods.

## Loader

A loader will construct any type of `Configuration` for you, holding any type of `IPerson` and fill it with previously saved friends from a file.

```java
Configuration<Person> myConfiguration = FriendFileLoader.defaultLoader().load();
```

`FriendFileLoader.defaultLoader()` will construct a simple loader with the following attributes:
* It will produce a `Configuration<Person>`
* The loader will read from a file called `friends.json`, [as described in the standard](https://github.com/minecraft-initiative/UniversalFriends/blob/master/STANDARD.md#friends-file).

However, this is not always desireable. You may construct a customised loader using the following builder pattern:

```java
CustomConfiguration<CustomPerson> customConfiguration = FriendFileLoader.loader(CustomPerson.class)
    .withFactory((bounds, set) -> new CustomConfiguration(bounds, set))
    .withPath(Paths.get("custom_friends.json"))
    .withGson(() -> new Gson())
    .load();
```
Welcome to the pw4j wiki!

# Adding to your Java project

Download the latest [release](https://github.com/Adorable-SkullMaster/pw4j/releases) or use the following snippet in your build tool:

Replace `VERSION` with the latest version number. [![Maven Central release](https://img.shields.io/maven-central/v/io.github.adorable-skullmaster/pw4j.svg)](https://mvnrepository.com/artifact/io.github.adorable-skullmaster/pw4j)

Maven:
```xml
<dependency>
    <groupId>io.github.adorable-skullmaster</groupId>
    <artifactId>pw4j</artifactId>
    <version>VERSION</version>
</dependency>                              
```

Gradle:
```gradle
dependencies {
    compile 'io.github.adorable-skullmaster:pw4j:VERSION'
}
```

For adding the wrappers as Jars/libraries, download the JAR from [releases](https://github.com/Adorable-SkullMaster/pw4j/releases). AND add GSON v2.8.5 JAR from [maven central](https://mvnrepository.com/artifact/com.google.code.gson/gson/2.8.5) to your path/libraries.

# Basic Usage

To start using the wrapper, build a `PoliticsAndWar` object using `PoliitcsAndWarBuilder`. If you want to access any endpoint, you'll need to provide the `apiKey`. Not providing an `apiKey` will result in a `PoliticsAndWarException` being thrown.

```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setApiKey("YOUR_API_KEY_STRING").build();
```

To use the Test server API,
```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setApiKey("YOUR_API_KEY_STRING").setTestServerMode(true).build();
```

That was the hardest part. :sweat_smile:

Now you can get a Nation with
```java
politicsAndWar.getNation(6); //Where 6 is Nation Id
```
or Alliance Bank (if you entered `apiKey`)
```java
politicsAndWar.getBank(913); //Where 913 is Alliance ID
```

>**NOTE:** This a barebone wrapper for the API and does not communicate with any external service other than the API itself. Nor does it store any kind of information permanently at an external or even local location. (Everything dies with your program)

# Advanced Usage

The wrapper has an inbuilt cache client to process APIs faster. It can store a certain amount of calls for a certain amount of time. This is disabled by default.

Instantinize the object this way to change enable/change settings: 

```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setEnableCache(true,cacheSize,cacheRetainTime).build();
```

`cacheSize` is the limit of the number of API requests to cache.
`cacheRetainTime` is the time (in milliseconds) for which an API request should be stored.

>**NOTE:**
>Default values for `cachSize` is 50 & `cacheRetainTime` is 6000. Not providing both parameters will use the default values.
>```java
>PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setEnableCache(true).build();
>```

## How does this work?

Example: `cacheSize` = 100 and `cacheRetainTime` = 30000

The following setting will mean... "Store the last 100 requests made in last 30s".
So if you made 101 requests in the last 30s... then the 1st request will be "expired" from the cache and will be updated with the new data.
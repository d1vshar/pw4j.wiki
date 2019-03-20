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

To start using the wrapper, build a `PoliticsAndWar` object using `PoliitcsAndWarBuilder`. If you want to access Alliance Members API and Alliance Bank API, 
you'll have to provide 
the 
`apiKey`. But `apiKey` is optional.

```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().build();
```
or 
```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setApiKey("YOUR_API_KEY_STRING").build();
```

To use the Test server API,
```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setTestServerMode(true).build();
```
or 
```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setApiKey("YOUR_API_KEY_STRING").setTestServerMode(true).build();
```

That was the hardest part. :sweat_smile:

Now you can get a Nation with
```java
politicsAndWar.getNation(6); //Where 6 is Nation Id
```
or Alliance Bank (if you entred `apiKey`)
```java
politicsAndWar.getBank(913); //Where 913 is Alliance ID
```

>**NOTE:** The wrapper DOES NOT share your `apiKey` in anyway. It's used within your program's environment, and in no way shared outside of it. Well it's open source, have a look at the code if you doubt it.

# Advanced Usage

The wrapper has an inbuilt cache client to process APIs faster. It can store a certain amount of calls for a certain amount of time.

Instantinize the object this way: 

```java
PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setEnableCache(true,cacheSize,cacheRetainTime).build();
```

`cacheSize` is the amount of api requests to cache.
`cacheRetainTime` is the time (in milliseconds) for which an api request should be stored.

>**NOTE:**
>Default values for `cachSize` is 50 & `cacheRetainTime` is 6000. Not providing both parameters will use the default values.
>```java
>PoliticsAndWar politicsAndWar = new PoliticsAndWarBuilder().setEnableCache(true).build();
>```

## How does this work?

Example: `cacheSize` = 100 and `cacheRetainTime` = 30000

The following setting will mean... "Store the last 100 requests made in last 30s".
So if you made 101 requests in last 30s... then the 1st request will be "expired" from the cache and will be updated with the new data.
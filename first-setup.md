# First Setup

After this setup, you can

1. Altering Java application with Javaagent.
2. Modify a very simple JAR to monitor its execution time.

### Prerequisites

[Gradle Build Tool](http://gradle.org)

## Steps

Clone this repository first

```
git clone https://github.com/yafithekid/project-y.git
```

At the root project directory, run `gradle build` to check for compile error.

```
gradle build
```

Search for **config.json** in the `commons\src\main\resources\config.json`. At the `classes` section, ensure the following code exists:

```
classes: [
  ...
  {
    "name": "com.github.yafithekid.project_y.example_java.Main",
    "methods": [
      {"name":"main"}
    ]
  }
  ...
]
```

Modify the `resourceMonitor` part in `config.json` and set the `active` key to `false`

```
...
"resourceMonitor" : {
    "active": false,
    ...
},
...
```

Modify the `agentConfig` part in `config.json` and set the `debug` key to `true`

```
...
"agentConfig": {
    "debug": true
    ...
}
...
```


Search `com.github.yafithekid.project_y.commons.config.Config.java`, and modify the part
```
public class Config {
    public static final String DEFAULT_FILE_CONFIG_LOCATION = "change_to_location_of_your_config.json";
    ...
}
```

Build the project and execute `example-java` project with `-javaagent` parameter

```
> gradle build
... (gradle build result)
> java -javaagent:agent/build/libs/agent.jar -jar example-java/build/libs/example-java.jar
sleep for 100 ms
Method com.github.yafithekid.project_y.example_java.Main#main executed in 101ms
```

If you see `example-java\src\main\java\com\github\yafithekid\project_y\example_java\Main.java`, the code only prints "sleep for 100 ms". The Javaagent modifies the bytecode such that the `main` method can print the class name, method name, and the execution time.

This concludes how to run the Java agent


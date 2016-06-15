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

   

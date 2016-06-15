# Send the Profiling Data to Collector

At [first setup](https://github.com/yafithekid/project-y/wiki/first-setup), we can modify the JAR run in JVM and at [hardware monitoring thread](https://github.com/yafithekid/project-y/wiki/hardware-monitoring-thread), we can monitor the hardware resource usage. At this tutorial, we will send the data into the collector and saves the data into MongoDB

## Prerequisites

1. [Gradle Build Tool](http://gradle.org)
2. [MongoDB](https://www.mongodb.com/)

## Steps

Run the MongoDB.

At the `config.json`, modify the `collector` section. Set the `debug` to `true`. At the `mongoHandler`, set the `host` and `port` to the location of MongoDB location, and `dbName` to database name of MongoDB.

```
"collector" : {
    "host" : "127.0.0.1",
    "port" : 9000,
    "mongoHandler": {
      "dbName": "profiling",
      "active" : true,
      "host" : "127.0.0.1",
      "port" : 27017,
      ...
    },
    "debug": true
  },
```

At the `config.json`, modify the `resourceMonitor` section. Set the `active` key to `true` and `sendToCollector` to `true`. Set the `collectRateMillis` to `5000` so the of profiling hardware usage is not too often.

```
  "resourceMonitor" : {
    "active": true,
    "sendToCollector": true,
    "collectRateMillis": 5000,
    "debug": true
  },
```

Run the collector with the following command
```
> java -jar collector\build\libs\collector.jar
```

The result will be shown below
```
Jun 15, 2016 2:55:14 PM org.mongodb.morphia.logging.MorphiaLoggerFactory chooseLoggerFactory
INFO: LoggerImplFactory set to org.mongodb.morphia.logging.jdk.JDKLoggerFactory
Jun 15, 2016 2:55:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[127.0.0.1:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
Jun 15, 2016 2:55:15 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:1}] to 127.0.0.1:27017
Jun 15, 2016 2:55:15 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=127.0.0.1:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{ver
sionList=[3, 0, 5]}, minWireVersion=0, maxWireVersion=3, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=584148}
```

With collector still active, run the `example-java` process
```
java -javaagent:agent/build/libs/agent.jar -jar example-java/build/libs/example-java.jar
```

The collector will output the following lines and the result will be saved to MongoDB
```
com.github.yafithekid.project_y.example_java.Main#main:Void [122ms, 0 byte]
[mem pool]: 1465977400000 Metaspace 5879056 6553600 -1
[mem pool]: 1465977400000 PS Eden Space 11009448 34078720 697303040
[mem pool]: 1465977400000 Compressed Class Space 659408 786432 1073741824
[mem pool]: 1465977400000 Code Cache 1975104 2555904 251658240
[mem pool]: 1465977400000 PS Old Gen 0 89653248 1416626176
[app memory]: Wed Jun 15 14:56:40 ICT 2016 8516872 9895936 -1
[mem pool]: 1465977400000 PS Survivor Space 0 5242880 5242880
[app memory]: Wed Jun 15 14:56:40 ICT 2016 11009448 128974848 1888485376
[app cpu]: Wed Jun 15 14:56:40 ICT 2016 -1.00
[sys memory]: Wed Jun 15 14:56:40 ICT 2016 5118681088 8497414144
[system cpu]: Wed Jun 15 14:56:40 ICT 2016 -1.00
```

To see the result in mongodb, open `mongo` console
```
> mongo
> use profiling
switched to db profiling
> show collections
appCpuUsage
appMemoryUsage
memoryPool
methodCall
requestTime
system.indexes
systemCpuUsage
> db.methodCall.find().pretty()
{
        "_id" : ObjectId("57610ae562a03812d807f0e6"),
        "clazz" : "com.github.yafithekid.project_y.example_java.Main",
        "method" : "main",
        "start" : NumberLong("1465977573007"),
        "end" : NumberLong("1465977573130"),
        "duration" : NumberLong(123),
        "memory" : NumberLong(0),
        "maxMemory" : NumberLong(-1),
        "avgCpu" : -1,
        "invocationId" : "1",
        "isReqHandler" : false,
        "retClass" : "Void"
}
```

Explanation of collections name:

1. `appCpuUsage` - JVM CPU usage
2. `appMemoryUsage` - JVM Memory usage
3. `memoryPool` - JVM memory pools
4. `methodCall` - method invocation execution
5. `requestTime` - The average load time of HTTP request (discussed later in ...)
6. `systemCpuUsage` - Operating system CPU usage


## For intense help open a Discord ticket. This is just a small overview with very little explanation


### Include API 

Maven

```xml
<repository>
    <id>nononitas</id>
    <url>https://repo.rafi67000.xyz/nononitas</url>
</repository>

<dependency>
    <groupId>eu.nononitas</groupId>
    <artifactId>pl-hide-pro-api</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
</dependency>
```

Gradle

```
maven {
    url = uri("https://repo.rafi67000.xyz/nononitas")
}
```

```
implementation("eu.nononitas:pl-hide-pro-api:LATEST-VERSION")
```

### Events

* SetGroupEvent
* PlayerExecuteCommandEvent

### Make a listener

Replace Event with a valid Event

```java
    @Listener
    public void onEvent(Event event){
        
    }
```

### Register a listener

`PlHideAPI.getEventManager().registerListener(new Listener());`

### Get a PlHidePlayer

`PlHideAPI.getPlayerManager().getPlHidePlayer(player);`


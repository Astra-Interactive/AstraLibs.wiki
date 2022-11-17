# Add as dependency
Currently I still did not resolved nexus publishing, so it's only avaliable on Github Packages

To add AstraLibs into your module you will need to add repository:
```groovy
maven {
    url = uri("https://maven.pkg.github.com/Astra-Interactive/AstraLibs")
    credentials {
        username = <username>
        password = <token>
    }
}
```

## Add a ktx-core dependency to your project
This will allow you to use non-spigot utilities
```groovy
implementation("com.astrainteractive.astralibs:ktx-core:<version>")
```
## Add a spigt-core dependency to your project
This will allow you to use spigot utilities
```groovy
implementation("com.astrainteractive.astralibs:spigot-core:<version>")
```

# Getting started
### Make AstraLibs remember your plugin
```kotlin
class MuPlugin: JavaPlugin(){
    override fun onEnable(){
        AstraLibs.rememberPlugin(this)
        Logger.prefix = "AstraTemplate
    }
}
```

That's it! Now you can use AstraLibs
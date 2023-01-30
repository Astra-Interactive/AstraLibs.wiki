### Configuration is a new way to store configuration values
### MutableConfiguration can be converted to immutable
Simple Integer configuration
```kotlin
class IntConfiguration(
    fileConfiguration: FileConfiguration,
    path: String,
    default: Int
) : MutableConfiguration<Int> by BukkitConfiguration(
    fileConfiguration = fileConfiguration,
    path = path,
    default = default,
    save = { fileConfiguration.set(path, value) },
    load = { fileConfiguration.getInt(path, default) }
)
```
If you want to support nullability, look at StringConfiguration:
```kotlin
sealed interface StringConfiguration {
    class Nullable(
        fileConfiguration: FileConfiguration,
        path: String,
        default: String
    ) : MutableConfiguration<String> by BukkitConfiguration(
        fileConfiguration = fileConfiguration,
        path = path,
        default = default,
        save = { fileConfiguration.set(path, value) },
        load = { fileConfiguration.getString(path, default) ?: default }
    )

    class Optional(
        fileConfiguration: FileConfiguration,
        path: String,
    ) : MutableConfiguration<String?> by BukkitConfiguration(
        fileConfiguration = fileConfiguration,
        path = path,
        default = null,
        save = { fileConfiguration.set(path, value) },
        load = { fileConfiguration.getString(path) }
    )

}
```
After this you can create your configuration file:
```kotlin
class MyConfiguration(
    val fileConfiguration: FileConfiguration
) {
    val optionalString = StringConfiguration.Optional(fileConfiguration, "strings.optional")
    val mutableInt = IntConfiguration(fileConfiguration, "ints.value", 0)
    val immutableInt = mutableInt.immutable()
}

fun configurationShowcase(configuration: MyConfiguration) {
    configuration.optionalString?.let {
        println("optionalString: $it")
    }
    configuration.mutableInt = 10
    configuration.immutableInt.also {
        println("This is immutable")
    }
}
```
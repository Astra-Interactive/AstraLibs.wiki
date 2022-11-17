# Astra Utilities
This page contains basic utilities of AstraLibs
### Enums
With AstraLibs you can easily iterate through enums
```kotlin
// ktx_core_ext.kt
enum class MyEnum{
    FIRST,SECOND,THIRD
}
fun nextEnum(){
    val myEnumInstance = MyEnum.FIRST
    myEnumInstance.next() // MyEnum.Second 
    myEnumInstance.addIndex(2) // MyEnum.Third
    valueOfOrNull<MyEnum>(FIRST) // MyEnum.First
}
```
### ReflectionUtil
```kotlin
// ReflectionUtil.kt
class MyClass(var customValue: Int)

ReflectionUtil.getDeclaredField(MyClass::class.java,"customValue")
val myClassInstance = MyClass(0)
ReflectionUtil.setDeclaredField(MyClass::class.java,myClassInstance, "customValue", 10)
```
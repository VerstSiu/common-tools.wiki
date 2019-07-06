## JsonTextBuilder

* Create object text:

    ```kotlin
    JsonTextBuild.json {
      text("name", "Tommy")
      nextNumber("age", 18)
    }
    // {"name":"Tommy","age":18}
    ```

* Create array text:

    ```kotlin
    JsonTextBuilder.jsonArray {
      text("Tommy")
      nextNumber(18)
    }
    // ["Tommy",18]
    ```

* Create array text from data items:

    ```kotlin
    JsonTextBuilder.jsonArray(items) {
      text(it.name)
      nextNumber(it.age)
    }
    ```

## LazyMap

* Lazy create once(not try anymore even if create failed):

    ```kotlin
    val map = LazyMap<String, Person>()
    val child = map.getOrCreateOnce(childName) {
      val age = getChildAge()
      age?.let { Child(childName, age) }
    }
    ```

## Map Extensions

* Get or create new instance:

    ```kotlin
    val child = map.getOrCreate(childName) { Child() }
    ```

## Property Extensions

* Get or create new instance:

    ```kotlin
    class MyClass {
      var child: Child? = null

      fun listInfo() {
        val child = this::child.getOrCreate { Child() }
        println("${child.name} - ${child.age}")
      }
    }
    ```

## Reflect Extensions

* Create child class instance as parent:

    ```kotlin
    // This will throw exceptions
    MyClass::class.java.createChildInstance("org.my.MyClassChild")

    // Print/ignore exception info
    MyClass::class.java.createChildInstanceOrNull("org.my.MyClassChild")
    MyClass::class.java.createChildInstanceOrNull("org.my.MyClassChild", ignoreError = true)
    ```
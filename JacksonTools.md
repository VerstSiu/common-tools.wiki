## Entity Parse

* Parse input string to entity:

    ```kotlin
    val src = "{\"name\":\"Tommy\",\"age\":18}"
    val child = src.toEntity(Child::class.java)
    ```

* Parse input string to entity items:

    ```kotlin
    val childItems = src.toEntityItems<Child>()
    ```

## Filed Verify

* Parse current text to JsonNode or null:

    ```kotlin
    val root = src.toJsonNodeOrNull(ignoreError = true)
    ```

* Verify field as Boolean/String/Int/Array/Objet/ItemList:

    ```kotlin
    val name = root.verifyAsString("name") ?: return null
    val age = root.verifyAsInt("age") ?: return null
    ```
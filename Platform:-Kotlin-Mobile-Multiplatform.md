### Overview
Kotlin Mobile Platform it's extension of LocoLaser. It generate common interface of repository with localized strings and also implements it for each platform. Currently it supports Android and iOS.<br>
<br>
Common interface example:
```Kotlin
interface StringRepository {
    val screen_main_hello_text: String
}
```
Android implementation example:
```Kotlin
public class AndroidStringRepository(private val context: Context): StringRepository {
    override public val screen_main_hello_text: String
        get() = this.context.getString(R.string.screen_main_hello_text)
}
```
iOS implementation example:
```Kotlin
public class IosStringRepository(private val bundle: NSBundle, private val tableName: String): StringRepository {
    constructor(bundle: NSBundle) : this(bundle, "Localizable")
    constructor(tableName: String) : this(NSBundle.mainBundle(), tableName)
    constructor() : this(NSBundle.mainBundle(), "Localizable")

    override public val screen_main_hello_text: String
        get() = this.bundle.localizedStringForKey("screen_main_hello_text", "", this.tableName)
}
```

### Gradle dependency
```gradle
dependencies {
    localize 'ru.pocketbyte.locolaser:platform-kotlin-mobile:1.2.1'
}
```

### Config
Each class or interface that need to be generated should be described by separated platform config. Config can be defined by JSON object.<br>
<br>
In general config of one source file should have following structure:
```
{
    "type": ("kotlin-common" | "kotlin-ios" | "kotlin-android"),
    "res_name" : (String value, Canonical Java name),
    "res_dir" : (Path to dir)
}
```
Properties description:<br>
- **`type`** - String. Type of the platform. For common kotlin interface it should be `"kotlin-common"`
- **`res_name`** - String. Desirable canonical name of repository interface or class implementation. For example: `"ru.pocketbyte.locolaser.example.repository.StringRepository"`
- **`res_dir`** - String. Path to directory with interface or class file. For example: `"./common/build/generated/kotlin/"`

### iOS Config
iOS repository implementation config require one more additional parameter:
- **`implements`** - String. Canonical name of repository interface that should be implemented. In most cases it will have same value that `res_name` from `"kotlin-common"` config.<br>

So, iOS config should have following structure:
```
{
    "type": "kotlin-ios",
    "res_name" : (String value, Canonical Java name),
    "res_dir" : (Path to dir),
    "implements" : (String value, Canonical Java name)
}
```

### Android Config
Android repository config has the same set of parameters that iOS but one more:
- **`app_id`** - String. Android application ID. It helps to determine which `R` class should be used.<br>

So, Android config should have following structure:
```
{
    "type": "kotlin-android",
    "res_name" : (String value, Canonical Java name),
    "res_dir" : (Path to dir),
    "implements" : (String value, Canonical Java name),
    "app_id" : (String value)
}
```

### Usage
All configs of kotlin-mobile describes write only resources. So, to get list of strings of your application you should also add at least one config that describe resource that can be read. Here is the example of full config:
```
{
    "platform": [
        {
            "type": "android",
            "res_dir": "./app_android/src/main/res/"
        },
        {
            "type": "ios",
            "res_dir": "./app_ios/locolaser-kotlin-multiplatform-example/"
        },
        {
            "type": "kotlin-common",
            "res_dir": "./common/build/generated/kotlin/",
            "res_name": "ru.pocketbyte.locolaser.example.repository.StringRepository"
        },
        {
            "type": "kotlin-android",
            "res_dir": "./app_android/build/generated/kotlin/",
            "res_name": "ru.pocketbyte.locolaser.example.repository.AndroidStringRepository",
            "implements": "ru.pocketbyte.locolaser.example.repository.StringRepository",
            "app_id": "ru.pocketbyte.locolaser.example"
        },
        {
            "type": "kotlin-ios",
            "res_dir": "./app_ios/build/generated/kotlin/",
            "res_name": "ru.pocketbyte.locolaser.example.repository.IosStringRepository",
            "implements": "ru.pocketbyte.locolaser.example.repository.StringRepository"
        }
    ],
    "source": "null",
    "temp_dir": "./build/temp/"
}
```
This config has also description of [Android and iOS](https://github.com/PocketByte/LocoLaser/wiki/Platform:-Android-and-iOS) resources. They are readable and Repository will be fulfilled by strings from this resource files.

### Example project
You can find example project in [locolaser-kotlin-mpp-example](https://github.com/PocketByte/locolaser-kotlin-mpp-example)

# LocoLaser
LocoLaser - Localization tool for Android and iOS to import localized strings from Google Sheets.
##### Related Git's
Gradle plugin: https://github.com/PocketByte/locolaser-gradle-plugin
<br>Android Example: https://github.com/PocketByte/locolaser-android-example
<br>iOS Example: https://github.com/PocketByte/locolaser-ios-example
### Config structure
Config is a file with JSON object that must contain configuration of platform and source:
```
{
    "platform" : (String, JSON object or Array of Strings and JSON objects),
    "source" : (String, JSON object or Array of Strings and JSON objects),
    "conflict_strategy" : (
        "remove_platform"   |
        "keep_new_platform" |
        "export_new_platform"
    ),
    "work_dir" : (Path to dir)
    "force_import" : (false | true),
    "duplicate_comments" : (false | true),
    "delay" : (Integer value)
}
```
##### Platform
Platform can be defined by single string("android", "ios" etc.), by JSON object that represent configured platform or 
by Array of platforms that can contain both Strings and JSON objects.<br>
More information about configuring mobile platforms you can read in <a href="https://github.com/PocketByte/LocoLaser/wiki/Platform:-Android-and-iOS">Platform: Android and iOS</a>

##### Source
Source can be defined by single string("android", "ios" etc.), by JSON object that represent configured platform or by Array of sources<br>
More information about configuring Google Sheets source you can read in <a href="https://github.com/PocketByte/LocoLaser/wiki/Source:-Google-Sheet">Source: Google Sheet</a>
Also you able to use string **`null`** to define empty source.

##### Other config properties
- **`work_dir`** - String. Path to work directory. Other related paths will be related to this work dir. By default is directory of the configuration file.
- **`force_import`** - Boolean. Import doesn't execute without a need, but if `force_import` is `true` import will be executed any way.
- **`conflict_strategy`** - String. Define which action should performed for conflicts. There is 3 actions:
  * `remove_platform` - Remove platform resources and replace it with resources from sheet. Default value.
  * `keep_new_platform` - Keep new platform resources if sheet doesn't contain this resources.
  * `export_new_platform` -  New platform resources should be exported into source if source doesn't contain this resources.
- **`duplicate_comments`** - Boolean. If false comment will not be written if it equal localized string. Default value false.
- **`delay`** - Long. Time in minutes that define delay for next localization. Localization will executed not more often the specified delay. If force import switch on delay will be ignored.

##### Example
```json
{
    "platform" : "android",
    "source" : {
        "type" : "googlesheet",
        "column_key" : "key",
        "column_locales" : ["en", "fi"],
        "id" : "1KDu0_iel5qoNTKHZI0e4l3Uy52WisdfswYRy_GlFOPtY"
    },
    "delay" : 30
}
```

### Console arguments
You can override config properties by adding additional console arguments:
- **`--force`** or **`--f`** - Sets `force_import = true`.
- **`-cs`** - String. Override config property `conflict_strategy`.
- **`-delay`** - Long. Override config property `delay`.

For example:
```
java -jar locolaser-google.jar locolaser_config.json --f -cs export_new_platform
```
<h1 align="center">𝚄𝚜𝚒𝚗𝚐 𝚝𝚑𝚎 𝙲𝚘𝚗𝚝𝚎𝚗𝚝 𝙿𝚛𝚘𝚟𝚒𝚍𝚎𝚛</h1>

<div align="center">

| **`𝙲𝚘𝚗𝚝𝚎𝚗𝚝𝚜`** |
| ------------------------------ |
| [`𝚂𝚝𝚎𝚙-𝟷` - `𝙳𝚎𝚏𝚒𝚗𝚎 𝚝𝚑𝚎 𝚂𝙳𝙺 𝚒𝚗𝚝 𝚌𝚕𝚊𝚜𝚜`]() |
| [`𝚂𝚝𝚎𝚙-𝟸` - `𝙳𝚎𝚏𝚒𝚗𝚎 𝚝𝚑𝚎 𝙲𝚘𝚗𝚝𝚎𝚗𝚝 𝚙𝚛𝚘𝚟𝚒𝚍𝚎𝚛`]() |
| [`𝚂𝚝𝚎𝚙-𝟹` - `𝙰𝚍𝚍 𝚝𝚑𝚎 𝚎𝚗𝚝𝚛𝚢 𝚒𝚗 𝚝𝚑𝚎 𝚖𝚊𝚗𝚒𝚏𝚎𝚜𝚝 𝚘𝚏 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢`]() |

</div>


### ``𝚂𝚝𝚎𝚙-𝟷` - `𝙳𝚎𝚏𝚒𝚗𝚎 𝚝𝚑𝚎 𝚂𝙳𝙺 𝚒𝚗𝚝 𝚌𝚕𝚊𝚜𝚜`
* We shall keep this as a singleton where we can keep the instances of variables that can be used throughout the project.
* One example of this is keeping the `context` in one place.

```kotlin
object SDKConfig {
    // Context
    private lateinit var context: Context

    /** ******************** Context ******************** **/
    fun initContext(context: Context) { SDKConfig.context = context }

    fun getContext(): Context {
        if (!SDKConfig::context.isInitialized) {
            throw UninitializedPropertyAccessException("Util library is not initialized")
        }
        return context
    }
    /** ******************** Context ******************** **/
}
```
### `𝚂𝚝𝚎𝚙-𝟸` - `𝙳𝚎𝚏𝚒𝚗𝚎 𝚝𝚑𝚎 𝙲𝚘𝚗𝚝𝚎𝚗𝚝 𝚙𝚛𝚘𝚟𝚒𝚍𝚎𝚛`
* In the content provider, we have access to `context` of the application.
* We shall use the class `SDKConfig` to initialize the function `initContext` here.

```kotlin
class MyStartupProvider : ContentProvider() {
    override fun onCreate(): Boolean {
        context?.let { SDKConfig.initContext(it) }
        return true
    }

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?
    ): Cursor? {  return null }

    override fun getType(uri: Uri): String? { return null }

    override fun insert(uri: Uri, values: ContentValues?): Uri? { return null }

    override fun delete(uri: Uri, selection: String?, selectionArgs: Array<String>?): Int {
        return 0
    }

    override fun update(
        uri: Uri, values: ContentValues?, selection: String?, selectionArgs: Array<String>?
    ): Int { return 0 }
}
```

### `𝚂𝚝𝚎𝚙-𝟹` - `𝙰𝚍𝚍 𝚝𝚑𝚎 𝚎𝚗𝚝𝚛𝚢 𝚒𝚗 𝚝𝚑𝚎 𝚖𝚊𝚗𝚒𝚏𝚎𝚜𝚝 𝚘𝚏 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢`

```kotlin
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <provider
            android:name="com.istudio.lib_utils.sdkConfig.MyStartupProvider"
            android:authorities="${applicationId}.MyStartupProvider"
            android:exported="false"
            android:enabled="true"
            />
    </application>
</manifest>
```


## `Steps in initializing library`

<div align="left">

| **`𝚂𝚝𝚎𝚙𝚜`** |
| ------------------------------ |
| [`𝚂𝚝𝚎𝚙-𝟷 -> 𝙳𝚎𝚏𝚒𝚗𝚎 𝚊 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚒𝚗𝚒𝚝𝚒𝚊𝚕𝚒𝚣𝚎𝚛 𝚌𝚕𝚊𝚜𝚜 𝚒𝚗 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢`]() |
| [`𝚂𝚝𝚎𝚙-𝟸 -> 𝙰𝚍𝚍 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚍𝚎𝚙𝚎𝚗𝚍𝚎𝚗𝚌𝚢 𝚒𝚗 𝚝𝚑𝚎 𝙰𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗`]() |
| [`𝚂𝚝𝚎𝚙-𝟹 -> 𝙸𝚗𝚒𝚝𝚒𝚊𝚕𝚒𝚣𝚎 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚏𝚛𝚘𝚖 𝚝𝚑𝚎 𝚊𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗 𝚌𝚕𝚊𝚜𝚜`]() |

</div>

### `𝚂𝚝𝚎𝚙-𝟷 -> 𝙳𝚎𝚏𝚒𝚗𝚎 𝚊 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚒𝚗𝚒𝚝𝚒𝚊𝚕𝚒𝚣𝚎𝚛 𝚌𝚕𝚊𝚜𝚜 𝚒𝚗 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢`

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

### `𝚂𝚝𝚎𝚙-𝟸 -> 𝙰𝚍𝚍 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚍𝚎𝚙𝚎𝚗𝚍𝚎𝚗𝚌𝚢 𝚒𝚗 𝚝𝚑𝚎 𝙰𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗`
`implementation(project(":lib-utils"))`

### `𝚂𝚝𝚎𝚙-𝟹 -> 𝙸𝚗𝚒𝚝𝚒𝚊𝚕𝚒𝚣𝚎 𝚝𝚑𝚎 𝚕𝚒𝚋𝚛𝚊𝚛𝚢 𝚏𝚛𝚘𝚖 𝚝𝚑𝚎 𝚊𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗 𝚌𝚕𝚊𝚜𝚜`
```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Initialize the SDK here
        SDKConfig.initContext(this)
    }
}
```

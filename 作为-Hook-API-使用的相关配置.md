# 依赖配置
作为 Hook API 通常为做自身 APP 热更新或功能需要以及产品测试的 Hook 操作。<br/><br/>
你只需要集成 `com.highcapable.yukihookapi:api` 依赖即可。<br/><br/>
然后请集成你目标使用的 `Hook Framework` 依赖。
# 入口配置
创建你的自定义 `Application`。<br/><br/>
在 `attachBaseContext` 中添加 `YukiHookAPI.encase` 方法。
- 示例如下
```kotlin
class MyApplication : Application() {

    override fun attachBaseContext(base: Context?) {
        // 装载 Hook Framework
        //
        // Your code here.
        //
        // 配置 YukiHookAPI
        YukiHookApi.configs {
            // Your code here.
        }
        // 装载 YukiHookAPI
        YukiHookAPI.encase(base) {
            // Your code here.
        }
        super.attachBaseContext(base)
    }
}
```
这样，你就完成了 API 的相关配置。<br/><br/>
你可以[点击这里](https://github.com/fankes/YukiHookAPI/wiki/API-%E5%9F%BA%E6%9C%AC%E9%85%8D%E7%BD%AE#%E4%BD%9C%E4%B8%BA-hook-api-%E4%BD%BF%E7%94%A8%E9%9C%80%E8%A6%81%E6%B3%A8%E6%84%8F%E7%9A%84%E5%9C%B0%E6%96%B9)查看异同点和注意事项。<br/><br/>
你无需再使用 `loadApp` 进行包装，可直接开始编写你的 Hook 代码。
# Hook Framework
这里给出了一些较高使用率的 `Hook Framework` 如何对接 `YukiHookAPI` 的相关方式。
## [Pine](https://github.com/canyie/pine)
<b>所需 Xposed API 依赖</b><br/><br/>
`top.canyie.pine:xposed`
 - 示例如下
```kotlin
override fun attachBaseContext(base: Context?) {
    // 装载 Pine
    PineConfig.debug = true
    PineConfig.debuggable = BuildConfig.DEBUG
    // 装载 YukiHookAPI
    YukiHookAPI.encase(base) {
        // Your code here.
    }
    super.attachBaseContext(base)
}
```
## [SandHook](https://github.com/asLody/SandHook)
<b>所需 Xposed API 依赖</b><br/><br/>
`com.swift.sandhook:xposedcompat` 或 `com.swift.sandhook:xposedcompat_new`
 - 示例如下
```kotlin
override fun attachBaseContext(base: Context?) {
    // 装载 SandHook
    SandHookConfig.DEBUG = BuildConfig.DEBUG
    XposedCompat.cacheDir = base?.cacheDir
    XposedCompat.context = base
    XposedCompat.classLoader = javaClass.classLoader
    XposedCompat.isFirstApplication = base?.processName == base?.packageName
    // 装载 YukiHookAPI
    YukiHookAPI.encase(base) {
        // Your code here.
    }
    super.attachBaseContext(base)
}
```
## [Whale](https://github.com/asLody/whale)
<b>所需 Xposed API 依赖</b><br/><br/>
`com.wind.xposed:xposed-on-whale`<br/><br/>
请参考 [xposed-hook-based-on-whale](https://github.com/WindySha/xposed-hook-based-on-whale)。
 - 示例如下
```kotlin
override fun attachBaseContext(base: Context?) {
    // 装载 Whale 不需要任何配置
    // 装载 YukiHookAPI
    YukiHookAPI.encase(base) {
        // Your code here.
    }
    super.attachBaseContext(base)
}
```
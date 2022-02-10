# 文档介绍
这里的文档将同步最新 API 版本的相关用法，请保持 ```YukiHookAPI``` 为最新版本以使用最新版本的功能。
## 变更记录说明
首个版本的功能将标记为 ```v1.0```；<br/><br/>
后期新增加的功能将标记为 ```v$version``` ```新增```；<br/><br/>
后期修改的功能将被追加为 ```v$old_version``` ```V$new_version``` ```修改```；<br/><br/>
后期被作废的功能将标记为 ```v$version``` ```作废``` 并会标注删除线。
## 功能描述说明
功能描述主要介绍当前 API 的相关用法和用途。
## 功能示例说明
功能示例主要展示了当前 API 的基本用法示例，可供参考。
# Public API 用法
## YukiHookAPI [object]
```kotlin
object YukiHookAPI
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能说明</b><br/><br/>
这是 ```YukiHookAPI``` 的 API 调用总类，Hook 相关功能的开始、Hook 相关功能的配置都在这里。
### Configs [object]
```kotlin
object Configs
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
对 API 相关功能的配置类。
#### debugTag [field]
```kotlin
var debugTag: String
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
模块在调用 ```logger``` 时打印的日志 ```TAG``` 名称，你可以方便地进行自定义，并可以在 ```Logcat``` 和 ```XposedBridge.log``` 中找到它们。
#### isDebug [field]
```kotlin
var isDebug: Boolean
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
默认为开启状态，开启后模块将会向 ```Logcat``` 和 ```XposedBridge.log``` 打印详细的 Hook 日志，关闭后仅会打印 ```E``` 级别的日志。
### configs [method]
```kotlin
fun configs(initiate: Configs.() -> Unit)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
对 ```Configs``` 类实现了一个 ```lambda``` 方法体，你可以轻松的调用它进行配置。<br/><br/>
<b>功能示例</b><br/><br/>
你可以在 ```HookEntryClass``` 的 ```onHook``` 方法中调用 ```configs``` 方法完成对 API 的功能配置，实时生效。
- 示例如下
```kotlin
class HookEntryClass : YukiHookXposedInitProxy {

    override fun onHook() {
        YukiHookAPI.configs {
            debugTag = "YukiHookAPI"
            isDebug = true
        }
        // Your another code here.
    }
}
```
你也可以不通过 ```configs``` 方法，直接进行配置。
- 示例如下
```kotlin
class HookEntryClass : YukiHookXposedInitProxy {

    override fun onHook() {
        YukiHookAPI.Configs.debugTag = "YukiHookAPI"
        YukiHookAPI.Configs.isDebug = true
        // Your another code here.
    }
}
```
### encase [method]
```kotlin
fun encase(initiate: PackageParam.() -> Unit)
```
```kotlin
fun encase(vararg hooker: YukiBaseHooker)
```
```kotlin
fun encase(baseContext: Context?, initiate: PackageParam.() -> Unit)
```
```kotlin
fun encase(baseContext: Context?, vararg hooker: YukiBaseHooker)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
详情请参考
- [通过 Lambda 创建](https://github.com/fankes/YukiHookAPI/wiki/API-%E5%9F%BA%E6%9C%AC%E9%85%8D%E7%BD%AE#%E9%80%9A%E8%BF%87-lambda-%E5%88%9B%E5%BB%BA)
- [通过自定义 Hooker 创建](https://github.com/fankes/YukiHookAPI/wiki/API-%E5%9F%BA%E6%9C%AC%E9%85%8D%E7%BD%AE#%E9%80%9A%E8%BF%87%E8%87%AA%E5%AE%9A%E4%B9%89-hooker-%E5%88%9B%E5%BB%BA)
- [作为 Hook API 使用需要注意的地方](https://github.com/fankes/YukiHookAPI/wiki/API-%E5%9F%BA%E6%9C%AC%E9%85%8D%E7%BD%AE#%E4%BD%9C%E4%B8%BA-hook-api-%E4%BD%BF%E7%94%A8%E9%9C%80%E8%A6%81%E6%B3%A8%E6%84%8F%E7%9A%84%E5%9C%B0%E6%96%B9)
## PackageParam [class]
```kotlin
open class PackageParam(private var wrapper: PackageParamWrapper?)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
装载 Hook 的目标 APP 入口对象实现类。
### appClassLoader [field]
```kotlin
val appClassLoader：ClassLoader
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook APP 的 ```ClassLoader```。
### appInfo [field]
```kotlin
val appInfo: ApplicationInfo
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 APP 的 ```ApplicationInfo```。
### processName [field]
```kotlin
val processName: String
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook APP 的进程名称。
### packageName [field]
```kotlin
val packageName: String
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook APP 的包名。
### isFirstApplication [field]
```kotlin
val isFirstApplication: Boolean
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook APP 是否为第一个 ```Application```。
### prefs [field]
```kotlin
val prefs: YukiHookModulePrefs
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获得当前使用的存取数据对象缓存实例。
### prefs [method]
```kotlin
fun prefs(name: String): YukiHookModulePrefs
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获得当前使用的存取数据对象缓存实例，你可以通过 ```name``` 来自定义 Sp 存储的名称。
### loadApp [method]
```kotlin
fun loadApp(name: String, initiate: PackageParam.() -> Unit)
```
```kotlin
fun loadApp(name: String, hooker: YukiBaseHooker)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
装载并 Hook 指定包名的 APP，```name``` 为 APP 的包名，后方的两个参数一个可作为 ```lambda``` 方法体使用，一个可以直接装载子 Hooker。
### loadHooker [method]
```kotlin
fun loadHooker(hooker: YukiBaseHooker)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
装载 Hook 子类，你可以填入 ```hooker``` 在 Hooker 中继续装载 Hooker。
### findClass [method]
```kotlin
fun findClass(name: String): HookClass
```
```kotlin
fun findClass(vararg name: String): HookClass
```
```kotlin
fun findClass(various: VariousClass): HookClass
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
通过完整包名+名称查找需要被 Hook 的 Class。<br/><br/>
<b>功能示例</b><br/><br/>
你可以使用三种方式查找你需要 Hook 的目标 ```Class```。<br/><br/>
你可以直接将被查找的 ```Class``` 完整包名+名称填入 ```name``` 中。
- 示例如下
```kotlin
findClass(name = "com.example.demo.DemoClass")
```
若你不确定多个版本的 ```Class``` 以及不同名称，你可以将多个完整包名+名称填入 ```name``` 中。
- 示例如下
```kotlin
findClass("com.example.demo.DemoClass1", "com.example.demo.DemoClass2", "com.example.demo.DemoClass3")
```
你还可以创建一个 ```VariousClass```，将 ```Class``` 的完整包名+名称填入 ```VariousClass``` 的 ```name``` 中并填入 ```various``` 参数中。
- 示例如下
```kotlin
val variousClass = VariousClass("com.example.demo.DemoClass1", "com.example.demo.DemoClass2", "com.example.demo.DemoClass3")
findClass(variousClass)
```
### hook [method]
```kotlin
fun Class<*>.hook(initiate: YukiHookCreater.() -> Unit)
```
```kotlin
fun HookClass.hook(initiate: YukiHookCreater.() -> Unit)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
这是一切 Hook 的入口创建方法，Hook 方法、构造类。<br/><br/>
<b>功能示例</b><br/><br/>
如你所见，Hook 方法体的创建可使用两种方式。<br/><br/>
通过 ```findClass``` 得到 ```HookClass``` 实例进行创建。
- 示例如下
```kotlin
findClass(name = "com.example.demo.DemoClass").hook {
    // Your code here.
}
```
使用 ```stub``` 或直接拿到 ```Class``` 实例进行创建。
- 示例如下
```kotlin
Activity::class.java.hook {
    // Your code here.
}
```
## HookParam [class]
```kotlin
class HookParam(private val wrapper: HookParamWrapper)
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能说明</b><br/><br/>
Hook 方法、构造类的目标对象实现类。
### args [field]
```kotlin
val args: Array<Any?>
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook 对象 ```member``` 或 ```constructor``` 的参数对象数组。
### firstArgs [field]
```kotlin
val firstArgs: Any?
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook 对象 ```member``` 或 ```constructor``` 的参数对象数组第一位。
### lastArgs [field]
```kotlin
val lastArgs: Any?
```
<b>变更记录</b><br/><br/>
在 ```v1.0``` 添加<br/><br/>
<b>功能描述</b><br/><br/>
获取当前 Hook 对象 ```member``` 或 ```constructor``` 的参数对象数组最后一位。
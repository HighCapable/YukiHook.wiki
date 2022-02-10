# 文档说明
这里的文档将同步最新 API 版本的相关用法，请保持 ```YukiHookAPI``` 为最新版本以使用最新版本的功能。<br/><br/>
首个版本的功能将标记为 [v1.0]；<br/><br/>
后期新增加的功能将标记为 [v$version ```新增```]；<br/><br/>
后期修改的功能将被追加为 [v$old_version] [V$new_version ```修改```]；<br/><br/>
后期被作废的功能将标记为 [v$version ```作废```] 并会标注删除线。
# API 用法
## YukiHookAPI [object] [v1.0]
这是 ```YukiHookAPI``` 的 API 调用总类，Hook 相关功能的开始、Hook 相关功能的配置都在这里。
### Configs [object] [v1.0]
```kotlin
object Configs
```
对 API 相关功能的配置类。
#### debugTag [field] [v1.0]
```kotlin
var debugTag: String
```
模块在调用 ```logger``` 时打印的日志 ```TAG``` 名称，你可以方便地进行自定义，并可以在 ```Logcat``` 和 ```XposedBridge.log``` 中找到它们。
#### isDebug [field] [v1.0]
```kotlin
var isDebug: Boolean
```
默认为开启状态，开启后模块将会向 ```Logcat``` 和 ```XposedBridge.log``` 打印详细的 Hook 日志，关闭后仅会打印 ```E``` 级别的日志。
### configs [method] [v1.0]
```kotlin
fun configs(initiate: Configs.() -> Unit)
```
对 ```Configs``` 类实现了一个 ```lambda``` 方法体，你可以轻松的调用它进行配置。


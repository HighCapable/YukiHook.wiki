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
# API 用法
## YukiHookAPI [object]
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
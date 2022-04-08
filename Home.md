# 文档迁移说明
由于 Wiki 功能十分有限，而且还会加载不出来。<br/><br/>
此处的文档仅供参考并即将清空。<br/><br/>
文档正在重写中，预计近日发布。
# 简介
`YukiHookAPI` 是一个使用 `Kotlin` 重构的 `Xposed` `API`。<br/><br/>
`YukiHookAPI` 是一个 Hook API 框架，本身不提供任何 Hook 功能。
# 用途
`YukiHookAPI` 完全采用 `Kotlin` `lambda` 语法构建，抛弃原始不太友好的 `XposedHelper`，你可以使用它来轻松创建 Xposed 模块以及轻松实现自定义 Hook API。
# 支持语言
建议使用 `Kotlin`，框架部分代码构成同样兼容 `Java` 但基础 Hook 场景的实现可能完全无法使用，Wiki 全部的 Demo 和示例代码都将使用 `Kotlin` 进行描述，如果你完全不会使用 `Kotlin` 那你将有可能无法使用 `YukiHookAPI`。
# 快速开始
快速了解 `YukiHookAPI` 并集成到你的项目中。
## 集成依赖
在你的项目 `build.gradle` 中添加依赖。
- 示例如下
```gradle
repositories {
    google()
    mavenCentral()
    // ❗作为 Xposed 模块使用务必添加，其它情况可选
    maven { url "https://dl.bintray.com/kotlin/kotlin-eap" }
    // ❗作为 Xposed 模块使用务必添加，其它情况可选
    maven { url "https://api.xposed.info/" }
    // MavenCentral 有 2 小时缓存，若无法集成最新版本请添加此地址
    maven { url "https://s01.oss.sonatype.org/content/repositories/releases" }
}
```
在你的 app `build.gradle` 中添加 `plugin`。
- 示例如下
```gradle
plugins {
    // ❗作为 Xposed 模块使用务必添加，其它情况可选
    id 'com.google.devtools.ksp' version '<version>'
}
```
在你的 app `build.gradle` 中添加依赖。
- 示例如下
```gradle
dependencies {
    // 基础依赖
    implementation 'com.highcapable.yukihookapi:api:<version>'
    // ❗作为 Xposed 模块使用务必添加，其它情况可选
    compileOnly 'de.robv.android.xposed:api:82'
    // ❗作为 Xposed 模块使用务必添加，其它情况可选
    ksp 'com.highcapable.yukihookapi:ksp-xposed:<version>'
}
```
当前 `YukiHookAPI` 发布的 `version` 可在 `README.md` 中找到。<br/>
❗`api` 与 `ksp-xposed` 依赖的版本必须一一对应，否则将会造成版本不匹配错误。
## 作为 Xposed 模块使用
在你的 `AndroidManifest.xml` 中添加基础代码。
- 示例如下
```xml
<!-- 设置为 Xposed 模块 -->
<meta-data
    android:name="xposedmodule"
    android:value="true" />

<!-- 设置你的模块描述 -->
<meta-data
    android:name="xposeddescription"
    android:value="填写你的 Xposed 模块描述" />

<!-- 最低 Xposed 版本号 -->
<meta-data
    android:name="xposedminversion"
    // 若你正在使用 LSPosed，建议最低为 93
    android:value="93" />
```
在你的项目中创建一个 Hook 入口类，继承于 `YukiHookXposedInitProxy` 并加入注释 `InjectYukiHookWithXposed`。<br/><br/>
❗在默认配置情况下，你的入口类需要建立在你的包名的 hook 子包名下，假设你的包名为 `com.example.demo`，入口类应为 `com.example.demo.hook.MainHook`。
- 示例如下
```kotlin
@InjectYukiHookWithXposed
class MainHook : YukiHookXposedInitProxy {

    override fun onHook() = YukiHookAPI.encase {
        // Your code here.
    }
}
```
然后，你就可以开始编写 Hook 代码了。<br/><br/>
有关作为 Xposed 模块使用的相关配置详细内容，你可以[点击这里](https://github.com/fankes/YukiHookAPI/wiki/%E4%BD%9C%E4%B8%BA-Xposed-%E6%A8%A1%E5%9D%97%E4%BD%BF%E7%94%A8%E7%9A%84%E7%9B%B8%E5%85%B3%E9%85%8D%E7%BD%AE)继续阅读。
### 一个简单的 Hook 例子
假设，我们要 Hook `com.android.browser` 中的 `onCreate` 方法并弹出一个对话框。<br/><br/>
在 `encase` 方法体中添加代码。
- 示例如下
```kotlin
loadApp(name = "com.android.browser") {
    ActivityClass.hook { 
        injectMember { 
            method { 
                name = "onCreate"
                param(BundleClass)
                returnType = UnitType
            }
            afterHook {
                AlertDialog.Builder(instance())
                    .setTitle("Hooked")
                    .setMessage("I am hook!")
                    .setPositiveButton("OK", null)
                    .show()
            }
        }
    }
}
```
至此，`onCreate` 方法将被成功 Hook 并在 `com.android.browser` 中的每个 `Activity` 启动时弹出此对话框。<br/><br/>
那么，我想继续 Hook `onStart` 方法要怎么做呢？<br/><br/>
在刚刚的代码中，继续插入一个 `injectMember` 方法体即可。
- 示例如下
```kotlin
loadApp(name = "com.android.browser") {
    ActivityClass.hook { 
        injectMember { 
            method { 
                name = "onCreate"
                param(BundleClass)
                returnType = UnitType
            }
            afterHook {
                AlertDialog.Builder(instance())
                    .setTitle("Hooked")
                    .setMessage("I am hook!")
                    .setPositiveButton("OK", null)
                    .show()
            }
        }
        injectMember { 
            method { 
                name = "onStart"
                returnType = UnitType
            }
            afterHook {
                // Your function here.
            }
        }
    }
}
```
对于当前项目下没有的 `Class`，你可以使用 `stub` 方式或 `findClass` 方法来得到需要 Hook 的类。<br/><br/>
比如，我要得到 `com.example.demo.TestClass`。
- 示例如下
```kotlin
findClass(name = "com.example.demo.TestClass").hook {
    injectMember {
        // Your code here.
    }
}
```
若 `com.example.demo` 是你要 Hook 的 APP，那么写法可以更简单。
- 示例如下
```kotlin
findClass(name = "$packageName.TestClass").hook {
    injectMember {
        // Your code here.
    }
}
```
可不可以再简单一点呢？你还可以使用字符串类名直接创建一个 Hook。
- 示例如下
```kotlin
("$packageName.TestClass").hook {
    injectMember {
        // Your code here.
    }
}
```
### 异常处理
你可以处理 Hook 过程发生的异常。
- 示例如下
```kotlin
injectMember {
    // Your code here.
}.result {
    // 处理 Hook 开始时的异常
    onHookingFailure {}
    // 处理 Hook 过程中的异常
    onConductFailure { param, throwable -> }
    // 处理全部异常
    onAllFailure {}
    // ...
}
```
你还可以处理查找方法时的异常。
- 示例如下
```kotlin
method {
    // Your code here.
}.onNoSuchMethod {
    // Your code here.
}
```
### 状态监听
在使用 `XposedHelper` 的童鞋往往会在 Hook 后打印 `UnHook` 的方法确定是否 Hook 成功。<br/><br/>
在 `YukiHookAPI` 中，你可以用以下方法方便地重新实现这个功能。<br/><br/>
首先我们可以监听 Hook 已经准备开始。
- 示例如下
```kotlin
YourClass.hook {
    // Your code here.
}.onPrepareHook {
    loggerD(msg = "$instanceClass hook start")
}
```
然后，我们还可以对 Hook 的方法结果进行监听是否成功。
- 示例如下
```kotlin
injectMember {
    // Your code here.
}.onHooked { member ->
    loggerD(msg = "$member has hooked")
}
```
### 扩展用法
如果你的模块需要同时处理多个 APP 的 Hook 事件，你可以使用 `loadApp` 方法体来区分你要 Hook 的 APP。
- 示例如下
```kotlin
loadApp(name = "com.android.browser") {
    // Your code here.
}
loadApp(name = "com.android.phone") {
    // Your code here.
}
```
详细用法可[点击这里](https://github.com/fankes/YukiHookAPI/wiki/API-%E6%96%87%E6%A1%A3#loadapp-method)进行查看。
### 写法优化
为了使代码更加简洁，你可以删去 `YukiHookAPI` 的名称，将你的 `onHook` 入口写作 `lambda` 形式。
- 示例如下
```kotlin
override fun onHook() = encase {
    // Your code here.
}
```
### 判断自身激活状态
你可以使用 `isXposedModuleActive` 方法直接在模块中判断自身是否被激活。
- 示例如下
```kotlin
if(isXposedModuleActive) {
    // Your code here.
}
```
由于一些特殊原因，在太极中的模块无法使用标准方法检测激活状态。<br/><br/>
此时你可以在 `Activity` 中使用 `isTaiChiModuleActive` 判断自身是否被激活。
- 示例如下
```kotlin
if(isTaiChiModuleActive) {
    // Your code here.
}
```
若你想使用两者得兼的判断方案，`YukiHookAPI` 同样为你封装了方便的方式。<br/><br/>
此时你可以在 `Activity` 中使用 `isModuleActive` 判断自身是否在 Xposed 或太极中被激活。
- 示例如下
```kotlin
if(isModuleActive) {
    // Your code here.
}
```
若要了解更多可[点击这里](https://github.com/fankes/YukiHookAPI/wiki/API-%E6%96%87%E6%A1%A3#yukihookmodulestatus-class)进行查看。<br/><br/>
❗除了提供标准 API 的 Hook 框架之外，其它情况下模块可能都将无法判断自己是否被激活。<br/><br/>
至此，你就完成了对 `YukiHookAPI` 方法的基本使用和认识，有关 API 相关的详细用法，你可以[点击这里](https://github.com/fankes/YukiHookAPI/wiki/API-%E6%96%87%E6%A1%A3)继续阅读。
## 作为 Hook API 使用
### 集成方式
创建你的自定义 `Application`。<br/><br/>
❗无论使用任何 `Hook Framework`，你都需要加入其对接的 Xposed 依赖支持。<br/><br/>
❗若目标 `Hook Framework` 没有集成 Xposed API 你需要自行实现并对接 `XposedBridge`。<br/><br/>
在 `attachBaseContext` 中添加 `YukiHookAPI.encase` 方法。
- 示例如下
```kotlin
override fun attachBaseContext(base: Context?) {
    // 装载 Hook Framework
    //
    // Your code here.
    //
    // 装载 YukiHookAPI
    YukiHookAPI.encase(base) {
        // Your code here.
    }
    super.attachBaseContext(base)
}
```
然后，你就可以开始编写 Hook 代码了，方式与作为 Xposed 模块使用基本一致。<br/><br/>
有关作为 Hook API 使用的相关配置详细内容，你可以[点击这里](https://github.com/fankes/YukiHookAPI/wiki/%E4%BD%9C%E4%B8%BA-Hook-API-%E4%BD%BF%E7%94%A8%E7%9A%84%E7%9B%B8%E5%85%B3%E9%85%8D%E7%BD%AE)继续阅读。
### 特别说明
由于你使用了自定义的 Hook 框架而并非模块，以下功能将不再有效。<br/>
~~`YukiHookModuleStatus`~~ ~~`YukiHookModulePrefs`~~
# 写在最后
至此，你应当已经基本掌握 `YukiHookAPI` 的使用方式，你可以继续向下查看其它页面，了解具体的使用方法。
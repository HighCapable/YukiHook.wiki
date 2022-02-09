# R8
如果你使用的是 ```R8```，那么你无需对 ```YukiHookAPI``` 进行任何特殊配置。
# Proguard
如果你仍然在使用 ```Proguard```，你需要做一些规则配置。
- 在 ```proguard-rules.pro``` 添加如下代码
```proguard
-keep class com.highcapable.yukihookapi.hook.xposed.YukiHookModuleStatus {*;}
-keep class `这里填你的 HookEntryClass 入口类包名`_YukiHookXposedInit {*;}
```
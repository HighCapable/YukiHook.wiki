# 依赖配置
作为 Xposed 模块，YuKi Hook API 提供了一个自动处理程序。<br/><br/>
你需要在你的 ```build.gradle``` 中集成 ```com.highcapable.yukihookapi:yukihookapi-ksp-xposed``` 依赖的最新版本。
# 自定义处理程序
## InjectYukiHookWithXposed 注释
```kotlin
annotation class InjectYukiHookWithXposed(val sourcePath: String, val modulePackageName: String)
```
```InjectYukiHookWithXposed``` 注释是一个标记模块 Hook 入口的重要注释。<br/><br/>
❗在你当前项目中的所有 ```Class``` 标记中<b>只能存在一次</b>，若<b>存在多个声明自动处理程序<u>会在编译时抛出异常</u></b>，你可以自定义其相关参数。
### sourcePath 参数
```sourcePath``` 参数决定了自动处理程序自动查找并匹配你当前项目路径的重要标识，此参数的内容为相对路径匹配，默认参数为 ```src/main``` 。<br/><br/>
❗如果你的项目不在 ```...app/src/main...``` 或你手动使用 ```sourceSets``` 设置了项目路径，你就需要手动设置 ```sourcePath``` 参数，<b>否则自动处理程序将无法识别你的项目路径并<u>会在编译时抛出异常</u></b>。<br/><br/>
```sourcePath``` 使用的文件路径分隔符写法根据 ```Windows``` 和 ```Unix``` 将自动进行识别，使用 ```/``` 或 ```\``` 均可。
### modulePackageName 参数
完善中...
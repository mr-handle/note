# Gradle

- 官网：<https://gradle.org/>

- 选择Groovy还是Kotlin作为Gradle的DSL？
    - `推荐Kotlin`，Kotlin语法更接近java，学习成本更低，并且可以作为以后打算开发Android铺垫
    - 而Groovy，语法更加灵活，也就意味着各种写法都可以，学习成本更高，并且就只用在了Gradle上，不值得

## 安装Gradle

- 参考Spring Boot支持的Gradle版本

- 参考Idea支持的Gradle版本：`idea_home\plugins\gradle\lib`

- 参考Gradle支持的jdk版本，需要先安装jdk并配置好

推荐下载bin版，体积更小，文档和源码可以在页面查看；all版（完整版）包含了文档和源码，体积更大

貌似无论下载的是不是完整版，如果gradle项目用idea打开，可能是为了代码提示，idea还会下载gradle的源码包，慢得很

可以先点击终端打印的下载链接，手动在浏览器下载一次，然后idea的下载速度就上来了，不知道为什么

### 修改maven下载源

- 初始化脚本会按以下顺序查找和执行（同目录按文件名字母顺序执行）
    - 命令行：`-I / --init-script path/to/init.gradle(.kts)` 此命令可以重复从而加载并执行多个初始化脚本
    - `$GRADLE_USER_HOME/init.gradle(.kts)`
    - `$GRADLE_USER_HOME/init.d`目录下的所有`.init.gradle(.kts)`文件
    - `$GRADLE_HOME/init.d`目录下的所有`.init.gradle(.kts)`文件

顺便一提，`$GRADLE_USER_HOME`的默认值是`$HOME/.gradle`

为了兼顾多gradle版本和多初始化脚本的情况

最终在`$GRADLE_USER_HOME/init.d`目录下创建init.gradle(.kts)文件，内容如下

- gradle-9.x版本这样写

```groovy
settingsEvaluated { settings ->
    settings.dependencyResolutionManagement {
        // Android项目会将这里的仓库整合到settings.gradle的仓库配置
        // Java项目还是相当于全局配置
        repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS)
        // 项目依赖的下载地址
        repositories {
            mavenLocal()
            maven {
                name "aliyun";
                url "https://maven.aliyun.com/repository/public"
            }
            google()
            mavenCentral()
        }
    }
}

allprojects {
    // build.gradle构建脚本使用的依赖的下载地址，一般是各种插件的下载地址
    buildscript {
        repositories {
            mavenLocal()
            maven {
                name "aliyun";
                url "https://maven.aliyun.com/repository/public"
            }
            google()
            mavenCentral()
        }
    }
}
```

- gradle-9.9.2 用kotlin这样写

```kotlin
// $GRADLE_HOME/init.d/init.gradle.kts
// 全局插件仓库
settingsEvaluated {
    pluginManagement {
        repositories {
            maven {
                setUrl("https://maven.aliyun.com/repository/gradle-plugin")
            }
            maven {
                setUrl("https://maven.aliyun.com/repository/public")
            }
            mavenCentral()
            google()
            gradlePluginPortal()
        }
    }
}

// 全局依赖仓库
allprojects {
    repositories {
        maven {
            setUrl("https://maven.aliyun.com/repository/public")
        }
        maven {
            setUrl("https://maven.aliyun.com/repository/google")
        }
        mavenCentral()
        google()
    }
}
```

### 配置环境变量

- `GRADLE_HOME`
- `GRADLE_USER_HOME`
    - gradle的本地仓库路径和gradle wrapper的缓存路径、缓存的路径
    - 下载的依赖会存放在`GRADLE_USER_HOME/caches/modules-2/files-2.1`目录下
    - 除了依赖目录还有别的目录，千万不要指定为maven的repository路径，避免目录混乱
- `M2_HOME`，maven家目录，gradle默认会查找`~/.m2/repository`作为maven本地仓库路径，修改了maven本地仓库路径的话才需要定义

- 配置Path：`GRADLE_HOME\bin`

- 测试：`gradle -v`

### IDEA配置Gradle

- Settings->Build,Execution,Deployment->Gradle
    - Gradle user home，指定一个路径作为gradle的本地仓，gradle和maven的结构不一样，不要设置为maven本地仓库的路径
    - Build and run using，设置为IntelliJ IDEA，IDEA会对纯Java项目做优化，启动更快，如果构建有问题再改回默认Gradle
    - Run test using，设置为IntelliJ IDEA，不然用默认Gradle的话初始化测试都要等好几秒了，浪费时间
    - Distribution，设置为Local installation，并选择本地安装的gradle家目录
    - Gradle JVM，设置为本地安装的JDK即可

## 创建一个java项目

```sh
# 创建一个目录
mkdir my-project

# 进入目录
cd my-project

# 根据交互进行操作
gradle init
```

因为gradle的版本兼容性很差，项目默认是用wrapper的，并且官方也推荐用wrapper

当执行`./gradlew 任务名`时，gradle会根据gradle-wrapper.properties的设置从网络下载一个特定版本的gradle

如果下载失败，由于已经生成了一个特定的下载目录（$HOME$/.gradle/wrapper/dists/gradle-版本-bin/哈希码）

可以把该目录下的xxx.part文件删了，然后把本地下载好的gradle压缩包（gradle-版本-bin.zip）复制到该目录下，它会自动解压的

如果有初始化脚本，记得也将init.gradle(.kts)复制到gradle-wrapper对应的gradle发行版里面

这样一来，只要本地的gradle和gradle-wrapper的gradle版本一样，无论使用`gradle 任务名`还是`./gradlew 任务名`都是可以的

然后用idea打开该项目

`gradle init` 生成的是多项目结构，用idea创建gradle项目生成的结构更加接近maven

## Gradle项目目录结构

- Gradle项目默认目录结构和Maven项目的一致，都是基于约定大于配置

- gradlew、gradlew.bat执行的是gradle/wrapper里面指定版本的gradle指令，不是本地安装的gradle的指令

- 如果要执行的是本地安装的gardle的指令，gradle/wrapper，gradlew、gradlew.bat，这三个玩意是用不到的，是可以删了的

- project-root
    - gradle，封装包装器文件夹
        - wrapper 包含jar文件和Gradle Wrapper配置文件
            - gradle-wrapper.jar
                - 这是一个包含Gradle Wrapper代码的小JAR文件
                - 如果没有安装Gradle，它负责为项目下载并安装正确版本的Gradle
            - gradle-wrapper.properties
                - 这个文件包含Gradle Wrapper的配置属性
                - 比如发行版URL（从哪里下载Gradle）和发行版类型（ZIP或TARBALL）
        - libs.versions.toml 版本目录，它在中心位置为依赖项定义一组版本
    - gradlew，包装器在非Windows系统的启动脚本
        - 这是一个shell脚本（基于unix的系统）
        - 它作为gradle-wrapper.jar的包装器
        - 它用于在基于unix的系统上执行Gradle任务，而无需手动安装Gradle
    - gradlew.bat，包装器在Windows系统的启动脚本
        - 这是一个批处理脚本（Windows）
        - 与gradlew的目的相同，但在Windows系统上使用
    - src
        - main
            - java
            - resources
            - webapp，war工程才有这个目录
                - WEB-INF
                    - web.xml
                - index.jsp
        - test
            - java
            - resources
    - build.gradle，构建脚本，类似maven的pom.xml
    - settings.gradle，配置文件，定义项目和子项目名称信息，一个项目只能有一个此文件（子项目是没有这个文件的）
    - gradle.properties 项目特定的Gradle配置属性
    - build，存放执行任务后生成的输出，如执行编译后生成的字节码，执行jar打成的包、测试报告等，类似maven的target目录
    - `.gradle` 由Gradle生成的项目专用缓存目录
        - 9.9.2
        - 9.9.3
        - 上面两个`.gradle`子目录，是特定版本的gradle的缓存（例如，支持增量构建）

注意，不要去改动gradle-wrapper.jar、gradle-wrapper.properties、gradlew、gradlew.bat这几个文件

```sh
# 如果不小心删除了gradle-wrapper相关文件（gradle-wrapper.jar、gradle-wrapper.properties、gradlew、gradlew.bat）
# 可以执行下面的命令重新生成（前提是本地已经安装有gradle）
# :wrapper 冒号是项目分隔符，这里表示在根项目执行wrapper任务
# 由于wrapper任务本就在根项目，因此是可以将冒号去掉的，表示在当前项目上下文执行任务
gradle :wrapper

# 更新gradle-wrapper的gradle版本
./gradlew :wrapper --gradle-version 7.2
```

注意，build.gradle(.kts)和settings.gradle(.kts) 不要把它当成一个单纯的kotlin脚本文件，它是一个配置文件！

比如下面的配置

```kotlin
plugins {
    id("java")
}
```

如果把它当成一个单纯的kotlin脚本文件，用 `kotlin build.gradle.kts` 执行它

那么该文件从上往下执行，遇到plugins函数，执行具体的函数体id("java")，它返回PluginDependenciesSpec对象，然后就执行完了，没然后了

实际上是这样的，比如你执行`gradle classes` 命令

会创建一个Gradle守护进程，它根据配置文件名（后缀），用对应的语言语法规则解析这个配置文件的内容

最终构建构建任务图，然后执行classes对应的任务

## Gradle常用命令

gradle命令要在含有build.gradle(.kts)的目录执行

```sh
# 命令格式
# 除了一些任务特定的选项参数要放在任务名之后，其它选项参数可以在任务名之前或者之后
gradle [taskName1 taskName2...] [--option-name...]

# 也可以用--作为gradle内置选项和任务名的分隔符
gradle [--built-in-option-name...] -- 任务名 [--task-option-name...]

# 作为gradle内置选项
gradle mytask --profile

# 作为mytask选项
gradle -- mytask --profile=value

# 启动项目
gradle run

# 删除构建目录（build目录）
gradle clean

# 查看可用的命令
gradle task

# 查看gradle daemon运行状态
gradle --status

# 停止gradle daemon运行
gradle --stop

# 设置gradle daemon空闲多久后退出，默认10800000 (3 hours)
-Dorg.gradle.daemon.idletimeout=(number of milliseconds)

# 对于接受值的选项，为了清晰起见，使用等号（=）
# 启用verbose模式，打印更多任务执行的信息
# 想要永久启用，添加org.gradle.console=verbose 到 gradle.properties文件
gradle compileJava --console=verbose

# 有些选项是开关形式的，并且具有相反的形式，例如，启用或禁用构建缓存
# 想要永久启用，添加org.gradle.caching=true 到 gradle.properties文件
gradle build --build-cache
gradle build --no-build-cache

# 显示当前项目任务列表
# --all 包括默认隐藏的内部任务和生命周期任务
gradle tasks [--all]

# 只列出当前项目属于指定group的任务
gradle tasks --group="build setup"

# 列出当前项目每个任务的来源（谁在哪注册的，如构建脚本或者插件）
gradle tasks --provenance

# 可以使用--types或--no-types显示或隐藏任务类型
gradle tasks --types

# 打印指定任务的详细信息
gradle help --task 任务名

# 打印一堆Extension信息
gradle kotlinDslAccessorsReport

# 打印指定任务的类型
gradle help --task 任务名

# 可以用 -x 或 --exclude-task 排除要执行的任务
gradle dist --exclude-task test

# 强制执行任务，可以使用gradle内置的任务选项 --rerun 或任务选项 --rerun-tasks
# 它会忽略up-to-date检查，功能有点类似 gradle clean test，但没有删除构建输出结果
gradle test --rerun-tasks

# 任务失败也继续执行任务
gradle test --continue

# 列出当前项目的子项目
gradle projects

# 列出当前项目的依赖
gradle dependencies

# 列出当前项目的构建环境信息，如使用的jdk
gradle buildEnvironment

# 深入了解某个依赖项
# --configuration 依赖项的配置，如：compileClasspath
gradle dependencyInsight --dependency 依赖项 [--configuration compileClasspath]

# 列出当前项目的properties信息
gradle -q api:properties

# 也可以查询指定的属性信息
gradle -q api:properties --property allprojects
```

### 日志选项

#### 日志级别

默认 lifecycle

```sh
# 通过属性设置
-Dorg.gradle.logging.level=(quiet,warn,lifecycle,info,debug)

# 通过选项设置
-q, --quiet
-w, --warn
-i, --info
-d, --debug
```

在构建错误时,不会将堆栈记录打印到控制台

只有在出现内部例外情况时,才会打印堆栈

就算是debug级别也不会打印错误堆栈，可以下面的写法来打印错误堆栈

```sh
# -s, --stacktrace 会截断错误堆栈
org.gradle.logging.stacktrace=all

# -S, --full-stacktrace 打印完整堆栈
org.gradle.logging.stacktrace=full
```

#### 标准输出和Gradle的日志级别

标准输出默认对应quiet日志级别

```kotlin
// 标准输出对应info日志级别，在评估阶段重定向
logging.captureStandardOutput(LogLevel.INFO)
println("A message which is logged at INFO level")

tasks.register("logInfo") {
    // 标准输出对应info日志级别，在执行阶段重定向
    logging.captureStandardOutput(LogLevel.INFO)
    doFirst {
        println("A task message which is logged at INFO level")
    }
}
```

#### 日志格式

默认auto

```sh
# 通过属性设置
-Dorg.gradle.console=(auto,plain,colored,rich,verbose)

# 通过选项设置
--console=(auto,plain,colored,rich,verbose)
```

#### 显示/隐藏警告

默认 summary

```sh
# 通过属性设置
-Dorg.gradle.warning.mode=(all,fail,none,summary)

# 通过选项设置
--warning-mode=(all,fail,none,summary)
```

### 环境选项

`--project-cache-dir` 指定项目缓存路径，默认是根项目的`.gradle`目录

`-D, --system-prop` 设置JVM的系统属性，如：-Dmyprop=myvalue

`-P, --project-prop` 设置根项目的项目属性，如：-Pmyprop=myvalue

`-Dorg.gradle.jvmargs` Gradle属性，设置JVM参数

`-Dorg.gradle.java.home` Gradle属性，设置JDK家目录

### 其它命令

|命令|说明|
|:-|:-|
|classes|编译业务代码和配置文件|
|test|编译测试代码，生成测试报告|
|build|构建项目，默认会执行classes、test，以及打包|
|build -x test|跳过测试构建项目|

### 在多项目构建中执行任务

```sh
# :也可以用于分隔子项目名和任务名
# 在根项目执行时，下面两个命令是等效的
gradle :subproject:taskName
gradle subproject:taskName

# 在根项目执行任务，会最终在每个子项目执行该任务
# 但有一些任务，如 help 或 dependencies，只会在当前项目执行
gradle test

# 如果在任务名前加了冒号，则只在根项目执行该任务
gradle :exampleTask --exampleOption=exampleValue

# 在子项目里面执行某个任务，方法一，如果本地安装了gradle
cd subproject
gradle taskName

# 在子项目里面执行某个任务，方法二，使用gradle wrapper的相对路径
../gradlew taskName
```

## settings.gradle.kts

settings文件的基础目的就是定义项目结构，通常用来添加子项目到构建中，因此

对于单项目构建，settings文件是可选的

对于多项目构建，settings文件必须存在并且声明所有子项目

`settings.gradle.kts` 是构建的入口点，Gradle会实例化一个`settings`对象

`rootProject.name`实际上就是`settings.rootProject.name`的简写

```kotlin
// 定义项目名称
rootProject.name = "gradle-demo"
```

### 配置子项目

```kotlin
// 如果有子项目，通过指定子项目目录来包含它们
// 将其添加到构建列表中
include("app1")
include("app2")

// 也可以写在一起
include("app1", "app2")
```

### 配置全局插件

主要用于全局插件，单项目很少使用

```kotlin
plugins { 
    // id("org.springframework.boot") 返回的是 PluginDependenciesSpec 对象
    // version 是 PluginDependenciesSpec 中的中缀函数
    // 实际上是 id("org.springframework.boot").version("4.2.0") 的中缀函数简写
    id("org.springframework.boot") version "4.2.0"
    id("io.spring.dependency-management") version "1.1.7"
}
```

### 配置插件仓库和依赖仓库

插件仓库和依赖仓库虽然可以写在里面，不过更推荐在`build.gradle.kts`中进行配置

```kotlin
// 全局插件仓库
pluginManagement {
    repositories {
        maven {
            setUrl("https://maven.aliyun.com/repository/public")
        }
        // Gradle插件仓库
        gradlePluginPortal()
        // Google插件仓库
        // google()
    }
}

// 全局依赖仓库
dependencyResolutionManagement {
    // 这种写法目前还在孵化阶段，但是官方推荐使用
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS)
    repositories {
        maven {
            setUrl("https://maven.aliyun.com/repository/public")
        }
    }
}
```

## build.gradle.kts

每个Gradle构建至少包含一个build文件

对于多项目构建，每个子项目通常都有自己的build文件

构建脚本在构建的配置阶段进行评估，它们作为定义（子）项目的构建逻辑的主要入口点

- 除了应用插件和设置约定属性，构建脚本还可以
    - 声明依赖
    - 配置任务
    - 引用共享设置（来自版本目录或约定插件）

- 在每个build文件中，通常会指定：
    - 插件，用来扩展Gradle任务的功能，例如编译代码，运行测试，打包
    - 依赖，项目用到的外部库和工具，包含两类依赖
        - Gradle和构建脚本依赖：包含Gradle自身或构建脚本逻辑用到的插件和库
        - 项目依赖：项目源码编译和运行用到的库

Gradle会实例化一个`project`对象

`group`实际上就是`project.group`的简写

- project对象包含以下常见属性
    - plugins 项目使用的插件列表
    - group 项目组
    - version 项目版本
    - repositories 依赖仓库
    - dependencies 依赖列表
    - name 项目（目录）名称
    - path 项目的完全限定名称
    - description 项目描述
    - layout 通过此对象的属性可以访问项目中的各种关键位置

```kotlin
// build/app的规范化的绝对路径
// dir里面定义子目录
layout.buildDirectory.dir("app").get().toString()
```

### 添加插件

Gradle建立在一个灵活的插件系统上

Gradle提供了诸如依赖解析、任务编排和增量构建等核心基础设施

如果想要扩展Gradle的功能，就需要额外安装插件

- 插件是一种可重用的软件，为Gradle构建系统提供额外的功能，它可以
    - 向构建中添加新任务，如compileJava 或 test
    - 添加新的配置，如implementation 或 runtimeOnly
    - 贡献DSL元素，如application {} 或 publishing {}

- 列举一些常用插件
    - java-library
        - 编译java源码，生成Javadoc，打包字节码文件为jar
        - 添加任务：compileJava, javadoc, jar

插件分为Gradle核心插件、Gradle社区插件和自定义/本地插件

Gradle核心插件是包含在Gradle发行版本身中的一组插件，这些插件提供了构建和管理项目的基本功能

在构建运行的时候会自动下载声明的Gradle社区插件

每个插件都包含了一个或多个任务，添加了插件后，就可以执行其提供的任务

Gradle核心插件不用指定版本，非Gradle核心插件要指定版本

id和version相当于插件的坐标

添加一个插件称为应用插件，并使附加功能可用

```kotlin
// 写法
plugins {
    id("«plugin id»").version("«plugin version»")
}

// 例子
plugins {
    // 核心插件
    id("java-library")
    // 社区插件
    id("com.diffplug.spotless").version("6.25.0")
    // 自定义插件
    id("my.custom-conventions")
}
```

```kotlin
// kotlin的lambda写法
// plugins是一个方法
plugins {
    // 指定使用的插件
    // java插件包含编译、测试等各种任务
    id("java")
    // 隐式地添加了java插件
    // 包含java插件的全部功能并且支持生成可执行应用程序
    id("application")
    
    // id("org.springframework.boot") 返回的是 PluginDependenciesSpec 对象
    // version 是 PluginDependenciesSpec 中的中缀函数
    // 实际上是 id("org.springframework.boot").version("4.2.0") 的中缀函数简写
    id("org.springframework.boot") version "4.2.0"
    id("io.spring.dependency-management") version "1.1.7"
}
```

#### 配置java插件

当添加了java插件后，可以对java插件进行配置

```kotlin
plugins {
    id("java")
}

java {
    // 写法一
    // 相当于 javac -source 27 -target 27
    // 依赖当前运行 Gradle 的 JDK
    sourceCompatibility = JavaVersion.VERSION_27
    targetCompatibility = JavaVersion.VERSION_27

    // 写法二
    // 自动查找或下载指定版本的 JDK
    // 新项目首选这种写法
    toolchain {
        languageVersion = JavaLanguageVersion.of(27)
    }
}

tasks.withType<JavaCompile>().configureEach {
    // 设置编译编码
    options.encoding = "UTF-8"
    // -Xlint:unchecked 未检查/不安全操作警告
    // -Xlint:deprecation 已废弃（Deprecated）API 警告
    options.compilerArgs.addAll(listOf("-Xlint:unchecked", "-Xlint:deprecation"))
}
```

#### 配置application插件

```kotlin
application {   
    // Define the main class for the application.
    mainClass = "org.example.App"
}
```

#### 配置项目插件仓库和依赖仓库

##### Java 项目

```kotlin
repositories {
    // 使用maven本地仓，不建议设置
    // mavenLocal()
    // 阿里云仓库
    maven {
        name = "aliyun"
        url = uri("https://maven.aliyun.com/repository/public")
        // 或者
        // setUrl("https://maven.aliyun.com/repository/public")
    }
    // Maven Central 用来兜底
    mavenCentral()
}

buildscript {
    repositories {
        // 使用maven本地仓，不建议设置
        // mavenLocal()
        // 阿里云仓库
        maven {
            name = "aliyun"
            url = uri("https://maven.aliyun.com/repository/public")
            // 或者
            // setUrl("https://maven.aliyun.com/repository/public")
        }
        // Maven Central 用来兜底
        mavenCentral()
    }
}
```

##### Android 项目

```kotlin
repositories {
    // 使用maven本地仓，不建议设置
    // mavenLocal()
    // 阿里云的 Google 专属镜像
    maven {
        setUrl("https://maven.aliyun.com/repository/google")
    }
    // 阿里云的常规库镜像
    maven {
        setUrl("https://maven.aliyun.com/repository/public")
    }
    // Maven Central 用来兜底常规库
    mavenCentral()
    // Google 官方仓库用来兜底 Android 库
    google()
}

buildscript {
    repositories {
        // 使用maven本地仓，不建议设置
        // mavenLocal()
        // 阿里云的 Google 专属镜像
        maven {
            setUrl("https://maven.aliyun.com/repository/google")
        }
        // 阿里云的常规库镜像
        maven {
            setUrl("https://maven.aliyun.com/repository/public")
        }
        // Maven Central 用来兜底常规库
        mavenCentral()
        // Google 官方仓库用来兜底 Android 库
        google()
    }
}
```

### 添加依赖

Gradle中的依赖项是按bucket（桶）分组的，这些桶被称为configuration（配置）

这些配置定义了何时、何地以及如何使用依赖

当添加了特定的插件后，Gradle自动为项目创建正确的配置，并使它们可用

例如添加了java 或 java-library插件，Gradle自动添加配置，

如implementation, api, compileOnly, runtimeOnly, 和 testImplementation

因此你可以在正确的地方声明依赖而无需额外的设置

```sh
# 查看app项目的依赖
# dependencies 任务名
./gradlew :app:dependencies
```

- 添加依赖写法

```kotlin
dependencies {
    // GOOD: single-string notation
    implementation("org.springframework.boot:spring-boot-starter-web:4.2.0")

    // 分开这样写
    // BAD: map notation
    // Gradle 9.1.0 开始标记废弃，Gradle 10 开始不能这么写了
    implementation(group = "com.google.guava", name = "guava", version = "32.1.2-jre")
    implementation("org.springframework.boot", "spring-boot-starter-web", "4.2.0")
    
    // 始终使用最新版本，不推荐
    implementation("org.springframework.boot:spring-boot-starter-web:+")
    implementation("org.springframework.boot", "spring-boot-starter-web", "+")

    // 导入项目根目录下lib目录中的jar依赖
    implementation(files("lib/file.jar", "lib/file2.jar"))

    // 导入项目根目录下lib目录中所有的jar依赖
    implementation(fileTree("lib"))

    implementation("org.springframework.boot:spring-boot-starter-data-redis") {
        // 排除指定组名的所有依赖
        // exclude("io.lettuce")
        // 排除指定组名和模块名的依赖
        exclude("io.lettuce", "lettuce-core")
    }
    
    testImplementation(platform("org.junit:junit-bom:6.0.0"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

```kotlin
// kotlin的lambda写法
// plugins是一个方法
plugins {
    // 指定使用的插件
    // java插件包含编译、测试等各种任务
    // 官方插件不用指定版本，非官方插件要指定版本
    id("java")
}

// 项目的group和version
group = "com.handle"
version = "1.0-SNAPSHOT"

// 配置仓库
repositories {
    mavenCentral()
}

// 配置依赖
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.0"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

// 测试任务配置
tasks.test {
    useJUnitPlatform()
}
```

## Gradle User Home 目录

Gradle使用两个主要目录来执行和管理它的工作：Gradle User Home目录和项目根目录

Gradle User Home在Linux的默认目录：`~/.gradle`，可以通过环境变量GRADLE_USER_HOME来设置它

用来存储全局配置属性、初始化脚本、缓存和日志文件

- Gradle User Home大致上有以下子目录/文件
    - caches 全局缓存目录（用于所有与项目无关的内容）
        - 9.9.2 特定版本的缓存（例如，支持增量构建）
        - 9.9.3 特定版本的缓存（例如，支持增量构建）
        - ...
        - jars-9 共享缓存（例如，用于依赖项的artifacts）
        - modules-2 共享缓存（例如，用于依赖项的artifacts）
    - daemon Gradle Daemon的注册表和日志
        - 9.9.2
        - 9.9.3
        - ...
    - jdks 工具链支持下载的jdk
        - ...
        - jdk-14.0.2+12
    - wrapper
        - dists 由Gradle Wrapper下载的gradle发行版
            - gradle-9.9.2-all
            - gradle-9.9.3-bin
                - 哈希码
                    - gradle-9.9.3
                    - gradle-9.9.3-bin.zip
                    - gradle-9.9.3-bin.zip.lck
                    - gradle-9.9.3-bin.zip.ok
    - init.d 全局初始化脚本
        - init.gradle.kts
    - gradle.properties 全局Gradle配置属性

## 使用版本目录

版本目录提供了一种集中和一致的方式来管理整个构建中的依赖项坐标和版本

- 版本目录通常包含4个部分
    - [versions] 声明给插件和库引用的版本号
    - [libraries] 定义构建文件使用的库
    - [bundles] 定义一组依赖
    - [plugins] 定义插件

在项目根目录创建文件：gradle/libs.versions.toml

```toml
[versions]
guava = "32.1.2-jre"
junit-jupiter = "5.11.3"
juneau = "8.2.0"

[libraries]
guava = { group = "com.google.guava", name = "guava", version.ref = "guava" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit-jupiter" }
juneau-marshall = { group = "org.apache.juneau", name = "juneau-marshall", version.ref = "juneau" }
```

- 然后就可以通过`libs`访问器添加这些依赖

```kotlin
dependencies {
    implementation(libs.guava)

    // 由于连字符“-”是特殊字符，要变成“.”
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")

    api(libs.juneau.marshall)
}
```

### Lombok配置

```kotlin
dependencies {
    compileOnly("org.projectlombok:lombok:1.18.48")
    annotationProcessor("org.projectlombok:lombok:1.18.48")
    testCompileOnly("org.projectlombok:lombok:1.18.48")
    testAnnotationProcessor("org.projectlombok:lombok:1.18.48")
}
```

## Gradle依赖

### Gradle依赖类型

- implementation不支持依赖传递，api支持依赖传递
- 除了模块间依赖引用其它情况优先使用implementation

|依赖类型|说明|用例|
|:-|:-|:-|
|compileOnly|for dependencies that are necessary to compile your production code but shouldn’t be part of the runtime classpath，Java插件提供，只在编译期需要|Lombok|
|runtimeOnly (supersedes runtime)|only used at runtime, not for compilation，Java插件提供，只在运行期需要|数据库驱动|
|implementation (supersedes compile)|used for compilation and runtime，Java插件提供，编译、运行都需要|spring-context|
|testCompileOnly|same as compileOnly except it’s for the tests，Java插件提供，只在测试类编译期需要||
|testRuntimeOnly|test equivalent of runtimeOnly，Java插件提供，只在测试类运行期需要||
|testImplementation|test equivalent of implementation，Java插件提供，测试类编译、运行都需要||
|providedCompile|war插件提供支持，编译、测试需要，运行时由容器提供支持，无需打入war包中|servlet-api、jsp-api|
|api|Java Library Plugin offers two additional configurations,for dependencies that are required for compiling both the module and any modules that depend on it，java-library插件提供，支持依赖传递，编译和运行期需要||
|compileOnlyApi|Java Library Plugin offers two additional configurations,for dependencies that are required for compiling both the module and any modules that depend on it，java-library插件提供，被依赖模块和依赖模块，编译期需要，运行期不需要||

### Gradle依赖写法

- 直接依赖

```groovy
dependencies {
    // 简写
    implementation 'org.springframework.boot:spring-boot:3.3.5'

    // 遍历所有仓库用最新版本，属于动态版本声明，不建议使用
    implementation 'org.springframework.boot:spring-boot:+'

    // 全写
    implementation group: 'org.springframework.boot', name: 'spring-boot', version: '3.3.5'
}
```

- 项目依赖

```kotlin
// 这个项目要在setting.gradle中声明才可以
implementation(project(":subProjectName"))
```

```groovy
dependencies {
    // 这个项目要在setting.gradle中声明才可以
    implementation project(':subproject01')
}
```

- 本地依赖

```groovy
dependencies {
    // 假设项目根目录下有个lib文件夹存放了各种jar包
    implementation files('lib/xxx1.jar', 'lib/xxx2.jar')
    implementation fileTree('dir':'lib', includes:['*.jar'], excludes:['*.war'])
}
```

```groovy
// 实际上是dependencies({})的另一种写法
dependencies {
    
    // Use JUnit Jupiter for testing.
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.3'

    implementation 'org.springframework.boot:spring-boot:3.3.5'
}
```

- 传递依赖

```kotlin
plugins {
    // 首先引入插件
    id("java-library")
}

dependencies {
    // 假设子项目a依赖b，b依赖c
    // 由于implementation不支持依赖传递，因此子项目a是不能使用c的
    // 而用api，在子项目a中这样写就可以使用c了
    api(project(":b"))
}
```

## Gradle依赖冲突解决

- 默认采用最新版本（官方默认的方式就够了）

- exclude排除依赖

```groovy
dependencies {
    implementation('org.springframework.boot:spring-boot:3.3.5') {
        // 支持如下排除写法
        exclude group: 'org.slf4j'
        exclude module: 'slf4j-api'
        exclude group: 'org.slf4j',module: 'slf4j-api'
    }
    // 排除后手动引入
    implementation 'org.slf4j:slf4j-api:1.4.0'
}
```

- 不允许依赖传递，不建议使用

```groovy
dependencies {
    implementation('org.springframework.boot:spring-boot:3.3.5') {
        transitive(false)
    }
}
```

- 强制使用某个版本，官方推荐

```kotlin
dependencies {
    // 加两个英文感叹号
    implementation("org.slf4j:slf4j-api:1.4.0!!")

    // 或者这种写法
    implementation("org.slf4j:slf4j-api:1.4.0") {
        version {
            strictly("1.4.0")
        }
    }
}
```

```groovy
dependencies {
    // 加两个英文感叹号
    implementation 'org.slf4j:slf4j-api:1.4.0!!'

    // 或者这种写法
    implementation('org.slf4j:slf4j-api:1.4.0') {
        version {
            strictly("1.4.0")
        }
    }
}
```

- 配置遇到依赖冲突的时候，构建失败

```groovy
configuration.all() {
    Configuration configuration -> configuration.resolutionStrategy.failOnVersionConflict()
}
```

## buildSrc模块

在Gradle中有一个特殊机制

可以创建一个名为buildSrc的模块

它支持自定义能够在kts脚本中使用的内容

buildSrc模块不能在settings.gradle中include，它是自动加载的

### 自定义仓库

- 创建buildSrc模块
- 删掉include该模块的语句

- 在buildSrc模块的build.gradle.kts中

```kotlin
plugins {
    // 这是使用插件名称来应用插件的写法，只有核心插件才有这种写法
    // 因为插件名称包含特殊字符（连字符-），因此要用反引号包裹
    `kotlin-dsl`
}
```

- 创建目录src/main/kotlin，在该目录下创建文件MyFile.kt

```kotlin
import org.gradle.api.artifacts.dsl.RepositoryHandler

// 自定义一个仓库
fun RepositoryHandler.alibaba() = maven {
    setUrl("https://maven.aliyun.com/repository/public")
}
```

- 然后在父项目可以这样引用这个自定义仓库

```kotlin
subprojects {
    repositories {
        alibaba()
    }
}
```

### 自定义版本管理

- 在src/main/kotlin目录下创建对象Version.kt

```kotlin
import org.gradle.api.JavaVersion

object Version {
    val sourceVersion = JavaVersion.VERSION_27
    val targetVersion = JavaVersion.VERSION_27
    val springBootVersion = "4.2.0"
}
```

- 在父项目可以这样引用

```kotlin
subprojects {
    apply(plugin = "java")
    configure<JavaPluginExtension> {
        sourceCompatibility = MyVersion.sourceVersion
        targetCompatibility = MyVersion.targetVersion
    }
}
```

- 在别的子项目中这样引用

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:${MyVersion.springBootVersion}")
}
```

### 自定义插件

```kotlin
package com.handle.plugin

import org.gradle.api.Plugin
import org.gradle.api.Project

class MyPlugin : Plugin<Project> {
    // 插件应用时会直接调用apply方法
    override fun apply(target: Project) {
        println("MyPlugin 被加载了")

        // 可以在这里注册任务
        target.tasks.register("myTask") {
            doFirst {
                println("myTask 执行了")
            }
        }
    }
}
```

- 在buildSrc模块的build.gradle.kts中

```kotlin
// 声明自定义插件
gradlePlugin {
    plugins {
        create("myPlugin") {
            // 插件ID
            id = "my-plugin"
            // 插件实现类
            implementationClass = "com.handle.plugin.MyPlugin"
        }
    }
}
```

- 在别的子项目中使用

```kotlin
plugins {
    id("my-plugin")
}
```

## 构建缓存

增量构建是一种很好的优化，有助于避免已经完成的工作

如果开发人员不断更改单个文件，则可能不需要重新构建项目中的所有其他文件

但是，当同一个开发人员切换到上周创建的新分支时会发生什么？

文件被重新构建，即使开发人员正在构建以前已经构建过的东西

这就是构建缓存有用的地方

```sh
# 启用构建缓存
# 当构建缓存被用来重新填充本地目录时，任务被标记为FROM-CACHE
# 一旦重新填充了本地目录，下一次执行将把任务标记为updated而不是FROM-CACHE
./gradlew compileJava --build-cache

# 禁用构建缓存
./gradlew compileJava --no-build-cache
```

构建缓存所在目录：`~/.gradle/caches/`

Gradle会定期清除本地构建缓存目录（最近没有使用）

远程缓存：Gradle提供了一个免费的Docker镜像（只有一个构建缓存节点），对于生产级部署，官方推荐Develocity

## 构建扫描

构建扫描是运行构建时捕获的元数据的表示形式

Gradle捕获您的构建元数据并将其发送到构建扫描服务

然后，该服务将元数据转换为您可以分析并与他人共享的信息

在对构建进行故障排除、协作或优化性能时，Build Scan收集的信息可能是非常宝贵的资源

```sh
# 启用构建扫描
# 系统可能会提示您同意使用生成扫描的条款
./gradlew build --scan

# 指定构建扫描服务器，替代默认的Develocity
./gradlew build --develocity-url=https://develocity.example.com

# 指定 Develocity 插件版本，必须是4.4.0及以后的版本
./gradlew build --develocity-url=https://develocity.example.com --develocity-plugin-version=4.5.0

# 也可以通过环境变量的方式指定
export COM_GRADLE_DEVELOCITY_URL=https://develocity.example.com
export COM_GRADLE_DEVELOCITY_PLUGIN_VERSION=4.5.0
./gradlew build --scan

# 等价的Gradle属性是com.gradle.develocity.url 和 com.gradle.develocity.plugin.version
```

## 生命周期钩子

Gradle项目构建流程
    - 开始构建
    - 初始化 执行settings.gradle
    - 配置项目 执行build.gradle
    - Task准备完成
    - 执行阶段 执行Task中的行为
    - 结束构建

如果希望在Gradle的整个生命周期中的不同时段执行一些操作

可以使用官方提供的生命周期钩子函数

- 构建初始阶段
    - `gradle.settingsEvaluated`
        - 完成项目的配置阶段之后调用
        - 只能定义在setting.gradle或init.gradle脚本中
    - `gradle.projectsLoaded`
        - 所有项目加载之后调用
        - 只能定义在setting.gradle或init.gradle脚本中

- 配置阶段
    - `gradle.beforeProject`
        - 每个项目完成配置之前调用
        - 只能定义在setting.gradle或init.gradle脚本中
    - `gradle.afterProject` 每个项目完成配置之后调用
    - `gradle.projectsEvaluated` 所有项目全部完成配置之后调用
    - `gradle.taskGraph.whenReady` 全部任务图已经构建完成可以就绪后调用

- 执行阶段
    - 视频里面列举的几个函数已经废弃了，后面有空看文档补充吧

```kotlin
gradle.settingsEvaluated {
    println("开始构建")
}

// 已经废弃，不建议使用
gradle.buildFinished {
    println("构建结束")
}

// 下面只是演示生命周期钩子的使用
// beforeTask和afterTask已经废弃，不推荐使用了
var time: Long = 0
gradle.taskGraph.beforeTask {
    time = System.currentTimeMillis()
}
gradle.taskGraph.afterTask {
    val useTime = System.currentTimeMillis() - time
    println("任务： $name 执行耗时：${useTime}ms")
}
```

## 项目发布

可以将Gradle项目发布到Maven仓库中

- 插件

```kotlin
plugins {
    id("java")
    // 发布插件
    id("maven-publish")
}
```

- 发布配置

```kotlin
publishing {
    publications {
        create<MavenPublication>("myMavenPublication") {
            groupId = "com.handle"
            artifactId = "demo"
            version = "1.0.0"
            // 发布为jar包
            from(components["java"])

            // 版本映射
            versionMapping {
                // 对于 API 用途，从 runtimeClasspath 的解析结果中获取版本
                usage("java-api") {
                    fromResolutionOf("runtimeClasspath")
                }
                // 对于运行时用途，从解析结果中获取版本
                usage("java-runtime") {
                    fromResolutionResult()
                }
            }
        }
    }
    repositories {
        // 发布到Maven本地仓库
        mavenLocal()
    }
}
```

如果使用的是idea，就可以在右边gradle面板的publishing里面看到publishing任务，执行就可以了

如果只发布到maven本地仓库，执行publishToMavenLocal任务就可以了

publishToMavenLocal任务构建POM文件和要发布的工件，然后将它们安装到本地Maven本地仓库

## Gradle单项目

### 创建Gradle项目

- Idea新建项目选择Gradle进行创建

- 命令行创建

```sh
gradle init
```

### settings.gradle

- Settings file to define build name and subprojects

```groovy
rootProject.name = 'hello-world'
```

### build.gradle

- Build script of the project

```groovy
plugins {
    id 'java'
    //  This plugin provides useful defaults and Gradle tasks
    id 'org.springframework.boot' version '3.2.0'
}

// 提供版本管理支持，填写依赖的时候可以省略版本号
apply plugin: 'io.spring.dependency-management'

// 项目名称和版本，项目名在settings.gradle中定义了
group = 'com.handle'
version = '1.0-SNAPSHOT'

// 依赖
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

## Gradle多项目

- Gradle社区对于多项目构建结构有两个标准
    - 使用buildSrc
    - 使用build-logic

### 项目路径

项目路径以可选的`:`开始，表示根项目

根项目`:`是路径中唯一没有指定其名称的项目

```sh
# 根项目是root-project
# 想像成root-project:sub-project-1，但是省略了根项目名称，就更好理解了
# 后面的项目是前面的项目的子项目
:sub-project-1

# 查看项目路径
gradle projects
```

### 按名称执行任务

```sh
# 将在相对于具有该任务的当前工作目录的任何子项目中执行测试任务
# 如果从根项目目录运行该命令，将在sub-project-1, sub-project-2 和 sub-project-3中运行test
gradle test
```

一些任务选择器（如help或dependencies）

将只在调用它们的项目上运行任务

而不是在所有子项目上运行任务，以减少屏幕上打印的信息量

### 按完全限定的名称执行任务

```sh
# 只执行sub-project-1的build任务
./gradlew :sub-project-1:build
```

### 使用buildSrc

- 在根项目包含以下子目录/文件（也可以通过idea创建buildSrc模块实现）
    - buildSrc
        - build.gradle.kts
        - src/main/*/shared-build-conventions.gradle(.kts) 包含子项目公共构建逻辑
    - sub-project-1
        - build.gradle(.kts) 应用shared-build-conventions.gradle(.kts)
    - sub-project-2
        - build.gradle(.kts) 应用shared-build-conventions.gradle(.kts)

Gradle会自动识别buildSrc目录

如果buildSrc下有build.gradle(.kts)文件，Gradle会将buildSrc作为子项目自动包含到构建中

buildSrc会自动应用java插件

### 使用build-logic

Composite Build: 组合构建，也称为包含构建（included build）

用来放置构建逻辑，包含自定义插件、约定插件和其它构建特定的自定义

最适合在构建（不是子项目）之间共享逻辑或隔离对共享构建逻辑的访问

- 在根项目包含以下子目录/文件
    - build-logic 称为build-logic的单独的Gradle构建
        - settings.gradle.kts
        - conventions
            - build.gradle.kts
            - src/main/kotlin/shared-build-conventions.gradle.kts 包含子项目公共构建逻辑
    - sub-project-1
        - build.gradle(.kts) 应用shared-build-conventions.gradle.kts
    - sub-project-2
        - build.gradle(.kts) 应用shared-build-conventions.gradle.kts

build-logic是否位于根项目的子目录中无关紧要

如果需要，该目录可以位于根项目之外

```kotlin
// 根项目的settings.gradle.kts
include("sub-project-1", "sub-project-2")

// 包含整个build-logic构建
includeBuild("build-logic")
```

多项目构建中的任何子项目本身也可以是组合构建

这允许团队独立开发和测试构建逻辑或组件，然后根据需要将它们包含在更大的构建中

```text
.
├── gradlew
├── gradlew.bat
├── settings.gradle(.kts)
├── build-logic 单独的Gradle构建
│   ├── settings.gradle(.kts)
│   └── conventions
│       └── build.gradle(.kts)
├── project-1   单独的Gradle构建，并带有2个自己的子项目
│   ├── settings.gradle(.kts)
│   ├── client
│   │   └── build.gradle(.kts)
│   └── server
│       └── build.gradle(.kts)
├── project-2 单独的Gradle构建，并带有1个自己的子项目
│   ├── settings.gradle(.kts)
│   └── lib
│       └── build.gradle(.kts)
└── project-3 单独的Gradle构建，并带有3个自己的子项目
    ├── settings.gradle(.kts)
    ├── app-plugin
    │   └── build.gradle(.kts)
    ├── client-plugin
    │   └── build.gradle(.kts)
    └── server-plugin
        └── build.gradle(.kts)
```

在此设置中，团队可以将project-3作为完全独立的构建进行工作

一旦他们的更改完成，另一个团队可以通过将project-3的更改集成到完整的根构建中来测试和验证这些更改

### 子项目之间的依赖写法

```kotlin
implementation(project(":subProjectName"))
```

### 子项目公共部分写在一处

```kotlin
// 对所有子项目生效
subprojects {
    apply(plugin = "java")
    
    group = "com.handle"
    version = "1.0-SNAPSHOT"
}
```

### groovy写法

- 新建gradle项目，删掉src目录

- build.gradle

```groovy
plugins {
    //  This plugin provides useful defaults and Gradle tasks
    // 包含了io.spring.dependency-management，其作用是提供版本管理支持，填写依赖的时候可以省略版本号
    // 在根项目中只声明不应用，在子项目再应用，这里起到的是插件版本统一管理的作用
    id 'org.springframework.boot' version '3.2.4' apply false
}

// 提供版本管理支持，填写依赖的时候可以省略版本号
apply plugin: 'io.spring.dependency-management'

subprojects {
    apply {
        // 如果不是核心插件，父项目的build.gradle声明过的插件才能应用到子项目
        plugin('java')
        plugin('org.springframework.boot')
        plugin('io.spring.dependency-management')
    }

    group = 'com.handle'
    version = '1.0-SNAPSHOT'

    ext {
        // 在此处指定依赖版本
        cglibVersion = '3.3.0'
    }

    // 子项目通用依赖都在这里声明
    dependencies {
        // 使用指定的依赖版本
        implementation "cglib:cglib:${cglibVersion}"

        compileOnly 'org.projectlombok:lombok'

        // Junit依赖
        testImplementation 'org.springframework.boot:spring-boot-starter-test'
        testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    }

    tasks.named('test') {
        // Use JUnit Platform for unit tests.
        useJUnitPlatform()
    }
}
```

- 子项目测试类写法

```java
// 需要指定主启动类，否则会报错
@SpringBootTest(classes = Application.class)
public class ApplicationTest {
    @Test
    public void test() {
        System.out.println("test success!!!!!!");
    }
}
```

## 发布Maven BOM

```groovy
plugins {
    // BOM插件
    id 'java-platform'
    // 发布插件
    id 'maven-publish'
}

group = 'com.handle'
version = '1.0-SNAPSHOT'

dependencies {
    constraints {
        // 这些依赖会生成到BOM的dependencyManagement里面
        api 'com.alibaba.cloud:spring-cloud-alibaba-dependencies:2023.0.0.0-RC1'
        api 'org.springframework.cloud:spring-cloud-dependencies:2023.0.0'
        api 'org.springframework.boot:spring-boot-dependencies:3.2.0'
    }
}

publishing {
    publications {
        // 自定义发布名称为bom
        bom(MavenPublication) {
            // 发布成BOM
            from components.javaPlatform
        }
    }
}
```

## 使用Maven BOM

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.0' apply false
}

apply plugin: 'io.spring.dependency-management'

group = 'com.handle'
version = '1.0-SNAPSHOT'

dependencyManagement {
    imports {
        // 引入自定义BOM
        mavenBom 'com.handle:java-one-dependencies:1.0-SNAPSHOT'
    }
}

dependencies {
    // 不用写版本号
    implementation 'org.projectlombok:lombok'
}
```

## 打包部署

### 非模块打包

## 生成最小的jre

```groovy
// 非模块打包，不能有module-info.java文件
plugins {
    id("org.beryx.runtime") version "1.13.1"
}

application {
    mainClass = 'com.handle.package2exe.demo.Application'
}
runtime {
    // --strip-debug：去掉所有模块中的调试信息，从而减小生成的JRE的大小
    // --compress：压缩生成的JRE。2表示最高级别的压缩，但这也会增加构建时间
    // --no-header-files：不包含头文件。减少不必要的文件，进一步减小JRE的大小
    // --no-man-pages：不包含手册页。进一步减小JRE的大小
    options = ['--strip-debug', '--compress', 'zip-6', '--no-header-files', '--no-man-pages']
    // 依赖的模块，建议先创建module-info.java文件确认依赖哪些模块，然后再复制到这里来，最后删掉module-info.java文件
    modules = ['javafx.controls']
    // 指定生成的jre位置
    distDir = file("${projectDir}/build/${project.name}/jre")
}
```

## 打包成exe

- 1.build.gradle

```groovy
plugins {
    // 打包插件
    id "edu.sc.seis.launch4j" version "3.0.6"
}

launch4j {
    // 唯一需要指定的是mainClassName
    mainClassName = 'com.handle.package2exe.demo.Application'
    icon = "${projectDir}/icon/logo.ico"
    // 输出路径
    outputDir = "${projectDir}/build/${project.name}"
    // 生成的exe文件相同目录下，放置jre（文件夹），不配置Java运行环境也可以运行
    bundledJrePath = "./jre"
}
```

- 2.执行createExe任务

- 3.build/launch4j目录下就是打包生成的依赖和exe文件

## jre和exe整合

```groovy
plugins {
    // 生成exe文件和jar依赖文件夹
    id("edu.sc.seis.launch4j") version "3.0.6"
    // 非模块打包，不能有module-info.java文件
    id("org.beryx.runtime") version "1.13.1"
}

application {
    mainClass = 'com.handle.package2exe.demo.Application'
}

launch4j {
    // 唯一需要指定的是mainClassName
    mainClassName = 'com.handle.package2exe.demo.Application'
    icon = "${projectDir}/icon/logo.ico"
    // 输出路径
    outputDir = "${projectDir}/build/${project.name}"
    // 生成的exe文件相同目录下，放置jre（文件夹），不配置Java运行环境也可以运行
    bundledJrePath = "./jre"
}

runtime {
    options = ['--strip-debug', '--compress', 'zip-6', '--no-header-files', '--no-man-pages']
    // 依赖的模块，建议先创建module-info.java文件确认依赖哪些模块，然后再复制到这里来，最后删掉module-info.java文件
    modules = ['javafx.controls']
    // 指定生成的jre位置，不知道为什么不生效，只能通过复制任务复制到输出目录了
    distDir = file("${projectDir}/build/${project.name}/jre")
}

// 复制jre文件夹到输出目录
tasks.register('copyJre', Copy) {
    from "${projectDir}/build/jre"
    into "${projectDir}/build/${project.name}/jre"
    doLast {
        def sourceDirectory = file("${projectDir}/build/jre")
        sourceDirectory.deleteDir()
    }
}

tasks.copyJre.dependsOn('jre')
tasks.createExe.dependsOn('copyJre')
```

### 模块打包

执行jlink任务，最终会在build/image/bin目录下生成项目名对应的文件和bat文件，双击该bat文件即可运行程序

- 创建module-info.java文件

```java
// 模块的名称，它的命名规范与包一致
module com.handle.package2exe.demo {
    // 依赖的模块，按需导入
    requires javafx.controls;
    // 必须导出，否则运行报错
    exports com.handle.package2exe.demo;
}
```

- 配置buil.gradle文件

```groovy
plugins {
    // 模块打包，需要有module-info.java文件
    id("org.beryx.jlink") version "3.1.1"
}

application {
    // 指定主类和主模块
    mainClass = 'com.handle.package2exe.demo.Application'
    mainModule = 'com.handle.package2exe.demo'
}

jlink {
    // --strip-debug：去掉所有模块中的调试信息，从而减小生成的JRE的大小
    // --compress：压缩生成的JRE。2表示最高级别的压缩，但这也会增加构建时间
    // --no-header-files：不包含头文件。减少不必要的文件，进一步减小JRE的大小
    // --no-man-pages：不包含手册页。进一步减小JRE的大小
    options = ['--strip-debug', '--compress', '2', '--no-header-files', '--no-man-pages']
    mergedModule {
        // 主模块以来的模块都填写
        requires 'javafx.controls'
    }
    launcher {
        // 会在build/image/bin目录下生成项目名对应的文件和bat文件
        name = "${project.name}"
        // 双击运行bat文件后控制台窗口自动关闭
        noConsole = true
    }
}
```

## Gradle构建生命周期

Gradle构建生命周期有三个阶段：初始化阶段、配置阶段、执行阶段

### 初始化阶段

- 检测settings.gradle(.kts)文件
- 创建一个Settings实例
- 评估settings文件以确定由哪些项目/构建组成构建(include()/includeBuild())
- 为每个项目创建一个Project实例

### 配置阶段

- 评估参与构建的每个项目的build.gradle(.kts)文件
- 评估任务的配置（输入/输出）
- 为要求执行的任务创建任务图（有向无环图，Directed Acyclic Graph ，DAG）

### 执行阶段

- 调度和执行选定的任务(可以并行执行)

### 例子

```kotlin
// settings.gradle.kts
rootProject.name = "basic"
println("This is executed during the initialization phase.")
```

```kotlin
// Configuration Phase
println("This is executed during the configuration phase.")

tasks.register("configured") {
    println("This is also executed during the configuration phase.")
}

// Execution Phase
tasks.register("test") {
    doLast {
        println("This is executed during the execution phase.")
    }
}

// Configurations AND Execution Phase
tasks.register("testBoth") {
    println("This is executed during the configuration phase as well.")
    doFirst {
        println("This is executed first during the execution phase.")
    }
    doLast {
        println("This is executed last during the execution phase.")
    }
}
```

## 构建脚本

DSL: domain-specific language

### 脚本剖析

- Gradle脚本包含两种主要类型的元素
    - Statements：在初始化阶段（用于settings脚本），或配置阶段（用于build脚本）立即执行的顶级表达式
    - Blocks：传递给配置方法的嵌套section(Groovy 闭包 或 Kotlin lambdas) ，这些代码块将设置应用于Gradle对象
        - 如project， pluginManagement, dependencyResolutionManagement， repositories或dependencies

```kotlin
plugins {
    id("java")
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("junit:junit:4.13")
    implementation(project(":shared"))
}
```

上面的每个代码块对应Project对象的一个方法，也称为 Project API，并由委托或接收者进行评估

#### 闭包和Lambdas

在Groovy中，块是闭包，Gradle动态地将方法/属性调用委托给目标对象

在Kotlin中，块是带有接收器的lambdas， Gradle在块中静态地植入this对象

```kotlin
repositories {
    mavenCentral()
}
```

在这个例子中，repositories{}块是一个方法调用，lambda配置一个RepositoryHandler实例

在块内部，mavenCentral() 是该接收器（调用方，RepositoryHandler实例）的方法，因此不需要限定符

#### 委托和接收者

每个配置块都在对象的上下文中执行

在Groovy中，这是块的委托；在Kotlin中，这是块的接收者

```kotlin
dependencies {
    implementation("org.jetbrains.kotlin:kotlin-stdlib")
}
```

在dependencies{}块中，implementation（…）方法被委托给DependencyHandler

这种行为允许直观简洁的配置，但有时会模糊方法的来源

为了清晰起见，您可以使用像project.dependencies.implementation（…）这样的显式引用

#### 变量

构建脚本支持两种类型的变量：局部变量和额外属性

- 局部变量

```kotlin
val dest = "dest"

tasks.register<Copy>("copy") {
    from("source")
    into(dest)
}
```

- `extra`属性

Gradle为在增强的对象（如project）上存储用户定义的数据提供了`extra`属性

- 其他属性可通过以下方式访问：kotlin的`extra`属性

```kotlin
plugins {
    id("java-library")
}

val springVersion = "3.1.0.RELEASE"
extra["springVersion"] = springVersion
val emailNotification = "build@master.org"
extra["emailNotification"] = emailNotification

sourceSets.all { extra["purpose"] = null }

sourceSets {
    main {
        extra["purpose"] = "production"
    }
    test {
        extra["purpose"] = "test"
    }
    create("plugin") {
        extra["purpose"] = "production"
    }
}

tasks.register("printProperties") {
    val springVersion = springVersion
    val emailNotification = emailNotification
    val productionSourceSets = provider {
        sourceSets.matching { it.extra["purpose"] == "production" }.map { it.name }
    }
    doLast {
        println(springVersion)
        println(emailNotification)
        productionSourceSets.get().forEach { println(it) }
    }
}
```

```sh
# 打印extra属性
gradle -q printProperties
```

#### 从上到下逐行执行

Gradle在配置阶段从上到下执行构建脚本

```kotlin
// 在构建中应用插件
plugins {
    id("application")
}

// 定义可以找到依赖项的位置
repositories {
    // project.getRepositories().mavenCentral()
    mavenCentral()
}

// 添加依赖
dependencies {
    // project.getDependencies().testImplementation()
    testImplementation("org.junit.jupiter:junit-jupiter-engine:5.9.3")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    implementation("com.google.guava:guava:32.1.1-jre")
}

// 设置属性
application {
    mainClass = "com.example.Main"
}

// 注册和配置任务
// 虽然任务通常在插件中定义，但您可能需要在构建脚本中注册或配置任务
// 注册任务将任务添加到项目中

// 可以使用TaskCollection.named（java.lang.String）方法定位并配置一个任务
tasks.named<Test>("test") {
    useJUnitPlatform()
}

// 将Javadoc任务配置为从Java代码自动生成HTML文档
tasks.named<Javadoc>("javadoc").configure {
    exclude("app/Internal*.java")
    exclude("app/internal/*")
}

// 也可以用TaskContainer.register(java.lang.String)注册任务
// 但要避免用TaskContainer.create(java.lang.String) 注册任务
// register（）可以避免任务配置，优于create（）
tasks.register<Zip>("zip-reports") {
    from("Reports/")
    include("*")
    archiveFileName.set("Reports.zip")
    destinationDirectory.set(file("/dir"))
}
```

### 在build脚本中访问project属性

在Gradle构建脚本中，可以直接使用project级别的属性，如name，version，不用写成project.属性名的形式

```kotlin
println(name)
println(project.name)
```

这是因为Gradle评估构建脚本的方式

在Groovy中，Gradle动态地将不合格的引用（如name）委托给Project对象

在Kotlin中，构建脚本被编译为Project类型的扩展，因此您可以直接访问它的属性

### 在settings脚本中访问settings属性

就像build脚本在project上下文中运行一样，settings脚本（settings.gradle(.kts)）在settings上下文中运行

这意味着你可以不加`settings.`前缀，来引用settings对象可用的属性和方法

```kotlin
// 都打印根项目名
println(rootProject.name)
println(name)
println(settings.rootProject.name)
```

这是因为：

在Groovy中，非限定属性引用（如name）被动态委托给Settings对象

在Kotlin中，脚本被编译为Settings类的扩展，因此name和pluginManagement{}可以直接访问

### 默认脚本Imports语句

为了使构建脚本更简洁，Gradle会自动向脚本添加一组import语句

因此，你可以写`throw new StopExecutionException()`，而不用写`throw new org.gradle.api.tasks.StopExecutionException()`

## Gradle托管类型（Gradle Managed Types）

Gradle托管类型是编写现代、高效、缓存友好的构建逻辑的构建块

- 与Groovy 或 Kotlin 的标准数据类型，在加载脚本时（配置阶段）立即计算初始值
- Gradle托管类型是懒加载的，延迟计算直到任务执行（执行阶段）

最好确保Gradle只在执行阶段评估任务逻辑，以避免在配置过程中浪费时间

在Gradle中使用懒加载类型和值确保构建快速、高效，并与增量构建、构建缓存和配置缓存等性能特性兼容

- 常用的Gradle托管类型
    - `Property<T>`
    - `ListProperty<T>`
    - `MapProperty<K, V>`
    - `RegularFileProperty`
    - `DirectoryProperty`
    - `Provider<T>`

- 立即计算

```kotlin
// evaluated now
val version = project.version.toString()         
// evaluated now
val file = File("build/output.txt")              
myTask.outputFile.set(file)
```

- 懒计算/延迟计算

```kotlin
val outputFile: RegularFileProperty = project.objects.fileProperty()
// evaluated later
outputFile.set(layout.buildDirectory.file("output.txt"))    
```

- 例子

```kotlin
// Not Configuration Cache compatible
tasks.register("printVersion") {
    doLast {
        val eager_version = project.version.toString()
        println("Version is $eager_version")
    }
}

// 修复
// Configuration Cache compatible
tasks.register("printVersionLazy") {
    val lazy_version: Property<String> = project.objects.property(String::class.java)
    lazy_version.set(project.version.toString())
    doLast {
        println("Version is ${lazy_version.get()}")
    }
}
```

## 声明和管理依赖项

```kotlin
// 强制和约束版本
dependencies {
    implementation("org.apache.httpcomponents:httpclient:4.5.4")
    implementation("commons-codec:commons-codec") {
        version {
            strictly("1.9")
        }
    }
}

// 也可以全局约束
dependencies {
    implementation("org.apache.httpcomponents:httpclient")
    constraints {
        implementation("org.apache.httpcomponents:httpclient:4.5.3") {
            because("previous versions have a bug impacting this application")
        }
        implementation("commons-codec:commons-codec:1.11") {
            because("version 1.9 pulled from httpclient has bugs affecting this application")
        }
    }
}
```

### 解决依赖冲突

- 下面的解决方法是官方文档给的，还没试过，先放着

```kotlin
// 存在依赖冲突
dependencies {
    implementation("jaxen:jaxen:1.1.6")     // Transitive dependency that brings XPath functionality
    implementation("org.jdom:jdom2:2.0.6")  // Also offers XPath functionality
}

// 解决
dependencies {
    implementation("jaxen:jaxen:1.1.6") {
        capabilities {
            requireCapability("xml:xpath-support")
        }
    }
    implementation("org.jdom:jdom2:2.0.6")

    components {
        withModule("jaxen:jaxen") {
            allVariants {
                withCapabilities {
                    addCapability("xml", "xpath-support", "1.0")
                }
            }
        }
        withModule("org.jdom:jdom2") {
            allVariants {
                withCapabilities {
                    addCapability("xml", "xpath-support", "1.0")
                }
            }
        }
    }
}
```

### 任务

#### 任务类型

任务类型定义了任务可以执行的工作类型

Gradle包含了很多内置任务类型，如Copy, Jar, 和 Test，你也可以定义

默认情况下，任务类型为DefaultTask

```kotlin
// 使用TaskContainer.register() 方法注册任务
tasks.register("hello") {
    doLast {
        println("Hello world!")
    }
}
```

```sh
# 执行任务
./gradlew hello
```

#### 内置任务

除了插件提供的任务和自定义任务外

Gradle也提供了一些内置的任务类型，如：Copy、Delete、Exec、Zip等

```kotlin
tasks.register<Copy>("myCopy") {
    from("build/classes")
    into("build/app")
    dependsOn(tasks.classes)
}
```

#### 自定义任务

可以用register或create方法来注册任务

register方法以懒加载方式注册任务，不要用create

##### 通过lambda来自定义任务

```kotlin
// 参数1 任务名
// 参数2 lambda编写的任务具体操作
tasks.register("myTask") {
    // 默认在other组
    // 如果是用idea，刷新项目后会在右边的gradle面板的other列表看到自定义的任务
    // 可以自定义任务在那个组下
    group = "build"

    // 命令行执行 gradle tasks时
    // 可以看到 myTask - 我是任务描述
    description = "我是任务描述"

    // 前置任务
    // 执行该任务时会自动先执行前置任务
    // 写法一 传任务名
    dependsOn("classes")
    // 写法二 传任务对象
    dependsOn(tasks.classes)
    
    // 每个任务包含一个完整的操作（Action）列表
    // 每个操作都可以做一些自定义的具体内容
    // 传入对应的操作（Action）到队列中，就可以依次执行了
    // 用doFirst向任务队列头部插入新的操作
    doFirst {
        // 这种获取命令行参数的方式废弃了，但是还能用，先凑合
        println("我是myTask，自定义任务开始，命令行参数：${project.properties["myParam"]}")
    }
    // 用doLast向任务队列尾部插入操作
    doLast {
        println("我是myTask，自定义任务结束")
    }
}
```

##### 通过自定义任务类来自定义任务

```kotlin
open class MyTask : DefaultTask() {
    private var name: String = ""

    // @TaskAction 声明此方法为任务的 Action
    // 执行任务的时候会自动执行这些 Action，顺序：myFun2->myFun1
    @TaskAction
    fun myFun1() {
        println("我是myFun1")
    }

    @TaskAction
    fun myFun2() {
        println("我是myFun2")
    }

    // 无 @TaskAction 就是普通方法
    fun setName(name: String) {
        this.name = name
        println(this.name)
    }
}

// 指明自定义任务类
tasks.register<MyTask>("myTask") {
    // 调用普通方法
    setName("handle")

    dependsOn(tasks.classes)
}
```

##### 执行自定义任务

```sh
gradle myTask

# 传入参数
gradle myTask -PmyParam=hello
```

##### 默认任务

```kotlin
// 默认任务，可以指定多个
// 当执行 gradle 命令时，会自动执行默认任务
defaultTasks("myTask")
```

##### 前置任务

###### 给自定义任务设置前置任务

```kotlin
tasks.register("myTask") {
    // 前置任务
    // 执行该任务时会自动先执行前置任务
    // 写法一 传任务名
    dependsOn("classes")

    // 写法二 传任务对象
    dependsOn(tasks.classes)
}
```

###### 给插件的任务设置前置任务

```kotlin
// 写法一 通过任务对象
tasks.classes {
    dependsOn("myTask")
}

// 写法二 通过任务名
tasks.named("classes") {
    dependsOn("myTask")
}
```

#### 任务配置

一旦注册了一个任务，该任务就可以通过TaskProvider API进行进一步的配置

任务可以在构建脚本中使用TaskCollection.named()方法进行配置

```kotlin
// 注册任务
tasks.register("hello") {
    doLast {
        println("Hello Two")
    }
}

// 对任务进行进一步的配置
tasks.named("hello") {
    doFirst {
        println("Hello One")
    }
}

tasks.named("hello") {
    doFirst {
        println("Hello Zero")
    }
}

tasks.named("hello") {
    doLast {
        println("Hello Three")
    }
}
tasks.named("hello") {
    doLast {
        println("Hello Four")
    }
}
```

```sh
# 执行任务
./gradlew -q hello
```

可以定义多个doFirst和doLast

Gradle会按定义的顺序，分别将doFirst和doLast添加到任务操作列表的开头或结尾

当任务执行时，任务操作列表中的操作将按顺序执行

#### 任务分类

- Actionable tasks：可操作任务，有一些附加的操作来完成构建中的工作，如：compileJava

- Lifecycle tasks：生命周期任务，是不附加操作的任务，如：assemble, build

通常，生命周期任务依赖于许多可操作的任务，并用于一次执行许多任务

#### 任务性能

要写出“好的”Gradle任务，应该关注三件事：速度、清晰度和智能

##### 懒加载配置

使用`tasks.register()`注册任务而不用`tasks.create()`

##### 定义输入和输出

通过定义输入和输出，Gradle可以执行up-to-date检查

如果你运行任务两次，并且没有任何变化，Gradle应该显示UP-TO-DATE并在几毫秒内完成

##### 在执行阶段（而不是在配置阶段）做具体的工作

在执行块（doLast 或 @TaskAction）做具体的工作，如移动文件，编译代码等

##### 完善任务文档‌

一个好的任务应该定义任务的 group 和 description

当你的队友运行`./gradlew tasks`时

你的自定义任务将出现在一个整洁的类别

并清楚地解释它的作用，而不是被埋在“其他”类别里面

## 插件

- 插件有三种可用方式
    - 核心插件：Gradle开发和维护一组核心插件
    - 社区插件：在远程仓库共享的Gradle插件（如Maven或Gradle Plugin Portal）
    - 自定义插件：Gradle允许用户使用Gradle API自定义插件

核心插件是Gradle发行版的一部分，可以在构建脚本中通过插件名来应用

```kotlin
plugins {
    id("java")
}
```

非核心插件必须在应用之前解析，它们在构建脚本中通过id和version标识

```kotlin
plugins {
    id("com.gradleup.shadow") version "8.3.4"
}
```

非核心插件的位置根据需要在settings文件中指定、在includeBuild()中指定或在buildSrc中指定

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
    }
}
```

### 应用插件

- 当你应用一个插件时，它通常会做以下一件或两件事
    - 将任务添加到构建中——插件通常会公开执行特定操作的任务，例如maven发布插件添加publishToMavenLocal任务
    - 应用行为和约定——例如java插件创建main和test source sets，并为编译和测试Java代码应用合理的默认值

大多数插件都提供DSL块，你可以用它来微调它们的任务的默认行为

例如，java插件允许你配置test任务如何运行、java参数如何设置

```kotlin
tasks.withType<Test>().configureEach {
    useJUnitPlatform {
        includeEngines("junit-vintage")
        // excludeEngines("junit-jupiter")
    }
}

java {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
}
```

#### 使用plugins块应用插件

作用：将插件应用到一个项目中

plugins块配置PluginDependenciesSpec的一个实例

Gradle核心插件提供了短插件名称，例如JavaPlugin的是java

可以使用核心插件短名称来应用它，但是不推荐

```kotlin
plugins {
    // 通过名称，不推荐
    java
    // 通过id，推荐
    id("java")
}
```

所有非核心插件必须使用全限定插件id

```kotlin
plugins {
    id("org.springframework.boot") version "4.2.0"
}
```

##### plugins块限制

plugins块和apply()是不同的

- plugins块只能在build.gradle(.kts)和settings.gradle(.kts)中使用，并且必须定义在其它块之前
- plugins块也必须是顶级语句，例如：不能嵌套在if或for里面

#### 使用subprojects块allprojects块应用插件

作用：将插件应用到部分或所有子项目中，但不应用到根项目中

plugins块的默认行为是立即解析并应用插件

而你可以使用`apply false`,告诉Gradle不要将插件应用到当前项目

然后，在子项目的构建脚本中使用plugins块时，就可以省略该插件版本声明了

- 根项目

```kotlin
// settings.gradle.kts
include("subproject-a")

// settings.gradle.kts 或 build.gradle.kts
// 记得放文件最开始
plugins {
    // 不应用插件到当前项目，根据需要在子项目中显示声明从而应用
    id("org.springframework.boot") version "4.2.0" apply false
}

allprojects {
    // 应用到所有项目，包括根项目
    plugins.apply("java")
}

subprojects {
    // 应用到所有子项目，不包括跟项目
    plugins.apply("java-library")
}
```

- 子项目

```kotlin
// subproject-a/build.gradle.kts
plugins {
    // 不用写版本
    id("org.springframework.boot")
}
```

#### 应用buildSrc中的自定义插件

- buildSrc

```java
// 自定义插件
package com.handle.plugin;

import org.gradle.api.Plugin;
import org.gradle.api.Project;

public class MyPlugin implements Plugin<Project> {
    public void apply(Project project) {
        System.out.println("应用了MyPlugin！");
    }
}
```

```kotlin
// buildSrc/build.gradle.kts
plugins {
    // 应用 java-gradle-plugin 插件，这样可以使用java语言来自定义Gradle插件
    // 通过插件短名称应用插件，而连字符“-”在 Kotlin 标识符中是非法的，因此必须使用‌反引号‌进行转义，使其成为合法的 Kotlin 标识符
    // `java-gradle-plugin`
    id("java-gradle-plugin")
}

gradlePlugin {
    plugins {
        create("myPlugins") {
            // 定义插件id
            id = "my-plugin"
            implementationClass = "com.handle.plugin.MyPlugin"
        }
    }
}
```

- 根项目

```kotlin
// build.gradle.kts
plugins {
    // 使用该插件id应用插件
    id("my-plugin")
}
```

#### 使用buildscript块应用插件

buildscript块用来定义构建脚本自己本身要用到的库或插件、指定去哪找它们

这种方法在新版本的Gradle中不太常见，因为plugins块简化了插件的使用

- 旧版本写法（不要再使用）

```kotlin
buildscript {
    // 声明插件仓库，显式告诉Gradle去哪寻找插件
    repositories {
        gradlePluginPortal()
    }

    dependencies {
        // 声明插件依赖，显式告诉Gradle插件的全坐标
        classpath("com.google.protobuf:com.google.protobuf.gradle.plugin:0.9.4") 
    }
}

// 应用核心插件
apply(plugin = "java")
// 应用第三方插件
apply(plugin = "com.google.protobuf")
```

- 新版本写法（推荐）

```kotlin
plugins {
    id("java")
    id("com.google.protobuf").version("0.9.4")
}
```

然而，在处理自定义或非标准插件库以及库依赖时，buildscript可能是必要的

```kotlin
import org.yaml.snakeyaml.Yaml
import java.io.File

buildscript {
    repositories {
        maven {
            url = uri("https://plugins.gradle.org/m2/")
        }
        mavenCentral()  // Where to find the plugin
    }
    dependencies {
        classpath("org.yaml:snakeyaml:1.19") // The library's classpath dependency
        classpath("com.gradleup.shadow:shadow-gradle-plugin:8.3.4") // Plugin dependency for legacy plugin application
    }
}

// 将该插件依赖应用到当前构建脚本
// Applies legacy Shadow plugin
apply(plugin = "com.gradleup.shadow")

// Uses the library in the build script
val yamlContent = """
        name: Project
    """.trimIndent()
val yaml = Yaml()
val data: Map<String, Any> = yaml.load(yamlContent)
```

#### 使用遗留的apply方法应用脚本插件

脚本插件是一种特别的插件，通常在同一构建脚本中编写和应用

它使用遗留的apply方法进行应用

```kotlin
// build.gradle.kts
class MyPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        println("Plugin ${this.javaClass.simpleName} applied on ${project.name}")
        println("应用了脚本插件MyPlugin！")
    }
}

// 应用脚本插件
apply<MyPlugin>()
```

### 插件管理

pluginManagement块用于配置插件解析的仓库，并定义在构建脚本中应用的插件的版本约束

pluginManagement块可以在settings.gradle(.kts)中定义，并且必须是放在最开始

```kotlin
// settings.gradle.kts
pluginManagement {
    plugins {
    }
    resolutionStrategy {
    }
    repositories {
    }
}
rootProject.name = "plugin-management"
```

也可以在初始化脚本中定义

```kotlin
settingsEvaluated {
    pluginManagement {
        plugins {
        }
        resolutionStrategy {
        }
        repositories {
        }
    }
}
```

#### 定义插件仓库

plugins块默认从Gradle Plugin Portal解析插件

但是可以在pluginManagement块中的repositories块自定义

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        // 查找顺序按照仓库定义顺序，找到了就不再去下一个仓库找
        maven(url = file("./maven-repo"))
        gradlePluginPortal()
        ivy(url = file("./ivy-repo"))
    }
}
```

#### 插件版本管理

pluginManagement块中的plugins块可以进行插件版本的管理

与构建脚本中的plugins块不同，它可以从gradle.properties获取插件版本或通过其它加载机制加载插件版本

- 定义插件版本属性

```properties
# gradle.properties
helloPluginVersion=1.0.0
```

- 定义插件版本

```kotlin
// settings.gradle.kts
pluginManagement {
    val helloPluginVersion = providers.gradleProperty("helloPluginVersion").get()
    plugins {
        id("com.example.hello") version "${helloPluginVersion}"
    }
}
```

- 应用插件

```kotlin
// build.gradle.kts
plugins {
    // 不用指定版本了
    id("com.example.hello")
}
```

#### 插件解析规则

插件解析规则允许你修改plugins块中的插件请求

pluginManagement块中的resolutionStrategy用于添加插件解析规则，如更改所请求的版本或显式指定插件坐标

```kotlin
pluginManagement {
    resolutionStrategy {
        eachPlugin {
            if (requested.id.namespace == "com.example") {
                useModule("com.example:sample-plugins:1.0.0")
            }
        }
    }
    repositories {
        maven {
            url = uri("./maven-repo")
        }
        gradlePluginPortal()
        ivy {
            url = uri("./ivy-repo")
        }
    }
}
```

#### 插件标记工件（Plugin Marker Artifacts）

下面的代码将两个插件发布到maven和ivy仓库

```kotlin
plugins {
    `java-gradle-plugin`
    `maven-publish`
    `ivy-publish`
}

group = "com.example"
version = "1.0.0"

gradlePlugin {
    plugins {
        create("hello") {
            id = "com.example.hello"
            implementationClass = "com.example.hello.HelloPlugin"
        }
        create("goodbye") {
            id = "com.example.goodbye"
            implementationClass = "com.example.goodbye.GoodbyePlugin"
        }
    }
}

publishing {
    repositories {
        maven {
            url = uri(layout.buildDirectory.dir("maven-repo"))
        }
        ivy {
            url = uri(layout.buildDirectory.dir("ivy-repo"))
        }
    }
}
```

执行`gradle publish`来发布

### 遗留的插件应用写法

了解即可

除了使用插件id应用插件，还有下面的写法

```kotlin
// 使用的是插件短名称
apply(plugin = "java")

// 使用的是插件的类名
// 由于默认导入的机制，不用写全限定类名
apply<JavaPlugin>()

// 包含整个构建脚本文件
apply(from = "other.gradle.kts")
```

### 使用版本目录

- gradle/libs.versions.toml

```toml
[versions]
groovy = "3.0.5"
checkstyle = "8.37"

[libraries]
groovy-core = { module = "org.codehaus.groovy:groovy", version.ref = "groovy" }
groovy-json = { module = "org.codehaus.groovy:groovy-json", version.ref = "groovy" }
groovy-nio = { module = "org.codehaus.groovy:groovy-nio", version.ref = "groovy" }
commons-lang3 = { group = "org.apache.commons", name = "commons-lang3", version = { strictly = "[3.8, 4.0[", prefer = "3.9" } }

[bundles]
groovy = ["groovy-core", "groovy-json", "groovy-nio"]

[plugins]
versions = { id = "com.github.ben-manes.versions", version = "0.45.0" }
```

- 通过alias方法应用插件

```kotlin
plugins {
    id("java-library")
    alias(libs.plugins.versions)
}
```

### 插件类型

Gradle支持三种插件类型：初始化插件、设置插件、项目插件，每种类型都应用在不同的构建生命周期中

- 初始化插件
    - 全局应用于所有构建，从`~/.gradle/init.gradle(.kts)`加载，或通过命令行参数`--init-script`指定
    - 在构建开始之前配置Gradle运行时
    - 实现`Plugin<Gradle>`接口

- 设置插件
    - 应用于settings文件
    - 配置构建布局，例如包含哪些项目或如何解析插件
    - 实现`Plugin<Settings>`接口

- 项目插件
    - 应用于build文件
    - 配置任务，依赖和项目特定的行为
    - 实现`Plugin<Project>`接口

### 插件来源

Gradle插件有三种来源：
    - Gradle发行版自身
    - 外部社区来源（以二进制jar形式发行）
    - 自己在构建中定义的插件，Gradle提供两种主要方式创建自定义插件
        - 二进制插件
           - 通常用java、kotlin、groovy编写，打包为jar，可以发布到指定仓库
        - 预编译脚本插件（约定插件）
            - 以.gradle(.kts)文件形式存在，在构建期间自动编译，适合捆绑简单的约定

### 创建插件

#### 预编译脚本插件

- 如果创建了Kotlin文件(xxx.kt)，则记得应用插件

```kotlin
plugins {
    // 通过id应用的写法还没找出来
    `kotlin-dsl`
}
```

- 定义插件

```kotlin
// buildSrc/src/main/kotlin/java-library-convention.gradle.kts
plugins {
    `java-library`
    checkstyle
}

java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}

checkstyle {
    maxWarnings = 0
    // ...
}

tasks.withType<JavaCompile> {
    options.isWarnings = true
    // ...
}

dependencies {
    testImplementation("junit:junit:4.13")
    // ...
}
```

- 应用插件

```kotlin
plugins {
    `java-library-convention`
}
```

##### 使用buildSrc定义插件

```text
.
└── buildSrc
    ├── build.gradle.kts
    └── src
       └── main
          └── kotlin
             └── myproject.java-conventions.gradle.kts
```

##### 使用build-logic定义插件

```text
build-logic
├── settings.gradle.kts
├── build.gradle.kts
└── src
   └── main
      └── kotlin
         └── myproject.java-conventions.gradle.kts
```

##### 以前的旧版本的gradle的笔记

- 本质是一个脚本文件，它是模块化的基础，可以通过它来做依赖的版本管控

- 自定义一个xxx.gradle文件，然后在build.gradle引入进来

```groovy
apply from: "xxx.gradle"
```

#### 二进制插件

二进制插件是一种用编译语言实现并打包为JAR文件的插件

二进制插件必须实现Plugin接口

```kotlin
// 实现Plugin接口
abstract class SamplePlugin : Plugin<Project> {
    // 重写apply方法
    override fun apply(project: Project) {
        project.tasks.register("ScriptPlugin") {
            doLast {
                println("Hello world from the build file!")
            }
        }
    }
}

// 应用插件
apply<SamplePlugin>()
```

##### 开发二进制插件

- Gradle二进制插件有3个组件类
    - Plugin类
        - 角色：插件的入口
        - 描述：实现Plugin接口，定义应用插件的时候做什么事情，通常涉及注册任务或修改项目配置
    - Extension接口（可以没有）
        - 角色：插件的配置
        - 描述：保存用户通过构建脚本提供的配置数据
    - Task类
        - 角色：插件的行为
        - 描述：可以继承DefaultTask，实现当任务运行时执行的逻辑，插件通常会注册一个任务并将其与从Extension类得到的值连接起来

在Gradle中创建插件时，你很可能会提供用户可以运行的任务和用户可以用来配置插件的DSL块

- 构建脚本

```kotlin
plugins {
    // 设置在Java中进行插件开发所需的各种配置
    id("java-gradle-plugin")
}

group = "com.handle"
version = "1.0-SNAPSHOT"

dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.0"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}

// 这是java-gradle-plugin插件的配置
gradlePlugin {
    plugins {
        // 写法一，传统
        create("release") {
            // 其它项目应用这个插件就用这个id
            id = "com.handle.release"
            // 插件全限定类名
            implementationClass = "com.handle.plugin.ReleasePlugin"
        }
    }
    // 写法二，更精简
    plugins.create("release") {
        // 其它项目应用这个插件就用这个id
        id = "com.handle.release"
        // 插件全限定类名
        implementationClass = "com.handle.plugin.ReleasePlugin"
    }

    // 多个插件写多个plugins.create
    plugins.create("other") {}
}
```

- Extension

```java
public interface ExtractFatJarExtension {
    // 在这里定义输入属性，记得用懒加载属性
    RegularFileProperty getFatJarFile();

    DirectoryProperty getOutputPath();
}
```

- Task

```java
// 由于任务只是执行简单的命令行，继承Exec就行了
public abstract class ExtractFatJarTask extends Exec {
    // @InputFile和@OutputFile告诉Gradle去追踪这些属性变化，以用于增量构建和缓存判断
    @InputFile
    @Optional
    public abstract RegularFileProperty getFatJarFile();

    // 不要创建默认目录，否则第二次执行任务会创建不了该目录
    @OutputDirectory
    public abstract DirectoryProperty getOutputPath();

    // 任务逻辑，注意每个任务类写一个@TaskAction的方法就可以了，写多个会怎么样还没理清楚
    @TaskAction
    public void extractFatJar() {
        String fatJarPath;
        if (getFatJarFile().isPresent()) {
            try {
                fatJarPath = getFatJarFile().get().getAsFile().getCanonicalPath();
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        } else {
            fatJarPath = "app.jar";
        }

        String outputPath = "";
        try {
            if (getOutputPath().isPresent()) {
                outputPath = getOutputPath().get().getAsFile().getCanonicalPath();
            }
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

        // 命令参数列表
        List<String> command = new ArrayList<>();
        command.add("sh");
        command.add(FileUtil.createTempFileFromResource(this.getClass(), "extractFatJar.sh"));
        command.add(fatJarPath);
        command.add(outputPath);

        // 继承Exec用commandLine执行能打印echo的输出，ProcessBuilder则不打印
        commandLine(command);
    }
}
```

- Plugin

```java
public class ReleasePlugin implements Plugin<Project> {
    // 重写apply方法，该方法会在应用插件到项目时（通过build.gradle(.kts)）调用
    @Override
    public void apply(Project project) {
        // 注册extension
        // 告诉Gradle去创建extension并使其可以在构建脚本中使用配置块配置extension中的属性
        ExtractFatJarExtension extractFatJarExtension = project.getExtensions()
                // 这里的name也是DSL块的名称
                // DSL块的属性会保存到这个Extension实例中
                .create("extractFatJar", ExtractFatJarExtension.class);
        // 注册任务
        project.getTasks().register("extractFatJar", ExtractFatJarTask.class, task -> {
            task.setDescription("Extract a fat jar.");
            task.setGroup(DEFAULT_GROUP);
            // 配置任务
            // 属性从extension中的对应属性得到
            task.getFatJarFile().convention(extractFatJarExtension.getFatJarFile());
            task.getOutputPath().convention(extractFatJarExtension.getOutputPath());
        });

        // 还可以注册其它任务
    }
}
```

- 单元测试

```java
@Test
public void test() {
    // 创建一个Project实例
    Project project = ProjectBuilder.builder().build();
    // 应用插件
    project.getPlugins().apply("com.handle.release");
    // 验证插件是否已经应用，且任务是否存在
    Assertions.assertNotNull(project.getTasks().findByName("extractFatJar"));
}
```

- 功能测试

```kotlin
// 在原来的构建脚本上添加
// gradle init选择插件项目会自动生成这些代码
// functionalTest 配置
val functionalTestSourceSet = sourceSets.create("functionalTest") {}

configurations["functionalTestImplementation"].extendsFrom(configurations["testImplementation"])
configurations["functionalTestRuntimeOnly"].extendsFrom(configurations["testRuntimeOnly"])

val functionalTest = tasks.register<Test>("functionalTest") {
    description = "Runs functional tests."
    group = "verification"
    testClassesDirs = functionalTestSourceSet.output.classesDirs
    classpath = functionalTestSourceSet.runtimeClasspath
    useJUnitPlatform()
}

gradlePlugin.testSourceSets.add(functionalTestSourceSet)

tasks.check {
    dependsOn(functionalTest)
}
```

- 在官方文档最佳实践-测试最佳实践中，如果插件定义和功能测试放在build-logic项目中，还有如下写法

```kotlin
// 定义新的测试套件
val functionalTest = testing.suites.register("functionalTest", JvmTestSuite::class) { 
    useJUnitJupiter()
    dependencies {
        implementation("commons-io:commons-io:2.16.1")
        implementation(project())
        // 添加TestKit依赖，包含了编写测试的GradleRunner类
        implementation(gradleTestKit())
    }
}

tasks.check {
    dependsOn(functionalTest)
}

gradlePlugin {
    plugins {
        register("org.example.myplugin") {
            implementationClass = "org.example.MyPlugin"
        }
    }
    // 让java-gradle-plugin识别新的测试套件
    testSourceSets(functionalTest.get().sources)
}
```

```java
// src/functionalTest/java/com/handle/plugin/SCWACPluginTest.java
public class SCWACPluginTest {
    @TempDir
    File projectDir;

    // Helper to get reference to settings.gradle.kts in the temp project
    private File getSettingsFile() {
        return new File(projectDir, "settings.gradle.kts");
    }

    // Helper to get reference to build.gradle.kts in the temp project
    private File getBuildFile() {
        return new File(projectDir, "build.gradle.kts");
    }

    // Create minimal build and settings files before each test
    @BeforeEach
    void setup() throws IOException {
        // Empty settings.gradle
        Files.writeString(getSettingsFile().toPath(), "");

        // Apply the plugin and configure the extension in build.gradle
        Files.writeString(getBuildFile().toPath(), """
                plugins {
                    id("com.handle.scwac")
                }
                scwac {
                    fatJar = file("/path/to/app.jar");
                }
                """);
    }

    @Test
    public void test() {
        // 通过GradleRunner执行extractFatJar任务
        BuildResult result = GradleRunner.create()
                                         .withProjectDir(projectDir)
                                         .withPluginClasspath()
                                         .withArguments("extractFatJar")
                                         .build();
        // Assertions.assertEquals(TaskOutcome.SUCCESS, result.getOutput());
        System.out.println(result.getOutput());
    }
}
```

#### 消费者项目

除了新建一个项目来创建插件外，还可以用下面的项目结构创建插件

这样一来就没有functionalTest的复杂配置，插件开发、测试、验证一条龙

```text
.
├── settings.gradle.kts // Include custom plugin
├── build.gradle.kts    // Applies custom plugin
│
└── plugin
    ├── settings.gradle.kts
    ├── build.gradle.kts
    └── src
       ...
```

```kotlin
// 根项目 settings.gradle.kts
rootProject.name = "consumer"

includeBuild("plugin")
```

```kotlin
// 根项目 build.gradle.kts
plugins {
    // 注意是没有版本的
    id("com.handle.release")
}

// 配置块
release {
    fatJar = file("/path/to/app.jar");
}
```

#### 消费者项目2

消费者项目除了上面的结构外，还可以是下面的结构

```text
.
├── gradlew
├── settings.gradle.kts
├── plugin/
└── consumer/ 
    ├── settings.gradle.kts
    └── build.gradle.kts
```

```kotlin
// 根项目 settings.gradle.kts
rootProject.name = "root"

includeBuild("consumer")
```

```kotlin
// plugin/build.gradle.kts
plugins {
    id("java-gradle-plugin")
    // 注意插件项目中，如果插件有使用版本目录的写法，要改成id和版本的写法来应用插件
    // 因为在Composite Build中, plugin项目没有权限访问根项目的 libs.versions.toml 文件
    // alias(libs.plugins.kotlin.jvm)
    id("org.jetbrains.kotlin.jvm") version "2.4.21"
}
```

```kotlin
// consumer/settings.gradle.kts
pluginManagement {
    // 包含plugin构建
    includeBuild("../plugin")
    repositories {
        gradlePluginPortal()
    }
}

rootProject.name = "consumer"
```

```kotlin
// consumer/build.gradle.kts
plugins {
    // 注意是没有版本的
    id("com.handle.release")
}

// 配置块
release {
    fatJar = file("/path/to/app.jar");
}
```

#### 发布二进制插件

maven-publish插件：可以发布jar、库、插件

- 在上面的项目添加 maven-publish插件

- 发布配置

```kotlin
publishing {
    repositories {
        // 发布到本地maven仓库
        mavenLocal()
        // 发布到指定本地目录
        maven {
            url = uri("${layout.projectDirectory}/publish")
        }
        // 发布到build/publish
        maven {
            url = layout.buildDirectory.dir("publish").get().asFile.toURI()
        }
    }
}
```

- 执行发布任务

```sh
./gradlew publish
```

#### 引入maven本地仓库的插件

```kotlin
// settings
pluginManagement {
    repositories {
        mavenLocal()
        // 发布到build/publish的插件的仓库的写法
        maven {
            url = file("../plugin/build/publish").toURI()
        }
        gradlePluginPortal()
    }
}

// build
plugins {
    id("java")
    // 这时候就要指定版本了
    id("com.handle.release") version "1.0.0"
}
```

### 内部插件

- 对象插件，就是实现了org.gradle.api.Plugin接口的插件，每个Java Gradle插件都有一个plugin id

```groovy
// dsl写法
plugins {
    id 'java'
}

// apply的map具名参数写法，value可以是插件id、插件的全限定类名、插件的类名（插件所在类的包已经被引入的情况）
apply plugin:'java'

// apply的闭包写法
apply {
    plugin 'java'
}
```

### 第三方插件

```groovy
// 这种写法必须保证插件已经被托管了，否则要用传统方式
plugins {
    id 'org.springframe.boot' version '2.4.1'
}

// 传统方式，要求这个buildscript要在文件开头
buildscript {
    ext {
        // 定义版本
        v="3.2.0"
    }
    repositories {
        // 插件从哪里下载
    }
    dependencies {
        // 引入插件插件gav
        classpath("g:a:${v}")
    }
}

apply plugin: "io.spring.dependency-management"
```

### 用户自定义插件

- 创建buildSrc目录，它是Gradle默认的插件目录
    - 新建gradle模块，模块名为buildSrc
    - 只保留里面的build文件夹、src目录和build.gradle文件
    - 项目根目录settings.gradle中对buildSrc的声明删了

```groovy
// 实现接口
class MyPlugin implements Plugin<Project> {
    void apply(Project project) {
        // todo
    }
}
// 应用插件
apply plugin: MyPlugin
```

## Dataflow Action

Dataflow Actions是Gradle最新的推荐方式，用于响应构建生命周期和处理构建范围内的事件

它们优于BuildListener等旧方法，因为它们与配置缓存完全兼容，从而实现更快、更可靠的构建

FlowAction是一个声明性的、孤立的、惰性的工作单元，它响应特定的事件而运行，比如构建完成

### Dataflow API

- Dataflow API的关键组件是
    - `FlowScope` 一个允许你注册在特定条件下触发的FlowAction的服务
    - `FlowAction<T>` 实现的接口，用于定义运行的实际逻辑
    - `FlowParameters` 为FlowAction的所有输入提供的容器

### 创建一个Dataflow Action

- 创建Extension

```java
public interface ReleaseExtension {
    // 在这里定义输入属性，记得用懒加载属性
    Property<String> getP();

    Property<Boolean> getBuildFailed();
}
```

- 创建FlowAction类

```java
public abstract class ReleaseBuildFlowAction implements FlowAction<ReleaseBuildFlowAction.Params> {
    private static final Logger LOGGER = Logging.getLogger(ReleaseBuildFlowAction.class);

    // 定义FlowAction的入参
    public static abstract class Params implements FlowParameters {
        @Input
        public abstract Property<String> getP();

        @Input
        public abstract Property<Boolean> getBuildFailed();
    }

    // 在构建结束时自动运行
    @Override
    public void execute(Params parameters) {
        // 下面是LOGGER的方法的使用例子
        LOGGER.lifecycle("{}", parameters.getP().get());
        LOGGER.error("{}", parameters.getBuildFailed().get());
    }
}
```

- 注册FlowAction

```java
public abstract class ReleasePlugin implements Plugin<Project> {
    @Inject
    public abstract FlowScope getFlowScope();

    @Inject
    public abstract FlowProviders getFlowProviders();

    // 重写apply方法，该方法会在应用插件到项目时（通过build.gradle(.kts)）调用
    @Override
    public void apply(Project project) {
        // 注册任务，省略

        // 注册extension
        ReleaseExtension releaseExtension = project.getExtensions()
                // 这里的name也是DSL块的名称
                // DSL块的属性会保存到这个Extension实例中
                .create("release", ReleaseExtension.class);

        // 在Plugin中注册Dataflow Action
        // 使用Dataflow API连接到构建生命周期
        // getFlowScope() 用来注册Dataflow Action
        // always 作用域意味着它将在每次构建后运行，不管结果如何
        // getFlowProviders()通过buildWorkResult provider提供对构建数据的访问，例如它是否成功或失败
        getFlowScope().always(ReleaseBuildFlowAction.class, spec -> {
            spec.getParameters().getP().convention(releaseExtension.getP());
            spec.getParameters()
                    .getBuildFailed()
                    .set(getFlowProviders().getBuildWorkResult().map(it -> it.getFailure().isPresent()));
        });
    }
}
```

## 最佳实践

使用 Kotlin DSL

- 如果一个插件依赖另一个插件才能正常工作，要显式在Plugin.apply()方法的开始应用该插件

```kotlin
class MyPlugin : Plugin<Project> {
    override fun apply(project: Project) {
        // If your plugin requires 'java', apply it so order doesn’t matter
        project.pluginManager.apply("java")
        // Now it's safe to configure Java things immediately
        project.extensions.configure(JavaPluginExtension::class.java) {
            toolchain.languageVersion.set(JavaLanguageVersion.of(21))
        }
    }
}
```

- 如果一个插件只需要与另一个插件集成，使用pluginManager.withPlugin() 或 plugins.configureEach {}对它的应用做出反应

```kotlin
// Configure behavior that depends on required-plugin using the plugin id (preferred)
project.pluginManager.withPlugin("com.example.required-plugin") {  }

// Configure behavior that depends on RequiredPlugin using the plugin class (if no id is available)
project.plugins.configureEach { plugin ->
    when (plugin) { is com.example.RequiredPlugin -> {  } }
}
```

- 在gradle.properties中设置构建标志而不是在命令行中设置

```properties
org.gradle.continue=true
```

### 不要在子项目中使用gradle.properties

如果需要跨多个子项目应用属性，那么将配置提取到约定插件中

- 例子，项目结构如下

```text
├── buildSrc
│   └──  ⋮
├── app
│   ├── ⋮
│   └── build.gradle.kts
├── utilities
│   ├── ⋮
│   └── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

- 根项目settings.gradle.kts

```kotlin
rootProject.name = "gradle-properties-demo"
include("app")
include("utilities")
```

- gradle.properties

```properties
# This file is located in the root of the build
propertyA=fixedValue
propertyB=someValue
```

- buildSrc/build.gradle.kts

```kotlin
plugins {
    // 通过id应用的写法还没找出来
    `kotlin-dsl`
}
```

- buildSrc/src/main/kotlin/ProjectProperties.kt

```kotlin
import org.gradle.api.provider.Property

// 定义一个简单的extension类型来保存属性值
interface ProjectProperties {
    val propertyA: Property<String>
    val propertyB: Property<String>
}
```

- 创建插件：buildSrc/src/main/kotlin/project-properties.gradle.kts

```kotlin
// 创建约定插件
// 插件id就是文件名：project-properties
// 插件配置块名称是：myProperties
extensions.create<ProjectProperties>("myProperties")

// 注册一个任务
tasks.register("printProperties") {
    // 获取存放属性值的扩展类型实例
    val myProperties = project.extensions.getByName("myProperties") as ProjectProperties
    val projectName = project.name
    doLast {
        // 从扩展类型实例获取属性值
        println("propertyA in ${projectName}: ${myProperties.propertyA.get()}")
        println("propertyB in ${projectName}: ${myProperties.propertyB.get()}")
    }
}
```

- 应用该约定插件并配置属性：app/build.gradle.kts

```kotlin
plugins {
    id("project-properties")
}

myProperties {
    // 使用根项目gradle.properties的属性值
    propertyA = providers.gradleProperty("propertyA")
    propertyB = providers.gradleProperty("propertyB")
}
```

- 应用该约定插件并配置属性：utilities/build.gradle.kts

```kotlin
plugins {
    id("project-properties")
}

myProperties {
    // 使用根项目gradle.properties的属性值
    propertyA = providers.gradleProperty("propertyA")
    // 当子项目之间的属性值不一样时，直接设置而不是从根项目gradle.properties中获取
    propertyB = "otherValue"
}
```

### 避免使用afterEvaluate

避免使用`project.afterEvaluate {}`来配置任务，连接属性或响应插件应用

而用惰性属性和pluginManager.withPlugin()替代

pluginManager.withPlugin()在插件应用的时候调用

### 非任务类通过Logging.getLogger(MyClass.class)获取Logger

非任务类通过Logging.getLogger(MyClass.class)获取Logger而不是通过project.logger 或 script.logger

在任务类中，使用继承的Task.getLogger() 获取Logger

### 不要在根项目放源文件

根项目是Gradle中的一个特殊Project，作为构建的入口点

它是配置一些全局应用于整个构建的设置和约定的地方，这些设置和约定不是通过Settings配置的

根项目不应该用于源文件，它们应该位于一个单独的Gradle项目中

从一开始就像这样设置你的构建也会使你在未来的构建中更容易添加新项目

### 构建逻辑更推荐使用build-logic组合构建

官方更推荐用组合构建而不是buildSrc来创建约定插件项目

- 自定义插件例子

```text
├── build-logic
│    ├── plugin
│    │    ├── build.gradle.kts
│    │    └── src
│    │        └── main
│    │            └── java
│    │                └── org
│    │                    └── example
│    │                        ├── MyPlugin.java
│    │                        └── MyTask.java
│    └── settings.gradle.kts
├── build.gradle.kts
└── settings.gradle.kts
```

- 根项目settings.gradle.kts

```kotlin
includeBuild("build-logic")

rootProject.name = "favor-composite-builds"
```

- build-logic/settings.gradle.kts

```kotlin
rootProject.name = "build-logic"

include("plugin")
```

- build-logic/plugin/build.gradle.kts

```kotlin
plugins {
    `java-gradle-plugin`
}

gradlePlugin {
    plugins {
        create("myPlugin") {
            id = "org.example.myplugin"
            implementationClass = "org.example.MyPlugin"
        }
    }
}
```

### 避免无意中创建空项目

```text
├── settings.gradle.kts
├── app/ 子项目1
│   ├── build.gradle.kts
│   └── src/
└── subs/ 只是一个层级目录
    └── web/ 只是一个层级目录
        ├── my-web-module/ 子项目2
            ├── src/
            └── build.gradle.kts
```

- settings.gradle.kts

```kotlin
include(":app")
// 错误写法
// 导致创建:subs、:subs:web这两个空项目
include(":subs:web:my-web-module") 

// 正确写法
include(":my-web-module")
// Project.projectDir属性指定项目路径
// 还能使用短名称执行任务，如:my-web-module:build（长名称gradle :subs:web:my-web-module:build）
project(":my-web-module").projectDir = file("subs/web/my-web-module")
```

除了写法外，对于没必要的目录可以不用创建

子项目直接扁平化挂到根项目下

### 为公共构建逻辑使用约定插件

### 在Settings文件中设置依赖仓库

- 不要在build文件中设置依赖仓库

```kotlin
buildscript {
    repositories {
        mavenCentral()
        gradlePluginPortal()
    }
}

plugins {
    id("java")
}

repositories {
    mavenCentral()
}
```

- 而应该在settings文件中设置

```kotlin
pluginManagement {
    repositories {
        mavenCentral()
        gradlePluginPortal()
    }
}
// 虽然dependencyResolutionManagement.repositories API正在孵化，但是官方推荐首选使用它来声明仓库
dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories {
        mavenCentral()
    }
}
```

### 当指定了多个依赖仓库时，使用内容过滤

- 不要这么做

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        google()
    }
}
```

- 要这么做

```kotlin
// 写法1，使用包含过滤
dependencyResolutionManagement {
    repositories {
        google {
            content {
                // Use this repository for androidx and GMS dependencies
                includeGroupByRegex("androidx.*")
                includeGroup("com.google.gms")
            }
        }
        // Specify the fallback repository last
        mavenCentral()
    }
}

// 写法2，使用排除过滤，通常比包含过滤更好
dependencyResolutionManagement {
    repositories {
        exclusiveContent {
            forRepository {
                google()
            }
            filter {
                // Only use this repository, and use this repository only, for androidx and GMS dependencies
                includeGroupByRegex("androidx.*")
                includeGroup("com.google.gms")
            }
        }
        // Specify the fallback repository last
        mavenCentral()
    }
}
```

### 排除依赖的范围要越小越好

避免使用configurations.all { …​ } 或 configurations.configureEach { …​ }全局排除

将排除附加到特定的依赖项，而不是将它们应用到整个配置

从组中排除单个模块，而不是排除整个组

- 不要这么做

```kotlin
dependencies {
    // 包含传递依赖 cglib:cglib 和 org.ow2.asm:asm-util
    implementation("org.apache.commons:commons-pool2:2.12.1")
    // 包含传递依赖 cglib:cglib 和 also javaassist:javassist
    implementation("org.hibernate:hibernate-core:3.6.10.Final")
    // ... other dependencies ...
}

configurations {
    // 这样写会排除implementation作用域的所有group为cglib的依赖
    "implementation" {
        exclude(group = "cglib")
    }

    // 这样写会排除implementation作用域的所有org.ow2.asm:asm-util 依赖
    "implementation" {
        exclude(group = "org.ow2.asm", module = "asm-util")
    }
}

// 这样写的影响范围更大，对于所有（包括插件）的javaassist:javassist依赖都会排除
configurations.configureEach {
    exclude(group = "javassist", module = "javassist") (4)
}
```

- 应该这样做

```kotlin
dependencies {
    implementation("org.apache.commons:commons-pool2:2.12.1") { 
        // 只排除该依赖的传递依赖
        exclude(group = "cglib", module = "cglib") 
        exclude(group = "org.ow2.asm", module = "asm-util")

    }
    implementation("org.hibernate:hibernate-core:3.6.10.Final") {
        // 只排除该依赖的传递依赖
        exclude(group = "cglib", module = "cglib")
        exclude(group = "javassist", module = "javassist")
    }
    // ... other dependencies ...
}
```

### 不要在任务执行时访问Project实例

### 使用UTF-8文件编码

- gradle.properties

```properties
org.gradle.jvmargs=-Dfile.encoding=UTF-8
```

### 使用构建缓存

构建缓存会保存任务执行结果

- gradle.properties

```properties
org.gradle.caching=true
```

### 使用配置缓存

配置缓存会保存配置阶段的结果

如果下一次构建没有配置变更，Gradle会跳过配置并加载缓存的任务图，直接跳转到任务执行

官方推荐使用构建缓存，由于许多现有的构建和插件尚未完全兼容,采用构建缓存可能涉及重构构建逻辑

因此官方并没有默认启用构建缓存，需要手动启用

- gradle.properties

```properties
org.gradle.configuration-cache=true
```

### 校验Gradle发行版的SHA-256码

请始终在 gradle-wrapper.properties 文件中设置 distributionSha256Sum 属性,以验证下载的 Gradle 发行版的完整性

官方SHA-256校验和记录可在Gradle发布页面找到

- gradle-wrapper.properties

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.6-bin.zip
distributionSha256Sum=2b3f4...sha256-here...f4511
```

### 构建输出应该是可复现的

```kotlin
plugins {
    `java-library`
}

// 对于使用了java、java-library、application插件的项目，应该声明java { toolchain { …​ } } 块
java {
    toolchain {
        // Choose your project's required version
        // 如果JAVA_HOME的版本不是该版本，Gradle会自动提供一个JDK
        languageVersion = JavaLanguageVersion.of(27) 
    }
}

// 影响 Jar, War, Ear, Zip, Tar
tasks.withType<AbstractArchiveTask>().configureEach {
    // Gradle 9+ 是默认，对于老版本应该手动这样设置
    isPreserveFileTimestamps = false
    isReproducibleFileOrder = true
}
```

### 安全构建发布工件

```sh
# --rerun-tasks 忽略任务的 UP-TO-DATE 检查，强制重新执行所有任务
./gradlew clean publish --no-build-cache --no-configuration-cache --rerun-tasks
```

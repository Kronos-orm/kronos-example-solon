# kronos-example-solon

-------------------------

[English](https://github.com/Kronos-orm/kronos-example-solon/blob/main/README.md) | 简体中文

这是一个基于Solon + Kronos ORM + JDK 17 + Maven + Kotlin 2.5.0的示例项目。

如果您想了解更多关于Kronos的信息，请访问[Kronos](https://www.kotlinorm.com/)。

## NOTICE
**如果您在IntelliJ IDEA中构建失败，并使用Maven进行构建，请尝试启用以下设置：Settings / Build, Execution, Deployment / Build Tools / Maven / Runner / Delegate IDE build/run actions to Maven。**

## 引入Maven依赖

**1. 添加Kronos依赖**

```xml
<dependencies>
<dependency>
    <groupId>com.kotlinorm</groupId>
    <artifactId>kronos-core</artifactId>
    <version>0.5.0</version>
</dependency>
<dependency>
    <groupId>com.kotlinorm</groupId>
    <artifactId>kronos-jdbc-wrapper</artifactId>
    <version>0.5.0</version>
</dependency>
</dependencies>
```

**2. 添加Kotlin编译器插件**

```xml
<plugins>
<plugin>
    <groupId>org.jetbrains.kotlin</groupId>
    <artifactId>kotlin-maven-plugin</artifactId>
    <extensions>true</extensions>
    <configuration>
        <args>
            <arg>-Xcollection-literals</arg>
            <arg>-Xcontext-sensitive-resolution</arg>
        </args>
        <compilerPlugins>
            <plugin>all-open</plugin>
            <plugin>kronos-maven-plugin</plugin>
        </compilerPlugins>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>org.jetbrains.kotlin</groupId>
            <artifactId>kotlin-maven-allopen</artifactId>
            <version>${kotlin.version}</version>
        </dependency>
        <dependency>
            <groupId>com.kotlinorm</groupId>
            <artifactId>kronos-maven-plugin</artifactId>
            <version>0.5.0</version>
        </dependency>
    </dependencies>
</plugin>
</plugins>
```

## 配置数据源

项目中使用了kronos-jdbc-wrapper，您可以按以下方式配置数据源，也可以替换为其他wrapper或自定义wrapper。

```kotlin
import com.kotlinorm.Kronos
import com.kotlinorm.beans.config.Naming
import com.kotlinorm.wrappers.KronosJdbcWrapper
import org.apache.commons.dbcp2.BasicDataSource

@SolonMain
class App

@Inject("\${db.url}")
var dbUrl: String? = null

@Inject("\${db.username}")
var dbUsername: String? = null

@Inject("\${db.password}")
var dbPassword: String? = null

val ds by lazy {
    BasicDataSource().apply {
        driverClassName = System.getenv("MYSQL_DRIVER") ?: "com.mysql.cj.jdbc.Driver"
        url = System.getenv("MYSQL_JDBC_URL") ?: dbUrl ?: "jdbc:mysql://localhost:3306/kronos_testing"
        username = System.getenv("MYSQL_USERNAME") ?: dbUsername ?: "kronos"
        password = System.getenv("MYSQL_PASSWORD") ?: dbPassword ?: "kronos"
    }
}

val pool by lazy { KronosJdbcWrapper(ds) }

fun configureKronos() {
    with(Kronos) {
        dataSource = { pool }
        naming.column = Naming.LINE_HUMP
        naming.table = Naming.LINE_HUMP
    }
}

fun main(args: Array<String>) {
    configureKronos()
    Solon.start(App::class.java, args)
}
```

## 运行项目

运行项目后，访问以下URL，即可查看结果：

```
http://localhost:8082
```

如果接口返回的结果如下图所示，则表示Kronos已成功运行，编译器插件也已正常工作。

![screen](https://github.com/Kronos-orm/kronos-example-solon/blob/main/screenshot/img.png?raw=true)

## 日志

Kronos 默认输出到控制台。通过统一开关关闭日志；重新开启时保留日志类型、路径和自定义工厂：

```kotlin
Kronos.logging.enabled = false
Kronos.logging.enabled = true
```

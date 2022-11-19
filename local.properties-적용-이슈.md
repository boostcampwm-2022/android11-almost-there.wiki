# local.properties 를 통해 MAP_API_KEY를 등록할 때 겪었던 Issue

<b>local.properties
```
MAP_APP_KEY = "APP_KEY"
```

## build.gradle 과 build.gradle.kts 차이 이슈

<b>build.gradle 의 경우
```
Properties properties = new Properties()
properties.load(project.rootProject.file('local.properties').newDataInputStream())

buildConfigField "String", "APP_KEY", properties["APP_KEY"]
```
<b>build.gradle.kts의 경우
```
import java.util.Properties

// 참고: [build.gradle.kts 참고](https://gist.github.com/gtomek/b56477df158eb49f1bb7eeda95b3e14d)

android {
    defaultConfig {
        ...
        val projectProperties = readProperties(file("../project.properties"))
        buildConfigField("String", "STATIC_VECTOR", projectProperties["staticVector1"] as String)
    }
  
}
fun readProperties(propertiesFile: File) = Properties().apply {
    propertiesFile.inputStream().use { fis ->
        load(fis)
    }
}
```

## gradleLocalProperties 적용 안됨

```
import com.android.build.gradle.internal.cxx.configure.gradleLocalProperties

// 참고 페이지: [build.gradle.kts 참고 사이트](https://velog.io/@yuuuzzzin/Android-local.properties%EB%A5%BC-%ED%86%B5%ED%95%B4-API-key-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%B3%B4%EA%B4%80%ED%95%98%EA%B8%B0)

android {
    defaultConfig {
    	...
 	buildConfigField("String", "API_KEY", getApiKey("API_KEY"))
    }
}

fun getApiKey(propertyKey: String): String {
    return gradleLocalProperties(rootDir).getProperty(propertyKey)
}
```
-> 왜 적용이 안되는지에 대한 학습 필요

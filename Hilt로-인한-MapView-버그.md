> 옮기는 중입니다([원본 링크](https://fuchsia-moonflower-fe0.notion.site/Dagger-Hilt-7cf8ef1b81144104bfe67676dc03b400))

# 목차

# 학습 배경 및 목표

## 멀티 모듈에서의 Hilt

## T mapView가 보이지 않아요…!

우리 프로젝트에서는 지도가 필요해서 [[T Map](https://tmapapi.sktelecom.com/main.html#android/guide/androidGuide.sample1)](https://tmapapi.sktelecom.com/main.html#android/guide/androidGuide.sample1)을 사용 중이다.

그런데 분명 테스트할 때는 순조롭게 보이던 MapView가

구조를 고친 후 보이지 않게 되었다…😢

![MapView로 이동하는 코드에서 강제로 쓱 가버린다.](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2e66991c-14c0-4fc0-b52b-7a089af798a3/Untitled.gif)

MapView로 이동하는 코드에서 강제로 쓱 가버린다.

앱이 **강제종료**되는 것도 아니고..  대체 왜지? 하고 있다가,

Log 탭에서 다음과 같은 오류를 내뱉는 것을 확인했다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/472d95fb-d58b-4446-8953-d31742d82f45/Untitled.png)

```kotlin
java.lang.ClassCastException: dagger.hilt.android.internal.managers.ViewComponentManager$FragmentContextWrapper cannot be cast to android.app.Activity
2022-11-23 02:58:56.794 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.TMapView$2.OnUpdateMyPosition(TMapView.java:207)
2022-11-23 02:58:56.794 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.vsm.map.MapEngine.changeMyPositionCallback(SourceFile:4)
2022-11-23 02:58:56.794 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.vsm.map.MapRenderer.nativeRenderScene(Native Method)
2022-11-23 02:58:56.795 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.vsm.map.MapRenderer.onDrawFrame(SourceFile:29)
2022-11-23 02:58:56.795 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.vsm.map.MapSurface$g.k(SourceFile:633)
2022-11-23 02:58:56.795 18024-18162 System.err              com.woory.almostthere                W  	at com.skt.tmap.vsm.map.MapSurface$g.run(SourceFile:7)
```

> *“Hilt…? 관련 오류인 것 같은데??”*
> 

왠 Hilt? Hilt는 의존성 주입할 때만 대충 사용하면 되지 않았던가?

라고 무심하게 생각하면서 해당 MapView를 띄우던

Fragment의 `@AndroidEntryPoint`를 지워보니까 정상적으로 동작하는 것을 확인했다

와 해결

은 무슨

> 우리 앱에서 `MapView`는 여기저기서 쓰이는데.. 항상 Hilt 관련 코드에 있던 `@AndroidEntryPoint`를 마음대로 빼줘도 되는 걸까?
> 

멘토링을 통해서 이 문제는 “`Dagger` 이해도 부족”이라는 결론이 나왔다.

주입하는 거는 막 했으면서 정작 `@AndroidEntryPoint`가 정확하게 뭐하는지도 몰랐다는 것.

그냥 쉽네~ 하고 사용방법만 쓱 익히고 온 상태라 이 사태가 발생했다는 것이다….

그래서 학습 목표는 “이 문제를 알 때까지 `Dagger`를 파보고 왜 이런지 분석해보자!”

# 학습 내용

[[Dagger 기본사항 | Android 개발자 | Android Developers](https://developer.android.com/training/dependency-injection/dagger-basics?hl=ko)](https://developer.android.com/training/dependency-injection/dagger-basics?hl=ko)

## Dagger

기본적으로 Hilt와 비슷함.

Inject == 인스턴스를 만드는 방법을 알려주는 역할

```kotlin
// @Inject lets Dagger know how to create instances of this object
class UserRepository @Inject constructor(
    private val localDataSource: UserLocalDataSource,
    private val remoteDataSource: UserRemoteDataSource
) { ... }
```

위의 코드는 다음을 알려준다.

1. UserRepository 인스턴스를 만드는 방법
2. 종속 항목은 UserLocalDataSource 및 UserRemoteDataSource

그럼 이렇게 Inject로 방법을 알려주는 것만으로 의존성 주입이 가능할까?

아니다. 어떻게 할 수 있을 지만이 아닌, 어디에 있는지도 알아야 한다.

Dagger 공식 문서에서 다음과 같은 설명이 있다.

> Dagger can create **a graph of the dependencies** in your project that it can use to find out where it should get those dependencies when they are needed. To make Dagger do this, you need to create an interface and annotate it with `@Component`. Dagger creates a container as you would have done with manual dependency injection.
> 

Dagger는 위치를 찾기 위해서 Application 그래프라는 걸 생성한다.

![https://developer.android.com/training/dependency-injection/dagger-android#dagger-modules](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b226899c-108a-4947-980c-89db384f8a64/Untitled.png)

https://developer.android.com/training/dependency-injection/dagger-android#dagger-modules

이 Application 그래프에서 화살표는 인스턴스간 의존성을 말한다.

어렵지 않다. Application 그래프는 

Dagger에서 쓰는 Component는 Hilt의 InstallIn

HiltAndroidApp 은 Hilt 코드 생성을 트리거한다.

Singleton == 인스턴스 범위를 애플리케이션 컨테이너로 지정하는 주석

애플리케이션 컨테이너에서 항상 같은 인스턴스를 제공

인터페이스나 프로젝트에 포함되지 않은 클래스와 같이 **생성자가 삽입될 수 없는 유형**의 결합을 Hilt 모듈에 포함합니다. ⇒ (@Bind, @Provides)

In those cases, you can create an entry point using the @EntryPoint annotation. An entry point is the boundary between code that is managed by Hilt and code that is not. It is the point where code first enters into the graph of objects that Hilt manages. Entry points allow Hilt to use code that Hilt does not manage to provide dependencies within the dependency graph.

EntryPoint는 진입점.

이러한 경우 @EntryPoint 주석을 사용하여 진입점을 작성할 수 있습니다. 진입점은 Hilt가 관리하는 코드와 그렇지 않은 코드 사이의 경계이다. 힐트가 관리하는 객체의 그래프에 코드가 처음 입력되는 지점이다. 진입점을 통해 Hilt는 Hilt가 관리하지 않는 코드를 사용하여 종속성 그래프 내에서 종속성을 제공할 수 있습니다.

Graph는 의존성 관계를 나타내주는 느낌

Container는 HiltAndroidApp 같은 것.

[[Hilt로 의존성 주입 시작하기](https://beomseok95.tistory.com/365)](https://beomseok95.tistory.com/365)

Hilt 개념 사용법

[[[안드로이드] Hilt 개념 설명 및 사용법[2]](https://f2janyway.github.io/android/hilt2/)](https://f2janyway.github.io/android/hilt2/)

도움된다는 Dagger 사용

[[Dagger 2 Tutorial Part 1 - WHAT IS DEPENDENCY INJECTION - Android Studio Tutorial](https://www.youtube.com/watch?v=ZZ_qek0hGkM&list=PLrnPJCHvNZuA2ioi4soDZKz8euUQnJW65)](https://www.youtube.com/watch?v=ZZ_qek0hGkM&list=PLrnPJCHvNZuA2ioi4soDZKz8euUQnJW65)

문제 발생 원인

[[dagger.hilt.android.internal.managers.ViewComponentManager$FragmentContextWrapper cannot be cast to android.app.Activity](https://stackoverflow.com/questions/64341415/dagger-hilt-android-internal-managers-viewcomponentmanagerfragmentcontextwrappe)](https://stackoverflow.com/questions/64341415/dagger-hilt-android-internal-managers-viewcomponentmanagerfragmentcontextwrappe)

[[Koin에서 Hilt로 넘어가며 겪었던 이슈들](https://medium.com/hongbeomi-dev/koin%EC%97%90%EC%84%9C-hilt%EB%A1%9C-%EB%84%98%EC%96%B4%EA%B0%80%EB%A9%B0-%EA%B2%AA%EC%97%88%EB%8D%98-%EC%9D%B4%EC%8A%88%EB%93%A4-5fe2c141ab51)](https://medium.com/hongbeomi-dev/koin%EC%97%90%EC%84%9C-hilt%EB%A1%9C-%EB%84%98%EC%96%B4%EA%B0%80%EB%A9%B0-%EA%B2%AA%EC%97%88%EB%8D%98-%EC%9D%B4%EC%8A%88%EB%93%A4-5fe2c141ab51)

[[DI 기본개념부터 사용법까지, Dagger2 시작하기](https://medium.com/@maryangmin/di-%EA%B8%B0%EB%B3%B8%EA%B0%9C%EB%85%90%EB%B6%80%ED%84%B0-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B9%8C%EC%A7%80-dagger2-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-3332bb93b4b9)](https://medium.com/@maryangmin/di-%EA%B8%B0%EB%B3%B8%EA%B0%9C%EB%85%90%EB%B6%80%ED%84%B0-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B9%8C%EC%A7%80-dagger2-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-3332bb93b4b9)

[[Using Hilt Custom Component](https://myungpyo.medium.com/using-hilt-custom-component-c8227d89aed6)](https://myungpyo.medium.com/using-hilt-custom-component-c8227d89aed6)

[[Android Context](https://developside.tistory.com/103)](https://developside.tistory.com/103)

[[[Android] Context 제대로 알고 사용하자!](https://s2choco.tistory.com/10)](https://s2choco.tistory.com/10)

[[뱅크샐러드 안드로이드 앱에서 Koin 걷어내고 Hilt로 마이그레이션하기 | 뱅크샐러드](https://blog.banksalad.com/tech/migrate-from-koin-to-hilt/)](https://blog.banksalad.com/tech/migrate-from-koin-to-hilt/)

# 기타 학습 키워드

# 참고 사이트

[[Dagger 기본사항 | Android 개발자 | Android Developers](https://developer.android.com/training/dependency-injection/dagger-basics?hl=ko)](https://developer.android.com/training/dependency-injection/dagger-basics?hl=ko)
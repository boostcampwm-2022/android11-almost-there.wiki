
# 학습 배경 및 목표

## 버그 발생 : T mapView가 보이지 않아요…!

우리 프로젝트에서는 지도가 필요해서 [T Map](https://tmapapi.sktelecom.com/main.html#android/guide/androidGuide.sample1)을 사용 중이다.

그런데 분명 테스트할 때는 순조롭게 보이던 MapView가

구조를 고친 후 보이지 않게 되었다…😢

![gif](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2e66991c-14c0-4fc0-b52b-7a089af798a3/Untitled.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221206T041818Z&X-Amz-Expires=86400&X-Amz-Signature=825088ba167cd3f72fa09dccd274cc0e76a2059a22e0a204e556019f3ba48738&X-Amz-SignedHeaders=host&x-id=GetObject)
- MapView로 이동하는 코드에서 강제로 쓱 가버린다.

앱이 **강제종료**되는 것도 아니고..  대체 왜지? 하고 있다가,

Log 탭에서 다음과 같은 오류를 내뱉는 것을 확인했다.

![image](https://user-images.githubusercontent.com/76458724/205812877-b8d90b3a-fca2-4efa-b006-604985c45e8d.png)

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

왠 Hilt? Hilt는 의존성 주입할 때만 대충 사용하면 되지 않았던가?

라고 무심하게 생각하면서 해당 MapView를 띄우던

Fragment의 `@AndroidEntryPoint`를 지워보니까 정상적으로 동작하는 것을 확인했다

와 해결

</br>

은 무슨

> 우리 앱에서 `MapView`는 여기저기서 쓰이는데.. 항상 Hilt 관련 코드에 있던 `@AndroidEntryPoint`를 마음대로 빼줘도 되는 걸까?

- 코드를 차근차근 뜯어보고, 알게 된 내용을 정리한다.

</br>

# 학습 정리

뱅크샐러드의 기술 블로그에서 확인한 바로는,
해당 오류는 `Fragment.context != Activity` 때문이라고 하는데, 
왜 TMapView에서 발생하게 된 것인가?

</br>

## Hilt_Fragment 내부 코드 살펴보기

- 오류를 다시 보면, `ViewComponentManager$FragmentContextWrapper`를 `Activity`로 cast 할 수 없다고 한다.
- Fragment에서 MapView를 사용하고 있기는 한데....

### 기존 사용하던 Fragment는?
- Fragment는 Activity와 달리 `context`를 상속 받지 않는다.
- 따라서 Fragment에서 context가 필요한 경우엔(Toast, startActivity 등_ Activity의 context를 사용하게 된다.

### Hilt의 Fragment 내부 코드 살펴보기
- 그러나 Hilt의 Fragment는 Activity의 context가 아니다.
- 다음은 debug된 Hilt_MainFragment.java 내부 코드이다.
-  getContext를 할 때 `componentContext`를 반환하고 있다.
![image](https://user-images.githubusercontent.com/76458724/206603598-35d36876-a080-463a-ae3c-422be9ee13ce.png)

-> `componentContext`를 만드는 코드에 가보자

![image](https://user-images.githubusercontent.com/76458724/206603890-b7872786-71c2-45cb-b8c5-b5361215d53a.png)
![image](https://user-images.githubusercontent.com/76458724/206604498-01b7b5a4-e976-4743-8fa4-5186fda39968.png)
![image](https://user-images.githubusercontent.com/76458724/206604820-f0cdbc24-3b24-4cb9-8232-a8dffd326741.png)
- `FragmentComponentManager`의 `createContextWrapper()`에 super.context() (== Activity.context)와 fragment 자신을 매개변수로 넘겨서 `componentContext`를 생성한다.
-  이를 받은 `createContextWrapper`는 `ViewComponentManager`에 정의된 `FragmentContextWrapper` 에 생성자를 넘기고 이를 반환한다.
- componentContext를 init하는 부분에서 주석 처리가 된 부분을 번역하면 다음과 같다.
> 참고: 이 구성 요소 Context에서 제공하는 LayoutInflater는 SuperFragment의 LayoutInflater에서 복제하는 대신 기본 컨텍스트에서 가져오기 때문에 SuperFragment의 LayoutInflater와 다를 수 있습니다.

### FragmentContextWrapper?
- FragmentContextWrapper 생성하는 코드 바로 위에 FragmentContextWrapper가 정의되어있다.
- 보다시피 ContextWrapper를 상속 받고 있다.
![image](https://user-images.githubusercontent.com/76458724/206607934-2921b8c5-0869-4631-923b-1c01da2f54d5.png)
- ContextWrapper의 코드는 다음처럼 `Context`를 상속 받는 것을 알 수 있다.
![image](https://user-images.githubusercontent.com/76458724/206605132-b21aa6d9-4e4d-4d6e-a699-9df9ca614c69.png)

> 💡 **_Fragment의 `context`를 Hilt에서는 Activity를 사용하지 않고, 자기들만의 `ContextWrapper`라는 것을 만들어 이를 상속받는 `FragmentContextWrapper`를 사용한다._**

</br>

## TMapView의 내부 코드 살펴보기
- 왜 TMapView를 Fragment에서 쓰면 터지게 될까?
- 다시 한 번 에러 발생 메시지를 보자.
![image](https://user-images.githubusercontent.com/76458724/205812877-b8d90b3a-fca2-4efa-b006-604985c45e8d.png)
- ~~TMapView.java의 207줄에 가보자 -> .java 파일로 변환까지 했는데 찾을 수 없음~~
- 에러가 발생했다는 onUpdateMyPosition을 가보자!

### onUpdateMyPosition
![image](https://user-images.githubusercontent.com/76458724/206617739-b1c1d90a-1ca3-4648-8363-88ead60bd02c.png)
- ouUpdateMyPosition을 호출하는 과정에서 (Activity)로 강제 캐스팅하고 있다.
- 이 과정에서 Hilt의 ContextWrapper 특성 때문에 이 사단이 발생한 것!

</br>

## 해결 방법
- 그렇다면 어떻게 해야 할까?
- Fragment에 사용할 때는 xml에 그대로 넣지 말고, 코드에서 context를 직접 넣어서 해주자.
- 다음처럼 ViewComponentManager.FragmentContextWrapper로 해주어도 되고,
```kotlin
fun getActivityContext(context: Context): Context {  
  return if (context is ViewComponentManager.FragmentContextWrapper) {  
  context.baseContext  
  } else context  
}

TMapView(getActivityContext(requireContext()))
```

- 혹은 이렇게 해도 동작한다.
```kotlin
TMapView(requireActivity())
```

</br>

# 결론
- 사실은 딱 한 줄 추가되는 코드.
- 그러나 FragmentContextWrapper라는 새로운 개념과, 외부 라이브러리 코드를 뜯어보지 못해서 처음 봤을 때 이해를 못했던 것 같다.
- 찾아보면서 내부 코드를 보는 연습을 많이 했다!

</br>

# 참고 사이트
- 도움된다는 Dagger 사용법 유튜브
[Dagger 2 Tutorial Part 1 - WHAT IS DEPENDENCY INJECTION - Android Studio Tutorial](https://www.youtube.com/watch?v=ZZ_qek0hGkM&list=PLrnPJCHvNZuA2ioi4soDZKz8euUQnJW65)
- 문제 발생 원인
	- [dagger.hilt.android.internal.managers.ViewComponentManager$FragmentContextWrapper cannot be cast to android.app.Activity](https://stackoverflow.com/questions/64341415/dagger-hilt-android-internal-managers-viewcomponentmanagerfragmentcontextwrappe)
	- [Koin에서 Hilt로 넘어가며 겪었던 이슈들](https://medium.com/hongbeomi-dev/koin%EC%97%90%EC%84%9C-hilt%EB%A1%9C-%EB%84%98%EC%96%B4%EA%B0%80%EB%A9%B0-%EA%B2%AA%EC%97%88%EB%8D%98-%EC%9D%B4%EC%8A%88%EB%93%A4-5fe2c141ab51)
	- [DI 기본개념부터 사용법까지, Dagger2 시작하기](https://medium.com/@maryangmin/di-%EA%B8%B0%EB%B3%B8%EA%B0%9C%EB%85%90%EB%B6%80%ED%84%B0-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B9%8C%EC%A7%80-dagger2-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-3332bb93b4b9)
	- [Using Hilt Custom Component](https://myungpyo.medium.com/using-hilt-custom-component-c8227d89aed6)
	- [Android Context](https://developside.tistory.com/103)
	- [[Android] Context 제대로 알고 사용하자!](https://s2choco.tistory.com/10)
	- [뱅크샐러드 안드로이드 앱에서 Koin 걷어내고 Hilt로 마이그레이션하기 | 뱅크샐러드](https://blog.banksalad.com/tech/migrate-from-koin-to-hilt/)
- [온라인으로 .class -> .java 로 변환해주는 사이트](http://www.javadecompilers.com/)
# 요구사항
## 필요한 기능
- 원 모양 자기장 그리기
  - FillColor
- 경로 탐색 ⭐
  - 도보, 대중교통, 자동차 지원
## 있으면 좋은 기능
- 마커 애니메이션

# 사용 API 비교

## Map API 🗾
### KaKao Map

- 가장 먼저 도입을 고려했었던 앱
  
  <details>
    <summary>테스트 때문에 겪은 이슈</summary>
    <div markdown="1">
  
    - API 생성 방법

       - [카카오 맵 연동](https://lakue.tistory.com/62)
       - [카카오 맵 설정 및 각종 오류 해결](https://velog.io/@dev_2dong/Android-%EC%B9%B4%EC%B9%B4%EC%98%A4%EB%A7%B5-API-%EC%82%AC%EC%9A%A9-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EA%B0%81%EC%A2%85-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0)

    - 해시 키 
      
        ```kotlin
        private fun getHashKey() {
          var packageInfo: PackageInfo? = null
          try {
              packageInfo = packageManager.getPackageInfo(packageName, PackageManager.GET_SIGNATURES)
          } catch (e: PackageManager.NameNotFoundException) {
              e.printStackTrace()
          }
          if (packageInfo == null) Log.e("KeyHash", "KeyHash:null")
          for (signature in packageInfo!!.signatures) {
              try {
                  val md: MessageDigest = MessageDigest.getInstance("SHA")
                  md.update(signature.toByteArray())
                  Log.d("KeyHash", Base64.encodeToString(md.digest(), Base64.DEFAULT))
              } catch (e: NoSuchAlgorithmException) {
                  Log.e("KeyHash", "Unable to get MessageDigest. signature=$signature", e)
              }
          }
        }
      ```
  
  - 플랫폼에 따른 앱 키 사용

    ![image](https://user-images.githubusercontent.com/76458724/201558397-a2697f18-b2cc-485f-a3e4-81f6bf28caf4.png)
    
    - [지도 / 로컬 api 호출 시 올바른 앱 키 사용](https://devtalk.kakao.com/t/api/112872)
    - 이 중 네이티브 앱 키 사용
  
  - 각종 이슈
    
    1. import net.daum.android.map.api.MapView 말고 import net.daum.mf.map.api.MapView 를 사용
    
    2. map image를 가져올 때 네트워크 예외 처리
    
    3. 애뮬레이터에서 실행이 안 됨. 얕게 알아본 바로는 JniLibs에 없어서 그런 모양.
    
    4. 계속 흰 화면이 나올 때

         - appkey 확인, hashkey 확인

         - Manifest에서 meta-data 위치 - application 단에 있어야 한다.
    
    5. gif을 올렸을 때 움직이지 않음 -> 애니메이션 마커 불가능
    
    </div>
    </details>
* 장점
    - Google, Naver와 비교했을 때 속도가 빠름
    - 제한되어있으나 그 안에서는 무료
* 단점
    - 애니메이션 마커가 적용되지 않음.
    - 길찾기 api를 url schema로만 지원 <- ⭐
    - overlay를 선과 원으로서만 지원
    - 국내 자료밖에 없음
    - 애뮬레이터에서 실행 불가능

### Naver Map
- 장점
    - Google map에 비해 정확도가 높음
- 단점
    - 경로 탐색 요청 시 한 건당 5원 <- ⭐
    - 국내 자료밖에 없음
    - 안드로이드에서 애니메이션 마커를 지원해주지 않음

### Google Map
- Zenly에서 사용하는 Map API
- 장점
    - 90일 무료 체험
    - 그리기가 자유로움 - 애니메이션도 가능!
    - 공식 문서가 비교적 잘 되어있으며, 해외 자료가 풍부함
- 단점
    - 네이버, 카카오에 비해 속도, 정확도가 떨어짐
    - 대중 교통만 지원 <- ⭐

### T Map
- 장점
    - 애니메이션 마커 지원
    - 칠할 수 있는 다각형 그리기 지원
    - 자동차와 도보 경로 지원하며, 제한된 범위 내에서 무료이다. ⭐
    - Naver와 KaKao와 비교했을 때 Url Schema로 유도하지않고 직접 api를 제공해준다.
    - 본래 내비게이션에 특화되어있어 관련 기능이 우수하다.
- 단점
    - 경로 탐색 시 대중교통 지원 x
    - 국내 자료밖에 없음

> 🧑‍⚖️ **_일부 무료이면서 기본 지원이 풍부한 `T Map`을 사용하고, 경로 탐색은 추가 API를 사용_**

</br> 

## 경로 탐색 API 🚏
### CityMapper
- Zenly에서 사용하는 API
- 장점
    - 우리나라에서 도보, 대중교통, 자동차 길찾기 모두 지원
- 단점
    - 유료(Zenly는 협약을 맺음)

### ODsay LAB
- 대중교통 길찾기 API
- 장점
    - 제한 호출 수가 하루에 1000건으로, 개인, 학생, 스타트업은 무료
- 단점
    - 대중교통만 지원

> 🧑‍⚖️ _**무료 + 대중교통을 우선시하여 `ODsay LAB`를 사용**_

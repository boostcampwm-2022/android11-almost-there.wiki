# 개요
- 흔들었을 때 동작이 감지되도록 구현하기

# 본론
## 흔들기 이벤트
관련 공식 문서는 [센서](https://developer.android.com/guide/topics/sensors/sensors_overview?hl=ko)에서 찾아볼 수 있다.

Android 지원 기기에는 센서가 내장되어있으며 크게 3가지가 있다.
![image](https://user-images.githubusercontent.com/76458724/205448292-422b2372-2341-4fa7-8db7-40dc7ae3ddea.png)

우리는 흔들기를 위주로 해야하는데, 관련 센서 유형에는 `TYPE_ACCELEPOMETER`, `TYPE_GRAVITY` 총 두 가지가 있다.
![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/af64748c-ed23-47ce-bf83-c3ba496b0a18/Untitled.png)
- `TYPE_ACCELEPOMETER`
    - 유형 : 하드웨어
    - 모든 물리적 축에서 기기에 적용되는 가속력 + 중력
- `TYPE_GRAVITY`
    - 모든 물리적 축에서 기기에 적용되는 중력

둘은 측정 방법도 다르고 유형도 하드웨어 / 소프트웨어 또는 하드웨어라는 점에서 다름.
플랫폼별 센서 사용 가능 여부는 다음과 같다.
![image](https://user-images.githubusercontent.com/76458724/205448317-71c31b41-5e5a-44db-b755-8593f4a57824.png)
=> TYPE_GRAVITY에 비해 TYPE_ACCELEROMETER가 폭넓게 지원을 해주고 있는 것처럼 보인다.
측정 또한 가속력을 포함 하고 있기 때문에, `TYPE_ACCELEROMETER`를 사용하기로 함

## 센서 좌표계
![image](https://user-images.githubusercontent.com/76458724/205448344-59d0fc1b-646c-419c-b2d0-1fab080c98f7.png)

## 센서 구성 처리
- 런타임에 센서 감지
    - 특정 유형의 센서를 사용할 때, 이를 의존하지 않는 경우 센서 프레임워크를 사용해서 런타임에 센서를 감지하고, 적절하게 비활성화하거나 활성화할 수 있다.
        
        ```kotlin
        private lateinit var sensorManager: SensorManager
        ...
        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        
        if (sensorManager.getDefaultSensor(Sensor.TYPE_PRESSURE) != null) {
            // Success! There's a pressure sensor.
        } else {
            // Failure! No pressure sensor.
        }
        ```
        
- Google Play 필터를 활용해서 특정 센서 구성 티켓팅
    - 적합한 센서 구성이 없다고 한다면, 애플리케이션을 필터링 할 수 있다.
        
        ```xml
        <uses-feature android:name="android.hardware.sensor.accelerometer"
                      android:required="true" />
        ```

### [센서 속도 제한](https://developer.android.com/guide/topics/sensors/sensors_overview#sensors-rate-limiting)
- Android 12 이상에서는 데이터 새로고침 빈도를 제한한다.
    - 여기서 말하는 데이터는 `accelerometer`, `gyroscope`, `geomagnetic field sensor`

### 권장 사항
- [포그라운드에서만 센서 데이터 수집](https://developer.android.com/guide/topics/sensors/sensors_overview?hl=ko#%ED%8F%AC%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C%EC%97%90%EC%84%9C%EB%A7%8C-%EC%84%BC%EC%84%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%98%EC%A7%91)
- 센서 리스너 등록 취소
    - 센서 리스너 등록 되고 난 후에 Activity가 일시중지되는 경우, 센서 취소를 반드시 해야 한다.
    - 그렇지 않으면 계속해서 데이터를 수집하고 배터리 리소스를 사용한다.
```kotlin
private lateinit var sensorManager: SensorManager
...
override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(this)
}
```

### 구현
- [테스트](https://gist.github.com/tnwlsgk1002/57ecd54a8e7c0410ee84fc93f948683c)

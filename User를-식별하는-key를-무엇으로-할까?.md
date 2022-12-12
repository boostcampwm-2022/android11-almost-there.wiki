## 문제 상황

<img width="857" alt="image" src="https://user-images.githubusercontent.com/76619688/206967308-364744aa-9d2a-41c1-bc8a-e6fd44c228dd.png">
<img width="437" alt="image" src="https://user-images.githubusercontent.com/76619688/206967360-936808b5-21fd-4f55-829f-0bb26929525c.png">

- `FireStore`에 사용자의 현재 위치 정보, 프로필 정보를 저장하기 위해 각 사용자를 식별하는 key가 필요했다.
- 사용자의 개인정보를 보호할 수 있는 매우 제한적인 identifier가 필요했다.
- 기기 재부팅 시 유지되어야 한다.
- 앱 재설치 시 재설정되지 않아야 한다.

## 후보

[Google Account Linking](https://developers.google.com/identity/account-linking)

[Play Integrity API](https://developer.android.com/google/play/integrity)

[FID](https://firebase.google.com/docs/reference/android/com/google/firebase/installations/FirebaseInstallations)

[GUID](https://ko.wikipedia.org/wiki/%EC%A0%84%EC%97%AD_%EA%B3%A0%EC%9C%A0_%EC%8B%9D%EB%B3%84%EC%9E%90)

## Research

### Best practices for unique identifiers

사용자의 개인정보를 보호하기 위해 가장 제한적인 identifier를 사용해야 한다.

- 언제든지 사용자가 재설정 할 수 있는 식별자를 사용한다.
    - 재설정 불가능한 하드웨어 ID 같은 것을 사용하지 않아도 대부분의 use case를 만족할 수 있다.
- 하드웨어 식별자를 피해라.
    - IMEI(International Mobile Equipment Identity)
    - Android 10(API 29)에서 IMEI, 시리얼 넘버 같은 재설정 불가능한 식별자에 제한이 추가되었다.
    - 특별한 통신사 권한이 있거나, `READ_PRIVILEGED_PHONE_STATE` 권한이 있어야 한다.
- 사용자 프로파일링 또는 광고 use case에만 Advertising ID를 사용하자.
    - 광고 ID를 사용자 식별자에 연결해야 하는 경우, 사용자의 명시적인 동의가 있어야 한다.
- 결제 사기 방지 및 전화 사용 사례를 제외한 다른 모든 use case에 대해서는 가능한 FID(Firebase Installation ID) 또는 private 하게 저장된 GUID를 사용하자.
    - 대부분의 비광고 use case에 대해서는 FID 또는 GUID로 충분하다.
- 개인정보 보호 리스크를 최소화 하기 위해 `DRM API` 또는 `SafetyNet API`(deprecated → `Play Integrity API`로 대체)를 사용하자.

#### Advertising ID

- 사용자가 재설정할 수 있는 식별자
- 광고 사용 사례에 적합하다.

#### 주의사항

- 광고 ID를 재설정할 때는 항상 사용자의 의도를 존중해야 한다.
    - 사용자 동의 없이 다른 식별자 또는 지문을 사용하여 후속 광고 ID를 함께 연결하여 bridge 하지 말자.
    - Google Play Developer Content Policy

#### FIDs, GUIDs

- 비광고 사용 사례에 적합한 방식
- 프로비저닝 된 앱 인스턴스만 식별자에 접근할 수 있다.
- 앱이 설치되어 있는 한 지속되기 때문에 상대적으로 쉽게 재설정 할 수 있다.

**Global Unique ID**

```kotlin
var uniqueID = UUID.randomUUID().toString()
```

⇒ `aabec04e-8a06-48fb-8698-7fba24dc992d`

8-4-4-4-12

겹칠 확률? 100경 분의 1

앱 간 식별자 연결과 관련된 문제를 피하려면 외부(공유) 저장소 대신 내부 저장소에 저장하자.

![image](https://user-images.githubusercontent.com/76619688/206968114-44046a78-d158-4a36-bab0-d58f0a852630.png)

**단점**

- 128비트 크기
    - DB key로 사용할 경우 성능 저하가 있을 수 있다.
- 아무런 정보를 내재할 수 없다.

안드로이드는 기기의 ID, 시리얼 넘버, 시큐리티 ID 3가지 조합으로 UUID를 생성

### 식별자 특성

안드로이드 OS는 다양한 ID를 제공한다.

#### Scope

어떤 시스템이 식별자에 접근할 수 있는지

- Single app: 앱 내부에 ID가 있으며, 다른 앱에서 접근할 수 없다.
- Group of apps: 미리 정의된 관련 앱 그룹에서 ID에 접근할 수 있다.
- Device: 기기에 설치된 모든 앱에서 ID에 접근할 수 있다.

#### **Resettability and persistence**

식별자의 수명을 정의하고 재설정할 수 있는 방법

재설정 트리거에는 in-app 재설정, 시스템 설정을 통한 재설정, 시작 또는 설치시 재설정이 있다.

- Session-only: 사용자가 앱을 다시 시작할 때 마다 새로운 ID가 사용된다.
- Install-reset: 사용자가 앱을 제거하고 다시 설치할 때 마다 새로운 ID가 사용된다.
- FDR-reset: 사용자가 기기를 변경할 때 마다 새로운 ID가 사용된다.
- FDR-persistent: 사용자가 기기를 변경해도 유지된다.

#### **Uniqueness**

GUID는 다른 기기나 앱에서 충돌나지 않는다.

### [**Manage Firebase installations**](https://firebase.google.com/docs/projects/manage-installations)
    
FIS(Firebase Installation Service)는 Firebase 앱의 설치된 각 인스턴스에 대해 FID(Firebase Installation ID)를 제공한다. FID는 다음과 같은 Firebase 서비스에서 내부적으로 사용된다.

![image](https://user-images.githubusercontent.com/76619688/206968284-d64031d2-8ef2-409b-92bc-b6478606a3a0.png)

FIS API를 직접 호출하려면 SDK를 앱에 추가한다.

```kotlin
// app/build.gradle
implementation 'com.google.firebase:firebase-installations:17.1.0'
```

#### **Delete a Firebase installation**

FID를 삭제하면 해당 FID에 연결된 데이터가 180 이내에 모든 Firebase 서비스의 라이브 및 백업 시스템에서 제거된다.

```kotlin
FirebaseInstallations.getInstance().delete().addOnCompleteListener { task ->
    if (task.isComplete) {
        Log.d("Installations", "Installation deleted")
    }  else {
        Log.e("Installations", "Unable to delete Installation")
    }
}
```

```kotlin
// An FID sent from a client service SDK
String idToDelete = "eyJhbGciOiJFUzI1N_iIs5";

FirebaseInstanceId.getInstance().deleteInstanceIdAsync(idToDelete).get();
```

#### **Retrieve client identifiers**

```kotlin
FirebaseInstallations.getInstance().id.addOnCompleteListener { task ->
    if (task.isSuccessful) {
        Log.d("Installations", "Installation ID: " + task.result)
    } else {
        Log.e("Installations", "Unable to get Installation ID")
    }
}
```

#### **Retrieve installation auth tokens**

```kotlin
FirebaseInstallations.getInstance().getToken(/* forceRefresh */ true)
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            Log.d("Installations", "Installation auth token: " + task.result?.token)
        } else {
            Log.e("Installations", "Unable to get Installation auth token")
        }
    }
```

## 결론

### FID

`Firebase` product 중 우리가 사용하는 제품은 `FireStore`, `Firebase App Distrubution` 뿐이었다.

따라서 FID를 사용할 수 없으며, 외부 저장소에 사용자의 key값을 유지하는 것은 부적절하다고 판단, 앱 재설치시 재설정 된다는 단점이 존재해서 탈락

### GUID

사용자 기기별 `DataStore` 내부에 유지할 수 있으며, 중복될 확률이 거의 없다고 볼 수 있다.

참여중인 약속 데이터가 Local DB에 저장되어 있으므로 앱 재설치시 key가 유실되었을 때 문제점은 크게 없다고 판단
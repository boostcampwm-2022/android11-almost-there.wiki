> 5주차 데일리 스크럼입니다!

<details>
<summary>1일차 221128(월)</summary>
<div markdown="1">    

# 1일차 221128(월)
## 💤 수면 시간 체크
- 도명: 7시간
- 호현: 7시간
- 수진: 7시간
- 재우: 6시간

## 💬 나는 이번 주에 이것만큼은 꼭 지킬거야!
> 개발적인 요소보다는 마인드! ex. 이번 주에는 이슈 관리와 학습을 열심히 할거야
> 
> [지난 주 회고](https://github.com/boostcampwm-2022/android11-almost-there/wiki/2%EC%A3%BC%EC%B0%A8-%ED%8C%80%ED%9A%8C%EA%B3%A0-%EB%B0%8F-%EA%B0%9C%EC%9D%B8-%ED%9A%8C%EA%B3%A0)를 참고해도 좋습니다.
- 도명: 운동을 1주 3번 이상
- 호현: 스쿼시 안 빠지기
- 수진: TIL, 매일 배운 거 간단하게 한 줄이라도 정리하기
- 재우: 스프린트 기간에 밖에 나가기(집순이 탈출)

## 주말에 한 일
- 스프린트3에서 덜 한 작업 수행
  - 재우 : [약속 상세 화면에서 모든 플레이어 사진을 RecyclerView에 연결](https://github.com/boostcampwm-2022/android11-almost-there/issues/27)
  - 도명 : [약속 생성 및 참여에 사용자 식별 값 설정](https://github.com/boostcampwm-2022/android11-almost-there/issues/59)
  - 호현 : [재부팅시 AlarmManager 알람 재 등록 기능 구현](https://github.com/boostcampwm-2022/android11-almost-there/issues/72)
  - 수진 : [결과화면 일부 구현(PR은 안함)](https://github.com/boostcampwm-2022/android11-almost-there/issues/29)
- 못다한 기획
  - [자기장 정책 수립](https://github.com/boostcampwm-2022/android11-almost-there/discussions/69)
  - [결과 정책 수립](https://github.com/boostcampwm-2022/android11-almost-there/discussions/70)

## 오늘 할 일
- [4주차 스프린트 계획](https://github.com/boostcampwm-2022/android11-almost-there/wiki/4%EC%A3%BC%EC%B0%A8-%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-%EA%B3%84%ED%9A%8D) 작성
- [Backlog](https://github.com/orgs/boostcampwm-2022/projects/98) 작성
- 기능 구현
  - 수진 : 버그 수정 + 게임 결과 & 다이얼로그 ui 설계
  - 호현 & 재우 : 게임 진행 설계 + 5분 전 알림 시작 & 게임 시작 로직 구성 시작
  - 도명 : 약속 히스토리 설계 + 학습 키워드

## 특이사항
### 개인 일정
- 오후 7시에 재우 나갈 수 있음

### 공통 일정
- 오후 10시 ~ 12시 : ⚽ 월드컵 ⚽
- [현업 개발자 이력서 리뷰](https://www.notion.so/boostcamp-wm/8b63468293f64be2919a59c2ebed9ec4) 마감일 D-1
- 월드컵 끝나고 멘토 질문 거리 1차 확인

</div>
</details>

<details>
<summary>2일차 221129(화)</summary>
<div markdown="1">    

# 2일차 221129(화)
## 💤 수면 시간 체크
- 도명: 6시간
- 호현: 6시간
- 수진: 5시간 반
- 재우: 5시간 반

## 💬 오늘의 기분은 어떠신가요?
> 일찍 일어나서 운동했더니 상쾌해요 / 잠을 못자서 피곤해요 / 구현 많이 못해서 불안해요 등등..
- 도명: 피곤해요
- 호현: 어제 축구 져서 너무 아쉽습니다
- 수진: 너무 피곤하네요.. 잠시 끝나고 잠깐 자러가야겟어요..
- 재우: 졸려요

## 어제 한 일
- 수진: [날짜 버그 수정](https://github.com/boostcampwm-2022/android11-almost-there/issues/76), [결과 화면 동작 구현](https://github.com/boostcampwm-2022/android11-almost-there/issues/81) - ui 설계
- 도명: [약속 히스토리 화면](https://github.com/boostcampwm-2022/android11-almost-there/issues/78) - 설계, 전체 ui 구현, 카드 ui 구현
  - 이슈 : 로컬 DB에서 List를 가져와서 `onEach` 사용
  - WorkManager
  - 특정 1분마다 뭔가를 할 수 있는 게 필요.
- 재우: [게임 진행 화면](https://github.com/boostcampwm-2022/android11-almost-there/issues/68) - 참여자 실시간 위치를 마커를 사용해 지도에 띄우기 작업
- 호현: 주말에 하던 [재부팅시 AlarmManager 알람 재 등록 구현](https://github.com/boostcampwm-2022/android11-almost-there/issues/72) 완료 / [forground Service API 12이상 대응](https://github.com/boostcampwm-2022/android11-almost-there/issues/77) 중

## 오늘 할 일
- 수진: 효과를 제외한 결과 ui 구현 / Repository에 dummy 데이터로 해보기
- 도명: 약속 정보 표시, flow, WorkManager 이슈 관련 공부
- 재우: 화면 보완, 위치 받아와서 서버 업데이트
- 호현: 오늘 이슈 해결 / 현재 위치 수집, 최단 거리 소요 시간 가져오고 firestore에 업데이트

## 특이사항
### 개인
- PM 12:00 ~ 15:00(이동 포함) 수진 학교 수업
- PM 02:00 ~ 04:00 호현 학교 수업
- PM 07:50 ~ 09:20 호현 스쿼시

### 공통
- PM 09:30 ~ [멘토링](https://github.com/boostcampwm-2022/android11-almost-there/wiki/221129-%EB%A9%98%ED%86%A0%EB%A7%81)

</div>
</details>

<details>
<summary>3일차 221130(수)</summary>
<div markdown="1">    

# 3일차 221130(수)
## 💤 수면 시간 체크
- 도명: 4시간
- 호현: 6시간
- 수진: 6시간 반
- 재우: 5시간 반

## 💬 1일차에 정한 목표를 잘 지키고 계신가요?
> 옵션 : 매우 잘하고 있음 / 잘하고 있음 / 보통 / 부족함 / 많이 부족함
- 도명: 보통
- 호현: 매우 잘하고 있음
- 수진: 보통
- 재우: 잘하고 있음

## 어제 한 일
- 수진: 결과 화면 ui 구현
- 도명: 코루틴, Flow 공부, 퀵 줌 고민
- 호현: BroadcastReceiver에서 하던 작업 -> Service 통해서 수행하는 것으로 변경(해결X)
- 재우: Service에서 자기장 위치 업데이트, 마커 띄우기

## 오늘 할 일
- 수진: 결과 화면 로직 마무리, 흔들어서 위치 확인
- 도명: 약속 정보 가져오기 및 테스트(과거/현재 구분), firebase distribution
- 호현: 이슈 해결
- 재우: dummy 데이터에 게임 로직 부여하기 - Location 업데이트, 자기장 업데이트, HP 업데이트

## 특이사항
### 개인
- PM 03:00 ~ 07:00 수진 학교 수업
- PM 04:00 ~ 06:00 호현 학교 수업

### 공통
- 15도 급냉❄️⛄ 감기 조심하세요

</div>
</details>

<details>
<summary>4일차 221201(목)</summary>
<div markdown="1">    

# 4일차 221201(목)
## 💤 수면 시간 체크
- 도명: 6시간
- 호현: 6시간
- 수진: 3시간
- 재우: 4시간

## 💬 주말에 다들 일정이 있으신가요? 🫠
- 호현: 특별한 건 없는데 과제가 있음 
- 수진: 저도 있긴 한데 아직 멀었음 / 증사
- 재우: 사촌 누나 결혼식 💐 - 일요일 저녁만 가능
- 도명: 일요일 아침 스터디 제외하고는 Free

## 어제 한 일
- 수진: Shake Test 완료, 게임 결과 로직 하는 중
- 도명: 오픈소스 개발할 때 뭐부터 해야하는지 공부, RecyclerView ui, firestore 앱 배포 살펴봄
- 재우: 게임 진행 로직 구현 중
  - 실시간으로 원이 줄어들고, 캐릭터 선택 시 HP 보여주도록 구현
  - firebase의 User 정보 데이터 클래스 구조 수정
- 호현: BroadcastReceiver에서 하던 작업 Service 통해서 수행하는 것으로 변경, 게임 준비 알람 터치 관련 기능 구현 중

## 오늘 할 일
- 수진: 게임 결과 로직 마무리, 목적지 마커 클릭 시 Shake 알림, 데모 발표 준비
- 도명: 게임 tick마다 실시간으로 업로드 되는 걸 해볼 생각 or 앱 배포
- 재우: HP대로 순위 보여주는 작업, HP 깎임
- 호현: 게임 준비 알람 터치 관련 기능 구현 마무리, 재우와 합의해서 결정

## 특이사항
### 개인
- PM 07:50 ~ 09:20 호현 스쿼시
- PM 11:00 ~ 02:00 도명 삼촌 방문

### 공통
- 오후 3시 스퀘어랩 컴퍼니데이
- 오후 5시 이력서 특강
- 오후 7시 토스 컴퍼니데이
- [데모 준비](https://www.canva.com/design/DAFS6gQXb1A/o9HxI1Kh_aLMAJiES9SGqA/edit?utm_content=DAFS6gQXb1A&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
  - 저녁 12시 ~ 2시 데모 영상 마무리
    저녁 9시부터 약간 간을 보겠습니다.
  - ~ 12시 전까지 이슈 겪었던 거 사진 + 설명 2줄? 정도 추가해주세요

## 건의 사항
- 재우: 팀원 분들 잠 좀 자세요

</div>
</details>
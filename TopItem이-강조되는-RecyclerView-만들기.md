
# 개요
- RecyclerView를 새롭게 꾸며보고 싶다...
- 오픈소스 라이브러리 중 하나인 [FocusResize](https://github.com/bravoborja/FocusResize)가 너무 멋있어 보인다.
=> [멘토링](https://github.com/boostcampwm-2022/android11-almost-there/wiki/221129-%EB%A9%98%ED%86%A0%EB%A7%81#-focusresize) 을 계기로 간단하게라도 한 번 만들어보자!

# 본론
## 기본 설계 : 최상단에 있는지 파악해서 뷰를 띄워주도록 하고 싶다.
1. 언제 파악하는가?
스크롤 됐을 때 → `OnScrollChangeListener` 사용
2. 최상단에 있는지 어떻게 파악하고, 뷰의 상태를 변경할까?
	1)  [LinearLayoutManager](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.LayoutManager)를 사용해서 뷰의 위치를 파악한다.

		> A `LayoutManager` is responsible for measuring and positioning item views within a `RecyclerView` as well as determining the policy for when to recycle item views that are no longer visible to the user.
		-   `findFirstVisibleItemPosition()` : 표시되는 첫 번째 뷰의 어댑터 위치를 반환
		-   `findFirstCompletelyVisibleItemPosition()` : 완전히 보이는 첫 번째 뷰의 어댑터 위치를 반환
		-   `findLastVisibleItemPosition()` : 표시되는 마지막 뷰의 어댑터 위치를 반환
		-   `findLastCompletelyVisibleItemPosition()` : 마지막으로 완전히 보이는 뷰의 어댑터 위치를 반환
	2) 어댑터 위치(Adapter Position)를 찾았으면 이를 기반으로 View를 찾는다.
		```kotlin
		val view = getChildAt(position)		
		```
	3) View로 ViewHolder를 찾는다.
		```kotlin
		val viewHolder = getChildViewHolder(view)
		```
    4)  ViewHolder에서 View의 상태를 바꿔주는 함수를 호출한다.
		ViewHolder가 하이라이트 할 수 있는 interface를 상속받도록 하고 이를 오버라이딩 한다.
		![image](https://user-images.githubusercontent.com/76458724/205846944-79103b60-8ac4-4dec-b4ab-12d335eb0944.png)
3.  꼭 모든 아이템을 다 가져와야할까?
    화면에 띄워주는 뷰만 보여주자 → `findViewByPosition`, `childCount`사용

## 문제 발생 1 : Position 문제
- OnScrollChangeListener에서 index -> View -> ViewHolder를 호출하는 방식으로 다음처럼 구현했다.

	![image](https://user-images.githubusercontent.com/76458724/205847531-c11d1c5e-cfd8-4a2e-b0f3-6efd06398dcd.png)
- 보여지는 것만 하면 되니까 (0..childCount) 로 하면 되겠지?라고 생각했는데 결과는 이상했다.

	![이상한 동작](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/dc41f5ee-bc91-42e4-bf01-21c8de0176c1/%ED%85%8C%EC%8A%A4%ED%8A%B82.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221206T070247Z&X-Amz-Expires=86400&X-Amz-Signature=8b063b70778c26328aca22ddf8ca60a9d213fc29f4526379824044e637e1c60b&X-Amz-SignedHeaders=host&x-id=GetObject)
- 이상하게 0~4정도의 위치에 있는 것만 하이라이팅 되고 있었다.
- 왜 9번째 아이템만 하이라이팅 됐을까?
=> 지금 각 함수의 인덱스가 정확하게 뭘 반환하는지 이해하지 못하고 있다.
- 공식 문서에는 Adapter Position도 있고, Position도 있다.
	- Adapter Position에는 Adapter의 리스트에서 해당 인덱스를 가져온다. == 보여지지 않는 뷰들 포함해서 가져온다.
		- findViewByPosition()
		- findFirstVisibleItemPosition()
	- 다음과 같은 코드는 보여지는 뷰들 중에서 position을 가져온다.
		- `getChildCount`
		- 이 함수는 ViewGroup에 정의되어있다.
		- 실제로 RecyclerView에서는 item을 다 추가하는 것이 아니라 보여지는 item만 추가하고, 재활용하게 된다.
		- 때문에 ChildCount를 하면 보여지는 뷰들의 Count만 가져오게 된다.

- 그럼 보여지는 뷰의 속성만 바꾸게 하려면 어떻게 할까?

=> 마지막으로 보이는 View의 index를 가지고 오자.(`findLastCompletelyVisibleItemPosition`)

=> 그리고 `findFirstCompletelyVisibleItemPosition` 부터 for문으로 돌려보자.
![image](https://user-images.githubusercontent.com/76458724/205852587-ebc7e0e2-327e-4d63-87ea-640ae557df90.png)
- 설명에 빠진 부분이 있는데 하이라이트된 인덱스 위에 가려지는 인덱스에도 하이라이트를 없애는 처리를 위해서 start 변수를 두었다.
- 그리고 우리 프로그램에 바로 입혀봤다.
- 동작 화면

	![file](https://user-images.githubusercontent.com/76458724/205872076-93c0170f-c5f9-407c-8f08-cdf6d33b8c64.gif)

##  문제 발생 2 : 밑의 값은 영원히 하이라이트 되지 않는다.
- FocusResize 처럼 밑에 간격을 어떻게 줄 수 있을까?
1. clipToPadding=false로 두고 paddingBottom을 적용하자.
	이렇게 됐을 경우 padding이 적용되기는 한다.
	그러나 우리 로직 상 그것은 불가능하다.
	=> clipToPadding을 적용한다고 하더라도 그렇게 보이도록 한 것일 뿐, 실제로는 다음과 같은 상태다.
	(화면 추가)
	
	findFirstCompletelyVisibleItemPosition()를 사용해서 첫 번째 뷰인지 확인하는데, 다음과 같은 상황에서는 무조건 -1이다. 때문에 아무것도 하이라이팅 되지 않는다.
	(그림 추가)
2. 마지막 아이템에 margin 값을 부여하자.
	- 가장 먼저 떠오르는 방법 : RecyclerView의 adapter에서 position 별로 margin을 준다.
	=> 실제로 시도해봤을 때 margin이 원하지 않는 곳에서도 들어가 있다.
	=> RecyclerView의 동작 원리 때문. 뷰가 재활용되고 있어서 RecyclerViewAdapter에서 position을 하려고 하면 된다.
	- `itemDecoration`을 사용한다.
		> An ItemDecoration allows the application to add a special drawing and **layout offset to specific item views** from the adapter's data set. This can be useful for drawing dividers between items, highlights, visual grouping boundaries and more. All ItemDecorations are drawn in the order they were added, before the item views (in onDraw() and after the items (in onDrawOver
		- 실제로 itemDecoration은 divider를 줄 때 사용했었는데, offset을 줄 때도 사용할 수 있다고 한다.
		- offset을 주기 위한 함수 `getItemOffsets`을 사용해서 다음처럼 구현했다.
		![image](https://user-images.githubusercontent.com/76458724/205901647-5a8f2c06-a033-4aec-b872-7c710129c172.png)

	- 동작 화면은 다음과 같다.(경계선 구분이 안 가서 색을 좀 입혔다)

          ![ezgif com-gif-maker](https://user-images.githubusercontent.com/76458724/205902269-31cd5558-723e-4ea7-b29a-f9a6f995f22a.gif)
- margin은 적용됐는데 마지막은 여전히 하이라이트되지 않았다. 왜일까?
- 두 가지 원인이 있었다.
	- 첫 번째는 forEach에서 start가 0이 아니면 -1을 해준 것.
		- 때문에 마지막 아이템은 영원히 선택될 일이 없다.
	- 두 번째는 다음과 같은 문제 상황에서 발생한다.
		![image](https://user-images.githubusercontent.com/76458724/205905654-62b1f3f3-d3bb-4f2e-820d-2417c41a34f1.png)

			- 다음과 같은 경우에는 findFirstCompletelyVisibleItemPosition()과 findLastCompletelyVisibleItemPosition()이 모두 -1이다. 완전히 보이는 아이템이 아무것도 없다.
	 =>
	 - 마지막 아이템은 조금이라도 보이는 Item도 되도록 바꾼다.
	- for문에서 start가 되는 지점의 경우의 수를 추가한다.

- 구현
	![image](https://user-images.githubusercontent.com/76458724/205908826-9321d80e-2bf3-4e7d-9624-e07587d19aa5.png)
- 동작 화면
	![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/76458724/205909178-6e0d63d7-b527-4159-bf44-91317a459457.gif)
	
## 보완하기 : abstract 클래스로 만들기
- 해당 View를 상속만 받으면 사용할 수 있도록 해보고 싶다!
- 최대한 간단하게 추가할 수 있는 방안을 고려해서 다음처럼 수정
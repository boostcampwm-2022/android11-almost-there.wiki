# 서론
- 결과화면에서 TopItem이 자연스럽게 강조되는 RecyclerView를 만들기까지 과정
- 아이디어와 이슈, 그리고 미처 해결하지 못한 과제를 나열하였다.

![결과화면_finish](https://user-images.githubusercontent.com/76458724/208032791-3f951aa1-8230-4613-bc35-b9a0304a454f.gif)

# 본론
## 속성을 변경할 View를 찾기
> ✅ 1. **언제** 파악할까?
> - 아이템의 순서가 변경될 때는 언제일까?
>     - 스크롤이 됐을 때
>     - ⇒ `onScrollChangeListener` 사용

> ✅ 2. **어떤 뷰가 최상단**에 있는지 알아낼까?
> - [`LinearLayoutManager`](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.LayoutManager)를 사용해서 뷰의 위치를 파악하자.
> - `Adapter Position`을 찾았으면 이를 기반으로 View를 찾는다.
- LinearLayoutManager로 최상단에 위치한 View의 Adapter Position을 찾는다.
- findFirstCompletelyVisibleItemPosition() 사용
  - `findFirstVisibleItemPosition()` : 표시되는 첫 번째 뷰의 어댑터 위치를 반환
  - ⭐`findFirstCompletelyVisibleItemPosition()` : 완전히 보이는 첫 번째 뷰의 어댑터 위치를 반환
    - 만약 온전히 보이는 첫 번째 뷰가 없는 경우 -1
  - ⭐`findLastVisibleItemPosition()` : 표시되는 마지막 뷰의 어댑터 위치를 반환
  - `findLastCompletelyVisibleItemPosition()` : 마지막으로 완전히 보이는 뷰의 어댑터 위치를 반환
    - 만약 온전히 보이는 마지막 뷰가 없는 경우 -1
- View의 Adapter Position을 찾았으면 이를 기반으로 View를 찾는다.
  - `findViewByPosition()` 사용
    - Adapter Position에 따른 View를 찾는다.
    - 만약 View가 잘리면 Null이다.
- RecyclerView에서 현재 보이는 모든 View에 접근하자. → for문 사용
  - ~~0 ~ childCount~~
    - 모든 보이는 뷰에 접근할 수 있지만 index로 사용해서 다음처럼 사용하기가 어렵다.
    ```kotlin
    setOnScrollChangeListener {
	val firstVisibleItemPosition = linearLayoutManager.findFirstVisibleItemPosition()
	(0..childCount).forEach { index ->
		val view = linearLayoutManager.findViewByPosition(index)
		view?.let { view ->
			if (firstVisibleItemPosition == index) {
				// 하이라이트 적용
			} else {
				// 하이라이트 미적용
			}
		}
	}
    }
    ```
   - ![GIF](https://camo.githubusercontent.com/08b62e570d0d1cda20c037aa395a28bfcee36dfa4d7d2827ae560bb5e12c72ee/68747470733a2f2f73332e75732d776573742d322e616d617a6f6e6177732e636f6d2f7365637572652e6e6f74696f6e2d7374617469632e636f6d2f64633431663565652d626339312d343265342d626630312d3231633864653031373663312f254544253835253843254543253841254134254544253841254238322e6769663f582d416d7a2d416c676f726974686d3d415753342d484d41432d53484132353626582d416d7a2d436f6e74656e742d5368613235363d554e5349474e45442d5041594c4f414426582d416d7a2d43726564656e7469616c3d414b49415437334c324734354549505433583435253246323032323132303625324675732d776573742d322532467333253246617773345f7265717565737426582d416d7a2d446174653d3230323231323036543037303234375a26582d416d7a2d457870697265733d383634303026582d416d7a2d5369676e61747572653d3862303633623730373738633236333238616361323264646638636136306139643231336663323966343532363337393832343034346536333765316336306226582d416d7a2d5369676e6564486561646572733d686f737426782d69643d4765744f626a656374)
  - findFirstCompletelyVisibleItemPosition()으로 구해지는 position은 `Adapter Position`으로 RecyclerView 전체 리스트에서 해당 View의 position이다.
  - 반면 (0..childCount) for문의 인덱스는 보여지는 뷰의 인덱스다.
  - 물론, View로 if문을 확인한다면 해당 for문을 사용할 수 있다.
    - 하지만 index로 비교하기 위해 사용하지 않기로 했다.
- findFirstVisibleItemPosition() ~ findLastVisibleItemPosition()
  - RecyclerView에서 첫 번째로 보이는 View의 position으로부터 마지막으로 보이는 View의 position을 순환한다.
- 다음과 같은 코드로 작성된다.
  ``` kotlin
  setOnScrollChangeListener { v, scrollX, scrollY, oldScollX, oldScrollY ->

	if (firstVisiableItem != linearLayoutManager.findFirstVisibleItemPosition())

		firstVisibleItem = linearLayoutManager.findFirstCompletelyVisibleItemPosition()

		val lastVisibleItemIndex = linearLayoutManager.findLastCompletelyVisibleItemPosition()

		// 만약 맨 위라면 start는 0, 그렇지 않은 경우 -1로 설정
		val start = if (firstVisibleItemIndex - 1 = -1) 0 else firstVisibleItemIndex - 1

		(start..lastVisibleItemIndex).forEach { index ->
			val view = linearLayoutManager.findViewByPosition(index)
			if (firstVisibleItemIndex == index) { // 강조해야 하는 뷰라면
				//...	
			} else { // 강조하지 않아야 하는 뷰라면
				//...
			}
		}
	}
  }
  ```

## View의 속성 변경하기
> ✅ **3. 어떻게 View의 속성을 변경**할까?
> - 찾은 View를 바탕으로 ViewHolder를 찾는다.
> - ViewHolder에서 View의 상태를 바꿔주는 함수를 호출하자.
> - ⇒ `HighlightAble` 인터페이스 정의
- ViewHolder에서 View의 상태를 바꿔주는 함수 정의
```kotlin
// Adapter
class TopItemResizeAdapter {
	interface HighlightAble {
		fun setHighlight(value: Boolean)
	}

	class ItemViewHolder(private val binding: ItemSimpleItemBinding)
		: RecyclerView.ViewHolder(binding.root), HighlightAble {

		// 하이라이터 됐을 때 호출
		override fun setHighlight(value: Boolean) {
			if (value) {
				// 하이라이트 적용
			} else {
				// 하이라이트 미적용
			}
		}
	}
	
  // ...
}

```
- ScrollListener에서 ViewHolder를 찾아서 View의 상태를 바꾸는 함수 호출
```kotlin
if (getChildViewHolder(view) is TopItemResizeAdapter.HighlightAble).setHighlight(
	true
)
```

## 문제 발생 : 마지막 Item은 영원히 강조되지 않는다.
> ✅ 마지막 Item은 최상단에 올 일이 없다.
> 
> => RecyclerView에 `paddingBottom` ****혹은 마지막 Item에 `MarginBottom`을 설정하자.

![마지막 Item이 강조되지 않음](notion://www.notion.so/image/https%3A%2F%2Fuser-images.githubusercontent.com%2F76458724%2F205872076-93c0170f-c5f9-407c-8f08-cdf6d33b8c64.gif?id=6633f7f2-1a89-46b2-a03f-ff1df7a8a644&table=block&spaceId=65aeeff6-af9c-46de-b8cd-176592427e27&userId=9f52fc09-e5cb-4d99-b150-be56178a0018&cache=v2)
- ~~RecyclerView에 paddingBottom을 두고, clipToPadding=false를 쓰는 방법~~
  - 실제로 적용해보면, 하이라이트가 내 뜻대로 적용되지 않는다.
  - ScrollListener에서 `findFirstCompletelyVisibleItemPosition` 을 사용하기 때문이다.
  - 실제로 paddingBottom을 적용하고, clipToPadding=false를 하면 보일 때에는 RecyclerView 전체가 보이지만, LayoutManager는 clipToPadding을 true로 한 것처럼 알려준다.
    - clipToPadding = true일 때

     ![clipToPadding=true](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d038448f-c848-44bd-aeef-c2d2995cca3d/Untitled.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T064113Z&X-Amz-Expires=86400&X-Amz-Signature=cc4face26b74f6661bc4bf0c2608b38110bd16acce0d2dc1cc4f247d3e433485&X-Amz-SignedHeaders=host&x-id=GetObject)
    - clipToPadding = false일 때

     ![clipToPadding=false](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3001262c-78d0-46f2-8195-27e865fc6192/Untitled.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T064113Z&X-Amz-Expires=86400&X-Amz-Signature=fa6f17719add05f6b9fdcd2b78d65f8946ca301e80e54cacbb1ff12825d8a124&X-Amz-SignedHeaders=host&x-id=GetObject)
 - 문제는 스크롤 중에 발생한다.
 - 스크롤 중인 아래 화면은 완전히 보이는 ItemView가 아무것도 없다.
   - `findFirstCompletelyVisibleItemPosition` 은 완전히 보이는 뷰가 없으면 무조건 -1이다.
 - `findFirstCompletelyVisibleItemPosition`으로 현재 하이라이트할 Position을 계산해서 사용할 수 없었다.

   ![image](https://user-images.githubusercontent.com/76458724/208039330-b4a9616c-edee-4c42-b2da-82343e7b2fe9.png)

- ~~Adapter의 onBindViewHolder에서 마지막 position이면 marginBottom을 두는 방법~~
  - Adapter의 **onBindViewHolder의 호출 시기** 때문에 onBindViewHolder에서 position에 접근해 view의 속성을 변경할 수 없다.
  - 실제로 RecyclerView에서 맨 마지막 position이면 회색을, 그렇지 않은 경우 파란색을 backgroundColor로 설정했다.
  - 그리고 원래 31개던 Item인데, 버튼 하나를 클릭하면 8개의 아이템으로 변경하도록 했다.
  ```kotlin
  if (position == itemCount - 1) {
      holder.itemView.setBackgroundColor(Color.GRAY)
  } else {
      holder.itemView.setBackgroundColor(Color.YELLOW)
  }
  ```
  ![버튼 누르면 아이템 사라지기](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8deb7e8a-3b68-434e-9cdc-719173dc97a9/%EC%9D%B4%EC%83%81%ED%95%9C_%EC%95%84%EC%9D%B4%ED%85%9C.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T064850Z&X-Amz-Expires=86400&X-Amz-Signature=86ed946cbf48c43b572ddb2821f608098859b3348a641c3fd3a062fcb264e4fc&X-Amz-SignedHeaders=host&x-id=GetObject)
    - 마지막 position인 Item30만 GRAY 컬러를 칠해졌다.
    - 그리고 나서 Item 리스트 일부를 삭제했다.
    - Item8이 회색이 바로 되어야 하는데, 그대로 있다.
    - 스크롤을 다시 해보니 Item8이 회색이 되어있다.
    ⇒ 즉, position에 따라 속성이 변경했으면 하는 타이밍과 onBindViewHolder의 타이밍이 일치하지 않는다.
  - onBindViewHolder 선언부 주석에 onBindViewHolder의 주의사항이 적혀있다.
  > Called by RecyclerView to display the data at the specified position. This method should update the contents of the RecyclerView.ViewHolder.itemView to reflect the item at the given position.
Note that unlike android.widget.ListView, RecyclerView will not call this method again if the position of the item changes in the data set unless the item itself is invalidated or the new position cannot be determined. For this reason, you should only use the position parameter while acquiring the related data item inside this method and should not keep a copy of it. If you need the position of an item later on (e.g. in a click listener), use RecyclerView.ViewHolder.getAdapterPosition() which will have the updated adapter position.
    - 필요한 부분만 번역하면 다음과 같다.
      - RecyclerView는 항목 자체가 비활성화되거나 새 위치를 확인할 수 없는 경우를 제외하고 데이터 집합에서 항목의 위치가 변경되면 이 메서드를 다시 호출하지 않습니다.
  - 비슷한 이유로, 클릭 이벤트를 처리할 때 onBindViewHolder에서 position에 따라 처리하지 말라는 의견을 정리한 [블로그](https://proandroiddev.com/difference-between-position-getadapterposition-and-getlayoutposition-in-recyclerview-80279a2711d1)에서 다음처럼 설명하고 있다.
  
    ![image](https://user-images.githubusercontent.com/76458724/208040084-04788a41-0b52-41e1-8422-1bb4a35ee3dc.png)
  - 때문에 marginBottom을 **onBindViewHolder**에서 사용할 수 없다. **추가/삭제/변경** 시에 **onBindViewHolder가 호출되지 못하기 때문이다.**

- ⭐ ItemDecoration의 getItemOffsets를 사용한다.
  - 공식 문서에서 `ItemDecoration`을 보면 다음처럼 나와있다.
  > An ItemDecoration allows the application to add a special drawing and layout offset to specific item views from the adapter's data set. This can be useful for drawing dividers between items, highlights, visual grouping boundaries and more. All ItemDecorations are drawn in the order they were added, before the item views (in onDraw() and after the items (in onDrawOver)
  - `onDraw` : Item View가 그려지기 전에 호출되어 View 아래에 그려진다.
  - `onDrawOver` : Item View가 그려지고 난 후에 호출되어 View 위에 그려진다.
  - ⭐ getItemOffsets : outRect의 top, bottom, left, right 필드를 설정하여 itemView 밑에 margin과 padding처럼 여백을 줄 수 있다.
    - getChildAdapterPosition으로 View의 Adapter 위치를 얻을 수 있다.

```kotlin
class TopItemResizeDecoration: ItemDecoration() {

	// 여백 추가
	// 주어진 항목에 대한 오프셋을 검색한다.
	override fun getItemOffsets(
		outRect: Rect,
		view: View,
		parent: RecyclerView,
		state: RecyclerView.State
	) {
		super.getItemOffsets(outRect, view, parent, state)
		if (parent.getChildAdapterPosition(view) + 1 == parent.adapter?.itemCount) {
			when (val layoutManager = parent.layoutManager) {
				is LinearLayoutManager -> {
					if (layoutManager.orientation == RecyclerView.VERICAL) {
						outRect.bottom = // 아래 여백 설정하기
					} else {
						outRect.right = // 오른쪽 여백 설정하기
					}
				}
				else -> throw Exception("TopItemResizeDecoration은 LinearLayoutManager 일 때만 지원합니다.")
			}
		}
	}
}
```

### 첫 번째 시도 : 여백은 생겼다. 그런데 하이라이트가...?
- 단순하게 전체 RecyclerView.height - view.height를 해보았다.
```kotlin
if (layoutManager.orientation == RecyclerView.VERICAL) {
	outRect.bottom = parent.height - view.height
} else {
	outRect.right = parent.width - view.width
}
```
- 결과를 보니 마지막 아이템의 여백이 생겼으나, 하이라이트가 되지 않고 있다.
  ![마지막이 하이라이트가.](notion://www.notion.so/image/https%3A%2F%2Fuser-images.githubusercontent.com%2F76458724%2F205902269-31cd5558-723e-4ea7-b29a-f9a6f995f22a.gif?id=c967a585-01d7-471b-a112-0b42a9441428&table=block&spaceId=65aeeff6-af9c-46de-b8cd-176592427e27&userId=9f52fc09-e5cb-4d99-b150-be56178a0018&cache=v2)
  - 첫 번째 이유 : forEach에서 start가 0이 아니면 -1을 해준 것.
    - 때문에 마지막 아이템은 영원히 선택될 일이 없다.
  - 두 번째 이유 : 로직에서 다음과 같은 예외 상황
    ![image](https://user-images.githubusercontent.com/76458724/208040919-0e1b1468-3fcf-4428-a97a-50cb5ab268e1.png)
    - 이 같은 경우 완전히 보이는 아이템이 없다.
      - findFirstCompletelyVisibleItemPosition()과 findLastCompletelyVisibleItemPosition()이 모두 -1
    - 마지막 아이템은 findLastVisibleItemPosition()으로 바꾼다.
    - for문에서 start가 되는 지점의 경우의 수를 추가한다.

### 두 번째 시도 : 마지막 Item에 하이라이트 적용은 된다. 그런데 왜 잘리지?
- 위에서 겪은 이슈를 반영해서 다음처럼 수정했다.
```kotlin
setOnScrollChangeListener { v, scrollX, scrollY, oldScollX, oldScrollY ->
	if (firstVisiableItem != linearLayoutManager.findFirstVisibleItemPosition())
		firstVisibleItem = linearLayoutManager.findFirstCompletelyVisibleItemPosition()

		// 가장 마지막으로 보이는 View의 인덱스는 다 보이지 않아도 된다.
		val lastVisibleItemIndex = linearLayoutManager.findLastVisibleItemPosition()

		// 첫 번째지만 약간 가려진 뷰를 위해 start 지점 설정
		val start = when {
			firstVisibleItemIndex - 1 == -1 -> 0 // 맨 위인 경우
			firstVisibleItemIndex == lastVisibleItemIndex -> firstVisibleItemIndex
			else -> firstVisibleItemIndex - 1
		}

		// 하이라이트가 되는 인덱스를 설정
		val highlightIndex = when (firstVisibleItemIndex) {
			- 1 -> lastVisibleItemIndex // 첫 번째 뷰가 완전히 보이지 않는 경우 
																	// -> 마지막 뷰가 겹쳐서 보이는 것으로 보고 last로 설정
			else -> firstVisibleItemIndex
		}
		
		(start..lastVisibleItemIndex).forEach { index ->
				//...
		}
}
```

![잘리는 문제](notion://www.notion.so/image/https%3A%2F%2Fuser-images.githubusercontent.com%2F76458724%2F205909178-6e0d63d7-b527-4159-bf44-91317a459457.gif?id=e372240c-593c-4f22-98e6-cd34965dfd35&table=block&spaceId=65aeeff6-af9c-46de-b8cd-176592427e27&userId=9f52fc09-e5cb-4d99-b150-be56178a0018&cache=v2)

- 왜 잘릴까?
  - ItemDecoration에서 스크롤을 할 때 `getItemOffsets`이 정확히 언제 호출되는지 테스트
    - **해당 View가 처음 보이기 시작할 때** 시작한다.
  - View가 마지막에 있을 때에는 아직 하이라이트가 적용되지 못한 상태다.
    - 결국 하이라이트가 적용되기 전 View의 height를 들고 오게 된다. 때문에 잘린다!!

### 결과
- 현재 보여주고 있는 View가 하나인 경우를 제외, 다음처럼 TopItemResizeDecoration을 수정했다.
```kotlin
// 마지막 item이며, 현재 childCount가 1이 아닐 때
if (parent.getChildAdapterPosition(view) + 1 == parent.adapter?.itemCount && parent.childCount != 1) {
            when (val layoutManager = parent.layoutManager) {
                is LinearLayoutManager -> {
                    if (layoutManager.orientation == RecyclerView.VERTICAL) {
												// chlidView 중 가장 max height == 하이라이트 된 후 height
                        val highlightViewHeight = parent.children.maxOf { it.height }
												// 부모 view의 height - max height 
                        outRect.bottom = parent.height - highlightViewHeight - parent.paddingTop - parent.paddingBottom
                    } else {
												// childView 중 가장 max width를 가진 값 == 하이라이트 된 후 width
                        val highlightViewWidth = parent.children.maxOf { it.width }
                        outRect.right = parent.width - highlightViewWidth - parent.paddingStart - parent.paddingEnd
                    }
                }
                else -> throw IllegalArgumentException("TopItemResizeDecoration 은 LinearLayoutManager 일 때만 지원합니다.")
            }
        }
```

![결과 화면](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c747f1b-42d7-40fc-bb05-e0c2ebdd12fb/%EA%B2%B0%EA%B3%BC%ED%99%94%EB%A9%B4_finishi.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T070229Z&X-Amz-Expires=86400&X-Amz-Signature=ab8a5916fea4d553b72f550ac75e5de037f9a6f7553d1e3823375a4ff614932c&X-Amz-SignedHeaders=host&x-id=GetObject)

## 개선 : 쉽게 사용할 수 있게 하기
- 오픈소스 라이브러리처럼 단순하게 추가만 해서 사용하게끔 하고 싶다.
- abstact와 RecyclerView.ScrollListener를 사용해서 간단히 사용할 수 있게 바꿔보자.
```kotlin
abstract class TopItemResizeAdapter<T : Any, VDB : ViewDataBinding, VH : TopItemResizeAdapter.ItemViewHolder<T, VDB>>(
    diffCallback: DiffUtil.ItemCallback<T>
) :
    ListAdapter<T, VH>(diffCallback) {

    interface HighlightAble {
        fun setHighlight(value: Boolean)
    }

    abstract class ItemViewHolder<T : Any, VDB : ViewDataBinding>(private val binding: VDB) :
        RecyclerView.ViewHolder(binding.root), HighlightAble {
        override fun setHighlight(value: Boolean) {
            if (value) {
                onHighlight(binding)
            } else {
                onNotHighlight(binding)
            }
        }

        abstract fun bind(item: T)
        abstract fun onHighlight(binding: VDB)
        abstract fun onNotHighlight(binding: VDB)
    }
}
```
```kotlin
class TopItemResizeScrollListener(private val linearLayoutManager: LinearLayoutManager) :
    RecyclerView.OnScrollListener() {

    private var firstVisibleItemIndex = -1

    override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
        super.onScrolled(recyclerView, dx, dy)
        if (firstVisibleItemIndex == linearLayoutManager.findFirstCompletelyVisibleItemPosition()) return
        firstVisibleItemIndex = linearLayoutManager.findFirstCompletelyVisibleItemPosition()
        val lastVisibleItemIndex = linearLayoutManager.findLastVisibleItemPosition()

        val start = when {
            firstVisibleItemIndex - 1 == -1 -> 0
            firstVisibleItemIndex == lastVisibleItemIndex -> firstVisibleItemIndex
            else -> firstVisibleItemIndex - 1
        }

        val highlightIndex = when (firstVisibleItemIndex) {
            -1 -> lastVisibleItemIndex
            else -> firstVisibleItemIndex
        }

        (start..lastVisibleItemIndex).forEach { index ->
            val view = linearLayoutManager.findViewByPosition(index)
            if (view != null) {
                val viewHolder = recyclerView.getChildViewHolder(view) as? TopItemResizeAdapter.HighlightAble
                if (viewHolder != null) {
                    viewHolder.setHighlight(highlightIndex == index)
                } else {
                    Timber.tag("ScrollChangeListener")
                        .d("%s is not HighlightAble.", "viewHolder($index)")
                }
            } else {
                Timber.tag("ScrollChangeListener").d("itemView($index) is null.")
            }
        }
    }
}
```
```kotlin
class TopItemResizeDecoration : RecyclerView.ItemDecoration() {

    override fun getItemOffsets(
        outRect: Rect,
        view: View,
        parent: RecyclerView,
        state: RecyclerView.State
    ) {
        super.getItemOffsets(outRect, view, parent, state)
        if (parent.getChildAdapterPosition(view) + 1 == parent.adapter?.itemCount && parent.childCount != 1) {
            when (val layoutManager = parent.layoutManager) {
                is LinearLayoutManager -> {
                    if (layoutManager.orientation == RecyclerView.VERTICAL) {
                        val highlightViewHeight = parent.children.maxOf { it.height }
                        outRect.bottom = parent.height - highlightViewHeight - parent.paddingTop - parent.paddingBottom
                    } else {
                        val highlightViewWidth = parent.children.maxOf { it.width }
                        outRect.right = parent.width - highlightViewWidth - parent.paddingStart - parent.paddingEnd
                    }
                }
                else -> throw IllegalArgumentException("TopItemResizeDecoration 은 LinearLayoutManager 일 때만 지원합니다.")
            }
        }
    }
}
```

- 실제로 사용 시에는 다음처럼 사용할 수 있다.
```kotlin
class UserRankingAdapter : TopItemResizeAdapter<UserRanking, ItemRankingBinding, UserRankingAdapter.ItemViewHolder>(diffUtil) {

    class ItemViewHolder(private val binding: ItemRankingBinding): TopItemResizeAdapter.ItemViewHolder<UserRanking, ItemRankingBinding>(binding) {
        override fun bind(item: UserRanking) {
            binding.userRanking = item
        }
        override fun onHighlight(binding: ItemRankingBinding) {
            binding.isHighlight = true // databinding 사용
        }
        override fun onNotHighlight(binding: ItemRankingBinding) {
            binding.isHighlight = false // databinding 사용
        }
    }
```
```kotlin
addItemDecoration(TopItemResizeDecoration())
addOnScrollListener(TopItemResizeScrollListener(linearLayoutManager))
```

# 결론
## 차후 개선 과제
- `TopItemResizeScrollListener`에서 for문
    - 마지막 item에 다다랐을 때, start가 -1이 되어 원치 않은 for문이 더 돌게 된다.
    - (0..childCount)에서의 인덱스와 Adapter position의 인덱스를 일치시키면 찾아 개선시킬 수 있지 않을까?
- `TopItemResizeDecoration` 에서 maxOf
    - 내부에서 반복문으로 가장 큰 height / 혹은 width를 찾는다는 게 성능상 좋지 않음.
    - 만약 하이라이트 적용 시에 높이가 커지는 게 아니라 작아지는 걸 원한다면 할 수 없음.
    - RecyclerViewAdapter에서 `FooterType`을 정의해보는 방법도 있을 것 같다.
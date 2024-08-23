#  Android - java 
## Day2

###  1. 안드로이드 기본 2

* 안드로이드 스튜디오 함수
> 함수는 웬만하면 특정 키워드만 입력하면 자동으로 완성이 되는 칸이 뜸

* 뷰 속성
```
> wrap_content : 사용할 뷰의 크기에 맞게 사용

> match_parent : 부모의 크기에 맞게 사용
```

* 뷰 위치 설정 (ConstraintLayout)
> app:layout_constraintXXX_toXXX
```
ex)     app:layout_constraintTop_toTopOf="@id/tv1"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
```

* 뷰에 접근하기
> id를 붙여서 해당 뷰에 접근할 수 있음
```
ex) android:id="@+id/main"
```

* 뷰에 id 붙이기
> id를 붙일 때는 @+id/ 로 시작함 (새로 id를 생성하겠다는 의미)


### 2. 레이아웃

* LinearLayout
> orientation 속성을 꼭 추가해줘야 함
```
vertical : 수직으로 펼쳐짐

horizontal : 수평으로 펼쳐짐
```

* LinearLayout에서의 뷰 위치 설정
```
> android:layout_gravity 사용
ex) android:layout_gravity="center

> android:gravity 사용
ex)  android:gravity="center"
```

* android:weightSum
> 부모 뷰에서 전체 위치를 얼마나 할당할 지 정할 수 있음

* android:layout_weight
> 뷰 마다 위치를 할당할 수 있음

* android:scaleType
> 사진 크기를 풀로 채울 수 있음
```
ex) android:scaleType="center" 등

"fitXY" : 가로, 세로 비율을 1:1 로 맞춤
```





### 3. MainActivity

* java 코드로 동적 처리를 할 수 있음

> 이벤트 처리
```
메시지 전송 또는 화면 전환 등 어떤한 동작을 구현함
```

* 리스너
> Listense라는 이름의 인터페이스를 제공
```
ex) Button을 생성한 후에 onClickListener를 구현하고 이벤트 처리함
```














***
### TIP
* 인터페이스, 클래스 차이

* 함수, 메소드 차이
```
함수와 메소드는 같은 의미이긴 하나 메소드는 클래스 안에 소속된 함수라 메소드라고 부름
```

* 선언/정의/호출 개념 인지

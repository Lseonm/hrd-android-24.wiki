#  Android - JAVA
## Day4

###  1. 액티비티 전환

* Intent 클래스
```
// 인텐트 객체 생성
Intent intent = new Intent(FirstScreen.this, SecondScreen.class);

// 새로운 화면 생성 요청
startActivity(intent);
```

* 바로가기 (액티비티 전환)
> 뒤로 가기가 LIFO 구조임 -> 마지막으로 들어온 것이 가장 마지막에 나가는 구조
```
> 원하는 액티비티로 바로 전환 하기 위해 바로가기가 필요함
IntentFLAG_ACTIVITY_CLEAR_TOP 속성 사용
```






***
### TIP


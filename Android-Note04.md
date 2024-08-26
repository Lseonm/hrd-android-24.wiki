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


### 2. 액티비티 전환 시 데이터 전달
* 메시지 전달 putExtra 함수 사용
> .putExtra("Key", value);
```
ex)  intent.putExtra(TAG_MSG, msg);// 데이터 전달
```

* 다른 액티비티에서 메시지 수신
> getIntent() 함수 사용
```
Intent intent = getIntent(); // 전달된 데이터를 수신
       String msg = intent.getStringExtra(MainActivity.TAG_MSG); // 수신한 데이터 읽기
       tv1.setText(msg);
```








***
### TIP
* 액션바 없애기
```
1. values파일 -> themes

2. style name에 .NoActionBar 추가

3. parent에도 .actionBar지우고 .NoActionBar 추가

4. maifests파일에서 theme에 style name에 텍스트 붙여넣기
```

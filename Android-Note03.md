#  Android - java 
## Day3

###  1. 안드로이드 기능

* EditText
> 메시지를 입력할 수 있는 기능
```
hint 옵션으로 사용자에게 어떤 텍스트를 작성해야 하는지 메시지를 전달할 수 있음
```

* 이미지 동작 기능
> 이미지는 onClickListener가 아닌 OnTouchListener로 구현함
```
ex) img1.setOnTouchListener(new View.OnTouchListener() { }
```




### 2. Log
* 로그는 정적 클래스라 객체 생성 없이도 호출 가능
> 종류
```
Log.e : Error
Log.w : Warning (경고)
Log.i : Infomation
Log.v : Verbose (상세한 설명)
Log.d : 디버그
```

* 디버그
> 코드 내의 오류를 찾을 때 사용 (shift + F9)

* 로그캣

> 런타임중 실시간 로그를 확인할 수 있음


* Activity Life cycle
```
Active : 실행
Pause : 일시정지
Stop : 정지
Inactive : 불실행

--> onCreate(), onStart(), onRestart(), onResume(), onPause(), onStop(), onDestroy()
```


### 3. 이벤트 처리 프로젝트
* EditText로 숫자를 입력받아 그 수를 제곱하여 TextView에 출력

[MainActivity](https://github.com/Lseonm/24_HRD_Android/blob/main/day03/Event%20Project/MainActivity.java)

[activity_main.xml](https://github.com/Lseonm/24_HRD_Android/blob/main/day03/Event%20Project/activity_main.xml)





***
### TIP
* 코드 복사
> (드래그 후 ) + Ctrl + d
```
드래그 없이 사용하면 한 줄 코드 밑에 똑같이 복사됨
```

* new 키워드 정의

* 자바에서 객체가 아닌 것 종류

* 콜백 함수 정의 (정의, 왜 사용하는지 등)

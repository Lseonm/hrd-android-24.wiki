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
* 메시지 전달 putExtra 함수 사용, 전달 메시지 상수 선언
> .putExtra("Key", value);
```
ex)  intent.putExtra(TAG_MSG, msg);// 데이터 전달
```
> 상수 선언
```
ex) public static final String TAG_MSG = "message";
```

* 다른 액티비티에서 메시지 수신
> getIntent() 함수, getStringExtra 함수 사용
```
Intent intent = getIntent(); // 전달된 데이터를 수신
       String msg = intent.getStringExtra(MainActivity.TAG_MSG); // 수신한 데이터 읽기
       tv1.setText(msg);
```





### 3. Application 클래스
* android.app.Application Class를 상속받아서 사용함 (getApplication() 함수 사용)
```
ex) public class MyApplication  extends Application {

       MyApplication MyApp = (MyApplication) getApplication();
}
  
```

* 오버라이딩 필수
> 종류
```
> onCreate(); (기본적)

> onLowMemory();

> onConfigurationChanged();
```

* 모든 액티비티들은 Application에 언제든 접근 가능
> 공통된 데이터들을 여기에 저장 ex) 로그인, DB정보, 네트워크 소켓 등

* 별도의 xml 파일 없는 액티비티 사용
> Manifest 파일에서 <application 안에 android:name = ".클래스명" 으로 직접 넣어줘야 함

[Menifest](https://github.com/Lseonm/24_HRD_Android/blob/main/day04/Application%EC%82%AC%EC%9A%A9%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/AndroidManifest.xml)


### 4. Application 클래스 예제
* Main에서 EditText로 값을 입력받고 버튼을 클릭 -> MyApplication 클래스로 값 전달 -> MyApplication에서 값을 받아 Main에 TextView에 출력

[activity_main](https://github.com/Lseonm/24_HRD_Android/blob/main/day04/Application%EC%82%AC%EC%9A%A9%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/activity_main.xml)

[MainActivity](https://github.com/Lseonm/24_HRD_Android/blob/main/day04/Application%EC%82%AC%EC%9A%A9%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/MainActivity.java)

[MyApplication](https://github.com/Lseonm/24_HRD_Android/blob/main/day04/Application%EC%82%AC%EC%9A%A9%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/MyApplication.java)












***
### TIP
* 액션바 없애기
```
1. values파일 -> themes

2. style name에 .NoActionBar 추가

3. parent에도 .actionBar지우고 .NoActionBar 추가

4. maifests파일에서 theme에 style name에 텍스트 붙여넣기
```

* Getter / Setter 정의 (정의, 왜 사용하는지 등)

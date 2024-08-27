#  Android - JAVA
## Day5

###  1. ProgressBar
* 다운로드, 압축 등 진행률 표시
> 2가지 모드
```
> 불확정 모드 : 정확한 수치나 범위를 계산하지 못하는 경우

> 확정 모드 : 진행중인 상황을 정확히 수치로 표현되는 경우
```

* ProgressBar 속성
```
> style : Bar의 스타일 결정 ex) style="@style/Widget.AppCompat.ProgressBar.Horizontal"

> max : Bar의 최대 수치 결정 ex) android:max="100"

> progress : Bar의 진행 상황 결정 ex) android:progress="30"
```

* 기능 구현
```
pbStatus는 수치를 표현하기 위해 새로운 정수 변수로 설정

 if(pbStatus < 100){
           pbStatus += 10;
           pb1.setProgress(pbStatus);
           tv1.setText("Progress " + pbStatus + "%");
          }
```




### 2. 쓰레드 (Thread)
예제 : 숫자를 1초마다 증가 시키고 UI에 표시하는 쓰레드 
[MainActivity](https://github.com/Lseonm/24_HRD_Android/blob/main/day05/Thread%20Ex/MainActivity.java)
[activity_main.xml](https://github.com/Lseonm/24_HRD_Android/blob/main/day05/Thread%20Ex/activity_main.xml)


* 프로세스 : 실행 프로그램의 단위 ex) 엑셀, 유튜브

* 쓰레드 (Thread) : 프로세스 안에서 실행되는 또 다른 하나의 실행 단위

* 멀티 프로세스와 멀티 쓰레드의 차이
> 프로세스는 프로세스별로 독립된 메모리 공간을 할당받는다.

> 쓰레드는 스택영역만 다른 공간으로 할당 받고 나머지 영역은 공유한다.

```
멀티 프로세스, 멀티 쓰레드의 처리 속도를 위해
CPU의 클럭 속도 중요 
```

* 쓰레드에서 UI로 결과값을 보여주는 코드
```
메인 쓰레드 내에서
ex) runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                            tv1.setText(String.valueOf(count));
                            }
                        });
```

* 콜백함수로 쓰레드 변수 선언 없이도 사용 가능함
```
ex) nnew Thread(new Runnable() {
            @Override
            public void run() {
   }
} .start();

시작은 변수명 없이 .start(); 로 실행
```


* 쓰레드는 공유 자원에 동시에 접근하면 문제가 발생됨 -> 동기화 기법(뮤텍스, 세마포어)을 통해 해결
> 동기화 기법 (실행 중간에 접근 불가)
```
문제가 발생하는 구간(임계 영역)에 함수를 사용하여
Key를 가진 부분이 먼저 실행되고 반납하면 다음 쓰레드가 실행됨
```
```
SmSemaphore semaphore;

> 키 획득 : semaphore.acquire();

> 키 반납 : semaphore.release();
```



















***
### TIP
* 액션바 없애기2 (자바 코드 내에서)
```
ActionBar actionBar = getSupportActionBar();
        actionBar.hide();
```
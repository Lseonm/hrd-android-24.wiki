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
 if(pbStatus < 100){
           pbStatus += 10;
           pb1.setProgress(pbStatus);
           tv1.setText("Progress " + pbStatus + "%");
          }
```



***
### TIP


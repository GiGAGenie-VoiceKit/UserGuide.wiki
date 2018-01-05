# Voice Kit Android lib

## 1. 배포
  1. OllehSpeech.jar <br>
     음성인식을 구현하는 클래스를 Export한 jar파일
  1. Libnetworkasr.so <br>
     서버와 통신을 전담하여 처리하는 라이브러리 파일
  1. Libspeexcodec.so <br>
     서버와 통신시 사용하는 음성 코덱 라이브러리
  1. Ping.so <br>
     네트웍 핑 라이브러리

## 2. 사용 방법
  1. 라이브러리 추가
      1. 음성 검색을 사용하기 위해서는 자신의 프로젝트에 먼저 OllehSpeech.jar파일을 추가해야 하며 추가하는 방법은 아래 2가지이다
      1.1 프로젝트에 포함 <br>
         프로젝트에 폴더를 하나 생성하고 폴더에 OllehSpeech.jar 파일을 복사한다. 그리고 프로젝트의 “Build Path”에서 “Add JARs” 버
         튼을 통해 jar파일을 추가한다.

![](https://github.com/GiGAGenie-VoiceKit/UserGuide/blob/master/aos_1.png) 
      
      1.2 프로젝트 외부에서 추가
          OllehSpeech.jar파일을 하나 두고 여러 프로젝트에서 공통으로 사용하고자 할 경우 OllehSpeech.jar파일을 특정폴더에 복사한 
          후 프로젝트의 “Build Path”에서 “Add External JARs” 버튼을 통해 jar파일을 추가한다.

![](https://github.com/GiGAGenie-VoiceKit/UserGuide/blob/master/aos_2.png) 

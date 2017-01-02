<h1>NodeJS</h1>

특징

1.Single Thread 프로그램 작성이 간단하다.

2.비동기식 I/O(보통 동기식 I/O 는 Multi-Thread 를 사용한다)

3.이벤트 기반으로 동작함

4.간단한 구조의 경량 FrameWork , 다양한 라이브러리 제공

5.서버 클라이언트에서 사용하는 언어가 같다.

권장분야로는 실시간 소셜 네트워크나 데이터의 I/O가 많은 분야 또 사물인터넷(Internet of Thing) 분야가 대표적.

<h1> 아키텍쳐 </h1>

상위레벨-JavaScript

로우레벨 - C

바인딩
V8 엔진(크롬)
libev : Event
libeio : I/O

Node.js 개발자는 싱글 스레드 기반으로 코드를 작성하지만 내부에는 멀티 쓰레드와 쓰레드 풀을 이용하여 동작한다.


<h1>설치 및 사용방법</h1>

기본적으로 Node.js 사이트에 들어가서 다운을 받는데 LTS 버젼이 안정적

사이트에서 Doc로 들어가면 여러가지 문서들을 볼 수 있는데 단계가 4가지다.

0:Deprecated (쓰지마라)
1:Experimental (실험중)
2:Stable(안정화버젼)
3:Locked(변경X)







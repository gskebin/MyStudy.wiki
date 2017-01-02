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

<h1> 동기식 비동기식 차이점</h1>

동기식은 A가 시작되고 A가 끝나야 B로 전환이 이루어진다.
비동기식은 A가 끝나고 A가 끝나기 전에 B가 실행된다.

이후 다른동작을 하다가 A가 종료가 되면 A의 결과를 사용하는 동작이 진행됨.
B도 마찬 가지로 B의 수행을 종료하면 B의 결과를 사용하는 동작이 진행됨.


<h2>동기식 예제</h2>

실행순서 

1.var fs = require('fs'); <br>
2.var content = fs.readFileSync("readme.txt , " utf8"); <br>
3.console.log(content); <br>
4.console.log(;Reading file...'); <br>

<h2> 비동기식 예제</h2>

실행순서.

1.var fs = require('fs'); <br>
2.fs.readFile("readme.txt","utf8",function(err,content){ <br>
4.     console.log(content); <br>
}); <br> 

3.console.log('Reading file...'); <br>


1번줄 코드는 동기식코드라 실행이 끝나야 2번줄로 넘어가지만

2번줄 readFile은 비동기로 동작함.

그래서 파일을 읽기도 전에 5번줄 코드로 넘어감 이후 파일 읽기가 마치면 3번줄을 실행함.

이처럼 비동기 방식의 코드는 반환타입(return) 보다는 콜백(Callback) 함수를 사용한다.

<h2>동기식 함수 구현 및 사용</h2>

function add(i,j){ <br>
  return i+j; <br>
} <br>

var result = add(1,2); <br>
console.log("result : ", result);<br>

<h2>비동기식 함수 구현 및 사용</h2>

function add(i,j,callback){ <br>
  var result = i+j; <br>
  callback(result); <br>
} <br>

add(1,2,function(result){ <br>
 console.log("Result : " , result); <br>
});  <br>

비동기 방식으로 동작하는 함수는 반환(return)을 이용하여 결과를  전달하지 않고 콜백(callback) 함수를 사용한다.
비동기 동작을 모두 마치면 callback 함수가 동작하면서 그 결과가 콜백 함수의 파라미터로 전달된다.

비동기 코드를 사용(호출)할 때는 ,동작의 결과를 콜백함수의 파라미터로 입력한다.
return을 이용하여 반환값을 반환하지 않음.


<h1>설치 및 사용방법</h1>

기본적으로 Node.js 사이트에 들어가서 다운을 받는데 LTS 버젼이 안정적

사이트에서 Doc로 들어가면 여러가지 문서들을 볼 수 있는데 단계가 4가지다.

0:Deprecated (쓰지마라)
1:Experimental (실험중)
2:Stable(안정화버젼)
3:Locked(변경X)





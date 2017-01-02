<h1>모듈(Module)</h1>


Node.js 는 매우 간단한 구조이고 필요한 모듈을 로딩해서 사용하는데

모듈이라고 다른언어로 따지면 라이브러리에 해당하는 것이 있다.

그리고 그 모듈 사용서는 본사이트에 DOCS에 기록되어있다.


<h1>모듈 로딩하는법</h1>

require('모듈 이름'); <br>

절대경로 혹은 상대경로 <br>

var readline = require('readline'); <br>

<h1>모듈의 종류</h1>

1. 기본 모듈

기본 Node.js 를 깔면 제공됨.


프로세스 환경 - os , process , cluster

파일과 경로 URL - fs , path , URL , querystring , stream

네트워크 모듈 - http , https , dgram ,dns



2. 확장 모듈

npm으로 별도 설치 요망.

<h1>Documents</h1>

모듈은 보통 객체를 생성해서 사용할 수 있는 함수가 있고

그냥 모듈만 불러서 사용할 수 있는 함수도 있다.

Ex)readline 객체생성

var readline = require('readline'); <<<모듈 생성 <br>
var rl = readline.createIntrerface(); <<객체생성 <br>

Ex) 객체없이 사용

var readline = require('readline'); <br>
readline.cursorTo(process.stdout,60,30); <<모듈에 직접 사용<br>



<h1>전역 객체(global)</h1>

별도의 모듈 로딩없이 사용가능

global은 생략가능 

ex) global.console.log(); == console.log();

<h3>주요 전역 객체</h3>

process
console
Buffer(클래스)
require
__filename,__dirname
module
exports
Timeout 함수

process: 현재 동작중인 프로세스의 정보
console: 콘솔 출력
Buffer: 이진 데이터를 다루는 버퍼 클래스
require : 모듈 로딩
__filename,__dirname : 언더스코어(_)가 2개. 현재 폴더 경로와 파일 경로
module,exports : 로딩된 모듈정보와 모듈로 타입,객체노출시키기
Timeout:타이머와 반복용 함수 제공










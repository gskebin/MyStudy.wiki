<h1> 타이머 </h1>

지연동작 : setTimeout

반복동작 : setInterval

setTimeout(callback,delay,arg,....)  //callback: 함수형태 , delay : 초(milli seconds) arg: callback 함수의 파라미터
clearTimeout() //타이머 동작 취소

<h3>예제1)</h3>

function sayHello(){ <br>
console.log('Hello World'); <br>
} <br>

// 3초뒤 실행 

setTimeout(sayHello,3*1000); <br>


//타이머 취소 
var t = setTimeout(sayHello,10);<br>

clearTimeout(t);  <br>


<h3>예제2)</h3>

function sayGoodbye(who){ <br>
console.log('Good Bye',who); <br>
}<br>
setInterval(sayGoodbye,1*1000,'Friend');<br>


<h1>콘솔(console)</h1>

var obj ={name:'IU',job:'Singer'}

console.log('obj:'+obj);
console.log('obj:',obj);

// obj:[object Object]
// obj:{name:'IU',job:'Singer'}

콘솔 함수를 사용하면 Node.js 어플리케이션 실행중 특정 변수의 값을 출력할 수 있다
원시타입의 값은 그대로 출력되나 객체형이나 배열의 경우는 문자열과 덧셈연산시 충분히 출력이 되지않으므로  객체형 타입의 값은
문자열로 변환되지 않도록 콤마(,)를 이용한다. console.log('obj:',obj);

// 시간 측정
console.time(Time_Name) >>> 종료시점에 console.timeEnd(Time_name) <<앞에 설정한값과 같은 이름으로

<h3>예제)</h3>
//시간 측정 시작  (1부터 10000까지 합 계산 시간)<br>
console.time('Sum'); <br>
var sum =0;<br>
for(var i = 1; i < 10000 ; i++){<br>
  sum+=i;<br>
}<br>
//시간 측정 끝<br>
console.timeEnd('Sum'); <br>

<h1>유틸리티(Utility)</h1>

var util = require('util); << 모듈 로딩

<h3>주요기능 </h3>

1.문자열 포맷 <br>
2.상속<br>

util.format(format[,...])

%s : String <br>
%d : Number<br>
%j : JSON <br>

<h3>예제)</h3>

var str1 =util.format('%d+%d=%d',1,2,(1+2)); <br>
//1+2=3 <br>

var str2 = util.format('%s %s','Hello','World'); <br>
//Hello World <br>


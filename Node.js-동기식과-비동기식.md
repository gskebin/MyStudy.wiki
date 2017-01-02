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

<h1>에러 처리</h1>

동기식은 try catch 문을 사용한다.

비동기식은 보통 콜백함수 인자값중 error가 있다.

ex)

callbackFunc(arg1,arg2,function(error,result){ <br>
  if(error){  <br>
    //에러처리 <br>
   return; <br>
} <br>
  //정상처리 <br>
} <br>
<h1>일급객체</h1>

자바 스크립트에서 함수는 일급객체입니다. 일급 객체가 되기 위해서는 몇 가지 조건을 만족하여야 합니다.

1.변수나 데이터 구조 안에 담을 수 있다.

2.파라미터로 전달 할 수 있다.

3.반환값으로 사용 할 수 있다.

4.런타임에 생성될 수 있다.

콜백 함수는 함수형 프로그래밍에서 발생한 패러다임 입니다.즉 함수형 프로그래밍은 함수를 인자처럼 사용하는 것.

<h2>콜백함수 (Higher-order Function)</h2>

파라미터로 함수를 전달하는 녀석. 그리고 전달받은 그 함수를 함수 내부에서 실행시킴.

Ex)

$("#.btn1").click(function(){ <br>
    alert("버튼1이 눌렸어요"); 

}); <br>

보는 것 처럼 click 함수의 인자로 함수(function)를 전달하고 있다. 그리고 그 함수는 click 함수가 실행되면 동작을 한다.

Ex2)

var friends = ["mike","stacy","andy","rick"];<br>

friends.forEach(function(eachName,index){ <br>
     console.log(index + 1 + " . " + eachName);  // 1.mike , 2.stacy , 3.andy , 4.rick <br>
}); <br>



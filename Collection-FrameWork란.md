<h1>List</h1>순서가 있는 데이터 집함, 데이터의 중복을 허용한다. 데이터를 ADD시 순차적으로 데이터가 들어간다<br>
<h1>Set</h1> 순서를 유지하지 않는 데이터 집합. 데이터의 중복을 허용하지 않는다.<<<순서와 상관없이 ADD 된다.중복(X)<br>
<h1>Map</h1> 키와 값의 쌍으로 이루어진 데이터의 집합. 순서는 유지되지 않으며 키는 중복을 허용하지 않고 값은 중복허용.<br>

<h1>배열과의 비교</h1>
배열은 연관된 데이터를 관리하기 위한 수단이었다. 근데 문제가 배열은 한번 크기를 정하면 변경할 수 없다.(일단 생성하면 바꿀수 없다.)
그래서 Collections FrameWork를 사용하면 좋다

<h1> 배열 VS 컬렉션 예제</h1>


import java.util.ArrayList;
public class ArrayListDemo {
 
    public static void main(String[] args) {
        String[] arrayObj = new String[2];
        ![](C:\Study\Collections FrameWork.jpg)
        arrayObj[0] = "one";
        arrayObj[1] = "two";
        // arrayObj[2] = "three"; 오류가 발생한다.
        // --> 배열의 크기 변경 불가 (배열은 배열의 크기를 알 때만 사용할 수 있다.)
        for(int i=0; i<arrayObj.length; i++){
            System.out.println(arrayObj[i]);
        }
         
        ArrayList<String> al = new ArrayList<String>(); // <Strinf>: al 참조변수에 추가되는 값이 String 데이터 타입이라는 것을 지정한다.
        // 배열과 비슷하나, 객체 생성후 몇개의 값을 사용할 지 지정할 필요가 없다.
        // --> 여기서 al 참조변수는 컨테이너라고 한다.(자료를 담는 그릇이 된다.) --> 아래의 코드는 add()를 이용하여 al에 one, two, Three를 넣은 모습이다.
        al.add("one");
        al.add("two");
        al.add("three");
        // 값을 추가해도 상관없다. outofbound 에러 없음
        for(int i=0; i<al.size(); i++){// 배열은 length
        // String value = al.get(i);// value 변수에 리턴되는 데이터타입은 ArrayList이므로 String으로 데이터타입 지정시 에러가 발생한다. 
        // 그래서 (String)al.get(i) 또는 ArrayList<String>을 객체 선언시 지정해야 한다. 
            System.out.println(al.get(i));//i=1이면 one, i=2이면 two, 제네릭을 통해서 (String)al.get(i)을 통해 형변환할 필요가 없다.
        }
    }
}
실행결과)<br>
one <br>
two <br>
one <br>
two <br>
three <br>

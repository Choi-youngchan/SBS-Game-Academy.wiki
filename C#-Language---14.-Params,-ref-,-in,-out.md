## Params
#### params 키워드를 사용하면 가변 개수의 인수를 사용하는 함수의 매개 변수를 지정할 수 있다.
#### 함수를 호출 할 때 지정된 형식의 인수 배열이나 지정된 형식의 쉼표로 구분된 인수 목록을 보낼 수 있다.
#### 함수를 선언 할 때, params 키워드로 선언된 매개 변수 뒤에는 매개 변수를 추가하는 것이 불가능하며 (따라서 params키워드는 마지막 매개 변수 1개에만 사용가능) , params매개 변수의 선언된 형식은 1차원 배열이어야 한다.
~~~
namespace Program
{
    internal class Program
    {
        static void Function(params int[] ints)
        {
            foreach (int element in ints)
            {
                Console.Write(element + " ");
            }
        }
        static void Main(string[] args)
        {
            Function(1,2,3,4,5);
        }
    }
}
~~~
인수로 전달받은 값을 foreach문을 통해 출력하는 함수 Function()을 만들어 보았다.

## Ref
#### ref 키워드는 매개변수를 참조전달하기 위해 사용된다.
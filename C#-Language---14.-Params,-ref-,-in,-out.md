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
#### ref 키워드를 사용하면 매개변수를 참조전달하게 된다. 이는 변수가 함수 안에서 변경될 수 있다는 뜻이다.
#### ref의 경우 변수를 전달하기 전에 초기화가 반드시 되어 있어야 한다.
#### ref는 함수의 매개변수 앞부분에서도 키워드를 작성해주어야 되며, 함수 호출 시에도 ref 키워드를 붙여 주어야 합니다.
#### ref는 매개변수로 전달하는 변수를 변경해야할 때 사용된다.
~~~
{
    internal class Program
    {
        static void Change(int x)
        {
            x = 10;
        }
        static void Main(string[] args)
        {
            int num = 50;
            Change(num);
            Console.WriteLine(num);
        }
    }
}
~~~
매개 변수는 함수내부에서만 연산이 이루어지며, 함수가 종료되면 메모리에서 사라지고 값 자체를 전달하는 것이기 때문에

함수 내부에서 값을 변경해도 num의 값을 출력해보면 50이 출력된다.
~~~
namespace Program
{
    internal class Program
    {
        static void Change(ref int x)
        {
            x = 10;
        }
        static void Main(string[] args)
        {
            int num = 50;
            Change(ref num);
            Console.WriteLine(num);
        }
    }
}
~~~
하지만 ref키워드를 붙여 전달하게 되면 num의 값이 변경되어 10으로 출력되는 것을 알 수 있다.
## Out
#### out키워드를 사용하면 매개변수를 참조전달하게 된다.
#### out키워드는 어떠한 변수를 매개변수로 사용되기전에 초기화하지않아도 된다.
#### out키워드로 전달된 매개변수는 함수내에서 값을 초기화해주어야 한다.
#### out키워드는 전달된 매개변수를 함수내에서 초기화해야 할 때 사용된다.
~~~
namespace Program
{
    internal class Program
    {
        static void Damage(out int health)
        {
            health = 100;
        }
        static void Main(string[] args)
        {
            int a; 

            Damage(out a);

            Console.WriteLine("health 변수의 값 : " + a);
        }
    }
}
~~~
a의 값을 초기화하지않고 전달하였고, 함수내에서 100이라는 값으로 초기화되었다.
### In
#### in키워드를 사용하면 매개변수를 참조전달하게 된다.
#### in키워드는 매개변수로 전달하기전에 초기화가 필수이다.
#### in키워드로 전달된 매개변수는 함수 내에서 값을 변경할 수 없다.
#### 따라서 함수내에서 값이 변경되는 것을 방지하기 위해 in키워드를 사용한다.
~~~
namespace Program
{
    internal class Program
    {
        static void Print(in int value)
        {
            value = 100; // Error
            Console.WriteLine("Value 의 값 : " + value);
        }

        static void Main(string[] args)
        {
            int data = 300;

            Print(data);
        }
    }
}
~~~
Print함수에서 value의 값을 수정하려고 시도하자 컴파일에러가 나는 것을 확인할 수 있다.
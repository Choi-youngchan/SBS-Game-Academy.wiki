# 함수 ( Function )
#### 하나의 특별한 목적의 작업을 수행하기 위해 독립적으로 설계된 코드의 집합체이다.
#### 함수의 경우 자료형과 반환하는 값의 형태가 일치하지 않으면 원하는 값을 얻을 수 없다.
#### 작성 방법은 다음과 같다 [접근지정자] [반환형식] [함수이름]( [매개 변수] )
~~~
namespace Program
{
        internal class Program
    {
        static void Calculator()
        {
            Console.WriteLine("Calculator");
        }

        static int Damage()
        {
            int damage = 10;

            return damage;
        }

        static void Main(string[] args)
        {
            Calculator();
            Console.WriteLine(Damage());
        }
    }
}
~~~
반환값이 없고 "Calculator"를 출력하는 함수 Calculator와 int자료형을 반환하는 함수 Damage를 간단하게 만들어 보았다.
### 매개 변수
#### 함수의 정의에서 전달받은 인수를 함수 내부로 전달하기 위해 사용하는 변수이다.
#### 매개 변수는 함수내부에서만 연산이 이루어지며, 함수가 종료되면 메모리에서 사라지는 특징을 가지고 있다.
~~~
namespace Program
{
        internal class Program
    {
        static int Damage(int x, int y)
        {
            int damage = x + y;

            return damage;
        }

        static void Main(string[] args)
        {
            int weaponAttack = 99;
            int basicAttack = 10;
            Console.WriteLine(Damage(weaponAttack,basicAttack));
        }
    }
}
~~~
두 매개변수의 합을 출력하는 Damage함수에 인수 99,10을 넣어 출력해보니 109로 출력되는 것을 알 수 있다.
### 재귀함수
#### 재귀함수는 함수내에서 다시 자기 자신함수를 호출하는 함수이다.
#### 재귀함수는 종료조건과 재귀호출로 이루어져 있다.
#### 종료조건은 함수가 자신을 호출하지 않고 멈추는 지점으로, 이를 통해 무한 재귀호출을 방지한다.
~~~
namespace Program
{
        internal class Program
    {
        static void Hello(int count)
        {
            if (count <= 0)
            {
                return;
            }
            else
            {
                Hello(count - 1);
            }
            Console.WriteLine("Hello");
        }
        static void Main(string[] args)
        {
            Hello(10);
        }
    }
}
~~~
"Hello"문구를 n번만큼 반복하여 출력하는 함수 Hello()를 만들어 보았다.

이 함수에서는 종료조건을 if문(if count <= 0)으로 만들어 무한재귀호출을 방지하였다.
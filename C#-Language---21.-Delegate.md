# 대리자
#### 함수의 주소값을 저장한 다음 함수를 대신 호출하는 기능이다.
#### 대리자는 함수의 반환형과 매개변수의 타입이 일치해야 한다.
#### 생성방법 : [접근지정자] [delegate] [반환형] [deligate이름]
~~~
namespace Program
{
    internal class Program
    {
        public delegate void Calculator(int x, int y);

        static void Add(int x, int y)
        {
            Console.WriteLine(x + y);
        }
        static void Substract(int x, int y)
        {
            Console.WriteLine(x - y);
        }
        static void Multiply(int x, int y)
        {
            Console.WriteLine(x * y);
        }
        static void Devide(int x, int y)
        {
            Console.WriteLine(x / y);
        }
        static void Main(string[] args)
        {
            Calculator calculator;
            calculator = Multiply;
            calculator(2, 5);
        }
    }
}
~~~
대리자 calculator에 Muliply함수를 정의해 호출해보았다. 10이 출력됨을 알 수 있다. 이와 같이 다른 함수를 정의해 호출할 수 있다.
### 델리게이트 체인
#### 하나의 호출자에 여러 개의 함수를 등록해서 사용하는 기법이다.
~~~
namespace Program
{
    internal class Program
    {
        public delegate void Calculator(int x, int y);

        static void Add(int x, int y)
        {
            Console.WriteLine(x + y);
        }
        static void Substract(int x, int y)
        {
            Console.WriteLine(x - y);
        }
        static void Multiply(int x, int y)
        {
            Console.WriteLine(x * y);
        }
        static void Devide(int x, int y)
        {
            Console.WriteLine(x / y);
        }
        static void Main(string[] args)
        {
            Calculator calculator;
            calculator = Add;
            calculator += Substract;
            calculator += Multiply;
            calculator += Devide;

            calculator(5, 5);

            Console.WriteLine("------------------------------");

            calculator -= Devide;

            calculator(10, 2);
        }
    }
}
~~~
대리자 calculator에 Add를 정의한 후 += 연산자를 통해 Substract , Multiply , Devide 함수를 추가로 정의한 후 출력해보았다.

또한 -= 연산자를 통해 Devide; 함수를 삭제한 후 출력해보았다.
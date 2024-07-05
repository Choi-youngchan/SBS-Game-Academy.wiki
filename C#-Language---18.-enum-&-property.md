# 열거형
#### C#의 키워드 enum은 열거형 상수(constant)를 표현하기 위한 것으로
#### 이를 이용하면 상수 숫자들을 보다 의미있는 단어들로 표현할 수 있어서 프로그램을 읽기 쉽게 해준다.

#### enum의 각 요소는 별도의 지정없이는 첫번째 요소가 0, 두번째 요소가 1, 세번째 요소가 2 등과 같이 1씩 증가된 값들을 할당받는다.
#### 물론, 개발자가 임의로 의미있는 번호를 지정해 줄 수도 있다. enum문은 클래스 안이나 네임스페이스 내에서만 선언될 수 있다.
~~~
namespace Program
{
    public enum State
    {
        IDLE,
        MOVE,
        ATTACK,
        DIE
    }
    internal class Program
    {
        static void Main(string[] args)
        {
            State state1 = (State)1;
            State state2 = State.ATTACK;

            switch (state1)
            {
                case State.IDLE:
                    Console.WriteLine("대기 상태");
                    break;
                case State.MOVE:
                    Console.WriteLine("이동 상태");
                    break;
                case State.ATTACK:
                    Console.WriteLine("공격 상태");
                    break;
                case State.DIE:
                    Console.WriteLine("죽음 상태");
                    break;
            }
        }
    }
}
~~~
이동상태가 출력될 것이다.
***
# 프로퍼티
#### 프로퍼티는 선언한 변수의 값을 외부에서 접근할 수 있도록 하면서 동시에 캡슐화를 지원하는 언어의 한 요소이다.
#### 프로퍼티의 이름은 필드 이름의 첫 글자만 대문자로 바꿔 정합니다.
#### 프로퍼티의 본문은 get 접근자와 set 접근자로 구성되어 있다.
#### get 접근자 안의 실행문은 필드의 값을 반환할 때 실행되며, 실행문 안에 반환문이 들어갑니다.
#### set 접근자 안의 실행문은 필드에 값을 할당할 때 실행되며, value 키워드로 할당할 값을 가져옵니다.
#### 프로퍼티의 set부분에 조건을 만들어서 예외적으로 들어오는 값으로인해 발생하는 오류를 미연에 방지할 수 있다.
~~~
namespace Program
{
    public class Position
    {
        private int x;
        private int y;

        public int X
        {
            get { return x; }
            set
            {
                if (value > 100)
                {
                    Console.WriteLine("100 이상의 값이 들어왔습니다.");
                }
                else
                {
                    x = value;
                }
            }
        }
        public int Y
        {
            get { return y; }    // get;
            set { y = value; }   // set;
        }
    }
    internal class Program
    {
        static void Main(string[] args)
        {
            Position position1 = new Position();

            position1.X = 200; // SETTER
            position1.Y = 20; // SETTER

            Console.WriteLine("position.1 X : " + position1.X); // GETTER
            Console.WriteLine("position.1 Y : " + position1.Y); // GETTER
        }
    }
}
~~~

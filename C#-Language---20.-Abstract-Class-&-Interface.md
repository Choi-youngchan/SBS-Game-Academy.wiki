# 추상 클래스
#### 추상 함수를 선언한 다음 상속을 통해 하위 클래스에서 함수를 완성하도록 유도하는 클래스입니다.
#### 추상 클래스는 new 연산자를 통해서 인스턴스할 수 없다.
~~~
namespace Program
{
    internal class Program
    {
        abstract public class Vehicle
        {
            public string name;
            public float speed;

            abstract public void Move();
        }
        public class Bicycle : Vehicle
        {
            public Bicycle(string name , float speed)
            {
                this.name = name;
                this.speed = speed;
            }
            override public void Move()
            {
                Console.WriteLine("Moving speed " + speed);
            }
        }
        static void Main(string[] args)
        {
            Vehicle vehicle = new Vehicle(); /// Error;
            Bicycle bicycle = new Bicycle("bicycle",5);
            bicycle.Move();
        }
    }
}
~~~
추상클래스 Vehicle을 만들고 하위클래스인 Bicycle에서 Move()함수를 재정의하였다.
## 인터페이스
#### 인터페이스는 추상클래스처럼 미완성된 것이다. 고로 다른 클래스를 작성하는데에 도움을 주기 위해 사용된다.
#### 인터페이스는 메소드, 프로퍼티, 인덱서, 이벤트만을 가질 수 있고, 구현부가 없다.
#### 클래스는 인터페이스를 다중상속받는 것이 가능하다.
~~~
namespace Program
{
    public class Computer : IMouse, IKeyboard
    {
        public void Input()
        {
            Console.WriteLine("Keyboard Input");
        }

        public void Select()
        {
            Console.WriteLine("Select Mouse");
        }
    }
    public interface IMouse
    {
        public void Select();
    }
    public interface IKeyboard
    {
        public void Input();
    }
    internal class Program
    {
        static void Main(string[] args)
        {
        Computer computer = new Computer();
        computer.Input();
        computer.Select();
        }
    }
}
~~~
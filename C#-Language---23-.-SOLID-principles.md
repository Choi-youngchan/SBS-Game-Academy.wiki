# SOLID 원칙
####  SOLID는 객체지향 설계에서 중요한 5가지 원칙을 나타내는 약자로, 효과적인 소프트웨어 설계를 위한 지침을 제공한다.
## 1. 단일 책임 원칙
#### 객체는 단 하나의 책임만 가져야 한다는 원칙이다.
#### 하나의 클래스는 하나의 기능을 담당하여 하나의 책임을 수행하는데 집중되어야 한다.
~~~
namespace Program
{
    class Controller
    {
        public void Move(int x, int y)
        {
            Console.WriteLine(x + " 의 값 만큼 이동");
            Console.WriteLine(y + " 의 값 만큼 이동");
        }
        public void Attack()
        {
            Console.WriteLine("공격");
        }
    }
    class Character
    {
        private int x;
        private int y;
        private Controller controller;

        public Character(int x, int y) 
        {
            this.x = x;
            this.y = y;
            controller = new Controller();
        }

        public void Move( int x, int y)
        {
            controller.Move(x, y);
        }
    }
    internal class Program
    {
        static void Main(string[] args)
        {
            Character character = new Character(10,10);
            character.Move(2,2);
        }
    }
}
~~~
character클래스와 controller 클래스를 구분하여 character클래스에서는 캐릭터의 속성에 대한 것들을 담당하게하고,

 controller클래스에서는 character의 행위에 대한 것들을 담당하게 하였다.
## 2. 개방 폐쇄 원칙
#### 소프트웨어 개체는 확장에 대해 열려있어야 하며, 수정에 대해서는 닫혀있어야 한다.
## 3. 리스코프 치환 원칙
#### 상위클래스와 하위 클래스가 있을 때 상위클래스를 호출하는 동작에서 하위 클래스가 상위 클래스를 완벽하게 대처할 수 있어야 한다는 원칙이다.
## 4. 인터페이스 의존 원칙
#### 클라이언트가 자신이 이용하지 않는 함수에 의존하지 않아야 한다는 원칙이다.
## 5. 의존 역전 원칙
#### 상위 계층이 하위 계층에 의존하는 전통적인 의존 관계를 역전시킴으로써 상위 계층이 하위 계층의 구현으로부터 독립 될 수 있도록 설계하는 원칙입니다.
 
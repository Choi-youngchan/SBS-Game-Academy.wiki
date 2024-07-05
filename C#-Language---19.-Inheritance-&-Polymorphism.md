# 상속
#### 상위 클래스의 속성을 하위 클래스가 사용할 수 있도록 설정해주는 기능이다.
#### 상속 방법은 상속받는 클래스(자식 클래스)의 이름에 콜론 ( : ) 을 붙인 후 상속받을 클래스(부모 클래스)의 이름을 적으면 된다.
~~~
class 부모 클래스
{
 // 부모 클래스 속성
 // 부모 클래스 함수
}

class 자식 클래스 : 부모 클래스
{
  // 부모 클래스의 모든 상태와 행동이 전달
}
~~~
# 다형성
#### 여러 개의 서로 다른 객체가 동일한 기능을 서로 다른 방법으로 처리할 수 있는 작업입니다.
### 함수의 오버로딩
#### 같은 이름의 함수를 매개변수의 자료형과 매개변수의 수로 구분하여 여러 개를 선언할 수 있는 기능이다.
#### 함수의 오버로딩의 경우 함수의 매개 변수에 전달하는 인수의 형태를 보고 호출하므로, 반환형으로 함수의 오버로딩은 생성할 수 없다.
~~~
namespace Program
{
    internal class Program
    {
        static void Process(char x)
        {
            Console.WriteLine(x + "x(char) 의 값이 처리되었습니다.");
        }
        static void Process(int x)
        {
            Console.WriteLine(x + "x(int) 의 값이 처리되었습니다.");
        }
        static void Process(float x)
        {
            Console.WriteLine(x + "x(float) 의 값이 처리되었습니다.");
        }
        static void Process(string x)
        {
            Console.WriteLine(x + "x(string) 의 값이 처리되었습니다.");
        }
        static void Process(int x, int y)
        {
            Console.WriteLine(x + "x(int) 의 값이 처리되었습니다.");
            Console.WriteLine(y + "y(int) 의 값이 처리되었습니다.");
        }


        static void Main(string[] args)
            {
              Process(10);
              Process(3);
              Process(3.55f);
              Process("A");
              Process(1,5);
            }
        }
}
~~~

### 함수의 오버라이딩
#### 상위 클래스에 있는 함수를 하위 클래스에서 재정의하여 사용하는 기능이다.
#### 함수의 오버라이드는 상속관계에서만 이루어지며, 하위클래스에서 함수를 재정의할 때 상위클래스의 함수형태와 일치해야 한다.
### 가상 함수 
#### 상속하는 클래스 내에서 같은 형태의 함수로 재정의 될 수 있는 함수이다
#### 가상함수 실행시간에 상위 클래스에 대한 참조로 하위 클래스에 재정의 된 함수를 호출할 수 있으며, 접근지정자는 공개로 설정해야한다.
~~~
namespace Program
{
    public class Unit
    {
        protected int health;
        protected int attack;
        protected int defense;

        public Unit()
        {
            Console.WriteLine("Create Unit");
        }
        public void Skill()
        {
            Console.WriteLine("Unit Skill");
        }
        virtual public void Show() // 가상함수. virtual키워드를 사용
        {
            Console.WriteLine("Unit Information");
        }

    }
    public class Marine : Unit
    {
        public Marine()
        {
            health = 40;
            attack = 6;
            defense = 0;
            Console.WriteLine("Create Marine");
        }
        new public void Skill() // 함수의 오버라이딩을 통해 함수를 재정의
        {
            Console.WriteLine("Steam Pack");
        }
        override public void Show() // override키워드를 이용하여 재정의한 함수
        {
            Console.WriteLine("health : " + health);
            Console.WriteLine("attack : " + attack);
            Console.WriteLine("defense : " + defense);
        }
    }
    internal class Program
        {
            static void Main(string[] args)
            {   
                Unit marine = new Marine();
                marine.Show();
                marine.Skill();
            }
        }
}
~~~
Unit클래스를 통해서 Marine클래스의 객체를 인스턴스 하고 Show함수와 Skill함수를 호출해보았다.

함수의 오버라이딩을 통해 재정의한 Skill함수는 Unit클래스로 밖에 접근을 하지 못하기 때문에 Unit클래스의 SKill함수가 호출되고

가상함수로 재정의한 Show함수는 Marine클래스의 Show함수가 호출된다.
# 구조체 ( Struct )
#### 여러 개의 변수를 하나의 집합으로 구조화한 다음 하나의 객체를 생성하는 것이다.
#### 구조체를 선언하지 전에 구조체는 메모리 공간이 생성되지 않는다. 따라서 구조체 내부에 있는 데이터를 초기화할 수 없다.
~~~
namespace Program
{
        internal class Program
    {
        struct Unit
        {
            public char grade;
            private int health;
            private float attack;
        }
        static void Main(string[] args)
        {
            Unit unit = new Unit();
            unit.health = 100;

            Console.Write("Grade : " + unit.grade + " , " + "Health : " + unit.health);
        }
    }
}
~~~
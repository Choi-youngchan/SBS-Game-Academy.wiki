# 클래스
#### 사용자 정의 데이터 유형으로 속성과 함수가 포함되어 있으며, 클래스를 통해 객체를 생성하여 접근하고 사용할 수 있는 집합체이다.
#### 클래스의 경우 클래스내부에 있는 변수는 클래스의 메모리영역에 포함되지만, 정적 변수와 함수의 메모리는 클래스 영역에 포함되지 않는다.
#### 클래스를 생성할 때에는 class키워드를 통해 생성하며 객체를 생성할 때에는 new키워드와 생성자를 통해 생성한다.
~~~
public class GameObject
{
    private int x;
    private int y;
    private int z;

    private double weight;

    public void Information()
    {
        Console.WriteLine("x의 값 : " + x);
        Console.WriteLine("y의 값 : " + y);
        Console.WriteLine("z의 값 : " + z);
    }
        static void Main(string[] args)
        {
            GameObject obj = new GameObject();
            obj.Information();           
        }
    }
}
~~~
GameObject클래스를 생성하고 obj객체를 생성하고 Information함수를 호출해보았다.

x,y,z의 값을 초기화하지 않았기 때문에 0이라는 값이 출력된다.
## 생성자
#### 클래스의 인스턴스가 생성되는 시점에서 자동으로 호출되는 특수한 멤버함수이다.
#### 생성자의 경우 객체가 생성될 때 단 한번만 호출되며, 생성자는 반환형이 존재하기 때문에 호출되기 전에는 객체에 대한 메모리가 할당되지 않는다.
~~~
namespace Program
{
    internal class Program
    {
        public class GameObject
        {
            private int x;
            private int y;
            private int z;

            private double weight;

            public void Information()
            {
                Console.WriteLine("x의 값 : " + x);
                Console.WriteLine("y의 값 : " + y);
                Console.WriteLine("z의 값 : " + z);
            }
            public GameObject(int x, int y, int z)
            {
                this.x = x;
                this.y = y;
                this.z = z;
            }            
        }
        static void Main(string[] args)
        {
            GameObject obj = new GameObject(1,2,3);
            obj.Information();           
        }
    }
}
~~~
GameObject의 생성자를 만들어 x,y,z에 값을 넣어보았다. 생성자에서 매개변수의 이름이 x,y,z로 클래스에서 정의한 x,y,z와 모호성이

있기 때문에 자기 자신의 객체를 가리키는 포인터인 this를 사용해 모호성을 없앴다. 1,2,3이 출력되는 것을 볼 수 있다.

## 복사 생성자
#### 같은 객체를 복사하여 생성시킬 때 호출되는 생성자이다.
#### 복사 생성자를 정의하지 않고 객체를 복사하게 되면 기본 복사 생성자가 호출되기 때문에 얕은 복사로 객체가 복사된다.
### 얕은 복사
### 깊은 복사

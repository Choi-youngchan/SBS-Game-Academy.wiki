# 일반화 프로그래밍
#### 특정 데이터 타입에 의존하지 않고 모든 타입을 멤버 변수의 타입으로 설정할 수 있는 프로그래밍 기법이다.
#### 일반화 프로그래밍으로 일반화 클래스와 일반화 함수를 만들 수 있다.
~~~
namespace Program
{
    public class Vector<T>
    {
        private T[] array;
        public Vector()
        {
            array = new T[5];
        }
        public T Array
        {
            get { return array[0];  }
            set { array[0] = value; }
        }

    }
    internal class Program
    {
        public static void Debug<T>(T data)
        {
            Console.WriteLine("data 변수의 값 : " + data);
        }
        static void Main(string[] args)
        {
            Vector<float> vector1 = new Vector<float>();
            vector1.Array = 20.35f;

            Vector<int> vector2 = new Vector<int>();
            vector2.Array = 11;

            Vector<string> vector3 = new Vector<string>();
            vector3.Array = "Array";
            
            Console.WriteLine(vector1.Array);
            Console.WriteLine(vector2.Array);
            Console.WriteLine(vector3.Array);

            Debug(vector1.Array);
            Debug(vector2.Array);
            Debug(vector3.Array);
        }
    }
}
~~~
일반화 프로그래밍으로 만든 일반화 클래스와 함수의 예시이다.
Vector 클래스를 만들고, 생성자를 통해 인스턴스하면 크기6의 배열을 생성하고 0번째 인덱스에 각각 다른 자료형의 데이터를 넣고 출력해보았다.
~~~


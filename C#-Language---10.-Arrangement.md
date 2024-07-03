# 배열
#### 같은 자료형의 변수들로 이루어진 유한 집합이다.
#### 배열의 경우 첫 번째 원소(index)는 0부터 시작한다.
~~~
int [] array = new int[5];

array[0] = 10;
array[1] = 20;
array[2] = 30;
array[3] = 40;
array[4] = 50;

for (int i = 0; i < array.length; i++)
{
    console.writeline(array[i]);
}
~~~
#### 배열의 크기는 생략할 수 있으며, 초기화 목록에서 설정한 요소에 따라 배열의 크기가 결정된다.
~~~
int[] list = new int[] { 1, 2, 3, 4, 5 };

for (int i = 0; i < list.Length; i++)
{
    Console.Writeline(list[i]);
}
~~~
위와 같은 경우 배열의 크기는 5이다.
## 배열과 for문을 이용한 최솟값, 최댓값 구하기
~~~
int[] array = new int[5]
{7, 5, 2, 3, 1};

int max = array[0];
int min = array[0];

for (int i = 0; i < array.Length; i++)
{
    if (array[i] > max)
    {
        max = array[i];
    }

    if (array[i] < min)
    {
        min = array[i];
    }
}
Console.WriteLine("max 변수의 값" + max);
Console.WriteLine("min 변수의 값" + min);
~~~
max와 min을 배열의 0번째 인덱스값으로 설정한 후 for문을 이용해 다음인덱스와 값을 비교하여
 큰값 또는 작은값으로 max,min을 갱신하여 배열의 최댓값과 최솟값을 구할 수 있다.
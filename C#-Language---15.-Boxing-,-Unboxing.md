# 박싱과 언박싱
#### 박싱은 값 형식을 참조 형식으로 변환하는 과정을 의미하며, 언박싱은 참조 형식을 값 형식으로 변환하는 과정입니다.
#### 참조형식인 object는 모든형식의 부모객체라고 할 수 있다. 따라서 모든 형식이 object로 변환이 가능하고(박싱)
#### object형식에서 원래의 형식으로 복귀시킬 수 있다.(언박싱) 
~~~
int attack = 10;

object box = attack;

Console.WriteLine("box의 값 :" + box);

int result = (int)box;

Console.WriteLine("result의 값 :" + result);
~~~
int타입의 attack변수를 object타입의 box로 박싱하고, 다시 object타입의 box를 int타입의 result로 언박싱하여 출력해보았다.
~~~
object[] dataList = new object[3];

dataList[0] = 10;      // Attack
dataList[1] = "Marine"; // Name
dataList[2] = 55.5f;   // Health

Information(dataList);
~~~
크기가 3인 object타입의 배열인 dataList 만들고 각 인덱스에 int,string,float타입의 값을 넣어보았다.
#### 사용하기에 편리한 박싱과 언박싱은 메모리상으로는 비효율적이다. 대게 박싱은 20배, 언박싱은 4배의 시간을 소요한다.

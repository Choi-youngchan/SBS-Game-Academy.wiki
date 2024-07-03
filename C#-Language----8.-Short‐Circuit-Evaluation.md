## 단락 평가 ( Short-Circuit Evaluation )
#### 첫 번째 값만으로 결과가 확실할 때 두 번째 값은 확인하지 않고 실행하는 방법이다.
~~~
int z = 0;

if( 10!=10 && ++z == z)
{
    Console.WriteLine("Short-Circuit");
}
Console.WriteLine(z);
~~~
if문의 조건식 중 10 != 10 이 거짓이기 때문에 ++z == z 는 실행되지 않는다.

따라서 z의 값을 출력해보면 전위증가를 하지않은 0이 출력되는 것을 알 수 있다.

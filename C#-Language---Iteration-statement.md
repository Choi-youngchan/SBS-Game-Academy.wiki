# 반복문
#### 프로그램 내에서 특정한 작업을 반복적으로 수행하는 명령문이다.
반복문에서는 증감연산자가 자주 사용되기 때문에 증감연산자에 대한 설명을 간략히 덧붙인다.
## 증감 연산자
#### 피연산자를 하나씩 증가시키거나 감소시킬 때 사용하는 연산자이다.
전위 증감 연산자는 변수의 값을 증감시킨 후에 연산을 수행하고,
후위 증감 연산자는 연산을 수행한 다음 변수의 값을 증감시킨다.

~~~
// 전위 증감연산자 예시
int x = 0;
int result = ++x;
Console.WriteLine(result);
~~~
x 변수를 증가시킨 후 연산이 수행되기 때문에 1이라는 값이 출력된다.
~~~
// 후위 증감연산자 예시
int attack = 10;
int damage = 0;

damage = attack++;
Console.WriteLine("후위 증가한 damage 변수의 값 : " + damage);

damage = attack--;
Console.WriteLine("후위 감소한 damage 변수의 값 : " + damage);

damage = attack;
Console.WriteLine(damage);
~~~
damage = attack++;에서는 damage = attack(10) 이라는 연산을 수행한 후에 attack의 값이 증가(10 + 1)하기 때문에 

damage의 값을 출력하면 10이 출력된다.

damage = attack--;에서는 damage = attack(이전에 증가한 attack의 값(11)) 이라는 연산을 수행한 후에 attack의 값이 감소하기 때문에 

damage의 값을 출력하면 11이 출력된다.

그리고 다시 damage = attack; 으로 설정한 후 출력을 해보면 감소한 attack의 값10이 출력되는 것을 알 수 있다.
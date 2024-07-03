## 관계 연산자
#### 두 피연산자 사이의 관계를 평가하는 연산자이다.
#### 관계 연산자는 조건이 맞을 때 1(True) 이라는 값을 반환하며, 조건이 틀릴 때 0(False)이라는 값으로 반환한다.
~~~
bool result1 = 10 > 5;  // ' > '왼쪽이 오른쪽보다 크면 True/아니면 False
bool result2 = 10 < 5;  // ' < '왼쪽이 오른쪽보다 작으면 True/아니면 False
bool result3 = 10 == 5; // ' == '왼쪽과 오른쪽이 같으면 True/아니면 False
bool result4 = 10 != 5; // ' != '왼쪽과 오른쪽이 같지 않다면 True/아니면 False
bool result5 = 10 >= 5; // ' >= ' 왼쪽이 오른쪽보다 크거나 같으면 True/아니면 False
bool result6 = 10 <= 5; // ' <= ' 왼쪽이 오른쪽보다 작거나 같으면 True/아니면 False
~~~
## 논리 연산자
#### 두 조건을 비교하는 연산자이다.
#### && , || , ! 3가지가 있다.
#### 1. &&연산자 
왼쪽 조건과 오른쪽 조건이 모두 참인 경우 1(True)를 반환하고 아닐 경우 0(False)를 반환한다.
~~~
int A = 10;
int B = 50;
bool C = (A < 20 && B <= 100);
Console.WriteLine(C);
~~~
&&연산자를 기준으로 왼쪽과 오른쪽 조건이 모두 참이므로 True가 출력된다.

#### 2. || 연산자
왼쪽 조건과 오른쪽 조건 중 하나라도 참일 경우 1(True)를 반환하고 아니면 0(False)를 반환한다.
~~~
int A = 5;
int B = 99;
bool C = (A > 30 || B >= 100);
Console.WriteLine(C);
~~~
||연산자를 기준으로 왼쪽 조건과 오른쪽 조건이 모두 거짓이므로 False가 출력된다.
#### 3. ! 연산자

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
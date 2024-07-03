# 자료형 변환
#### 서로 다른 자료형을 가지고 있는 변수끼리 연산이 이루어 질 때 기존에 지정했던 자료형을 다른 자료형을 변환하는 과정이다.
## 암묵적 형변환
#### 서로 다른 자료형으로 연산이 이루어 질 때 자료형의 크기가 큰 자료형으로 변환되는 과정이다.
#### 표현 범위가 작은 데이터에 표현 범위가 큰 데이터를 저장하게 되면 암묵적으로 데이터 손실이 발생할 수 있다.
~~~
ex)
int integer = 10;
float z = 6.5f
Console.WriteLine(integer + z);
~~~
#### 정수형에서 실수형으로 암묵적 형변환은 가능하지만, 실수형에서 정수형으로 암묵적 자료형 변환은 불가능하다.
~~~
ex)
float fat = 5.75f;
int weight = fat;
~~~
## 명시적 형변환
#### 연산이 이루어지기 전에 사용자가 직접 자료형을 변환하는 과정이다.
~~~
int armor = 3;
int health = 10;

float rate = health / armor;
Console.WriteLine(rate);
~~~
나누기연산에서 정수와 정수끼리 나누면 정수값이 나오기 때문에 3이 되고, 실수형 자료형 float에서는 3.00f가 나온다.
~~~
int armor = 3;
int health = 10;

float rate = (float) health / armor;

Console.WriteLine(rate);
~~~
명시적 형변환이후에는 암묵적 형변환도 이루어지기 때문에 결과값은 3.3333333이 나온다.
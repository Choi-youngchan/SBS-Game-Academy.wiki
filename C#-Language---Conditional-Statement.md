# 조건문
#### 어떤 조건이 주어질 때 해당 조건에 따라 동작을 수행하도록 실행하는 명령문이다.
---
## if문
#### 어떤 특정한 조건을 비교하여 조건이 맞다면 실행되는 명령문이다.
~~~
int health = 100;
int damage = 150;
if(health - damage <= 0)
{
  Console.WriteLine("The object has been destroyed");
}
~~~
if문의 조건을 충족시키므로 "The object has been destroyed"가 출력된다.
## else if문
#### else if문은 if문의 조건이 틀릴 때 else if문의 조건이 맞다면 실행되는 명령문이다.
~~~
int health = 100;
int damage = 50;
if(health - damage <= 0)
{
  Console.WriteLine("The object has been destroyed");
}
else if(health - damage > 0)
{
  Console.WriteLine("Not enough damage");
}
~~~
if문의 조건이 틀리고 else if문의 조건이 맞으므로 "Not enough damage"가 출력된다. 
## else문
#### if문과 else if문의 조건이 다 틀리면 실행되는 명령문이다.
#### if문에 연결된 모든 조건문의 조건이 맞을 때에는 가장 위에 있는 조건문만 실행된다.
~~~
int mineral = 400;
if(mineral == 500)
{
  Console.WriteLine("Can Build Bunker");
}
else if(mineral <= 0)
{
  Console.WriteLine("Don't Have Minerals");
}
else if(mineral >= 9999)
{
  Console.WriteLine("Minerals Limited");
}
else
{
  Console.WriteLine("Have Minerals");
} 
~~~
if문과 else if문의 조건을 모두 틀렸기 때문에 else문이 실행되어 "Have Minerals"가 출력된다.
## Switch문
#### 어떤 결과에 따라 그 결과부터 실행되는 명령문이다.
#### switch문의 경우 조건에 해당하는 값에 따라 조건의 위치로 이동한다.
내가 어떠한 개체의 상태를 나타내고 싶을 때 다음과 같이 코드를 생성해보았다.
~~~
int state = 1;

switch(state)
{
    case 0 : Console.WriteLine("IDLE");
        break;
    case 1 : Console.WriteLine("MOVE");
        break;
    case 2 : Console.WriteLine("ATTACK");
        break;
    case 3 : Console.WriteLine("DIE");
        break;
    default : Console.WriteLine("ERROR");
        break;
}
~~~
state 변수를 1로 설정하였기 때문에 case 1 에있는 MOVE가 출력된다.

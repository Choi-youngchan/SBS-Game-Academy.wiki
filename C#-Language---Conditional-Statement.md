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
int mineral = 0;
if(mineral == 0)
{
}
~~~
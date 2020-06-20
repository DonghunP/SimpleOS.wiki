함수 포인터는 고객의 수정 방향이 주는 전체 코드 영향을 최소화 할 때 Window 프로그래밍이 자주 사용하는 방법이다.
예를들어 고객이 아래의 Sum의 기능에서 인자의 절대값을 이용해 합을 구하고 싶다고 하자. Sum을 수정할 것인가? 아니. 고객이 스스로 함수를 만들게 한다.
```c
int Sum(int a, int b)
{
    return a + b;
}

int main()
{
    int s = Sum(3, 5);
    return 0;
}

```
방법은 다음과 같다. Sum 함수의 ap_modify 함수 포인터는 언제나 유동성을 띄고 있다. 고객이 원하는 기능에 맞춰 인자에 적용한다. 여기서 고객이 직접 ModifyData 함수를 만들게 한다. 그리고 Sum 함수의 인자에 함수의 주소를 대입한다.
```c
void ModifyData(int* p)
{
    if (*p < 0) *p *= -1;
}

int Sum(int a, int b, void (*ap_modify)(int* p))
{
    ap_modify(&a);  //
    ap_modify(&b);  //
    return a + b;
}

int main()
{
    int s = Sum(3, 5, ModifyData);
    return 0;
}
```
위의 방법은 **Window 프로그래밍**에서 자주 등장하니 기억하도록 하자

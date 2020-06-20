## 1. 구조체를 이용해 함수 인자를 받는 방법
아래와 같은 경우를 생각해보자. 고객이 Add의 기능을 인자 3개로 바꾸고 싶어한다. 아래와 같은 구조라면, main문과 Add를 모두 수정해야 한다.
```c
int Add(int a, int b)
{
    return a + b;
}

int main()
{
    int s = Add(a, b);
    int s = Add(a, b);

    int s = Add(a, b, c); //?
    int s = Add(a, b, c); //?
    int s = Add(a, b, c); //?
}
```  
하지만, 아래와 같이 함수가 구조체를 받는 형태로 바꾼다면, 인자가 바뀌는 형태에 조금 더 유동적으로 대처할 수 있다.
```c
struct MyParam
{
    int size;
    int a, b, c;
};

int main()
{
    MyParam data = { 5, 4, 1 };
    int s = Sum(MyParam);
}
```
만약 고객이 인자를 한개 더 추가 하고 싶어한다면, 기존의 자료 구조형은 그대로 둔체, 새로운 자료형을 하나 더 만든다. 그리고 사이즈(Size) 변수를 하나 더 둔체, 3개라면 기존의 함수 기능을 4개라면 바뀐 함수 기능을 수행하도록 If문을 둔다.
```c
struct MyParam
{
    int size;
    int a, b, c;
};

struct MyParamEx
{
    int size;
    int a, b, c, d;
};

int Sum(MyParam* a_data)
{
    if (*(int*)a_data == sizeof(MyParam)) {
        /* 기존에 인자가 3개였을 때 함수 기능 영역 */
    }
    else {
        MyParamEx* p_ex = (MyParamEx*)a_data;
        /* 인자가 4개였을 때 함수 기능을 구현한 영역 */
    }
    return result;
}

int main()
{
    MyParamEx data_ex = { 5, 4, 1, 6 };
    int s = Sum((MyParam*)&data_ex);
}
```

위의 방법은 앞으로 **Window 데스크톱 프로그래밍**에서 함수가 확장되는 방식을 이해하는데 도움이 된다. 물론 위의 방법은 자료형이 계속 추가될 수록 If문이 늘어난다는 점에서 최적의 방법은 아니다.


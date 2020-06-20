앞에서 배웠던 것을 종합해 보자. 함수인자로 구조체를 받는 방법은 함수 코드의 수정을 최소화 한다는 점에서 이점이 있었고, 함수 포인터는 기능을 고객이 추가한다는 점에서 Kernel 코드의 변경을 최소화 할 수 있었다. 
  
아래의 코드를 보자. Sum 함수는 MyData 구조체를 인자로 받음으로써, 함수 변경을 최소화 하였다.  
또한, 구조체 안에 함수 포인터를 아예 추가하였다.
```c
#define CALLBACK __stdcall
#define WINAPI __stdcall 

void CALLBACK ModifyData(int* p)    //__cdecl
{
   if (*p < 0) *p *= -1;
}

struct MyData
{
    int a;
    int b;
    void (*ap_modify)(int* p);
};

int Sum(MyData* ap_data)
{
    ap_data->ap_modify(&ap_data->a);  
    ap_data->ap_modify(&ap_data->b);
    return ap_data->a + ap_data->a;
}

int main()
{
    MyData data;
    data.a = 5;
    data.b = -2;
    data.ap_modify = ModifyData;
    int s = Sum(&data);

    return 0;
}
```
위의 방식은 kernel이 필요로 하는 최소인자를 제공하되(위의 예에서는 a와 b), 기능은 고객이 직접 구현하게 한다는 점에서 **Window 프로그래밍**에서 자주 등장하는 방법이니 기억하도록 하자.  
참고로, ModifyData 함수에 **CALLBACK** 이 붙은 이유는 Kernel영역으로 갔다온 뒤에 사용자 영역에서 호출되는 함수이기 때문에 윈도우 프로그래밍이 일반 함수와 구분하기 위하여 표기를 하는 방법이다.
```c
static volatile uint32_t TimingDelay;

void SysTick_Handler(void)
{
    TimingDelay_Decrement();
}

void TimingDelay_Decrement(void)
{
  if (TimingDelay != 0x00)
  { 
    TimingDelay--;
  }
}

void Delay(__IO uint32_t nTime)
{ 
  TimingDelay = nTime;

  while(TimingDelay != 0);
}

/* e.g. 
int main()
{
    Delay(1000);
}
*/
```
  
구현을 잘보자. **SysTick_Config**(SysTick Configuration 글 참조)를 통해 1ms 마다 **SysTick_Handler**함수가 호출되게 한다.  
  
이때 **SysTick_Handler**는 **TimingDelay_Decrement** 함수를 계속 호출한다.  
  
**TimingDelay_Decrement**함수는 volatile 변수인 **TimingDelay**를 계속 감소시키는 것을 볼 수 있는데,  
  
실제 예제에서는 **TimingDelay_Decrement** 함수가 아닌 **Delay**(e.g. Delay(1000) : 1초 Delay) 함수를 사용한다.  
  
왜 굳이 **TimingDelay_Decrement** 함수를 직접 사용하지 않고, 3개 함수(**SysTick_Handler**, **TimingDelay_Decrement**, **Delay**)씩이나 등장해야 했을까.
  
---

이유는 다음과 같다. **SysTick_Handler**는 **Vector Table**에 정의된 함수이고, 인터럽트가 일어날 때 마다 호출될 수 밖에 없다.  
  
여기서 아래와 같이 코드를 구성한다면,  **nTime** 인자가 감소할 수 있을까... 감소는 커녕 지연(Delay)을 구현한 것이 아니다.  
  
인자 nTime은 매번 새로 갱신되어 감소하지 않는다.  
  
```c
//[Caution] error code

void TimingDelay_Decrement(__IO uint32_t nTime);

void SysTick_Handler(void)
{
    TimingDelay_Decrement(1000);
}

void TimingDelay_Decrement(__IO uint32_t nTime)
{
  if (nTime!= 0x00)
  { 
    nTime--;
  }
}
```
  
따라서, 하는 수 없이 **호출자**(**SysTick_Handler**)에서 **감소자 함수**(**TimingDelay_Decrement**)를 계속 호출.  
   
**사용자 함수**(**Delay**)에서 **volatile 변수**(**TimingDelay**) **설정**구조로 갈 수 밖에 없는 것이다. 
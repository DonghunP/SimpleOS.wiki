## Exception Priority-Based 동작 4가지    
### Pre-emption   
- 현재의 exception priority 보다 더 높은 priority를 가진 exception이 새롭게 발생할 경우.
- **pended interrupt**가 active ISR이나 thread보다 높은 priority를 가졌을 경우, 한 ISR이 다른 것을 pre-empts하며 interrupt는 nested 된다.  
- exception에 진입할 때 processor는 자동으로 processor 상태를 stack에 저장한다.  
- processor 상태가 저장되는 것은 System bus와 DCode bus를 통해 수행된다.  
- 이와 동시에 병렬로 interrupt에 해당하는 vector를 fetch해 온다.  
- vector fetch는 Vector Table Offset Register(VTOR)에 따라 저장된 vector table의 위치에 따라 System bus 혹은 ICode bus를 통해 수행된다.
  
### Tail-Chaining
- (생략)  
    
### Return  
- stacked ISR이나 Thread Mode보다 더 높은 priority를 가진 pending exception이 없으면, processor는 stack을 pop 하고, return 수행.
- ISR 종료 시점에 자동으로 processor 상태가 복구되는데, 이 과정에서 더 높은 priority를 가진 ISR이 새롭게 발생하면, 복구 과정을 생략하고   
  tail-chaining 처럼 새로운 ISR로 control을 넘기게 된다.  
  
### Late-arriving
- (생략)  

NVIC는 software-assigned priority levels을 지원한다. 0 ~ 255까지 우선순위 값을 지정할 수 있다. 하지만, 소프트웨어에 의한 우선순위 지정은 **Reset**, **NMI**(Non maskable Interrupt), **HardFault**에는 영향을 미치지 못한다. 

매우 많은 우선순위를 갖게되면 priority control이 매우 복잡해질 수 있다. 그래서 NVIC는 **priority grouping**을 지원한다.  
Application Interrupt and Reset Control Register(**SCB_AIRCR**)에 있는 PRIGROUP field를 사용해서 모든 PRI_N을  
**pre-emption priority field**와 **sub priority field**로 나누어서 사용할 수 있도록 한다.  
 pre-emption priority group을 group priority로서 사용하는 것이다.  
  
```c
void NVIC_SetPriority(IRQn_Type IRQn, uint32_t priority)
{
  if(IRQn < 0) {
    SCB->SHP[((uint32_t)(IRQn) & 0xF)-4] = ((priority << (8 - __NVIC_PRIO_BITS)) & 0xff); } /* set Priority for Cortex-M3 System Interrupts */
  else {
    NVIC->IP[(uint32_t)(IRQn)] = ((priority << (8 - __NVIC_PRIO_BITS)) & 0xff);    }        /* set Priority for device specific Interrupts      */
}
```

  

```c
#define NVIC_VectTab_RAM             ((uint32_t)0x20000000)
#define NVIC_VectTab_FLASH           ((uint32_t)0x08000000)

void NVIC_Configuration(void)
{ 
    NVIC_InitTypeDef NVIC_InitStructure;

    /* Set the Vector Table base location at 0x08000000 */ 
    NVIC_SetVectorTable(NVIC_VectTab_FLASH, 0x0);   

    /* Configure one bit for preemption priority */
    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_0);

    /* Enable the EXTI0 Interrupt */
    NVIC_InitStructure.NVIC_IRQChannel = EXTI0_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    /* Enable the EXTI1 Interrupt */
    NVIC_InitStructure.NVIC_IRQChannel = EXTI1_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
}
```
Vector Table의 위치를 Flash로 할 것인지, Ram으로 할 것인지 결정할 수 있다.   
결정하게 되면, System Control Block(SCB)에 VTOR(Vector Table Offset Register)에 주소를 저장하게 된다. 
```c

void NVIC_SetVectorTable(uint32_t NVIC_VectTab, uint32_t Offset)
{ 
  SCB->VTOR = NVIC_VectTab | (Offset & (uint32_t)0x1FFFFF80);
}
```
  

```c
void NVIC_PriorityGroupConfig(uint32_t NVIC_PriorityGroup)
{
  /* Set the PRIGROUP[10:8] bits according to NVIC_PriorityGroup value */
  SCB->AIRCR = AIRCR_VECTKEY_MASK | NVIC_PriorityGroup;
}
```
  
```c
void NVIC_Init(NVIC_InitTypeDef* NVIC_InitStruct)
{
  uint32_t tmppriority = 0x00, tmppre = 0x00, tmpsub = 0x0F;
  
  if (NVIC_InitStruct->NVIC_IRQChannelCmd != DISABLE)
  {
    /* Compute the Corresponding IRQ Priority --------------------------------*/    
    tmppriority = (0x700 - ((SCB->AIRCR) & (uint32_t)0x700))>> 0x08;
    tmppre = (0x4 - tmppriority);
    tmpsub = tmpsub >> tmppriority;

    tmppriority = (uint32_t)NVIC_InitStruct->NVIC_IRQChannelPreemptionPriority << tmppre;
    tmppriority |=  NVIC_InitStruct->NVIC_IRQChannelSubPriority & tmpsub;
    tmppriority = tmppriority << 0x04;
        
    NVIC->IP[NVIC_InitStruct->NVIC_IRQChannel] = tmppriority;
    
    /* Enable the Selected IRQ Channels --------------------------------------*/
    NVIC->ISER[NVIC_InitStruct->NVIC_IRQChannel >> 0x05] =
      (uint32_t)0x01 << (NVIC_InitStruct->NVIC_IRQChannel & (uint8_t)0x1F);
  }
  else
  {
    /* Disable the Selected IRQ Channels -------------------------------------*/
    NVIC->ICER[NVIC_InitStruct->NVIC_IRQChannel >> 0x05] =
      (uint32_t)0x01 << (NVIC_InitStruct->NVIC_IRQChannel & (uint8_t)0x1F);
  }
}
```


  
[Reference]  
PM0056, Cortex-M3 programming manual  
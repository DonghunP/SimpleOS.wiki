**컴파일 타임 Binding**  
: 컴파일러가 컴파일 시간에 프로그램이 적재될 절대적 주소를 생성( translation of logical addresses to physical addresses at the time of compilation). 메모리에 어떤 프로그램이 올라갈지 미리 알고 있는 임베디드 환경에서 사용한다.
  
**로드 타임 Binding**  
: 로드 시간에(운영체제가 NVM에서 프로그램을 메모리에 적재) 프로그램이 적재될 메모리 상대 주소를 생성. Relocating Loader가 프로그램 절대주소에서 Offset을 더한다.  
(미리 로드하는 것은 오버헤드가 너무 크다)  
  
**런타임 Binding**  
: 모던 멀티프로세서 프로그래밍은 실행 시간에 프로그램이 적재될 메모리 상대 주소를 정한다 예를 들어 각 프로세스마다 분리된 파티션(Partition)을 사용한다. 주로, MMU(하드웨어)가 주소를 변환시킨다.  
이때 프로세스가 다른 프로세스 영역을 침범하면 CPU에 의해서 **Memory Protection Fault 인터럽트**가 발생한다. 

[https://stackoverflow.com/questions/35729139/difference-between-compile-time-load-time-and-execution-time]

```c
int sem_init( sem_t * sem,        // 초기화 해야할 세마포어
 	      int pshared,        // 프로세스간 공유여부를 설정하는 값
 	      unsigned value);    // 최적화된 세마포어에 할당하는 값


int pthread_create(pthread_t *thread,               // 스레드 식별자
                   const pthread_attr_t *attr,      // 스레드 특성 지정
                   void *(*start_routine)(void *),  // 스레드 함수(함수 포인터)
                   void *arg);                      // 스레드 함수에 넘겨질 매개변수


int pthread_join(pthread_t thread,                  // 끝나길 기다리려는 스레드 명시
                 void **value_ptr);                 // 반환 값에 대한 포인터
```

```c
void *foo(FooBar* obj){
    for(int i=0; i<obj->n; i++)
    {
        sem_wait(&obj->bar);  // (1) bar 방문을 먼저 연다
        printFoo();
        sem_post(&obj->foo);  // (2) 방을 열 권한을 foo 에게 넘겨준다.
    }
}

void *bar(FooBar* obj){
    for(int i=0; i<obj->n; i++)
    {
        sem_wait(&obj->foo);
        printBar();
        sem_post(&obj->bar);
    }
}

```


```c
#include <pthread.h>
#include <semaphore.h>
typedef struct{
    int n;
    sem_t foo;
    sem_t bar;
} FooBar;

/* 초기 몇개 방을 만들건지 sem_init으로 결정 */
FooBar* fooBarCreate(int n){
    FooBar* obj = (FooBar *)malloc(sizeof(FooBar));
    obj->n = n;
    sem_init(&obj->foo, 0, 0);
    sem_init(&obj->bar, 0, 1);  // 방 열 권환을 bar에게 먼저 준다.
    return obj;
}

int main(){
    int n;
    scanf("%d",&n);
    FooBar* obj=fooBarCreate(n);     // 구조체 포인터 생성
    pthread_t a,b;
    pthread_create(&a,NULL,foo,obj); // 생성한 객체 obj가 스레드 함수의 매개변수로 넘겨진다.
    pthread_create(&b,NULL,bar,obj); 
    pthread_join(a,NULL);
    pthread_join(b,NULL);
    return 0;
}
```

**[Reference]**  
https://leetcode.com/problems/print-foobar-alternately/  
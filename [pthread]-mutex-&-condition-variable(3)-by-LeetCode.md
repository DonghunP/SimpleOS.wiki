### 3개의 스레드를 동기화 하는 방법  
  
```c
typedef enum Status_s {
    ZERO, ODD, EVEN 
} Status;

typedef struct {
    int n;
    Status s;
    pthread_mutex_t m;        // mutex
    pthread_condattr_t az;    // 조건 변수 특성. 없어도 된다.
    pthread_condattr_t ae;
    pthread_condattr_t ao;
    pthread_cond_t cz;        // 조건 변수
    pthread_cond_t ce;
    pthread_cond_t co;    
} ZeroEvenOdd;

ZeroEvenOdd* zeroEvenOddCreate(int n) {
    ZeroEvenOdd* obj = (ZeroEvenOdd*) malloc(sizeof(ZeroEvenOdd));
    obj->n = n;
    obj->s = ZERO;                       //시작하고자 하는 스레드의 상태
    pthread_mutex_init(&obj->m, NULL);   // mutex 및 조건변수 초기화
    pthread_cond_init(&obj->cz, NULL);
    pthread_cond_init(&obj->ce, NULL);
    pthread_cond_init(&obj->co, NULL);    
    return obj;
}

// You may call global function `void printNumber(int x)`
// to output "x", where x is an integer.

void zero(ZeroEvenOdd* obj) {
    int i;
    pthread_mutex_lock(&obj->m);
    for(i=0; i<obj->n; i++)
    {
        while(obj->s != ZERO)        // ★스레드는 자기의 상태(?) 가 아닐 경우 기다린다. 
            pthread_cond_wait(&obj->cz, &obj->m);
        
        printNumber(0);              // ★ 해당 부분에서 분기 조건을 잘 만들면 다중 스레드의 동기화가 가능하다.         
        obj->s = i%2 ? EVEN : ODD;   // ★해당 부분에서 (상태와 시그널)을 분기하고자 하는 곳으로 바꿔준다.
        pthread_cond_signal(i % 2 ? &obj->ce : &obj->co); 
    }
    pthread_mutex_unlock(&obj->m);
}

void odd(ZeroEvenOdd* obj) {
    int i;
    pthread_mutex_lock(&obj->m);
    for(i = 1; i<=obj->n; i+=2)
    {
        while(obj->s != ODD)
            pthread_cond_wait(&obj->co, &obj->m);
        
        printNumber(i);
        obj->s = ZERO;		       // 주의
        pthread_cond_signal(&obj->cz); // 주의
    }
    pthread_mutex_unlock(&obj->m);
}

void even(ZeroEvenOdd* obj) {
    int i;
    pthread_mutex_lock(&obj->m);
    for(i = 2; i<=obj->n; i+=2)
    {
        while(obj->s != EVEN)
            pthread_cond_wait(&obj->ce, &obj->m);
        
        printNumber(i);
        obj->s = ZERO;                 // 주의
        pthread_cond_signal(&obj->cz); // 주의        
    }
    pthread_mutex_unlock(&obj->m);
}

void zeroEvenOddFree(ZeroEvenOdd* obj) {
    pthread_mutex_destroy(&obj->m);
    pthread_cond_destroy(&obj->cz);
    pthread_cond_destroy(&obj->ce);
    pthread_cond_destroy(&obj->co);    
}
```


**[Reference]**    
https://leetcode.com/problems/print-zero-even-odd/
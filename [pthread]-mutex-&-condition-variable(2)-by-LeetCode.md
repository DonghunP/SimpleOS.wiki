Lock과 조건변수(Cond)를 지역변수로 두었을 때가 전역변수로 두었을 때 보다 훨씬 빨랐다.  
왜일까??
  

```c
//Runtime : 16 ms, Memory : 7.1 MB

typedef struct {
    int n;
    int ready;
    pthread_mutex_t lock;
    pthread_cond_t  cond;
} FooBar;

FooBar* fooBarCreate(int n) {
    FooBar* obj = (FooBar*) malloc(sizeof(FooBar));
    obj->n = n;
    obj->ready = 0;
    pthread_mutex_init(&obj->lock, NULL);
    pthread_cond_init(&obj->cond, NULL);    
    return obj;
}

void foo(FooBar* obj) {
    
    for (int i = 0; i < obj->n; i++) {
        pthread_mutex_lock(&obj->lock);
        while(obj->ready == 1)
          pthread_cond_wait(&obj->cond, &obj->lock);
        
        printFoo();
        
        obj->ready = 1;
        pthread_cond_signal(&obj->cond);
        pthread_mutex_unlock(&obj->lock);
    }
}

void bar(FooBar* obj) {
    
    for (int i = 0; i < obj->n; i++) {
        pthread_mutex_lock(&obj->lock);
        while(obj->ready == 0)
            pthread_cond_wait(&obj->cond, &obj->lock);
        
        printBar();
        
        obj->ready = 0;
        pthread_cond_signal(&obj->cond);
        pthread_mutex_unlock(&obj->lock);
    }
}

void fooBarFree(FooBar* obj) {
    pthread_mutex_destroy(&obj->lock);
}
```

```c
//Runtime : 396 ms, Memory : 7.1 MB

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
int ready = 0;

typedef struct {
    int n;
    int ready;
    pthread_mutex_t _lock;
    pthread_cond_t  _cond;
} FooBar;

FooBar* fooBarCreate(int n) {
    FooBar* obj = (FooBar*) malloc(sizeof(FooBar));
    obj->n = n;
    return obj;
}

void foo(FooBar* obj) {
    
    for (int i = 0; i < obj->n; i++) {
        pthread_mutex_lock(&lock);
        while(ready == 1)
          pthread_cond_wait(&cond, &lock);
        
        printFoo();
        
        ready = 1;
        pthread_cond_signal(&cond);
        pthread_mutex_unlock(&lock);
    }
}

void bar(FooBar* obj) {
    
    for (int i = 0; i < obj->n; i++) {
        pthread_mutex_lock(&lock);
        while(ready == 0)
            pthread_cond_wait(&cond, &lock);
        
        printBar();
        
        ready = 0;
        pthread_cond_signal(&cond);
        pthread_mutex_unlock(&lock);
    }
}

void fooBarFree(FooBar* obj) {
    
}
```

[Reference]  
https://leetcode.com/problems/print-foobar-alternately/
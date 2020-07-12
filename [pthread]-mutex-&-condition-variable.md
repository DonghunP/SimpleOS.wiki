**pthread API 함수**
```c
int pthread_mutex_init(pthread_mutex_t *mutex,
                       const pthread_mutexattr_t *attr);

int pthread_mutex_lock(pthread_mutex_t *mutex);           // Lock을 얻어 임계영역에 진입
int pthread_mutex_unlock(pthread_mutex_t *mutex);         // Lock을 획득한 스레드만이 Unlock을 호출해야 한다.

int pthread_mutex_destroy(pthread_mutex_t *mutex);
```

---

**pthread Lock 초기화 방법**
```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;  // 정적 방법

int rc = pthread_mutex_init(&lock, NULL);          // 동적 방법
assert(rc == 0);

```
  
**권장하는 사용방법**  
```c
void Pthread_mutex_lock(pthread_mutex_t *mutex){
    int rc = pthread_mutex_init(mutex, NULL);
    assert(rc == 0);
}
```  
  
**Lock 관련 다른 함수**
```c
int pthread_mutex_trylock(pthread_mutex_t *mutex);   // 락이 이미 사용중이라면, 실패코드 발생
int pthread_mutex_timedlock(pthread_mutex_t *mutex,  // trylock + 타임아웃 포함
                            const struct timespec *abs_timeout)
// [사견] Lock을 획득하지 못하면, 기다리는게 일반적이므로 실패 코드를 반환하는 위의 두 함수는 
// 많이 사용하지 않을 듯하다. 하지만, 교착상태는 피하기 위해서 timedlock은 사용할 수도 있다.
```
---
  
**컨디션 변수**
```c
int pthread_cond_wait(pthread_cond_t *cond,    // 호출 스레드를 수면(Sleep)상태로 만들고, 키 반납. 다른 스레드로부터 시그널 대기
                     pthread_mutex_t *mutex);  // (시그널을 받으면) 리턴 직전에 Lock을 다시 획득.
int pthread_cond_signal(pthread_cond_t *cond); 

//e.g.
/* thread 1 */
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER; // Lock과 Cond 변수 초기화
pthread_cond_t  cond = PTHREAD_COND_INITIALIZER;

Pthread_mutex_lock(&lock);
while(ready == 0)                                 // ready변수가 0이라면, 
    Pthread_cond_wait(&cond, &lock);              // 호출 스레드를 sleep 상태로 만든다. 시그널 대기.
Pthread_mutex_unlock(&lock);

/* thread 2 */
Pthread_mutex_lock(&lock);
ready = 1;
Pthread_cond_signal(&cond);
Pthread_mutex_unlock(&lock);
```
컨디션 변수 사용을 위해서는 컨디션 변수와 연결된 LOCK이 반드시 존재해야 한다.  




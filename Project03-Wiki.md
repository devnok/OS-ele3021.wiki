# Project03 Wiki

### 2019065650 하선웅

우리는 xv6에서 Light Weight Process(LWP)를 구현할 것이다.

LWP 프로세스는 다른 LWP와 자원과 주소 공간 등을 공유한다.

## 1. Design
- LWP의 구현을 위해 slave-matster architecture를 적용하였다. 같은 프로세스 내에서 실행되는 스레드들은 master 스레드가 관리하며 master가 아닌 스레드는 slave thread라고 부른다.
- master 스레드는 하위 스레드의 자원을 해제하는 역할을 맡는다.
- 또한 `proc` 구조체에 추가적으로 필요한 스레드 정보를 추가한다.
  - 스레드 ID
  - master thread 주소
  - 스택 시작 주소 (스택은 공유하지 않으므로)
  - 반환값
- lwp 구현에 필요한 함수를 정의한다.
  - `int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg)`
    - 새 스레드를 생성하고 시작한다.
    - 기존 `fork`, `exec` 함수를 참고하였다.
  - `void thread_exit(void *retval)`
    - 스레드를 종료하고 값을 반환한다.
    - 기존 `exit`함수와 유사하다.
  - `int thread_join(thread_t thread, void **retval)`
    - 지정된 스레드가 종료되기를 기다리고, 스레드가 `thread_exit`을 통해 반환한 값을 받아온다.
    - 기존 `wait`함수와 유사하다.


## 2. Implement

### 2-1. 구조체 정의

__proc.h__
```c
struct proc {
...
  // 
  int tid;
  struct proc *master;
  uint st; // start address of user stack of thread
  int stidx;
  void* retval;
}
```
디자인에 맞게 구조체를 정의한다.

### 2-2. 함수 구현

__proc.c__
```c
uint stacks[NPROC*NTHREAD];
int nexttid = 1;
```
함수를 구현하기 전, 편의를 위해 필요한 변수를 정의한다.

아래의 함수는 모두 `proc.c` 내에 구현 되어있다.

#### Thread 함수구현
---
```c
int thread_create(thread_t *thread,void *(*start_routine)(void*),void *arg) {
  ...

  acquire(&ptable.lock);
  for(stidx = 0; stidx < NPROC*NTHREAD; stidx++)
    if(!stacks[stidx])
      goto found;

  release(&ptable.lock);
  return -1;

found:
  if(master == 0) master = curproc;
  stacks[stidx] = 1;
  np->stidx = stidx;
  np->master = master;
  np->pgdir = master->pgdir;
  st = master->sz + (uint)(stidx) * 2*PGSIZE;
  np->st = st;

  // allocates two pages of memory for user stack of new thread
  if((np->sz = allocuvm(np->pgdir, st, st + 2*PGSIZE)) == 0) {
    np->state = UNUSED;
    return -1;
  }
  clearpteu(np->pgdir, (char*)(master->sz - 2*PGSIZE));

  ...

  ustack[0] = 0xffffffff; // fake return PC
  ustack[1] = (uint)arg;

  sp = np->sz;
  sp -= 8;

  if(copyout(np->pgdir, sp, ustack, 8) < 0){
    panic("cannot copy ustack");
    return -1;
  }

  np->tf->eip = (uint) start_routine;
  np->tf->esp = sp;

  ...

  np->tid = nexttid++;
  *thread = np->tid;

  np->state = RUNNABLE;

  release(&ptable.lock);

  return 0;
}
```
상당 부분이 `fork`, `exec`과 유사하다.
1. allocproc()후, 스레드를 위한 스택 공간을 찾는다.
2. 스레드에 맞게 데이터를 할당한 뒤, 찾은 스택 공간을 할당한다.
3. eip에 start_routine의 주소를 넣고, sp를 변경해준다.
4. tid정보를 할당하고 state를 RUNNABLE로 바꿔준다.

```c
void thread_exit(void *retval) {
  struct proc *curproc = myproc();
  int fd;

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);

  curproc->retval = retval;
  // Master might be sleeping in wait().
  wakeup1(curproc->master);

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```
parent를 깨우는 것이 아니라 master thread를 깨워주는 것을 제외하면, `exit()`함수와 유사하다.

```c
int thread_join(thread_t thread,void **retval) {
  struct proc *p;
  struct proc *curproc = myproc();
  
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for the thread.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
      if(p->master != curproc)
        continue;
      if(p->state == ZOMBIE){
        // cprintf("thread %d is ZOMBIE(retval: %d)\n", p->tid, (int)p->retval);
        // Found one.
        *retval = p->retval;

        deallocuvm(p->pgdir, p->st + 2*PGSIZE, p->st);
        kfree(p->kstack);
        p->kstack = 0;
        // freevm(p->pgdir); shoudn't free
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;

        stacks[p->stidx] = 0;
        p->master = 0;
        p->tid = 0;
        p->st = 0;
        p->stidx = 0;
        p->retval = 0;

        release(&ptable.lock);
        return 0;
      }
    }

    if(curproc->killed){
      release(&ptable.lock);
      return -1;
    }

    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```
`wait()`함수와 유사하지만 스레드이기 때문에 자식 프로세스가 아닌 slave thread를 기다린다. slave thread의 자원을 정리해준다.

### 2-3. xv6와의 상호작용
#### fork
- `fork`함수는 lwp process도 기존 process와 거의 비슷하게 동작하기 때문에 추가한 부분은 없다.
#### exec
```c
int
exec(char *path, char **argv)
{
  ...
  if(curproc->tid) {
    curproc->parent = curproc->master->parent;
    curproc->master = curproc;
    tid = curproc->tid;
    curproc->tid = 0;
  }
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid != curproc->pid) continue;
    if(p == curproc) continue;
    // deallocuvm(p->pgdir, p->st + 2*PGSIZE, p->st);
    kfree(p->kstack);
    p->kstack = 0;
    // freevm(p->pgdir); shoudn't free
    p->pid = 0;
    p->parent = 0;
    p->name[0] = 0;
    p->killed = 0;
    p->state = UNUSED;

    p->master = 0;
    p->tid = 0;
    p->st = 0;
    p->stidx = 0;
    p->retval = 0;
  }
  release(&ptable.lock);

  ...

  if(tid == 0)
    freevm(oldpgdir);

  return 0;

  bad:
  ...
}
```
스레드에서 `exec`함수를 실행하면 같은 pid를 가진 나머지 스레드가 모두 종료된다. 따라서 slave thread에서 exec이 실행되면 master thread를 slave thread로 옮겨주어야 한다.
첫 번째 부분은 다음 설명과 같다.
- slave thread일 때 master thread를 slave thread로 옮긴다.
- 같은 pid를 가진 나머지 스레드를 모두 정리한다.
#### sbrk
```c
int
growproc(int n)
{
  uint sz;
  struct proc *curproc = myproc();
  struct proc *p = curproc->master;

  if(!p) p = curproc;

  // race condition
  acquire(&ptable.lock);

  sz = p->sz;
  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  p->sz = sz;
  
  release(&ptable.lock);
  switchuvm(curproc);
  return 0;
}
```
스레드간의 race condition문제만 해결하면 가능할 것 같으나 해결이 되지 않은 부분이다.
master thread의 sz정보를 가져온다.
#### kill
- 아래의 `exit`함수의 구현을 보면 알 수 있는데, master thread만 종료하면 나머지 slave thread가 모두 종료되는 구조이다.
- 따라서 master thread일 때만 kill이 가능하게 변경하였다.
#### exit
```c
void exit(void)
{
  ...
  if(curproc->tid==0) {
    acquire(&ptable.lock);
    for(;;) {
      haveslaves = 0;
      for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->master != curproc) continue;
        if(p == curproc) continue;
        if(p->state == ZOMBIE) {
          deallocuvm(p->pgdir, p->st + 2*PGSIZE, p->st);
          kfree(p->kstack);
          p->kstack = 0;
          // freevm(p->pgdir); shoudn't free
          p->pid = 0;
          p->parent = 0;
          p->name[0] = 0;
          p->killed = 0;
          p->state = UNUSED;

          stacks[p->stidx] = 0;
          p->master = 0;
          p->tid = 0;
          p->st = 0;
          p->stidx = 0;
          p->retval = 0;
        } else {
          haveslaves = 1;
          p->killed = 1;
          wakeup1(p);
        }
      }
      if(haveslaves == 0) {
        release(&ptable.lock);
        break;
      }
      sleep(curproc, &ptable.lock);
    }
  }
  ...
  if(curproc->tid == 0){
    wakeup1(curproc->parent);
  }
  else if(curproc->master){
    curproc->master->killed = 1;
    // Parent might be sleeping in wait().
    wakeup1(curproc->master);
  }
}
```
`exit`함수에 다음 내용을 추가해주었다.
첫 번째 부분은 master thread에서 slave thread의 자원을 관리하는 부분이다. slave thread가 모두 종료될 때 까지 wait하는 것과 비슷하다.
두 번째 부분은 slave thread일 때 master thread를 kill하고 깨우는 부분이다.

## 3. Result
- 다음 명령어를 통해 빌드 후, program을 실행한다.
```console
$ make clean
$ make
$ make fs.img
...
$ qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512 # 또는 ./smp1boot.sh 를 이용하여 실행
```

- program 실행 후, 각각의 커맨드를 통해 결과를 확인한다. 실행 결과는 다음과 같다.

### 3-1. `thread_test` Test1
![result for Test1](./test1.png)
- 스레드 0은 바로 종료되고 스레드 1은 잠시후 종료되는 것을 볼 수 있으며,
두 스레드가 종료된 후 메인 스레드에서 join이 종료된다.

### 3-2. `thread_test` Test2
![result for Test2](./test2.png)
- 부모 프로세스와 자식 프로세스가 분리된 주소 공간을 사용한다.

### 3-3. `thread_test` Test3

### 3-4. `thread_exec`
![result for Test Exec](./test_exec.png)
- `exec`이 실행되는 순간 다른 스레드들은 모두 종료된다.

### 3-5. `thread_exit`
![result for Test exit](./test_exit.png)
- "Exiting..." 출력 이후 쉘로 빠져나간다.

### 3-6. `thread_kill`
![result for Test kill](./test_kill.png)
- 부모 프로세스의 스레드는 kill에 영향 받지 않으며, 자식 프로세스의 스레드는 즉시 종료되었다.

## 4. Trouble shooting

Test3에서 panic: remap오류가 자꾸 발생하였다.
`thread_create`에서 `sz`를 관리할 때 race condition이 일어나서 그런줄 알고 locking을 걸었으나 되지 않았다. user stack을 할당하는 부분에서 에러가 나는 것 같으나 해결하지 못하였다.

# Locking Wiki
xv6의 `acquire`, `release`함수와 비슷하게 하드웨어 레벨에서 지원하는 swap함수를
이용하여 구현하였다.

```c
void lock(spinlock *lk){
	int val = 1;
	__asm__ __volatile__(
		"1: xchg %0, %1\n"
		"test %0, %0\n"
		"jnz 1b\n"
		: "+r" (val), "+m" (lk->locked)
		:
	);
}
```
- lock함수에서는 실행 순서 보장을 위해 어셈블리어로 작성하였다.
```c
void unlock(spinlock *lk)
{
    // lk->locked = 0;
    asm volatile(
        "movl $0, %0"
        : "+m" (lk->locked) : );
}
```
- `release` 함수와 동일하다.

```console
$ gcc -o pthread_lock_linux pthread_lock_linux.c -lpthread
$ ./pthread_lock_linux
...
```
컴파일 해준 뒤 실행해본다.
NUM_ITERS=512, NUM_THREADS=256
![result for Locking](./locking.png)
- 512*256 = 131072로 예상한 결과값이 나오는 것을 확인가능하다.
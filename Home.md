# Project02 Wiki

### 2019065650 하선웅

우리는 xv6의 스케줄러를 구현할 것이다.

xv6에는 MLFQ와 MoQ가 존재한다.

## 0. Specification - MLFQ
- MLFQ에는 L0~L3의 4개의 큐로 이루어져 있고 수가 작을수록 우선순위가 높은 큐이다.
- L_i큐는 `2i+2` ticks의 time quantum을 가진다.
- 맨 처음 프로세스가 생성될 때 L0큐에 들어간다.
- L0~L2 큐는 Round Robin 정책을 따른다.
- L0큐의 프로세스가 time quantum을 모두 사용했을 때, pid가 홀수면 L1, pid가 짝수면 L2로 내려가며, time quantum을 초기화한다.
- L1, L2 큐의 프로세스가 time quantum을 모두 사용했을 때, L3큐로 내려가며, time quantum을 초기화 한다.
- L3 큐는 priority 스케줄링을 진행한다.
  - L3 큐의 프로세스가 time quantum을 모두 사용했을 때 해당 프로세스의 priority가 1 감소하며, time quantum을 초기화 한다.
- Global tick이 100 ticks가 될 때마다 모든 프로세스들은 L0 큐로 재조정되며, time quantum이 초기화된다. 
- 스케줄러에게 실행 흐름이 넘어 올때마다 스케줄러는 RUNNABLE한 프로세스 중 속한 큐의 레벨이 가장 높은 큐를 선택해야 한다.

## 0. Specification - MoQ
- FCFS 정책을 따르는 Monopoly 큐가 존재한다.
- 평소에는 스케줄링 되지 않다가 monopolize 시스템콜이 호출되면 즉시 스케줄링 된다.


## 1. Design
- MLFQ의 구현을 위해 `proc` 구조체에 추가적인 정보가 필요하다.
  - 프로세스가 가지고 있는 time quantum (timer interrupt가 실행될 때마다 1씩 증가)
  - 프로세스가 속해있는 큐의 레벨
  - 프로세스가 속해있는 큐에서의 인덱스(큐에서 제거할 때의 편의를 위함)
  - 프로세스의 우선순위 (L3)
- 또한 MLFQ에 필요한 함수를 정의한다.
  - `int pushq(int lev, struct proc* p)`
    - L_lev 큐에 프로세스를 push한다.
  - `int popq(struct proc *p)`
    - 프로세스가 속해있는 큐에서 해당 프로세스를 제거한다.
  - `int setpriority(int pid, int priority)`
    - 프로세스의 우선순위를 지정한다.
  - `int priority_boostring(void)`
    - 모든 프로세스를 L0큐로 재조정하며, time quantum을 초기화한다.
  
- 프로세스의 Lifecycle에 따라 MLFQ 관련 함수를 실행한다.
  - `allproc`에 의해 프로세스가 생성될 때 `pushq`함수로 L0큐에 넣는다.
  - `exit`에 의해 프로세스가 종료될 때 `popq`함수로 큐에서 제거한다.

- MoQ의 구현을 위해 MoQ관련 구조체를 구현한다.
  - 해당 구조체 `struct moq`에 해당 큐에 존재하는 프로세스, monopolized 여부, 큐의 크기를 저장한다.
- MoQ에 필요한 함수를 정의한다.
  - `setmonopoly(int pid, int priority)`
    - 특정 pid를 가진 프로세스를 MoQ로 이동한다.
  - `void monopolize(void)`
    - MoQ의 프로세스를 독점하여 사용하도록 설정한다.
  - `void unmonopolize(void)`
    - 독점적 스케줄링을 중지하고 MLFQ 스케줄링을 진행한다.

- 스케줄링할 프로세스를 찾는 `scheduler`함수의 경우 다음 알고리즘을 따른다.
  - 1. 현재의 `ticks`를 `stick`에 저장해둔다.
  - 2. `monopolized`가 설정되어 있으면, MoQ에서 먼저 큐에 들어온 프로세스를 스케줄링한다.
  - 3. `monopolized`가 설정되어 있지않으면, L0 큐에서 가장 최근에 실행됬던 프로세스부터 시작해서, RUNNABLE한 프로세스를 스케줄링한다. 없다면 다음 큐로 넘어가서 같은 과정을 반복한다.
    - a. 이 방식으로 프로세스가 sleep이 되지 않거나 상위 큐에서 RUNNABLE한 프로세스가 존재하지 않는다면 주어진 time quantum을 소모할 때까지 해당 프로세스를 스케줄링할 것이다.
  - 4. 프로세스가 실행된 후, 해당 큐에서 마지막으로 실행된 프로세스에 해당 프로세스를 저장한다.
  - 5. L2 큐까지 다음 과정을 반복한다.
  - 6. 프로세스가 실행된 후, 주어진 time quantum을 소모했다면, [0.Specification](#0-specification---mlfq)에 따라 다음 큐로 내려간다.
  - 7. 위 과정까지 실행된 프로세스가 없다면 L3 큐에서 우선순위가 가장 높은 RUNNABLE한 프로세스를 찾는다.
  - 8. 프로세스가 실행된 후, 주어진 time quantum을 소모했다면, 우선순위를 1 감소시키고, time quantum을 초기화한다.
  - 9. `stime-ticks`가 100 이상일 때 `priority_boosting`을 호출하고 `stime`을 지금의 `ticks`으로 초기화한다.
  - 10. 2~9를 반복한다.

- 또한 timer interrupt가 실행될 때마다, 실행중인 프로세스의 tq를 1만큼 증가시킨다.


## 2. Implement

### 2-1. 구조체 정의

__proc.h__
```c
struct proc {
...
	int tq;
	int priority;								 // priority of L3 queue
	int lev;										 // The level of the queue
  int qidx;
}

struct fq {
	struct proc *proc[NPROC+1];
}

struct moq {
	struct proc *proc[NPROC+1];
  int monopolized;
  int size;
};
```
디자인에 맞게 구조체를 정의한다.

### 2-2. 함수 구현

__proc.c__
```c
struct fq mlfq[4];
struct moq mq;
uint stick;
struct proc** nowj[4];
```
함수를 구현하기 전, 편의를 위해 필요한 변수를 정의한다.

아래의 함수는 모두 `proc.c` 내에 구현 되어있다.

#### MLFQ 함수구현
---
```c
int pushq(int lev, struct proc *p){
  struct fq *q = &mlfq[lev];
  struct proc **it;
  
  for(it=q->proc;it!=&q->proc[NPROC];++it){
    if(*it == 0) {
      *it = p;
      p->tq = 0;
      p->lev = lev;
      p->qidx = it - q->proc;
      return 0;
    }
  }
  cprintf("There is no space for this process(%d) in L%d", p->pid, lev);
  return -1;
}
```
해당 레벨의 큐에 `proc`을 돌면서, 비어있는 곳이 있다면 그 부분에 해당 프로세스를 넣는다.
또한 `tq`(소모한 time quantum)를 0으로 초기화하고, 큐와 관련된 정보들도 저장한다.
비어있는 곳이 없다면 없다는 정보를 출력한 뒤 -1을 return한다.

```c
int popq(struct proc *p){
  mlfq[p->lev].proc[p->qidx] = 0;

  p->lev = -1;

  return 0;
}
```
프로세스 내에 저장된 정보를 이용해 해당 큐의 `proc`에 저장되어 있는 정보를 삭제한다.

```c
int setpriority(int pid, int priority) {
  struct proc *p;

  acquire(&ptable.lock);

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid) {
      p->priority = priority;
      release(&ptable.lock);
      return 0;
    }
  }
  release(&ptable.lock);
  cprintf("There is no process for pid %d\n", p->pid);
  return -1;
}

```
`ptable.proc`을 돌면서, 특정 pid를 가진 프로세스를 찾으면 그 프로세스의 `priority`를 특정 `priority`로 바꾼다. 프로세스를 찾지 못하면 찾지 못했다는 정보를 출력한 뒤 -1을 return한다.

```c
void priority_boosting(void){
	stick=ticks;
	struct proc *p;

	for(p = ptable.proc; p < &ptable.proc[NPROC]; ++p){
      if(p == 0) continue;
			if(p->lev != 0 && p->lev != 99){
        mlfq[p->lev].proc[p->qidx] = 0;
        pushq(0, p);
      }
			else p->tq = 0;
	}
}
```
mlfq에 존재하는 모든 프로세스를 L0 큐로 옮긴다. 원래 속해있던 큐가 L0이 아닐 때, 원래 큐의 정보를 삭제한다.
또한 `tq`를 0으로 초기화한다.

#### MoQ 함수 구현
---
```c
int pushmoq(struct proc *p){
  struct moq *q = &mq;
  struct proc **it;
  
  for(it=q->proc;it!=&q->proc[NPROC];++it){
    if(*it == 0) {
      *it = p;
      p->lev = 99;
      return ++q->size;
    }
  }
  cprintf("There is no space for this process(%d) in MoQ\n", p->pid);
  return -1;
}
```
moq의 `proc`을 돌면서, 비어있는 곳이 있다면 해당 부분에 프로세스를 넣어주고, 큐의 크기를 return한다.
비어있는 곳이 없다면 없다는 정보를 출력한 뒤 -1을 return한다.

```c
int popq(struct proc *p){
  struct proc **it;
  if(p->lev == 99) {
    for(it=mq.proc;it!=&mq.proc[NPROC];++it){
      if(*it == p) {
        *it = 0;
        mq.size--;
        if(mq.size == 0) mq.monopolized = 0;
        return 0;
      }
    }
  }
  else mlfq[p->lev].proc[p->qidx] = 0;

  p->lev = -1;

  return 0;
}
```
`popq`를 moq에 맞게 수정한다. moq의 level은 99로 설정되어있으므로 `lev`이 99라면 `mq.proc`을 돌면서 프로세스를 찾으면 해당 부분을 제거하고 `mq.size`를 1 줄인다. 만약 `mq.size` == 0이라면 `monopolized`를 0으로 설정한다.

```c
int setmonopoly(int pid, char* password) {
  struct proc *p;

  acquire(&ptable.lock);

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid) {
      popq(p);
      int size = pushmoq(p);
      release(&ptable.lock);
      return size;
    }
  }
  release(&ptable.lock);
  cprintf("There is no process for pid %d\n", p->pid);
  return -1;
}
```
`ptable.proc`을 돌면서 특정 pid를 가진 프로세스를 찾으면 그 프로세스를 원래 속해 있던 큐에서 제거한 후, moq에 넣어준다. 프로세스를 찾지 못하면 찾지 못했다는 정보를 출력한 뒤 -1을 return한다.

```c
void monopolize(void) {
  acquire(&ptable.lock);
  mq.monopolized = 1;
  release(&ptable.lock);
}
void unmonopolize(void) {
  acquire(&ptable.lock);
  mq.monopolized = 0;
  release(&ptable.lock);

  acquire(&tickslock);
  stick=ticks;
  release(&tickslock);
}
```
`monopolize`와 `unmonopolize`의 구현이다. 상호 배제를 위해 `ptable.lock`을 이용한다.
또한 `unmonopolize`가 실행 될 때마다 global tick을 초기화 해야하기 떄문에 `stick`을 현재의 `ticks`로 초기화한다.

#### 스케줄링 알고리즘
---
```c
void
scheduler(void)
{
	int i, first, executed;
  struct proc *p, *high;
  struct proc **it;
  struct fq *q;
  struct cpu *c = mycpu();
  c->proc = 0;

  // init queue
  for(i=0;i<4;i++){
    nowj[i] = mlfq[i].proc;
  }

  acquire(&tickslock);
  stick = ticks;
  release(&tickslock);

  for(;;){
    // Enable interrupts on this processor.
    sti();
    acquire(&ptable.lock);

    executed = 0;
    if(mq.monopolized) {
      high = 0;
      for(it=mq.proc;it!=&mq.proc[NPROC];++it){
        p = *it;
        if(p == 0 || p->state != RUNNABLE)
          continue;

        if(high == 0 || high->pid > p->pid)
          high = p;
      }
      if(high == 0){
		    release(&ptable.lock);
        continue;
      }
      p = high;
      c->proc = p;
      switchuvm(p);
      p->state = RUNNING;

      swtch(&(c->scheduler), p->context);
      switchkvm();

      c->proc = 0;

      executed = 1;
    }
		for(i = 0;!executed && i < 3; i++){
      first = 1;
      q = &mlfq[i];
			for(it = nowj[i];; ++it) {
        if(it == &q->proc[NPROC]) it = q->proc;
        if(!first && it == nowj[i]) break;
				first=0;
        p = *it;
				if(p == 0 || p->state != RUNNABLE) continue;
        
				c->proc = p;
				switchuvm(p);
				p->state = RUNNING;

				swtch(&(c->scheduler), p->context);
				switchkvm();

				c->proc = 0;

				nowj[i] = it;

				if(p->tq >= i*2+2) {
          *it = 0;
					if(i==0)
						pushq(2-(p->pid % 2), p);
					else
						pushq(3, p);
				}
        acquire(&tickslock);
				if(ticks-stick >= 100)
					priority_boosting();
        release(&tickslock);

        executed = 1;
        break;
			}
		}
    if(!executed) {
      high = 0;
      q = &mlfq[3];
      for(it=q->proc;it!=&q->proc[NPROC];++it){
        p = *it;
        if(p == 0 || p->state != RUNNABLE) 
          continue;

        if(high == 0 || high->priority < p->priority) high = p;
      }
      if(high != 0){
        p = high;
        c->proc = p;
        switchuvm(p);
        p->state = RUNNING;

        swtch(&(c->scheduler), p->context);
        switchkvm();

        c->proc = 0;
      
        if(p->tq>=8){
          p->tq=0;
          if(p->priority>0) p->priority--;
        }

        acquire(&tickslock);
				if(ticks-stick >= 100)
					priority_boosting();
        release(&tickslock);
      }
    }
		release(&ptable.lock);
  }
}
```
크게 세 부분으로 나눠진다. MoQ를 스케줄링하는 부분, L0~L2를 스케줄링하는 부분, L3를 스케줄링하는 부분이다.
`executed`를 이용해 각 부분에서 프로세스가 스케줄링 되었을 때 아래의 큐에서 스케줄링이 일어나지 않는다.

1. 첫번째 부분에서 `mq.monopolized`가 설정 되어있으면 `mq.proc`을 돌면서 RUNNABLE한 프로세스 중 pid가 가장 작은 프로세스를 스케줄링한다.

2. 두번째 부분에서 L0~L2의 `proc`을 돌면서 RUNNABLE한 프로세스를 찾으면 해당 프로세스를 스케줄링한다. 프로세스가 실행된 후 `nowj[i]`에 해당 프로세스의 위치를 저장한다. `nowj[i]`는 해당 큐 L_i 에서 가장 마지막으로 실행된 프로세스가 저장되므로, 프로세스가 실행가능한 상태일 때 time quantum을 모두 소모할 때까지 실행할 것이다.

3. 이후 `tq`가 할당된 time quantum을 넘으면 L0에 속한 프로세스의 경우 pid가 홀수이면 L1, 짝수이면 L2에 넣는다. `pushq(2-(p->pid % 2), p)` L1,L2에 속한 프로세스는 L3에 넣는다.

4. global tick(`ticks-stick`)이 100을 넘으면 `priority_boostring`을 실행한다.

5. 세번째 부분에서 L3의 `proc`을 돌면서 RUNNABLE한 프로세스 중 우선 순위가 가장 높은 프로세스를 스케줄링한다.

6. 이후 `tq`가 할당된 time quantum을 넘으면 `priority`가 1이상일때 `priority`를 감소시킨다. 그리고 `tq`를 0으로 초기화한다.

7. global tick(`ticks-stick`)이 100을 넘으면 `priority_boostring`을 실행한다.

```c
...
static struct proc*
allocproc(void)
{
...
found:
  p->state = EMBRYO;
  p->pid = nextpid++;
	pushq(0, p);
...
}

...

void
exit(void)
{
...
  curproc->state = ZOMBIE;
  popq(curproc);
  sched();
  panic("zombie exit");
}
...

int
wait(void)
{
...
      if(p->state == ZOMBIE){
        // Found one.
        if(p->lev >= 0) popq(p);
        p->lev = 0;
        ...
      }
  ...
}
...
```
프로세스의 생애주기에 따라 다음 함수를 실행 하도록한다.

### 2-3. trap.c 수정
__trap.c__
```c
  if(myproc() && myproc()->state == RUNNING &&
     tf->trapno == T_IRQ0+IRQ_TIMER) {
    acquire(&tickslock);
    myproc()->tq++;
    release(&tickslock);
    yield();
  }
```
timer interrupt가 실행될 때마다 실행중인 프로세스의 `tq`를 1씩 증가시킨다.

### 2-4. system call 함수 구현
__defs.h__
```c
...
void            yield(void);
int             setpriority(int, int);
int             setmonopoly(int, char*);
void            monopolize(void);
void            unmonopolize(void);
...
```
`sysproc.c`에서 `proc.c`에 구현된 함수를 실행하기 위해서 `defs.h`에서 함수를 정의한다.

__sysproc.c__
```c
...
char PASSWORD[11] = "2019065650";
...

int sys_yield(void) {
	yield();
	return 0;
}
int sys_getlev(void) {
	return myproc()->lev;
}
int sys_setpriority(void) {
  int pid;
  int priority;
  if(argint(0, &pid) < 0)
    return -1;
  if(argint(1, &priority) < 0)
    return -1;
  if(priority < 0 || priority > 10)
    return -2;
  return setpriority(pid, priority);
}
int sys_setmonopoly(void) {
  int pid;
  char* password;
  if(argint(0, &pid) < 0)
    return -1;
  if(argstr(1, &password) < 0)
    return -1;
  for(int i=0;password[i]!=0&&PASSWORD[i]!=0;i++){
    if(password[i] != PASSWORD[i]) return -2;
  }
  return setmonopoly(pid, password);
}
int sys_monopolize(void) {
  monopolize();
  return 0;
}
int sys_unmonopolize(void) {
  unmonopolize();
  return 0;
}
...
```
요구 사항에 맞게 system call함수를 구현한다.
요구 사항에 맞는 parameter를 가져온다.

`sys_setmonopoly`함수에서는 password가 학번과 맞는지 확인한다. 학번이 int범위를 넘을 수 있으므로, `char*` 타입으로 받아온다.

`sys_setpriority`함수에서는 `priority`를 검사하여 범위에 맞지않는 값이 들어올 시 -2를 return한다.

### 2-5. system call 등록
- 아래 코드를 추가하여 구현한 함수를 새 system call로 등록한다.

__syscall.h__
```c
...
#define SYS_yield  23
#define SYS_getlev 24
#define SYS_setpriority 25
#define SYS_setmonopoly 26
#define SYS_monopolize 27
#define SYS_unmonopolize 28
```

__syscall.c__
```c
...
extern int sys_yield(void);
extern int sys_getlev(void);
extern int sys_setpriority(void);
extern int sys_setmonopoly(void);
extern int sys_monopolize(void);
extern int sys_unmonopolize(void);

static int (*syscalls[])(void) = {
...
[SYS_yield]   sys_yield,
[SYS_getlev]  sys_getlev,
[SYS_setpriority]  sys_setpriority,
[SYS_setmonopoly]  sys_setmonopoly,
[SYS_monopolize]   sys_monopolize,
[SYS_unmonopolize] sys_unmonopolize,
};
```

### 2-6. user.h에서 함수 정의
- user.h에서 `getgpid()`함수를 정의하여 user program에서 system call을 사용할 수 있게 한다.

__user.h__
```c
...
// system calls
int fork(void);
...
int yield(void);
int getlev(void);
int setpriority(int, int);
int setmonopoly(int, char*);
void monopolize(void);
void unmonopolize(void);
```

### 2-7. usys.S에서 macro 추가
- user program에서 system call을 사용할 수 있게 한다.

__usys.S__
```
...
SYSCALL(yield)
SYSCALL(getlev)
SYSCALL(setpriority)
SYSCALL(setmonopoly)
SYSCALL(monopolize)
SYSCALL(unmonopolize)
```

### 2-8. user program 추가
- mlfq_test.c 파일을 프로젝트에 추가한다.

### 2-9. Makefile에 소스파일 추가

__Makefile__
```Makefile
UPROGS=\
    _cat\
    ...
    _mlfq_test\
...
ifndef CPUS
CPUS := 1
endif
...
EXTRA=\
    mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
    ln.c ls.c mkdir.c rm.c stressfs.c wc.c zombie.c\
    printf.c umalloc.c project01.c mlfq_test.c\
...
```

## 3. Result
- 다음 명령어를 통해 빌드 후, program을 실행한다.
```console
$ make clean
$ make
$ make fs.img
...
$ qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512 # 또는 ./smp1boot.sh 를 이용하여 실행
```

- program 실행 후, `mlfq_test` 커맨드를 통해 결과를 확인한다. 실행 결과는 다음과 같다.

### 3-1. Test1
![result for Test1](./test1-1.png)
![result for Test1](./test1-2.png)
- pid가 홀수인 프로세스가 짝수인 프로세스보다 빨리 종료되는 것을 볼 수 있다.
- pid가 큰 프로세스가 먼저 종료되는 경우가 있는데, 이는 L3의 스케줄링이 해당 큐에서 우선순위가 가장 높은 프로세스 중 가장 앞에 있는 프로세스만 실행하기 때문에, 프로세스가 큐에 넣어지는 순서에 따라 다음 결과가 나타날 수 있다.


### 3-2. Test2
![result for Test2](./test2-1.png)
![result for Test2](./test2-2.png)
- pid가 큰 프로세스가 대체로 빨리 종료되는 것을 볼 수 있다.

### 3-3. Test3
![result for Test3](./test3-1.png)
![result for Test3](./test3-2.png)
- 모든 프로세스가 거의 동시에 머물기 때문에 출력이 꼬이는 것을 볼 수 있다.
- 또한 모든 프로세스가 L0에 머무는 것을 볼 수 있으며, pid가 작은 프로세스가 대체로 빨리 종료되는 결과를 확인할 수 있었다.

### 3-4. Test4
![result for Test4](./test4-1.png)
![result for Test4](./test4-2.png)
- moq에 존재하는 프로세스가 먼저 실행이 되었다. 또한 FCFS 방식의 스케줄링으로 pid가 가장 작은 프로세스부터 종료되었다.
- moq에 존재하는 프로세스가 종료된 이후, MLFQ에 존재하는 프로세스가 실행되고 종료되었다.

## 4. Trouble shooting

L0 ~ L2의 스케줄링을 구현하는 과정에서 다음의 코드를 구상했었다.
```c
for(i = 0; i < 3; i++){
  scheduled = 0;
  for(j = 0; j < NPROC; j++){
    p = mlfq[i].proc[j];
  	if(p == 0 || p->state != RUNNABLE)
  	  continue;

    c->proc = p;
    switchuvm(p);
    p->state = RUNNING;

    swtch(&(c->scheduler), p->context);
    switchkvm();

    c->proc = 0;

  	scheduled = 1;
  	p->tq++;

  	if(p->tq >= i*2+2) {
  		popq(p);
  		if(i==0) pushq(2-(p->pid%2), p);
  		else pushq(3, p);
  	}
  	if(i>0){
  		i=-1;
  		break;
  	}// if statement no use => execute same process
  	acquire(&gtlock);
    gtick++;
    release(&gtlock);
    if(gtick >= 100) priority_boosting();
  }
  if(scheduled) i=-1;
}
```


### 1. 이 코드에는 두 가지 문제점이 있었다.

1. i==0일때를 제외하면 스케줄링할 때마다 `mlfq[i].proc`의 처음부터 프로세스를 찾기 때문에,
L1, L2 큐에서는 사실상 FCFS의 방식으로 스케줄링이 동작한다.

2. 프로세스가 스케줄링 될 때마다 `tq`를 증가시키기 때문에, 다음 큐로 지나치게 빨리 내려간다. (sleep, yield) 시에도 `tq`가 증가하기 때문에 의도치 않게 tick이 증가하는 경우이다.

### 2. 다음과 같은 방법으로 해결할 수 있었다.

1. 실행된 프로세스의 위치를 저장하는 `nowj[i]`변수를 선언하여 해당 큐에서는 time quantum을 소모할 때까지 해당 프로세스를 스케줄링 하기 때문에 RR방식의 스케줄링으로 동작할 수 있었다.

2. `tq`를 증가시키는 부분을 `trap.c`로 옮겨, timer interrupt가 실행될 때만 `tq`가 증가한다.
# Project01 Wiki

### 2019065650 하선웅

## 1. Design
- 우리가 구현할 system call은 조부모 프로세스의 id를 반환하는 `getgpid()`이다.
- `proc` 구조체에는 부모 프로세스의 정보를 가져올 수 있는 `sturct proc *parent` 포인터가 존재하므로 이를 이용하여 조부모 프로세스의 정보를 가져올 것이다.
- 이렇게 구현한 system call을 `syscall.h`, `syscall.c`에 새로운 system call로 등록할 것이다.
- `getpid()` system call은 user program에서 사용될 수 있어야 하므로 `user.h`, `usys.S`에 정의되어야 한다.


## 2. Implement

### 2-1. 함수 구현
- `sysproc.c` 파일에 `sys_getgpid()`라는 함수를 추가한다.
- `par` 포인터 변수를 이용하여 `par`의 부모 프로세스가 존재하지 않을 때 까지 `par`의 부모 프로세스를 `par`에 할당한다면 최종적으로 `par`은 현재 프로세스의 조부모 프로세스가 될 것이다.

__sysproc.c__
```c
...
int sys_getgpid(void) {
    struct proc *par = myproc();
    while(par->parent != 0) par = par->parent;
    return par->pid;
}
```

### 2-2. system call 등록
- 아래 코드를 추가하여 구현한 함수를 새 system call로 등록한다.

__syscall.h__
```c
...
#define SYS_getgpid 22
```

__syscall.c__
```c
...
extern int sys_getgpid(void);

static int (*syscalls[])(void) = {
...
[SYS_getgpid] sys_getgpid,
};
```

### 2-3. user.h에서 함수 정의
- user.h에서 `getgpid()`함수를 정의하여 user program에서 system call을 사용할 수 있게 한다.

__user.h__
```c
...
// system calls
int fork(void);
...
int getgpid(void);
```

### 2-4. usys.S에서 macro 추가
- user program에서 system call을 사용할 수 있게 한다.

__usys.S__
```
...
SYSCALL(getgpid)
```

### 2-5. 새 user program 구현
- 우리가 구현한 system call이 잘 실행되는 지 테스트하기 위해 user program을 추가한다.
- 과제 명세에 맞게 함수를 구현한다.

__project01.c__
```c
#include "types.h"
#include "stat.h"
#include "user.h"

int main(int argc, char *argv[])
{
    printf(1, "My student id is 2019065650\n");
    printf(1, "My pid is %d\n", getpid());
    printf(1, "My gpid is %d\n", getgpid());
    exit();
}
```

### 2-6. Makefile에 소스파일 추가

- 구현한 user program이 빌드되기 위해 Makefile에 소스파일을 추가한다.

__Makefile__
```Makefile
UPROGS=\
    _cat\
    ...
    _project01\
...
EXTRA=\
    mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
    ln.c ls.c mkdir.c rm.c stressfs.c wc.c zombie.c\
    printf.c umalloc.c project01.c\
```


## 3. Result
- 다음 명령어를 통해 빌드 후, program을 실행한다.
```console
$ make clean
$ make
$ make fs.img
...
$ qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512
```

- program 실행 후, `project01` 커맨드를 통해 결과를 확인한다. 실행 결과는 다음과 같다.

![result for execution](./result_1.png)

- 해당 결과를 통해 현재 프로세스의 id는 3, 조부모 프로세스의 id는 1임을 알 수 있다.


## 4. Trouble shooting
- System call을 추가하는 방법은 새로운 파일을 추가하는 방법과, 기존 파일에 함수를 추가하는 방법의 2가지가 존재한다.
- 2가지의 방법 중 어떤 방법으로 구현할 지에 대해 고민했었는데, `getpid()` 함수와 같은 파일에 존재하는 것이 맞다고 생각하여 `sysproc.c` 파일 내에서 구현을 하였다.
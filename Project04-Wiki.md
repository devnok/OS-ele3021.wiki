# Project04 Wiki

### 2019065650 하선웅

xv6에서는 기본적인 페이징 기술을 이용하여 가상 메모리 시스템을 구현하고 있다.

xv6에서 `fork()` 시스템 콜을 사용하면 부모 프로세스를 복제해서 새로운 프로세스를 생성하는데, 이 과정에서 부모 프로세스의 메모리 공간을 복사해온다. 하지만 일반적으로 `fork()`이후 `exec()`을 호출하여 새로운 프로그램을 실행하기 때문에 부모 프로세스에서 복사해온 페이지는 쓸모가 없어진다.

Copy-on-Write 기술을 사용하여 이 과정에서 생기는 메모리의 낭비를 줄일 수 있다.

## 1. Design

Copy-on-Write 기술을 사용하면 fork()에서 다음의 차이점이 있다.

1. 자식 프로세스를 fork할 때 부모 페이지를 복사하지 않는다. 대신에 새로운 페이지 테이블을 할당 받고 부모 프로세스와 자식 프로세스의 페이지 테이블이 동일한 물리 페이지를 가리킨다.

2. 이 때 물리 페이지의 참조 횟수를 저장한다. 참조 횟수란 해당 물리 페이지를 가상 주소 공간에 매핑한 프로세스의 수이다.
    - free page가 어떤 프로세스에 의해 할당될 때 1로 설정되며 추가 프로세스가 이 페이지를 추가로 가리킬 때, 참조 횟수가 증가한다.

3. 공유하게 되는 물리 페이지들을 read-only로 설정한다.

4. 이 후 해당 페이지에 대한 쓰기 접근이 발생할 때 pagefault가 발생한다.

5. CoW_handler에서 이를 제어하며, 핸들러에서 해당 페이지의 복사본을 만들어 페이지 테이블이 그 페이지를 가리키도록 한다.

6. 해당 페이지의 참조 횟수가 1일 때는 단순하게 해당 페이지의 read-only를 제거하면 된다.

7. 페이지 테이블 항목을 변경할 때마다 TLB를 flush한다. (lcr3를 통한 간접 flush)

 구현을 위해 물리 페이지의 참조 횟수를 저장하는 배열을 `kalloc.c`내에 추가한다.

또한 참조 횟수가 변경되는 경우 해당 배열을 이용하여 참조 횟수를 tracking 한다. 다음의 경우 참조 횟수가 변경된다.

  - `kalloc()`으로 free page가 할당 될 때 참조 횟수는 1으로 설정된다.
  - `kfree()`으로 페이지를 가리키지 않을 때 참조 횟수를 감소시키고, 참조 횟수가 0일때만 페이지를 free한다.
  - `copyuvm()`을 실행할 때 주소 공간을 복사하지 않고, 같은 물리 주소 공간을 가리키게 한 뒤, 참조 횟수를 1 증가시킨다.
  - page fault가 일어나 페이지 복사본을 만들어 가리키게 할 때, 원래 페이지의 참조 횟수를 1 감소 시킨다.


## 2. Implement

### 2-1. 자료구조 및 macro 추가

__memlayout.h__
```c
#define P2NUM(a) (a >> 12)
```
한 페이지의 크기가 4KB (2^12 byte) 이므로 물리 주소를 right shift 하는 매크로를 지정한다.

__kalloc.c__
```c
uint refc[P2NUM(PHYSTOP)];
```
참조 횟수를 저장하는 자료구조이다.

`PHYSTOP`은 사용가능한 물리 주소의 최댓값이므로, `P2NUM(PHYSTOP)`은 사용가능한 물리 주소의 번호의 최댓값이 된다.

### 2-2. 함수 구현

__kalloc.c__
```c
void
incr_refc(uint pa)
{
  if(pa >= PHYSTOP)
    panic("incr_refc");

  if(kmem.use_lock)
    acquire(&kmem.lock);

  ++refc[P2NUM(pa)];

  if(kmem.use_lock)
    release(&kmem.lock);
}

void
decr_refc(uint pa)
{
  if(pa >= PHYSTOP)
    panic("decr_refc");

  if(kmem.use_lock)
    acquire(&kmem.lock);

  --refc[P2NUM(pa)];

  if(kmem.use_lock)
    release(&kmem.lock);
}

uint
get_refc(uint pa)
{
  int cnt;

  if(kmem.use_lock)
    acquire(&kmem.lock);

  cnt = refc[P2NUM(pa)];

  if(kmem.use_lock)
    release(&kmem.lock);

  return cnt;
}
```

`incr_refc`, `decr_refc`, `get_refc`의 구현체이다. 전부 `refc`라는 공유 자원에 접근하므로,
`kmem.lock`을 이용하여 동기화 시켜준다.

```c
void
freerange(void *vstart, void *vend)
{
  char *p;
  p = (char*)PGROUNDUP((uint)vstart);
  for(; p + PGSIZE <= (char*)vend; p += PGSIZE){
    refc[P2NUM(V2P(p))] = 0;
    kfree(p);
  }
}
```
booting시 `freerange`를 이용하여 booting시 allocate된 물리 주소를 제외한 모든 물리 주소를 free시키는데, 이 때 참조 횟수를 0으로 초기화 시킨다.

```c
kfree(char *v)
{
  struct run *r;
  uint pa = V2P(v);

  ...

  if(refc[P2NUM(pa)])
    refc[P2NUM(pa)]--;

  if(refc[P2NUM(pa)] == 0) {
    // Fill with junk to catch dangling refs.
    memset(v, 1, PGSIZE);
    
    r = (struct run*)v;
    r->next = kmem.freelist;
    kmem.freelist = r;
  }

  ...
}
```
기존의 구현은 페이지를 바로 free하였다.

하지만 CoW의 구현을 위해서 참조 횟수를 감소시킨 후,
참조 횟수가 0일때만 페이지를 free한다.

__vm.c__
```c
pde_t*
copyuvm(pde_t *pgdir, uint sz)
{
  ...
  for(i = 0; i < sz; i += PGSIZE){
    ...
    *pte &= (~PTE_W);
    pa = PTE_ADDR(*pte);
    flags = PTE_FLAGS(*pte);
    // if((mem = kalloc()) == 0)
    //   goto bad;
    // memmove(mem, (char*)P2V(pa), PGSIZE);
    if(mappages(d, (void*)i, PGSIZE, pa, flags) < 0) {
      // kfree(mem);
      goto bad;
    }
    incr_refc(pa);
  }
  lcr3(V2P(pgdir));
  return d;
  ...
}
```
기존의 구현에서 주소 공간을 복사해오는 부분을 주석처리 해준다.

해당 페이지를 `PTE_W`를 이용하여 read-only로 설정한 후, 해당 페이지를 자식 프로세스의 가상 주소에 매핑한다. 이후 해당 페이지의 참조횟수를 증가시킨다.

이후 페이지 테이블 엔트리를 변경했기 때문에 TLB를 flush하여 페이지 테이블 엔트리를 업데이트하도록 한다.

```c
void
CoW_handler(void)
{
  pte_t* pte;
  uint pa, va, flags;
  char* mem;

  va = rcr2();
  if((pte = walkpgdir(myproc()->pgdir, (void *) va, 0)) == 0)
    panic("cow handler: pte should exist");
  if(!(*pte & PTE_P))
    panic("cow handler: page not present");

  pa = PTE_ADDR(*pte);
  flags = PTE_FLAGS(*pte);
  if(get_refc(*pte) > 1) { // copy uvm
    if((mem = kalloc()) == 0)
      return;
    memmove(mem, (char*)P2V(pa), PGSIZE);
    *pte = V2P(mem) | flags | PTE_W | PTE_P;

    decr_refc(pa);
  } else { // assert(get_refc(*pte) == 1)
    *pte |= PTE_W;
  }
  lcr3(V2P(myproc()->pgdir));
}
```
page fault 핸들러의 구현체이다.

`rcr2()`를 이용해 페이지 폴트가 발생한 가상주소를 가져온다.

가상 주소가 정상적으로 매핑되어 있다면 다음 과정을 진행한다.
1. 매핑 되어있는 물리주소의 참조횟수가 1보다 큰 경우, 해당 페이지의 복사를 진행하고 가상 주소가 복사된 페이지를 가리키도록 매핑한다.
    - `mappages`함수를 사용하지 않은 이유는 이미 가상주소에 물리 주소가 매핑 되어있는 경우 에러가 발생하기 때문이다.
    - 이후 이전에 매핑되어 있는 물리 주소의 참조 횟수를 1 감소시킨다.

2. 1보다 크지 않은 경우 참조횟수는 1이며, 이 경우 해당 페이지의 read-only를 해제한다.

3. 페이지 테이블 엔트리를 변경했기 떄문에 TLB를 flush한다.

```c
int 
countvp(void)
{
  return PGROUNDUP(myproc()->sz) / PGSIZE;
}
```
현재 프로세스의 user memory에 할당된 가상 페이지의 수를 반환한다.

`PGROUNDUP`을 이용하여 `PGSIZE`단위로 올림한 후 `PGSIZE`로 나누어 페이지 개수를 세어준다.

```c
int 
countpp(void)
{
  pde_t *pde, *pgdir = myproc()->pgdir;
  pte_t *pgtab;
  int cnt = 0, i, j;
  uint va;

  for (i = 0; i < NPDENTRIES; i++) {
    pde = &pgdir[i];
    if (*pde & PTE_P) {
      pgtab = (pte_t*)P2V(PTE_ADDR(*pde));
      for (j = 0; j < NPTENTRIES; j++) {
        va = (i << PDXSHIFT) | (j << PTXSHIFT);
        if(va >= KERNBASE) return cnt;
        if (pgtab[j] & PTE_P)
          cnt++;
      }
    }
  }

  return cnt;
}
```
현재 프로세스의 페이지 테이블에서 유효한 물리 주소가 할당된 페이지 테이블 엔트리 수를 반환한다.

xv6에서는 2-level page table 구조를 가지므로 2중 for문을 이용하여 각 페이지 테이블을 순환한다.

`PTE_P`를 이용하여 해당 entry가 유효한 지 확인할 수 있다.

커널 주소 공간에 매핑된 페이지는 count하지 않는다. 이 때 커널 주소 공간과 user process의 주소 공간을 분리하여야 하는데, 가상 주소 상에서 user 영역은 `KERNBASE`보다 작으므로 이를 이용하여 user mapping page만 셀 수 있다.

```c
int 
countptp(void)
{
  pde_t *pde, *pgdir = myproc()->pgdir;
  int cnt = 0, i;

  for (i = 0; i < NPDENTRIES; i++) {
    pde = &pgdir[i];
    if (*pde & PTE_P) {
      cnt++;
    }
  }

  return ++cnt;
}
```
현재 프로세스의 페이지 테이블에 의해 할당된 페이지의 수를 반환한다.
페이지 디렉토리를 순회하며 유효한 페이지 디렉토리 엔트리의 개수를 센다.

이 때 커널 페이지 테이블 매핑을 저장하는 페이지 테이블도 포함이 되어야 하므로, KERNBASE를 이용하여 구분하지 않는다.

페이지 디렉토리를 위해 사용된 페이지도 포함되어야 하므로 마지막에 1 증가시킨다.

__kalloc.c__
```c
int 
countfp(void)
{
  struct run *r;
  int count = 0;
  
  if(kmem.use_lock)
    acquire(&kmem.lock);

  r = kmem.freelist;
  while(r) {
    r = r->next;
    count++;
  }
  if(kmem.use_lock)
    release(&kmem.lock);
  return count;
}
```
시스템에 존재하는 free page의 개수를 반환한다.

free page의 경우 연결 리스트의 형태로 구현되어 있다.

따라서 리스트의 끝까지 이동하면서 리스트를 순회할 때마다 count를 1 증가시킨다.

`kmem.freelist`라는 공유자원에 접근하므로 `kmem.lock`을 이용하여 동기화 시켜준다.

## 3. Result
- 다음 명령어를 통해 빌드 후, program을 실행한다.
```console
$ make clean
$ make
$ make fs.img
...
$ qemu-system-i386 -nographic -serial mon:stdio -hdb fs.img xv6.img -smp 1 -m 512 # 또는 ./bootxv6.sh 를 이용하여 실행
```

- program 실행 후, 각각의 커맨드를 통해 결과를 확인한다. 실행 결과는 다음과 같다.

### Test0
![result for Test0](./test0.png)
- `countfp`, `countvp`, `countpp`, `countptp`을 사용하여 현재 프로세스의 페이지 정보를 확인하며,`sbrk()`을 호출하여 추가적인 페이지가 알맞게 할당되었는지 확인한다.

- 알맞게 할당된 것을 확인할 수 있다.

### Test1
![result for Test1](./test1.png)
- `fork` 시스템 콜을 통해 자식 프로세스를 생성한 후, 자식 프로세스와 부모 프로세스가 같은 물리 페이지를 가리키고 있는지 페이지 개수의 차이를 통해 확인한다.

- 같은 물리 페이지를 가리키고 있는 것을 확인할 수 있다.

### Test2
![result for Test2](./test2.png)
- `fork` 시스템 콜을 통해 자식 프로세스를 생성한 후, 자식이 부모 프로세스와 공유하고 있는 변수를 수정하여 새로운 물리 페이지를 할당 받는지 확인한다.

- CoW가 정상적으로 작동하는 것을 확인할 수 있다.

### Test3
![result for Test3](./test3.png)

- 10개의 자식 프로세스를 생성하고, 각각의 자식 프로세스는 부모와 공유하는 변수를 수정한다.
- 자식 프로세스의 종료 이후, free page의 적절한 회수가 이루어졌는지 확인한다.

- 정상적으로 회수가 이루어지는 것을 확인할 수 있다.

## 4. Trouble shooting

### 4-1. 무한 부팅

__kalloc.c__
```c
void
kfree(char *v)
{
  ...

  if(refc[P2NUM(pa)])
    refc[P2NUM(pa)]--;

  ...
}
```
`kfree`의 구현 시 처음에는 해당 물리주소의 참조 횟수가 0인지 확인하지 않고 감소시켰다.

하지만 부팅 시 `freerange`를 이용하여 `kfree`를 실행하는데, 이 때 초기에 참조 횟수가 0이고, 이를 감소시키려 하므로 비정상적인 상황이 발생하면서 무한 부팅이 계속 되었다.

따라서 참조 횟수가 0보다 클 때만 감소시킴으로써 해당 문제를 해결할 수 있었다.

### 4-2. countpp

__vm.c__
```c
int 
countpp(void)
{
      ...

      for (j = 0; j < NPTENTRIES; j++) {
        va = (i << PDXSHIFT) | (j << PTXSHIFT);
        if(va >= KERNBASE) return cnt;
        if (pgtab[j] & PTE_P)
          cnt++;
      }
      ...
}
```
초기에는 커널 주소 공간을 따로 생각하지 않고 해당 물리 주소가 유효하다면 count를 1 증가시켰다. 이 경우 커널 주소 공간에 매핑된 페이지도 같은 count되므로 `countvp`의 결과와 차이가 매우 크게 발생하였다.

따라서 `i`,`j`를 이용하여 가상 주소를 구한 후, 가상 주소가 `KERNBASE` 이상일 때 커널 주소 공간이므로 count를 세지 않고 바로 반환시킴으로써 user mapping page 개수만 셀 수 있었다.
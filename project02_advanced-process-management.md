# Advanced Process Management

# 1. 프로젝트 목표

- 기본 xv6 구조에 보다 다양한 기능들, 특히 메모리 관련 요소들을 추가하고 프로세스들을 쉽게 관라할 수 있도록 한다.<br><br> 

# 2. 구현 명세
## 2.1 Administrator Mode
- 프로세스의 실행 모드를 user mode / administrator mode로 구분한다.
- 프로세스가 실행되면 기본 user mode이고, 시스템 콜을 통해 관리자 권할을 획득할 수 있도록 한다.
- 암호는 학번으로 한다.
- 암호가 일치할 시, 0을 반환하고 아닐 시 -1을 반환한다.
<br>

## 2.2 Custom stack size
- exec2 시스템 콜을 만들어, 1 이상 100 이하의 stack용 페이지의 개수를 전달받아 할당한다.
- 가드용 페이지는 반드시 1개를 할당해야된다.
- exe2 시스템 콜은 administrator mode에서만 호출 가능하다.
- 실패 시 -1을 반환한다.
<br>

## 2.3 Per-process memory limit
- 특정 프로세스에 대해 할당받을 수 있는 메모리의 최대치를 지정할 수 있게 한다.
- 프로세스가 처음 생성될 때는, 메모리 제한이 0으로 아무런 제한이 없다.
- 유저 프로세스가 메모리를 추가로 할당받으려 할때 그 프로세스의 memory limit을 넘으려는 경우 변경되지 않도록 해야된다.
- 현재 사용하고있는 메모리보다 제한을 더 작게 설정하려는 경우 -1을 반환한다.
- pid가 존재하지 않는 경우, 입력된 limit이 음수인 경우에 -1을 반환한다.
- 정상적인 동작이라면 0을 반환한다.
<br>

## 2.4 Shared memory
- 여러 프로세스가 동시에 접근할 수 있도록 shared memory를 만든다.
- 각 프로세스가 생성될 때, 해당 프로세스 소유의 shared memory page가 할당된다.
- read는 어떤 프로세스든 가능하지만, write는 소유 프로세스만 가능하게한다.
- 프로세스가 종료될 때 shared memory가 올바르게 회수되어야된다.
- shared memory는 프로세스 구조체의 sz크기에 반영하지 않는다.
<br>

## 2.5 Process manager
현재 실행중인 프로세스들의 세부정보를 확인하고 쉽게 관리할 수 있도록 한다.<br>
pmanager실행 시 password를 입력받아 암호가 일치하는 경우만 실행되도록 한다.
<br>

### 2.5.1 list
- 현재 실행중인 프로세스들의 정보(프로세스의 이름, pid, 실행 후 지난 시간, 스택용 페이지의 개수, 할당받은 메모리의 크기, 메모리의 최대 제한)를 출력한다.
<br>

### 2.5.2 kill < pid >
- pid를 가진 프로세스를 kill한다.
<br>

### 2.5.3 execute < path > < stacksize >
- path의 경로에 위치한 프로그램을 stacksize 개수만큼 스택용 페이지와 함께 실행하게한다.
- 실행한 프로그램의 종료를 기다리지 않고 pmanager는 이어서 실행되어야된다.
<br>

### 2.5.4 memlim < pid > < limit >
- pid를 가진 프로세스의 메모리 제한을 limit으로 한다.
<br>

### 2.5.5 exit
- pmanager를 종료한다.
<br>

# 3. 디자인
## 3.1 Shared memory
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/shared_memory_design.png" width="600px">
<br>
색칠된 부분의 아래부분은 user영역, 윗 부분은 kernel영역을 뜻한다.<br>
shared memory를 kernel영역에 구현하였다.<br>
pagetable의 entry flag를 ~PTE_W 와 PTE_W 로 구분하여 write 가능 여부를 구분하게 하였다.
<br><br>



# 4. 구현
## 4.1 systemcall

user.h

```c
int getadmin(char*);
int exec2(char*, char**, int);
int setmemorylimit(int, int);
char* getshmem(int);
void list_process(void);
```
usys.S

```c
SYSCALL(getadmin)
SYSCALL(exec2)
SYSCALL(setmemorylimit)
SYSCALL(getshmem)
SYSCALL(list_process)
```
defs.h

```c
// proc.c
int				getadmin(char *password);
char*			getshmem(int);
void			list_process(void);
int				setmemorylimit(int pid,int limit);
// exec.c
int				exec2(char*, char**, int);
```
syscall.h

```c
#define SYS_getadmin 27
#define SYS_exec2 28
#define SYS_setmemorylimit 29
#define SYS_getshmem 30
#define SYS_list_process 31
```

syscall.c

```c
extern int sys_getadmin(void);
extern int sys_exec2(void);
extern int sys_setmemorylimit(void);
extern int sys_getshmem(void);
extern int sys_list_process(void);

static int (*syscalls[])(void) = {
[SYS_getadmin] sys_getadmin,
[SYS_exec2]	  sys_exec2,
[SYS_setmemorylimit]   sys_setmemorylimit,
[SYS_getshmem] sys_getshmem,
[SYS_list_process] sys_list_process,
}
```
<br>

## 4.2 초기화

```c
static struct proc*
allocproc(void)
{
	p->mode = 0;
	p->limit = 0;
	p->shared_memory = 0;
	p->stack_count = 1;
	acquire(&tickslock);
	p->ticks = ticks;
	release(&tickslock);
}
```
proc.c 에서 변수들을 초기화해준다. 

```c
int
exec(char *path, char **argv){
	...
	curproc-> stack_count = 1;
  	curproc-> mode = 0;
  	curproc-> limit = 0;
	...
}
```
exec 시스템 콜을 통해 만들어진 프로세스는 mode = 0, memory limit = 0, statck size = 1 로 초기화된다.<br><br>
```c
curproc-> stack_count = stacksize;
curproc-> mode = 0;
curproc -> limit = 0;
```
exec2 시스템 콜을 통해 만들어진 프로세스는 mode = 0, memory limit = 0, statck size = 입력받은 stacksize 로 초기화된다.<br><br>

## 4.3 Administrator Mode

```c
struct proc {
  ...
  int mode;			// user mode or administrator mode
  ...
};
```

proc struct에, process가 user인지 administrator인지 구분하기위해 mode 변수를 선언한다<br><br>
초기값은 0으로 usermode를 뜻하고, administrator는 mode값을 1로 바꿔준다.<br><br>

```c
int
getadmin(char *password)
{
	struct proc *p;
	p = myproc();
	if(!strcmp(password, "2015005141")){
		p->mode = 1;
		return 0;
	}
	return -1;
}
int
sys_getadmin(void)
{
	char *password;
	if(argstr(0,&password) <0)
		return -1;
	return getadmin(password);
}
```

password는 학번으로 하고, 일치할때만 mode를 1로 바꿔준 후 0을 return한다.<br>
그렇지 않다면 -1일 return한다.<br><br>

## 4.4 Custom Stack Size


```c
int
exec2(char *path, char **argv, int stacksize)
{
	if((sz = allocuvm(pgdir, sz, sz + (stacksize + 1)*PGSIZE)) == 0)
    	goto bad;
	clearpteu(pgdir, (char*)(sz - (stacksize + 1)*PGSIZE));
  	sp = sz;
  
}
```

stacksize를 받아, stacksize만큼 스택용 페이지를 할당해준다.<br>
가드용 페이지 1개는 따로 할당한다. ( stacksize + 1 )<br>

```c
int
sys_exec2(void){
	char *path, *argv[MAXARG];
	int stacksize, i;
	struct proc *p = myproc();
	uint uargv, uarg;
	
	if(!p)
		return -1;

	if(argstr(0, &path) < 0 || argint(1, (int*)&uargv) < 0 || argint(2,&stacksize) < 0)
		return -1;

	if(!(p->mode) || stacksize < 1 || 100 < stacksize)
		return -1;


	memset(argv, 0,sizeof(argv));
	for(i=0;;i++){
		if(i >= NELEM(argv))
			return -1;
		if(fetchint(uargv+4*i, (int*)&uarg) < 0)
			return -1;
		if(uarg == 0){
			argv[i] = 0;
			break;
		}
		if(fetchstr(uarg, &argv[i]) < 0)
			return -1;
	}
	return exec2(path, argv, stacksize);
}
```

exec2를 호출한 프로세스가 administrator mode가 아니거나, stacksize가 1미만 100초과 인 경우 프로세스를 실행하지 않고, -1을 return한다.<br><br>

## 4.5 Per-process Memory Limit

```c
struct proc {
  ...
  int limit;				   // memory limit
  ...
};
```
proc struct에, process의 memory limit이 몇인지 저장하기 위해 변수를 선언한다<br><br>

```c
int
setmemorylimit(int pid, int limit)
{    
	int check=1;
    struct proc *p;
    
    if(limit < 0 || !(myproc()->mode))
        return -1;
  acquire(&ptable.lock);
    for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
        if(p->pid == pid){
            check = 0;
            if(p->sz >= limit){
				release(&ptable.lock);
                return -1;
			}
            else{ 
                p -> limit = limit;
                break;
            }
        }
    }
  release(&ptable.lock);
  if(check){
	  return -1;
  }
  return 0;
}

int
sys_setmemorylimit(void)
{
    int pid, limit;
    if(argint(0,&pid)<0)
        return -1;
    if(argint(1,&limit)<0)
        return -1;
    return setmemorylimit(pid,limit);
}

```
input으로 받은 limit값이 음수이거나 호출한 프로세스의 mode가 0이면(user mode이면) -1을 return한다.<br><br>
ptable을 돌며 입력받은 pid와 같은 pid를 가지고있는 프로세스를 찾고, 해당 프로세스가 없다면 -1을 return한다.<br><br>
현재 사용하고있는 메모리 양(p->sz) 과 입력받은 limit을 비교하여, 제한을 작게 설정하려는 경우 -1을 return한다. 이때, lock을 release 해준 후 return한다, <br><br>
이 외의 경우는 정상적으로 동작한 경우이므로 0을 return한다.

```c
int
growproc(int n)
{
  uint sz;
  struct proc *curproc = myproc();
  sz = curproc->sz;

  if(curproc->limit < sz+n && curproc->limit !=0)
	  return -1;

  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  curproc->sz = sz;
  switchuvm(curproc);
  return 0;
}

```
메모리의 size를 확장하려할 때, 학장 이후의 크기 (sz +n)와 확장하려는 프로세스의 limit을 비교해서 확장 시 sz가 limit보다 커진다면 -1을 return한다.<br><br>
현재 프로세스의 limit이 0이라면, 제한 없이 메모리의 size확장이 가능해야되므로 가존 growproc()을 진행한다.<br><br>



## 4.6 Shared Memory

```c
struct proc {
  ...
  char *shared_memory;		   // shared memory address
  ...
};
```
proc struct에, process의 shared memory의 주소값이 몇인지 저장하기 위해 변수를 선언한다<br><br>

```c
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *curproc = myproc();
  char *va;

   ...

  if((va = kalloc()) == 0){
	goto bad;	  
  }
  np->shared_memory = va; 


   ...

bad:
	kfree(np->kstack);
	np->kstack = 0;
	np->state = UNUSED;
	return -1;
}
```
fork 시에 kalloc()을 이용해 kernel영역에 메모리를 할당하고, 이 주소를 shared_memory에 저장한다.

```c
char*
getshmem(int pid)
{
	struct proc *p;
	char *va;

	va=0;
	acquire(&ptable.lock);
	for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
		if(p->pid != 0 && p->pid == pid && p->shared_memory != 0){
			va = p->shared_memory;
			break;
		}
	}
	release(&ptable.lock);

	return va;
}
```
getshmem 시트템콜이 호출 된다면, ptable을 돌며 입력받은 pid를 가지고있는 프로세스를 찾고, 그 프로세스의 shared_memory를 return한다.

```c
char*
sys_getshmem(void)
{
	int pid;
	char *va;
	struct proc *p = myproc();

	if(!p)
		return 0;
	if(argint(0,&pid)<0)
		return 0;

	va = getshmem(pid);
	if(va==0)
		return 0;

	pde_t *pde;
	pde_t *pgtab;
	pde_t *pgdir;
	pde_t *pte;

	pgdir = p->pgdir;
	pde = &pgdir[PDX(va)];
	if(*pde & PTE_P){
		pgtab = (pte_t*)P2V(PTE_ADDR(*pde));
	}
	else{
		cprintf("error at getshmem\n");
		if((pgtab = (pte_t*)kalloc()) == 0){
			return 0;
		}
		memset(pgtab, 0, PGSIZE);
		*pde = V2P(pgtab) | PTE_P | PTE_W | PTE_U;
	}
	pte = &pgtab[PTX(va)];
	*pte = *pte | PTE_U;

	if(pid != p->pid)
		*pte = *pte & ~PTE_W;
	return va;
}
```
처음 shared memory가 만들어질 때, pagetable의 entry flag는 ~PTE_U & PTE_W 로 초기화가 되어있다. (즉, 모두가 write 가능하다.)<br>
때문에 이를 PTE_U로 바꿔주고, 이 페이지의 소유자가 아니라면 (pid != p->pid 라면), ~PTE_W로 바꾸어주어 write가 불가능하게 한다.<br><br>

```c
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;
  char *va;
  
  ...

  pde_t *pde;
  pde_t *pgtab;
  pde_t *pgdir;
  pde_t *pte;

  va= curproc->shared_memory;

  if(va == 0)
	  goto skip_free_shared_memory;

  acquire(&ptable.lock);
  for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
	  if(p->pid != 0 && p->shared_memory !=0 && p->pgdir != 0 && p->pid != curproc->pid){
		  pgdir = p->pgdir;
		  pde = &pgdir[PDX(va)];
		  if(*pde & PTE_P){
			  pgtab = (pte_t*)P2V(PTE_ADDR(*pde));
		  }
		  else
			  continue;
		  pte = &pgtab[PTX(va)];
		  *pte = *pte | PTE_W;
		  *pte = *pte & ~PTE_U;
	  }
  }
  release(&ptable.lock);
  kfree(va);

skip_free_shared_memory:
  acquire(&ptable.lock);

  // Parent might be sleeping in wait().
  wakeup1(curproc->parent);

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}

```

프로세스가 종료될 때, 다른 프로세스들의 ptable을 돌며 자신의 shared memory를 가르키는 pagetable의 entry flag를 ~PTE_U & PTE_W로 다시 초기화해준다.<br><br>



## 4.7 Process Manager

pmanager.c 파일을 생성하여 프로그램을 실행할 수 있도록 Makefile에 추가한다.<br><br>

```c
printf(1, "Input password: ");
gets(password, 15);
password[strlen(password) - 1] = 0;

if(getadmin(password) == -1) {
	printf(1, "get admin failed\n");
	exit();
}
```
pmanager를 시작할 때, 암호를 물어보고 getadmin 시스템 콜을 사용하여 관리자 권한을 획득해야만 실행될 수 있도록 한다.<br><br>

```c
int
getcmd(char *buf, int nbuf)
{
	printf(2, "> ");
	memset(buf, 0, nbuf);
	gets(buf, nbuf);
	
	if(buf[0] == 0)
		return -1;
	return 0;
}
int
main(){
	...
	while(getcmd(buf, sizeof(buf)) >= 0) {
		... 
	}
}
```
getcmd를 이용하여 exit가 들어오기 전까지 한 줄씩 명령어를 입력받아 실행한다.<br><br>

### 4.7.1 list

pmanager.c
```c
else if(buf[0] == 'l' && buf[1] == 'i' && 
				buf[2] == 's' && buf[3] == 't' && 
				(buf[4] == ' ' || buf[4] == '\n')) {
			list_process();
		} 
```

proc.c<br>
```c
void
list_process(void)
{
	struct proc *p;
	int cur_ticks=0;

	acquire(&tickslock);
	cur_ticks = ticks;
	release(&tickslock);

	
	cprintf("NAME          | PID |  TIME  | STACK PAGES | MEMORY (bytes) |  MEMLIM (bytes)\n");
	acquire(&ptable.lock);
	for(p=ptable.proc; p < &ptable.proc[NPROC]; p++){
		if(p->pid != 0 && p->killed != 1){
			// print name
			int count = strlen(p->name);
			count = 15 - count;
			cprintf("%s",p->name);
			for(int i = 0; i < count; i++){
				cprintf(" ");	
			}
			// print pid
			
			count = 3;
			int num = p->pid;
			while(num >= 10){
				num /= 10;
				count--;
			}
			for(int i=0; i< count; i++){
				cprintf(" ");
			}
			cprintf("%d",p->pid);
			cprintf(" ");

			// print time
			int time_passed = cur_ticks - p->ticks;
			aligned_print(time_passed);

			// print stack size
			cprintf("   ");
			aligned_print(p->stack_count);

			// print memory size
			cprintf("      ");
			aligned_print(p->sz);
			
			// print memory limit
			cprintf("      ");
			aligned_print(p->limit);
			cprintf("\n");
		}
	}
	release(&ptable.lock);
	cprintf("\n");
}

int
sys_list_process(void)
{
	list_process();	
	return 1;
}
```

```c
void
aligned_print(int num)
{
	int count = 7;
	int original = num;
	cprintf(" ");
	while(num >= 10){
		num /= 10;
		count--;
	}
	for(int i=0; i< count ; i++){
		cprintf(" ");	
	}
	cprintf("%d", original);
	cprintf("  ");
}
```

list가 입력되면 현재 실행중인 프로세스의 이름, pid, 실행 후 지난 시간, 스택용 페이지의개수, 할당받은 메모리의 크기, 메모리의 최대 제한을 출력한다.<br><br>
aligned_print를 통해 list로 출력된 값들이 열을 유지하도록 한다.<br><br>
ptable을 탐색할 때, "p->killed != 1" 인 프로세스들만을 탐색하여 실행중인 프로세스들만 출력되도록 한다. 
<br><br><br>

### 4.7.2 kill < pid >

```c
else if(buf[0] == 'k' && buf[1] == 'i' && 
				buf[2] == 'l' && buf[3] == 'l' && 
				buf[4] == ' ') {
			int index = 5;
			int pid = 0;

			if(buf[index] == ' ' || buf[index] == '\n') {
				printf(1, "Usage: kill <integer_number>\n");
				continue;
			}

			while(48 <= buf[index] && buf[index] <= 57) {
				pid = pid * 10;
				pid += buf[index] - 48;
				index++;
			}

			if(buf[index] != ' ' && buf[index] != '\n') {
				printf(1, "Usage: kill <integer_number>\n");
				continue;
			}

			if(kill(pid) == -1) {
				printf(1, "failed to kill\n");
			} 
			else {
				printf(1, "kill success\n");
				printf(1,"\n");
			}
		} 
```
kill이 입력되면 kill(pid)를 통하여 해당 pid를 가진 프로세스를 kill한다.<br>
성공 시 success message를 출력하고, integer가 아닌 pid, kill 뒤에 형식이 다른 명령어 등을 입력했을 때 에러 메세지를 띄운다.<br><br><br>

### 4.7.3 execute < path > < stacksize >

```c
else if(buf[0] == 'e' && buf[1] == 'x' && 
				buf[2] == 'e' && buf[3] == 'c' && 
				buf[4] == 'u' && buf[5] == 't' && 
				buf[6] == 'e' && buf[7] == ' ') {
			int index = 8;
			int stacksize = 0;
			int pid;
			char path[BUFSIZE];
			int path_index = 0;

			while(buf[index] != ' ' && buf[index] != '\n') {
				if(index > 40) {
					buf[index] = '\n';
					break;
				}				
				path[path_index] = buf[index];
				path_index++;
				index++;
				path[path_index] = '\0';
			}

			argv[0] = path;
			argv[1] = 0;
			if(buf[index] == '\n') {
				printf(1, "Usage: execute <path> <stacksize>\n");
				continue;
			}

			index++;
			if(buf[index] == ' ' || buf[index] == '\n') {
				printf(1, "Usage: execute <path> <stacksize>\n");
				continue;
			}

			while(48 <= buf[index] && buf[index] <= 57) {
				stacksize *= 10;
				stacksize += buf[index] - 48;
				index++;
			}

			if(buf[index] != ' ' && buf[index] != '\n') {
				printf(1, "Usage: execute <path> <stacksize>\n");
				continue;
			}

			pid = fork();

			if(pid == 0) {
				pid = fork();
				if(pid == 0) {
					if(getadmin(password) == -1) {
						printf(1, "get admin failed\n");
						exit();
					}

					exec2(argv[0], argv, stacksize);
					printf(1, "failed to exec\n");
				} 
				else if(pid < 0) {
					printf(1, "fork failed\n");
				}
				exit();

			} 
			else if(pid > 0) {
				wait();
			} 
			else {
				printf(1, "failed to fork\n");
			}
		} 
```
execute < path > < stacksize >를 입력받으면 exec2(char *path, char **argv, int stacksize) 함수를 이용하여 stacksize 개수만큼의 스택용 페이지와 함께 실행해준다.<br><br>
잘못된 입력을 할 경우 에러메세지를 띄워준다.<br><br>
```c
int
main() 
{
	 ...
	while(getcmd(buf, sizeof(buf)) >= 0) {
		
		if(buf[0] == 'e' && buf[1] == 'x' && 
				buf[2] == 'i' && buf[3] == 't' && 
				(buf[4] == ' ' || buf[4] == '\n')) {
		...
		} 

		// list
		else if(buf[0] == 'l' && buf[1] == 'i' && 
				buf[2] == 's' && buf[3] == 't' && 
				(buf[4] == ' ' || buf[4] == '\n')) {
		 ...
		} 

		// kill

		else if(buf[0] == 'k' && buf[1] == 'i' && 
				buf[2] == 'l' && buf[3] == 'l' && 
				buf[4] == ' ') {
	         ...
		} 

		// execute
		else if(buf[0] == 'e' && buf[1] == 'x' && 
				buf[2] == 'e' && buf[3] == 'c' && 
				buf[4] == 'u' && buf[5] == 't' && 
				buf[6] == 'e' && buf[7] == ' ') {
		...
	
	        } 

		// memlim
		else if(buf[0] == 'm' && buf[1] == 'e' && 
				buf[2] == 'm' && buf[3] == 'l' && 
				buf[4] == 'i' && buf[5] == 'm' &&
				buf[6] == ' ') {
		  ...
		} 

		// no input
		else if(buf[0] == '\n') {
		}

		// wrong input
		else {
			printf(1, "command not found\n");
		}
	}

	exit();

}
```

pmanager 자체가 wait()을 하지 않기 때문에, 실행한 프로그램의 종료를 기다리지 않고, pmanager는 이어서 실행된다.<br><br>


### 4.7.4 memlim < pid > < limit >

```c
else if(buf[0] == 'm' && buf[1] == 'e' && 
				buf[2] == 'm' && buf[3] == 'l' && 
				buf[4] == 'i' && buf[5] == 'm' &&
				buf[6] == ' ') {
			int index = 7;
			int memsize = 0;
			int pid = 0;

			if(buf[index] == ' ' || buf[index] == '\n') {
				printf(1, "Usage: memlim <pid> <limit>\n");
				continue;
			}

			while(48 <= buf[index] && buf[index] <= 57) {
				pid *= 10;
				pid += buf[index] - 48;
				index++;
			}

			if(buf[index] != ' ') {
				printf(1, "usage: memlim <pid> <limit>\n");
				continue;
			}

			index++;	

			if(buf[index] == ' ' || buf[index] == '\n') {
				printf(1, "Usage: memlim <pid> <limit>\n");
				continue;
			}

			while(48 <= buf[index] && buf[index] <= 57) {
				memsize *= 10;
				memsize += buf[index] - 48;
				index++;
			}

			if(buf[index] != ' ' && buf[index] != '\n') {
				printf(1, "usage: memlim <pid> <limit>\n");
				continue;
			}

			if(setmemorylimit(pid, memsize) == -1) {
				printf(1, "setmemorylimit failed!\n");
			} 
			else {
				printf(1, "set memory limit success!\n");
				printf(1, "\n");
			}		
		} 
```

memlim < pid >< limit >이 입력되면, setmemorylimit(pid, memsize)를 이용해서 메모리 제한을 limit으로 설정한다.<br><br>

성공 시 "set memory limit success!" 메시지를 띄워주고, 잘못 입력하는 등의 오류 시 오류 메세지를 띄워준다<br><br><br>

### 4.7.5 exit

```c
if(buf[0] == 'e' && buf[1] == 'x' && 
				buf[2] == 'i' && buf[3] == 't' && 
				(buf[4] == ' ' || buf[4] == '\n')) {
			printf(1,"Bye!\n");
			break;
		} 
```
exit 명령어 입력 시, break로 while문을 빠져나가고 아래 exit()를 통해 pmanager를 종료한다.


<br><br><br>

# 5. 실행방법
1. xv6-public 폴더에서 "make clean"을 입력한다.
4. 이후 "make fs.img"를 입력해준다.
5. " ./run_xv6.sh "로 프로그램을 실행시켜준다.
6. pmanager를 실행하고 싶다면, pmanager를 입력해준다.

# 6. 실행결과

## 6.1 Administrator Mode
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/admin_test.png" width = "400px">
<br>
p2_admin_test 실행<br>
<br>
password를 정확히 입력했을 시 getadmin, setmemorylimit가 0을 return하고 exec2가 정상동작한다<br>
다른 password를 입력했을 시 모두 -1을 return하고 있다.
<br><br>

## 6.2 Custom Stack Size
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/p2_stack_test_1.png" width = "600px">
<br>
p2_stack_test 실행.<br>
<br>
stacksize를 1로 주었을 때와 3으로 주었을 때, depth에 차이가 남을 알 수 있다.<br>
<br>
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/p2_stack_test_error.png" width = "600px">
<br><br>
stacksize로 1미만 100초과로 준 경우 오류가 발생한다.
<br><br>

## 6.3 Per-process Memory Limit
<img src= "https://github.com/yeonsoochoi/OS/blob/master/images/project02/p2_memory_limit.png" width = "600px">
<br>
p2_memory_test 실행.<br>
<br>
처음 실행 후 list로 파일 정보를 출력해보면 p2_memory_test의 memory size가 45056이었지만, 시간이 지난 후 list시 77824로 증가함을 볼 수 있다.<br>
이후 memlim을 통해 limit을 100000으로 설정후, memory size가 그 이상 커지려 하면 더이상 커지지 않게 됨을 볼 수 있다.<br><br>
<img src= "https://github.com/yeonsoochoi/OS/blob/master/images/project02/p2_memory_limit_2.png" width = "600px">
<br><br>
memory를 현재 사용중인 메모리보다 큰 수로 지정한다면, limit지정이 되지만, 더 작은 수로 지정하려하면 실패함을 볼 수 있다.
<br>
존재하지 않는 pid를 입력하거나 limit으로 음수를 입력할 때에도 실패함을 볼 수 있다.

## 6.4 Shared Memory
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/p2_shmem.png" width = "600px">
<br>
p2_shemem_test 실행<br><br>
예제와 같이 올바르게 시행됨을 볼 수 있다.(p2_shmem_test.c 참조)<br><br>

## 6.5 Process Manager
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/pmanager.png" width = "600px">
<br><br>
처음 Input password가 알맞는 학번인 경우에만 pmanager를 실행할 수 있다.<br><br>
list 입력 시 프로세스의 이름, pid, 실행 후 지난 시간, 스택용 페이지의 개수, 할당받은 메모리의 크기, 메모리의 최대 제한을 확인할 수 있다.<br><br>
execute 명령어로 path경로에 위치한프로그램을 실행한다.<br><br>
memlim으로 memory limit값을 정할 수 있다.<br><br>
kill 명령어로 실행중인 프로세스를 끝낼 수 있다.<br><br>
exit 명령어로 pmanager를 종료할 수 있다.<br><br>

## 6.6 추가
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/additional_1.png" width = "600px">
<br><br>
프로세스가 실행중엔 list시 그 목록에 나타나지만, 프로세스가 끝나면 목록에서 사라짐을 볼 수 있다.<br><br>
<img src="https://github.com/yeonsoochoi/OS/blob/master/images/project02/additional_2.png" width = "600px">
<br><br>
list로 확인해보면, p2_stack_test 실행 시 입력한 값에 따라 stak pages가 바뀌는 것을 볼 수 있다.<br><br>



# 7. 트러블 슈팅

## 7.1 setmemorylimit ptable lock

setmemorylmit 함수에서, ptable을 순회하는 for문 앞,뒤로 lock을 acquire하고 release했으나 오류가 발생했다. 이는 중간에 return시 lock이 release 되지 않아 발생하는 문제였고, return 직전에 ptable lock을  release해주어 해결할 수 있었다.<br><br>

## 7.2 Makefile 오류

test파일들을 실행하기 위해 Makefile에 파일을 추가 후 make를 했으나, make fs.img에서 오류가 발생하였다.<br>
이는 make하는 파일들( UPROGS ,  EXTRA=\ 에 추가하는 파일들)의 개수를 조절하여 해결할 수 있었다.
<br><br>

## 7.3 test file 오류

stack size마다 page fault가 언제 발생하는지 test하기 위해 재귀함수를 호출하는 test file을 사용하였는데, stack size를 아무리 바꾸어도 pagefault가 발생하지 않았다. ubuntu 환경에서 test를 진행하다 오류가 생기는 것이 아닐까 하여 여러버전의 새로운 ubuntu를 깔아 다시 실행해 보았지만 계속해서 같은 문제가 발생하였다.<br>
이는  컴파일러가 최적화로, 재귀 호출 시 마다 배열을 추가하지 않고 기존의 메모리를 지우고 다시 같은 공간을 활용하기 때문에 발생 한 일이었다.<br>
이를 해결하기 위해 재귀 호출 시 마다 배열의 주소를 한 번 출력하는 문장을 추가하였다.
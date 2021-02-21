# 1. Xv6 scheduler 개요
- 스케쥴링은 다중프로그램 운영체제의 기본이 되며 실행가능한 프로세스 중 가장 적합한 프로세스를 선택하여 실행한다.<br> 
이를 통해 운영체제가 주어진 자원을 더 효율적으로 사용할 수 있도록 한다.
- xv6에서는 기본적으로 Round-Robin방식의 스케줄러를 사용하고 있다

# 2. 구현 명세
## 2.1 Multilevel queue scheduler
스케줄러는 2개의 큐로 이루어진다.<br>
### - Round-robin<br>
- pid가 짝수인 프로세스들은 round robin으로 스케줄링된다.
### - FCFS
- pid가 홀수인 프로세스들은 FCFS로 스케줄링됩니다.<br>
- pid가 홀수인 프로세스들 끼리는 pid가 작은 것 부터 먼저 스케줄링 되어야 된다.
### - 우선순위 
- Round robin 큐가 FCFS보다 우선순위가 높다<br>
(짝수 프로세스가 항상 먼저 스케쥴링)
<br><br><br>

## 2.2 MLFQ scheduler
- k가 make시 옵션으로 주어지고, k개의 큐로 이루어진 k-lebel feedback queue이다. (L0 ~ Lk-1)
- k는 2이상 5이하의 정수이다.
- 큐의 번호가 작을수록 우선순위가 높다.
- i번 큐는 2i+4 ticks의 time quantum을 가진다.
- 처음 실행되는 프로세스는 모두 가장 높은 레벨의 큐(L0)에 들어간다.
- 같은 큐 내에서는 priority가 높은 프로세스가 먼저 스케줄링 되며, priority는 프로세스마다 별개로 존재하고 0이상 10 이하의 정수이다.<br>
(priority값이 클수록 우선순위가 높고, 처음 0으로 설정한다.)
- priority의 값을 set priority 시스템 콜을 사용하여 지정한다. (4.1) 
- 타이머 인터럽트나 yield, sleep 등을 통해 스케줄러에게 실행 흐름이 넘어오면, RUNNABLE한 프로세스가 존재하는 큐 중 가장 높은레벨의 큐 (큐 번호가 낮은 큐)를 선택한다.
- 이때, yield나 sleep 시스템 콜을 사용 한 프로세스는 작업을 마친 것으로 간주하여 L0큐로 올라가며 실행시간도 초기화된다.
- 각 큐는 마지막으로 실행한 프로세스가 아직 time quantum이 남아있다면 그 프로세스를 이어서 스케줄링한다.<br>
자신의 time quantum을 모두 사용했다면, priority가 가장 높은 프로세스를 선택하여 스케줄링한다.
- 100 ticks가 지나거나, 스케줄링이 될 프로세스가 없을 때 마다 모든 프로세스들은 L0로 올라가고 실행 시간이 초기호된다.
<br><br>

# 3. 디자인
## 3.1 Multilevel queue scheduler

- 흐름도<br>
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/multilevel_scheduling.png" width="600px">

scheduler가 호출되면 먼저 pid가 짝수인 프로세스가 있는지 확인한다. pid가 짝수인 프로세스가 존재한다면 그 프로세스들에게 cpu를 할당한다.<br>
pid가 짝수인 프로세스가 없다면, pid가 홀수인 프로세스만 존재한다는 것이므로 FCFS로 스케줄링 하기 위해서 현재 pid가 가장 작은 프로세스에게 cpu를 할당한다.
<br><br>

## 3.2 MLFQ scheduler
- 흐름도<br>
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_scheduling.png" width="600px">

scheduler가 호출되면 q0에서 q(k-1)까지 큐를 q0부터 순서대로 확인한다. 큐가 모두 비어있다면 priority boosting을 시행하고, 비어있지 않은 큐를 발견하는 순간 해당 큐에서 priority가 가장 높은 프로세스를 찾는다.<br>
프로세스의 ticks과 해당 큐의 time quantum을 비교하여, time quantum을 모두 사용하지 않았다면 해당 프로세스에게 cpu를 할당한다. 모두 사용했다면 해당 큐가 마지막 큐인지 아닌지를 확인한다.<br>
마지막 큐가 아니라면 해당 프로세스를 다음 큐로 이동시키고, 마지막 큐라면 해당 프로세스를 priority boosting이 일어나기 전까지 스케줄링이 일어나지 않도록 한다.<br>
사용자가 system call로 sleep이나 yield를 호출하게 되면, 호출한 프로세스의 ticks를 0으로 초기화 하고, 큐 level을 q0로 초기화 한 후 scheduler를 호출한다.
<br><br>


# 4. 구현
## 4.1 systemcall
user.h
```c
void yield(void);
int getlev(void);
int setpriority(int, int);
```
usys.S
```c
SYSCALL(yield)
SYSCALL(getlev)
SYSCALL(setpriority)
```
defs.h
```c
void            yield(void);
int		getlev(void);
int		setpriority(int,int);
```
syscall.h
```c
#define SYS_yield 23
#define SYS_getlev 24
#define SYS_setpriority 25
```

syscall.c
```c
extern int sys_yield(void);
extern int sys_getlev(void);
extern int sys_setpriority(void);

static int (*syscalls[])(void) = {
[SYS_yield]   sys_yield,
[SYS_getlev]  sys_getlev,
[SYS_setpriority] sys_setpriority,
}
```
systemcall함수들은 proc.c에 구현이 되어있으며 내용은 아래와 같다.
<br><br>

### 4.1.1 yield
``` c
void
yield(void)
{ 
  acquire(&ptable.lock); 
  myproc()->state = RUNNABLE;
  sched();
  release(&ptable.lock);
}

int 
sys_yield(void)
{
	yield();
	return 0;
}
```
다음 프로세스에게 cpu를 양보한다<br>
<br>

### 4.1.2 getlev
``` c
int 
getlev(void)
{
	int q_lev;
	struct proc *p = myproc();
	q_lev = p -> queue;
	return q_lev;
}

int
sys_getlev(void)
{
	int lev;
	lev = getlev();
	return lev;	
}
```
프로세스가 속한 queue level을 반환한다<br>
<br>

### 4.1.3 setpriority
```c
int
setpriority(int pid, int priority)
{
    struct proc *p;
    struct proc *current_p = myproc();
    int onoff = 1;
  	 
    if(priority < 0 || priority > 10){
        return -2;
    }
    for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
        
	if(p->pid == pid && p->pid > 0)
            onoff = 0;
    }
	if(onoff)
	    return -1;
	
	onoff = 1;
	for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
        
		if(current_p && p->pid == pid && p->ppid == current_p->pid){
			onoff = 0;
			break;
		}
    }
	if(onoff)
		return -1;
  
    acquire(&ptable.lock);
    p->priority = priority;
    release(&ptable.lock);
    return 0;
}

int
sys_setpriority(void)
{
    int pid, priority;
    if(argint(0,&pid) < 0)
        return -1;
    if(argint(1,&priority) < 0)
	return -1; 
    return setpriority(pid, priority);
}
```
pid와 priority를 인자로 받아, 함수를 호출한 프로세스의 자식이라면 해당 pid를 가지는 프로세스의 priority를 설정하고 0을 반환한다.<br>
pid가 존재하지 않거나, 해당 pid를 가지는 프로세스가 자식 프로세스가 아니라면 -1을 반환한다.<br>
입력된 priority가 0이상 10이하의 정수가 아니라면 -2를 반환한다.<br>
<br>

## 4.2 변수 설정
### proc 구조체

```c
struct proc {
    
    ...

  int priority;
  uint ticks;
  enum queueLevel queue;
  int lastqueue;
  int ppid;
};
```
여기서 lastqueue는 이 프로세스가 마지막 큐에서 time quantum을 모두 사용하였는지 확인을 위한 변수로, 초기값은 0으로 설정하고, 마지막 큐에서 time quantum을 모두 사용했다면 이를 1로 바꾼다.
<br><br>

### defs.h extern 변수
```c
extern enum     queueLevel queue_L;
extern const int time_limit;
```

### trap.c
```c
const int time_limit = 100;
enum queueLevel queue_L;
int quantum[5]={ 4, 6, 8, 10, 12};
```

## 4.3 Makefile
### 4.3.1 test file 추가방법(실행 방법)
테스트 파일의 이름이 test.c라면 Makefile파일에 다음과 같이 추가해준다.
```c
UPROGS=\
    ...
	
    _test\
    
    ...
```
```c
	
EXTRA=\
    mkfs.c ulib.c user.h cat.c echo.c forktest.c grep.c kill.c\
	...
	... test.c\
    README dot-bochsrc *.pl toc.* runoff runoff1 runoff.list\
	.gdbinit.tmpl gdbutil\

```
<br><br>
#### 4.3.2 make의 인자로 분기 방법
다음과 같이 메크로를 추가한다.
```c
SCHED_POLICY = DEFAULT
MLFQ_K = 0
```

이후 flag를 통해 인자를 이용하여 분기할 수 있도록 한다.
```c
CFLAGS += -g -Wall -D $(SCHED_POLICY) -D MLFQ_K=$(MLFQ_K)
```
<br><br>

## 4.4 Multilevel queue scheduler

```c
#ifdef MULTILEVEL_SCHED
	struct proc *p;
  	struct cpu *c = mycpu();
  	struct proc *choice = ptable.proc;
  	c->proc = 0;
  	int check = 0;
  	for(;;){
    	sti();
    
		acquire(&ptable.lock);
		check = even_exist();
    	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
	  		choice = p;
			if(p-> state != RUNNABLE)
				continue;
	 
	  		if(p->pid == 1 || p->pid ==2){
				choice = p;
	  		}
	  		else if(check){
		 		if((p->pid) %2 != 0)
			 		continue;
			 	choice = p;
	  		}		 
	  		else
				choice = min_odd_pid();


	  		c->proc = choice;
      		switchuvm(choice);
      		choice->state = RUNNING;

      		swtch(&(c->scheduler), choice->context);
      		switchkvm();

      		c->proc = 0;
	  	}
		release(&ptable.lock);
	}
```
- even_exist() 함수를 이용하여 ptable에 pid가 2가 아닌 짝수이고, state가 RUNNABLE인 프로세스가 있는지 확인한다.<br>
pid=2인 프로세스는 쉘이 돌아가기 때문에 제외해준다.<br>
존재하면 1, 존재하지 않으면 0을 return한다.

```c
int
even_exist(void)
{
	struct proc *p;
	int count = 0;
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if((p->pid) % 2 == 0 && p->state == RUNNABLE && (p->pid) != 2){
			count++;
		}
	}
	if(count == 0)
		return 0;
	return 1;
}
```

- pid가 1과 2는 프로그램 실행 시 필요하기에 일반 RR으로 처리해준다.
- ptable에 짝수가 있고, 현재 프로세스의 pid가 짝수라면 그 프로세스에 cpu를 할당해준다.
- ptable에 짝수가 없다면 min_odd_pid()를 이용해서 pid가 홀수이고, RUNNABLE인 프로세스들 중 가장 작은 값을 가진 프로세스를 반환한다.<br>
FCFS는 먼저 온 프로세스(pid가 작다)가 먼저 처리되어야 되기 때문에, pid가 작은 프로세스들에게 우선적으로 cpu를 할당한다.<br>

```c
struct proc*
min_odd_pid(void)
{
	struct proc *p;
	struct proc *return_p = ptable.proc;
	int min = 9999999;
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if((p->pid) < min && (p->pid) > 2 && (p->pid)%2 == 1 && p->state == RUNNABLE){
			min = p -> pid;
			return_p = p;
		}
	}
	return return_p;
}
```
<br><br>

## 4.5 MLFQ
### 4.5.1 proc.c

```c
#elif MLFQ_SCHED
	struct proc *p;
	struct proc *tmp=0;
	struct proc *choice=0;
	struct cpu *c = mycpu();
	
	c->proc = 0;
	for(;;){
		sti();

		acquire(&ptable.lock);
		
		for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
			if(p->state != RUNNABLE)
				continue;
			int num=0;

			if(p-> pid == 1 || p->pid ==2){
				choice = p;
			}

			else{ 	
				num = check_queuenum();
						
				if(num == -1)
					priority_boosting_nolock();
				else{
                                     tmp = select_p(num); 
				     if(tmp -> ticks > ((2*num)+4)){ 
						
                                          if(num != MLFQ_K){ 
						tmp->queue = num+1;
                                                tmp->ticks = 0;
                                          } 
					  else tmp->lastqueue = 1;
					  continue;
				      }
				      else{ 
						choice = tmp;
				      }
				}
			}
			c->proc = choice;
      		        switchuvm(choice);
      		        choice->state = RUNNING;

      		        swtch(&(c->scheduler), choice->context);
      		        switchkvm();
			c->proc = 0;
		}
		release(&ptable.lock);
	}
```

- Multilevel scheduler 과 마찬가지로, pid가 1과 2는 프로그램 실행 시 필요하기에 일반 RR으로 처리해준다.
- check_queuenum()을 이용해서, 현재 비어있지 않은 큐 중 가장 우선순위가 높은 큐의 번호를 반환한다. 큐가 비어있다면 -1을 반환한다.

```c
int
check_queuenum()
{
	struct proc *p;
	int count = 0;
	int highest = 8;
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if((p->queue) < highest && p->state == RUNNABLE && p->pid != 1 && p->pid !=2 && p->lastqueue== 0){
			highest = p->queue;
			count++;
		}
	}
	if(count == 0)
		return -1;
	return highest;
}
```

- 모든 큐가 비어있어 -1이 반환되었다면(실행 될 프로세스가 없다면) priority_boosting_nolock()을 호출하여 모든 프로세를 초기화해준다.<br>
함수 호출 시 이미 lock을 획득 한 상태이므로, 함수 내에서 lock을 따로 설정해주지 않는다.

```c
void
priority_boosting_nolock(void)
{
	struct proc *p;
	
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if(p->queue != L0 && p->pid > 0){
			if(p-> state == RUNNING || p->state == RUNNABLE){
				p->queue = L0;
				p->ticks = 0;
				p->state = RUNNABLE;
				p->lastqueue = 0;
			}
		}			
	}
}
```

- 모든 큐가 비어있지 않다면, check_queuenum()에서 반환된 큐의 번호에 속해있는 프로세스들 중, priority가 가장 높은 프로세스를 select_p()를 이용하여 찾는다.

```c
struct proc*
select_p(int num)
{
	struct proc *p;
	struct proc *return_p=0;
	int max = -2;

	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if((p->priority) >= max && (p->state) == RUNNABLE && (p->queue) == num 
			&& !(p->lastqueue) && p->pid != 1 && p->pid !=2){
				max = p->priority;
				return_p = p;
		}
	}
	return return_p;
	
}
```

- 이전에 마지막으로 시행된 프로세스가 큐에 남아있다면, 그 프로세스의 priority는 같은 큐에 속해있는 다른 프로세스들 보다 priority가 높을 것이다.<br> 
마지막으로 시행된 프로세스의 ticks가 time_quantum보다 크다면 ( tmp -> ticks > ((2*num)+4) ) 프로세스가 속해있는 위치를 확인한다.<br> 
마지막 큐에 위치해있다면, L(k-1)에서 사용된 프로세스가 time quantum을 모두 사용 한 것이므로 priority boosting이 되기 전까지 스케줄링이 안되게 하기 위해서 lastqueue를 1로 바꿔준다.<br>
마지막 큐가 아니라면 프로세스를 하위 큐로 내려준 후 실행 시간을 초기화해준다. <br>
마지막으로 시행된 프로세스의 ticks가 time_quantum보다 작다면 해당 프로세스를 이어서 실행하기 위해 해당 프로세스에게 cpu를 할당해준다.

### 4.5.2 trap.c

```c
 switch(tf->trapno){
  case T_IRQ0 + IRQ_TIMER:
    if(cpuid() == 0){
      
      ...

	  if(myproc())
	  	myproc()->ticks++;
      ...
```

현재 프로세스의 실행시간 tick을 1씩 증가시켜준다.

```c
#ifdef MLFQ_SCHED
	  
	if(tf->trapno == T_IRQ0 + IRQ_TIMER &&( (ticks%time_limit) == 0)){
		priority_boosting();
	}

	else{
  		for(int i = 0 ; i< MLFQ_K ; i++){
	  
	  		if( i == MLFQ_K - 1){	  
	  			if(myproc() && myproc() -> state == RUNNING && tf->trapno == T_IRQ0 + IRQ_TIMER
			  	&& myproc()->queue == i && myproc()->ticks > quantum[i]){
					myproc()->ticks = 0;
		  			yield_MLFQ_last_Level(i);
  	  			}
	  		}	


	  		else if(myproc() && myproc() -> state == RUNNING && tf->trapno == T_IRQ0 + IRQ_TIMER
		  			&& myproc()->queue == i && myproc()->ticks > quantum[i]){
				myproc()->ticks = 0;
		  		yield_MLFQ(i);
  	  		}
  		}
	}

    if(myproc() && myproc()->killed && (tf->cs&3) == DPL_USER)
    	exit();
 
#endif
```

- 전체 ticks이 100의 배수라면 모든 프로세스들을 L0로 올리고, 각 ticks을 0으로 초기화되는 priority_boosting()을 호출한다.<br>
bosting 시 priority는 고려하지 않는다. priority를 유지한 상태로 L0로 올리더라도 같은 큐 내에 있던 프로세스들 끼리는 결국 priority가 높은 순서대로 스케줄링 되기 때문이다.

```c
void
priority_boosting(void)
{
	struct proc *p;
	acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
		if(p->queue != L0 && p->pid > 0){
			if(p-> state == RUNNING || p->state == RUNNABLE){
				p->queue = L0;
				p->ticks = 0;
				p->state = RUNNABLE;
				p->lastqueue = 0;
			}
		}		
	}
	release(&ptable.lock);
}
```

- 프로세스의 ticks이 해당 큐의 time quantum을 넘겼으면 프로세스의 실행시간을 초기화하고, 하위 큐로 프로세스를 이동시키는 yield_MLFQ(i)를 호출한다.

```c
void
yield_MLFQ(int queuelevel)
{
	acquire(&ptable.lock);
	myproc()->state = RUNNABLE;
	myproc()->queue = queuelevel+1;
	sched();
	release(&ptable.lock);
}
```

- 프로세스가 마지막 큐에 있다면 yield_MLFQ_last_Level(i)을 호출하여 lastqueue를 1로 바꾸고, 자신의 cpu사용을 넘긴다.

```c
void
yield_MLFQ_last_Level(int queuelevel)
{
    myproc()->lastqueue = 1;
	yield();	
}
```

4.5.3 syscall.c

```c
void
syscall(void)
{
  int num;
  struct proc *curproc = myproc();

  num = curproc->tf->eax;

#ifdef MLFQ_SCHED
	if(num == 23){// yield()
		myproc()->queue = L0;
		myproc()->ticks = 0;
		myproc()->lastqueue = 0;
	}
	if(num == 13){// sleep()
		myproc()->queue = L0;
		myproc()->ticks = 0;
		myproc()->lastqueue = 0;
	}
#endif
  ...
}
```

user가 yield()나 sleep()을 호출했을 시 해당 프로세스의 큐를 L0, ticks를 0, lastqueue를 0 으로 초기화해준다.
<br><br>

# 5. 실행방법
1. xv6-public 폴더에서 "make clean"을 입력한다.
2. multilevel_scheduling을 적용하고싶다면, <br>
"make SCHED_POLICY=MULTILEVEL_SCHED CPUS=1" 을 입력한다.
3. MLFQ_scheduling을 적용하고 싶다면<br>
"make SCHED_POLICY=MLFQ_SCHED MLFQ_K=(2이상5이하의 정수값) CPUS=1" 을 입력해준다.
4. 이후 "make fs.img"를 입력해준다.
5. " ./run_xv6.sh "로 프로그램을 실행시켜준다.
6. scheduling 정책을 다르게 적용하고 싶다면 명령어 입력 전 "make clean" 명령을 입력 후 다음 명령을 입력해야된다.

# 6. 실행결과
## 6.1 multilevel sceduling
### 1. [test1]<br>

<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/multilevel_example_1(1).png" width="200px">
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/multilevel_example_1(2).png" width="200px"> <br>
짝수 pid를 가진 프로세스들이 라운드로빈 방식으로 출력이 되고 이후 홀수 pid를 가진 프로세스들이 FCFS방식으로 출력이 됨을 볼 수 있다.<br><br>

### 2. [test2]<br>

<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/multilevel_example_2.png" width="400px"><br>
짝수 프로세스들이 먼저 끝나고, 그 다음 홀수 프로레스가 끝남을 볼 수 있다.<br>
또한 짝수 프로세스들 중 pid가 더 작은 프로세스가 먼저 출력되고, 홀수 프로세스들 중에서도 pid가 더 작은 프로세스가 먼저 출력이됨을 확인할 수 있다.<br><br>

### 3. [test3]<br>

<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/multilevel_example_3.png" width="200px"><br>
test code에 sleep이 존재하고, sleeping 상태의 프로세스는 고려하지 않기 때문에, [test2]처럼 짝수가 홀수보다 먼저 출력이 되고, 짝수끼리 또는 홀수끼리는 pid가 작은 프로세스먼저 출력이 되는 순서가 반복됨을 볼 수 있다.<br><br>


## 6.2 MLFQ
100000번의 loop 수행<br>
k=3일때는 L0,L1,L2 까지만 사용하고, K=5일때는 L0부터 L4까지 사용함을 알 수 있다.
### 1. [test1]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_1(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_1(k=5).png" width="200px"><br><br>
모든 프로세스가 자신에게 주어진 quantum을 전부 쓰고, 비슷한 시기에 낮은 레벨로 내려가기 때문에 프로세스들이 모두 비슷한 시기에 끝이난다. 때문에 프로그램을 실행할 때 마다 프로세스들이 순서없이 출력된다.<br><br>
### 2. [test2]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_2(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_2(k=5).png" width="200px"><br><br>
전체적인 시간 사용량은 결국 비슷해지기 때문에 끝 나는 시간이 비슷함을 볼 수 있다.<br><br>
### 3. [test3]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_3(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_3(k=5).png" width="200px"><br><br>
yield가 호출될 때 마다 큐 level을 L0로 초기화하기 때문에, 루프를 돌 때 마다 yield()를 호출하는 이 예시에선 L0만을 사용하게된다.<br> 
이들 중 priority가 높은 값은 pid가 큰 값이므로, pid가 큰 값부터 내림차순으로 순차적으로 출력됨을 볼 수 있다.<br><br>
### 4. [test4]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_4(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_4(k=5).png" width="200px"><br><br>
sleep을 매번 호출하기 때문에 [test3]예시처럼 L0만 사용하게되고 pid가 높은 프로세스에게 높은 priority를 주었기 때문에, pid가 높은 값부터 내림차순으로 한번에 출력이 되는 것을 볼 수 있다.<br><br>
### 5. [test5]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_5(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_5(k=5).png" width="200px"><br><br>
오름차순으로 출력이 됨을 볼 수 있다.<br><br>
### 6. [test6]<br>
k=3
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_6(k=3).png" width="200px">
k=5
<img src = "https://github.com/yeonsoochoi/OS/blob/master/images/project01/mlfq_example_6(k=5).png" width="200px"><br><br>
setpriority가 올바른 호출이면 0, 해당 pid가 없거나, 부모가 자식의 priority를 세팅하는 경우가 아니라면 -1, pid가 0 이상 10 이하가 아닐 경우 -2를 반환하기 때문에, wrong message가 출력되지 않고 Done 메세지가 정상적으로 출력됨을 볼 수 있다.<br><br>


# 7. 트러블 슈팅
## 7.1 pid가 1 또는 2일때의 문제.<br>
pid가 1과 2일 때, 스케쥴러와 shell이 구동이 되어야 하기 때문에, 이들 모두를 schedule 대상으로 삼았을 때 오류가 발생했었다.<br>
스케줄링 시 1과 2를 예외로 스케줄링을 하여 이 문제를 해결할 수 있었다.

## 7.2 프로세스 RUNNABLE
ptable을 탐색하며, 조건 만족 시 그를 return해주는 code를 많이 작성하였는데, 이 때 state가 RUNNABLE인 것을 신경쓰지 않아서 오류가 많이 발생했었다. SLEEPING, RUNNING상태 가리지 않고 조건만 맞으면 선택을 했기에 오류가 많이 발생 한 것으로 보인다. 특히, multilevel_scheduler 구현 시 pid를 2로 나누어 나머지를 보고 짝수 홀수를 구별했는데, 이때, UNUSED 프로세스의 pid가 0이기 때문에 존재하지 않는 프로세스가 선택되는 일이 발생했다. 조건 비교 시 state가 RUNNABLE인 것들만 고려를 해서 이 문제를 해결할 수 있었다.

## 7.3 유저가 systemcall 호출
과제 명세 상 유저가 yield() 혹은 sleep()을 호출했을 때 그 프로세스의 큐 level과 실행 시간을 초기화했어야 됐는데, 호출했다는 정보가 어디로 입력이 되는 것인지 알기 쉽지않았다. syscall.c에서 yield() 와 sleep()이 저장된 번호가 num값으로 입력될 때 마다 초기화를 해주어 이 문제를 해결할 수 있었다.

## 7.4 boosting lock&unlock
priority_boosting은 100tick마다 한번씩 불려져야 하고, 큐가 모두 비어있을 때에도 불려져야 된다. boosting 시 ptable에 접근해야 되기 때문에 lock 권한을 얻어야 했는데, 큐가 모두 비어있을 때 불려지는 경우엔 이미 lock 권한을 얻은 상태라 ptable의 lock을 두번 acquire하는 일이 발생했다. 이를 해결하기 위해서 lock이 있는 priority_boosting() 함수를 만들고, lock이 없는 priority_boosting_nolock()함수를 따로 구현하였다.
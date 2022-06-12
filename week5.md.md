# [C6](https://github.com/ccc-c/c6)
## C6:Operating systems
在電腦發展過程中，科學家注意到有一系列的指令對程式來說是通用的，只寫一次指令就能提供所有程式使用是較有效率的，因此操作系統(operating systems)的概念就產生了
# C6的虛擬機
```
EA : load local address 載入區域變數位址                       a = (int)(bp + *pc++); 
IMM : load immediate 載入立即值                                a = *pc++;
ADDR: load global address 載入位址 （通常是字串常數）             a = *pc++;
JMP : jump               跳躍指令                              pc = (int *)*pc;
JSR : jump to subroutine 跳到副程式                            *--sp = (int)(pc + 1); pc = (int *)*pc;
BZ  : branch if zero     if (a==0) goto m[pc]                 pc = a ? pc + 1 : (int *)*pc;
BNZ : branch if not zero if (a!=0) goto m[pc]                 pc = a ? (int *)*pc : pc + 1;
ENT : enter subroutine   進入副程式                            *--sp = (int)bp; bp = sp; sp = sp - *pc++;
ADJ : stack adjust       調整堆疊                              sp = sp + *pc++;
LEV : leave subroutine   離開副程式                            sp = bp; bp = (int *)*sp++; pc = (int *)*sp++;
LI  : load int           載入整數                              a = *(int *)a;
LC  : load char          載入字元                              a = *(char *)a;
SI  : store int          儲存整數                              *(int *)*sp++ = a;
SC  : store char         儲存字元                              a = *(char *)*sp++ = a;
PSH : push               推入堆疊                              *--sp = a;
OR  : a = a OR pop       pop 代表從堆疊中取出一個元素           a = *sp++ |  a;
```
資料來源
https://github.com/ccc-c/c6/wiki/vm
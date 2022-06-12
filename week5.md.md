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
C6.c的自我編譯
```
$ ./c6 c6.c test/fib.c
f(7)=13
exit(8) cycle = 920
exit(8) cycle = 147464

$ ./c6 c6.c c6.c test/fib.c
f(7)=13
exit(8) cycle = 920
exit(8) cycle = 147464
exit(8) cycle = 24476550
```
資料來源
https://github.com/ccc-c/c6/wiki/vm
## 例題
[c6.c](https://github.com/ccc-c/c6/blob/master/c6.c)
sum.c
```
#include <stdio.h>
2: 
3: // sum(n) = 1+2+...+n
4: int sum(int n) {
5:   int s;
6:   int i;
7:   s=0;                 
    1:A70054     ENT  2
    3:A7005C     LEA  -1
    5:A70064     PSH
    6:A70068     IMM  0
    8:A70070     SI
8:   i=1;
    9:A70074     LEA  -2
   11:A7007C     PSH
   12:A70080     IMM  1
   14:A70088     SI
9:   while (i <= n) {
   15:A7008C     LEA  -2
   17:A70094     LI
   18:A70098     PSH
   19:A7009C     LEA  2
   21:A700A4     LI
   22:A700A8     LE
   23:A700AC     BZ  0?
10:     s = s + i;
   25:A700B4     LEA  -1
   27:A700BC     PSH
   28:A700C0     LEA  -1
   30:A700C8     LI
   31:A700CC     PSH
   32:A700D0     LEA  -2
   34:A700D8     LI
   35:A700DC     ADD
   36:A700E0     SI
11:     i ++;
   37:A700E4     LEA  -2
   39:A700EC     PSH
   40:A700F0     LI
   41:A700F4     PSH
   42:A700F8     IMM  1
   44:A70100     ADD
   45:A70104     SI
   46:A70108     PSH
   47:A7010C     IMM  1
   49:A70114     SUB
12:   }
13:   return s;
   50:A70118     JMP  15:A7008C
   52:A70120     LEA  -1
   54:A70128     LI
   55:A7012C     LEV
14: }
   56:A70130     LEV                    /* 離開副程式*/
15:
16: int main() {
17:   printf("sum(10)=%d\n", sum(10));  /*呼叫副程式sum*/
   57:A70134     ENT  0                 /* 進入程式沒有參數，不保留區域變數*/
   59:A7013C     ADDR 0:AB0058          /* 字串 sum(10) 的放置位置，放到 a 裡面*/
   61:A70144     PSH                    /* 推入堆疊*/
   62:A70148     IMM  10
   64:A70150     PSH                    /* 將 10 推入堆疊*/
   65:A70154     JSR  1:A70054          /* 第 1 個指令，跳到 A70054，跳到第 7 (跳到副程式)*/
   67:A7015C     ADJ  1                 /* 將堆疊調還原成呼叫sum之前的狀態*/
   69:A70164     PSH                    /*將 55 推入堆疊*/
   70:A70168     PRTF                   /* 印出55*/
   71:A7016C     ADJ  2                 /* 拿掉印出55並調整堆疊*/
18:   return 0;
   73:A70174     IMM  0                 /*令n=0(return0)*/
   75:A7017C     LEV                    /*離開副程式*/
19: }
   76:A70180     LEV
```